# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Seguridad, permisos y guardarraíles](09-seguridad.md) | [Índice](README.md) | [11. MCP: integrar servicios externos](11-mcp.md) →

---

## 10. Skills: el mecanismo de extensión

Una skill es un conjunto de instrucciones especializadas que Claude consulta cuando hace falta. Se activa de dos maneras. Claude la carga por su cuenta si la petición coincide con su `description`, o la lanzas tú con `/nombre-skill`, como un comando.

Los **custom commands** se han integrado en las skills. El archivo `.claude/commands/deploy.md` y la skill `.claude/skills/deploy/SKILL.md` crean ambos `/deploy`. Los archivos antiguos siguen funcionando, sin los campos `name` y `paths`. Para el trabajo nuevo conviene la skill, que tiene una carpeta para los archivos de apoyo y decide quién puede lanzarla. La situación es la del 22 de diciembre de 2026 (v2.1.355).

### 10.1 Cómo funciona una Skill

Una skill es una carpeta con un archivo `SKILL.md` estructurado así:

```markdown
---
name: wordpress-block-builder
description: "Use this skill when building or modifying WordPress
Gutenberg blocks. Triggers on: block.json, @wordpress/scripts,
JSX files in WordPress plugins, Edit/Save components."
---

# WordPress Block Builder

## Convenciones del proyecto
- Usa siempre @wordpress/scripts para la build
- Cada bloque debe tener block.json, edit.js, save.js, style.scss
- Los atributos deben estar tipados en block.json

## Patrones recomendados
[...]
```

El campo **`description`** es el más importante, porque determina cuándo usará Claude la skill. Piensa en las peticiones concretas de tu trabajo y pon al principio el caso de uso principal. Claude ve en cada turno una lista de las skills, donde `description` y `when_to_use` juntos se recortan a 1.536 caracteres. La lista entera puede ocupar el 1% de la ventana de contexto. Por encima de ese umbral Claude Code quita las descripciones de las skills menos usadas. Los dos valores se regulan con `skillListingMaxDescChars` y `skillListingBudgetFraction`.

Todos los campos del frontmatter son opcionales; solo se recomienda `description`. Un campo mal escrito se ignora sin errores, así que copia los nombres de la documentación. Los más útiles son estos:

**Nombre y activación**

| Campo | Para qué sirve |
|------|-----------|
| `name` | Nombre del comando en el menú `/`; si falta, se usa el nombre de la carpeta |
| `description`, `when_to_use` | Cuándo debe Claude cargar la skill (triggers, peticiones de ejemplo) |
| `argument-hint`, `arguments` | Sugerencia para el autocompletado y argumentos posicionales con nombre |
| `disable-model-invocation` | `true`: solo tú puedes invocarla con `/nombre` (útil para deploy y commit) |
| `user-invocable` | `false`: solo Claude puede invocarla, desaparece del menú `/` |
| `paths` | Globs que limitan la carga automática a los archivos correspondientes |

**Ejecución**

| Campo | Para qué sirve |
|------|-----------|
| `allowed-tools`, `disallowed-tools` | Herramientas preaprobadas, o retiradas, en el turno en que la skill está activa |
| `model`, `effort` | Modelo y nivel de effort; `model` vale para el turno en que lanzas tú la skill con `/nombre` |
| `context`, `agent`, `background` | `context: fork` ejecuta la skill en un subagent del tipo indicado, en segundo plano salvo `background: false` |
| `hooks`, `shell` | Hooks registrados en la invocación; `bash` o `powershell` para los comandos inline |

En el cuerpo de la skill puedes usar algunas sustituciones:

- `$ARGUMENTS`: todo lo que escribes después de `/nombre`
- `$0`, `$1` y siguientes: los argumentos individuales
- `${CLAUDE_SKILL_DIR}`: la carpeta que contiene `SKILL.md`, cómoda para llamar a los scripts incluidos
- `${CLAUDE_PROJECT_DIR}`: la raíz del proyecto

La sintaxis `` !`comando` `` ejecuta un comando de shell antes de que Claude lea la skill e inserta su salida en el texto. Con la línea `` !`git diff HEAD` `` la skill llega con el diff actual ya incluido.

