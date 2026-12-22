# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Workflows avanzados y consejos](15-workflows-avanzados.md) | [Índice](README.md) | [17. Conclusiones: por qué la CLI y no solo el chat](17-conclusiones.md) →

---

## 16. Los harness: Claude Code y los otros agentes de programación

En la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente) separamos dos cosas que en el lenguaje común acaban a menudo bajo la misma etiqueta: el **modelo**, que razona y produce texto, y el **harness**, es decir, el programa que le da acceso a los archivos, a la shell y a la web, y que gestiona el ciclo agéntico, el contexto y los permisos. Este capítulo parte de ahí y da un paso más: pone Claude Code junto a otros harness de programación y los compara con la misma vara de medir.

¿Por qué una comparación en un libro dedicado a Claude Code? Por tres razones prácticas. La primera es que el mismo modelo, metido en harness distintos, produce resultados distintos: cambian las herramientas disponibles, el modo en que se compacta el contexto, las confirmaciones que se piden, las instrucciones de sistema. Entender qué hace el harness ayuda a entender qué estás evaluando de verdad cuando juzgas «la IA». La segunda es que Claude Code no es la única elección sensata, y hay casos (modelos que no son de Anthropic, requisitos de open source, restricciones corporativas sobre los proveedores) en los que otra herramienta conviene más. La tercera es que muchos conceptos de este libro (instrucciones persistentes, skills, MCP, hooks, subagents) existen ya, con nombres y detalles distintos, también en los otros harness: saber reconocerlos hace tu trabajo más portable.

Una advertencia de método. Este es el capítulo más volátil del libro: productos, nombres de modelos, precios y funcionalidades cambian en cuestión de semanas. Cada dato recogido aquí se ha verificado en la documentación oficial de los respectivos fabricantes **en octubre de 2026**, y donde faltaba una confirmación oficial lo decimos explícitamente. Antes de tomar decisiones de compra, vuelve a comprobar las fuentes enumeradas en el [Anexo B](anexo-b-fuentes.md#anexo-b--fuentes).

>
> **Datos verificados el 30 de octubre de 2026.** Al cierre de esta edición se han vuelto a comprobar en la documentación oficial los nombres de los proveedores cloud a través de los cuales se usa Claude Code y, para Codex, los modelos OpenAI disponibles, la retirada de GPT-5.5, la ventana de contexto y los planes de ChatGPT con sus precios. Donde el texto no indica una fecha, la referencia es esta.
>

### 16.1 Criterios de comparación: el esquema común

Para que la comparación resulte legible, cada harness se describe con el mismo esquema de diez apartados.

1. **Modelos soportados**: solo los del fabricante o también de terceros, incluidos los modelos locales.
2. **Arquitectura**: código abierto o cerrado, licencia, lenguaje de implementación, modo de instalación.
3. **Ciclo agéntico, permisos y sandbox**: cómo decide el harness qué puede hacer sin preguntar, y si existe un aislamiento a nivel de sistema operativo.
4. **Herramientas nativas**: las herramientas que el modelo encuentra ya listas, sin extensiones.
5. **Extensibilidad**: instrucciones persistentes (`CLAUDE.md`, `AGENTS.md`), skills, plugins, hooks, MCP, subagents o equivalentes.
6. **UX**: terminal, extensiones para IDE, app de escritorio, web.
7. **Contexto y costes**: compactación, modalidades de acceso (suscripción, API key, créditos).
8. **Puntos fuertes**.
9. **Límites**.
10. **Para quién es adecuado**.

Dos precisiones. La primera: el esquema compara los harness, no los modelos. Decir «Codex es mejor que Claude Code» o lo contrario mezcla las dos cosas, porque una parte considerable del resultado depende del modelo elegido y del nivel de razonamiento configurado. La segunda: la seguridad tiene dos niveles distintos, que conviene mantener separados. Las **reglas de permiso** deciden cuándo el harness pide confirmación; la **sandbox** es un cercado impuesto por el sistema operativo, que vale también cuando el modelo ejecuta un comando que las reglas no habían previsto (un script de Python que abre archivos por su cuenta, por ejemplo). Un harness puede tener reglas excelentes y ninguna sandbox, y la diferencia cuenta cuando dejas al agente trabajar en autonomía.

### 16.2 Claude Code (Anthropic)

De Claude Code este libro lleva hablando quince capítulos, así que aquí el esquema sirve sobre todo para fijar los puntos de comparación, con remisiones a los capítulos en los que cada aspecto se trata a fondo.

**Modelos soportados.** Solo modelos Claude. El acceso pasa por una suscripción (Pro, Max, Ultra, Team, Enterprise), por una cuenta Console con API key, o por proveedores cloud: Amazon Bedrock, Claude Platform on AWS, Agent Platform de Google Cloud (antes Vertex AI; el nombre completo que le da Google es Gemini Enterprise Agent Platform) y Microsoft Foundry. La documentación sobre los gateways LLM es explícita: Anthropic no soporta el enrutamiento de Claude Code hacia modelos que no sean Claude a través de un gateway. El plan gratuito de claude.ai no incluye Claude Code. La elección del modelo y del nivel de effort se trata en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude) y en el [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir) (`opusplan`).

