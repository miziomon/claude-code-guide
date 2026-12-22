# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) | [Índice](README.md) | [15. Workflows avanzados y consejos](15-workflows-avanzados.md) →

---

## 14. Plugins: paquetes distribuibles

Los plugins son el mecanismo que Claude Code usa para **distribuir e instalar extensiones**: skills, servidores MCP, subagents personalizados y slash commands, todos agrupados en un único paquete que se instala con un comando. Si la skill le enseña a Claude *qué hacer* ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)) y el MCP le dice *con qué hablar* ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)), el plugin es el **contenedor** que los reúne y los distribuye. Para quien viene del mundo del desarrollo: piensa en el plugin como en el paquete npm/Composer del ecosistema Claude Code.

### 14.1 Mecanismos de extensión de Claude Code: un mapa

A estas alturas del libro has visto **los cuatro** mecanismos de extensión de Claude Code que el plugin empaqueta: las **Skills** ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)), los **MCP** ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)), los **Subagents** ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)) y los **Hooks** ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)). Antes de entrar en los plugins, conviene situarlos en un único mapa, para entender dónde opera cada uno y qué relación tienen con el contenedor que estamos a punto de examinar.

| Mecanismo | Qué hace / dónde actúa | Dónde vive | Cómo se distribuye |
|------------|------------------------|-----------|----------------------|
| **Skill** ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)) | Amplía lo que Claude *sabe hacer* | Markdown + scripts locales | Carpeta en el sistema del usuario, plugin |
| **MCP** ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)) | Expone herramientas/datos de sistemas externos | Servidor (local stdio o remoto HTTP; SSE legacy) | Protocolo abierto, cualquier lenguaje |
| **Subagent** ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)) | Ejecuta trabajo especializado en aislamiento | Markdown con frontmatter YAML en `.claude/agents/` | Archivo de configuración, plugin |
| **Hook** ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) | Intercepta eventos del ciclo de vida | `settings.json` `hooks` | Configuración local, plugin |
| **Mod** ([sección 14.8](#148-mods-plugins-que-cambian-claude-code-desde-dentro)) | Cambia la interfaz y el comportamiento desde dentro de Claude Code | Módulo JavaScript/TypeScript dentro de un plugin | Marketplace, repo Git |
| **Plugin** (este capítulo) | Paquete que agrupa a los otros cuatro | Carpeta con manifest + payload | Marketplace, repo Git |

En una vista vertical: el **Plugin** es el contenedor, los otros cuatro son los **contenidos** que se pueden empaquetar dentro de un plugin. Un plugin «GitHub PR Assistant» puede contener una skill de revisión, un servidor MCP que habla con la API de GitHub, un subagent especializado en escribir descripciones de PR y un slash command `/review` que lo orquesta todo, distribuidos como un único paquete. La fila de los **mods** es un caso particular: no son un quinto contenido junto a los demás, sino plugins que llevan consigo código ejecutado dentro de Claude Code, capaz de cambiar su interfaz y su comportamiento; los vemos en la [sección 14.8](#148-mods-plugins-que-cambian-claude-code-desde-dentro).

Los cuatro mecanismos de la tabla son los contenidos más comunes, pero no los únicos. Según la referencia oficial de los plugins (consultada el 30 de octubre de 2026), un plugin también puede llevar consigo servidores LSP para la code intelligence (`.lsp.json`), output styles, workflows (ver [sección 15.11](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos)), temas y monitores (estos dos últimos todavía declarados como experimentales), ejecutables en la carpeta `bin/`, que entran en el `PATH` de la herramienta Bash mientras el plugin esté activo, y un `settings.json` con algunos valores por defecto, limitados por ahora a los ajustes `agent` y `subagentStatusLine`.

### 14.2 Qué es un plugin y por qué existe

Un plugin nace para resolver un problema práctico: cuando una persona o una organización mantiene un conjunto de skills, servidores MCP y workflows personalizados, distribuirlos uno a uno es incómodo. El consumidor tiene que encontrar el repo de la skill, copiar los archivos en `.claude/skills/`, configurar el servidor MCP en el `settings.json`, registrar los slash commands: pasos separados que no escalan si el autor actualiza a menudo los componentes.

El plugin estandariza todo esto:

- **Una sola instalación** reúne todos los componentes
- **Versionado central**: el autor publica una nueva versión y tú ejecutas `claude plugin update <nombre-plugin>@<marketplace>`, o la recibes automáticamente si el marketplace tiene activada la actualización automática, cosa que por defecto solo vale para los marketplaces oficiales de Anthropic (salvo `knowledge-work-plugins` y `first-party-plugins`) y para los añadidos desde claude.ai
- **Desinstalación limpia**: lo elimina todo de una vez
- **Marketplace compartido**: los autores publican el plugin en un marketplace público o privado

Los plugins son especialmente valiosos para las **organizaciones** que quieren distribuir a sus equipos un conjunto coherente de extensiones (skills de la empresa + MCP para APIs internas + subagents especializados), y para los **autores de la comunidad** que producen paquetes temáticos (Vercel Labs, WordPress Agent Skills, JuliusBrussee/caveman se distribuyen todos como plugins).

### 14.3 Anatomía de un plugin

Un plugin es una carpeta con una estructura estandarizada. Ejemplo mínimo:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # manifest del plugin (opcional)
├── skills/                # skills incluidas (opcional)
│   └── my-skill/
│       └── SKILL.md
├── agents/                # subagents personalizados (opcional)
│   └── my-agent.md
├── commands/              # slash commands personalizados (opcional)
│   └── my-command.md
├── hooks/
│   └── hooks.json         # hooks (opcional)
├── bin/                   # ejecutables en el PATH (opcional)
├── .mcp.json              # servidores MCP incluidos (opcional)
├── .lsp.json              # servidores LSP incluidos (opcional)
├── settings.json          # valores por defecto del plugin (opcional)
└── README.md              # documentación
```

El archivo **`.claude-plugin/plugin.json`** es el manifest que declara los metadatos del plugin. Está en formato JSON y vive en el subdirectorio `.claude-plugin/`, que contiene solo este archivo: todos los directorios de los componentes se quedan en la raíz del plugin. El manifest es incluso opcional: si falta, Claude Code descubre por sí solo los componentes en los directorios convencionales (`skills/`, `agents/`, `commands/`, `hooks/hooks.json`, `.mcp.json` y los demás del layout estándar) y toma el nombre del plugin de la entrada del marketplace o, si cargas el plugin con `--plugin-dir`, del nombre de la carpeta. En el manifest el único campo obligatorio es `name`, en kebab-case y sin espacios, `@` ni `:`:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Plugin de ejemplo",
  "author": {
    "name": "Maurizio Pelizzone",
    "email": "maurizio@mavida.com"
  },
  "homepage": "https://github.com/mavida/my-plugin",
  "license": "MIT"
}
```

No existe un inventario obligatorio de los componentes dentro del manifest: se descubren automáticamente a partir de los directorios convencionales, y los campos opcionales como `skills`, `commands`, `agents`, `hooks` y `mcpServers` sirven para declarar rutas alternativas o definiciones inline. Atención, eso sí, a la semántica, que no es uniforme: `commands`, `agents`, `outputStyles` y `workflows` **sustituyen** al directorio por defecto (si defines `commands`, la carpeta `commands/` ya no se lee, salvo que la incluyas explícitamente), `skills` **se suma** al escaneo de `skills/`, mientras que `hooks`, `mcpServers` y `lspServers` **se fusionan** con el archivo por defecto. Para los plugins nuevos la documentación recomienda `skills/` en lugar de `commands/`. Los servidores MCP se declaran en un archivo `.mcp.json` en la raíz del plugin (mismo formato que la configuración MCP estándar) o inline en `mcpServers`, usando la variable `${CLAUDE_PLUGIN_ROOT}` para referirse a scripts y binarios internos del plugin; como esta carpeta cambia con cada actualización, el estado persistente (dependencias instaladas, caché, código generado) va en cambio en `${CLAUDE_PLUGIN_DATA}`, es decir `~/.claude/plugins/data/<id>/`, que sobrevive a las actualizaciones y por defecto se borra al desinstalar.

Entre los campos del manifest añadidos en las versiones recientes están `displayName` (el nombre que se muestra en la interfaz, libre de restricciones de formato), `defaultEnabled` (desde la v2.1.154, `false` instala el plugin desactivado), `dependencies` (otros plugins que deben estar activos), `userConfig` (valores que Claude Code pide al usuario en la activación, por ejemplo un token marcado como `sensitive`) y `channels` (canales de mensajes ligados a un servidor MCP del plugin). Un detalle que sorprende: un `CLAUDE.md` en la raíz del plugin no se carga como contexto; las instrucciones que deben llegar a Claude hay que ponerlas en una skill. En la instalación el plugin se copia en la caché de plugins y sus componentes quedan disponibles en todas las sesiones, con el nombre del plugin como namespace (el slash command `hello` del plugin `hello-world` se convierte en `/hello-world:hello`).

### 14.4 Plugin marketplace

Un **marketplace** es un índice publicado de plugins disponibles, normalmente un repositorio Git con una estructura esperada. Claude Code admite:

- **Marketplaces de Anthropic**, que son tres: el oficial `claude-plugins-official` (repositorio `anthropics/claude-plugins-official`, con plugins de Anthropic, de los partners y de otros autores), que Claude Code añade por sí solo al arrancar por primera vez una sesión interactiva en el terminal; el de la comunidad, `claude-community` (repositorio `anthropics/claude-plugins-community`, con plugins de terceros enviados a Anthropic); el de demostración, `claude-code-plugins` (repositorio `anthropics/claude-code`, unos pocos plugins de ejemplo, casi todos presentes también en el oficial). Los dos últimos hay que añadirlos a mano, y el nombre que se usa después de `@` es el del marketplace, no el del repositorio
- **Marketplaces de terceros** (Vercel Labs, Trail of Bits, JuliusBrussee), que Anthropic no revisa
- **Marketplaces privados** de la organización (un repo Git interno con los plugins de la empresa)

Comandos básicos (los slash commands se usan en sesión, los comandos `claude plugin ...` desde el terminal):

```bash
# Añade el marketplace de la comunidad (nombre: claude-community)
/plugin marketplace add anthropics/claude-plugins-community

# Explora los plugins disponibles (abre el panel interactivo)
/plugin

# Abre el detalle del plugin, donde eliges el scope e instalas
/plugin install <nombre-plugin>@<nombre-marketplace>

# Añade el marketplace e instala en un solo paso (v2.1.275)
/plugin install <nombre-plugin> --marketplace <owner>/<repo>

# Desde el terminal: instala (scope por defecto: user)
claude plugin install <nombre-plugin>@<marketplace> --scope project

# Desde el terminal: actualiza, lista, desinstala
claude plugin update <nombre-plugin>@<marketplace>
claude plugin list
claude plugin uninstall <nombre-plugin>@<marketplace>
```

En sesión `/plugin install` no instala de inmediato: abre el panel `/plugin` en el detalle del plugin, que muestra la descripción y, cuando está disponible, la entrada **Will install** con los comandos, agents, skills, hooks y servidores MCP y LSP que se añadirán; para los plugins del marketplace oficial aparecen también **Last updated** y **Context cost**, una estimación de los tokens añadidos en cada turno y de los que se cargan cuando skills y agents entran en juego. Desde ahí eliges el scope:

- **user**: tú, en todos los proyectos de la máquina (entrada en `~/.claude/settings.json`)
- **project**: todos los colaboradores del repositorio (entrada en `.claude/settings.json`, para hacer commit)
- **local**: solo tú, solo en este repositorio (entrada en `.claude/settings.local.json`)

Si el mismo plugin está definido en varios niveles, local prevalece sobre project y project sobre user. El panel está organizado en pestañas: **Discover** para buscar entre los plugins de los marketplaces añadidos, **Installed** para activar, desactivar, actualizar o desinstalar, **Marketplaces** para gestionar los catálogos y su actualización automática, **Errors** para los plugins que no se cargan. Desde el terminal las mismas operaciones pasan por `claude plugin install`, `enable`, `disable` y `uninstall`, todos con `--scope`, mientras que `claude plugin details <nombre>` (desde la v2.1.139) muestra el inventario de los componentes y el coste estimado en tokens por sesión. Qué ocurre después de la instalación (copia en la caché de plugins, componentes con namespace) lo hemos visto en la [sección 14.3](#143-anatomía-de-un-plugin).

### 14.5 Crear un plugin personalizado

Esta es la estructura mínima de un plugin de demostración: un plugin «hello-world» que contiene un solo slash command `/hello` y una skill de bienvenida.

**Paso 1: crea la carpeta y el manifest** en `~/my-plugins/hello-world/.claude-plugin/plugin.json`:

```json
{
  "name": "hello-world",
  "version": "0.1.0",
  "description": "Plugin de ejemplo",
  "author": { "name": "Maurizio Pelizzone" },
  "license": "MIT"
}
```

Los componentes no hay que declararlos: basta con que `skills/` y `commands/` existan en la raíz del plugin para que se descubran automáticamente.

**Paso 2: añade la skill** en `skills/hello-skill/SKILL.md`:

```markdown
---
name: hello-skill
description: "Use this skill when the user asks for greetings or examples of plugin usage."
---

# Hello Skill

Cuando el usuario pida ejemplos de plugins o saludos, responde con:
- Un saludo breve
- Una nota de que esta respuesta viene de una skill instalada vía plugin
```

**Paso 3: añade el slash command** en `commands/hello.md`:

```markdown
---
description: "Saludo rápido del plugin hello-world"
---

Saluda al usuario de forma amistosa y recuérdale que este comando viene
del plugin hello-world (versión 0.1.0).
```

**Paso 4: cárgalo en local para probarlo** (sin publicarlo):

```bash
# Carga el plugin para la sesión actual, sin instalarlo
claude --plugin-dir ~/my-plugins/hello-world
```

En sesión escribe `/hello-world:hello` (los comandos de los plugins llevan el nombre del plugin como namespace) y deberías ver el saludo; después de cada modificación de los archivos del plugin, `/reload-plugins` recarga los componentes sin reiniciar (si la recarga cambiara las herramientas MCP invalidando la caché del prompt, Claude Code se detiene y pide `/reload-plugins --force`). Pídele después a Claude algo que active la skill (la `description` habla de «greetings») y deberías ver la respuesta que cita explícitamente su origen en el plugin.

**Paso 5: valida el plugin** antes de distribuirlo:

```bash
# Comprueba el manifest, las rutas y los servidores MCP declarados
claude plugin validate ~/my-plugins/hello-world --strict
```

El comando responde `Validation passed`, `Validation passed with warnings` o `Validation failed` y sale con un código utilizable en CI; `--strict` convierte en errores los avisos, como un campo desconocido o un nombre que no está en kebab-case. En este ejemplo he usado `commands/` porque es el caso más sencillo de leer, pero para un plugin nuevo la documentación recomienda escribir también los comandos como skills.

### 14.6 Distribuir un plugin

Una vez que el plugin funciona en local, distribuirlo requiere tres pasos:

1. **Publica el repo Git** con la estructura del plugin en la raíz; el manifest está en `.claude-plugin/plugin.json`.
2. **Crea un marketplace** (aunque sea mínimo: un segundo repo Git con un archivo `.claude-plugin/marketplace.json` que enumera tus plugins):

```json
{
  "name": "mavida",
  "owner": {
    "name": "Mavida snc"
  },
  "plugins": [
    {
      "name": "hello-world",
      "source": {
        "source": "github",
        "repo": "mavida/hello-world"
      },
      "description": "Plugin de ejemplo de Mavida"
    }
  ]
}
```

El campo `source` indica de dónde descargar cada plugin y acepta varias formas: una ruta relativa (`"./plugins/hello-world"`) para un plugin que está en el mismo repositorio del marketplace, `github` para un repositorio GitHub dedicado, `git-subdir` para una subcarpeta de otro repositorio, como un monorepo, y luego `url` (un repositorio Git en cualquier host), `archive` (un zip descargado vía HTTPS), `npm` (un paquete npm) y `command` (un directorio producido por un comando ejecutado en la máquina de quien instala, que Claude Code muestra y hace aceptar antes de ejecutarlo). Dos reglas evitan la mayoría de las instalaciones fallidas: las rutas relativas se escriben a partir de la raíz del marketplace, es decir, la carpeta que contiene `.claude-plugin/`, y el `name` de la entrada en el marketplace debe coincidir con el `name` del `plugin.json`. Antes de publicar lanza `claude plugin validate` también sobre la carpeta del marketplace, sabiendo que algunos problemas solo afloran después: un `repo` equivocado, por ejemplo, se descubre en la instalación. Incluso los nombres reservados a los marketplaces oficiales, como `claude-plugins-official`, pasan la validación, pero se rechazan cuando añades el marketplace.

3. **Documenta la instalación** en el README:

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

Para la gestión de versiones vale una regla simple: si defines el campo `version` en `plugin.json`, los usuarios reciben la actualización solo cuando lo incrementas; si lo omites, cada commit de Git cuenta como una nueva versión.

### 14.7 Seguridad de los plugins de terceros

Un plugin puede contener **código ejecutable** (servidores MCP en Python/Node, hooks en Bash, scripts auxiliares en las skills). Instalar un plugin de terceros significa confiar al autor los permisos que el plugin pedirá, con los mismos criterios que valen para las skills (ver [sección 10.6](10-skills.md#106-seguridad-de-las-skills-de-terceros)).

Tres reglas prácticas:

- **Audita antes de instalar**. Lee el manifest, inspecciona las skills incluidas, comprueba qué lanzan los servidores MCP; el recuadro **Will install** del panel `/plugin` y, con el plugin instalado, `claude plugin details <nombre>` te dan el inventario de los componentes sin abrir los archivos uno por uno. Una lista de comprobación: ¿qué contiene el `plugin.json` y qué directorios de componentes están presentes (skills, hooks, `.mcp.json`)? ¿Las skills piden acceso a herramientas sensibles? ¿Los servidores MCP contactan con servicios externos a los que no querrías dar tus credenciales?
- **Verifica la salud del repo** del autor con los mismos criterios indicados para las skills en la [sección 10.6](10-skills.md#106-seguridad-de-las-skills-de-terceros).
- **Usa marketplaces privados** para el uso empresarial. Para plugins con secretos de la empresa (claves API, URL internas) mantén el marketplace en un repo Git de la empresa, no público.

Anthropic no revisa los marketplaces de terceros, así que la verificación queda a tu cargo. Para plugins de organizaciones conocidas (Anthropic, Vercel Labs, WordPress) el riesgo es más bajo, no nulo: publican bajo sus nombres, la comunidad examina el código, las actualizaciones son regulares. Para plugins individuales, aplica la misma cautela que usarías con una librería de terceros.

Una protección adicional: las herramientas MCP expuestas por los plugins confluyen en el sistema de permisos de Claude Code ([capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles)), así que puedes denegar con precisión las operaciones destructivas con `permissions.deny` sobre patrones `mcp__<server>__<tool>` (ver la [sección 11.6](11-mcp.md#116-seguridad-y-consideraciones-operativas) para ejemplos).

### 14.8 Mods: plugins que cambian Claude Code desde dentro

Todo lo que hemos visto hasta ahora trabaja **desde fuera** de Claude Code: una skill proporciona instrucciones que Claude lee, un servidor MCP pone a su disposición herramientas, un hook de los ajustes ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) lanza un script o llama a una URL cuando ocurre un evento. Desde la v2.1.287 existe una forma más de extender la herramienta, junto a skills, servidores MCP, subagents y hooks, que invierte la perspectiva: los **mods**. Un mod es un plugin que contiene un módulo JavaScript o TypeScript ejecutado **dentro** del proceso de Claude Code, y precisamente por eso puede hacer cosas que a los demás mecanismos les están vedadas, empezando por dibujar en la interfaz.

#### Cómo funciona, en pocas palabras

El módulo de un mod registra funciones, que la documentación llama una vez más **hooks** (para distinguirlos, los del capítulo 13 pasan a ser «hooks de los ajustes»), cada una ligada a un evento: Claude está a punto de llamar a una herramienta, el usuario ha enviado un prompt, Claude Code está a punto de dibujar el spinner. Cuando el evento se produce, el hook recibe el control antes de que Claude Code actúe y puede hacer tres cosas: **observarlo** y dejarlo seguir sin cambios, **reescribirlo** antes de pasarlo adelante, o **responder** en su lugar, de modo que el comportamiento habitual no se ejecute. Los hooks de un mismo mod comparten las variables del módulo, de modo que lo que uno registra otro puede mostrarlo: un hook cuenta las llamadas a las herramientas, un segundo dibuja el recuento junto al spinner. Un mod mínimo consta de tres archivos (el manifest `plugin.json`, un `hooks.json` que indica dónde está el código y el módulo propiamente dicho), no requiere una fase de build y, como casi todo en este libro, se lo puedes hacer escribir a Claude describiéndolo con palabras, gracias a la skill incluida `plugin-authoring`.

#### Qué se puede modificar

Las partes sobre las que un mod puede intervenir se dividen en tres grupos.

- **Añadir elementos a la interfaz**: un panel lateral junto al transcript, una banda sobre el cuadro del prompt, una línea de estado, notificaciones temporales (toasts) y filas en el transcript, con pestañas, botones y campos de texto con los que interactuar.
- **Redibujar lo que Claude Code ya dibuja**: los mensajes, la fila que representa una llamada a una herramienta, el spinner, la ventana en la que Claude hace preguntas, las sugerencias y las etiquetas de los modos en el footer, cambiando un detalle, sustituyéndolos por completo o dejándolos como están.
- **Intervenir en el comportamiento**: suspender una llamada a una herramienta para hacerle una pregunta al usuario, responder sin ejecutar la herramienta, reescribir un prompt, enviar una petición a un modelo distinto, o añadir un comando `/` que ejecuta tu código de inmediato, sin un turno de Claude, incluso mientras Claude está trabajando.

Dos zonas quedan fuera por decisión de diseño, y es una decisión de agradecer: el cuadro en el que escribes y la solicitud de permiso. Un mod puede cambiar el estilo de casi todo, pero no lo que el diálogo de permisos te muestra.

#### Un ejemplo: una banda con el consumo siempre a la vista

Para entender qué significa en la práctica, tomemos un mod que escribí para uso personal, **usage-band**, descrito [en mi blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). El problema del que nace es trivial y familiar: para saber cuánto contexto queda, cuánto falta para el reinicio de los límites del plan o cuánto ha costado la última operación hay que lanzar `/context` o `/usage` y leer un panel. El mod lo pone todo en una **banda sobre el prompt**, siempre visible: el porcentaje consumido de los topes de cinco horas y semanal con la hora del reinicio (datos disponibles solo con una suscripción), el llenado de la ventana de contexto, el tiempo que queda antes de que caduque la caché del prompt, con una cuenta atrás, los tokens de la última operación con un coste orientativo, y por último carpeta, modelo y effort en uso. Los valores cambian de color según umbrales precisos (verde por debajo del 70%, amarillo hasta el 90%, rojo por encima), un botón oculta las entradas de entorno y un clic sobre los tokens abre el desglose entre entrada, salida y lecturas de la caché.

Bajo el capó el esquema es el descrito arriba: una docena de eventos actualiza un estado compartido y un solo hook dibuja la banda, adaptándola al tema del terminal, mientras que un comando `/usage-band` la muestra o la oculta. Ninguna de estas cosas se podría conseguir con una skill o con un servidor MCP, y una status line personalizada (`/statusline`) se quedaría en una línea de texto sin interacción. Otros ejemplos dan una idea del abanico de posibilidades: Anthropic publica en el repositorio `claude-code-playground` mods de ejemplo como `blast-radius`, que retiene un comando arriesgado como `rm -rf` o un force push y muestra qué modificaría, con botones para continuar o cancelar, y `replay-theater`, que añade un `/replay` para recorrer paso a paso las modificaciones del último turno.

#### Dónde funcionan y cómo se instalan

Los mods requieren la v2.1.287 o posterior y están activos por defecto en la CLI, en la pestaña Code de la app de escritorio y en la extensión para VS Code. En `claude -p` y en el Agent SDK los hooks se ejecutan, pero no se dibuja nada. Se instalan exactamente como cualquier otro plugin, desde un marketplace con `/plugin install` ([sección 14.4](#144-plugin-marketplace)); si los instalas desde la shell mientras hay una sesión abierta, basta con lanzar en esa sesión `/reload-plugins` para cargarlos, mientras que durante el desarrollo `claude --plugin-dir` carga una carpeta para una sola sesión. Algunas funciones de Claude Code son ellas mismas mods, listados bajo **Built-in** en la pestaña Installed de `/plugin`: el panel de `/diff`, la carga de `AGENTS.md` y *You should know*, un agente secundario, desactivado por defecto, que señala sobre el prompt lo que se le haya podido escapar a Claude o a ti.

#### Seguridad: código que se ejecuta con tus permisos

Todo lo que la [sección 14.7](#147-seguridad-de-los-plugins-de-terceros) dice de los plugins vale para los mods con un agravante: el código se ejecuta **dentro** de Claude Code y **sin sandbox**. Un mod puede leer y escribir tus archivos, arrancar procesos, hacer peticiones de red, leer variables de entorno y ajustes (claves API incluidas), ver cada prompt y cada llamada a una herramienta, e incluso aprobar una llamada antes de que se te pregunte. La sandbox de Bash del [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles) aísla los comandos de Claude, no los procesos lanzados por un mod. Antes de instalar uno conviene por tanto lanzar `claude plugin validate` sobre su carpeta: sin ejecutarlo, la salida enumera en las líneas `hooks:` y `calls:` los eventos que el mod gestiona y qué le pide hacer a Claude Code. Para apagarlos hay tres niveles: desactivar el plugin concreto desde `/plugin`, arrancar una sesión con `--safe-mode`, o definir `"disableAllHooks": true` en `~/.claude/settings.json`, que sin embargo detiene también los hooks de los ajustes y la status line personalizada. Las organizaciones pueden limitar los mods que se pueden cargar mediante las managed settings ([sección 9.8](09-seguridad.md#98-sandbox-y-managed-settings)).

#### Cuándo elegir un mod

La documentación oficial ofrece un criterio simple, que resumo así.

| Mecanismo | Elígelo cuando |
|---|---|
| **Mod** | Quieres un panel, una banda sobre el prompt, un comando que ejecuta código o reescribir un evento |
| **Hook de los ajustes** | Quieres bloquear, permitir o registrar un evento con un script que ya tienes |
| **Skill** | Sigues pegando las mismas instrucciones en el chat |
| **Servidor MCP** | Claude tiene que llegar a un sistema externo |

Un plugin puede contenerlos todos, así que nada impide distribuir un mod junto con una skill y un servidor MCP. La regla sigue siendo la de siempre: parte del mecanismo más simple que resuelve el problema, y pasa a un mod solo cuando de verdad necesitas intervenir en la interfaz o en el flujo de Claude Code.

---

> ← [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) | [Índice](README.md) | [15. Workflows avanzados y consejos](15-workflows-avanzados.md) →