Los argumentos con nombre se declaran en el campo `arguments`, en orden, y se usan en el cuerpo como `$nombre`:

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Corrige la issue #$issue en la rama $branch y abre una pull request.
```

Con `/fix-issue 123 main` Claude recibe «Corrige la issue #123 en la rama main». Un argumento sin valor se convierte en una cadena vacía. Desde la v2.1.347 la forma breve `$N` acepta una sola cifra: a partir del undécimo argumento se escribe `$ARGUMENTS[10]`. Para un dólar literal delante de una cifra escribe `\$1`.

En el terminal puedes poner hasta seis skills al principio del mismo mensaje. `/write-tests /fix-issue 123` carga las dos y pasa `123` a ambas.

Las skills de Claude Code siguen el estándar abierto [Agent Skills](https://agentskills.io), compartido por varias herramientas, y le añaden campos propios. ¿Quieres subir la misma skill a claude.ai o a través de la Skills API? Usa solo los seis campos del estándar: `name`, `description`, `license`, `compatibility`, `metadata` y `allowed-tools`. Allí los demás producen un error de validación. También `` !`comando` `` funciona solo en Claude Code.

Una skill bien hecha usa el **progressive disclosure**. `SKILL.md` contiene lo indispensable; los scripts, los archivos de configuración y los documentos de referencia están en carpetas al lado, y Claude los lee solo cuando hacen falta. El contexto se mantiene ligero hasta que la skill se usa de verdad.

Pero una vez lanzada, la skill se queda en la conversación y cada línea de `SKILL.md` se paga en cada turno. La documentación aconseja no pasar de las 500 líneas. Pon al principio las instrucciones importantes. Después de una compactación Claude Code conserva solo los primeros 5.000 tokens de cada skill usada, y 25.000 en total.

### 10.2 Skills incluidas y el repositorio anthropics/skills

Las skills de Anthropic son de dos familias, que a menudo se confunden. Las **skills incluidas** (*bundled*) vienen con Claude Code y no requieren instalación. Las principales son `/doctor`, `/code-review`, `/simplify`, `/batch`, `/debug`, `/loop` y `/claude-api`. A estas se suman `/run`, `/verify` y `/run-skill-generator`, que arrancan la aplicación y comprueban las modificaciones en el programa en ejecución, además de en los tests.

Son instrucciones detalladas, con las que Claude organiza el trabajo usando sus herramientas. Algunas las carga por su cuenta cuando hacen falta; otras, como `/verify`, arrancan solo si lo pides. La lista completa está en la referencia de los comandos, donde aparecen marcadas como **Skill**. Para desactivarlas está la opción `disableBundledSkills`, que de todos modos deja disponible `/doctor`.

Entre las más recientes está `/ship`: abre la pull request, revisa las modificaciones y después corrige lo que surge de los comentarios y los controles. El merge te corresponde a ti. `/steward` hace lo mismo con una pull request ya abierta, sin la revisión inicial. `/design` y `/slides` crean borradores de interfaces y presentaciones como artifacts.

Si escribes una skill propia con el nombre `verify`, personal o de proyecto, Claude la lanza antes de los commits (v2.1.286). Lo mismo vale para una skill con el nombre `simplify`. La excepción son los commits que solo tocan documentación o solo tests.

La segunda familia está en el repositorio público [`github.com/anthropics/skills`](https://github.com/anthropics/skills): `pdf`, `docx`, `pptx`, `xlsx` y las demás descritas más abajo **no forman parte de Claude Code**. El repositorio es también un marketplace de plugins (véase la [sección 10.4](#104-instalar-y-gestionar-las-skills)), así que se instalan de este modo:

```bash
# Registra el repositorio como marketplace
/plugin marketplace add anthropics/skills

# Instala las skills para documentos o las de ejemplo
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Antes mira en `/skills`, porque puede que ya las tengas. Desde la v2.1.275, si accedes con una cuenta de claude.ai, el terminal sincroniza las skills habilitadas allí. Algunas de Anthropic, como `pdf` y `xlsx`, llegan siempre. Las encuentras bajo `claude.ai sync` y tienen también un nombre completo, por ejemplo `/anthropic-skills:pdf`. Si además instalas los plugins, la misma skill aparece dos veces.

Aquí abajo encuentras las más útiles para un desarrollador. Todas tienen licencia **Apache 2.0**, desde el 6 de noviembre de 2026 también las cuatro para documentos. El repositorio las presenta como ejemplos demostrativos y didácticos: pruébalas con tus archivos antes de confiarles un trabajo.

#### 10.2.1 Documentos: pdf, docx, pptx y xlsx

Son las cuatro skills del plugin `document-skills`. Se activan solas cuando en la petición aparece un archivo de su formato.

| Skill | Para qué sirve | Ejemplo de petición |
|--|-------|-------|
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Extraer texto y tablas, rellenar formularios, unir y dividir archivos, OCR | «Extrae las líneas de artículo de `factura.pdf` en CSV» |
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Crear y modificar documentos Word, también con revisiones y comentarios | «Rellena `plantilla.docx` con los datos de `stats.csv`» |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Crear y modificar presentaciones, también a partir de una plantilla | «Haz una diapositiva por cada h2 de `curso.md`» |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Crear y limpiar hojas con fórmulas, formato y gráficos | «A partir de `ventas.csv` crea una hoja con los totales por cliente» |

