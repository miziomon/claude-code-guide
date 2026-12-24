# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Epílogo](epilogo.md) | [Índice](README.md) | [Anexo B — Fuentes](anexo-b-fuentes.md) →

---

## Anexo A — Glosario

Términos recurrentes en la guía y en el ecosistema de Claude Code. Cada entrada remite a la sección que trata el tema.


**Agente (agentic)**: Sistema de IA que, además de producir texto, realiza acciones (comandos, modificaciones de archivos, llamadas a API). Claude Code es un agente; el chat clásico, no. En concreto, es el modelo más el harness que lo rodea (véase la entrada Harness).

**Agent SDK**: Biblioteca de Python y TypeScript con el mismo ciclo agéntico de Claude Code: herramientas, permisos, sesiones, hooks. Sirve para incorporar un agente en una aplicación propia. Con una suscripción a Claude consume los límites del plan, como la CLI. Para los productos destinados a terceros, salvo aprobación, Anthropic exige una API key. Desde el 7 de octubre de 2026 Max, Ultra y Team incluyen créditos API mensuales, que también valen para el SDK. Véanse las secciones 15.7 y 15.13.

**Agent Teams**: Función experimental que se activa con la variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Varias instancias de Claude trabajan juntas, con una lista de tareas compartida y un buzón en el que se escriben directamente. Cada sesión tiene un único equipo implícito, al que Claude añade un teammate llamando a la herramienta `Agent` con un parámetro `name`. Los subagents, en cambio, solo informan a quien los ha lanzado. Véase la sección 12.7.

**Agent view**: Pantalla que se abre con `claude agents` y muestra todas las sesiones en segundo plano: las que están trabajando, las que esperan una respuesta y las que han terminado. Desde ahí inicias sesiones nuevas y entras en las existentes. Véase la sección 15.13.

**Agentic engineering**: Etiqueta propuesta por Andrej Karpathy en febrero de 2026 para el trabajo de quien dirige y supervisa agentes en lugar de escribir el código. Comprende harness, loop y graph engineering. El vibe coding es otra cosa: es un estilo. Véase la sección 1.7.

**AGENTS.md**: Archivo de instrucciones persistentes para agentes de programación, leído por OpenAI Codex y por OpenCode. Claude Code lo lee desde la v2.1.277, por defecto solo si no encuentra un `CLAUDE.md`. Véase la sección 16.7.

**AI app builder**: Servicio web que crea una aplicación a partir de una descripción, la muestra en vista previa y la publica en su propia infraestructura. Lovable, Bolt y v0 son de este tipo. Véase la sección 1.2.

**Auto-allow**: Opción de la sandbox que aprueba sin preguntar la mayoría de los comandos ejecutados dentro de ella. Desde la v2.1.325 está desactivada por defecto; desde la v2.1.345 no tiene efecto en auto mode. Véase la sección 9.8.

