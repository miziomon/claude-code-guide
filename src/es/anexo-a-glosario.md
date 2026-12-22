# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Epílogo](epilogo.md) | [Índice](README.md) | [Anexo B — Fuentes](anexo-b-fuentes.md) →

---

## Anexo A — Glosario

Términos recurrentes en la guía y en el ecosistema de Claude Code, útiles como referencia rápida.


**Agente (agentic)**: Sistema de IA capaz de ejecutar acciones en el mundo real (comandos, modificaciones de archivos, llamadas a API), no solo de producir texto. Claude Code es un agente, a diferencia del chat clásico. En concreto, un agente es el modelo más el harness que lo rodea (véase la entrada Harness).

**Agent SDK**: Biblioteca de Python y TypeScript que expone el mismo ciclo agéntico de Claude Code (herramientas, permisos, sesiones, hooks) para incorporar un agente en una aplicación propia. Con una suscripción a Claude, el SDK consume los límites del plan como la CLI; la obligación de API key para los productos destinados a terceros, anunciada en la primavera de 2026, está suspendida desde el 15 de junio de 2026, y desde el 7 de octubre de 2026 Max y Team incluyen créditos API mensuales que también se pueden gastar en el SDK. Véase la sección 15.13.

**Agent Teams**: Función experimental de Claude Code (requiere la variable de entorno `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) en la que varias instancias independientes de Claude se ejecutan de forma concurrente en sesiones separadas, coordinadas por una lista de tareas compartida y por un buzón en el que los teammates se escriben directamente. Desde la v2.1.178 cada sesión tiene un único equipo implícito, al que Claude añade un teammate cuando llama a la herramienta `Agent` con un parámetro `name`. Se distingue de los subagents, que solo informan al agente que los ha lanzado. Véase la sección 12.7.

**Agent view**: Pantalla que se abre con `claude agents` y que reúne las sesiones en segundo plano, divididas entre las que están trabajando, las que esperan una respuesta y las que han terminado; desde ahí inicias sesiones nuevas y te conectas a las existentes. Véase la sección 15.13.

**Agentic engineering**: Etiqueta paraguas propuesta por Andrej Karpathy en febrero de 2026 para el trabajo de quien orquesta y supervisa agentes en lugar de escribir el código; comprende harness, loop y graph engineering. No hay que confundirla con el vibe coding, que es un estilo. Véase la sección 1.7.

**AGENTS.md**: Archivo de instrucciones persistentes para agentes de programación, leído por OpenAI Codex y por OpenCode. Claude Code lo lee desde la v2.1.277, pero solo si no hay `CLAUDE.md`. Véase el capítulo 16.

**Auto-compact**: Compactación automática de la conversación cuando se acerca al límite de la ventana de contexto, con el mismo mecanismo de `/compact`. El umbral se regula con `/autocompact` (guardado como `autoCompactWindow`), con el flag `--autocompact` o con `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; `DISABLE_AUTO_COMPACT=1` la desactiva, pero deja disponible `/compact`. Véase la sección 8.5.

**Auto Memory**: Memoria persistente que Claude Code alimenta por su cuenta durante las sesiones (introducida en la v2.1.32, gestionable con `/memory` desde la v2.1.59). A diferencia de `CLAUDE.md`, escrito por el usuario, Auto Memory la escribe el modelo: acumula aprendizajes, patrones y correcciones recurrentes del proyecto. Vive en `~/.claude/projects/<project>/memory/` y está organizada en un índice (`MEMORY.md`) más topic files cargados bajo demanda.

**Auto mode**: Permission mode en el que un modelo separado, el classifier, revisa las acciones antes de la ejecución y bloquea las que van más allá de la petición o parecen arriesgadas, mientras que las lecturas y las modificaciones en el directorio de trabajo pasan sin prompt. Desde la v2.1.284 es el modo con el que arrancan las sesiones interactivas cuando ninguna configuración elige otro; se apaga con `disableAutoMode`. Reduce los prompts, no garantiza la seguridad. Véase la [sección 9.5](09-seguridad.md#95-modos-peligrosos), que también describe el auto mode.

**Chain of Thought (CoT)**: Técnica de prompt engineering que pide explícitamente al modelo «razonar paso a paso» antes de responder, en lugar de producir directamente la conclusión. Obliga a explicitar los pasos lógicos y mejora la precisión en tareas complejas (debugging, decisiones de arquitectura, problemas de varias fases).

**Checkpoint y rewind**: Red de seguridad de Claude Code: en cada prompt se guarda un checkpoint de los archivos modificados por las herramientas de edición, y `/rewind` (alias `/checkpoint` y `/undo`) o `Esc Esc` con la entrada vacía restauran el código, la conversación o ambos. No registra los cambios hechos con comandos Bash y no sustituye al control de versiones. Véanse las secciones 4.5 y 15.9.

**Ciclo agéntico (agentic loop)**: La secuencia, repetida hasta concluir la tarea, de recoger el contexto, actuar con las herramientas y verificar el resultado. Es el motor de todo harness. Véase la sección 1.6.

**Classifier**: Modelo separado que, en auto mode, revisa cada acción antes de la ejecución y bloquea las que van más allá de la petición, tocan infraestructura no reconocida o parecen guiadas por contenido hostil leído durante el trabajo. No ve los resultados de las herramientas; tras tres bloqueos seguidos o veinte en la sesión, el auto mode se suspende y Claude Code vuelve a pedir confirmación. Véase la [sección 9.5](09-seguridad.md#95-modos-peligrosos).

**`.claude/rules/`**: Carpeta de reglas modulares en Markdown, un tema por archivo, explorada recursivamente. Una regla sin frontmatter se carga al inicio como `.claude/CLAUDE.md`; con el campo `paths:` entra en el contexto solo cuando Claude trabaja en archivos que coinciden. Las reglas personales válidas para todos los proyectos van en `~/.claude/rules/`. Véase la sección 7.5.

**CLAUDE.md**: Archivo Markdown en la raíz del proyecto que contiene contexto persistente: stack, convenciones, comandos, reglas. Se lee automáticamente en cada sesión.

**CLI (Command Line Interface)**: Interfaz de línea de comandos. La herramienta `claude` se usa desde el terminal en lugar de desde el navegador.

**Compactación (compaction)**: Sustitución del historial de la conversación por un resumen que conserva las decisiones y el contexto clave, para liberar la ventana sin perder el hilo. Se lanza a mano con `/compact`, incluso con una indicación sobre qué priorizar, o se dispara sola cerca del límite (véase la entrada Auto-compact). Véase la [sección 8.5](08-contexto.md#85-compresión-compact-y-clear).

**Context engineering**: Disciplina que Anthropic define como el conjunto de estrategias para seleccionar y mantener el conjunto óptimo de tokens durante la inferencia: no *cómo* formular la petición, sino *qué* información (system prompt, herramientas, archivos leídos, historial, memoria) poner en la ventana en cada turno. El término se afianza en junio de 2025; en Claude Code se concreta en `CLAUDE.md`, Auto Memory, compactación y delegación a los subagents. Véanse las secciones 1.7 y 6.4.4 y el capítulo 8.

**Effort**: Nivel de esfuerzo del modelo en el razonamiento y en el uso de las herramientas (`low`, `medium`, `high`, `xhigh`, `max`, según el modelo), que equilibra velocidad, coste y profundidad. Se fija con `/effort` o con el flag `--effort`; desde la v2.1.251 el nivel se guarda para cada modelo. En los modelos recientes sustituye a `MAX_THINKING_TOKENS` como palanca principal. Véase la sección 4.5.

**Extended thinking**: Razonamiento que el modelo desarrolla en un bloque separado antes de responder, la versión nativa del Chain of Thought. En Opus 5.5, Sonnet 5.5, Haiku 5.5 y en los modelos Fable está siempre activo y no se puede apagar; en Claude Code se gobierna con el effort (`/effort`) y, solo para el turno actual, con la palabra clave `ultrathink`, mientras que `Ctrl+O` despliega el razonamiento en la interfaz. Véase la [sección 6.6](06-prompt-engineering.md#66-los-modelos-de-la-generación-5-qué-quitar-de-los-prompts-y-qué-añadir).

**Few-shot prompting**: Técnica que enseña el estilo o el formato deseado proporcionando dos o más ejemplos antes de la petición propiamente dicha. Especialmente eficaz para la voice consistency (FAQ, microcopy) y para reproducir formatos estructurados que cuesta describir con palabras.

**Goal (`/goal`)**: Comando que fija una condición de finalización: Claude sigue trabajando, turno tras turno, hasta que un evaluador (normalmente Haiku) la juzga alcanzada o imposible. Es la forma más simple de loop engineering. Véase la sección 15.12.

**Graph engineering**: Término surgido en julio de 2026, todavía frágil y usado con varias acepciones. En el libro designa el diseño de una red de agentes y de loops que se controlan entre sí, en la que se decide quién verifica a quién y en qué punto interviene un ser humano. Véase la sección 1.7.

**Guardarraíl**: Restricción determinista que vive *fuera* del modelo y limita las acciones de Claude con independencia de lo que el modelo «decida». No es una sugerencia en el system prompt (optativa): es una puerta aguas abajo de la decisión. En Claude Code los guardarraíles se estratifican en cuatro niveles: permisos declarativos (`settings.json`), hooks programáticos (`PreToolUse`), modos de ejecución (Plan Mode, `--dangerously-skip-permissions`) y revisión humana. El principio de calibración común: el generador no se valida a sí mismo. Véase el capítulo 9 para el tratamiento completo.

**Harness (agentic harness)**: La capa de software alrededor del modelo que proporciona las herramientas, ejecuta las llamadas, aplica los permisos y gestiona el contexto, transformando el modelo en un agente operativo. Claude Code, OpenAI Codex y OpenCode son harness. Véanse la sección 1.6 y el capítulo 16.

**Harness engineering**: Trabajo sobre el entorno en el que opera el agente (herramientas, permisos, verificaciones, instrucciones persistentes) para que un error cometido una vez no se repita. El término se consolida en febrero de 2026, con Mitchell Hashimoto y con un informe de OpenAI. Véanse las secciones 1.6 y 1.7.

**Headless mode**: Ejecución no interactiva mediante el flag `-p`. Claude recibe un prompt, produce una salida y sale. Se usa para CI/CD y automatizaciones.

**Hook**: Script (bash, HTTP, prompt, agent o herramienta MCP) configurado en `settings.json` que intercepta eventos del ciclo de vida de Claude Code: `PreToolUse`, `PostToolUse`, `SessionStart`, `UserPromptSubmit` y otros. Se usa para validar, registrar en el log, inyectar contexto o bloquear operaciones. Distinto del Subagent (ejecuta trabajo delegado) y de la Skill (enriquece el contexto del agente principal): un Hook actúa **alrededor** del agente principal sin formar parte de él. Para el tratamiento completo véase el capítulo 13. No hay que confundirlo con los hooks de un Mod, funciones ejecutadas dentro de Claude Code (sección 14.8).

**Hope coding**: Antipatrón del prompt engineering: lanzar peticiones genéricas a la IA «esperando» que adivine lo que queríamos, sin especificar contexto, restricciones ni formato de salida. Produce resultados aleatorios y contrasta con el *Vibe coding consciente* (véase la entrada Vibe coding), basado en prompts estructurados.

**JSON-RPC**: Protocolo de comunicación textual (basado en JSON) para llamadas a procedimientos remotos. Es la capa base sobre la que MCP empaqueta todos sus mensajes entre cliente y servidor. Define petición, respuesta y notificación con un formato estandarizado.

**Loop engineering**: Diseño del ciclo que trabaja sin intervención humana turno a turno: el disparador, la generación del prompt siguiente y una condición de parada verificable por una máquina. El nombre se difunde en junio de 2026 con un artículo de Addy Osmani; en Claude Code las piezas son `/loop`, `/schedule`, los workflows dinámicos y `/goal`. Véase la sección 1.7.

**LSP (Language Server Protocol)**: Protocolo con el que los editores obtienen de un language server diagnósticos, definiciones y referencias del código. En Claude Code `LSP` es también el nombre de la herramienta de lectura que ofrece a Claude la misma información, y un plugin puede llevar consigo servidores LSP declarados en `.lsp.json`. Véanse la [sección 1.6](01-claude-code.md#16-modelo-y-harness-qué-convierte-un-modelo-en-un-agente) y la [sección 14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa).

**Managed settings**: Configuración distribuida por la organización (archivo `managed-settings.json` del sistema, perfiles MDM o políticas, server-managed settings desde la consola de claude.ai) con la precedencia más alta, que ningún usuario, proyecto o flag puede saltarse. Algunas claves, como `allowManagedPermissionRulesOnly` o `allowManagedHooksOnly`, solo tienen efecto desde aquí. Véase la sección 9.8.

**Marketplace**: Índice publicado de plugins instalables, normalmente un repositorio Git con una estructura esperada, que se registra con `/plugin marketplace add`. Hay tres de Anthropic (el oficial `claude-plugins-official`, añadido por sí solo en el primer arranque, el de la comunidad y el de demostración), marketplaces de terceros no revisados por Anthropic y marketplaces privados de la organización. Véase la [sección 14.4](14-plugins.md#144-plugin-marketplace).

**MAX_THINKING_TOKENS**: Variable de entorno que fija un presupuesto de tokens para el extended thinking. Ya no es la palanca principal para contener los tokens de salida: Fable, Sonnet 5 y posteriores, Haiku 5.5 y Opus 4.7 y posteriores usan siempre el razonamiento adaptativo e ignoran los valores distintos de cero, y en Opus 5.5, Sonnet 5.5, Haiku 5.5 y Fable ni siquiera `0` apaga el thinking. En estos modelos se regula el effort con `/effort` (véase la entrada Effort). Véase la [sección 8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo).

**MCP (Model Context Protocol)**: Protocolo abierto, liberado como open source por Anthropic en noviembre de 2024, que estandariza la forma en que una aplicación de IA (host) se conecta a fuentes de datos y herramientas externas. Modelo cliente-servidor basado en JSON-RPC 2.0; transporte vía stdio (local) o Streamable HTTP (remoto), mientras que el antiguo HTTP+SSE está obsoleto. La revisión actual de la especificación, 2026-07-28, hace el protocolo stateless y elimina el handshake `initialize`. Tres primitivas: tools, resources, prompts. Véase el capítulo 11 para el tratamiento completo.

**MCP server**: Proceso que implementa el protocolo MCP y expone una o más funcionalidades (tools, resources, prompts) a un host de IA compatible. Puede escribirse en cualquier lenguaje para el que exista un SDK (Python, TypeScript, Java, C#, Rust, Kotlin, Swift). Normalmente local (stdio) para integraciones personales, alojado (Streamable HTTP) para integraciones de equipo.

**MCP tool**: Una de las tres primitivas de un servidor MCP: función invocable expuesta por un servidor. Tiene nombre, descripción textual legible por la IA y esquema JSON de los argumentos. Cuando el modelo decide llamarla, el host envía una petición `tools/call` JSON-RPC al servidor. Es la primitiva más usada en los servidores MCP personalizados.

**MEMORY.md**: Archivo índice de la Auto Memory de un proyecto, situado en `~/.claude/projects/<project>/memory/`. Se carga en cada sesión (límite de ~200 líneas, ~25 KB), enumera y describe los topic files de la carpeta, que luego se cargan bajo demanda cuando su contenido es relevante.

**Meta-prompting**: Técnica de prompt engineering que consiste en pedir a la propia IA que escriba el prompt que se usará en una sesión posterior. Patrón: el modelo, en el papel de «Expert Prompt Engineer», analiza especificaciones en bruto, hace preguntas de aclaración y produce un prompt final estructurado. Útil para tareas nuevas o complejas que merecen una formalización.

**Mod**: Plugin que contiene un módulo JavaScript o TypeScript ejecutado dentro del proceso de Claude Code (desde la v2.1.287). Sus funciones, llamadas hooks como las de la configuración pero distintas de ellas, reciben los eventos (llamadas a las herramientas, prompts, dibujo de la interfaz) y pueden observarlos, reescribirlos o responder en su lugar: añaden paneles, bandas sobre el prompt y comandos, y redibujan partes de la interfaz, pero no la petición de permiso. Se ejecuta con los permisos del usuario y sin sandbox. Véase la sección 14.8.

**Native installer**: Método de instalación oficial introducido por Anthropic en 2025: un comando `curl` o `PowerShell` sin dependencias de Node.js, con actualización automática.

**OAuth**: Protocolo de autenticación usado en el primer arranque de `claude`. Abre el navegador, inicias sesión con la cuenta de Anthropic y la sesión persiste.

**Panel of Experts (Mesa redonda)**: Técnica de prompt engineering que simula una discusión entre expertos virtuales, cada uno con su propio punto de vista y área de competencia. Especialmente valiosa para explorar una idea, poner en duda las propias convicciones, elegir un stack o someter a prueba una arquitectura: el valor no está en la síntesis final sino en la explicitación de los trade-offs que cada decisión conlleva. Véase la sección 6.4.3 para la plantilla de prompt completa.

**Permission mode**: Modo que regula cuánta confirmación pide Claude Code antes de actuar. Son seis: `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` y `bypassPermissions`; se cambia con `Shift+Tab`, con el flag `--permission-mode` o con la opción `defaultMode`. Véase la [sección 9.2](09-seguridad.md#92-el-sistema-de-permisos).

**Plan Mode**: Modo de solo análisis en el que Claude lee el proyecto, puede lanzar comandos de shell de exploración y propone un plan, pero no modifica ningún archivo hasta que lo apruebas. Se activa con `/plan` o recorriendo los modos de permiso con `Shift+Tab` (`default → acceptEdits → plan`, luego `bypassPermissions` y `auto` cuando están disponibles). Véase el capítulo 5.

**Plugin**: Paquete distribuible, instalado desde un marketplace con `/plugin install` o `claude plugin install`, que reúne varios componentes: skills, subagents, comandos, hooks, servidores MCP y LSP, ejecutables y configuración por defecto. Para los plugins con un módulo JavaScript o TypeScript ejecutado dentro de Claude Code véase la entrada Mod. Véase el capítulo 14.

**PostToolUse**: Evento del ciclo de vida de los hooks que se activa **después** de que una herramienta haya completado su ejecución. A diferencia de `PreToolUse`, no puede bloquear la acción (ya ocurrida), pero puede registrar resultados, filtrar salidas ruidosas antes de que lleguen al modelo o desencadenar operaciones de seguimiento (p. ej. linting, registro de auditoría). Véanse los ejemplos B y F en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**PreCompact**: Evento del ciclo de vida de los hooks que se activa inmediatamente **antes** de que la compactación `/compact` (automática o manual) comprima el transcript de la sesión. Permite guardar el transcript completo antes de que el resumen lo sustituya. Véase el Ejemplo E en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**PreToolUse**: Evento del ciclo de vida de los hooks que se activa **antes** de que se ejecute una herramienta. Puede bloquear la operación (exit 2 con mensaje en stderr) o modificar los argumentos. Es el único evento con poder de veto real: se usa para reglas de seguridad (p. ej. bloqueo de `rm -rf` en rutas críticas). Véase el Ejemplo A en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**Prompt cache**: Mecanismo de Anthropic que conserva los prefijos estables del prompt (herramientas MCP, system prompt, mensajes iniciales) entre turnos sucesivos. Reduce el coste de los tokens de entrada hasta un 90% en los bloques ya cacheados. La caché dura 5 minutos o una hora: Claude Code pide la de una hora para la conversación principal solo con una suscripción dentro del uso incluido en el plan, y el TTL se elige con la opción `promptCacheTtl`. La jerarquía de prefijos sigue el orden: tools → system → messages. Su eficacia se lee en la línea Prompt cache de `/usage` (alias `/cost`). Véase la [sección 8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo).

**Prompt engineering**: Disciplina de formulación de peticiones eficaces para un LLM. Se articula en cuatro ingredientes fundamentales (contexto, tarea, restricciones, formato de salida) más uno opcional (rol). En los modelos punteros de 2026 el «role prompting» pierde peso frente a las restricciones estructurales y del uso de delimitadores de tipo XML (`<contexto>`, `<tarea>`, `<restricciones>`, `<formato_salida>`). Véase el capítulo 6 para el tratamiento completo.

**Prompt injection**: Ataque en el que se inyectan instrucciones maliciosas en archivos, comentarios o respuestas de servicios externos para manipular el comportamiento de la IA.

**Remote Control**: Función que conecta claude.ai/code o la app móvil de Claude a una sesión que sigue ejecutándose en tu máquina, con el sistema de archivos, los servidores MCP y la configuración locales. Se inicia con `claude remote-control`, `claude --remote-control` o `/remote-control`; requiere una suscripción y la máquina encendida. Véase la sección 15.13.

**REPL (Read-Eval-Print Loop)**: Ciclo interactivo de leer, evaluar e imprimir. La sesión interactiva de Claude Code es un REPL.

**Rutina**: Configuración guardada (prompt, repositorio, conectores) que se ejecuta en la infraestructura en la nube de Anthropic según una planificación, vía API o en respuesta a eventos de GitHub, incluso con la máquina apagada. Se crea con `/schedule`, desde la app de escritorio o desde claude.ai/code/routines; actúa sin peticiones de permiso y en tu nombre. En research preview. Véase la sección 15.13.

**Sandbox (del sistema operativo)**: Aislamiento impuesto por el sistema operativo (Seatbelt en macOS, bubblewrap en Linux y WSL2; no disponible en Windows nativo) que limita los archivos en los que se puede escribir y los dominios de red alcanzables por los comandos de las herramientas `Bash`, `PowerShell` y `Monitor` y por sus procesos hijos. Se activa con `/sandbox` y se configura con las claves `sandbox.*` de la configuración. Es distinta de las reglas de permiso del harness, que deciden *si* un comando puede arrancar, no *qué* puede tocar una vez arrancado. Véase la sección 9.8.

**Sesión**: Conversación en curso con Claude Code, persistente entre reinicios. Cada sesión tiene su propio contexto e historial.

**Sesión en la nube**: Sesión de Claude Code que se ejecuta en una máquina virtual gestionada por Anthropic, sobre un clon del repositorio de GitHub, y continúa incluso con el portátil cerrado. Se inicia desde claude.ai/code, desde la app móvil o de escritorio o con `claude --cloud "<task>"` (el antiguo `--remote` es un alias obsoleto); `claude --teleport` la devuelve al terminal. Véase la sección 15.13.

**SessionStart**: Evento del ciclo de vida de los hooks que se activa al inicio de una sesión (matcher `startup`) o al retomar una sesión existente (matcher `resume`). Se usa normalmente para inyectar contexto inicial, recordatorios dinámicos o estados del sistema (rama actual, variables del proyecto). Véase el Ejemplo D en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos).

**Skill**: Módulo especializado (carpeta con `SKILL.md` y recursos opcionales) que Claude carga por sí solo cuando la descripción coincide con la tarea, o que se invoca explícitamente con `/nombre-skill`: tras la fusión de los custom commands en las skills, toda skill es también un slash command. Claude Code incluye algunas skills de serie, como `/code-review`, `/loop` y `/doctor`. Véase el capítulo 10.

**Slash command**: Comando que empieza por `/` dentro de una sesión interactiva (p. ej. `/init`, `/compact`, `/plan`). Distinto de los flags de arranque, que empiezan por `--`.

**Streamable HTTP**: Transporte MCP para los servidores remotos definido por la especificación 2026-07-28: cada mensaje es un POST hacia un único endpoint, y la respuesta llega como objeto JSON o como stream SSE ligado a esa petición. En Claude Code se registra con `--transport http`. Sustituye al antiguo HTTP+SSE, obsoleto. Véase la sección 11.2.

**Subagent**: Instancia de Claude con un contexto separado, lanzada por el agente principal mediante la herramienta `Agent` (renombrada desde `Task`) para realizar búsquedas o tareas especializadas sin «ensuciar» el contexto de la sesión principal, a la que devuelve un resumen. Desde la v2.1.198 los subagents se ejecutan en segundo plano por defecto. Véase el capítulo 12.

**Token**: Unidad de medida del texto para un LLM (aproximadamente 4 caracteres en inglés, algo menos en español). Los costes de la API se calculan en tokens de entrada y de salida. Claude Code usa tokens cada vez que lee un archivo, recibe un prompt o produce una respuesta.

**Tool search**: Mecanismo activo por defecto que difiere las definiciones de las herramientas MCP: al inicio entran en el contexto solo los nombres de las herramientas y las instrucciones de los servidores, y Claude recupera el esquema completo con la herramienta `ToolSearch` solo cuando hace falta. Se regula con la variable `ENABLE_TOOL_SEARCH` y con el campo `alwaysLoad`. Véase la sección 11.7.

**Tool use**: El mecanismo de la API con el que el modelo pide la ejecución de una herramienta (bloque `tool_use`) y recibe el resultado (bloque `tool_result`). Un harness es, en su forma mínima, el programa que ejecuta este intercambio en bucle. Véase la sección 1.6.

**Transcript**: El log textual completo de una sesión de Claude Code: todos los mensajes del usuario, las respuestas del modelo y las salidas de las herramientas. El transcript crece en cada turno y es el principal responsable del crecimiento del contexto. La compactación con `/compact` lo sustituye por un resumen; los hooks `PreCompact` pueden guardarlo antes de que eso ocurra. Véase la [sección 13.6](13-hooks.md#136-ejemplos-prácticos), Ejemplo E.

**UserPromptSubmit**: Evento del ciclo de vida de los hooks que se activa cada vez que el usuario envía un mensaje. Puede filtrar, enriquecer o bloquear el prompt antes de que llegue al modelo. Véase la [sección 13.4](13-hooks.md#134-matchers-e-inspección-hooks).

**Vibe coding**: Término que se hizo popular en 2024-2025 para describir el estilo de desarrollo asistido por IA: en lugar de escribir código a mano, se escribe un prompt estructurado que describe qué debe hacer, y la IA genera la implementación.

**Workflow dinámico y Ultracode**: Script de orquestación que Claude genera y ejecuta en segundo plano para hacer trabajar en paralelo a decenas de subagents, recogiendo sus resultados fuera del contexto de la conversación. Se inicia con la palabra clave `ultracode` en un prompt, con el interruptor Ultracode de `/effort` (que deja que Claude decida cuándo hace falta) o con workflows listos como `/deep-research`; `/workflows` muestra su progreso. Consume muchos más tokens que una conversación normal. Véase la sección 15.11.

**Worktree**: Checkout separado de un repositorio git en una rama propia. `claude -w <nombre>` (forma larga `--worktree`) inicia una sesión en un worktree bajo `.claude/worktrees/<nombre>`, de modo que varias sesiones paralelas no se pisen; las sesiones en segundo plano pasan por sí solas a un worktree antes de modificar archivos. Véase la sección 15.13.

**WSL2 (Windows Subsystem for Linux)**: Entorno Linux integrado en Windows 10/11. Recomendado para usar Claude Code en Windows sin muchos de los problemas de compatibilidad.

---

> ← [Epílogo](epilogo.md) | [Índice](README.md) | [Anexo B — Fuentes](anexo-b-fuentes.md) →