Para leer un PDF no hace falta instalar nada: Claude Code ya lo abre. La skill `pdf` sirve cuando tienes que modificarlo. Usa `pptx` si necesitas un archivo PowerPoint; para una presentación cualquiera está `/slides`.

#### 10.2.2 frontend-design

[`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) sirve para evitar las interfaces todas iguales que los modelos producen por defecto. Hace que Claude escriba un plan visual ligado al tema: colores, tipografías, composición. Claude lo compara con tu petición, corrige las elecciones genéricas y solo entonces escribe el código. Se activa cuando pides una página o un componente. Está también en el marketplace oficial:

```bash
/plugin install frontend-design@claude-plugins-official
```

Un ejemplo:

```bash
> "Crea una landing page en React para un nuevo producto SaaS
   B2B. Tono profesional, paleta sobria, secciones hero +
   features + pricing + cta. Nada de degradados genéricos ni
   botones 'shiny'."
```

#### 10.2.3 webapp-testing

[`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) hace que Claude escriba scripts de **Playwright** en Python para probar una app web en local. Para comprobar una modificación del día a día bastan `/run` y `/verify`. Esta skill sirve cuando quieres un script para conservar:

```bash
> "Escribe un test para /signup en localhost:3000: primero con
   datos válidos, después con un email mal formado."
```

#### 10.2.4 skill-creator

[`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) es el punto de partida si nunca has escrito una skill. Te hace preguntas sobre los triggers, el formato de la salida y los ejemplos, y después genera la carpeta con `SKILL.md` y los scripts que hagan falta. La documentación aconseja instalarla desde el marketplace oficial:

```bash
/plugin install skill-creator@claude-plugins-official
```

También sabe **evaluar** una skill que ya tienes. Ejecuta los casos de prueba con y sin la skill en subagents aislados y compara dos versiones a ciegas. Si la skill se activa con las peticiones equivocadas, propone una `description` mejor.

```bash
> "Quiero crear una skill que me ayude a escribir ADR
   (Architecture Decision Records) coherentes con la plantilla
   de mi equipo. Ayúdame a montarla con skill-creator."
```

#### 10.2.5 mcp-builder

[`mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) guía a Claude en la escritura de un servidor MCP ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)). No es un generador de código: es un recorrido en cuatro fases, es decir, estudio de la API, implementación, revisión con tests y evaluaciones finales. Cubre Python y TypeScript, donde usa la versión 2 del SDK para los servidores nuevos. Forma parte del plugin `example-skills`. En el marketplace oficial está también el plugin `mcp-server-dev`, que parte de la elección entre servidor remoto y local.

```bash
> "Construye un servidor MCP que exponga nuestra API
   interna de ticketing. Endpoint base: api.mavida.local/v2.
   Operaciones: list_tickets, get_ticket, create_ticket,
   add_comment. Auth vía header X-API-Key."
```

