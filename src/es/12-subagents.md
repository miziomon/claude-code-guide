# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP: integrar servicios externos](11-mcp.md) | [Índice](README.md) | [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) →

---

## 12. Subagents: orquestar trabajo especializado

Un **subagent** es una instancia de Claude con un contexto, unas herramientas y un system prompt propios. La sesión principal lo llama para delegarle un trabajo concreto. Aquí verás cómo crearlo, cómo invocarlo, cuánto cuesta y cuándo prescindir de él.

### 12.1 Qué son y por qué te hacen falta

Piensa en las **pestañas del navegador**. El agente principal es la pestaña principal: cuantos más archivos lee y más salidas recibe, más pesada se vuelve. Los subagents son pestañas separadas. Trabajan por su cuenta y al final pasan a la pestaña principal solo el resultado.

Resuelven tres problemas:

1. **Contexto saturado**. Si el agente principal lee 50 archivos para encontrar un patrón, esos 50 archivos se quedan en el contexto. Si los lee un subagent, solo queda el resumen. Véase también el [capítulo 8](08-contexto.md#8-gestión-del-contexto).
2. **Especialización**. Un agente principal generalista sabe hacer una code review. Un subagent con un system prompt de «code reviewer especializado en seguridad de WordPress» la hace mejor, con criterios estables de una sesión a otra.
3. **Delegación múltiple**. Para una tarea como *«revisa esta PR en cuanto a seguridad, rendimiento y estilo»* puedes usar tres subagents y recibir tres resúmenes independientes.

### 12.2 Subagent frente a agente principal: la diferencia concreta

Un subagent se diferencia del agente principal en cuatro aspectos:

- **Ventana de contexto separada**: parte de cero y ve el prompt que le pasa la sesión principal.
- **Herramientas limitadas**: puedes elegir cuáles darle (p. ej. solo `Read`, `Grep` y `Glob` para un agente de solo lectura).
- **System prompt dedicado**: tiene instrucciones propias, independientes de las de la sesión principal.
- **Modelo distinto**: puede ejecutarse en otro modelo (p. ej. Haiku para tareas masivas mientras la sesión principal sigue en Opus).

Normalmente es Claude quien invoca al subagent con la herramienta `Agent` (antes se llamaba `Task`, y el alias `Task(...)` todavía funciona). Tú pides un resultado, y el agente principal decide si delegar según la `description` del subagent. Puedes saltarte esa decisión de dos maneras:

- con la mención `@`, que pide un agente concreto para una sola tarea (véase la [sección 12.6](#126-invocación-automática-frente-a-explícita));
- con `claude --agent <nombre>`, que ejecuta la sesión entera como ese subagent, con sus herramientas, su modelo y su system prompt. Para convertirlo en el valor por defecto de un proyecto, pon `"agent": "<nombre>"` en `.claude/settings.json`; el flag prevalece sobre esta opción.

### 12.3 Los subagents integrados

Claude Code ya trae algunos subagents listos. Los que te encuentras cada día son tres:

- **Explore** busca en la base de código cuando hay que leer muchos archivos. Hereda el modelo de la sesión principal; si la sesión está en Fable, con una suscripción o con la API de Anthropic baja a Opus. No tiene `Edit`, `Write` ni `NotebookEdit`, pero sí `Bash`: un comando de shell puede modificar archivos de todos modos. Acepta tres niveles de profundidad: `quick` (búsqueda puntual), `medium` (exploración moderada) y `very thorough` (búsqueda exhaustiva).
- **Plan** diseña un plan de implementación en Plan Mode (véase el [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)). Hereda el modelo de la sesión y tiene las mismas herramientas que Explore. Es Claude quien decide si usa Explore y Plan.
- **general-purpose** es el agente generalista para las tareas de varios pasos. Tiene todas las herramientas disponibles para los subagents. Usa el modelo indicado por `CLAUDE_CODE_SUBAGENT_MODEL`, si la has configurado y ninguna otra cosa asigna uno; en caso contrario, el de la sesión (el orden completo está en la [sección 12.8](#quién-decide-el-modelo-de-un-subagent)). Es el que arranca cuando dices *«delega esto a un subagent»* sin especificar cuál.

Para seguir siendo rápidos y baratos, Explore y Plan no cargan los archivos `CLAUDE.md` ni el estado de git. Los demás sí los cargan.

Hay además cuatro agentes de uso más interno:

- `claude` tiene todas las herramientas disponibles para los subagents y sirve cuando ningún agente más específico encaja. Es también el agente por defecto de las sesiones en segundo plano.
- `statusline-setup` se ejecuta en Sonnet y configura la status line cuando lanzas `/statusline`.
- `claude-code-guide` se ejecuta en Haiku y responde a las preguntas sobre la CLI.
- `web-fetch` lee las páginas web, normalmente en Haiku.

### 12.4 Crear un subagent personalizado

Puedes **pedírselo a Claude** o **escribir el archivo** a mano. El resultado es el mismo: un archivo Markdown.

**Pidiéndoselo a Claude.** Describe el agente que necesitas y dónde guardarlo, por ejemplo *«crea en `~/.claude/agents/` un subagent de solo lectura que revise el código PHP, en Sonnet»*. Claude escribe el archivo con `name`, `description`, `tools`, `model` y un borrador del system prompt, que después afinas.

Para ver los subagents trabajando está `/tasks`, que muestra también el modelo de cada uno. Los que han terminado siguen bajo «Earlier in this session»: puedes volver a abrir su transcript y enviarles otro mensaje (v2.1.319).

**Escribiendo el archivo.** Un subagent es un archivo Markdown con frontmatter YAML. La carpeta determina su scope:

- **Proyecto**: `.claude/agents/<nombre>.md`, incluido en el repositorio y compartido con el equipo.
- **Usuario**: `~/.claude/agents/<nombre>.md`, personal, válido en todos los proyectos de la máquina.

Este es un subagent para la auditoría de seguridad de los plugins de WordPress:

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

Con solo `Read`, `Grep` y `Glob`, el agente **no puede** modificar archivos, lanzar comandos de shell ni acceder a la red. Para una auditoría de seguridad es lo que quieres.

Las tablas enumeran los campos del frontmatter (documentación oficial a 22 de diciembre de 2026, CLI v2.1.355). Solo `name` y `description` son obligatorios. Un campo mal escrito se ignora sin errores, así que respeta el camelCase.

**Identidad, modelo y herramientas**

| Campo | Tipo | Función |
|-----------|-------|------------------------|
| `name` | string | ID único, por ejemplo `code-reviewer`; no puede empezar por `-` ni contener `:` |
| `description` | string | Cuándo delegar en este subagent |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` o ID completo |
| `effort` | string | Nivel de effort, de `low` a `max`; prevalece sobre el de la sesión (véase la [sección 12.8](#128-optimización-de-costes-mediante-model-routing)) |
| `tools` | lista | Allowlist de herramientas permitidas (por defecto: hereda todas) |
| `disallowedTools` | lista | Denylist de herramientas prohibidas (se aplica antes que `tools`) |
| `mcpServers` | lista | Servidores MCP, por nombre o con definición inline |

**Contexto y memoria**

| Campo | Tipo | Función |
|-----------|-------|------------------------|
| `skills` | lista | Skills cargadas por entero en el contexto al arrancar |
| `memory` | string | Scope de la Auto Memory: `user`, `project`, `local`, o ausente |
| `omitClaudeMd` | booleano | `true` no carga los `CLAUDE.md` de usuario, proyecto y local (v2.1.271) |
| `autoCompactWindow` | número | Ventana de auto-compact del subagent, a partir de `100000` tokens; solo puede reducir la de la sesión (v2.1.296) |
| `experimental` | objeto | Opciones experimentales; `cacheTtl: 5m` o `1h` para la caché de prompts (v2.1.248) |

**Permisos y ejecución**

| Campo | Tipo | Función |
|-----------|-------|------------------------|
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | número | Turnos máximos; después la salida vuelve marcada como parcial |
| `background` | booleano | `true` lo mantiene en segundo plano aunque Claude lo pida en primer plano |
| `isolation` | string | Ponlo a `worktree` para aislar el agente en un worktree de git temporal |
| `initialPrompt` | string | Primer turno enviado automáticamente cuando el agente se ejecuta como sesión (`--agent`) |
| `hooks` | objeto | Hooks activos solo mientras el agente se ejecuta (véase el [capítulo 13](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code)) |
| `color` | string | Color con el que se muestra en la sesión |

Dos precisiones sobre los permisos. Si dejas `permissionMode` vacío, el subagent hereda el modo de la sesión principal. Si lo rellenas, cuenta el modo de la sesión:

- en `bypassPermissions`, `acceptEdits` o auto mode, el subagent se ejecuta en ese mismo modo y tu valor se ignora;
- en `plan`, el subagent se queda en Plan Mode;
- en `default` o `dontAsk` vale tu campo, salvo `bypassPermissions`: en ese caso el subagent mantiene el modo de la sesión.

Por seguridad, los subagents distribuidos con un plugin (véase el [capítulo 14](14-plugins.md#14-plugins-paquetes-distribuibles)) ignoran `hooks`, `mcpServers` y `permissionMode`.

### 12.5 Jerarquía de precedencia

Si el mismo nombre existe en varios niveles, el orden de precedencia es este, de mayor a menor:

1. **Managed settings** (configuración de la organización)
2. **Flag `--agents`** (subagents definidos al arrancar, para una sola sesión)
3. **`.claude/agents/`** del proyecto
4. **`~/.claude/agents/`** del usuario
5. **Agentes aportados por los plugins instalados**

Dentro del proyecto, Claude Code busca las carpetas `.claude/agents/` subiendo desde el directorio actual hasta la raíz del repositorio. Si dos carpetas anidadas definen el mismo `name`, gana la más cercana al directorio de trabajo. Con `repo/.claude/agents/reviewer.md` y `repo/packages/api/.claude/agents/reviewer.md`, trabajando en `repo/packages/api` vale el segundo.

Puedes ordenar las definiciones en subcarpetas como `agents/review/` o `agents/research/`. La identidad sigue siendo la del campo `name`. Si dos archivos tienen el mismo `name` en la misma carpeta `agents/`, subcarpetas incluidas, solo se carga uno de los dos; `/doctor` señala el duplicado.

Una convención práctica: en `~/.claude/agents/` los agentes personales y genéricos (p. ej. `code-reviewer-style`, `commit-message-writer`), en `.claude/agents/` los específicos del proyecto, compartidos a través de Git.

Los agentes de los plugins usan el namespace `<plugin>:<agent-name>`, así que no colisionan. Aquí también la subcarpeta entra en el nombre: el archivo `agents/review/security.md` del plugin `my-plugin` se convierte en `my-plugin:review:security`.

### 12.6 Invocación automática frente a explícita

Un subagent arranca de dos maneras.

**Automática.** El agente principal lee la `description` de los subagents disponibles y delega si la tarea coincide. Es el campo más importante del frontmatter: escribe en él los **triggers concretos** de tu workflow.

```yaml
# Malo (vago, no se activa bien)
description: Agent for WordPress security.

# Bueno (específico, indica triggers reales)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explícita.** Para usar un agente concreto, menciónalo con `@`:

```
@agent-wp-security-auditor analiza los últimos cambios del
plugin en wp-content/plugins/access-control/
```

Al teclear `@` se abre una lista con los agentes disponibles. Si eliges uno, la mención toma la forma `@"wp-security-auditor (agent)"`. La forma `@agent-<nombre>` se escribe a mano y se resuelve al enviar. Para los agentes de los plugins la sintaxis es `@agent-<plugin>:<nombre>`.

La mención decide qué subagent arranca, no su prompt. El mensaje llega a Claude, que escribe la tarea para el subagent a partir de tu petición.

Si quieres que la sesión entera trabaje como un agente determinado, lanza `claude --agent wp-security-auditor` o configura la opción `agent` (véase la [sección 12.2](#122-subagent-frente-a-agente-principal-la-diferencia-concreta)).

### 12.7 Paralelismo: patrones de delegación múltiple

Los subagents se ejecutan de dos modos. En **primer plano** el agente principal espera el resultado antes de seguir. En **segundo plano**, el modo por defecto, varios subagents trabajan a la vez mientras tú continúas.

Es el mecanismo adecuado para la búsqueda en paralelo, con varios subagents en zonas distintas de la base de código. También lo usan `/simplify`, con cuatro agentes de revisión en paralelo, y `/batch`, con un subagent por cada unidad de trabajo. En las sesiones interactivas, para que Claude espere tienes que poner `CLAUDE_CODE_FORK_SUBAGENT` a `0` en el bloque `env` de `settings.json` y pedírselo.

Cuando un subagent en segundo plano necesita un permiso, la petición aparece en la sesión principal con el nombre del subagent. Puedes aprobarla, o pulsar `Esc` para denegar esa llamada sin detenerlo. Cuidado: una respuesta válida para el resto de la sesión vale también para la conversación principal.

Un ejemplo con tres revisores:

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
  Tiempo total: ≈60 s en segundo plano, en lugar de 135 s en serie.
```

La ventaja principal es el **aislamiento del contexto**. Cada subagent lee los archivos en su propia pestaña, y al agente principal solo le llegan los tres informes. En segundo plano también se gana tiempo: el total se acerca al del más lento de los tres.

**El ciclo entre desarrollador y revisor.** Los subagents también sirven en secuencia: uno escribe, otro comprueba. El revisor no ha visto nacer el código, así que lo juzga sin conocer las intenciones de quien lo ha escrito. Para una fase de trabajo de cierto peso, como un módulo nuevo de un plugin, pide a Claude que proceda así:

1. El agente principal, o un subagent desarrollador, completa la fase.
2. Un subagent revisor de solo lectura, por ejemplo `wp-security-auditor`, comprueba el resultado y devuelve una lista de problemas. No corrige nada.
3. Quien ha escrito el código arregla los problemas y el revisor vuelve a comprobarlo.
4. Tras tres vueltas se para. Si quedan problemas abiertos, Claude te los enumera y decides tú.

Escribe el máximo de vueltas en la petición. Usa este esquema para el trabajo por fases. En una modificación pequeña la comprobación cuesta más de lo que aporta (véase la [sección 12.9](#129-cuándo-no-usarlos)).

#### Subagents anidados y límites de concurrencia

Un subagent puede delegar en subagents propios. Así, una sola petición puede convertirse en un árbol de agentes, y cada uno consume tokens. Por defecto hay un tope de **tres niveles** por debajo de la conversación principal (v2.1.219). Al llegar al límite, el subagent deja de recibir la herramienta `Agent` y hace el trabajo él mismo.

Dos variables de entorno fijan los límites:

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** indica cuántos niveles se admiten: el valor por defecto es `3`, y con `1` desactivas el anidamiento.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** indica cuántos subagents pueden ejecutarse a la vez: el valor por defecto es 64, o 32 en las máquinas con 4 GB de memoria o menos (v2.1.349). Por encima del umbral aparece `Concurrent subagent limit reached`, y Claude lanza los demás a medida que terminan los primeros.

El segundo límite no vale para las sesiones con `ultracode` activo (véase la [sección 15.11](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos)), para los agentes de los workflows ni para los teammates. Con 64 subagents en paralelo una petición genérica puede salir muy cara: si pagas por consumo, bájalo. Esta configuración desactiva el anidamiento y limita a cinco los subagents en paralelo:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

Con el Agent SDK pasas las dos variables en la opción `env` y puedes añadir un tope de gasto: `max_budget_usd` en Python, `maxBudgetUsd` en TypeScript. Alcanzado el umbral, el SDK rechaza nuevos subagents, detiene los que están en segundo plano y cierra la query con el resultado `error_max_budget_usd`.

**Agent Teams** sirve cuando los agentes tienen que dialogar entre sí. Varias instancias de Claude Code trabajan juntas, con una lista de tareas compartida y un buzón de mensajes. Los teammates se escriben directamente, mientras que un subagent informa al agente principal. Para activar la función, configura `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` en el entorno o en `settings.json`. En la práctica:

- cada sesión tiene un único equipo implícito. Claude añade un teammate cada vez que llama a la herramienta `Agent` con un parámetro `name` (salvo los forks y las llamadas que pasan `isolation`);
- por tanto, incluso un subagent normal al que Claude da un nombre arranca como teammate, sin pedirte confirmación. Para volver a los subagents clásicos, pon la variable a `0`;
- los teammates nacen solo en las sesiones interactivas: con `-p` y en el Agent SDK un subagent con nombre sigue siendo un subagent;
- para un rol reutilizable, pide un teammate *«usando el agent type security-reviewer»*: recibe las herramientas, el modelo y las instrucciones de esa definición de subagent;
- la opción `teammateMode` en `~/.claude/settings.json` decide cómo los ves. El valor por defecto es `"in-process"`, todos en el terminal principal; `"auto"`, `"tmux"` e `"iterm2"` habilitan los paneles en paralelo.

> **⚠️ Función experimental, que hay que manejar con prudencia.** Anthropic declara Agent Teams experimental y desactivada por defecto en la [página oficial](https://code.claude.com/docs/en/agent-teams). Las limitaciones principales:
>
> - si cierras y retomas la sesión, los teammates in-process siguen parados: pide al lead que cree otros nuevos
> - una tarea terminada puede no aparecer como completada, y bloquea las que dependen de ella
> - el apagado es lento: los teammates terminan primero la petición en curso
> - hay **un solo equipo por sesión**, nada de equipos anidados, y el lead no se puede cambiar
> - los subagents lanzados por un teammate in-process se ejecutan solo en primer plano
> - cada teammate arranca con el modo de permiso del lead: no puedes elegir otro distinto al lanzarlo
> - los paneles en paralelo requieren tmux o iTerm2; en Windows, tmux dentro de WSL
>
> Normalmente basta con delegar en varios subagents. Usa Agent Teams para code reviews desde perspectivas distintas, debugging con hipótesis que compiten entre sí o refactorizaciones en las que cada teammate tiene su propia capa.

Si decides usarlos, los eventos de hook `TeammateIdle`, `TaskCreated` y `TaskCompleted` (véase la [sección 13.3, Eventos del ciclo de vida](13-hooks.md#133-eventos-del-ciclo-de-vida)) te dan controles automáticos. Puedes bloquear una tarea mal formada, rechazar el «completado» si fallan los tests o volver a poner a trabajar a un teammate que se ha parado demasiado pronto.

### 12.8 Optimización de costes mediante model routing

Con el campo `model` puedes **enviar las tareas sencillas a Haiku** en lugar de al modelo de la sesión principal. En los planes de pago el de partida es Opus. En la API de Anthropic los alias apuntan hoy a Opus 5.6, Sonnet 5.6 y Haiku 5.5; los precios y la cronología están en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude). Haiku cuesta una fracción de los otros dos. Para buscar patrones en muchos archivos, clasificar y extraer datos estructurados, su calidad basta.

Un caso típico: tienes que encontrar, entre 50 archivos PHP, cuáles usan `$wpdb->query()` con concatenación en lugar de `$wpdb->prepare()`. Es reconocimiento de patrones, no razonamiento de arquitectura.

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

El agente principal en Opus coordina y escribe el informe final; el subagent en Haiku hace el escaneo. Para los subagents de dificultad media, como ejecutar un plan ya escrito, el término medio es `model: sonnet`. La misma lógica guía [`opusplan` en el capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir).

También el effort influye en la factura. Un subagent que se ejecuta en el modelo de la sesión usa también el effort de la sesión. En un modelo distinto usa el nivel que has guardado para ese modelo, o su valor por defecto (v2.1.317). Para fijarlo, escribe el campo `effort` en el frontmatter. `CLAUDE_CODE_SUBAGENT_EFFORT` da un valor por defecto a todos los subagents que no lo indican (v2.1.316).

#### Quién decide el modelo de un subagent

Cuando lanza un subagent, Claude Code elige el modelo en este orden:

1. el parámetro `model` que Claude pasa a la invocación concreta;
2. el campo `model` del frontmatter, donde `inherit` significa «el modelo de la conversación principal»;
3. la variable de entorno `CLAUDE_CODE_SUBAGENT_MODEL`, si está configurada con un alias o un ID de modelo;
4. el modelo de la conversación principal, o el del subagent que lo ha lanzado si está anidado.

`CLAUDE_CODE_SUBAGENT_MODEL` vale también para los teammates y para los agentes de los workflows, pero es un **valor por defecto**. El frontmatter y la elección en cada invocación tienen precedencia, y la variable por sí sola no cambia el modelo de Explore y Plan. Si quieres un solo modelo para todos los subagents, añade `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257). Configurada por sí sola, esta segunda variable hace que los subagents se ejecuten en el modelo de la conversación principal.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

Para el efecto contrario, es decir, impedir que un subagent arranque en Opus, pon la regla `Agent(model:opus)` en la lista `deny` de los permisos. Bloquea las llamadas a la herramienta `Agent` cuyo parámetro `model` vale `opus`; si Claude no pasa el parámetro, la regla no se dispara. El modelo de un subagent personalizado se controla en su frontmatter.

En la misma lista, `Agent(nombre-agente)` desactiva un subagent concreto, aunque sea integrado (por ejemplo `Agent(Explore)`). `Agent` sin paréntesis le quita a Claude la posibilidad de delegar.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 Cuándo NO usarlos

Los subagents no son siempre la opción correcta:

- **Tareas breves**. Si basta con 2-3 archivos, el agente principal acaba antes. Describir la tarea, esperar y leer el resultado cuesta más que el trabajo.
- **Cuando el resumen pierde información**. Si el agente principal tiene que ver el contenido de los archivos, delegar te perjudica: recibe una síntesis, no los datos.
- **Trabajo iterativo**. En una refactorización corriges el rumbo a cada paso: modifico, pruebo, vuelvo a modificar. La herramienta adecuada es el agente principal, con un `/compact` de vez en cuando.
- **Tareas de alto riesgo**. En las operaciones destructivas (borrados, force push, migraciones de base de datos) una mala interpretación sale cara: déjalas en el agente principal, en Plan Mode.

En caso de duda, empieza con el agente principal. Si te das cuenta de que has leído 30 archivos para producir 200 tokens de salida, eso era trabajo para un subagent.

#### Opus 5 y la tendencia a delegar

La guía oficial de prompts para Opus 5 advierte de que el modelo delega con más facilidad que sus predecesores. Delegar compensa en líneas de trabajo grandes e independientes, pero en las tareas pequeñas multiplica costes y tiempos. También Fable 5.2 delega con facilidad en los productos de programación que lo invitan a hacerlo, y los subagents pueden pesar mucho en el coste de una sesión.

En Opus 5 Claude Code añade una instrucción que frena la delegación, pero solo con su propio system prompt, es decir, el preset `claude_code`. Si usas el Agent SDK con un system prompt personalizado, o sin ninguno, tienes que escribirla tú. La guía propone este ejemplo:

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

La frase «do not use subagents to verify» se refiere a las comprobaciones que el modelo lanza por iniciativa propia sobre su trabajo. El revisor que configuras tú para una fase entera ([sección 12.7](#127-paralelismo-patrones-de-delegación-múltiple)) es un caso distinto. La misma guía dice que Opus 5 gestiona bien las parejas de autor y verificador.

Una instrucción orienta al modelo, pero no lo obliga. Para un límite que se mantenga en cualquier caso, usa los controles de la sección 12.7: `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` y, en el Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills y Hooks en comparación

Estos tres mecanismos de extensión se confunden con facilidad (el cuarto, MCP, está en el [capítulo 11](11-mcp.md#11-mcp-integrar-servicios-externos)).

**Qué son**

| **Aspecto** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Qué es | Agente especializado con contexto separado | Playbook reutilizable en el contexto principal | Script que intercepta eventos del ciclo de vida |
| Cómo se escribe | Archivo `.md` con frontmatter YAML | Archivo `SKILL.md` con frontmatter YAML | Comando de shell, endpoint HTTP, herramienta MCP, prompt o agente |
| Dónde viven | `.claude/agents/`, `~/.claude/agents/`, plugins | `.claude/skills/`, `~/.claude/skills/`, plugins | `settings.json` (también managed), plugins, frontmatter de skills y subagents |
| Caso de uso típico | Investigación aislada, revisión especializada, tareas masivas | Convenciones del proyecto, playbooks recurrentes, conocimiento del dominio | Validación de comandos, auditoría, bloqueo de operaciones arriesgadas |

**Cómo trabajan**

| **Aspecto** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Cómo se activa | Delegación del agente principal o `@agent-name` explícito | Coincidencia automática con la `description` o `/skill-name` | Automáticamente ante un evento |
| Ámbito del contexto | Ventana de contexto separada | Inline en el contexto principal | Efecto secundario; puede inyectar contexto con `additionalContext` |
| Salida | Resumen al agente principal | Contenido integrado en la conversación | Decisión (`allow/deny/ask` en `PreToolUse`) o acción |

En una línea: **una Skill enriquece al agente principal, un Subagent lo sustituye en la tarea delegada, un Hook interviene alrededor del agente principal sin formar parte de él**.

A menudo se combinan: una Skill hace que se delegue una tarea en un Subagent, y un Hook controla sus llamadas a herramientas.

---

> ← [11. MCP: integrar servicios externos](11-mcp.md) | [Índice](README.md) | [13. Hooks: automatizar el ciclo de vida de Claude Code](13-hooks.md) →