**Arquitectura.** Software propietario de código cerrado. El archivo de licencia del repositorio público `anthropics/claude-code` dice: "© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service". El repositorio contiene README, changelog, ejemplos y plugins, no el código del producto. Se instala como binario nativo (instalador oficial, Homebrew, WinGet, repositorios apt/dnf/apk, o bien npm, que instala de todos modos el mismo binario); el lenguaje de implementación no se declara en la documentación oficial. Los detalles están en el [capítulo 2](02-instalacion.md#2-instalación-y-configuración).

**Ciclo agéntico, permisos y sandbox.** Seis modos de permiso (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) y reglas `allow`/`ask`/`deny` por herramienta y patrón; las reglas `deny` valen en todos los modos, incluido `bypassPermissions`. Desde la v2.1.284 el auto mode (un clasificador que evalúa cada acción en segundo plano) es el modo inicial de las sesiones interactivas en el terminal y en VS Code, en todos los planes y proveedores, cuando nada establece otro modo. Existe además una sandbox a nivel de sistema operativo para los comandos de shell y sus procesos hijos: Seatbelt en macOS, bubblewrap en Linux y WSL2, con la red filtrada por un proxy externo y ningún dominio preautorizado; Windows nativo y WSL1 no están soportados por la sandbox. Todo el tema está en el [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles).

**Herramientas nativas.** La lista oficial es larga y cubre lectura y modificación de archivos (Read, Edit, Write, NotebookEdit), búsqueda, shell (Bash, PowerShell, Monitor para los procesos largos), web (WebFetch, WebSearch), subagents, lista de tareas, plan mode y worktrees, programación de tareas, skills y MCP, preguntas estructuradas al usuario. Un detalle que muestra cuánto trabaja el harness «bajo el capó»: en macOS, Linux y WSL, con el binario nativo (desde la v2.1.117; la instalación con npm no ha cambiado), las herramientas Glob y Grep no están activas por defecto y la búsqueda pasa por `find` y `grep` vía shell, ejecutados sobre versiones integradas de `bfs` y `ugrep`; si la herramienta Bash está denegada por los permisos, Glob y Grep vuelven a estar disponibles.

**Extensibilidad.** Es el área en la que Claude Code está más desarrollado: `CLAUDE.md` jerárquicos y Auto Memory ([capítulo 7](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory)), skills ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)), MCP ([capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)), subagents ([capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)), hooks ([capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)), plugins con marketplace ([capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles)) y, desde la v2.1.287, los mods: plugins con un módulo JavaScript o TypeScript que se ejecuta dentro de Claude Code y puede rediseñar su interfaz e interceptar llamadas a herramientas y prompts ([sección 14.8](14-plugins.md#148-mods-plugins-que-cambian-claude-code-desde-dentro)). El mapa de conjunto está en la [sección 14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa). Una novedad que afecta directamente a este capítulo: desde la v2.1.277 Claude Code lee `AGENTS.md` de forma nativa, pero por defecto **solo si no encuentra un `CLAUDE.md`** en el directorio de trabajo o por encima de él. Hablamos de ello en la sección 16.7.

**UX.** La CLI es la superficie completa; alrededor están la extensión para VS Code (instalable también en Cursor), el plugin para JetBrains (en beta), la app de escritorio (macOS y Windows; Linux en beta), Claude Code en la web y desde la app móvil de Claude, además de integraciones con Slack, GitHub Actions y GitLab CI/CD. La documentación precisa que todas las superficies se apoyan en el mismo motor. Para construir agentes propios está el Agent SDK (Python y TypeScript), que expone el mismo ciclo y las mismas herramientas.

**Contexto y costes.** Compactación manual y automática, `/context` para leer adónde va el presupuesto de tokens, ventanas de 1M de tokens en los modelos que las soportan: es el [capítulo 8](08-contexto.md#8-gestión-del-contexto). En el plano económico, a 30 de octubre de 2026 Pro cuesta 20 dólares al mes, Max 100 dólares al mes (5x el uso de Pro, cada cinco horas y cada semana), Ultra 200 dólares al mes (10x el uso de Pro a la semana, sin la ventana de cinco horas), y el uso vía API es por consumo; la tabla completa está en la [sección 2.1](02-instalacion.md#21-planes-compatibles).

**Puntos fuertes.** El sistema de extensión más completo y mejor integrado de los tres (hooks con muchos eventos, plugins y mods, subagents con model routing, Auto Memory); una sandbox de sistema operativo con control de red; un modelo de permisos granular y documentado; muchas superficies con un solo motor; la posibilidad de usarlo a través de los grandes proveedores cloud, lo que cuenta en las empresas con contratos ya en vigor.

**Límites.** Está ligado a los modelos Claude: si tu tarea funciona mejor con otro modelo, o si la empresa ha elegido otro proveedor, Claude Code no es la opción adecuada. El código es cerrado, así que no puedes inspeccionar el system prompt ni modificar el ciclo agéntico, y el comportamiento puede cambiar con una actualización sin que tú puedas ver por qué. La abundancia de mecanismos tiene un coste de aprendizaje real (lo demuestra la longitud de este libro). Por último, la sandbox no cubre Windows nativo.

**Para quién es adecuado.** Para quien ya ha elegido los modelos Claude y quiere la herramienta en la que Anthropic invierte primero; para los equipos que quieren estandarizar permisos, hooks y plugins; para quien necesita pasar del terminal al IDE y a la web sin cambiar de lógica.

### 16.3 OpenAI Codex

**Qué se entiende hoy por «Codex».** El nombre designa una familia de productos de OpenAI: la **Codex CLI** (el agente de programación de terminal, open source), la **extensión para IDE** (VS Code y Cursor, Windsurf, mientras que Xcode y JetBrains ofrecen integraciones propias en las que se elige Codex como agente), **Codex Cloud** (tareas ejecutadas en contenedores cloud a partir de un repositorio de GitHub, accesible desde `chatgpt.com/codex`) y la experiencia Codex dentro de la **app de escritorio de ChatGPT**: según las notas de la versión oficiales, la app Codex se integró en la app de escritorio de ChatGPT en julio de 2026. A esto se suman la code review en GitHub (`@codex review`), una GitHub Action y un SDK para TypeScript y Python. La documentación también ha cambiado de sitio: las direcciones `developers.openai.com/codex` hoy redirigen a `learn.chatgpt.com`. En esta sección nos concentramos en la CLI, que es el equivalente directo de Claude Code.

**Modelos soportados.** Con el acceso a través de ChatGPT, Codex usa los modelos de OpenAI. La documentación indica GPT-6 Astra como el modelo más capaz para el trabajo complejo en código, apps e investigación, GPT-6.1 Sol para el trabajo complejo, repetido y de larga duración a menor coste, GPT-6.1 Terra para escritura, comprensión visual y computer use, y GPT-6 Luna para tareas acotadas y de alto volumen; GPT-5.5 fue retirado de Codex para los accesos con ChatGPT el 14 de octubre de 2026 (las sesiones con API key no se ven afectadas). A diferencia de Claude Code, Codex admite **proveedores de terceros** vía configuración (`model_provider` en `config.toml`): entre los proveedores integrados están Ollama, LM Studio y Amazon Bedrock, y el flag `--oss` hace funcionar el agente sobre un modelo local. La restricción declarada es que un proveedor personalizado debe exponer un endpoint compatible con la Responses API de OpenAI: los endpoints solo Chat Completions no están soportados.

**Arquitectura.** La CLI es open source con licencia **Apache-2.0** en el repositorio `openai/codex`, escrita casi en su totalidad en **Rust**. En el mismo repositorio viven el SDK y el app server; la documentación declara en cambio **no open source** la extensión para IDE y Codex Cloud. Se instala con el script oficial, con npm (`@openai/codex`), con Homebrew o descargando los binarios de las releases de GitHub.

**Ciclo agéntico, permisos y sandbox.** El modelo de seguridad combina dos ejes: el **modo de sandbox** (`read-only`, `workspace-write`, `danger-full-access`) y la **política de aprobación** (`on-request`, `never`, o una configuración granular). En las carpetas bajo control de versiones el valor por defecto es `workspace-write` con aprobaciones `on-request`: el agente lee, modifica archivos y lanza comandos dentro del workspace, y pide confirmación para salir de él; en las carpetas sin control de versiones arranca en solo lectura. La red está **desactivada por defecto** en la sandbox local (se habilita en la configuración), mientras que Codex Cloud tiene el acceso a Internet activo por defecto, configurable por dominio. La sandbox es a nivel de sistema operativo en las tres plataformas: Seatbelt en macOS, bubblewrap en Linux y WSL2, una sandbox nativa dedicada en Windows. Los directorios `.git`, `.agents` y `.codex` se mantienen en solo lectura incluso dentro de las raíces escribibles. El flag `--yolo`, alias de `--dangerously-bypass-approvals-and-sandbox`, quita tanto la sandbox como las confirmaciones: es el equivalente conceptual de `bypassPermissions`, con las mismas advertencias de la [sección 9.5](09-seguridad.md#95-modos-peligrosos). Existe también un revisor automático de las solicitudes de aprobación (`auto_review`), conceptualmente cercano al auto mode de Claude Code.

**Herramientas nativas.** La documentación no ofrece una lista única de las herramientas; de las referencias de configuración y de los hooks resultan la shell, `apply_patch` para las modificaciones de archivos, `view_image`, `update_plan` para el plan, `spawn_agent` para los subagents, la búsqueda web (por defecto sobre un índice en caché mantenido por OpenAI, en modo live con `--search`) y las herramientas de los servidores MCP. La decisión de modificar los archivos mediante parches en lugar de mediante sustitución de cadenas es una de las diferencias de diseño más visibles respecto a Claude Code.

**Extensibilidad.** Codex tiene hoy un conjunto de mecanismos muy parecido al de Claude Code, y en algunos casos con nombres idénticos.

- **`AGENTS.md`** es el archivo de instrucciones persistentes: uno global en `~/.codex/`, y luego uno por cada nivel desde la raíz del repositorio hasta el directorio actual, concatenados de modo que las instrucciones más cercanas prevalezcan. Existe un `AGENTS.override.md` que tiene precedencia, el total está limitado a 32 KiB por defecto y `/init` genera el esqueleto.
- **Configuración** en `~/.codex/config.toml` y, para los proyectos de confianza, en `.codex/config.toml`; el mismo archivo vale para CLI, IDE y app de escritorio.
- **MCP** como cliente, con servidores STDIO y Streamable HTTP (`codex mcp add`). El comando que exponía Codex como servidor MCP fue eliminado en septiembre de 2026 en favor del app server.
- **Skills** en formato `SKILL.md`, declaradamente basadas en el estándar abierto Agent Skills, buscadas en `.agents/skills` (desde el repositorio hasta el directorio actual) y en `$HOME/.agents/skills`; se invocan con el prefijo `$`.
- **Hooks** con eventos que quien ha leído el [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code) reconoce enseguida: `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` y otros.
- **Subagents** activos por defecto, con agentes personalizados definidos en archivos TOML (`~/.codex/agents/`, `.codex/agents/`) y tres agentes integrados (`default`, `worker`, `explorer`).
- **Plugins** que agrupan skills, servidores MCP y hooks, con marketplace.

Hay incluso un comando `/import` que, según la documentación, lleva a Codex la configuración, los proyectos y los chats de Claude Code o Cursor. El camino inverso existe también en Claude Code, donde `/import codex` ([sección 3.2](03-primer-proyecto.md#32-paso-2-inicializa-el-proyecto)) trae a la sesión los archivos de instrucciones, servidores MCP, comandos, subagents y skills configurados para Codex (y hace lo mismo con Gemini CLI y Cursor), con `--dry-run` para ver en vista previa qué se importaría sin escribir nada: una señal clara de lo mucho que los dos productos se siguen de cerca, y de lo poco que cuesta ya pasar de uno al otro.

**UX.** La CLI tiene una TUI con un amplio conjunto de slash commands (`/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`, `/agent`), el modo no interactivo `codex exec` para scripts y CI, la posibilidad de adjuntar imágenes y de pasar una sesión a la app de escritorio con `/app`. El comando `/review` ejecuta una code review sobre cambios sin commit, sobre un commit o respecto a una rama base, sin tocar el working tree.

**Contexto y costes.** `/compact` resume la conversación para liberar tokens y la compactación automática se dispara según umbrales configurables. La página de la API de los modelos indica para GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra y GPT-6 Luna una ventana de contexto de 1,05 millones de tokens y una salida máxima de 128K. En el plano económico, Codex está incluido en todos los planes de ChatGPT, con diferencias sustanciales: en los planes Free (0 dólares) y Go (8 dólares al mes) está limitado a GPT-6 Luna en la app de escritorio; Plus (20 dólares al mes) abre web, CLI, IDE e iOS; Pro parte de 100 dólares al mes (con niveles de 200 y 500) y actualmente no tiene la ventana de cinco horas, aunque se mantienen los límites semanales del plan; Business cuesta 20 dólares por usuario al mes con facturación anual. Los límites de Plus se expresan como estimaciones de mensajes por ventana de cinco horas, muy variables según el modelo, y se pueden comprar créditos adicionales. Con una API key se paga por consumo, pero se pierden las funciones cloud (code review en GitHub, Slack y similares). Un detalle que no hay que pasar por alto: ChatGPT Work y Codex comparten el mismo presupuesto de uso.

**Puntos fuertes.** CLI open source, legible y modificable; sandbox de sistema operativo también en Windows nativo, con la red cerrada por defecto; apertura a proveedores de terceros y a modelos locales; un ecosistema de extensiones ya comparable al de Claude Code y alineado con estándares compartidos (`AGENTS.md`, Agent Skills, MCP); la integración con la suscripción a ChatGPT que muchos ya tienen.

**Límites.** La mejor experiencia sigue ligada a los modelos de OpenAI y al login de ChatGPT; los proveedores externos deben hablar la Responses API. Las partes no open source (extensión para IDE, cloud) y la fusión con la app de ChatGPT hacen que el perímetro del producto sea menos nítido de lo que sugiere el repositorio. El ritmo de cambio es altísimo: solo en el mes de septiembre de 2026 la documentación registra la retirada de un modelo, la eliminación del modo servidor MCP y un app server declarado experimental y no soportado en producción. Los límites de uso de los planes son estimaciones y no cuotas fijas.

**Para quién es adecuado.** Para quien ya tiene una suscripción a ChatGPT o trabaja con los modelos de OpenAI; para quien quiere un harness open source con una sandbox seria; para los equipos en Windows que quieren aislamiento sin pasar por WSL; para quien quiere dejar abierta la puerta a los modelos locales.

### 16.4 OpenCode

**Quién lo desarrolla.** OpenCode se presenta como "the open source coding agent". El repositorio oficial, indicado por la documentación de `opencode.ai`, es `anomalyco/opencode`; el sitio atribuye el proyecto a **Anomaly** (en los términos de servicio la sociedad es Anomaly Innovations, Inc., con sede en San Francisco), y la antigua dirección `sst/opencode` redirige al repositorio actual. Atención a la homonimia: el repositorio `opencode-ai/opencode`, un proyecto distinto escrito en Go, está archivado y su README explica que el desarrollo continuó con el nombre **Crush**, a cargo del autor original y del equipo de Charm. Cuando se busca documentación conviene por tanto partir siempre de `opencode.ai`.

**Modelos soportados.** Es el punto en el que OpenCode más se distingue: es **agnóstico respecto al proveedor**. Usa el AI SDK y el catálogo Models.dev para soportar más de 75 proveedores, más modelos locales a través de Ollama, LM Studio y llama.cpp. Se puede acceder con la suscripción ChatGPT Plus/Pro y con GitHub Copilot. Con Claude la situación es distinta: la documentación explica que existen plugins para usar una suscripción Claude Pro/Max dentro de OpenCode, que **Anthropic lo prohíbe explícitamente** y que esos plugins se eliminaron en la versión 1.3.0; para usar Claude en OpenCode hace falta por tanto una API key. El equipo ofrece además dos servicios opcionales: **OpenCode Zen**, una selección de modelos probados con pago por consumo, y **OpenCode Go**, una suscripción de bajo coste para modelos de programación abiertos (en octubre de 2026, 10 dólares al mes, o 40 para el nivel Go Plus, con límites expresados en dólares por modelo).

**Arquitectura.** Licencia **MIT**, lenguaje principal **TypeScript**. La arquitectura es cliente/servidor: al lanzar `opencode` arrancan una TUI y un servidor, y la TUI es solo uno de los clientes posibles. `opencode serve` inicia un servidor HTTP headless con especificación OpenAPI 3.1, a partir de la cual se genera un SDK. Se instala con el script oficial, con los gestores de paquetes de Node (npm, Bun, pnpm, Yarn), Homebrew, Scoop, Chocolatey, Docker y otros.

**Ciclo agéntico, permisos y sandbox.** OpenCode organiza el trabajo en **agentes primarios**, entre los que se cambia con Tab: **Build** (todas las herramientas activas, el valor por defecto) y **Plan** (pensado para análisis y planificación, con las modificaciones de archivos y la shell configuradas en "ask"). Las autorizaciones se configuran por herramienta con tres valores, `allow`, `ask` y `deny`, con patrones para los comandos de shell (por ejemplo `"git *": "allow"` y `"rm *": "deny"`) y reglas distintas para cada agente. Lo que hay que saber es el valor por defecto: por admisión de la propia documentación, **la mayoría de los permisos es `allow`**. Las excepciones son el acceso a directorios externos al proyecto y el `doom_loop` (la misma llamada a una herramienta repetida tres veces con entrada idéntica), que piden confirmación, y los archivos `.env`, bloqueados por defecto. La página de los permisos no describe ninguna sandbox a nivel de sistema operativo: no hemos encontrado en la documentación oficial un mecanismo equivalente a Seatbelt o bubblewrap. En la práctica OpenCode se apoya en las reglas de permiso, y quien quiera aislamiento tiene que procurárselo por su cuenta (contenedor, VM, usuario dedicado).

**Herramientas nativas.** `bash`, `read`, `write`, `edit` (sustitución exacta de cadenas), `apply_patch`, `grep`, `glob`, `todowrite`, `webfetch`, `websearch` (disponible con los proveedores del equipo de OpenCode o habilitando mediante variables de entorno un servicio de búsqueda externo), `skill`, `question` para hacer preguntas al usuario, y una herramienta `lsp` experimental para consultar los language servers. Los subagents integrados son **General** (acceso completo, para tareas de varios pasos y trabajo en paralelo), **Explore** (solo lectura, para explorar el código) y **Scout** (solo lectura, para documentación externa y dependencias); se invocan también a mano con `@`.

**Extensibilidad.**

- **`AGENTS.md`** es el archivo de instrucciones, en la raíz del proyecto y en `~/.config/opencode/AGENTS.md`; `/init` lo genera. Por **compatibilidad con Claude Code**, si falta `AGENTS.md` OpenCode lee `CLAUDE.md`, y consulta también `~/.claude/CLAUDE.md`; el comportamiento se desactiva con la variable `OPENCODE_DISABLE_CLAUDE_CODE`. El campo `instructions` de `opencode.json` añade otros archivos, incluso con glob o URL.
- **Configuración** en `opencode.json` (o `.jsonc`), con varios niveles que se fusionan: global, de proyecto, gestionado por la organización.
- **Skills** en formato `SKILL.md`, buscadas en `.opencode/skills`, pero también en `.claude/skills` y `.agents/skills` (y en los correspondientes directorios globales): las skills escritas para Claude Code funcionan sin conversiones, al menos en lo que respecta al formato.
- **Agentes personalizados** como archivos Markdown en `.opencode/agents/` o en la configuración JSON.
- **MCP** locales y remotos, con OAuth gestionado automáticamente; la documentación advierte de que los servidores MCP pesan en el contexto, citando como ejemplo el de GitHub.
- **Plugins** como módulos JavaScript/TypeScript que se enganchan a los eventos (ejecución de herramientas, modificaciones de archivos, permisos, sesiones) y pueden añadir herramientas personalizadas. Es el equivalente de los hooks de Claude Code, pero en forma de código en lugar de comandos configurados.

**UX.** TUI de terminal como superficie principal (en Windows la documentación recomienda WSL), app de escritorio en beta para macOS, Windows y Linux, una interfaz web local (`opencode web`), extensión para VS Code, Cursor, Windsurf y VSCodium (en la práctica abre `opencode` en un terminal dividido y le pasa la selección actual), modo no interactivo con `opencode run`. Las sesiones se pueden compartir con un enlace público, y la conversación se sincroniza en los servidores de OpenCode: por eso compartir es manual por defecto y se puede desactivar. `/undo` y `/redo` deshacen también las modificaciones de archivos, pero solo dentro de un repositorio Git.

**Contexto y costes.** Compactación automática activa por defecto cuando el contexto se llena, con una opción para podar las salidas antiguas de las herramientas. El coste depende por completo del proveedor elegido: OpenCode en sí es gratuito, pagas el modelo (API key, suscripción compatible, Zen o Go).

**Puntos fuertes.** Libertad de elección del modelo, incluidos los locales y los abiertos; licencia MIT y arquitectura cliente/servidor que se presta a la integración programática; compatibilidad declarada con las convenciones de Claude Code (`CLAUDE.md`, `.claude/skills`), que rebaja el coste de una prueba; plugins escritos en TypeScript con acceso a muchos eventos.

**Límites.** Valores por defecto permisivos y ausencia de una sandbox documentada: para trabajar en autonomía sobre código importante hay que configurarlo con cuidado o confinarlo en un entorno aislado. La calidad del resultado depende mucho del modelo elegido, y la libertad de elección desplaza hacia ti el trabajo de evaluación que en otros casos hace el fabricante. Sin acceso con la suscripción a Claude. Algunas funciones útiles están apagadas por defecto (integración LSP y formatter) o son experimentales (la herramienta `lsp`), y la búsqueda web depende del proveedor; la app de escritorio sigue en beta. Por último, la documentación contiene alguna incoherencia entre páginas (por ejemplo sobre el comportamiento del agente Plan), señal de un proyecto que se mueve deprisa.

**Para quién es adecuado.** Para quien quiere un harness open source e independiente del proveedor; para quien usa modelos abiertos o locales por razones de coste, privacidad o soberanía de los datos; para quien quiere comparar varios modelos en la misma tarea con la misma herramienta; para quien tiene que integrar un agente en un producto propio vía HTTP.

### 16.5 Tabla comparativa

La tabla resume las secciones anteriores. Celdas breves por necesidad: los detalles, y las excepciones, están en el texto.

| Criterio | Claude Code | OpenAI Codex (CLI) | OpenCode |
|---|---|---|---|
| **Fabricante** | Anthropic | OpenAI | Anomaly |
| **Modelos** | Solo Claude (también vía Bedrock, Google Cloud, Foundry) | OpenAI; proveedores terceros con Responses API; locales con `--oss` | 75+ proveedores, locales; Claude solo con API key |
| **Código** | Cerrado, propietario | Apache-2.0, Rust (IDE y cloud cerrados) | MIT, TypeScript |
| **Permisos** | 6 modos, reglas allow/ask/deny, auto mode | Sandbox + política de aprobación, auto review | allow/ask/deny por herramienta y agente; por defecto casi todo allow |
| **Sandbox del SO** | macOS, Linux/WSL2; no Windows nativo | macOS, Linux/WSL2, Windows nativo | No documentada |
| **Herramientas nativas** | Archivos, búsqueda, shell, web, subagents, lista de tareas, programación, skills, MCP | Shell, `apply_patch`, `update_plan`, `spawn_agent`, búsqueda web, MCP | `bash`, `read`/`write`/`edit`, `grep`/`glob`, web, `skill`, `lsp` experimental |
| **Instrucciones** | `CLAUDE.md`, o `AGENTS.md` en su ausencia | `AGENTS.md` jerárquico | `AGENTS.md`; `CLAUDE.md` como fallback |
| **Extensiones** | Skills, MCP, hooks, subagents, plugins, mods | Skills, MCP, hooks, subagents, plugins | Skills, MCP, plugins TS, agentes custom |
| **Superficies** | CLI, VS Code, JetBrains, escritorio, web, móvil | CLI, IDE, app ChatGPT, cloud | TUI, escritorio, IDE vía terminal, servidor HTTP |
| **Contexto/compactación** | Manual y automática, `/context`, ventanas de 1M de tokens | `/compact`, automática con umbrales configurables | Automática por defecto, poda de las salidas de las herramientas |
| **Acceso** | Pro, Max, Ultra, Team, Enterprise, API | Planes ChatGPT, API key | Gratuito; pagas el proveedor |
| **Ideal para** | Quien usa Claude y quiere el ecosistema más completo | Quien usa ChatGPT o quiere open source con sandbox | Quien quiere libertad de modelo |

### 16.6 El resto del panorama

Claude Code, Codex y OpenCode no están solos: a su alrededor se mueve un mercado abarrotado, en el que cada mes alguien nace, cambia de nombre, es adquirido o cierra. Lo que sigue no es una clasificación, sino un mapa razonado de los harness que en octubre de 2026 tienen un peso real, con una línea sobre qué hacen, cómo se distribuyen y a quién pueden servir.

**Los grandes proveedores cloud.**

- **Antigravity CLI y Gemini CLI (Google)**: el 19 de mayo de 2026 Google anunció el paso de Gemini CLI, open source con licencia Apache 2.0, a Antigravity CLI (comando `agy`), escrita en Go, orientada a los flujos multiagente y no open source. Desde el 18 de junio de 2026 Gemini CLI ya no atiende a las cuentas de consumo (gratuitas, Google AI Pro y Ultra), mientras que sigue actualizada para los clientes de Gemini Code Assist Standard y Enterprise, para los proyectos de Google Cloud y para quien usa claves API de pago; el repositorio sigue disponible con licencia Apache 2.0. Es el caso de manual de cómo un harness abierto puede convertirse, para muchos usuarios, en un producto cerrado.

- **GitHub Copilot CLI**: disponible para todos los suscriptores de Copilot (Pro, Pro+, Business, Enterprise) desde el 25 de febrero de 2026, con licencia propietaria. Ofrece plan mode, autopilot, subagents especializados, MCP, plugins y skills en Markdown, y permite elegir entre modelos de varios fabricantes (en el lanzamiento Claude, GPT y Gemini). Con el prefijo `&` delega el trabajo al Copilot coding agent en la nube, que comparte el mismo harness. Tiene sentido sobre todo para quien ya vive dentro de GitHub.

- **Kiro CLI (AWS)**: evolución de la Amazon Q Developer CLI, lanzada el 17 de noviembre de 2025 junto con el IDE Kiro, orientado al desarrollo guiado por especificaciones. Soporta agentes personalizados, MCP y, desde la versión 2.0, modo headless para la CI/CD y Windows nativo. Producto comercial por suscripción, en el lanzamiento basado en modelos Claude con selección automática (Auto). Natural para los equipos que ya están en AWS.

**IDE-first.**

- **Cursor CLI (Anysphere, hoy SpaceX)**: lleva al terminal el agente del editor Cursor, con modos Plan y Ask, hooks, MCP y el paso de una sesión local a un Cloud Agent con el prefijo `&`. Producto cerrado; desde agosto de 2026 Cursor forma parte de SpaceX, y el primer fruto declarado es la línea de modelos Grok: habrá que seguirlo para entender cómo cambiará la política sobre los modelos.

- **Amp (Amp Inc.)**: nacido dentro de Sourcegraph y convertido en sociedad independiente en diciembre de 2025. En 2026 abandonó las extensiones para editores para apostar solo por la CLI, después reconstruida desde cero. Una decisión tajante que dice mucho sobre dónde ven algunos fabricantes el futuro de los agentes.

- **Cline**: extensión para VS Code y JetBrains, CLI (versión 2.0 desde febrero de 2026) y app Kanban para orquestar varios agentes, todo open source con licencia Apache 2.0. Desde mayo de 2026 el núcleo del harness es un SDK reutilizable (`@cline/sdk`). Modelo BYOK con más de 200 modelos soportados: es la elección de quien quiere pagar al proveedor del modelo y no al harness.

- **Kilo Code (Anaconda)**: extensiones para VS Code y JetBrains y CLI con licencia MIT, gateway hacia más de 500 modelos. En julio de 2026 fue adquirido por Anaconda, que prometió mantener abierto lo que hoy es abierto.

**Open source de la comunidad.**

- **goose**: agente genérico con CLI y app de escritorio, nacido en Block y donado a la Agentic AI Foundation de la Linux Foundation, la misma que custodia MCP y AGENTS.md (repositorio transferido en abril de 2026). Open source, multimodelo; interesante para quien busca una gobernanza neutral más que un producto.

- **Crush (Charm)**: agente de terminal con una interfaz TUI muy cuidada, sesiones múltiples, integración LSP y MCP, decenas de proveedores incluidos modelos locales vía Ollama y llama.cpp. La licencia es FSL-1.1-MIT, es decir, código disponible que pasa a ser MIT después de un periodo de tiempo: no es open source en sentido estricto. Todavía en versión 0.x.

- **Warp**: terminal convertido en «entorno de desarrollo agéntico». En abril de 2026 el cliente pasó a ser open source (AGPL v3, con el framework de UI bajo MIT). Puede alojar también agentes de terceros como Claude Code y Codex.

- **Aider**: el pionero del pair programming de terminal, Apache 2.0, con mapa del repositorio y commits de Git automáticos. El repositorio sigue recibiendo commits, pero la última release publicada se remonta a agosto de 2025 (v0.86.0): sigue siendo válido, pero ya no sigue el ritmo de los demás.

**Laboratorios de investigación y fabricantes de modelos.**

- **Qwen Code (Alibaba)**: nacido como fork de Gemini CLI y desarrollado de forma autónoma, licencia Apache 2.0. Pensado para los modelos Qwen pero compatible con las API de OpenAI, Anthropic y Gemini y con modelos locales. Útil para quien trabaja con modelos open weight.

- **Mistral Vibe**: CLI open source (Apache 2.0) de Mistral, publicada en diciembre de 2025 junto con el modelo Devstral 2: entre las herramientas de este mapa es la única de un fabricante europeo.

- **DeepSeek Harness (`dsh`)**: el harness open source de DeepSeek, licencia MIT, en TypeScript, con una arquitectura en la que cada parte, ciclo agéntico incluido, es un plugin sustituible desde la configuración (lo usamos como ejemplo en la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente)). Se arranca con `npx @deepseek-ai/dsh web`, que abre una interfaz web local, y trabaja con los modelos de DeepSeek pero también con los de otros proveedores. Está declaradamente en *developer preview*, con cambios incompatibles anunciados, y su nota de seguridad es explícita: ninguna auditoría, uso recomendado en una máquina virtual desechable o en un contenedor. Más que una herramienta para el trabajo diario, es un harness excelente para estudiar y extender.

Junto a las herramientas está además la investigación. **Harness²** de Google Research (Apache 2.0, Python) no es un agente para usar, sino un framework que mejora automáticamente el harness de un agente, trabajando sobre ocho componentes como system prompt, skills y plugins sin modificar los pesos del modelo, y que usa OpenCode o Codex como ejecutores; el README precisa que no es un producto oficial de Google. Lo citamos porque indica una dirección: si el harness cuenta tanto como el modelo, optimizarlo se convierte a su vez en una tarea que confiar a los agentes.

Una noticia merece recordarse aunque se refiera a una ausencia: **Roo Code**, fork de Cline que llegó a los tres millones de instalaciones, cerró extensión, cloud y router el 15 de mayo de 2026, archivando el repositorio; el equipo indica como alternativas Cline y Zoo Code, un fork nacido de la comunidad. Es un recordatorio concreto del riesgo que se corre al atar el propio flujo de trabajo a un único harness.

Este cuadro está actualizado a octubre de 2026 y envejecerá deprisa: antes de adoptar una de estas herramientas conviene verificar su licencia, los modelos soportados y el estado del proyecto en el sitio del fabricante.

### 16.7 Cómo elegir

Después de tres fichas y un panorama, la tentación es buscar al ganador. No lo hay, y el motivo es el de la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente): una buena parte del resultado la pone el modelo, y los tres harness de este capítulo se están acercando tan rápidamente (mismos estándares, mismos nombres de eventos, comandos de importación recíproca) que las diferencias funcionales de hoy pueden desaparecer en la próxima release. Las diferencias estructurales, en cambio, tienden a quedarse. Conviene razonar sobre esas.

**Cuándo otro harness conviene más que Claude Code.**

- **Quieres o debes usar modelos que no son de Anthropic.** Es el caso más claro: Claude Code no los soporta y Anthropic no soporta el enrutamiento hacia modelos que no sean Claude. Si tu trabajo va mejor con un modelo de OpenAI, Codex es la elección natural; si quieres poder cambiar de modelo libremente, o usar modelos abiertos, OpenCode.
- **Necesitas un harness open source.** Para poder inspeccionarlo, modificarlo, someterlo a auditoría o distribuirlo dentro de un producto, Claude Code queda descartado de entrada; Codex CLI y OpenCode no.
- **Restricciones de datos o de red.** Si el código no debe salir de la red corporativa, la combinación de un harness abierto con un modelo local (OpenCode, o bien Codex con `--oss`) es la única de las tres configuraciones que puede funcionar sin un proveedor cloud. Evalúa con honestidad, eso sí, la diferencia de calidad entre un modelo local y un modelo de frontera en tu tarea concreta.
- **Restricciones de proveedor.** Si la empresa ya tiene un contrato con OpenAI, o se ha estandarizado en ChatGPT, el coste marginal de Codex puede ser cero. Vale también lo contrario: si el contrato es con AWS, Google Cloud o Azure, Claude Code vía Bedrock, Google Cloud o Foundry evita un proveedor más.
- **Windows nativo con aislamiento.** Hoy Codex documenta una sandbox en Windows nativo, Claude Code no.

**Cuándo Claude Code sigue siendo la elección más sólida.** Si ya usas los modelos Claude, si necesitas hooks, plugins y subagents maduros y bien documentados, si quieres una sandbox con control de la red sin montarla tú, si trabajas en varias superficies (terminal, IDE, web) con la misma configuración. Y es, obviamente, la herramienta para la que este libro te ha preparado.

**Usar más de uno es normal.** Nada impide tener dos harness instalados: uno principal para el trabajo diario y un segundo para los casos en que hace falta un modelo distinto, para una segunda opinión en code review, o simplemente para comprobar si un problema depende del modelo o del harness. El coste real no es la instalación: es mantener dos configuraciones. Y aquí es donde entran en juego las instrucciones portables.

**Instrucciones portables: `AGENTS.md` y `CLAUDE.md`.** `AGENTS.md` es el archivo de instrucciones que leen de forma nativa Codex y OpenCode, y en octubre de 2026 también Claude Code (desde la v2.1.277). Las reglas, sin embargo, no son idénticas, y conviene conocerlas antes de reorganizar un repositorio. Resumiendo:

- Claude Code, por defecto, lee `AGENTS.md` **solo cuando no encuentra ningún `CLAUDE.md`**; un ajuste permite leer los dos. No lee `AGENTS.override.md` ni la carpeta `.agents/`. Cuando existen ambos archivos, la documentación recomienda importar `@AGENTS.md` dentro de `CLAUDE.md` (la sintaxis de los imports está en la [sección 7.5](07-memoria.md#importar-archivos-con-la-sintaxis-path)) y desaconseja en Windows el atajo del enlace simbólico entre los dos archivos.
- Codex concatena los `AGENTS.md` desde la raíz del repositorio hasta el directorio actual, da precedencia a `AGENTS.override.md` y trunca el total a 32 KiB por defecto.
- OpenCode lee `AGENTS.md` y recurre a `CLAUDE.md` si el primero falta.

Una estrategia razonable para un repositorio usado con varios harness: las instrucciones compartidas (stack, comandos, convenciones, reglas inviolables) en `AGENTS.md`; un `CLAUDE.md` breve que importa `@AGENTS.md` y añade solo lo que es específico de Claude Code (por ejemplo la referencia a skills, hooks o subagents del proyecto). El mismo razonamiento vale para las skills: Codex declara basarse en el estándar abierto Agent Skills, OpenCode usa el mismo formato `SKILL.md` y lee también `.claude/skills`, así que una skill bien escrita tiene buenas probabilidades de viajar. La cautela es obligada, porque los campos del frontmatter y los mecanismos de invocación no coinciden del todo, y una skill que invoca herramientas específicas de un harness no funcionará en los demás.

**La lección operativa.** Elige el harness como elegirías un editor o un sistema de build: en función de las restricciones (modelos, licencia, datos, plataforma, contratos), no en función del último anuncio. Prueba la herramienta en tus tareas reales, con el modelo que vas a usar de verdad, antes de sacar conclusiones; desconfía de las comparaciones que no dicen qué modelo y qué nivel de razonamiento se han usado. E invierte en las cosas que sobreviven al cambio de herramienta: instrucciones claras y versionadas, tests que hacen de guardarraíl ([sección 9.7](09-seguridad.md#97-los-tests-como-guardarraíl-de-corrección)), servidores MCP que cualquier harness puede usar. Son estas, más que la elección del agente, las que determinan la calidad del trabajo que obtienes.

---

> ← [15. Workflows avanzados y consejos](15-workflows-avanzados.md) | [Índice](README.md) | [17. Conclusiones: por qué la CLI y no solo el chat](17-conclusiones.md) →
