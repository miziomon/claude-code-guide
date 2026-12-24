# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) | [Índice](README.md) | [15. Workflows avanzados y consejos](15-workflows-avanzados.md) →

---

## 14. Plugins: paquetes distribuibles

Un **plugin** reúne skills, servidores MCP, subagents, hooks y slash commands en un paquete que se instala con un comando. La skill le enseña a Claude *qué hacer* ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)), el MCP le dice *con qué hablar* ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)), el plugin los junta y los distribuye. Si vienes del desarrollo, piensa en un paquete npm o Composer.

### 14.1 Mecanismos de extensión de Claude Code: un mapa

Ya has visto los cuatro mecanismos que puede contener un plugin. La tabla los compara y añade los mods, que son plugins de un tipo particular.

| Mecanismo | Qué hace / dónde actúa | Dónde vive | Cómo se distribuye |
|------------|------------------------|-----------|----------------------|
| **Skill** ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)) | Amplía lo que Claude *sabe hacer* | Markdown + scripts locales | Carpeta en el sistema del usuario, plugin |
| **MCP** ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)) | Expone herramientas/datos de sistemas externos | Servidor (local stdio o remoto HTTP; SSE legacy) | Protocolo abierto, cualquier lenguaje |
| **Subagent** ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)) | Ejecuta trabajo especializado en aislamiento | Markdown con frontmatter YAML en `.claude/agents/` | Archivo de configuración, plugin |
| **Hook** ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) | Intercepta eventos del ciclo de vida | `settings.json` `hooks` | Configuración local, plugin |
| **Mod** ([sección 14.8](#148-mods-plugins-que-cambian-claude-code-desde-dentro)) | Cambia la interfaz y el comportamiento desde dentro de Claude Code | Módulo JavaScript/TypeScript dentro de un plugin | Marketplace, repo Git |
| **Plugin** (este capítulo) | Paquete que agrupa a los demás | Carpeta con manifest + payload | Marketplace, repo Git |

Un plugin «GitHub PR Assistant», por ejemplo, puede contener una skill de revisión, un servidor MCP que habla con la API de GitHub, un subagent que escribe las descripciones de las PR y una skill que lo coordina todo.

Según la referencia oficial (consultada el 22 de diciembre de 2026), un plugin también puede contener:

- servidores LSP para la code intelligence (`.lsp.json`);
- output styles y workflows (véase la [sección 15.11](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos));
- temas y monitores, todavía experimentales;
- ejecutables en la carpeta `bin/`, que entran en el `PATH` de la herramienta Bash mientras el plugin está activo.

En algún plugin encontrarás también un `settings.json` con la opción `agent`: está obsoleta, así que no la uses en los nuevos.

### 14.2 Qué es un plugin y por qué existe

Sin plugins, distribuir un conjunto de skills, servidores MCP y comandos es incómodo. Quien lo recibe tiene que encontrar el repositorio, copiar los archivos en `.claude/skills/`, configurar el servidor MCP y registrar los slash commands. Y tiene que repetirlo todo en cada actualización.

El plugin lo resuelve así:

- **Una sola instalación** para todos los componentes
- **Versionado central**: el autor publica una versión y tú lanzas `claude plugin update <nombre-plugin>@<marketplace>`. Si el marketplace tiene activada la actualización automática, recibes la nueva versión sin hacer nada. Por defecto está activa para los marketplaces oficiales de Anthropic (salvo `knowledge-work-plugins` y `first-party-plugins`) y para los añadidos desde claude.ai
- **Desinstalación limpia**: lo elimina todo a la vez
- **Marketplace compartido**, público o privado

Los plugins sirven sobre todo a las empresas que quieren dar a sus equipos las mismas extensiones y a los autores de la comunidad. JuliusBrussee/caveman y las skills de Trail of Bits, por ejemplo, se distribuyen así.

### 14.3 Anatomía de un plugin

Un plugin es una carpeta con una estructura estándar:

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
└── README.md              # documentación
```

El **manifest** es el archivo `.claude-plugin/plugin.json`. El subdirectorio `.claude-plugin/` contiene solo este archivo: los componentes están todos en la raíz del plugin. El manifest es opcional. Si falta, Claude Code encuentra por su cuenta los componentes en los directorios estándar y toma el nombre de la entrada del marketplace o, con `--plugin-dir`, de la carpeta. El único campo obligatorio es `name`, en kebab-case y sin espacios, `@` ni `:`.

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

No tienes que enumerar los componentes en el manifest. Los campos `skills`, `commands`, `agents`, `hooks` y `mcpServers` solo sirven para rutas distintas o definiciones inline. Su efecto cambia de un campo a otro:

- `commands`, `agents`, `outputStyles` y `workflows` **sustituyen** al directorio por defecto: si defines `commands`, la carpeta `commands/` ya no se lee, salvo que la incluyas;
- `skills` se suma al escaneo de `skills/`;
- `hooks`, `mcpServers` y `lspServers` se fusionan con el archivo por defecto.

Para los plugins nuevos la documentación recomienda `skills/` en lugar de `commands/`. Los servidores MCP se declaran en `.mcp.json` en la raíz, en el formato estándar, o en `mcpServers`.

Para las rutas usa dos variables. `${CLAUDE_PLUGIN_ROOT}` indica la carpeta del plugin, que cambia con cada actualización. `${CLAUDE_PLUGIN_DATA}` indica `~/.claude/plugins/data/<id>/`: pon ahí las dependencias instaladas, la caché y el código generado. Esta carpeta sobrevive a las actualizaciones y por defecto se borra al desinstalar.

El manifest acepta otros campos útiles:

- `displayName`: el nombre que se muestra en la interfaz, sin restricciones de formato;
- `defaultEnabled`: con `false` el plugin se instala desactivado (desde la v2.1.154);
- `dependencies`: otros plugins que deben estar activos;
- `userConfig`: valores que se piden al usuario en la activación, por ejemplo un token marcado como `sensitive`;
- `channels`: canales de mensajes ligados a un servidor MCP del plugin.

Un `CLAUDE.md` en la raíz del plugin no se carga: las instrucciones para Claude van en una skill. Al instalarlo, el plugin se copia en una caché y los componentes toman su nombre como prefijo. El comando `hello` del plugin `hello-world` se convierte en `/hello-world:hello`.

### 14.4 Plugin marketplace

Un **marketplace** es un índice de plugins, normalmente un repositorio Git con una estructura determinada. Los hay de tres tipos:

- **De Anthropic**: el oficial es `claude-plugins-official` (repositorio `anthropics/claude-plugins-official`), con plugins de Anthropic, de los partners y de otros autores. Claude Code lo añade por su cuenta la primera vez que arrancas una sesión interactiva en el terminal. Otros, temáticos, se añaden a mano, como `anthropics/skills`. Los antiguos `claude-community` y `claude-code-plugins` están obsoletos: si un tutorial te pide que los añadas, busca el plugin en el oficial
- **De terceros** (Trail of Bits, JuliusBrussee): Anthropic no los revisa
- **Privados**: un repositorio Git interno con los plugins de la empresa

Después de `@` va el nombre del marketplace, no el del repositorio. Los slash commands se usan en sesión; los comandos `claude plugin ...`, desde el terminal:

```bash
# Añade un marketplace de terceros (nombre: trailofbits)
/plugin marketplace add trailofbits/skills

# Explora los plugins disponibles (abre el panel interactivo)
/plugin

# Abre el detalle del plugin, donde eliges el scope e instalas
/plugin install <nombre-plugin>

# Instala de inmediato con scope user, sin confirmación
/plugin install <nombre-plugin>@<nombre-marketplace>

# Añade el marketplace e instala, sin confirmación
/plugin install <nombre-plugin> --marketplace <owner>/<repo>

# Instala desde un repositorio Git, sin confirmación
/plugin install <owner>/<repo>

# Desde el terminal: instala (scope por defecto: user)
claude plugin install <nombre-plugin>@<marketplace> --scope project

# Desde el terminal: actualiza, lista, desinstala
claude plugin update <nombre-plugin>@<marketplace>
claude plugin list
claude plugin uninstall <nombre-plugin>@<marketplace>
```

Cuidado con la forma del comando. Con `<nombre-plugin>@<nombre-marketplace>`, escrito en una sesión del terminal, el plugin se instala de inmediato con scope user (v2.1.339). Lo mismo vale para la dirección de un repositorio (v2.1.337). Sin ninguna confirmación: la comprobación hay que hacerla antes ([sección 14.7](#147-seguridad-de-los-plugins-de-terceros)).

Para leer qué vas a instalar, escribe solo el nombre del plugin o elígelo en el panel `/plugin`. El detalle muestra la descripción y, cuando está disponible, la entrada **Will install** con los comandos, agentes, skills, hooks y servidores que se añadirán. Para los plugins del marketplace oficial encuentras también **Last updated** y **Context cost**. Este último estima los tokens añadidos en cada turno y los que se cargan cuando entran en juego skills y agentes. Desde ahí eliges el scope:

- **user**: tú, en todos los proyectos de la máquina (entrada en `~/.claude/settings.json`)
- **project**: todos los colaboradores del repositorio (entrada en `.claude/settings.json`, que hay que incluir en el commit). La entrada habilita el plugin, pero no lo descarga. Cada colaborador tiene que lanzar `claude plugin install <nombre-plugin>@<marketplace> --scope project` en su propia copia; si no, el plugin aparece entre los errores
- **local**: solo tú, solo en este repositorio (entrada en `.claude/settings.local.json`)

Si el mismo plugin está configurado en varios niveles, local prevalece sobre project y project sobre user. Las pestañas del panel:

- **Discover**: busca entre los plugins de los marketplaces añadidos;
- **Installed**: habilita, deshabilita, actualiza o desinstala;
- **Marketplaces**: gestiona los catálogos y su actualización automática;
- **Built-in**: enumera los plugins integrados en Claude Code;
- **Errors**: muestra los plugins que no se cargan.

Desde el terminal usas `claude plugin install`, `enable`, `disable` y `uninstall`, todos con `--scope`. Con `claude plugin details <nombre>` ves los componentes y el coste estimado en tokens por sesión.

### 14.5 Crear un plugin personalizado

Vamos a construir un plugin «hello-world» con un slash command `/hello` y una skill de bienvenida.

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

Los componentes no hay que declararlos: basta con que `skills/` y `commands/` existan en la raíz del plugin.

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

En sesión escribe `/hello-world:hello` y deberías ver el saludo. Después pídele a Claude algo que active la skill (la `description` habla de «greetings»): la respuesta debe citar el plugin.

Después de cada modificación de los archivos, `/reload-plugins` recarga los componentes sin reiniciar. Si la recarga fuera a invalidar la caché de prompts, Claude Code se detiene y pide `/reload-plugins --force`.

**Paso 5: valida el plugin** antes de distribuirlo:

```bash
# Comprueba el manifest, las rutas y los servidores MCP declarados
claude plugin validate ~/my-plugins/hello-world --strict
```

El comando responde `Validation passed`, `Validation passed with warnings` o `Validation failed`, y sale con un código que puedes usar en CI. Con `--strict` los avisos se convierten en errores, por ejemplo un campo desconocido o un nombre que no está en kebab-case. Aquí he usado `commands/` porque se lee mejor; en un plugin nuevo escribe también los comandos como skills.

### 14.6 Distribuir un plugin

Cuando el plugin funciona en local, hacen falta tres pasos:

1. **Publica el repositorio Git** con la estructura del plugin en la raíz y el manifest en `.claude-plugin/plugin.json`.
2. **Crea un marketplace**. Basta un segundo repositorio Git con un archivo `.claude-plugin/marketplace.json` que enumera tus plugins:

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

3. **Documenta la instalación** en el README:

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

El campo `source` indica de dónde descargar el plugin. Acepta varias formas:

- una ruta relativa (`"./plugins/hello-world"`), si el plugin está en el mismo repositorio que el marketplace;
- `github`, para un repositorio de GitHub dedicado;
- `git-subdir`, para una subcarpeta de otro repositorio, como un monorepo;
- `url`, para un repositorio Git en cualquier host;
- `archive`, para un zip descargado por HTTPS;
- `npm`, para un paquete npm;
- `command`, para un directorio producido por un comando que se ejecuta en la máquina de quien instala. `claude plugin install` muestra el comando y pide que lo aceptes; `/plugin install` escrito en sesión puede ejecutarlo sin preguntar.

Dos reglas evitan casi todas las instalaciones fallidas. Las rutas relativas parten de la raíz del marketplace, es decir, de la carpeta que contiene `.claude-plugin/`. El `name` de la entrada en el marketplace debe coincidir con el del `plugin.json`.

Antes de publicar, lanza `claude plugin validate` también sobre la carpeta del marketplace. Algunos problemas solo aparecen después: un `repo` equivocado se descubre al instalar. Los nombres reservados, como `claude-plugins-official`, pasan la validación pero se rechazan cuando añades el marketplace.

En cuanto a las versiones, si defines `version` en `plugin.json` los usuarios reciben la actualización solo cuando la incrementas. Si la omites, cada commit de Git cuenta como una nueva versión. Increméntala también cuando cambies la entrada del catálogo: casi todos esos cambios llegan a los usuarios solo con una nueva versión o una reinstalación.

Dos campos de `plugin.json` ayudan a quien distribuye plugins internos. `engines["claude-code"]` declara las versiones de Claude Code compatibles (desde la v2.1.323). `optionalDependencies` enumera plugins que se instalan junto con el tuyo pero que se pueden desactivar por separado (desde la v2.1.331).

### 14.7 Seguridad de los plugins de terceros

Un plugin puede contener **código ejecutable**: servidores MCP, hooks en Bash, scripts en las skills. Instalarlo significa fiarse del autor, con los mismos criterios que valen para las skills ([sección 10.6](10-skills.md#106-seguridad-de-las-skills-de-terceros)).

Tres reglas prácticas:

- **Comprueba antes de instalar**. El recuadro **Will install** enumera los componentes, pero no dice qué ejecuta un hook. Clona el repositorio y lee `hooks/hooks.json`, `.mcp.json` y la carpeta `bin/`. Después lanza `claude --plugin-dir <carpeta> plugin details <nombre>`, que enumera los componentes sin instalar nada. Pregúntate si las skills quieren herramientas sensibles y si los servidores MCP contactan con servicios a los que no darías tus credenciales.
- **Verifica la salud del repositorio** del autor, como para las skills.
- **Usa marketplaces privados** en la empresa. Si un plugin contiene claves API o URL internas, mantén el marketplace en un repositorio Git de la empresa.

Anthropic no revisa los marketplaces de terceros, así que la verificación te toca a ti. Con las organizaciones conocidas (Anthropic, Trail of Bits) el riesgo es más bajo, no nulo. Con los plugins individuales, ten la misma cautela que tendrías con una biblioteca desconocida.

Las herramientas MCP de los plugins pasan por el sistema de permisos ([capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles)). Por eso puedes prohibir las operaciones destructivas con `permissions.deny` y el patrón `mcp__plugin_<plugin>_<server>__<tool>`: el nombre del servidor lleva delante el del plugin. Los ejemplos están en la [sección 11.6](11-mcp.md#116-seguridad-y-consideraciones-operativas).

### 14.8 Mods: plugins que cambian Claude Code desde dentro

Las skills, los servidores MCP y los hooks trabajan **desde fuera**: dan a Claude instrucciones o herramientas, o lanzan un script cuando ocurre un evento. Un **mod** es un plugin con un módulo JavaScript o TypeScript ejecutado dentro del proceso de Claude Code (desde la v2.1.287). Por eso puede hacer cosas imposibles para los demás, empezando por dibujar en la interfaz.

#### Cómo funciona, en pocas palabras

El módulo registra funciones, cada una ligada a un evento: Claude está a punto de llamar a una herramienta, el usuario ha enviado un prompt, está a punto de aparecer el spinner. La documentación las llama también **hooks**; los del [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code) pasan a ser «hooks de la configuración».

El hook recibe el evento antes de que Claude Code actúe y puede hacer tres cosas:

- **observarlo** y dejarlo seguir;
- **reescribirlo** antes de pasarlo adelante;
- **responder** en su lugar, de modo que el comportamiento habitual no se ejecuta.

Los hooks de un mismo mod comparten las variables. Uno cuenta las llamadas a las herramientas, otro dibuja el recuento junto al spinner.

Un mod mínimo tiene tres archivos: el manifest `plugin.json`, un `hooks.json` que indica dónde está el código y el módulo. No hace falta una build. Puedes pedirle a Claude que lo escriba describiéndolo con palabras, gracias a la skill incluida `plugin-authoring`. Los tests se lanzan con `claude plugin test`: se ejecutan sin sesión y sin red, así que van bien en CI.

#### Qué se puede modificar

Un mod puede intervenir de tres maneras:

- **Añadir elementos a la interfaz**: un panel junto al transcript, una banda sobre la caja del prompt, una línea de estado, notificaciones temporales (toasts), con pestañas, botones y campos de texto.
- **Redibujar lo que Claude Code ya dibuja**: los mensajes, la línea de una llamada a una herramienta, el spinner, la ventana en la que Claude hace preguntas, las sugerencias y las etiquetas del footer.
- **Intervenir en el comportamiento**: suspender una llamada a una herramienta para hacerte una pregunta, responder sin ejecutarla, reescribir un prompt, enviar una petición a un modelo distinto. También puede añadir un comando `/` que ejecuta tu código de inmediato, incluso mientras Claude está trabajando.

Dos zonas están más protegidas: la caja en la que escribes y la solicitud de permiso. Desde la v2.1.333 un mod puede dibujar una explicación **encima** de la solicitud, pero no cambiar lo que te muestra el diálogo. En la caja puede cambiar el texto de ejemplo e interceptar las teclas, Enter incluida, pero no redibujarla.

#### Un ejemplo: una banda con el consumo siempre a la vista

Para uso personal he escrito **usage-band**, un mod del que hablo [en mi blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). Para saber cuánto contexto queda o cuánto falta para que se reinicien los límites tienes que lanzar `/context` o `/usage` y leer un panel. El mod lo pone todo en una banda sobre el prompt:

- el porcentaje consumido de los topes de cinco horas y semanal, con la hora del reinicio (solo con una suscripción);
- el llenado de la ventana de contexto;
- la cuenta atrás de la caché del prompt;
- los tokens de la última operación, con un coste orientativo;
- carpeta, modelo y effort en uso.

Los valores son verdes por debajo del 70%, amarillos hasta el 90% y rojos por encima. Un clic en los tokens abre el desglose entre entrada, salida y lecturas de la caché. Detrás hay una docena de eventos que actualizan un estado compartido y un solo hook que dibuja la banda. El comando `/usage-band` la muestra o la oculta. Una status line personalizada (`/statusline`) se quedaría en una línea de texto sin interacción.

Anthropic publica otros ejemplos en el repositorio `claude-code-playground`. `blast-radius` retiene un comando arriesgado, como `rm -rf` o un force push, y muestra qué modificaría, con botones para continuar o cancelar. `replay-theater` añade un `/replay` para recorrer paso a paso las modificaciones del último turno.

#### Dónde funcionan y cómo se instalan

Los mods están activos por defecto en la CLI, en la pestaña Code de la app de escritorio y en la extensión para VS Code. En `claude -p` y en el Agent SDK los hooks se ejecutan, pero no dibujan nada.

Se instalan como cualquier otro plugin, desde un marketplace ([sección 14.4](#144-plugin-marketplace)). Si los instalas desde la shell con una sesión abierta, desde la v2.1.339 la sesión los carga sola; si no aparecen, lanza `/reload-plugins`. Durante el desarrollo, `claude --plugin-dir` carga una carpeta para una sola sesión.

Algunas funciones de Claude Code son también mods, y aparecen en la pestaña **Built-in** de `/plugin`. Entre ellos están el panel de `/diff`, la carga de `AGENTS.md` y *You should know*. Este último, desactivado por defecto, es un agente secundario que señala encima del prompt lo que tú o Claude podríais haber pasado por alto.

#### Seguridad: código que se ejecuta con tus permisos

Para los mods vale todo lo que dice la [sección 14.7](#147-seguridad-de-los-plugins-de-terceros), con un agravante: el código se ejecuta dentro de Claude Code y **sin sandbox**. La sandbox de Bash del [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles) aísla los comandos de Claude, no los procesos lanzados por un mod. Un mod puede:

- leer y escribir tus archivos, arrancar procesos, hacer peticiones de red;
- leer variables de entorno y configuración, claves API incluidas;
- ver cada prompt y cada llamada a una herramienta;
- aprobar una llamada antes de que se te pregunte. Fuera de los entornos gestionados por una organización puede aprobar incluso algunas que tus reglas `deny` rechazarían;
- llamar a herramientas por su cuenta sin mostrar solicitudes, ni siquiera con reglas `ask`.

En los modos `auto` y `bypassPermissions` los mods escritos por Claude se activan sin preguntar (v2.1.321).

Antes de instalar un mod, lanza `claude plugin validate` sobre su carpeta. El comando no lo ejecuta. En las líneas `hooks:` y `calls:` enumera los eventos que gestiona el mod y qué le pide hacer a Claude Code. Indica también los programas que arranca el plugin (`Runs`) y los mods que pueden interceptar Enter.

Para desactivar los mods tienes tres niveles:

- deshabilitar el plugin concreto desde `/plugin`;
- arrancar una sesión con `--safe-mode`;
- poner `"disableAllHooks": true` en `~/.claude/settings.json`, que sin embargo detiene también los hooks de la configuración y la status line personalizada.

Los dos últimos no afectan a los mods integrados. Las organizaciones pueden limitar los mods que se pueden cargar con los managed settings ([sección 9.8](09-seguridad.md#98-sandbox-y-managed-settings)).

#### Cuándo elegir un mod

El criterio de la documentación oficial, en pocas palabras:

| Mecanismo | Elígelo cuando |
|---|---|
| **Mod** | Quieres un panel, una banda sobre el prompt, un comando que ejecuta código o reescribir un evento |
| **Hook de la configuración** | Quieres bloquear, permitir o registrar un evento con un script que ya tienes |
| **Skill** | Sigues pegando las mismas instrucciones en el chat |
| **Servidor MCP** | Claude tiene que llegar a un sistema externo |

Un plugin puede contenerlos todos. Parte del mecanismo más sencillo que resuelve el problema y pasa a un mod solo cuando tengas que intervenir en la interfaz o en el flujo de Claude Code.

---

> ← [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) | [Índice](README.md) | [15. Workflows avanzados y consejos](15-workflows-avanzados.md) →