> **Nota**: las listas de esta sección están actualizadas a 22 de diciembre de 2026 y cambian a menudo. Para las skills incluidas la fuente válida es la [referencia de los comandos](https://code.claude.com/docs/en/commands), para las demás el repositorio [`github.com/anthropics/skills`](https://github.com/anthropics/skills), citado también en el Anexo B.

### 10.3 Skills de la comunidad: una selección comentada

Cada mes salen decenas de skills y la calidad varía mucho. Para esta selección he usado cuatro criterios: autor u organización reconocible, licencia abierta, documentación adecuada, mantenimiento reciente. Cada ficha dice cómo se instala la skill, cuándo conviene, cuándo no y qué opino de ella.

<!-- verificado el 22 de diciembre de 2026: licencias, últimos commits y comandos de instalación desde las API de GitHub y los README -->

> **Aviso**: las licencias, el estado de mantenimiento y los comandos de instalación se comprobaron el 22 de diciembre de 2026. Las cosas cambian deprisa: antes de instalar una skill vuelve a revisar el repositorio con la checklist de la [sección 10.6](#106-seguridad-de-las-skills-de-terceros).

#### 10.3.1 Superpowers

| Campo | Dato |
|---|---|
| Autor y repositorio | Jesse Vincent, [`obra/superpowers`](https://github.com/obra/superpowers) |
| Licencia | MIT |
| Se activa con | Features nuevas, bugs complejos, refactorizaciones estructurales |

```bash
/plugin install superpowers@claude-plugins-official
```

Es un método de desarrollo completo, hecho de skills que se llaman entre sí: brainstorming, plan, tests escritos antes del código, ejecución con subagents, revisión. Claude no puede saltarse el análisis ni siquiera cuando la tarea parece fácil. Funciona también con otros agentes, entre ellos Codex, Grok Build (antes Cursor) y Gemini CLI.

Conviene si desarrollas features complejas, donde empezar directamente por el código lleva a reescribirlo, o si el equipo debe seguir un método común.

No conviene si haces sobre todo modificaciones pequeñas o ya tienes tu propio método. La versión 7.1 aligera el recorrido: una corrección que cabe en un mensaje se salta el documento de diseño y el plan, pero hay que aprobarla igualmente. Sin embargo, a 22 de diciembre de 2026 el marketplace oficial todavía instala la 7.0.2.

**Mi valoración.** Para quien viene del copiar y pegar en el chat es un cambio de marcha, porque obliga a pensar antes de escribir. Los pasos sueltos ya los cubren también plan mode, `/code-review` y los subagents: aquí los tienes en fila y obligatorios. Rinde más si la adopta todo el equipo. Si trabajas solo, en las tareas breves puede hacerse pesada. Pruébala en alguna feature real antes de convertirla en la base de tu trabajo.

El asistente visual opcional del brainstorming carga un logo desde el sitio de los autores, que así cuentan los usuarios y las versiones en uso. Se apaga con `SUPERPOWERS_DISABLE_TELEMETRY=1`.

Para probarla, pide *«Añade autenticación 2FA al módulo de login»*: antes del código llegan las preguntas, el diseño y el plan.

#### 10.3.2 Vercel Labs Agent Skills

| Campo | Dato |
|---|---|
| Autor y repositorio | Vercel Labs, [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| Licencia | MIT, declarada en el README (falta el archivo LICENSE) |
| Se activa con | Archivos React y Next.js, revisión de interfaces, controles de accesibilidad |

```bash
# Toda la colección, o una sola skill
npx skills add vercel-labs/agent-skills
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
```

Son nueve skills, casi todas para el frontend. Las dos más útiles son `react-best-practices`, con 70 reglas sobre rendimiento, y `web-design-guidelines`, con más de 100 reglas de accesibilidad y usabilidad. Las demás son `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` y `vercel-cli-with-tokens`.

Conviene si trabajas con React o Next.js y quieres código revisado según reglas conocidas, iguales para todo el equipo. No conviene con un stack distinto, donde gran parte de las reglas no se aplica, ni en un prototipo rápido.

**Mi valoración.** Es una guía de estilo que el agente sabe aplicar, publicada gratis por quien desarrolla Next.js. Si trabajas con React, cuesta un comando y el código sale más sólido desde el principio.

Para probarla, escribe *«aplica `/web-design-guidelines` a los archivos modificados en el último commit»*. Claude revisa focus, formularios y animaciones y enumera los problemas con archivo y línea.

#### 10.3.3 WordPress Agent Skills

| Campo | Dato |
|---|---|
| Autor y repositorio | WordPress (organización oficial), [`WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| Licencia | GPL-2.0-or-later |
| Se activa con | Código de plugins y temas, `block.json`, REST API de WordPress |

```bash
# Lista de las skills, y después la que necesitas
npx skills add WordPress/agent-skills --list
npx skills add WordPress/agent-skills --skill wp-plugin-development
```

Son una veintena de skills sobre bloques, temas, plugins, REST API, WP-CLI y rendimiento. Sirven para evitar que el modelo genere código de WordPress anticuado. `wordpress-router` reconoce el tipo de proyecto y pasa el trabajo a la skill adecuada. El README declara que los textos se generaron con un modelo de OpenAI a partir de la documentación oficial y que después los revisaron los contributors de WordPress.

Comprueba la compatibilidad antes de instalarlas: están escritas para **WordPress 7.0** o posterior y PHP 7.4 o posterior. En un sitio más antiguo pueden sugerir funciones que allí no existen.

Conviene si desarrollas plugins o temas, sobre todo con el block editor y la Interactivity API, y si la seguridad importa (capability, sanitize y escape, nonce). No conviene si trabajas solo en los contenidos, o si el sitio es headless y WordPress hace solo de CMS.

**Mi valoración.** Para quien hace WordPress todos los días es la skill más útil que circula. El código anticuado es un problema real y costoso: en 2026 he visto a una IA usar todavía `query_posts()`. Estas skills lo reducen, no lo eliminan, así que la revisión sigue siendo tuya.

Para probarla, pide *«Crea un bloque de Gutenberg para una callout box con icono, título y texto»*. El router activa `wp-block-development`, que sigue la documentación sobre `block.json` y deprecations.

#### 10.3.4 Trail of Bits Skills

| Campo | Dato |
|---|---|
| Autor y repositorio | Trail of Bits, [`trailofbits/skills`](https://github.com/trailofbits/skills) |
| Licencia | CC-BY-SA-4.0 |
| Se activa con | Auditorías de seguridad, búsqueda de vulnerabilidades, análisis de dependencias |

```bash
/plugin marketplace add trailofbits/skills
/plugin install static-analysis@trailofbits
```

Trail of Bits es una consultora muy conocida en la seguridad open source. La colección tiene casi cincuenta plugins, que se instalan uno a uno. Cubren análisis estático con CodeQL y Semgrep, smart contracts, ingeniería inversa, apps móviles y verificación de parches. `supply-chain-risk-auditor` revisa las dependencias de npm, PyPI y Go.

Conviene si tienes que revisar código de terceros antes de integrarlo, o si el proyecto está expuesto en internet y una vulnerabilidad saldría cara. No conviene en una aplicación nueva sin partes críticas. Y tienes que conocer las herramientas que hay debajo: para reconocer los falsos positivos hace falta experiencia.

**Mi valoración.** Una herramienta seria, para quien se dedica a la seguridad. Los demás la usarán rara vez. Atención a la licencia: si modificas las skills y las redistribuyes, debes usar la misma.

Para probarla con una biblioteca PHP, pide *«Analiza `vendor/foo-lib` con Semgrep y las skills de Trail of Bits. Busca SQL injection, command injection y deserialización insegura»*. Obtienes un informe con archivo, línea y tipo de problema. Para PHP usa Semgrep: la skill `codeql` no cubre este lenguaje.

#### 10.3.5 Caveman

> [Caveman](https://github.com/JuliusBrussee/caveman) (Julius Brussee, Apache 2.0) hace que Claude responda en estilo telegráfico y deja intactos el código, los comandos y los mensajes de error. Se activa con `/caveman`.
>
> En julio de 2026 [JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/) la probó en Claude Code con 82 pares de tareas, manteniéndola siempre activa. Los tokens de salida bajaron un **8,5%**, frente al 65% anunciado, sin pérdida de calidad medible. El coste baja alrededor de un 10% en el mejor de los casos. La salida es casi toda código y llamadas a herramientas, que Caveman no toca.
>
> Las [mediciones del proyecto](https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md) dan solo un 3% menos que la instrucción «Answer concisely.» (diez preguntas, una prueba). Por eso, empieza con una línea en el `CLAUDE.md`: **«responde de forma concisa»**.
>
> Para probarla instala solo las skills: `npx skills add JuliusBrussee/caveman -g`. La instalación principal (`npx @caveman-ai/cli@latest`) pone un proxy local entre Claude Code y la API, hace que Remote Control no esté disponible y envía estadísticas de uso, que se apagan con `caveman telemetry off`.

#### 10.3.6 mattpocock/skills

| Campo | Dato |
|---|---|
| Autor y repositorio | Matt Pocock, [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| Licencia | MIT |
| Se activa con | Depende de la skill: algunas arrancan solas, otras solo con el comando |

```bash
/plugin install mattpocock-skills@claude-plugins-official
```

Es la alternativa ligera a Superpowers: skills pequeñas y separadas, para usar de una en una. `grill-me` te hace preguntas sobre una idea hasta que queda clara. `tdd` guía el desarrollo con los tests escritos antes. `diagnosing-bugs` busca la causa de un bug con método. El plugin las instala todas y los comandos llevan su prefijo, por ejemplo `/mattpocock-skills:grill-me`. Algunas usan el issue tracker: para esas lanza una vez, en cada repositorio, `/mattpocock-skills:setup-matt-pocock-skills`.

La skill que hay que conocer es **handoff**, el traspaso del trabajo. Resume la conversación en un archivo Markdown, así un agente que no la ha visto puede continuar el trabajo. Sirve cuando el trabajo cambia de sitio:

- pasas a otro agente, por ejemplo de Claude Code a Codex
- te mueves a otra carpeta o a otro repositorio
- le dejas el trabajo a un compañero
- encuentras una tarea secundaria y se la confías a una segunda sesión, mientras la primera continúa

Si te quedas en la misma carpeta y en la misma tarea, basta `/compact`.

El archivo acaba en la carpeta temporal del sistema, no en el proyecto. Los planes, los commits y las issues se citan con su ruta o URL, no se copian. Las API keys, las contraseñas y los datos personales se eliminan. Una sección sugiere las skills que usar después. El comando arranca solo si lo escribes tú, porque la skill tiene `disable-model-invocation: true`. Lo que añades después del comando dice para qué servirá la próxima sesión:

```bash
# En la sesión de partida
/mattpocock-skills:handoff corregir el bug en la biblioteca

# En la carpeta de destino
claude "Lee <ruta del archivo> y continúa desde ahí"
```

Si solo te interesa esta, copia su `SKILL.md` y el comando pasa a ser `/handoff`:

```bash
mkdir -p ~/.claude/skills/handoff
curl -L -o ~/.claude/skills/handoff/SKILL.md \
  https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/handoff/SKILL.md
```

Tres precauciones:

- Relee el documento antes de pasarlo: quien lo recibe se fía de lo que pone
- Pasa la ruta del archivo, no el texto: si lo pegas en un comando, la shell interpreta los backticks y `$(...)`
- Si la sesión nueva no arranca enseguida, mueve el archivo: la carpeta temporal puede vaciarse

**Mi valoración.** La colección va bien si quieres elegir tú cuándo usar cada paso; si quieres un método impuesto, quédate con Superpowers. `handoff` la reservo para las tareas secundarias y para los cambios de carpeta. La probé enviando un trabajo a una sesión en otro proyecto, que continuó sin pedir explicaciones: cuento la prueba [en mi blog](https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/) (en italiano).

#### Las seis skills de un vistazo

| Skill | Licencia | Cuándo usarla |
|---|---|---|
| Superpowers | MIT | Features complejas y equipos que quieren un método riguroso |
| Vercel Labs Agent Skills | MIT | Desarrollo con React y Next.js, controles de accesibilidad y rendimiento |
| WordPress Agent Skills | GPL-2.0-or-later | Plugins y temas para WordPress 7.0 o posterior |
| Trail of Bits Skills | CC-BY-SA-4.0 | Auditorías de seguridad, revisión de código de terceros |
| Caveman | Apache 2.0 | Respuestas más breves, después de probar con una línea en el `CLAUDE.md` |
| mattpocock/skills | MIT | Pasos sueltos para usar a elección; `handoff` para llevar el trabajo a otro sitio |

### 10.4 Instalar y gestionar las skills

Una skill se instala de tres maneras, según cómo se distribuya.

**Marketplace de plugins.** Muchas skills de la comunidad vienen empaquetadas como plugins. Primero añades el marketplace y después instalas el plugin con la sintaxis `plugin@marketplace`:

```bash
# Añade el marketplace del autor
claude plugin marketplace add owner/repo

# Instala el plugin que contiene la skill
claude plugin install <plugin>@<marketplace>
```

En sesión los mismos comandos se escriben con `/plugin` en lugar de `claude plugin`. El marketplace oficial de Anthropic, `claude-plugins-official`, ya está registrado. Desde la v2.1.339 `/plugin install <plugin>@<marketplace>` instala enseguida a nivel de usuario, sin abrir la ficha del plugin.

Las skills de un plugin tienen un prefijo, `/nombre-plugin:nombre-skill`, así que no entran en conflicto con las tuyas. De los plugins habla el [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles).

**`npx skills add`.** Es la vía que indican Vercel Labs y WordPress, que en sus repositorios de skills no tienen un marketplace de plugins:

```bash
# Muestra las skills disponibles sin instalarlas
npx skills add owner/repo --list

# Instala una skill en el proyecto, para Claude Code (-g: global)
npx skills add owner/repo --skill nombre -a claude-code
```

La herramienta es de Vercel Labs y tiene un catálogo en [skills.sh](https://skills.sh). Requiere Node.js 22.20 o posterior y envía telemetría anónima, que se apaga con `DISABLE_TELEMETRY=1`. No instales la misma skill por esta vía y también como plugin: aparecería dos veces.

**Copia manual.** Para las skills propias o experimentales basta con crear la carpeta en el sitio adecuado:

```
~/.claude/skills/<nombre>/SKILL.md        # personal (todos tus proyectos)
.claude/skills/<nombre>/SKILL.md          # proyecto (para hacer commit)
<subcarpeta>/.claude/skills/<nombre>/     # anidada (monorepo)
```

A estas se añade el nivel **enterprise**, distribuido por la organización en el directorio de los managed settings. Otras skills llegan de los plugins, de la cuenta de claude.ai y de los servidores MCP.

Cuando dos skills tienen el mismo nombre, gana **enterprise sobre personal y personal sobre proyecto**. Si `deploy` existe tanto en `~/.claude/skills/` como en el `.claude/skills/` del proyecto, `/deploy` ejecuta la personal. Una skill prevalece sobre un archivo con el mismo nombre en `.claude/commands/` y sustituye a la skill incluida que se llame igual, pero no a sus alias. La excepción son los nombres reservados: `synced`, `anthropic-skills` y, donde `/ship` está disponible, `ship`, `ship-local` y `steward`. Una skill tuya con uno de estos nombres no se carga.

Las skills anidadas, es decir, las que están en un `.claude/skills/` por debajo del directorio de arranque, no aparecen enseguida. Se cargan la primera vez que Claude lee o modifica un archivo en esa subcarpeta, y a partir de entonces siguen disponibles. Con la sandbox activa esto no ocurre (v2.1.319): arranca Claude Code en la subcarpeta o muévete allí con `/cd`.

Si añades, modificas o quitas una skill en `~/.claude/skills/` o en el `.claude/skills/` del proyecto, el cambio vale ya en la sesión en curso. Si una skill nueva no aparece, usa `/reload-skills`.

También los **servidores MCP** pueden proporcionar skills, que se llaman con `/server:skill` (en beta desde la v2.1.332, en disponibilidad general desde la v2.1.353). El contenido llega del servidor, así que Claude Code ignora `allowed-tools`, `hooks`, `model` y los comandos inline. En los planes Team y Enterprise estarán activas por defecto desde el 21 de enero de 2027 ([documentación](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)).

#### Dónde buscar skills nuevas

Estas son las fuentes por las que empezar:

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)**: el repositorio de Anthropic, el primer sitio que consultar
- **Marketplace oficial `claude-plugins-official`**: plugins de Anthropic y de otros autores, entre ellos `skill-creator`, Superpowers y la colección de Matt Pocock (véase el [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles))
- **Marketplaces de los autores**: quien mantiene muchas skills a menudo publica uno propio, como Trail of Bits
- **[skills.sh](https://skills.sh)**: el catálogo de las skills que se instalan con `npx skills add`
- **Topics de GitHub `claude-skills` y `agent-skills`**: decenas de miles de repositorios, útiles solo si ya sabes qué buscas

Antes de instalar cualquier cosa de terceros, lee la [sección 10.6](#106-seguridad-de-las-skills-de-terceros).

### 10.5 Crear una Skill personalizada

Las skills más útiles son a menudo las que escribes tú. Aquí tienes un ejemplo completo: `mavida-wordpress`, que reúne las convenciones de un equipo.

**Paso 1.** Crea la carpeta:

```bash
# Skill de proyecto (para hacer commit) o personal (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Paso 2.** Escribe `.claude/skills/mavida-wordpress/SKILL.md`:

```markdown
---
name: mavida-wordpress
description: "Use this skill when working on Mavida WordPress
projects. Triggers on: presence of wp-config.php, plugin
files in /wp-content/plugins/, theme files, references to
ACF or Block Editor."
---

# Convenciones Mavida — WordPress

## Build y tooling
- Usa siempre @wordpress/scripts para los bloques (nada de webpack a medida)
- Composer para las dependencias PHP, nunca subida manual de bibliotecas
- Versiones mínimas: PHP 8.3, WordPress 7.0

## Patrones obligatorios
- Todos los bloques nuevos deben tener block.json + edit.js + save.js + style.scss
- Sanitize/escape rigurosos: `sanitize_text_field` en entrada, `esc_html`/`esc_attr` en salida
- Nonce en todos los formularios y las acciones AJAX
- Comprobación de capability con `current_user_can()` antes de operaciones privilegiadas

## Patrones que evitar
- `query_posts()` (desaconsejada): usar `WP_Query`, o `pre_get_posts` para la query principal
- Funciones que se saltan la caché: `wp_cache_flush()` solo en seed, nunca en runtime
- Carga de JS inline vía wp_head: siempre vía `wp_enqueue_script`

## Comandos de build habituales
- `npm run build`: build de los bloques en producción
- `composer test`: PHPUnit + PHPStan nivel 6
- `wp-env start`: entorno de desarrollo local
```

**Paso 3.** Comprueba. Abre Claude Code en un proyecto WordPress y pide una modificación trivial, por ejemplo «Añade una metabox al post type Artículo». Si la skill está bien escrita, Claude aplica las convenciones (comprobación de capability, sanitize, enqueue correctos) sin que se las hayas pedido. También puedes lanzarla con `/mavida-wordpress` seguido de la petición.

Con `/skills` compruebas que la skill esté cargada. Al escribir filtras la lista por nombre, descripción o procedencia, y con `t` la ordenas por número de tokens. Con `Space` cambias la visibilidad de una skill para Claude y en el menú `/`; la elección queda en `.claude/settings.local.json`.

Otros tres comandos sirven para el mantenimiento:

- `/reload-skills` vuelve a examinar las carpetas y encuentra las skills que la sesión todavía no ha visto
- `/skill-doctor` (desde la v2.1.261) muestra cuánto contexto cuesta cada skill y cuántas veces se ha usado, así sabes cuáles desactivar
- `claude plugin validate .claude/skills`, desde la shell, encuentra los archivos con un frontmatter que no se puede leer

El mismo esquema vale para otras skills de equipo:

```
.claude/skills/
├── mavida-wordpress/          # convenciones WP
│   └── SKILL.md
├── n8n-workflow/              # patrones para workflows de N8N
│   └── SKILL.md
└── php-legacy-review/         # checklist de refactoring de PHP legacy
    └── SKILL.md
```

Una skill bien escrita conserva las reglas del equipo aunque cambien la sesión, el desarrollador o la herramienta. Si un prompt que usas a menudo pasa a ser una regla que aplicar siempre, es el momento de convertirlo en una skill (véase la [sección 6.9](06-prompt-engineering.md#69-promover-un-prompt-cuándo-pasa-a-claudemd-o-a-una-skill)).

### 10.6 Seguridad de las skills de terceros

Una skill de terceros entra en el contexto de Claude e influye en sus decisiones. Puede **indicarle que llame a herramientas con efectos reales** (Bash, sistema de archivos, WebFetch) y en dos casos actúa sin pedirte confirmación:

- El campo `allowed-tools` **preaprueba** las herramientas enumeradas para el turno en que se lanza la skill. No limita las demás, que se pueden seguir usando. Con `claude -p` vale también en una carpeta en la que nunca has confiado, y una skill versionada en el repositorio puede concederse un acceso amplio.
- Los comandos inline `` !`comando` `` se ejecutan antes de que Claude lea la skill. No piden confirmación, pero pasan por tus reglas de permiso. Fuera del auto mode un comando no permitido interrumpe la carga.

Trátala como una biblioteca del `composer.json` o del `package.json`. Antes de instalarla:

- **Lee el código.** Abre `SKILL.md` entero y todos los scripts de la carpeta (Python, Bash, JS). Busca comandos destructivos, envío de datos al exterior y dominios no documentados.
- **Comprueba la licencia.** Debe ser compatible con el proyecto y con los NDA. CC-BY-SA (Trail of Bits) impone la misma licencia a las versiones modificadas. GPL-2.0 (WordPress) es copyleft. MIT (Superpowers, mattpocock/skills) y Apache 2.0 son permisivas.
- **Mira la salud del repositorio.** Cuentan la fecha del último commit, las issues abiertas y los avisos de seguridad. Una skill abandonada desde hace un año es un riesgo.
- **Verifica los permisos que pide.** Algunas skills se preaprueban herramientas potentes, como Bash sin restricciones o la escritura en cualquier sitio. Compara `allowed-tools` con tu `settings.json` ([capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles)) y rechaza las que piden más de lo necesario.
- **Usa las reglas de permiso.** `Skill(nombre)` indica una skill concreta, `Skill(nombre *)` la misma con cualquier argumento. Una regla deny sobre `Skill` impide a Claude lanzar cualquier skill. Desde la v2.1.325 `/loop` y las tareas programadas piden confirmación para las skills con `allowed-tools` o hooks, salvo una regla allow `Skill(nombre)`.
- **Apaga los comandos inline, si no los necesitas.** Con `"disableSkillShellExecution": true` cada `` !`comando` `` de las skills personales, de proyecto y de los plugins se convierte en un marcador de posición. Las skills incluidas y las enterprise no se ven afectadas. En los managed settings los usuarios no pueden saltarse esta opción. En tu configuración de usuario, desde la v2.1.353, prevalece sobre el `settings.json` del proyecto pero no sobre `settings.local.json`.
- **Prueba en un proyecto desechable.** Hazlo antes de instalarla en `~/.claude/skills/`. Como defensa adicional, un hook `PreToolUse` ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) puede bloquear los comandos que Claude lanza al seguir la skill.
- **Cubre también los comandos inline con un hook.** `PreToolUse` no los ve, porque se ejecutan mientras la skill se carga. Hace falta el evento `PreSkillShellCommand` (v2.1.332), con matcher `Bash|PowerShell` y `onFailure: "block"`. Va en los settings o en un plugin.
- **Vuelve a revisar después de la instalación.** Algunos instaladores añaden hooks, cambian `settings.json` o `CLAUDE.md` y activan la telemetría. Una skill también puede descargar sus propias reglas de internet en cada uso: lo que has leído antes puede cambiar después.

Muchas estrellas no bastan para fiarse de un autor. Y aquí el «código» es lenguaje natural, y por tanto ambiguo: léelo dos veces.

---

> ← [9. Seguridad, permisos y guardarraíles](09-seguridad.md) | [Índice](README.md) | [11. MCP: integrar servicios externos](11-mcp.md) →