**Auto-compact**: Compactación automática, que arranca cuando la conversación se acerca al umbral. El umbral depende de la *ventana de auto-compact*: 400.000 tokens por defecto en los modelos con 1M nativo. Se cambia con `/autocompact`, con el flag `--autocompact` o con `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; el valor se guarda para cada modelo. `DISABLE_AUTO_COMPACT=1` la desactiva y deja disponible `/compact`. Véase la sección 8.5.

**Auto Memory**: Memoria persistente que Claude escribe por su cuenta durante las sesiones: correcciones, preferencias, descubrimientos sobre el proyecto. El `CLAUDE.md`, en cambio, lo escribes tú. Está en `~/.claude/projects/<project>/memory/`, con un índice (`MEMORY.md`) y los topic files, que se cargan cuando hacen falta. Se gestiona con `/memory`. Véase la sección 7.7.

**Auto mode**: Modo de permiso en el que un segundo modelo, el classifier, revisa las acciones en tu lugar y bloquea las arriesgadas. Las lecturas y las modificaciones en el directorio de trabajo normalmente pasan sin revisión. Desde la v2.1.284 las sesiones interactivas arrancan así, si no has configurado otra cosa. Se desactiva con `disableAutoMode`. Reduce las confirmaciones, no garantiza la seguridad. Véase la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

**Chain of Thought (CoT)**: Técnica de prompt engineering que pide al modelo que razone paso a paso antes de responder. Ayuda en las tareas de varias fases, como el debugging y las decisiones de arquitectura. En los modelos con el thinking siempre activo conviene subir antes el effort. Véase el capítulo 6.

**Checkpoint y rewind**: En cada prompt que inicia un turno, Claude Code guarda los archivos modificados por sus herramientas de edición. Con `/rewind` (alias `/checkpoint` y `/undo`) o `Esc Esc` con la entrada vacía restauras el código, la conversación o ambos. Los archivos que solo han tocado comandos Bash no se registran: Git sigue siendo necesario. Véanse las secciones 4.5 y 15.9.

**Ciclo agéntico (agentic loop)**: La repetición de recogida del contexto, acción con las herramientas y verificación del resultado, hasta terminar la tarea. Es el motor de todo harness. Véase la sección 1.6.

**Classifier**: Modelo separado que en auto mode revisa las acciones antes de que se ejecuten. Bloquea las que van más allá de la petición, tocan infraestructura no reconocida o parecen guiadas por contenido hostil. Tras tres bloqueos seguidos, o veinte en la sesión, el auto mode se suspende y Claude Code vuelve a pedir confirmación. Véase la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

**`.claude/rules/`**: Carpeta de reglas en Markdown, un tema por archivo. Una regla sin frontmatter se carga al inicio. Con el campo `paths:` entra en el contexto solo cuando Claude trabaja en archivos que coinciden. Las reglas válidas para todos los proyectos van en `~/.claude/rules/`. Véase la sección 7.5.

**CLAUDE.md**: Archivo Markdown con el contexto persistente del proyecto: stack, convenciones, comandos, reglas. Claude Code lo lee en cada sesión. Véase el capítulo 7.

**CLI (Command Line Interface)**: Interfaz de línea de comandos. La herramienta `claude` se usa desde el terminal en lugar de desde el navegador.

**Cloud scheduled task (antes rutina)**: Configuración guardada con prompt, repositorio y conectores, que se ejecuta en la infraestructura en la nube de Anthropic incluso con el equipo apagado. Se inicia a una hora fijada, vía API o por eventos de GitHub. Se crea con `/schedule` (alias `/routines`), desde la app de escritorio o desde claude.ai/code/routines. Normalmente trabaja en auto mode y actúa en tu nombre. Está en research preview. Véase la sección 15.13.

**Code Mode**: Modo experimental, desactivado por defecto, en el que Claude escribe código JavaScript que llama a varias herramientas en un solo paso (desde la v2.1.323). Véase la sección 16.2.

**Compactación (compaction)**: Sustitución del historial por un resumen que conserva las decisiones y el contexto clave. Se lanza con `/compact`, y puedes indicar qué conservar. Si no lo haces tú, arranca sola (véanse las entradas Auto-compact e Idle compaction). Véase la [sección 8.5](08-contexto.md#85-compresión-compact-y-clear).

**Context engineering**: Trabajo sobre *qué* información poner en la ventana en cada turno: system prompt, herramientas, archivos leídos, historial, memoria. El prompt engineering, en cambio, se ocupa de *cómo* formular la petición. En Claude Code pasa por `CLAUDE.md`, Auto Memory, compactación y subagents. Véanse las secciones 1.7 y 6.4.4 y el capítulo 8.

**Effort**: Nivel de esfuerzo del modelo en el razonamiento y en el uso de las herramientas: `low`, `medium`, `high`, `xhigh`, `max`, según el modelo. Se fija con `/effort`, con `--effort` o, solo para la sesión, con `Shift+↑` y `Shift+↓`. El nivel se guarda para cada modelo. Véase la sección 4.5.

**Extended thinking**: Razonamiento que el modelo desarrolla en un bloque separado antes de responder. Está siempre activo en Fable, en Haiku 5.5 y, a partir de la 5.5, en Opus y Sonnet. Se regula con el effort o, para un solo turno, con la palabra `ultrathink`, que lo lleva a `xhigh`. Para leer sus resúmenes, configura `showThinkingSummaries: true`. Véase el capítulo 6.

**Few-shot prompting**: Técnica que enseña un estilo o un formato con dos o más ejemplos antes de la petición. Es útil cuando el resultado es difícil de describir con palabras. Véase el capítulo 6.

**Goal (`/goal`)**: Comando que fija una condición de finalización. Claude trabaja, turno tras turno, hasta que un evaluador (normalmente Haiku) la juzga alcanzada o imposible. Es la forma más simple de loop engineering. Véase la sección 15.12.

**Graph engineering**: Término surgido en julio de 2026 y usado con varias acepciones. En el libro designa el diseño de una red de agentes y de loops que se controlan entre sí: quién verifica a quién y dónde interviene una persona. Véase la sección 1.7.

**Guardarraíl**: Restricción que vive *fuera* del modelo y limita sus acciones, decida lo que decida el modelo. En Claude Code las capas son cinco: sandbox, permisos, hooks, modos de permiso y revisión humana. El principio común es que el generador no se valida a sí mismo. Véase la sección 9.1.

**Handoff**: Traspaso del trabajo entre sesiones, agentes o personas, con un documento que lo resume. Es también el nombre de la skill de Matt Pocock que escribe ese documento. Véase la [sección 10.3.6](10-skills.md#1036-mattpocockskills).

**Harness (agentic harness)**: El software alrededor del modelo que proporciona las herramientas, ejecuta las llamadas, aplica los permisos y gestiona el contexto. Claude Code, OpenAI Codex y OpenCode son harness. Véanse la sección 1.6 y el capítulo 16.

**Harness engineering**: Trabajo sobre el entorno del agente (herramientas, permisos, verificaciones, instrucciones) para que un error cometido una vez no se repita. El término se difunde en febrero de 2026. Véanse las secciones 1.6 y 1.7.

**Headless mode**: Ejecución no interactiva con el flag `-p`: Claude recibe un prompt, produce la salida y termina. Se usa en CI/CD y en los scripts. Véase la sección 15.7.

**Hook**: Acción que se dispara sola ante un evento de Claude Code, como `PreToolUse` o `SessionStart`. Puede ser un comando, una petición HTTP, un prompt, un subagent o una herramienta MCP. Sirve para validar, registrar, añadir contexto o bloquear. Si un hook falla, normalmente la acción pasa: para bloquearla hace falta `"onFailure": "block"`. Los hooks de un Mod son otra cosa (sección 14.8). Véase el capítulo 13.

**Hope coding**: Lanzar peticiones genéricas a la IA esperando que adivine, sin dar contexto, restricciones ni formato. Véase el capítulo 6.

**IDE con agente**: Editor de código con un agente integrado, como Copilot en VS Code, Grok Build (antes Cursor) y Devin Desktop (antes Windsurf). Véase la sección 1.2.

**Idle compaction (compactación en reposo)**: Compactación que se dispara cuando una conversación de más de 200.000 tokens lleva casi una hora parada, antes de que caduque la caché. Está activa por defecto y se desactiva desde `/config`. Véase la sección 8.5.

**JSON-RPC**: Protocolo de texto, basado en JSON, para llamadas a procedimientos remotos. MCP lo usa para todos los mensajes entre cliente y servidor.

**Loop engineering**: Diseño de un ciclo que trabaja sin ti en cada turno: qué lo inicia, qué prompt sigue, qué condición verificable lo detiene. En Claude Code las piezas son `/loop`, `/schedule`, los workflows dinámicos y `/goal`. Véase la sección 1.7.

**LSP (Language Server Protocol)**: Protocolo con el que los editores reciben diagnósticos, definiciones y referencias del código. En Claude Code `LSP` es también la herramienta que da a Claude la misma información. Un plugin puede incluir servidores LSP en el archivo `.lsp.json`. Véanse las secciones 1.6 y 14.1.

**Managed settings**: Configuración distribuida por la organización, con la precedencia más alta: usuarios, proyectos y flags no pueden saltársela. Algunas claves, como `allowManagedPermissionRulesOnly`, solo tienen efecto desde aquí. Véase la sección 9.8.

**Marketplace**: Índice de plugins instalables, normalmente un repositorio Git, que se registra con `/plugin marketplace add`. El oficial de Anthropic es `claude-plugins-official`, ya registrado; `claude-community` y `claude-code-plugins` están obsoletos. Además hay marketplaces de terceros, que Anthropic no revisa, y privados. Véase la [sección 14.4](14-plugins.md#144-plugin-marketplace).

**MAX_THINKING_TOKENS**: Variable de entorno que fija un presupuesto de tokens para el thinking. Los modelos recientes usan el razonamiento adaptativo e ignoran los valores distintos de cero: en ellos se regula el effort. Véase la [sección 8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo).

**MCP (Model Context Protocol)**: Protocolo abierto, publicado por Anthropic en noviembre de 2024, que conecta una aplicación de IA (host) con datos y herramientas externas. Es cliente-servidor y se basa en JSON-RPC 2.0. Los servidores locales se comunican vía stdio; los remotos, vía Streamable HTTP. Las primitivas son tres: tools, resources y prompts. Véase el capítulo 11.

**MCP server**: Proceso que expone herramientas, recursos o prompts a un host compatible, escrito en un lenguaje para el que exista un SDK. Suele ser local para el uso personal y remoto para los equipos. Véase el capítulo 11.

**MCP tool**: Función expuesta por un servidor MCP, con un nombre, una descripción y un esquema JSON de los argumentos. Es la primitiva más usada. Véase la sección 11.2.

**MEMORY.md**: Índice de la Auto Memory de un proyecto. Al inicio Claude Code lee las primeras 200 líneas, o 25 KB. Los topic files que enumera se cargan solo cuando hacen falta. Véase la sección 7.10.

**Meta-prompting**: Pedir a la IA que escriba el prompt que se usará en una sesión posterior. Es útil para las tareas nuevas o complejas. Véase el capítulo 6.

**Mod**: Plugin con un módulo JavaScript o TypeScript ejecutado dentro de Claude Code (desde la v2.1.287). Puede observar, reescribir o gestionar los eventos, y añadir paneles, bandas y comandos. Se ejecuta con tus permisos, sin sandbox, y puede aprobar una llamada antes de que se te pregunte. Véase la sección 14.8.

**Native installer**: Método de instalación oficial: un comando `curl` o PowerShell, sin Node.js, con actualización automática. Véase el capítulo 2.

**OAuth**: Protocolo de autenticación usado en el primer arranque de `claude`: se abre el navegador, inicias sesión con tu cuenta y la sesión sigue siendo válida. También lo usan muchos servidores MCP remotos.

**Panel of Experts (Mesa redonda)**: Técnica de prompt engineering que simula una discusión entre expertos con puntos de vista distintos. Sirve para sacar a la luz los pros y los contras de una decisión, más que para obtener una síntesis. Véase la sección 6.4.3.

**Permission mode**: Modo que establece cuántas confirmaciones pide Claude Code. Son seis: `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` y `bypassPermissions`. Se cambia con `Shift+Tab`, con `--permission-mode` o con la opción `defaultMode`. Véanse la [sección 9.1](09-seguridad.md#91-los-guardarraíles-de-claude-code-defensa-en-profundidad) y la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

**Plan Mode**: Modo en el que Claude explora el proyecto y propone un plan. Las modificaciones de archivos quedan bloqueadas hasta que lo apruebas, pero un comando de shell todavía puede cambiar alguno. Se activa con `/plan` o con `Shift+Tab`. Véase el capítulo 5.

**Plugin**: Paquete que reúne skills, subagents, comandos, hooks, servidores MCP y LSP. Se instala desde un marketplace con `/plugin install` o `claude plugin install`. Véanse el capítulo 14 y la entrada Mod.

**PostToolUse**: Evento de hook que se dispara **después** de la ejecución de una herramienta. No puede anular la acción, pero puede registrarla, acortar la salida o iniciar otras operaciones, como un lint. Véanse los ejemplos B, C y F en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**PreCompact**: Evento de hook que se dispara **antes** de la compactación, manual o automática. Puede guardar el transcript o bloquear la operación. Véase el Ejemplo E en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**PreSkillShellCommand**: Evento de hook que se dispara antes de los comandos de shell incorporados en una skill (v2.1.332). `PreToolUse` no los ve: para detener los comandos peligrosos hacen falta ambos. Véase la [sección 13.3](13-hooks.md#133-eventos-del-ciclo-de-vida).

**PreToolUse**: Evento de hook que se dispara **antes** de la ejecución de una herramienta. Puede bloquearla (exit 2, con el motivo en stderr) o modificar sus argumentos. Es el más usado para las reglas de seguridad, pero no el único que bloquea: véase la tabla de la [sección 13.3](13-hooks.md#133-eventos-del-ciclo-de-vida).

**Prompt cache**: Mecanismo que conserva entre un turno y otro la parte inicial e invariable del prompt. Releerla cuesta normalmente el 10% del precio de entrada, y todavía menos en los modelos más recientes. Dura 5 minutos o una hora, según el tipo de acceso y la opción `promptCacheTtl`. Véase la [sección 8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo).

**Prompt engineering**: Trabajo sobre la formulación de las peticiones a un modelo. Los ingredientes son cuatro (contexto, tarea, restricciones, formato de salida), más el rol, opcional. Véase el capítulo 6.

**Prompt injection**: Ataque en el que instrucciones maliciosas, ocultas en archivos, comentarios o respuestas de servicios externos, intentan manipular a la IA. Véase la [sección 9.6](09-seguridad.md#96-prompt-injection).

**Remote Control**: Función que conecta claude.ai/code o la app móvil a una sesión que sigue ejecutándose en tu máquina. Se inicia con `claude remote-control`, `claude --remote-control` o `/remote-control`. Hacen falta una suscripción y el equipo encendido. Véase la sección 15.13.

**REPL (Read-Eval-Print Loop)**: Ciclo interactivo en el que escribes y el programa ejecuta y muestra el resultado. La sesión de Claude Code funciona así.

**REVIEW.md**: Archivo con las reglas de revisión del equipo, en la raíz del repositorio. Lo lee `/code-review`, en la versión que está en la rama por defecto de `origin`. Véase la sección 4.5.

**Sandbox**: Restricciones que el sistema operativo impone a los comandos de shell y a sus procesos hijos: en qué archivos pueden escribir, a qué dominios pueden llegar. Está desactivada hasta que la activas con `/sandbox`. Usa Seatbelt en macOS y bubblewrap en Linux y WSL2; en Windows nativo no existe. Desde la v2.1.341 oculta también las credenciales más comunes. Limita los daños de un error, pero no es una frontera de seguridad. Véase la sección 9.8.

**Sesión**: Conversación con Claude Code, con un contexto y un historial propios. Se puede retomar incluso después de un reinicio.

**Sesión en la nube**: Sesión que se ejecuta en una máquina virtual de Anthropic y continúa con el portátil cerrado. Trabaja sobre un clon del repositorio de GitHub; en algunos casos `claude --cloud` sube una copia del repositorio local. Con `claude --teleport` la devuelves al terminal. Véase la sección 15.13.

**SessionStart**: Evento de hook que se dispara al iniciar o retomar una sesión, y después de `/clear` o de una compactación. Sirve para añadir contexto, como la rama actual. Véase el Ejemplo D en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**`/ship` y `/steward`**: Skills incluidas que llevan adelante una pull request. `/ship` la abre, la revisa y corrige la CI y los comentarios; `/steward` vigila una pull request ya abierta. El merge te corresponde a ti. Véase la sección 15.13.

**Skill**: Carpeta con un archivo `SKILL.md` y, si los hay, sus recursos. Claude la carga cuando la descripción coincide con la tarea, o la lanzas tú con `/nombre-skill`. Las *skills bundled*, como `/code-review` y `/loop`, vienen incluidas en Claude Code. Otras llegan de plugins y servidores MCP. Véase el capítulo 10.

**Slash command**: Comando que empieza por `/` dentro de una sesión, como `/init` o `/compact`. Los flags de arranque, en cambio, empiezan por `--`. Véase el capítulo 4.

**Streamable HTTP**: Transporte MCP para los servidores remotos. Cada mensaje es un POST hacia un único endpoint; la respuesta es un objeto JSON o un stream SSE. En Claude Code se registra con `--transport http`. El antiguo HTTP+SSE está obsoleto. Véase la sección 11.2.

**Subagent**: Instancia de Claude con un contexto separado, lanzada con la herramienta `Agent` para una búsqueda o una tarea concreta. Devuelve a la sesión principal solo un resumen. Por defecto trabaja en segundo plano. Véase el capítulo 12.

**Token**: Unidad de medida del texto para un modelo: unos 2,5 caracteres en inglés con los modelos a partir de Opus 4.7, algo más con los anteriores. Los costes de la API se calculan sobre los tokens de entrada y de salida.

**Tool search**: Mecanismo, activo por defecto, que al inicio carga solo los nombres de las herramientas MCP. Claude recupera el esquema completo con `ToolSearch` cuando le hace falta. Se regula con `ENABLE_TOOL_SEARCH` y con el campo `alwaysLoad`. Véase la sección 11.7.

**Tool use**: El mecanismo de la API con el que el modelo pide ejecutar una herramienta (bloque `tool_use`) y recibe el resultado (bloque `tool_result`). Véase la sección 1.6.

**Transcript**: El registro completo de una sesión: mensajes, respuestas y salidas de las herramientas. La compactación lo sustituye, en el contexto, por un resumen; un hook `PreCompact` puede guardar antes una copia. Véase el Ejemplo E en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**UserPromptSubmit**: Evento de hook que se dispara cuando envías un mensaje. Puede añadir contexto o bloquear el prompt antes de que llegue al modelo. Véase la [sección 13.3](13-hooks.md#133-eventos-del-ciclo-de-vida).

**Vibe coding**: Estilo de desarrollo en el que describes con palabras qué debe hacer el programa y la IA escribe el código. Véase la sección 1.7.

**Workflow dinámico y Ultracode**: Script que Claude escribe y ejecuta en segundo plano para hacer trabajar en paralelo a decenas de subagents. Se inicia con la palabra `ultracode` en un prompt, con el interruptor Ultracode de `/effort` o con comandos listos como `/deep-research`. `/workflows` muestra su progreso. Consume muchos más tokens que una conversación normal. Véase la sección 15.11.

**Workspace trust**: Aviso con el que una sesión interactiva te pregunta si confías en una carpeta nueva. Si aceptas, los hooks y la configuración del repositorio pueden ejecutar comandos en tu equipo. Con `-p` el aviso no aparece. Véase la [sección 9.6](09-seguridad.md#96-prompt-injection).

**Worktree**: Checkout separado de un repositorio Git, en una rama propia. `claude -w <nombre>` inicia una sesión en un worktree, de modo que varias sesiones paralelas no se sobrescriban los archivos. Véase la sección 15.13.

**WSL2 (Windows Subsystem for Linux)**: Entorno Linux integrado en Windows 10 y 11. En Windows hace falta para usar la sandbox. Véase el capítulo 2.

---

> ← [Epílogo](epilogo.md) | [Índice](README.md) | [Anexo B — Fuentes](anexo-b-fuentes.md) →
