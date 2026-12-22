# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. El primer proyecto de principio a fin](03-primer-proyecto.md) | [Índice](README.md) | [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) →

---

## 4. Comandos y atajos esenciales

Claude Code es una aplicación **command-first**: sin menús desplegables, sin paletas de botones, sin preferencias escondidas en ventanas de diálogo. Todo se hace con tres tipos de sintaxis que aprenderás una vez y usarás miles de veces. Este capítulo explica primero la filosofía y después entra en el detalle de los comandos más usados en el día a día.

### 4.1 La sintaxis de comandos: por qué funciona así

Quien viene de una aplicación de escritorio espera menús, iconos, atajos con su etiqueta debajo del botón. Claude Code no tiene nada de eso: se maneja **escribiendo**, a través de tres familias de sintaxis:

- **Flags de CLI** (pasados a `claude` desde el terminal): `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. Definen **cómo se inicia** una sesión.
- **Slash commands** (escritos dentro de la sesión interactiva): `/init`, `/clear`, `/plan`, `/model`. Cambian el estado o ejecutan acciones **durante** la sesión.
- **Atajos de teclado**: `Shift+Tab`, `Esc Esc`, `Alt+P`. Modifican el comportamiento y los modos **al vuelo**.

A primera vista puede asustar: sin un menú donde «mirar», ¿cómo se descubre lo que existe? La respuesta es el selector: escribe `/` a solas en la sesión y se abre la lista filtrable de todos los slash commands disponibles, los integrados, los instalados por plugins y los que has añadido tú. Escribe `/co` y filtras a `/compact`, `/config`, `/copy`, `/continue`, `/cost`. Lo mismo vale para `claude --help` desde el terminal en el caso de los flags.

El principio es el que adoptan git, vim, SQL y casi todas las herramientas profesionales del terminal: **eficiencia por encima de la facilidad de descubrimiento**. Aprender un comando cuesta más que pulsar un botón la primera vez; pero el comando lo tecleas en medio segundo cien veces seguidas, y en una sesión de trabajo intensa marca la diferencia. Una vez interiorizado que `/clear` reinicia el contexto, no vuelves a buscar un botón «nuevo chat», porque dos caracteres son más rápidos que cualquier clic.

> **Una mentalidad útil**. Piensa en el prompt como en una shell potenciada. En bash escribes `git status`, en Claude Code escribes `/context`. La diferencia no es cosmética: el modelo lee tu entrada y decide qué hacer, pero los comandos integrados que empiezan por `/` o los atajos con modificador son **deterministas**: actúan sobre el entorno de la sesión, no sobre el agente (las skills invocadas como slash commands, como `/code-review` o `/simplify`, son en cambio prompts ejecutados por el modelo: [sección 4.4](#44-slash-commands-el-corazón-de-la-sesión-interactiva)). Es la misma distinción que hay entre un comando de shell y una petición en lenguaje natural al modelo.

Tres prefijos especiales hacen la experiencia aún más fluida: `@` para referirse a un archivo o a un subagent (ver [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)), `!` para ejecutar una línea de shell sin interpretación del modelo, `/` para el selector de comandos. Los trato en detalle en 4.8.

> **Aviso de evolución.** Claude Code introduce nuevos slash commands casi en cada release: de los ~30 de mediados de 2025 a los 90+ de abril de 2026, hasta las más de 110 entradas (comandos integrados y skills incluidas) de la referencia oficial de octubre de 2026. Esta guía documenta los comandos más estables y usados en el momento de escribirla. Para la lista viva y completa: `claude --help` desde el terminal, `/help` o `/` dentro de la sesión, y la [referencia oficial de la CLI](https://code.claude.com/docs/en/cli-reference).

### 4.2 Flags de CLI esenciales

Son los flags que usarás cada día: los resumo en una tabla y después profundizo en los más importantes.

| Flag | Forma corta | Qué hace |
|---|---|---|
| `claude` | — | Inicia una sesión interactiva |
| `claude "prompt"` | — | Inicia con un prompt inicial ya escrito |
| `claude --continue` | `-c` | Reanuda la sesión más reciente en el directorio |
| `claude --resume` | `-r` | Abre un selector de las sesiones pasadas para elegir |
| `claude --print "prompt"` | `-p` | Modo no interactivo (headless): ejecuta, imprime, sale |
| `claude --model <nombre>` | — | Elige el modelo (p. ej. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <modo>` | — | Inicia en un modo de permisos concreto (`default` o su alias `manual`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --output-format <fmt>` | — | Formato de salida: `text`, `json`, `stream-json` (para pipelines de CI/CD) |
| `claude --add-dir <path>` | — | Añade directorios de trabajo accesibles además del `cwd` |
| `claude --dangerously-skip-permissions` | — | Omite todas las confirmaciones. Solo en entornos aislados (ver capítulo 9) |
| `claude --version` | `-v` | Muestra la versión instalada |
| `claude --help` | `-h` | Lista los flags principales |

#### `-p` / `--print`: modo headless

Es el flag que abre Claude Code al mundo de la automatización: ejecuta un único prompt, imprime la salida y sale, sin abrir ninguna sesión interactiva. Es el pilar de toda integración CI/CD:

```bash
# Ejemplo: revisión automática de los cambios de una PR
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline: pasar un archivo por stdin
cat changelog.md | claude -p "Resume este changelog en 5 bullet points"
```

Combinado con `--output-format json` produce una salida estructurada que los pasos siguientes del pipeline pueden parsear. Ver también `--max-turns` y `--max-budget-usd` en 4.3 para limitar la ejecución.

#### `-c` / `--continue` y `-r` / `--resume`

Son las dos sintaxis para retomar una conversación, y la diferencia es simple:

- `claude -c` abre **la última sesión** en este directorio. Caso de uso: cerraste la sesión hace diez minutos y quieres retomarla desde ahí.
- `claude -r` abre un **selector interactivo** que muestra todas las sesiones pasadas (con nombre, fecha, primer prompt). Caso de uso: quieres volver a aquella conversación de hace tres días sobre el refactor del módulo auth.

Ambos aceptan también un prompt adicional para continuar con una petición nueva:

```bash
claude -c "Continúa desde el punto del refactor: ahora añade los tests"
```

#### `--model` y sus alias

Tres alias principales (`sonnet`, `opus`, `haiku`; en octubre de 2026 `haiku` resuelve a Haiku 5.5, que requiere la v2.1.293 o posterior) más el modo híbrido `opusplan` (ver [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)) y la sintaxis con el ID completo (`claude-sonnet-5-5`, `claude-opus-5-5`, etc.); a estos se suman `fable` para la clase superior y `best`, que apunta a Fable donde esté disponible y, si no, a Opus. Los alias se actualizan automáticamente al modelo más reciente: el mismo `--model sonnet` escrito hoy o dentro de un mes puede apuntar a versiones distintas del modelo. Para la reproducibilidad en CI/CD usa el ID completo: desde la generación 4.6 en adelante, también los ID sin fecha, como `claude-opus-5-5`, son snapshots fijos que no cambian con el tiempo.

### 4.3 Flags de CLI avanzados

Una selección de flags especializados, agrupados por escenario. La lista actualizada es siempre la de [`claude --help`](https://code.claude.com/docs/en/cli-reference).

| Categoría | Flags principales | Cuándo los necesitas |
|---|---|---|
| Ejecución acotada | `--max-turns N`, `--max-budget-usd X` | Limitar coste o profundidad en modo headless |
| Salida estructurada | `--output-format json` o `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Parsing automático en pipelines, validación de esquema |
| Sesiones avanzadas | `--fork-session`, `--session-id <UUID>`, `--name "<nombre>"` (`-n`), `--no-session-persistence` | Branching, ID controlado, sesiones efímeras |
| MCP y plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Configuración fina de herramientas e integraciones |
| Sesiones en la nube y remotas | `--cloud "task"` (el viejo `--remote` es un alias obsoleto), `--remote-control [nombre]` (`--rc`), `--teleport`, `--from-pr <número>` | Iniciar sesiones en la nube, controlar la local desde claude.ai, traerlas de vuelta al terminal |
| Worktrees y equipos | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Trabajo en paralelo en ramas aisladas con git worktree |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Personalizar o ampliar las instrucciones de sistema |
| Subagents inline | `--agent <nombre>`, `--agents '{"name":{"prompt":"..."}}'` | Definir subagents al vuelo sin crear archivos |
| Diagnóstico | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Troubleshooting de hooks, MCP, comportamientos anómalos; `--safe-mode` arranca sin personalizaciones (CLAUDE.md, skills, hooks, MCP) |
| Rendimiento | `--bare`, `--exclude-dynamic-system-prompt-sections` | Arranque rápido para scripts, optimización de la caché |
| Effort/thinking | `--effort <nivel>`: `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Compromiso entre velocidad y profundidad |

A estos se suman los **subcomandos**, es decir, los comandos separados que no usan el prefijo `claude` como argumento de sesión (el panorama en octubre de 2026):

| Subcomando | Qué hace |
|---|---|
| `claude doctor` | Diagnóstico de la instalación |
| `claude install [versión]`, `claude update` | Instala o actualiza la CLI |
| `claude auth login`, `logout`, `status` | Gestiona la autenticación |
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Gestionan plugins y servidores MCP |
| `claude setup-token` | Token de larga duración para CI |
| `claude agents` | Ya no lista los subagents, sino que abre la *agent view*, la vista desde la que se monitorizan y se lanzan sesiones paralelas |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Gestionan las sesiones en segundo plano una a una desde la shell |
| `claude ultrareview [target]` | La revisión en la nube en modo no interactivo; en sesión `/ultrareview` es desde la v2.1.223 un alias de `/code-review ultra` |
| `claude import [source]` | Importa la configuración de Codex, Gemini CLI o Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Las reglas del clasificador del auto mode |
| `claude project purge [path]` | Borra todo el estado local de un proyecto |

La lógica es simple: los **flags** modifican el arranque de una sesión, los **subcomandos** ejecutan acciones administrativas sin abrirla.

### 4.4 Slash commands: el corazón de la sesión interactiva

Una vez dentro de la sesión, los **slash commands** son la forma de decirle a Claude Code «haz esto en concreto» sin ambigüedad. La distinción importante es entre:

- **Slash commands integrados**: parte del producto base (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`, etc.). Son los ladrillos del sistema.
- **Skills** invocadas como slash commands (`/code-review`, `/simplify`, `/loop`, `/batch`, etc.). Son playbooks documentados en el [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión) y se comportan como slash commands porque Anthropic eligió la misma sintaxis: escribes `/` y lo ves todo junto.
- **Comandos custom** que puedes definir tú en `.claude/commands/`, el formato más antiguo, hoy fusionado con las skills pero todavía funcional (ver la sección 15.6, [Custom slash commands](15-workflows-avanzados.md#156-custom-slash-commands)); aparecerán en el mismo selector.
- **Prompts MCP**: los servidores MCP instalados pueden exponer comandos con el formato `/mcp__<server>__<prompt>`.

Todos acaban en el mismo selector cuando escribes `/`, y puedes filtrarlo desde el teclado escribiendo las primeras letras.

### 4.5 Slash commands esenciales

En octubre de 2026 la referencia oficial enumera más de 110 entradas entre comandos integrados y skills incluidas (más los que añaden plugins y MCP), y la lista crece con cada release. Esta tabla es una **selección cuidada** de los comandos que encontrarás más a menudo en el día a día: para la lista viva y completa lanza `/help` en la sesión o consulta la [referencia oficial](https://code.claude.com/docs/en/commands).

| Comando | Qué hace |
|---|---|
| `/help` | Lista todos los comandos disponibles |
| `/init` | Genera `CLAUDE.md` analizando el proyecto |
| `/plan [descripción]` | Entra en Plan Mode (sin modificar archivos) |
| `/clear [nombre]` | Nueva conversación con el contexto vacío; el nombre etiqueta la anterior en `/resume` (alias: `/reset`, `/new`) |
| `/compact [instrucciones]` | Comprime la conversación en un resumen |
| `/context [all]` | Muestra el uso del contexto con sugerencias; `all` amplía el detalle |
| `/memory` | Gestión de Auto Memory y de los archivos `CLAUDE.md` cargados |
| `/tasks` | Trabajo en segundo plano de la sesión, subagents incluidos (alias: `/bashes`) |
| `/hooks` | Visor de solo lectura de la configuración de hooks activa |
| `/model [nombre]` | Cambia de modelo y lo guarda como predeterminado para las sesiones siguientes |
| `/effort [nivel]` | Fija el effort: de `low` a `xhigh`, `max`, `auto`; también `status` y `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Activa/desactiva el fast mode (solo Opus 5.5, Opus 5, Opus 4.8) |
| `/rewind` | Rebobina código y conversación hasta un checkpoint (alias: `/checkpoint`, `/undo`) |
| `/branch [nombre]` | Crea una rama de la conversación actual y te lleva a ella |
| `/fork [prompt]` | Copia la conversación en una nueva sesión en segundo plano |
| `/subtask <task>` | Encarga una tarea lateral a un subagent que hereda la conversación |
| `/rename [nombre]` | Renombra la sesión actual para encontrarla en `/resume`; sin nombre genera uno a partir de la conversación |
| `/resume [sesión]` | Reanuda una conversación (alias: `/continue`) |
| `/diff` | Visor de diff interactivo (cambios sin commit + diff por turno) |
| `/copy [N]` | Copia la última respuesta al portapapeles; con `N` copia la enésima desde el final. Si hay bloques de código abre un selector (`w` guarda en un archivo, útil por SSH) |
| `/usage` | Coste de la sesión, límites del plan, estadísticas (alias: `/cost`, `/stats`) |
| `/btw [pregunta]` | Pregunta al margen que no contamina el historial (sin tool use); sin pregunta reabre la última |
| `/code-review [nivel]` | Revisión del diff o de una PR; `ultra` la ejecuta en la nube (alias: `/review`) |
| `/security-review` | Busca vulnerabilidades en los cambios de la rama respecto a la rama por defecto de `origin` |
| `/recap` | Resumen en una línea de la sesión actual |
| `/config [clave=valor]` | Panel de settings (tema, modelo, output style, etc.); con `clave=valor` fija el ajuste sin abrirlo |
| `/exit` o `/quit` | Cierra la sesión |

> Si un comando de la tabla no aparece en el selector, tu instalación probablemente va unas cuantas releases por detrás: actualízala con `claude update`.

#### `/init` — generar CLAUDE.md para un proyecto nuevo

Ver el capítulo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory). En síntesis: lanzado desde la raíz del proyecto, analiza la estructura, los archivos de configuración y las dependencias, y produce un borrador de `CLAUDE.md` para pulir a mano. Es el primer comando que hay que lanzar en un repositorio nuevo.

#### `/plan` y Plan Mode

Ver el capítulo [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir). Claude analiza, puede lanzar comandos de shell de exploración y propone un plan, pero no modifica los archivos hasta que lo apruebes. Es la función más importante para un uso seguro de la CLI.

#### `/clear`, `/compact`, `/context` — gestión del contexto

Ver el capítulo [8. Gestión del contexto](08-contexto.md#8-gestión-del-contexto). En tres comandos:

- `/clear` lo borra todo y arranca de nuevo con una sesión limpia.
- `/compact` resume la conversación conservando las decisiones clave y libera tokens.
- `/context` muestra cuánto estás consumiendo y te dice si es el momento de intervenir.

Ejemplo concreto:

```
[Después de leer 30 archivos y hacer un refactor pesado]
/context
> Context usage: 78% (156k / 200k tokens)
>   Tool results: 112k (archivos leídos, salida de build)
>   Conversation: 38k

/compact manteniendo la decisión de usar el patrón Repository
> [conversación comprimida, contexto liberado]
```

#### `/memory` — Auto Memory

Ver el capítulo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory). Muestra los archivos `CLAUDE.md` cargados en la sesión actual, permite activar o desactivar Auto Memory y abre la carpeta de las memorias.

#### `/agents` — subagents

Ver el capítulo [12. Subagents](12-subagents.md#12-subagents-orquestar-trabajo-especializado). El asistente interactivo que creaba y gestionaba los subagents se eliminó en la v2.1.198: hoy `/agents` se limita a recordar que los subagents se crean pidiéndoselo a Claude, o escribiendo directamente los archivos en `.claude/agents/` (proyecto) o `~/.claude/agents/` (usuario). Para ver los que están trabajando en la sesión actual, incluidos los que ya han terminado, se usa `/tasks`; `/list-agents` (alias `/peers`, solo donde está activa la mensajería entre sesiones, introducida en la v2.1.224) enumera en cambio subagents, teammates y otras sesiones a las que Claude puede escribir.

#### `/hooks` — inspección de la configuración de hooks

Ver el capítulo [13. Hooks](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code). Muestra la configuración de hooks activa: para cada evento, cuántos hooks hay registrados y desde qué archivo de settings. **Solo lectura**: para modificar los hooks tienes que editar `settings.json` directamente.

#### `/model` y `/effort` — elegir el modelo adecuado

Ver el capítulo [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir) (apartado `opusplan`). `/model` abre el selector y te permite cambiar de modelo en tiempo de ejecución; desde la v2.1.153 guarda además la elección como predeterminada para las sesiones siguientes (en el selector `Enter` guarda el valor por defecto, `s` cambia solo la sesión actual, mientras que el flag `--model` y la variable `ANTHROPIC_MODEL` siguen limitados a una sola sesión). `/effort` regula el «nivel de esfuerzo» del modelo (cuanto más alto, más aumentan el tiempo de razonamiento, la calidad potencial de la salida y el coste). El valor por defecto es `medium` en Opus 5.5, Sonnet 5.5 y Haiku 5.5 y `high` en los demás modelos que admiten el effort. Su comportamiento sigue el de `/model`:

- desde la v2.1.251 el nivel elegido se **guarda por modelo**, de modo que cada modelo conserva el suyo cuando pasas de uno a otro; `Enter` en el slider (o un nivel escrito después de `/effort`) lo guarda como predeterminado, mientras que `s` lo aplica solo a la sesión actual (desde la v2.1.257);
- `max` vale siempre y únicamente para la sesión en curso, `auto` borra el nivel guardado para el modelo activo y lo devuelve a su valor por defecto, `/effort status` imprime el nivel en uso;
- **Ultracode** no es un nivel de effort sino un interruptor aparte: cuando está activo, Claude orquesta un [workflow dinámico](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos) (sección 15.11) para las tareas de cierta envergadura. Desde la v2.1.284 se enciende y se apaga con `Tab` en el slider o con `/effort ultracode [on|off]`, sin forzar ya el nivel a `xhigh`.

Para pedir un razonamiento más profundo en un solo turno sin tocar el ajuste de la sesión basta con insertar la palabra `ultrathink` en el prompt: Claude Code la reconoce y añade una instrucción al contexto, mientras que el effort enviado a la API no cambia.

#### `/rewind`, `/branch`, `/fork` — checkpoints de la conversación

Comandos relacionados para gestionar el «tiempo» en la sesión:

- `/rewind` rebobina hasta un **punto anterior** de la conversación y restaura el estado (código y contexto), o bien resume la parte de la conversación que empieza en el mensaje elegido. Es un comando potente para quien experimenta: lo usas cuando un camino ha resultado equivocado y quieres retroceder N pasos. Desde la v2.1.108 `/undo` ya no es un comando aparte sino un alias de `/rewind`.
- `/branch [nombre]` crea una **rama** de la conversación en el punto actual y te lleva a ella: la conversación original queda intacta, mientras tú continúas en una línea paralela. Caso de uso: tienes una idea alternativa y quieres explorarla sin perder el hilo principal; vuelves a la original con `/resume`.
- `/fork [prompt]` desde la v2.1.212 copia la conversación en una **nueva sesión en segundo plano**, visible en `claude agents`, mientras tú sigues trabajando en la actual. El comportamiento anterior, es decir, un subagent que hereda toda la conversación y al terminar trae aquí el resultado, ha pasado a `/subtask <task>`. Cómo elegir entre los tres en la práctica se retoma en [Fork de la conversación](15-workflows-avanzados.md#1510-fork-de-la-conversación) (sección 15.10).

#### `/btw` — la pregunta al margen

Es un comando poco conocido pero útil: te permite hacer una pregunta que **no quieres en el historial** de la sesión. Claude la ve y responde basándose en el contexto actual, pero la conversación no se ensucia y no se ejecuta ningún tool use. Ejemplo:

```
/btw ¿qué diferencia hay entre @wordpress/scripts y @wordpress/create-block?
> [Claude responde desde su conocimiento, ningún archivo leído, ninguna edición]
```

Es perfecto para aclaraciones rápidas durante una tarea larga, sin perder el hilo. Desde la v2.1.212 las preguntas al margen tienen además un historial: `/btw` sin argumentos reabre el panel en el último intercambio, las respuestas anteriores se hojean con `Shift+←` y `Shift+→` (o `[` y `]`) y `x` las borra; el historial vive en memoria y desaparece al cerrar Claude Code.

#### `/code-review` — encontrar los bugs antes del commit

Es una skill incluida ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)) que relee los cambios de tu rama en busca de **bugs de corrección** y, según el modelo y el nivel de effort, señala también reutilizaciones perdidas, simplificaciones e ineficiencias. Sin argumentos examina los commits de la rama que todavía no están en su upstream más los cambios sin commit; si la rama no tiene upstream, la comparación se hace con `main` o con el commit anterior. El trabajo corre en un **subagent en segundo plano** con una ventana de contexto propia, así que puedes seguir trabajando mientras la revisión avanza, y los resultados llegan a la conversación cuando ha terminado. La revisión sigue tu `CLAUDE.md`, también en modo `-p`, y funciona en todos los planes: cuenta para el uso de la sesión como cualquier otra petición.

El primer argumento es el **nivel**: con `low` ves solo los hallazgos de los que Claude está más seguro, es decir, pocos falsos positivos, mientras que de `medium` a `max` la cobertura se amplía. Si no indicas un nivel, Claude Code reutiliza el último que escribiste, aunque fuera en una sesión anterior, y lo señala con un aviso; `ultra` es un caso aparte, porque traslada la revisión a la nube (ver la tabla de la [sección 4.6](#46-slash-commands-para-workflows-concretos)). Después del nivel y de los flags puedes indicar **qué** revisar: el número de una pull request, una rama, un intervalo de commits o una ruta.

```
# Revisión de la rama actual, con el nivel usado la última vez
/code-review

# Cobertura amplia sobre la pull request 1234
/code-review high 1234

# Solo src/auth, aplicando las correcciones de inmediato
/code-review medium --fix src/auth

# Los últimos 15 commits, sin límite de hallazgos
/code-review --max-findings all HEAD~15..HEAD
```

Dos flags cambian el resultado final: `--fix` pide a Claude que aplique las correcciones al working tree (los cambios pasan de todos modos por tu modo de permiso y, como vienen de un subagent, `/rewind` no los deshace todos: para volver atrás usa git), mientras que `--comment` publica los hallazgos como comentarios inline en la pull request de GitHub o como nota en una merge request de GitLab, a través de la CLI `glab`. Si escribes una skill de proyecto llamada `code-review`, esta ocupa el lugar de la incluida, y para impedir que Claude inicie la revisión por iniciativa propia basta con establecer `"code-review": "user-invocable-only"` dentro de `skillOverrides` en `settings.json`. Los comandos vecinos tienen cometidos distintos: `/simplify` busca solo limpiezas del código y las aplica, sin buscar bugs, y `/verify` arranca la aplicación para comprobar que un cambio funciona de verdad.

#### `/security-review` — las vulnerabilidades de la rama

Donde `/code-review` busca errores de lógica, `/security-review` mira los mismos cambios con los ojos de quien tiene que defenderlos: compara tu rama con la rama por defecto del remoto `origin` y señala los riesgos típicos, como inyecciones, problemas de autenticación y autorización, exposición de datos sensibles. Es uno de los comandos que Claude puede invocar por sí mismo mediante la herramienta Skill, así que se presta también a una petición en lenguaje natural («comprueba la seguridad de estos cambios antes de la PR»).

```
# Antes de abrir la pull request
/security-review
```

El único requisito práctico es que exista la referencia `origin/HEAD`, es decir, la indicación de cuál es la rama por defecto del remoto. En un clon completo está siempre, pero falta en los checkouts de una sola rama, en los pipelines de CI y en los repositorios sin `origin`; en esos casos el comando se detiene con un error `ambiguous argument 'origin/HEAD...'`, que se resuelve creando la referencia:

```bash
# Pregunta al remoto cuál es su rama por defecto
git fetch origin
git remote set-head origin --auto

# Como alternativa, indicándola explícitamente
git remote set-head origin main
```

Hay que tratarlo por lo que es: un segundo par de ojos, útil para detectar los descuidos más comunes, no una auditoría de seguridad. Las reglas de permiso y los guardarraíles del [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles) siguen siendo la defensa principal.

### 4.6 Slash commands para workflows concretos

La tabla siguiente los agrupa, con una fila por categoría; todos estos comandos están documentados en detalle en la [referencia oficial](https://code.claude.com/docs/en/commands).

| Categoría | Comandos |
|---|---|
| Revisión en la nube | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Code review y verificación local | `/code-review [nivel] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Ejecución y batch | `/batch <instrucción>`, `/loop [interval] [prompt]`, `/schedule [descripción]` (alias `/routines`), `/goal [condición]`, `/deep-research <pregunta>` |
| Modelo y contexto | `/advisor [modelo]`, `/autocompact [tokens]`, `/add-dir <path>` |
| Diagnóstico y troubleshooting | `/doctor`, `/debug [descripción]`, `/heapdump`, `/usage` |
| Exportación | `/export [filename]`, `/copy [N]` |
| Experiencia de terminal | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui default` o `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Integración IDE/web | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| MCP, plugins y skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Permisos y configuración | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [petición]` |
| Estado y estadísticas | `/status`, `/insights`, `/release-notes`, `/team-onboarding` |
| Auth, perfil y límites | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/rate-limit-options`, `/usage-credits` |
| Migración e integraciones | `/import [origen]` (desde Codex, Gemini CLI o Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Artifacts (donde estén disponibles) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Accesibilidad y entrada | `/voice`, con modo opcional `hold`, `tap` u `off` |
| Tareas en segundo plano | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Aprendizaje y feedback | `/powerup`, `/feedback`, `/bug` |

### 4.7 Atajos de teclado

Los agrupo por ámbito de uso.

#### Modos de permiso (el ciclo principal)

`Shift+Tab` **cicla** entre los modos de permiso: `default` (que el indicador llama *Manual*) `→ acceptEdits → plan`, seguidos, cuando están disponibles, de `bypassPermissions` y por último de `auto`; desde `auto` la primera pulsación devuelve a `default`. No es un binding de «Plan Mode»: es un selector de modo. Como desde la v2.1.284 las sesiones interactivas arrancan en `auto` en todos los planes, para llegar a Plan Mode desde una sesión recién abierta hacen falta tres pulsaciones (desde `default` bastan dos); para salir, pulsa hasta volver al modo deseado. El estado actual se indica siempre en la barra del prompt. En Windows, cuando el runtime no habilita el modo de entrada VT, el mismo ciclo está asignado a `Alt+M`.

#### Modelo y thinking

| Atajo | Acción |
|---|---|
| `Alt+P` (`Option+P` en macOS) | Abre el selector de modelo sin borrar el prompt en curso |
| `Alt+T` (`Option+T` en macOS) | Activa o desactiva el extended thinking; sin efecto en Opus 5.5, Sonnet 5.5 y Fable, que razonan siempre |
| `Alt+O` (`Option+O` en macOS) | Activa o desactiva el fast mode (solo Opus 5.5, Opus 5, Opus 4.8, como `/fast` en la [sección 4.5](#45-slash-commands-esenciales)) |

En macOS `Option+P` requiere la configuración *Option as Meta key* en el terminal; `Option+T` funciona también sin ella, desde la v2.1.132.

#### Sesión y flujo

| Atajo | Acción |
|---|---|
| `Ctrl+C` | Interrumpe la operación en curso; en reposo, la primera pulsación vacía la entrada y la segunda sale |
| `Ctrl+D` | Sale de la sesión: la primera pulsación pide confirmación, la segunda en menos de 800 ms cierra |
| `Esc` | Interrumpe a Claude a mitad de turno, conservando el trabajo hecho; cierra los diálogos |
| `Esc Esc` | Con texto en la entrada lo borra y lo guarda en el historial; con la entrada vacía abre el menú de `/rewind` |
| `Ctrl+L` | Redibuja la pantalla (entrada y conversación se mantienen) |
| `Ctrl+S` | Aparta el prompt en curso; con la entrada vacía lo restaura |
| `Ctrl+V` | Pega una imagen desde el portapapeles (`Alt+V` en Windows y WSL) |
| `Ctrl+T` | Muestra u oculta la checklist de tareas de Claude |
| `Ctrl+Enter` | Envía de inmediato los mensajes en cola (desde la v2.1.275) |
| `?` | Con la entrada vacía, abre el panel de atajos |
| `Ctrl+B` | Manda a segundo plano las tareas en ejecución (usuarios de tmux: dos veces) |
| `Ctrl+X Ctrl+K` | Termina todos los agentes en segundo plano (dos veces en 3 segundos para confirmar) |

Un mensaje escrito y enviado con `Enter` mientras Claude trabaja no interrumpe el turno: va **a la cola**, y Claude lo lee en cuanto terminan las llamadas a herramientas en curso; los comandos y las líneas `!` en cola arrancan en cambio al final del turno, en el orden en que los escribiste. `Flecha arriba` desde la primera línea de la entrada recupera lo que hay en cola para modificarlo.

#### Transcript e historial

| Atajo | Acción |
|---|---|
| `Ctrl+O` | Abre el visor del transcript (muestra el tool use en detalle, las llamadas MCP expandidas) |
| `Ctrl+R` | Búsqueda inversa en el historial de prompts |
| `Flechas arriba/abajo` (o `Ctrl+P`/`Ctrl+N`) | Navega por el historial |

Dentro del visor del transcript (`Ctrl+O`) `q` o `Esc` cierran. El resto depende del renderer: en el clásico `Ctrl+E` expande y contrae todo el contenido; en el renderer a pantalla completa (`/tui fullscreen`) `[` escribe toda la conversación en el scrollback para `Cmd+F` y copiar, `v` la abre en `$VISUAL`/`$EDITOR`, `{` y `}` saltan entre prompts y `?` muestra los atajos disponibles.

#### Edición del prompt (estilo readline)

| Atajo | Acción |
|---|---|
| `Ctrl+A` | Inicio de línea |
| `Ctrl+E` | Fin de línea |
| `Ctrl+K` | Borra hasta el fin de línea |
| `Ctrl+U` | Borra hasta el inicio de línea |
| `Ctrl+W` | Borra hasta el espacio anterior (una ruta entera de un golpe) |
| `Ctrl+Y` | Vuelve a pegar el último texto borrado |
| `Alt+B` / `Alt+F` | Mueve el cursor una palabra atrás / adelante |
| `Ctrl+G` o `Ctrl+X Ctrl+E` | Abre el prompt en `$EDITOR` para ediciones complejas |
| `Ctrl+_` | Deshace el último cambio en la entrada |

Son las mismas convenciones de `bash`/`zsh`/Emacs: si vienes del terminal Unix, ya las conoces.

#### Multilínea

| Método | Disponibilidad |
|---|---|
| `\` + `Enter` | Todos los terminales (el más fiable) |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Apple Terminal, Windows Terminal (nativo) |
| `Option+Enter` (macOS) | Tras configurar *Option as Meta* |
| `Ctrl+J` | Cualquier terminal (sintaxis nativa de readline) |

En VS Code, Cursor, Devin Desktop, Alacritty y Zed hay que ejecutar `/terminal-setup` la primera vez, para que instale el binding de `Shift+Enter`.

#### Modo Vi

Si vienes de Vim, actívalo con `/config` → Editor mode → Vim. Tendrás NORMAL/INSERT/VISUAL completos con motions (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) y operadores (`d`, `c`, `y`, `>`/`<`). Documentación completa en [interactive-mode#vim-editor-mode](https://code.claude.com/docs/en/interactive-mode).

### 4.8 La sintaxis `@`, `!`, `/` — los tres prefijos que lo cambian todo

Tres caracteres sueltos, colocados al inicio de la entrada o inline, activan atajos potentes: son la versión «Claude Code» de la sustitución con dólar de bash o de las referencias de Markdown.

#### `/` — el selector de comandos

Escrito al inicio de la línea abre el selector filtrable de **todos** los slash commands disponibles en la sesión: integrados, skills, comandos custom, prompts MCP. Si sigues escribiendo restringes la lista: es la forma de descubrir qué hay sin leer documentación.

```
/co
> /compact     Comprimir conversación...
> /config      Abrir panel de settings...
> /context     Mostrar uso del contexto...
> /continue    Alias de /resume...
> /copy        Copiar última respuesta...
> /cost        Alias de /usage...
```

#### `!` — bash inline

Escrito al inicio de la línea, ejecuta **directamente la línea como comando de shell**, sin interpretación ni aprobación del modelo. La salida entra en la sesión como mensaje. Equivale a salir un momento del terminal de Claude para lanzar un comando rápido, sin perder el hilo:

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

Perfecto para comprobaciones rápidas (`git status`, `ls`, `pwd`, `echo $VAR`) sin tener que decirle a Claude *«ejecuta, por favor...»*. Dos detalles que conviene conocer:

- desde la v2.1.186 Claude **responde automáticamente** a la salida en cuanto llega al transcript, lo que resulta cómodo con `! npm test` (obtienes la explicación de los fallos sin un segundo prompt) pero cuesta lo mismo que un prompt normal; quien prefiera el comportamiento antiguo, con la salida añadida al contexto sin respuesta, establece `"respondToBashCommands": false` en `settings.json`;
- los comandos escritos con `!` corren **fuera de la sandbox** incluso cuando la has activado, porque la sandbox se aplica a los comandos lanzados por Claude (la excepción son las sesiones en modo sandbox *strict*).

#### `@` — referencias a archivos y subagents

Escrito inline (en medio de una frase) abre un selector que autocompleta:

- **Rutas de archivos y carpetas** del proyecto: escribes `@src/` y con el tabulador llegas a `src/claude-code-guide-it.md`. Claude lee la ruta insertada como referencia al archivo.
- **Subagents disponibles**: `@agent-wp-security-auditor` para invocar explícitamente un subagent custom (ver [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)).

Ejemplo combinado:

```
Revisa @src/claude-code-guide-it.md en busca de erratas en los capítulos 5 y 6.
Cuando encuentres una sección que hable de seguridad,
delega en @agent-wp-security-auditor para una auditoría más profunda.
```

Los tres prefijos no son «comandos avanzados»: son la **forma cotidiana** de trabajar rápido en Claude Code una vez que los has asimilado.

---

> ← [3. El primer proyecto de principio a fin](03-primer-proyecto.md) | [Índice](README.md) | [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) →
