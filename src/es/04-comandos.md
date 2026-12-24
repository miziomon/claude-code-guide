# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. El primer proyecto de principio a fin](03-primer-proyecto.md) | [Índice](README.md) | [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) →

---

## 4. Comandos y atajos esenciales

Claude Code se maneja escribiendo: no tiene menús desplegables ni botones. Este capítulo explica primero las tres familias de comandos y después los que usarás cada día.

### 4.1 La sintaxis de comandos: por qué funciona así

Las tres familias actúan en momentos distintos:

- **Flags de CLI**, que se pasan a `claude` desde el terminal: `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. Deciden cómo se inicia una sesión.
- **Slash commands**, que se escriben dentro de la sesión: `/init`, `/clear`, `/plan`, `/model`. Cambian el estado o ejecutan una acción.
- **Atajos de teclado**: `Shift+Tab`, `Esc Esc`, `Alt+P`. Cambian modos y ajustes mientras trabajas.

Sin un menú, ¿cómo descubres lo que existe? Escribe solo `/` en la sesión: se abre una lista filtrable de todos los slash commands, incluidos los de los plugins y los tuyos. Con `/co` quedan, entre otros, `/compact`, `/config`, `/copy`, `/continue` y `/cost`. Para los flags tienes `claude --help` desde el terminal.

Es el mismo principio de git, vim y SQL: **la eficiencia por encima de la facilidad de descubrimiento**. La primera vez, aprender un comando cuesta más que un clic. Después lo tecleas en medio segundo, cien veces al día.

> **Comandos y peticiones.** Piensa en el prompt como en una shell: en bash escribes `git status`, en Claude Code escribes `/context`. Casi todos los comandos integrados y los atajos son **deterministas**: actúan sobre la sesión sin pasar por el modelo. En cambio, las skills invocadas como slash commands, por ejemplo `/code-review` o `/simplify`, son prompts que ejecuta el modelo ([sección 4.4](#44-slash-commands-el-corazón-de-la-sesión-interactiva)).

Tres prefijos completan la sintaxis (sección 4.8). Son `@` para citar un archivo o un subagent (véase el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)), `!` para ejecutar una línea de shell y `/` para los comandos.

> **Los comandos cambian a menudo.** Eran unos treinta a mediados de 2025; en diciembre de 2026 la referencia oficial tiene unas 130 entradas, skills incluidas. Aquí encuentras los más estables y usados. Para la lista completa están `claude --help` desde el terminal, `/help` o `/` en la sesión y la [referencia oficial de la CLI](https://code.claude.com/docs/en/cli-reference).

### 4.2 Flags de CLI esenciales

Estos son los flags de uso diario. Más abajo encuentras los detalles de los más importantes.

**Abrir o retomar una sesión**

| Flag | Qué hace |
|---------|------------|
| `claude` | Inicia una sesión interactiva |
| `claude "prompt"` | Inicia con un prompt ya escrito |
| `claude --continue` (`-c`) | Retoma la última sesión del directorio |
| `claude --resume` (`-r`) | Abre un selector con las sesiones pasadas para que elijas |

**Ajustar la sesión**

| Flag | Qué hace |
|---------|------------|
| `claude --model <nombre>` | Elige el modelo (p. ej. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <modo>` | Inicia en un modo de permiso concreto (`manual` o `default`, que son el mismo modo, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --add-dir <path>` | Añade directorios de trabajo accesibles además del `cwd` |
| `claude --dangerously-skip-permissions` | Omite todas las confirmaciones. Solo en entornos aislados (véase el capítulo 9) |

**Scripts e información**

| Flag | Qué hace |
|---------|------------|
| `claude --print "prompt"` (`-p`) | Headless: ejecuta, imprime y sale |
| `claude --output-format <fmt>` | Formato de salida: `text`, `json`, `stream-json` (para pipelines de CI/CD) |
| `claude --version` (`-v`) | Muestra la versión instalada |
| `claude --help` (`-h`) | Lista los flags principales |

#### `-p` / `--print`: modo headless

Ejecuta un único prompt, imprime el resultado y sale, sin abrir una sesión interactiva. Es la base de toda integración CI/CD:

```bash
# Ejemplo: revisión automática de los cambios de una PR
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline: pasar un archivo por stdin
cat changelog.md | claude -p "Resume este changelog en 5 bullet points"
```

Con `--output-format json` la salida es estructurada y el paso siguiente de la pipeline puede leerla. Para limitar la ejecución están `--max-turns` y `--max-budget-usd` (sección 4.3).

#### `-c` / `--continue` y `-r` / `--resume`

Retoman una conversación de dos maneras distintas:

- `claude -c` reabre la última sesión de este directorio. Te sirve cuando has cerrado el terminal hace diez minutos.
- `claude -r` abre la lista de las sesiones pasadas, con nombre, fecha y primer prompt. Te sirve para encontrar la conversación de hace tres días sobre el refactor del módulo auth.

Ambos aceptan también un prompt, para continuar con una petición nueva. Con `-r` va después del nombre o del ID de la sesión:

```bash
claude -c "Continúa desde el punto del refactor: ahora añade los tests"
claude -r "refactor-auth" "Ahora añade los tests"
```

#### `--model` y sus alias

Los alias son `sonnet`, `opus`, `haiku` y `fable`. A ellos se suman `best`, que usa el mismo modelo que `opus`, y el modo híbrido `opusplan` (véase el [capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)). Cada alias pasa por sí solo al modelo más reciente de la familia: el mismo `--model sonnet` puede apuntar dentro de un mes a una versión distinta. Los modelos de hoy están en la [sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude).

En CI/CD, donde el resultado debe ser **reproducible**, usa el ID completo, como `claude-sonnet-5-6` o `claude-opus-5-6`. Desde la generación 4.6, también los ID sin fecha indican una versión fija.

### 4.3 Flags de CLI avanzados

Son flags especializados, agrupados por escenario. La lista actualizada está en la [referencia de la CLI](https://code.claude.com/docs/en/cli-reference).

**Scripts y pipelines**

| Categoría | Flags principales | Cuándo los necesitas |
|----|---------|-------|
| Ejecución limitada | `--max-turns N`, `--max-budget-usd X` | Limitar el coste o la profundidad en modo headless |
| Salida estructurada | `--output-format json` o `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Parsing automático en pipelines, validación del esquema |
| Rendimiento | `--bare`, `--exclude-dynamic-system-prompt-sections` | Arranque rápido para los scripts, mejor uso de la caché |
| Diagnóstico | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Entender por qué no funciona un hook o un servidor MCP; `--safe-mode` arranca sin personalizaciones (CLAUDE.md, skills, hooks, MCP) |

**Sesiones**

| Categoría | Flags principales | Cuándo los necesitas |
|----|---------|-------|
| Sesiones avanzadas | `--fork-session`, `--session-id <UUID>`, `--name "<nombre>"` (`-n`), `--no-session-persistence` | Ramificar una sesión, elegir su ID, no guardarla en disco |
| Sesiones en la nube y remotas | `--cloud "task"` (el antiguo `--remote` es un alias obsoleto), `--remote-control [nombre]` (`--rc`), `--teleport`, `--from-pr <número>` | Iniciar sesiones en la nube, controlar la local desde claude.ai, devolverlas al terminal |
| Worktrees y equipos | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Trabajo en paralelo en ramas aisladas con git worktree |

**Modelo, instrucciones y herramientas**

| Categoría | Flags principales | Cuándo los necesitas |
|----|---------|-------|
| Effort/thinking | `--effort <nivel>`: `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Elegir entre velocidad y profundidad |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Personalizar o ampliar las instrucciones de sistema |
| Subagents inline | `--agent <nombre>`, `--agents '{"name":{"description":"...","prompt":"..."}}'` | Definir subagents al vuelo sin crear archivos |
| MCP y plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Configuración fina de herramientas e integraciones |

Además están los **subcomandos**, que normalmente no abren una sesión interactiva. Este es el panorama en diciembre de 2026.

**Instalación y acceso**

| Subcomando | Qué hace |
|--------|----------|
| `claude doctor` | Diagnóstico de la instalación |
| `claude install [versión]`, `claude update` | Instala o actualiza la CLI |
| `claude auth login`, `logout`, `status` | Gestiona la autenticación |
| `claude setup-token` | Crea un token de larga duración para la CI |

**Configuración y datos**

| Subcomando | Qué hace |
|--------|----------|
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Gestionan plugins y servidores MCP |
| `claude import [source]` | Importa la configuración de Codex, Gemini CLI o Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Muestran o restablecen las reglas del classifier del auto mode |
| `claude purge [path]` | Borra los datos locales de un proyecto (transcripts, tareas, historial); con `--dry-run` muestra antes qué eliminaría |

**Sesiones en segundo plano y revisión**

| Subcomando | Qué hace |
|--------|----------|
| `claude agents` | Abre la *agent view*, desde la que sigues y lanzas sesiones paralelas |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Gestionan las sesiones en segundo plano una a una desde la shell; después de `rm` la conversación sigue en `claude --resume` |
| `claude ultrareview [target]` | La revisión en la nube en modo no interactivo; en la sesión se usa `/code-review ultra` |

### 4.4 Slash commands: el corazón de la sesión interactiva

Cuando escribes `/` ves juntos comandos de cuatro orígenes distintos:

- **Comandos integrados** (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`): forman parte del programa.
- **Skills** (`/code-review`, `/simplify`, `/loop`, `/batch`): son instrucciones escritas para el modelo, explicadas en el [capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión). Se invocan con la misma sintaxis.
- **Comandos custom**: los escribes tú en `.claude/commands/`. Es el formato más antiguo, hoy integrado en las skills, pero sigue funcionando (sección 15.6, [Custom slash commands](15-workflows-avanzados.md#156-custom-slash-commands)).
- **Prompts MCP**: los exponen los servidores MCP instalados, con el formato `/mcp__<server>__<prompt>`.

### 4.5 Slash commands esenciales

Estos son los comandos que encontrarás más a menudo. Para todos los demás, lanza `/help` en la sesión o abre la [referencia oficial](https://code.claude.com/docs/en/commands).

**Proyecto y contexto**

| Comando | Qué hace |
|-------|--------------|
| `/init` | Genera `CLAUDE.md` analizando el proyecto |
| `/plan [descripción]` | Entra en Plan Mode (sin modificar archivos) |
| `/clear [nombre]` | Nueva conversación con el contexto vacío; el nombre etiqueta la anterior en `/resume` (alias: `/reset`, `/new`) |
| `/compact [instrucciones]` | Comprime la conversación en un resumen |
| `/context [all]` | Muestra el uso del contexto con sugerencias; `all` amplía el detalle |
| `/memory` | Gestiona Auto Memory y abre los archivos `CLAUDE.md` |

**Modelo, costes y ajustes**

| Comando | Qué hace |
|-------|--------------|
| `/model [nombre]` | Cambia de modelo y lo guarda como valor por defecto para las sesiones siguientes |
| `/effort [nivel]` | Fija el effort: de `low` a `xhigh`, `max`, `auto`; también `status` y `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Activa o desactiva el fast mode: en la API de Anthropic, solo con Fable 5.2, Opus 5.5 y Opus 5; con suscripción consume créditos de uso |
| `/usage` | Coste de la sesión, límites del plan, estadísticas (alias: `/cost`, `/stats`) |
| `/config [clave=valor]` | Abre los ajustes (tema, modelo, output style); con `clave=valor` cambia uno sin abrirlos |
| `/hooks` | Muestra los hooks configurados (solo lectura) |

**Retomar o ramificar una conversación**

| Comando | Qué hace |
|-------|--------------|
| `/resume [sesión]` | Retoma una conversación (alias: `/continue`) |
| `/rename [nombre]` | Renombra la sesión actual para encontrarla en `/resume`; sin nombre genera uno a partir de la conversación |
| `/rewind` | Rebobina el código y la conversación hasta un checkpoint (alias: `/checkpoint`, `/undo`) |
| `/branch [nombre]` | Crea una rama de la conversación actual y te lleva a ella |
| `/fork [prompt]` | Copia la conversación en una nueva sesión en segundo plano |
| `/subtask <task>` | Encarga una tarea lateral a un subagent que hereda la conversación |

**Durante el trabajo**

| Comando | Qué hace |
|-------|--------------|
| `/btw [pregunta]` | Pregunta al margen que queda fuera de la conversación; sin pregunta reabre la última |
| `/tasks` | Trabajo en segundo plano de la sesión: subagents (también los terminados), tareas programadas, `/loop`, goals y forks; `x` detiene una entrada (alias: `/bashes`) |
| `/recap` | Resumen en una línea de la sesión actual |
| `/help` | Lista todos los comandos disponibles |
| `/exit` o `/quit` | Cierra la sesión |

**Cambios y resultados**

| Comando | Qué hace |
|-------|--------------|
| `/diff` | Muestra los cambios sin commit y los de cada turno, con una pestaña por repositorio |
| `/code-review [nivel]` | Revisión del diff o de una PR; `ultra` la ejecuta en la nube (alias: `/review`) |
| `/security-review` | Busca vulnerabilidades en los cambios de la rama respecto a la rama por defecto de `origin` |
| `/copy [N]` | Copia la última respuesta al portapapeles; con `N`, la enésima desde el final. Si contiene bloques de código te deja elegir cuáles (`w` guarda en un archivo, útil por SSH) |

> Si uno de estos comandos no aparece en la lista, prueba antes a actualizar con `claude update`.

#### `/init` — generar CLAUDE.md para un proyecto nuevo

Es el primer comando que conviene lanzar en un repositorio nuevo. Desde la raíz del proyecto analiza la estructura, los archivos de configuración y las dependencias, y después escribe un borrador de `CLAUDE.md` para pulir a mano. Los detalles están en el capítulo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory).

#### `/plan` y Plan Mode

Claude analiza el proyecto, puede lanzar comandos de shell de exploración y propone un plan. No modifica los archivos hasta que lo apruebas. Es la forma más segura de afrontar un trabajo grande y tiene su propio capítulo: [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir).

#### `/clear`, `/compact`, `/context` — gestión del contexto

El tema se trata en el capítulo [8. Gestión del contexto](08-contexto.md#8-gestión-del-contexto). Los tres comandos:

- `/clear` lo borra todo y arranca de nuevo con una sesión limpia.
- `/compact` resume la conversación, conserva las decisiones clave y libera tokens.
- `/context` muestra cuánto contexto estás usando.

Un ejemplo:

```
[Después de leer 30 archivos y hacer un refactor pesado]
/context
> Context usage: 55% (220k / 400k tokens)
>   Tool results: 160k (archivos leídos, salida de build)
>   Conversation: 48k

/compact manteniendo la decisión de usar el patrón Repository
> [conversación comprimida, contexto liberado]
```

#### `/memory` — Auto Memory

Enumera los archivos `CLAUDE.md` y los abre, activa o desactiva Auto Memory y abre la carpeta de las memorias. Para saber qué archivos se han cargado, usa `/context all`. Véase el capítulo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-y-auto-memory).

#### `/agents` — subagents

Hoy `/agents` se limita a recordarte cómo se crean los subagents: pidiéndoselo a Claude, o escribiendo los archivos en `.claude/agents/` (proyecto) o `~/.claude/agents/` (usuario). El asistente interactivo ya no existe. El resto está en el capítulo [12. Subagents](12-subagents.md#12-subagents-orquestar-trabajo-especializado).

Para ver los subagents de la sesión, incluidos los que ya han terminado, usa `/tasks`. Donde está activa la mensajería entre sesiones existe también `/list-agents` (alias `/peers`), que enumera subagents, teammates y otras sesiones a las que Claude puede escribir.

#### `/hooks` — inspección de la configuración de hooks

Para cada evento muestra cuántos hooks hay registrados y de qué archivo de configuración proceden. Es de solo lectura: para modificarlos, abre `settings.json`. Véase el capítulo [13. Hooks](13-hooks.md#13-hooks-automatizar-el-ciclo-de-vida-de-claude-code).

#### `/model` y `/effort` — elegir el modelo adecuado

`/model` abre la lista de modelos y cambia el que está en uso. Con `Enter` la elección pasa a ser el valor por defecto de las sesiones siguientes; con `s` vale solo para la actual. El flag `--model` y la variable `ANTHROPIC_MODEL` valen siempre para una sola sesión. Para `opusplan`, véase el capítulo [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir).

`/effort` regula cuánto razona el modelo: un nivel más alto cuesta más y requiere más tiempo. El valor por defecto es `medium` en todos los modelos a los que apuntan los alias de hoy ([sección 1.5](01-claude-code.md#15-la-línea-temporal-de-los-modelos-claude)). Funciona así:

- El nivel se guarda **para cada modelo**, así que cada uno conserva el suyo. El que guardaste para Opus 5.5 o Sonnet 5.5 no pasa a los 5.6.
- `Enter` en el slider, o un nivel escrito después de `/effort`, lo guarda como valor por defecto. Con `s` vale solo para la sesión actual.
- `Shift+↑` y `Shift+↓` lo suben o lo bajan sin abrir el slider ([sección 4.7](#47-atajos-de-teclado)).
- `max` vale solo para la sesión en curso. `auto` borra el nivel guardado y vuelve al valor por defecto; `/effort status` muestra el que está en uso.
- **Ultracode** es un interruptor aparte, no un nivel. Cuando está activo, Claude encarga las tareas de cierta envergadura a un [workflow dinámico](15-workflows-avanzados.md#1511-orquestación-a-gran-escala-los-workflows-dinámicos) (sección 15.11). Se enciende y se apaga con `Tab` en el slider o con `/effort ultracode [on|off]`.

Para que razone más en un solo turno, escribe `ultrathink` en el prompt. En los modelos recientes Claude Code ejecuta ese turno con effort `xhigh` y después vuelve al nivel de la sesión. Si no quieres esta palabra clave, configura `CLAUDE_CODE_DISABLE_ULTRATHINK=1`.

#### `/rewind`, `/branch`, `/fork` — checkpoints de la conversación

Sirven para volver atrás o para probar otro camino:

- `/rewind` devuelve el código y la conversación a un **punto anterior**, o bien resume la conversación desde el mensaje que elijas. Úsalo cuando un camino ha resultado equivocado.
- `/branch [nombre]` crea una **rama** de la conversación y te lleva a ella. La original queda intacta y la encuentras con `/resume`.
- `/fork [prompt]` copia la conversación en una **nueva sesión en segundo plano**, visible en `claude agents`. Tú sigues en la actual.

En cambio, si quieres que el resultado vuelva aquí, usa `/subtask <task>`: encarga el trabajo a un subagent que hereda la conversación. Cómo elegir entre estos comandos se retoma en [Fork de la conversación](15-workflows-avanzados.md#1510-fork-de-la-conversación) (sección 15.10).

#### `/btw` — la pregunta al margen

Te permite hacer una pregunta que no entra en la conversación. Claude responde a partir del contexto actual, sin usar herramientas:

```
/btw ¿qué diferencia hay entre @wordpress/scripts y @wordpress/create-block?
> [Claude responde de memoria, ningún archivo leído, ninguna edición]
```

Es útil para una aclaración rápida durante una tarea larga. Sin argumentos reabre el último intercambio; las respuestas anteriores se recorren con `Shift+←` y `Shift+→` (o `[` y `]`) y se borran con `x`. El historial desaparece cuando cierras Claude Code.

#### `/code-review` — encontrar los bugs antes del commit

Es una skill incluida ([capítulo 10](10-skills.md#10-skills-el-mecanismo-de-extensión)) que busca **bugs de corrección** en los cambios de tu rama. En la mayoría de los modelos señala solo esos y las infracciones de tu `CLAUDE.md`. Para el código que se podía reutilizar, las simplificaciones y las ineficiencias está `/simplify`, que aplica las limpiezas sin buscar bugs. `/verify`, en cambio, arranca la aplicación y comprueba que un cambio funcione de verdad.

La revisión se ejecuta en un subagent en segundo plano, con una ventana de contexto propia. Tú sigues trabajando y los resultados llegan a la conversación cuando están listos. Funciona en todos los planes y consume el uso de la sesión, como cualquier otra petición.

El comando acepta tres indicaciones, en este orden:

- El nivel, de `low` a `max`. Con `low` ves solo los hallazgos más seguros; a partir de `medium` la cobertura se amplía. Si no lo escribes, Claude Code reutiliza el último que tecleaste, aunque fuera en otra sesión, y te avisa. `ultra` traslada la revisión a la nube ([sección 4.6](#46-slash-commands-para-workflows-concretos)).
- Los flags, explicados más abajo.
- Qué revisar: el número de una pull request, una rama, un intervalo de commits o una ruta. Si no lo indicas, en la mayoría de los modelos la revisión compara toda la rama con la rama por defecto. Añade los cambios sin commit, pero solo en los archivos que Git ya sigue. Con las ramas apiladas de Graphite o git-town mira solo la actual.

```
# Revisión de la rama actual, con el nivel usado la última vez
/code-review

# Cobertura amplia sobre la pull request 1234
/code-review high 1234

# Solo src/auth, aplicando las correcciones de inmediato
/code-review medium --fix src/auth

# Los últimos 15 commits, sin límite de hallazgos
/code-review --max-findings all HEAD~15..HEAD

# También las observaciones menores y los bugs que ya estaban
/code-review --include-nits --include-pre-existing
```

En los modelos Fable y a partir de Opus 5.5, por debajo del nivel `max`, la revisión oculta las **observaciones menores** y los bugs preexistentes. Por eso, aunque no señale nada, puede quedar algo: los dos flags del último ejemplo lo muestran. Los problemas de seguridad y las infracciones de `REVIEW.md` aparecen siempre.

Otros dos flags deciden qué pasa con los hallazgos:

- `--fix` pide a Claude que corrija los archivos, respetando tu modo de permiso. Los cambios vienen de un subagent y `/rewind` no los deshace todos: para volver atrás usa git.
- `--comment` publica los hallazgos como comentarios inline en la pull request de GitHub, o como nota en una merge request de GitLab mediante la CLI `glab`.

Las reglas de revisión del equipo van en un archivo **`REVIEW.md`** en la raíz del repositorio. Puedes añadir otros en las subcarpetas, para los cambios que les afectan. Claude Code lee la versión que está en la rama por defecto de `origin`, actualizada al último fetch. Mientras el archivo esté solo en tu rama, no tiene efecto.

Si escribes una skill de proyecto llamada `code-review`, ocupa el lugar de la incluida. Para impedir que Claude inicie la revisión por iniciativa propia, configura `"code-review": "user-invocable-only"` dentro de `skillOverrides` en `settings.json`.

#### `/security-review` — las vulnerabilidades de la rama

Compara tu rama con la rama por defecto del remoto `origin` y busca los riesgos típicos: inyecciones, problemas de autenticación y autorización, datos sensibles expuestos. Claude también puede lanzarlo a partir de una petición en lenguaje natural («comprueba la seguridad de estos cambios antes de la PR»): en ese caso puede pedirte antes confirmación.

```
# Antes de abrir la pull request
/security-review
```

El comando necesita `origin/HEAD`, la referencia que indica la rama por defecto del remoto. En un clon completo está siempre, pero falta en los checkouts de una sola rama, en muchas pipelines de CI y en los repositorios sin `origin`. En esos casos ves el error `ambiguous argument 'origin/HEAD...'`. Si el remoto existe, crea la referencia:

```bash
# Pregunta al remoto cuál es su rama por defecto
git fetch origin
git remote set-head origin --auto

# Como alternativa, indicándola explícitamente
git remote set-head origin main
```

Encuentra los descuidos más comunes, pero no sustituye una auditoría de seguridad. La defensa principal siguen siendo los permisos y los guardarraíles del [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles).

### 4.6 Slash commands para workflows concretos

Los demás comandos, agrupados por categoría. Los detalles de cada uno están en la [referencia oficial](https://code.claude.com/docs/en/commands).

**Revisión del código**

| Categoría | Comandos |
|----|----------|
| Revisión en la nube | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Code review y verificación local | `/code-review [nivel] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Pull requests | `/ship` abre la PR, la revisa y corrige la CI y los comentarios; `/steward` vigila una PR ya abierta. El merge te corresponde a ti ([sección 15.13](15-workflows-avanzados.md#llevar-adelante-una-pull-request-ship-y-steward)) |

**Trabajo en la sesión**

| Categoría | Comandos |
|----|----------|
| Ejecución y batch | `/batch <instrucción>`, `/loop [interval] [prompt]`, `/schedule [descripción]` (alias `/routines`), `/goal [condición]`, `/deep-research <pregunta>` |
| Trabajo en segundo plano | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Modelo y contexto | `/autocompact [tokens]`, `/add-dir <path>` |
| Artifacts (donde estén disponibles) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Exportación | `/export [filename]`, `/copy [N]` |

**Configurar Claude Code**

| Categoría | Comandos |
|----|----------|
| Permisos y configuración | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [petición]` |
| MCP, plugins y skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Experiencia de terminal | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui classic` o `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Accesibilidad y entrada | `/voice`, con modo opcional `hold`, `tap` u `off` |
| Diagnóstico y troubleshooting | `/doctor`, `/debug [descripción]`, `/usage` |

**Cuenta y otros entornos**

| Categoría | Comandos |
|----|----------|
| Integración IDE/web | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| Migración e integraciones | `/import [origen]` (desde Codex, Gemini CLI o Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Auth, perfil y límites | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/usage-credits` |
| Estado y estadísticas | `/status`, `/insights`, `/changelog` (alias `/release-notes`), `/team-onboarding` |
| Aprendizaje y feedback | `/powerup`, `/feedback`, `/bug` |

### 4.7 Atajos de teclado

#### Modos de permiso (el ciclo principal)

`Shift+Tab` pasa de un modo de permiso a otro, en este orden: `default` (que el indicador llama *Manual*), `acceptEdits`, `plan`. Si están disponibles, siguen `bypassPermissions` y `auto`. Desde `auto`, la primera pulsación devuelve a `default`.

Las sesiones interactivas arrancan en `auto` en todos los planes, así que para llegar a **Plan Mode** hacen falta tres pulsaciones. Desde `default` bastan dos. Para salir, pulsa hasta volver al modo que quieras: el activo se indica siempre debajo del prompt. Pero ante el menú de aprobación, `Shift+Tab` **aprueba el plan**: pulsa antes `Esc` ([capítulo 5](05-plan-mode.md#5-plan-mode-pensar-antes-de-escribir)). En Windows, si el terminal no reconoce `Shift+Tab`, usa `Alt+M`.

#### Modelo y thinking

| Atajo | Acción |
|----|-------|
| `Alt+P` (`Option+P` en macOS) | Abre la lista de modelos sin borrar el prompt en curso |
| `Alt+T` (`Option+T` en macOS) | Activa o desactiva el extended thinking; sin efecto en Fable, en Haiku 5.5 y, a partir de la 5.5, en Opus y Sonnet, que razonan siempre |
| `Alt+O` (`Option+O` en macOS) | Activa o desactiva el fast mode, en los mismos modelos que `/fast` ([sección 4.5](#45-slash-commands-esenciales)) |
| `Shift+↑` / `Shift+↓` | Sube o baja un nivel el effort, solo para la sesión actual (desde la v2.1.354) |
| `Ctrl+X` y luego `=` o `-` | Lo mismo, para los terminales que no transmiten `Shift+↑` (Apple Terminal, Git Bash, Konsole) |

Los atajos del effort no funcionan con el Claude apps gateway, ni en la API de Anthropic si has desactivado la telemetría. En macOS `Option+P` requiere *Option as Meta key* en los ajustes del terminal; `Option+T`, no.

#### Sesión y flujo

**Interrumpir y salir**

| Atajo | Acción |
|----|-------|
| `Ctrl+C` | Interrumpe la operación en curso; en reposo, la primera pulsación vacía la entrada y la segunda sale |
| `Ctrl+D` | Con la entrada vacía sale de la sesión: la primera pulsación pide confirmación, la segunda en menos de 800 ms cierra. Si hay texto, borra el carácter que sigue al cursor |
| `Esc` | Interrumpe a Claude a mitad de turno, conservando el trabajo hecho; cierra los diálogos |
| `Esc Esc` | Con texto en la entrada, lo borra y lo guarda en el historial; con la entrada vacía abre el menú de `/rewind` |

**Entrada, pantalla y segundo plano**

| Atajo | Acción |
|----|-------|
| `Ctrl+L` | Redibuja la pantalla (la entrada y la conversación se mantienen) |
| `Ctrl+S` | Aparta el prompt en curso; con la entrada vacía lo restaura |
| `Ctrl+V` | Pega una imagen desde el portapapeles (`Alt+V` en Windows y WSL) |
| `Ctrl+T` | Muestra u oculta la checklist de tareas de Claude |
| `Ctrl+Enter` o `Ctrl+X Ctrl+S` | Envía de inmediato los mensajes en cola; la segunda forma funciona en todos los terminales |
| `?` | Con la entrada vacía, abre el panel de atajos |
| `Ctrl+B` | Manda a segundo plano los comandos y los agentes en curso (en tmux: dos veces) |
| `Ctrl+X Ctrl+K` | Detiene todos los subagents en segundo plano (dos veces en 3 segundos para confirmar) |

Si pulsas `Enter` mientras Claude trabaja, el mensaje va **a la cola** y no interrumpe el turno. Claude lo lee en cuanto terminan las llamadas a herramientas en curso. Los comandos y las líneas `!`, por su parte, arrancan al final del turno, en el orden en que los escribiste. Para corregir lo que está en cola, pulsa `Flecha arriba` desde la primera línea de la entrada.

Cuando el auto mode bloquea un comando, o la sandbox bloquea un sitio, puedes decidir desde el teclado sin reescribir el prompt:

| Atajo | Acción |
|----|-------|
| `Ctrl+X Y` | Permite siempre la acción bloqueada |
| `Ctrl+X O` | La permite una sola vez; para un sitio bloqueado por la sandbox, durante toda la sesión |
| `Ctrl+X D` | La deniega y pasa a la petición siguiente |

Antes de elegir «siempre», lee el [capítulo 9](09-seguridad.md#9-seguridad-permisos-y-guardarraíles).

#### Transcript e historial

| Atajo | Acción |
|----|-------|
| `Ctrl+O` | Abre el visor del transcript, con el detalle de cada herramienta y cada llamada MCP |
| `Ctrl+R` | Busca en el historial de prompts |
| `Flechas arriba/abajo` (o `Ctrl+P`/`Ctrl+N`) | Navega por el historial |

El visor del transcript se cierra con `q` o `Esc`. Las demás teclas dependen del renderer:

- En el clásico, `Ctrl+E` expande y contrae todo el contenido.
- En el de pantalla completa (`/tui fullscreen`), `[` escribe toda la conversación en el scrollback, donde puedes buscar con `Cmd+F` y copiar. `v` la abre en `$VISUAL`/`$EDITOR`, `{` y `}` saltan de un prompt a otro, `?` muestra los atajos.

#### Edición del prompt (estilo readline)

| Atajo | Acción |
|----|-------|
| `Ctrl+A` | Inicio de línea |
| `Ctrl+E` | Fin de línea |
| `Ctrl+K` | Borra hasta el fin de línea |
| `Ctrl+U` | Borra hasta el inicio de línea |
| `Ctrl+W` | Borra hasta el espacio anterior (una ruta entera de un golpe) |
| `Ctrl+Y` | Vuelve a pegar el último texto borrado |
| `Alt+B` / `Alt+F` | Mueve el cursor una palabra atrás / adelante |
| `Ctrl+G` o `Ctrl+X Ctrl+E` | Abre el prompt en `$EDITOR`, cómodo para los textos largos |
| `Ctrl+_` | Deshace el último cambio en la entrada |

Son las convenciones de `bash`, `zsh` y Emacs.

#### Multilínea

| Método | Disponibilidad |
|---|---|
| `\` + `Enter` | Todos los terminales |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Windows Terminal desde la 1.25, Apple Terminal en macOS 27 (nativo) |
| `Option+Enter` (macOS) | Tras configurar *Option as Meta* |
| `Ctrl+J` | Todos los terminales |

En VS Code, Grok Build (antes Cursor), Devin Desktop, Zed y Alacritty anterior a la 0.16, ejecuta una vez `/terminal-setup`, que configura `Shift+Enter`. En Windows Terminal anterior a la 1.25 `Shift+Enter` envía el prompt: usa `Ctrl+J`.

#### Modo Vi

Si vienes de Vim, actívalo con `/config` → Editor mode → Vim. Tienes los modos NORMAL, INSERT y VISUAL, los movimientos (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) y los operadores (`d`, `c`, `y`, `>`/`<`). La lista completa está en la [documentación del modo interactivo](https://code.claude.com/docs/en/interactive-mode).

### 4.8 La sintaxis `@`, `!`, `/` — los tres prefijos que lo cambian todo

Tres caracteres abren otros tantos atajos dentro del prompt.

#### `/` — el selector de comandos

Al inicio de la línea abre la lista de todos los slash commands de la sesión. Sigue escribiendo para acotarla:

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

Al inicio de la línea ejecuta el resto **como comando de shell**, sin pasar por el modelo y sin pedir permisos. La salida entra en la conversación:

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

Es cómodo para las comprobaciones rápidas (`git status`, `ls`, `pwd`, `echo $VAR`). Dos detalles que conviene conocer:

- Claude responde por sí solo a la salida en cuanto llega. Con `! npm test` obtienes enseguida la explicación de los fallos, pero la respuesta cuesta lo mismo que un prompt normal. Para tener solo la salida en el contexto, configura `"respondToBashCommands": false` en `settings.json`.
- Normalmente estos comandos se ejecutan **fuera de la sandbox** aunque esté activa, porque la sandbox afecta a los comandos que lanza Claude. Ocurre lo mismo en modo *strict*.

#### `@` — referencias a archivos y subagents

En cualquier punto de la frase abre una lista que autocompleta dos cosas:

- Las rutas de archivos y carpetas del proyecto. Escribe `@src/`, pulsa `Tab` y llegas a `src/claude-code-guide-it.md`: Claude lee ese archivo.
- Los subagents disponibles. `@agent-wp-security-auditor` invoca uno por su nombre (véase el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)).

Se pueden combinar:

```
Revisa @src/claude-code-guide-it.md en busca de erratas en los capítulos 5 y 6.
Cuando encuentres una sección que hable de seguridad,
delega en @agent-wp-security-auditor para una auditoría más profunda.
```

---

> ← [3. El primer proyecto de principio a fin](03-primer-proyecto.md) | [Índice](README.md) | [5. Plan Mode: pensar antes de escribir](05-plan-mode.md) →
