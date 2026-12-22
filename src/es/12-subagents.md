# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP: integrar servicios externos](11-mcp.md) | [Índice](README.md) | [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) →

---

## 12. Subagents: orquestar trabajo especializado

Los **subagents** son uno de los mecanismos más potentes de Claude Code, y también uno de los menos comprendidos. No son «agentes secundarios» que hacen cosas menores: son instancias de Claude con **contexto propio, herramientas propias y personalidad de prompt propia**, que la sesión principal puede invocar para delegar trabajo especializado. Hace falta un capítulo entero para encuadrarlos bien porque cambian la manera en que montas los workflows complejos.

### 12.1 Qué son y por qué te hacen falta

La analogía más útil es la de las **pestañas del navegador**. Cuando trabajas en una tarea compleja, el agente principal es como una pestaña principal que se va llenando de pestañas hijas (archivos leídos, salida de herramientas, búsquedas): cuanto más avanza, más pesada se vuelve. Los subagents son **pestañas separadas**: tienen su propio contexto, hacen su trabajo y, cuando terminan, pasan a la pestaña principal solo el resultado, no todo lo que han leído para llegar hasta él.

En la práctica resuelven tres problemas distintos:

1. **Contexto saturado**. Una búsqueda que exige leer 50 archivos para encontrar un patrón, hecha por el agente principal, deja 50 archivos en el contexto. Hecha por un subagent, deja solo el resumen final. Véase también el [capítulo 8](08-contexto.md#8-gestión-del-contexto) sobre la gestión del contexto.
2. **Especialización**. Un agente principal generalista puede hacer una code review, pero un subagent con un system prompt orientado a «code reviewer especializado en seguridad de WordPress» la hace mejor, con criterios estables de una sesión a otra.
3. **Delegación múltiple**. En una tarea compuesta como *«revisa esta PR en cuanto a seguridad, rendimiento y estilo»* puedes delegar los tres ángulos de análisis a tres subagents distintos y recibir tres resúmenes independientes, en lugar de tenerlo todo en la misma pestaña.

### 12.2 Subagent frente a agente principal: la diferencia concreta

Técnicamente, un subagent se diferencia del agente principal en cuatro dimensiones:

- **Ventana de contexto separada**: parte de cero y solo ve el prompt que le pasa la sesión principal.
- **Restricciones de herramientas**: puedes limitarle las herramientas disponibles (p. ej. solo `Read`, `Grep` y `Glob` para un agente de solo lectura).
- **System prompt dedicado**: tiene su propia «personalidad» de instrucciones, independiente de la de la sesión principal.
- **Model override**: puede ejecutarse en un modelo distinto (p. ej. Haiku para ganar velocidad en tareas masivas mientras la sesión principal se queda en Opus, hoy el modelo por defecto de Claude Code).

Normalmente al subagent lo invoca Claude mediante la herramienta `Agent` (renombrada desde `Task`; el alias `Task(...)` sigue activo por retrocompatibilidad): tú le pides un resultado al agente principal, y el agente principal decide si delegar en un subagent según la `description` de este último. Aun así tienes dos maneras de saltarte esa decisión: la mención con `@`, que garantiza el uso de un agente concreto para una sola tarea (véase la [sección 12.6](#126-invocación-automática-frente-a-explícita)), y el flag `claude --agent <nombre>`, que hace que la sesión entera se ejecute como ese subagent, con sus herramientas, su modelo y su system prompt en lugar del de Claude Code; para convertirlo en el valor por defecto de un proyecto basta con poner `"agent": "<nombre>"` en `.claude/settings.json`, y el flag, si está presente, prevalece sobre el ajuste.

### 12.3 Los subagents integrados

Claude Code incluye algunos subagents disponibles de serie. Los tres relevantes para el uso diario son:

- **Explore**: desde la v2.1.198 hereda el modelo de la sesión principal, con un tope en Opus en la API de Anthropic (antes se ejecutaba siempre en Haiku), y es de solo lectura (`Glob`, `Read`, `Grep`, `Bash`). El agente principal lo invoca para búsquedas en la base de código cuando una consulta exige leer muchos archivos. Acepta un nivel de profundidad: `quick` (búsqueda puntual), `medium` (exploración moderada), `very thorough` (búsqueda exhaustiva en varias convenciones de nombres).
- **Plan**: se usa en Plan Mode (véase el [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)). Hereda el modelo de la sesión y es de solo lectura: existe porque en Plan Mode incluso las búsquedas deben quedarse dentro del perímetro no destructivo.
- **general-purpose**: el agente generalista para tareas de varios pasos cuando no tienes un agente especializado. Tiene acceso a todas las herramientas disponibles para los subagents y usa el modelo indicado por `CLAUDE_CODE_SUBAGENT_MODEL`, si la has configurado y nada más asigna un modelo, o en caso contrario el de la sesión (el orden completo está en la [sección 12.8](#quién-decide-el-modelo-de-un-subagent)). Es el que invoca el agente principal cuando dices *«delega esto a un subagent»* sin especificar cuál.

Explore y Plan, para seguir siendo rápidos y baratos, no cargan los archivos `CLAUDE.md` ni la instantánea del estado de git; todos los demás subagents, integrados y personalizados, sí los cargan.

Existen además tres agentes integrados de uso más interno: `claude`, un agente «para todo» con todas las herramientas disponibles para los subagents, que Claude usa cuando una tarea no encaja con un agente más específico y que es también el agente predeterminado de las sesiones en background; `statusline-setup`, que se ejecuta en Sonnet y configura la status line cuando lanzas `/statusline`; `claude-code-guide`, que se ejecuta en Haiku y responde a las preguntas sobre la propia CLI. Los nombro solo por completitud.

### 12.4 Crear un subagent personalizado

Tienes dos caminos para crear un subagent: **pedírselo a Claude** o **escribir el archivo** a mano. El resultado es el mismo, porque en ambos casos el subagent es un archivo Markdown.

**Pidiéndoselo a Claude.** Describe en lenguaje natural el agente que necesitas y dónde guardarlo (por ejemplo *«crea en `~/.claude/agents/` un subagent de solo lectura que revise el código PHP, en Sonnet»*): Claude escribe el archivo con `name`, `description`, `tools`, `model` y un primer borrador del system prompt, que después afinas a mano. Hasta la v2.1.197 lo mismo se hacía con el asistente interactivo de `/agents`; desde la v2.1.198 el asistente ya no existe y el comando se limita a recordarte estos dos caminos (la entrada residual en el menú de comandos desapareció en la v2.1.281). Para ver los subagents trabajando en la sesión actual está `/tasks`.

**Escribiendo el archivo.** Un subagent es un archivo Markdown con frontmatter YAML. La ruta determina el ámbito:

- **Proyecto**: `.claude/agents/<nombre>.md`, incluido en el commit del repositorio y compartido con el equipo.
- **Usuario**: `~/.claude/agents/<nombre>.md`, personal, que te acompaña en todos los proyectos de la máquina.

Ejemplo concreto en el ámbito de WordPress, un subagent dedicado a la auditoría de seguridad de los plugins:

```markdown
---
name: wp-security-auditor
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries, REST API
  endpoints, AJAX handlers.
tools: Read, Grep, Glob
model: sonnet
color: red
---

Eres un auditor de seguridad especializado en plugins de WordPress.

Para cada archivo PHP que analices, comprueba en este orden:

1. **Nonce verification** en cada handler que modifica estado
   (form submit, AJAX action, REST endpoint).
2. **Capability check** (`current_user_can()`) antes de acciones
   privilegiadas.
3. **Sanitización de la entrada**: todos los `$_GET`, `$_POST`, `$_REQUEST`
   pasados por `sanitize_text_field`, `sanitize_email`,
   `absint`, etc., según el tipo esperado.
4. **Escapado de la salida**: toda cadena impresa debe pasar por
   `esc_html`, `esc_attr`, `esc_url`, `wp_kses_post` según
   el contexto.
5. **Consultas SQL**: usar siempre `$wpdb->prepare()` en consultas con
   variables. Nunca concatenación directa.
6. **File operations**: validar rutas, evitar path traversal.

Referencias normativas:

- Plugin Security Handbook: https://developer.wordpress.org/plugins/security/
- WordPress Coding Standards: https://developer.wordpress.org/coding-standards/

Salida estructurada para cada archivo:

- Archivo y línea
- Severity: critical / high / medium / low
- Vulnerabilidad identificada
- Corrección recomendada con ejemplo de código correcto

No modifiques código. Limítate al informe.
```

Las herramientas se limitan a `Read`, `Grep` y `Glob`: el agente **no puede** modificar archivos, lanzar comandos de shell ni acceder a la red. Es un revisor de solo lectura por diseño: exactamente lo que quieres de una auditoría de seguridad.

Los campos del frontmatter (documentación oficial a 30 de octubre de 2026, CLI v2.1.311); solo `name` y `description` son obligatorios, y un campo mal escrito se ignora sin errores, así que respeta el camelCase:

| Campo | Tipo | Función |
|---|---|---|
| `name` | string (required) | ID único, por ejemplo `code-reviewer`; no puede empezar por `-` ni contener `:` |
| `description` | string (required) | Cuándo debe delegar el agente principal en este subagent |
| `tools` | lista | Allowlist de herramientas permitidas (por defecto: hereda todas) |
| `disallowedTools` | lista | Denylist de herramientas prohibidas (se aplica antes que `tools`) |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` o ID completo |
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | número | Turnos máximos; después la salida vuelve marcada como parcial |
| `skills` | lista | Skills cargadas por entero en el contexto al arrancar |
| `mcpServers` | lista | Servidores MCP para este agente, por nombre o con definición inline |
| `hooks` | objeto | Hooks activos solo mientras el agente se ejecuta (véase el [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) |
| `effort` | string | Nivel de effort, de `low` a `max`; prevalece sobre el de la sesión |
| `background` | booleano | `true` lo mantiene en background aunque Claude lo pida en foreground |
| `omitClaudeMd` | booleano | `true` no carga los `CLAUDE.md` de usuario, proyecto y local (v2.1.271) |
| `initialPrompt` | string | Primer turno enviado automáticamente cuando el agente se ejecuta como sesión (`--agent`) |
| `experimental` | objeto | Opciones experimentales; `cacheTtl: 5m` o `1h` para la caché de prompts (v2.1.248) |
| `color` | string | Color con el que se muestra en la sesión |
| `memory` | string | Ámbito de Auto Memory: `user`, `project`, `local`, o ausente |
| `isolation` | string | Ponlo a `worktree` para aislar el agente en un worktree de git temporal |

Dos precisiones sobre los permisos. Si dejas `permissionMode` vacío, el subagent hereda el modo de la sesión principal; si la sesión principal está en `bypassPermissions`, `acceptEdits` o auto mode, el subagent se ejecuta en ese mismo modo y el valor que hayas escrito se ignora, mientras que desde `default`, `dontAsk` o `plan` vale tu campo, con una excepción: un subagent que declara `bypassPermissions` se queda en el modo de la sesión. Además, por razones de seguridad, los subagents distribuidos mediante plugins (véase el [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles)) ignoran `hooks`, `mcpServers` y `permissionMode`.

### 12.5 Jerarquía de precedencia

Si existe un subagent con el mismo nombre en varios niveles, gana **el más específico**. El orden de precedencia, de mayor a menor:

1. **Managed settings** (configuración de la organización, poco habitual en las instalaciones individuales)
2. **Flag `--agents` de la CLI** (subagents definidos para una sola sesión mediante un flag al lanzarla)
3. **`.claude/agents/`** del proyecto
4. **`~/.claude/agents/`** del usuario
5. **Agentes aportados por los plugins instalados**

Dentro del proyecto, Claude Code busca las carpetas `.claude/agents/` subiendo desde el directorio actual hasta la raíz del repositorio: si dos de estas carpetas anidadas definen el mismo `name`, desde la v2.1.178 gana la definición más cercana al directorio de trabajo: con `repo/.claude/agents/reviewer.md` y `repo/packages/api/.claude/agents/reviewer.md`, trabajando en `repo/packages/api` vale el segundo. Las carpetas `agents/` se recorren también en sus subcarpetas, así que puedes organizar las definiciones en `agents/review/` o `agents/research/`; la identidad, sin embargo, sigue siendo solo la del campo `name`, por lo que dos archivos con el mismo `name` en la misma carpeta `agents/`, subcarpetas incluidas, producen una carga impredecible, que `/doctor` señala.

Convención práctica: guarda en `~/.claude/agents/` los agentes **personales y genéricos** (p. ej. `code-reviewer-style`, `commit-message-writer`), y en `.claude/agents/` del repositorio los agentes **específicos de ese proyecto**, compartidos con el equipo a través de Git. Los agentes de los plugins usan el namespace `<plugin>:<agent-name>`, así que no colisionan; en los plugins, a diferencia de los ámbitos de usuario y proyecto, también la subcarpeta entra en el nombre, por lo que el archivo `agents/review/security.md` del plugin `my-plugin` se convierte en `my-plugin:review:security`.

### 12.6 Invocación automática frente a explícita

Hay dos maneras de activar un subagent.

**Automática.** El agente principal lee la `description` de todos los subagents disponibles y decide si delegar según la coincidencia con la tarea actual. Por eso la `description` es el campo más importante del frontmatter: escríbela pensando en los **triggers concretos** del workflow, no como un párrafo de marketing.

```yaml
# Malo (vago, no se activa bien)
description: Agent for WordPress security.

# Bueno (específico, indica triggers reales)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explícita.** Cuando quieres forzar el uso de un agente concreto, lo mencionas con `@`:

```
@agent-wp-security-auditor analiza los últimos cambios del
plugin en wp-content/plugins/access-control/
```

Al teclear `@` abres un selector typeahead que te muestra los agentes disponibles; al elegir uno del selector la mención se inserta con la forma `@"wp-security-auditor (agent)"`, mientras que la forma `@agent-<nombre>` se puede escribir a mano y se resuelve al enviar. Para los agentes aportados por plugins la sintaxis es `@agent-<plugin>:<nombre>`. La mención decide qué subagent arranca, no su prompt: el mensaje llega igualmente a Claude, que escribe la tarea para el subagent a partir de lo que has pedido.

Si en cambio quieres que la sesión entera trabaje como un agente determinado, lanza `claude --agent wp-security-auditor` o configura el ajuste `agent` (véase la [sección 12.2](#122-subagent-frente-a-agente-principal-la-diferencia-concreta)).

### 12.7 Paralelismo: patrones de delegación múltiple

Aquí conviene ser honestos, porque por ahí se venden «agentes paralelos» a la ligera.

Los subagents en Claude Code pueden ejecutarse de dos maneras. En **foreground** el agente principal lanza uno, espera el resultado y lanza otro, y las peticiones de permiso te llegan con normalidad; en **background**, que hoy es el modo predeterminado, varios subagents se ejecutan de forma concurrente mientras tú sigues trabajando, y es el mecanismo que la documentación oficial describe para el patrón de la investigación paralela (varios subagents independientes lanzados a la vez sobre zonas distintas de la base de código) y el que alimenta funcionalidades integradas como `/simplify`, con cuatro agentes de revisión en paralelo, y `/batch`, con un subagent en background por cada unidad de trabajo.

En el frente de los permisos, desde la v2.1.186, cuando un subagent en background llega a una llamada que requiere autorización, Claude Code lleva la petición a la sesión principal indicando qué subagent la está haciendo: puedes aprobar, o pulsar `Esc` para denegar esa única llamada sin detener el subagent. Ten en cuenta que una respuesta válida más allá de la llamada concreta, como un permiso concedido para el resto de la sesión, vale para la sesión entera, conversación principal incluida.

Dicho esto, la ventaja que de verdad cuenta sigue siendo el **aislamiento del contexto**: tanto si se ejecutan en serie como de forma concurrente, cada subagent trabaja en su propia pestaña y al agente principal solo le llega el resumen.

Patrón «deep review en paralelo»:

```
Tú: "Revisa esta PR desde tres ángulos: seguridad, rendimiento,
     estilo. Delega cada ángulo a un subagent dedicado y
     resume los tres informes al final."

Claude:
  → Agent(wp-security-auditor)    [análisis de seguridad]   ← 60s
    Resultado: 3 issues de seguridad en 2 archivos

  → Agent(performance-reviewer)   [análisis de rendimiento] ← 45s
    Resultado: 2 consultas N+1, 1 caché que falta

  → Agent(style-reviewer)         [análisis de estilo]      ← 30s
    Resultado: 5 violaciones de PSR-12, 2 comentarios obsoletos

  Resumen unificado para la PR.
  Tiempo total: ≈60 s en background, en lugar de 135 s en serie.
```

La ventaja real es que **el agente principal no se ha hinchado** leyendo los archivos: cada subagent lo ha hecho en su pestaña y en el principal queda solo la agregación final; si los tres agentes se ejecutan en background, el tiempo total se acerca al del más lento de los tres, en lugar de a la suma.

#### Subagents anidados y límites de concurrencia

Un subagent puede a su vez delegar en subagents propios, y así una sola petición puede convertirse en un árbol de agentes, cada uno de los cuales consume tokens por su cuenta. El comportamiento por defecto ha cambiado varias veces en pocas versiones: el límite de cinco niveles llega con la v2.1.172, la v2.1.181 lo extiende a los subagents en foreground, la v2.1.217 lo desactivó por defecto y la v2.1.219 lo reactivó con un tope de **tres niveles** por debajo de la conversación principal. Al llegar al límite, el subagent deja de recibir la herramienta `Agent` y hace por sí mismo el trabajo delegado, devolviendo un único resumen. Hoy los controles deterministas son dos variables de entorno, ambas disponibles desde la v2.1.217:

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** fija cuántos niveles de subagents se admiten por debajo de la conversación principal: el valor por defecto es `3`, y con `1` desactivas el anidamiento.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** fija cuántos subagents pueden ejecutarse a la vez: el valor por defecto es 20, y por encima de ese umbral la petición de lanzar otro falla con `Concurrent subagent limit reached` hasta que alguno termina. El límite no se aplica a las sesiones con `ultracode` activo (véase la [sección 15.11](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos)).

En cambio no existe un tope al número total de subagents lanzados en una sesión: el de 200 se eliminó en la v2.1.224. Las dos variables se configuran en el bloque `env` de `settings.json`; esta configuración, por ejemplo, apaga el anidamiento y limita a cinco los subagents en paralelo:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

Si construyes tus propios agentes con el Agent SDK, a las dos variables (pasadas mediante la opción `env`) se suma un tope de gasto para toda la query, `max_budget_usd` en Python y `maxBudgetUsd` en TypeScript: alcanzado el umbral, el SDK rechaza nuevos subagents, detiene los de background todavía activos y cierra la query con el resultado `error_max_budget_usd`.

**Si necesitas agentes que dialoguen entre sí**, existe la funcionalidad **Agent Teams**: varias instancias independientes de Claude Code que se ejecutan de forma concurrente en sesiones separadas, coordinadas mediante una lista de tareas compartida y un buzón de mensajes (los teammates se escriben directamente entre ellos, no solo con el lead como en los subagents), adecuada para el paralelismo prolongado que excede la ventana de contexto de una sola sesión. Requiere la variable de entorno `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (o su equivalente en `settings.json`); la funcionalidad existe desde la v2.1.32, pero el comportamiento descrito aquí es el que rige desde la v2.1.178.

Desde la v2.1.178 ya no hay un paso de creación del equipo: las herramientas `TeamCreate` y `TeamDelete` se han eliminado. En la práctica:

- con la variable activa, cada sesión tiene un único **equipo implícito**, al que Claude añade un teammate cada vez que llama a la herramienta `Agent` con un parámetro `name` (salvo los forks y las llamadas que pasan `isolation`);
- la consecuencia, poco intuitiva, es que incluso un subagent normal al que Claude da un nombre (cosa que hace por iniciativa propia, para poder volver a llamarlo después) arranca como teammate, sin pedirte confirmación; si quieres volver a los subagents clásicos, pon la variable a `0`;
- los teammates nacen solo en las sesiones interactivas: con `-p` y en el Agent SDK un subagent con nombre sigue siendo un subagent;
- para definir roles reutilizables no hace falta una configuración dedicada: al pedirle a Claude que cree un teammate *«usando el agent type security-reviewer»*, Claude Code aplica al teammate las herramientas, el modelo y las instrucciones de esa definición de subagent;
- el modo de visualización se elige con el ajuste `teammateMode` en `~/.claude/settings.json`: el valor por defecto es `"in-process"`, es decir, todos los teammates en el terminal principal, mientras que `"auto"`, `"tmux"` e `"iterm2"` habilitan los paneles en paralelo.

> **⚠️ Funcionalidad experimental, a manejar con prudencia.** Anthropic declara Agent Teams *experimental and disabled by default* en la [página oficial](https://code.claude.com/docs/en/agent-teams). Limitaciones conocidas relevantes:
>
> - `/resume` y `/rewind` no restauran los teammates in-process: tras un resume puede que tengas que regenerar el equipo
> - el estado de las tareas puede «quedarse atrás»: una tarea no marcada como completada bloquea las tareas que dependen de ella
> - el apagado es lento (los teammates terminan el turno en curso antes de salir)
> - **un solo equipo por sesión**, nada de equipos anidados, lead no reasignable
> - los subagents lanzados por un teammate in-process se ejecutan solo en foreground
> - permisos configurables solo en el spawn (cambios posteriores teammate a teammate)
> - **el split-pane requiere tmux o iTerm2**: no funciona en el terminal de VS Code, en Windows Terminal ni en Ghostty
>
> Para la mayoría de los workflows basta la delegación múltiple estándar a subagents (descrita más arriba). Recurre a Agent Teams cuando necesites de verdad teammates que dialoguen entre sí: code reviews paralelas desde perspectivas distintas, debugging con hipótesis en competencia, refactorizaciones entre capas donde cada teammate es dueño de una capa distinta.

Si decides usarlos, los eventos de hook dedicados `TeammateIdle`, `TaskCreated` y `TaskCompleted` (véase la [sección 13.3, Eventos del ciclo de vida](13-hooks.md#133-eventos-del-ciclo-de-vida)) permiten aplicar los quality gates que la documentación de Anthropic sugiere para disciplinar el comportamiento de los teammates: bloquear tareas malformadas al crearlas, rechazar el «completado» si los tests fallan, reiniciar un teammate ocioso cuando todavía tiene trabajo pendiente.

### 12.8 Optimización de costes mediante model routing

El campo `model` del frontmatter habilita uno de los patrones más infravalorados de Claude Code: **enrutar las tareas sencillas a Haiku** en lugar de al modelo de la sesión principal, que desde la v2.1.280 es Opus en todos los planes de pago (en la API de Anthropic los alias apuntan hoy a Opus 5.5, Sonnet 5.5 y Haiku 5.5; la cronología completa está en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude)). Haiku cuesta una fracción de Opus y de Sonnet (entrada/salida) y en tareas bien definidas, como la búsqueda de patrones en muchos archivos, la clasificación y la extracción estructurada, la calidad es más que adecuada.

Caso típico: tienes que auditar 50 archivos PHP para encontrar cuáles usan `$wpdb->query()` con concatenación en lugar de `$wpdb->prepare()`. Es una tarea de reconocimiento de patrones, no de razonamiento arquitectónico.

```yaml
---
name: wp-sql-injection-scanner
description: |
  Use this agent to scan PHP files for direct concatenation in
  $wpdb queries (potential SQL injection). Triggers on: requests
  to audit SQL safety, mentions of $wpdb, manual SQL hardening.
tools: Read, Grep, Glob
model: haiku    # Haiku basta y sobra, cuesta mucho menos
---

Eres un escáner de SQL injection para WordPress.

Busca todos los archivos que llaman a $wpdb->query(),
$wpdb->get_results(), $wpdb->get_var(), $wpdb->get_row()
con cadenas SQL que concatenan variables (`.` o interpolación).

Para cada ocurrencia:
- Archivo y línea
- Snippet de la consulta sospechosa
- Versión corregida usando $wpdb->prepare()

Ignora los casos en que la consulta es 100% estática (sin variables).
```

El agente principal (Opus, con los ajustes por defecto) coordina y produce el informe final; el subagent (Haiku) hace el trabajo masivo de escaneo. La factura de tokens baja de forma notable, y la diferencia es mayor ahora que el agente principal se ejecuta por defecto en Opus, que cuesta mucho más que Haiku. El mismo principio vale para extracciones, resúmenes y clasificaciones; véase también la lógica de [`opusplan` en el capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir) para otra aplicación del patrón «el modelo adecuado para cada cosa».

#### Quién decide el modelo de un subagent

El campo `model` del frontmatter no es la única palanca. Cuando lanza un subagent, Claude Code elige el modelo en este orden:

1. el parámetro `model` que Claude pasa a la invocación concreta;
2. el campo `model` del frontmatter del subagent, donde `inherit` significa «el modelo de la conversación principal»;
3. la variable de entorno `CLAUDE_CODE_SUBAGENT_MODEL`, si está configurada con un alias o un ID de modelo;
4. el modelo de la conversación principal.

`CLAUDE_CODE_SUBAGENT_MODEL` vale también para los teammates de los Agent Teams y para los agentes de los workflows, pero desde la v2.1.251 es precisamente un **valor por defecto** y ya no un override: el frontmatter y la elección por invocación tienen precedencia. Si de verdad quieres un solo modelo para todos los subagents, añade `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257 o posterior); configurada por sí sola, esta variable hace que todos los subagents se ejecuten en el modelo de la conversación principal.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

Para el efecto contrario, es decir, impedir que un subagent arranque en Opus cuando el agente principal lo pediría, está la sintaxis de permisos sobre los parámetros de las herramientas introducida en la v2.1.178: la regla `Agent(model:opus)` en la lista `deny` de los permisos bloquea las llamadas a la herramienta `Agent` cuyo parámetro `model` vale `opus`. La regla actúa sobre la entrada de la herramienta, es decir, justo sobre la elección por invocación que en el orden visto arriba tiene precedencia sobre todo lo demás; el modelo de un subagent personalizado, en cambio, se gobierna directamente en su frontmatter. Con la misma familia de reglas, `Agent(nombre-agente)` en `deny` desactiva un subagent concreto (también los integrados, por ejemplo `Agent(Explore)`) y `Agent` sin paréntesis le quita a Claude la posibilidad de delegar.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 Cuándo NO usarlos

Los subagents no son siempre la opción correcta:

- **Tareas breves**. Si la tarea exige leer 2 o 3 archivos, el agente principal lo hace directamente en menos tiempo. El overhead de preparación (describir la tarea al subagent, esperar, interpretar el resultado) supera el beneficio.
- **Cuando el resumen pierde información**. Si necesitas que el agente principal vea **el contenido** de ciertos archivos, y no solo un resumen, la delegación te ata las manos. El subagent te devuelve su síntesis, no los datos en bruto.
- **Trabajo iterativo**. Si estás haciendo una refactorización incremental que exige un ida y vuelta continuo (modifico, pruebo, vuelvo a modificar), un subagent no ayuda: el agente principal ya es la herramienta adecuada, simplemente con un `/compact` periódico para no hinchar el contexto.
- **Tareas de alto riesgo donde quieres control directo**. En las operaciones destructivas (borrados, force push, migraciones de base de datos) los errores de interpretación del subagent salen caros: mantenlas en el agente principal en Plan Mode.

En caso de duda, empieza con el agente principal: si te das cuenta de que has leído 30 archivos solo para producir 200 tokens de salida, eso era trabajo para un subagent.

#### Opus 5 y la tendencia a delegar

Con Opus 5 esta sección se vuelve menos teórica. La guía oficial de Anthropic sobre prompts para Opus 5 advierte de que el modelo delega en subagents con más facilidad que sus predecesores: la delegación compensa en líneas de trabajo voluminosas y de verdad independientes, pero en las tareas pequeñas multiplica costes y tiempos. Claude Code añade por su cuenta una instrucción que frena la delegación en Opus 5, pero solo cuando usa su propio system prompt, es decir, el preset `claude_code`; si trabajas con el Agent SDK y un system prompt personalizado (o ninguno), esa instrucción falta y te toca a ti escribirla. La guía propone este ejemplo:

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

Una instrucción así orienta al modelo, pero no lo obliga. Para un límite que se mantenga en cualquier caso, la misma guía remite a los controles deterministas vistos en la [sección 12.7](#127-paralelismo-patrones-de-delegación-múltiple): `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` y, en el Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills y Hooks en comparación

Entre los mecanismos de extensión de Claude Code hay **tres** que es fácil confundir (el cuarto, MCP, está en el [capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)). Conviene verlos juntos porque hacen cosas distintas y se combinan a menudo.

| **Aspecto** | **Subagent** | **Skill** | **Hook** |
|---|---|---|---|
| Qué es | Agente especializado con contexto separado | Playbook reutilizable insertado en el contexto principal | Script que intercepta eventos del ciclo de vida |
| Quién lo escribe | Tú (archivo `.md` con frontmatter YAML) | Tú (archivo `SKILL.md` con frontmatter YAML) | Tú (comando de shell, endpoint HTTP, herramienta MCP, prompt o agente) |
| Cómo se activa | Delegación del agente principal o `@agent-name` explícito | Coincidencia automática con la `description` o `/skill-name` | Automáticamente ante un evento |
| Ámbito del contexto | Ventana de contexto separada | Inline en el contexto principal | Efecto secundario; puede inyectar contexto con `additionalContext` |
| Salida | Resumen al agente principal | Contenido integrado en la conversación | Decisión (`allow/deny/ask` en `PreToolUse`) o acción |
| Dónde viven | `.claude/agents/`, `~/.claude/agents/`, plugins | `.claude/skills/`, `~/.claude/skills/`, plugins | Archivos `settings.json` (también managed), plugins, frontmatter de skills y subagents |
| Caso de uso típico | Investigación aislada, revisión especializada, tareas masivas | Convenciones del proyecto, playbooks recurrentes, conocimiento del dominio | Validación de comandos, auditoría, bloqueo de operaciones arriesgadas |

Dicho en una línea: **una Skill enriquece al agente principal, un Subagent lo sustituye en la tarea delegada, un Hook hace algo alrededor del agente principal sin formar parte de él**.

Los tres mecanismos se **combinan** a menudo: una Skill puede indicar al agente principal que delegue cierta tarea en un Subagent concreto, y ese Subagent puede tener un Hook que valide sus llamadas a herramientas antes de que se ejecuten.

Para el tratamiento completo de los Hooks (eventos, tipos, ejemplos, seguridad) véase el [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code).

---

> ← [11. MCP: integrar servicios externos](11-mcp.md) | [Índice](README.md) | [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) →
