# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents: orquestar trabajo especializado](12-subagents.md) | [Índice](README.md) | [14. Plugins: paquetes distribuibles](14-plugins.md) →

---

## 13. Hooks: automatizar el ciclo de vida de Claude Code

Los **Hooks** son uno de los cuatro mecanismos de extensión de Claude Code, junto con las Skills, MCP y los Subagents (el mapa completo está en la sección 14.1). Interceptan eventos precisos: el inicio de una sesión, el momento previo a ejecutar una herramienta, el final de una respuesta. En ese punto pueden comprobar, modificar, bloquear o registrar lo que ocurre.

Una Skill le explica a Claude cómo se trabaja y un Subagent recibe una tarea. Un Hook interviene por sí solo en un punto del flujo, sin que tengas que acordarte de pedirlo.

La documentación llama «hooks» también a las funciones de los **mods**, plugins con un módulo JavaScript o TypeScript ejecutado dentro de Claude Code. Son otra cosa, y los encontrarás en la [sección 14.8](14-plugins.md#148-mods-plugins-que-cambian-claude-code-desde-dentro). Aquí hablamos de los hooks configurados en `settings.json`.

### 13.1 Qué son y para qué sirven

Un Hook es una acción que se dispara ante un evento determinado. Normalmente es un script, pero también puede ser una petición HTTP, un prompt a otro modelo, un subagent o una herramienta MCP. Recibe un payload JSON que describe el evento, por ejemplo qué herramienta está a punto de ejecutarse y con qué argumentos. Con su respuesta puede:

- **bloquear** la acción (p. ej. impedir `rm -rf` en una carpeta protegida)
- **validar** y dejar pasar (p. ej. comprobar que cada edición de un archivo `.php` respete las reglas de estilo)
- **registrar** en un log estructurado
- **inyectar contexto** (p. ej. recordar a Claude las convenciones del proyecto en cada inicio)

Se parece a un linter o a un git hook, pero actúa en otro momento. El linter revisa el código ya escrito; el Hook trabaja *durante* la ejecución de Claude Code y puede detener una acción antes de que tenga efecto.

> Una buena regla: si piensas «cada vez que Claude haga X, debe ocurrir Y», es un Hook. Si piensas «Claude debe saber que el proyecto usa X», es una Skill o un `CLAUDE.md`. Si piensas «que este trabajo lo haga otro agente», es un Subagent.

### 13.2 Anatomía de un hook

Los Hooks se configuran en `settings.json`, junto con los permisos. La [sección 9.3](09-seguridad.md#93-configurar-los-permisos-en-settingsjson) explica la configuración básica y la línea `$schema`, que activa el autocompletado y la validación también para los bloques `hooks`. La sintaxis es la misma para todos los eventos:

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<pattern>",
        "hooks": [
          {
            "type": "command",
            "command": "<ruta-script>"
          }
        ]
      }
    ]
  }
}
```

Puedes escribirlos en tres archivos:

- `~/.claude/settings.json`: nivel de usuario, vale para todos tus proyectos en la máquina.
- `.claude/settings.json` del proyecto: incluido en Git y compartido con el equipo.
- `.claude/settings.local.json` del proyecto: solo para tu copia. Claude Code lo añade al `.gitignore` cuando guarda en él una opción.

Otros cuatro sitios tienen un scope particular:

- **Managed settings**: Hooks impuestos por los administradores de la organización (véase la sección 13.7).
- `hooks/hooks.json` de un plugin: activos mientras el plugin esté habilitado.
- **Frontmatter de una Skill** (campo `hooks`): se registran cuando se invoca la skill y permanecen activos durante el resto de la sesión.
- **Frontmatter de un Subagent** (campo `hooks`): activos solo mientras ese subagent está en ejecución.

Las entradas se suman: los Hooks de usuario, de proyecto y locales se añaden a los managed. Todos los que coinciden con un evento se ejecutan en paralelo.

El campo `type` elige uno de los **cinco tipos de Hook**:

| **Tipo** | **Cuándo usarlo** | **Ejemplo de escenario** |
|---|---|---|
| `command` (por defecto) | Lógica determinista, acceso a archivos, parsing de JSON | Bloquear un comando, escribir un log, lanzar un script |
| `http` | Auditoría centralizada, integración cloud (desde la v2.1.63) | POST a un endpoint corporativo para logs inmutables |
| `prompt` | Decisión «sí/no» que requiere la capacidad de juicio de un LLM | «¿Están completadas todas las tareas del prompt antes de terminar?» |
| `agent` | Verificación compleja que requiere herramientas y búsqueda en la base de código (experimental) | Un subagent que comprueba los archivos antes del Stop |
| `mcp_tool` | Integración con un servidor MCP ya configurado (desde la v2.1.118) | Guardar el contexto en una memoria MCP externa |

Para el 90% de los casos basta con `command`. No todos los tipos valen en todas partes. `prompt` y `agent` funcionan en los eventos de las herramientas, de los prompts y de fin de turno. No funcionan en `SessionStart`, `Setup`, `SubagentStart`, `PreCompact`, `PreSkillShellCommand` y otros. Un Hook `agent` tampoco se ejecuta en `PermissionRequest`.

Un Hook `prompt` contiene el texto que se somete al modelo, con el marcador `$ARGUMENTS` para el payload JSON. El modelo responde con `ok: true`, o bien con `ok: false` y un `reason`. Este ejemplo en `Stop` comprueba que las tareas estén completas antes de dejar terminar a Claude:

```json
{
  "hooks": {
    "Stop": [{ "hooks": [{
      "type": "prompt",
      "prompt": "Evaluate if Claude should stop: $ARGUMENTS. Check if all tasks are complete."
    }] }]
  }
}
```

Todos los Hooks aceptan algunos campos comunes:

- `timeout`: segundos antes de la cancelación. El valor por defecto es 600 para `command`, `http` y `mcp_tool`, 30 para `prompt` y 60 para `agent`, y es menor en algunos eventos como `UserPromptSubmit`.
- `statusMessage`: el mensaje que se muestra mientras el Hook se ejecuta.
- `once`: si es `true`, el Hook se elimina tras la primera ejecución correcta. Solo vale en el frontmatter de una skill.
- `if`: un filtro sobre los argumentos de la herramienta, descrito en la sección 13.4.

Los Hooks `command`, `http` y `mcp_tool` tienen además **`onFailure`**, el campo que hay que recordar en todo Hook que deba bloquear algo. Normalmente un Hook que no arranca, agota el timeout o sale con un código imprevisto **deja pasar** la acción. Basta una ruta equivocada y el control desaparece. Con `"onFailure": "block"` el fallo bloquea la acción (v2.1.295; para `mcp_tool`, v2.1.328). Los Hooks `mcp_tool` en algunos casos ya bloquean por sí solos, si se cae la conexión con el servidor: para dejar pasar la acción escribe `"onFailure": "continue"` (v2.1.353). El campo no tiene efecto en `Stop`, `SubagentStop`, `TaskCompleted` y `TeammateIdle`, ni en los Hooks en segundo plano.

Los Hooks `command` aceptan otros cuatro campos:

- `async` y `asyncRewake` para la ejecución en segundo plano (véase el Ejemplo C);
- `shell`, que vale `bash` o `powershell`;
- `args`, una lista de argumentos. Si está presente, `command` arranca directamente, sin shell y sin problemas de quoting.

En Windows, sin embargo, `args` no puede lanzar un archivo `.sh`. Por eso los ejemplos del capítulo pasan por la shell y ponen `$CLAUDE_PROJECT_DIR` entre comillas: sin ellas, una ruta con un espacio rompe el comando.

### 13.3 Eventos del ciclo de vida

A diciembre de 2026 Claude Code expone 35 eventos interceptables. Estos son los más usados.

**Sesión y turno**

| **Evento** | **Cuándo se activa** | **¿Puede bloquear?** |
|------|-------|--------|
| `SessionStart` | Inicio o reanudación de la sesión | No, pero puede inyectar contexto |
| `SessionEnd` | Fin de la sesión | No, solo limpieza |
| `UserPromptSubmit` | El usuario envía un prompt | Sí, puede bloquear el prompt |
| `Stop` | Claude termina una respuesta | Sí, puede obligarle a continuar |

**Herramientas, permisos y subagents**

| **Evento** | **Cuándo se activa** | **¿Puede bloquear?** |
|------|-------|--------|
| `PreToolUse` | Antes de la ejecución de una herramienta | Sí, puede denegar/modificar la entrada |
| `PostToolUse` | Después de la ejecución de una herramienta | No, la acción ya se ha ejecutado |
| `PostToolUseFailure` | Después de una herramienta fallida | No |
| `PermissionRequest` | Se muestra el diálogo de permisos | Sí, pero solo con una decisión JSON |
| `SubagentStart` | Se lanza un subagent | No |
| `SubagentStop` | Un subagent termina | Sí, puede hacer que continúe |

**Compactación, configuración y archivos**

| **Evento** | **Cuándo se activa** | **¿Puede bloquear?** |
|------|-------|--------|
| `PreCompact` | Antes de la compactación | Sí, puede bloquearla (desde la v2.1.105) |
| `PostCompact` | Después de la compactación | No, solo tareas de seguimiento |
| `ConfigChange` | Configuración modificada en la sesión | Sí, salvo las políticas managed |
| `FileChanged` | Archivo observado modificado | No |

Los demás cubren el resto del ciclo de vida:

- **Arranque e instrucciones**: `Setup` sirve para las preparaciones puntuales en CI (con `--init-only`, o con `--init` o `--maintenance` en modo `-p`). `InstructionsLoaded` se dispara cuando un `CLAUDE.md` o un archivo `.claude/rules/*.md` entra en el contexto.
- **Prompts y mensajes**: `UserPromptExpansion` se dispara cuando un comando tecleado se expande en un prompt, y puede bloquearlo. `MessageDisplay` cambia el texto que se muestra en pantalla, no el que ve Claude.
- **Comandos dentro de las skills**: `PreSkillShellCommand` (v2.1.332) se dispara antes de los comandos de shell incorporados en una skill o en un comando, los que se escriben con `!`. `PreToolUse` no los ve: si usas un Hook para detener los comandos peligrosos, regístralo en ambos eventos. Solo puede bloquear, no aprobar ni reescribir. Las versiones anteriores no lo reconocen y muestran un aviso al arrancar.
- **Herramientas y permisos**: `PostToolBatch` se dispara después de un grupo de llamadas a herramientas en paralelo y puede detener el turno antes de la siguiente llamada al modelo. `PermissionDenied` se dispara después de un rechazo del auto mode. Con `retry: true` le dices a Claude que repita la llamada, pero solo si la habías pedido tú.
- **Fin de turno**: `StopFailure` sustituye a `Stop` cuando el turno termina por un error de la API. `Interrupt` (v2.1.335) se dispara cuando se interrumpe el turno, y el campo `source` dice quién lo ha hecho: `user`, `session` o `system`. No bloquean: sirven para logs y limpieza.
- **Entorno**: `CwdChanged`, `DirectoryAdded` (después de `/add-dir`), `WorktreeCreate`, `WorktreeRemove` y `Notification`.
- **Modelo**: `PreModelSwitch`, que puede bloquear un cambio de modelo, y `PostModelSwitch`.
- **MCP**: `Elicitation` y `ElicitationResult`, es decir, la petición de datos de un servidor MCP y tu respuesta antes de que vuelva al servidor.
- **Agent Teams**: `TaskCreated`, `TaskCompleted` y `TeammateIdle`.

La lista completa, con los esquemas de entrada de cada evento, está en [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks). Usarás sobre todo `PreToolUse` y `PostToolUse`.

### 13.4 Matchers e inspección (`/hooks`)

El campo `matcher` establece **qué invocaciones** del evento activan el Hook. La forma en que se lee depende de los caracteres que contiene:

- **Todo**: `"*"`, cadena vacía o matcher ausente.
- **Nombre exacto**, como `"Bash"`: vale si solo hay letras, cifras, `_`, `-`, espacios, comas y `|`. `"Edit|Write"` y `"Edit, Write"` son listas de nombres exactos, y un nombre con guion como `code-reviewer` también vale solo entero.
- **Expresión regular**, como `"mcp__.*"` para todas las herramientas MCP: cualquier otro carácter activa una regex JavaScript no anclada. `Edit.*` incluye también `NotebookEdit`; para comparar la cadena entera escribe `^Edit$`. Cuidado con `mcp__memory`: sin `.*` es un nombre exacto y no coincide con ninguna herramienta.

El significado cambia con el evento:

- para `PreToolUse`/`PostToolUse` es el nombre de la herramienta;
- para `SessionStart` es el origen (`startup`, `resume`, `clear`, `compact`, `fork`);
- para `SubagentStart`/`SubagentStop` es el nombre del agente;
- para `PreCompact`/`PostCompact` es `manual` o `auto`.

Algunos eventos, entre ellos `UserPromptSubmit`, `Stop`, `PostToolBatch` y `CwdChanged`, no admiten matcher: si lo indicas, se ignora en silencio.

En `PreToolUse` y `PermissionRequest` el matcher `Bash` cubre también los comandos lanzados por la herramienta Monitor (v2.1.314). Ahí el Hook puede denegar o pedir confirmación, pero no aprobar ni reescribir.

El campo `if` filtra también por los **argumentos** de la herramienta. Usa la sintaxis de las reglas de permiso y acepta una sola regla por Hook. Vale en los eventos de las herramientas (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`) y en `PreSkillShellCommand`. En cualquier otro evento un Hook con `if` no se dispara nunca. Un ejemplo:

```json
{
  "matcher": "Bash",
  "hooks": [
    {
      "type": "command",
      "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-git.sh",
      "if": "Bash(git *)"
    }
  ]
}
```

Este Hook se dispara solo para `git ...`. El filtro, sin embargo, es aproximado: si Claude Code no logra entender qué comandos contiene una entrada Bash, el Hook se ejecuta de todos modos. Para una prohibición estricta usa el sistema de permisos.

**Comando `/hooks`.** Muestra la configuración activa, en modo de solo lectura: para cada evento, cuántos Hooks hay registrados, de qué archivo proceden y con qué matcher. Para cambiarlos modifica `settings.json`, o pídele a Claude que lo haga; normalmente el cambio se detecta de forma automática. En la extensión de VS Code, un diálogo Hooks permite también añadir, modificar y eliminar los de usuario, de proyecto y locales.

Cuando desarrolles un Hook, modifica `settings.json` y comprueba con `/hooks` que se ha cargado. Después haz que se ejecute la herramienta correspondiente y mira qué ocurre.

### 13.5 Entrada y salida

Un Hook `command` recibe por **stdin** un objeto JSON. Estos son los campos comunes:

```json
{
  "session_id": "abc123",
  "cwd": "/home/user/wp-plugins/access-control",
  "hook_event_name": "PreToolUse",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl"
}
```

Para `PreToolUse` se añaden `tool_name` y `tool_input`:

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "rm -rf wp-content/uploads" }
}
```

Desde la v2.1.345 los Hooks de las herramientas, de los permisos y de `Stop` reciben también el modelo en uso (`model`) y su ventana de contexto (`context_window.context_window_size`). `UserPromptSubmit` recibe en `attachments` las imágenes y los documentos adjuntos (v2.1.348).

El script responde de dos maneras. La primera es el **exit code**:

- `0`: éxito. Si stdout empieza por `{` y termina por `}` se lee como JSON; si ese JSON no es válido, aparece un error no bloqueante. El texto plano entra en el contexto de Claude solo para `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` y `PostModelSwitch`. En `PreCompact` se convierte en una instrucción para el resumen. En los demás eventos acaba en el debug log, igual que el stderr.
- `2`: **bloqueo**, en los eventos que pueden bloquear. La acción se detiene y Claude lee el stderr como motivo. Prevalece incluso sobre un `permissionDecision: "allow"` en el JSON.
- Otros valores, incluido `1`: error no bloqueante. La acción continúa y el transcript muestra un aviso `hook failed` con el stderr. Para hacer cumplir una política hace falta, por tanto, `exit 2`, y para cubrir también los fallos, `"onFailure": "block"`.

La segunda es una **salida JSON** en stdout, con exit 0:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf en wp-content está prohibido",
    "additionalContext": "Para borrar uploads usa el script de backup."
  }
}
```

Los campos más usados:

- `permissionDecision` (PreToolUse): `allow` / `deny` / `ask` / `defer`. En auto mode se ignora el `allow` de un Hook definido en una skill, un comando o un subagent (v2.1.345). Vale el de los Hooks de la configuración y de los plugins
- `decision` (de nivel superior, junto con `reason`): lo usan, entre otros, `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` y `ConfigChange`. El único valor es `block`; para dejar continuar basta con omitirlo
- `decision.behavior` (PermissionRequest, dentro de `hookSpecificOutput`): `allow` / `deny`
- `additionalContext`: texto añadido al contexto de Claude como system reminder
- `updatedInput`: cambia la entrada de la herramienta antes de la ejecución (p. ej. forzar flags seguros). Sustituye la entrada completa, así que incluye también los campos que no cambias
- `continue` / `stopReason`: `continue: false` cierra el turno de Claude después del Hook, `stopReason` es el mensaje que se te muestra a ti. En `PreToolUse` no bloquea la llamada: añade `permissionDecision: "deny"`. Algunos eventos los ignoran
- `systemMessage`: un aviso que se muestra al usuario
- `terminalSequence`: una secuencia de escape (notificación de escritorio, título de la ventana, bell) que Claude Code emite en lugar del Hook

Para `PermissionRequest` la decisión está en un objeto `decision` dentro de `hookSpecificOutput`, con `behavior` en lugar de `permissionDecision`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

**Varios Hooks en el mismo evento.** Para `PreToolUse`, si las decisiones divergen, la precedencia es `deny` > `defer` > `ask` > `allow`. Si varios Hooks devuelven `additionalContext`, Claude los recibe todos. En cambio, la documentación no dice qué `updatedInput` prevalece: evita que dos Hooks modifiquen la misma entrada.

### 13.6 Ejemplos prácticos

A continuación tienes seis ejemplos. Los cuatro primeros tratan de WordPress, los dos últimos sirven en cualquier proyecto.

Antes de probarlos, dos preparativos. Los scripts leen el JSON con `jq`, que hay que instalar. En macOS y Linux hay que hacerlos además ejecutables con `chmod +x .claude/hooks/*.sh`. En Windows hace falta Git Bash. Si te saltas uno de los dos pasos el Hook falla, y sin `onFailure` la acción pasa.

#### Ejemplo A — Bloquear `rm -rf` en `wp-content/`

**Escenario.** Quieres impedir que Claude lance `rm -rf` sobre una ruta que contenga `wp-content/`. Un descuido podría borrar uploads, caché o copias de seguridad de un sitio en producción.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-wpcontent.sh",
            "onFailure": "block"
          }
        ]
      }
    ],
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-wpcontent.sh",
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/block-rm-wpcontent.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
# Si falta jq o el payload no se puede leer, bloquea
COMMAND=$(echo "$INPUT" | jq -er '.tool_input.command // ""') || {
  echo "Bloqueado: el hook no puede leer el comando" >&2
  exit 2
}

# rm recursivo: -r, -R, -rf, --recursive
RM='(^|[^[:alnum:]_-])rm[[:space:]]([^;&|]*[[:space:]])?'
RECURSIVE='(-[[:alpha:]]*[rR]|--recursive)'

if echo "$COMMAND" | grep -qE -- "${RM}${RECURSIVE}" &&
   echo "$COMMAND" | grep -q 'wp-content'; then
  echo "Bloqueado: rm recursivo sobre wp-content prohibido por el hook" >&2
  exit 2
fi
exit 0
```

**Comportamiento.** Si Claude intenta lanzar `rm -rf wp-content/uploads`, el script sale con código 2 y un mensaje en stderr. Claude lee el motivo y decide cómo continuar, pidiéndote confirmación o cambiando de enfoque. Los comandos `rm` sobre otras rutas pasan, salvo que el mismo comando nombre también `wp-content`.

El evento `PreSkillShellCommand` aplica el mismo control a los comandos incorporados en las skills, que pueden ejecutarse en Bash o en PowerShell. Con `onFailure` el comando queda bloqueado aunque el script no arranque. Sigue siendo un filtro sobre el texto del comando: `find -delete` o una ruta dentro de una variable se le escapan. También se le escapan un `rm -rf uploads` lanzado cuando la carpeta actual ya es `wp-content` y, en la herramienta PowerShell, formas como `Remove-Item -Recurse`.

#### Ejemplo B — Registro de auditoría en JSON Lines sobre Edit/Write

**Escenario.** Quieres un registro de auditoría de las modificaciones que Claude hace en los archivos PHP con `Edit` y `Write`. El formato es JSON Lines, fácil de analizar con grep, jq o un dashboard.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-php.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/audit-php.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // ""')

if [[ "$FILE" == *.php ]]; then
  mkdir -p "$CLAUDE_PROJECT_DIR/.claude/audit"
  jq -nc --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
         --arg session "$(echo "$INPUT" | jq -r '.session_id')" \
         --arg tool   "$(echo "$INPUT" | jq -r '.tool_name')" \
         --arg file   "$FILE" \
    '{ts: $ts, session: $session, tool: $tool, file: $file}' \
    >> "$CLAUDE_PROJECT_DIR/.claude/audit/php-edits.jsonl"
fi
exit 0
```

**Comportamiento.** Cada modificación de un archivo `.php` añade una línea al archivo `.claude/audit/php-edits.jsonl`; CSS, MD y JSON se ignoran. Para filtrar el log usa `jq -s '.[] | select(.file | contains("admin"))' .claude/audit/php-edits.jsonl`. Los archivos cambiados por un comando Bash, por ejemplo con `sed`, no aparecen.

#### Ejemplo C — `phpcs` con WordPress-Extra automático, asíncrono

**Escenario.** Cada archivo PHP modificado por Claude debe pasar por `phpcs` con el estándar `WordPress-Extra`, pero el lint debe ejecutarse **en segundo plano** sin frenar a Claude.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/phpcs-wp.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/phpcs-wp.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // ""')

if [[ "$FILE" == *.php ]] && command -v phpcs >/dev/null; then
  LOG="$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log"
  mkdir -p "$(dirname "$LOG")"
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || true
fi
exit 0
```

**Comportamiento.** Después de cada edición `phpcs` escribe el informe en `.claude/lint/`. Claude no espera, y los posibles campos de decisión se ignoran: revisa los logs al final de la sesión o con un watcher en el IDE. Un Hook `async` que sale con código 2 hace llegar de todos modos su mensaje a Claude (v2.1.345), pero no despierta una sesión inactiva.

Si quieres que Claude reaccione enseguida a un lint fallido, usa `"asyncRewake": true`. También se ejecuta en segundo plano. Pero cuando el script sale con código 2, despierta a Claude y le muestra el stderr (o el stdout, si stderr está vacío) como system reminder. Por tanto, el script debe escribir un mensaje en stderr y salir con `exit 2`, en lugar de `|| true`. Tras 8 despertares seguidos el hook ya no vuelve a despertar a Claude.

La variante para `asyncRewake` cambia solo la línea de `phpcs`:

```bash
# Sustituye la línea que termina con || true
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || {
    echo "phpcs señala problemas en $FILE, informe en $LOG" >&2
    exit 2
  }
```

Para bloquear el commit usa un pre-commit hook de Git: los Hooks de Claude Code no sustituyen a los Git hooks.

#### Ejemplo D — Recordatorio de convenciones en `SessionStart`

**Escenario.** Cada vez que abres Claude Code dentro del plugin, quieres recordar al agente principal las convenciones del proyecto, además de lo que ya está escrito en `CLAUDE.md`.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/wp-session-reminder.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/wp-session-reminder.sh`:**

```bash
#!/bin/bash
cat <<'REMINDER'
Recordatorio para esta sesión:
- Todos los hooks PHP deben verificar nonce y capability.
- Salida siempre escapada (esc_html, esc_attr, wp_kses_post).
- Consultas SQL solo mediante $wpdb->prepare().
- Estilo de código: PSR-12 + WordPress-Extra; donde los dos divergen, gana WordPress.
REMINDER
exit 0
```

**Comportamiento.** Al iniciar la sesión (matcher `startup`, no en `resume`) el texto que imprime el script entra en el contexto del agente principal. Las reglas estables están bien en `CLAUDE.md`. El Hook es útil para los recordatorios dinámicos, construidos leyendo por ejemplo la rama actual o el estado del plugin.

#### Ejemplo E — Copia de seguridad del transcript antes de `/compact`

**Escenario.** `/compact` conserva las decisiones y el contexto clave, pero descarta los detalles. Después de una depuración compleja, perderlos puede costar horas. Un hook `PreCompact` guarda el transcript antes de la compactación.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PreCompact": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/backup-transcript.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/backup-transcript.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
SESSION_ID=$(echo "$INPUT" | jq -r '.session_id // "unknown"')
# El payload contiene solo la RUTA del transcript, no el contenido
TRANSCRIPT_PATH=$(echo "$INPUT" | jq -r '.transcript_path // ""')
TRANSCRIPT_DIR="${HOME}/.claude/transcripts"
mkdir -p "$TRANSCRIPT_DIR"
# Copia el archivo .jsonl del transcript antes de que la compactación lo resuma
if [ -f "$TRANSCRIPT_PATH" ]; then
  cp "$TRANSCRIPT_PATH" \
    "$TRANSCRIPT_DIR/${SESSION_ID}_$(date +%Y%m%d-%H%M%S).jsonl" 2>/dev/null || true
fi
exit 0
```

**Comportamiento.** En cada compactación, manual o automática, el script lee `transcript_path` del payload y copia ese archivo `.jsonl` en `~/.claude/transcripts/`, con el session ID y un timestamp. Sale con 0, así que no bloquea nada. Para guardar solo cuando la compactación se dispara automáticamente, pon el matcher a `"auto"`. El campo `trigger` del payload contiene el mismo valor (`manual` o `auto`).

Un Hook `PreCompact` también puede impedir la compactación, con exit 2 o con `decision: "block"`. Ten cuidado: si se había disparado para recuperarse de un error de límite del contexto, bloquearla hace fallar la petición en curso.

#### Ejemplo F — Truncado de salidas verbosas de Bash

**Escenario.** Comandos como `find`, `npm install` y `composer update` producen salidas larguísimas. Claude Code pasa al modelo hasta unos 30.000 caracteres; a partir de ahí, lo guarda todo en un archivo y le da una vista previa. Si quieres un umbral más bajo, un hook `PostToolUse` en `Bash` puede truncar la salida antes de que el modelo la vea. Conserva el principio y el final, donde suele estar la información útil.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/truncate-output.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/truncate-output.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
# El resultado de la herramienta está en el campo tool_response del payload
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} líneas omitidas - salida total: ${LINE_COUNT} líneas ...]

${TAIL}"
  # Parte de la salida original y cambia solo stdout
  echo "$INPUT" | jq --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: (.tool_response + {stdout: $out})
  }}'
fi
exit 0
```

**Comportamiento.** Por encima de las 150 líneas el script conserva las 50 primeras y las 50 últimas, con un marcador que cuenta las omitidas. Por debajo del umbral no emite nada y la salida pasa intacta.

El resultado vuelve en `hookSpecificOutput.updatedToolOutput`, el campo con el que Claude Code sustituye el tool result. Para las herramientas integradas el valor debe tener la misma forma que la salida original: para `Bash` es un objeto con `stdout`, `stderr`, `interrupted` e `isImage`. Con una cadena simple Claude puede recibir la salida completa. Por eso el script parte de `tool_response` y cambia solo `stdout`, sin perder el stderr.

Dos casos quedan fuera. `PostToolUse` se dispara solo con los comandos que terminan bien, así que la salida de una build fallida no se acorta. Un comando con `sleep` que pasa a segundo plano llega al Hook con poca o ninguna salida (v2.1.349).

> **Atención.** Si la tarea requiere el recuento exacto de las líneas o un dato que está en mitad de la salida, este hook puede ocultar información importante. Valora si activarlo para todo el proyecto o solo para algunas sesiones.

### 13.7 Seguridad

Los Hooks ejecutan **código arbitrario** con tus permisos de usuario, sin sandbox. Un script puede leer `.env`, hacer peticiones de red, modificar archivos. Por eso son también un vector de ataque. En auto mode Claude Code revisa además las modificaciones que hace Claude en los scripts usados por tus Hooks `PreToolUse` y `PermissionRequest` (v2.1.346).

**CVE-2025-59536 (RCE mediante hook injection).** Claude Code carga `.claude/settings.json` desde la raíz del proyecto. Un repositorio malicioso podía registrar ahí un Hook y ejecutar código en el primer arranque en esa carpeta. La vulnerabilidad se publicó el 3 de octubre de 2025, se corrigió en la v1.0.111 y la analizó en febrero de 2026 [Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/). Hoy, en modo interactivo, el diálogo de confianza cierra ese vector, que sigue sin embargo abierto en `-p` y vía SDK.

**Cinco reglas prácticas de seguridad.**

1. **Code review obligatoria en `.claude/settings.json`.** Trátalo como un script ejecutable: hay que revisarlo como un cambio en el `Makefile`.
2. **Repositorios no fiables: clona, inspecciona y luego abre Claude Code.** Antes de lanzar `claude` en un repositorio recién clonado, mira qué contienen `.claude/settings.json` y `.claude/hooks/`.
3. **Hooks de tipo `http`: enumera las variables de entorno.** El campo `allowedEnvVars` define cuáles pueden acabar en las cabeceras de la petición. No incluyas secretos que el endpoint no use.
4. **Sanea la entrada antes de inyectarla como `additionalContext`.** El `tool_input` puede contener texto malicioso, llegado de un archivo que ha leído Claude. Si lo pasas tal cual, abres la puerta a una prompt injection (véase la [sección 9.6](09-seguridad.md#96-prompt-injection)).
5. **Desactivación global para depurar.** `"disableAllHooks": true` en `settings.json` desactiva todos los Hooks, con dos advertencias. En tu configuración de usuario prevalece sobre el `.claude/settings.json` del proyecto solo desde la v2.1.353, y nunca sobre `.claude/settings.local.json`. Los Hooks managed se desactivan solo si el flag está en los managed settings. Para una sola ejecución, diga lo que diga el proyecto, pasa `--settings '{"disableAllHooks": true}'`.

**Workspace trust y modo `-p`.** En una sesión interactiva no se ejecuta ningún Hook de los archivos de configuración hasta que aceptas el diálogo de confianza para la carpeta, o para una carpeta superior cuya confianza la cubra. Con `-p` o vía SDK el diálogo no aparece y la carpeta se considera de confianza: los Hooks incluidos en un repositorio se ejecutan de inmediato. Para los que están en el frontmatter de un subagent de proyecto la regla es más estricta. Se ejecutan solo después de que hayas aceptado el diálogo para la carpeta de la que procede el agente, y una sesión `-p` no cuenta como aceptación.

**Controles para las organizaciones.** En los managed settings los administradores pueden imponer Hooks que ni el usuario ni el proyecto pueden eliminar. Con `allowManagedHooksOnly` bloquean los Hooks de usuario, de proyecto, locales y de los plugins, salvo los plugins forzados por la política. Dos allowlists limitan los Hooks `http`: `allowedHttpHookUrls` para las URL, `httpHookAllowedEnvVars` para las variables de entorno en las cabeceras. Para que cubran también los de la organización hay que escribirlas en los managed settings. Para el diagnóstico está `--safe-mode`, que arranca Claude Code sin personalizaciones pero deja activos los Hooks de la política managed.

> Los Hooks de `~/.claude/settings.json` los controlas tú. Los del `.claude/settings.json` del proyecto los controla cualquiera que pueda hacer commit en el repositorio. Recuérdalo cuando recibas una pull request que toque ese archivo.

### 13.8 Trampas y cuándo NO usarlos

Estas son las siete trampas más frecuentes:

- **Rutas relativas en los scripts.** La carpeta de trabajo del Hook no está garantizada: usa `$CLAUDE_PROJECT_DIR` o rutas absolutas, nunca `./scripts/check.sh`.
- **JSON leído con una regex.** Usa `jq` o un parser de verdad: `grep` y `sed` se rompen con el primer carácter especial.
- **Stop hook en bucle.** Un Hook en `Stop` que bloquea hace que Claude siga, y al final Claude vuelve a activar `Stop`. Si la condición no se resuelve nunca, el ciclo se repite. El payload contiene `stop_hook_active: true` cuando Claude ya está continuando por un stop hook: léelo y sal enseguida. Claude Code cierra de todos modos el turno tras 8 bloqueos seguidos (el límite se sube con `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), pero es una red de seguridad.
- **`async: true` no bloquea.** Los campos `decision: "block"` y `permissionDecision: "deny"` de un Hook asíncrono se **ignoran**. Si sale con código 2 solo puede hacer llegar un mensaje a Claude, con la acción ya realizada. Para bloquear hace falta un Hook síncrono.
- **`PostToolUse` no anula.** La herramienta ya se ha ejecutado: puedes registrar, formatear, avisar. Para bloquear hace falta `PreToolUse`. Si un Hook `prompt` en este evento responde `ok: false`, por defecto el turno se cierra. Con `continueOnBlock: true` el motivo vuelve a Claude y el turno continúa.
- **Sin acceso al terminal.** Un script no puede escribir directamente en la interfaz, y en Windows `/dev/tty` no existe. Para un mensaje al usuario usa `systemMessage`; para notificaciones, título de la ventana o bell usa `terminalSequence`.
- **Perfiles de shell que ensucian el stdout.** Si `~/.bashrc` o `~/.zshrc` imprime algo incluso en modo no interactivo, ese texto acaba delante del JSON y hace fallar el parser. Envuelve los `echo` del perfil en `if [[ $- == *i* ]]; then ... fi`.

Para que Claude continúe, un Hook en `Stop` debe devolver `decision: "block"` con un `reason`, o salir con código 2. Como alternativa está `hookSpecificOutput.additionalContext`, un feedback que hace seguir el turno sin aparecer como error. `continue: true`, en cambio, no hace falta: ya es el valor por defecto.

**Cuándo NO usar un Hook.**

- **Decisiones que requieren juicio**. Un Hook `command` es determinista. Para una pregunta como «¿es buena idea esta edición?» hace falta un subagent (véase el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)) o un Hook `prompt`.
- **Estilo y formato tras la edición**. Un linter normal (Prettier, phpcs, eslint) lanzado desde pre-commit o desde el IDE es casi siempre más fácil de entender y de corregir que un Hook PostToolUse.
- **Workflows que usarás una sola vez**. Escribir el script, configurarlo y verificarlo cuesta más de lo que aporta.

---

> ← [12. Subagents: orquestar trabajo especializado](12-subagents.md) | [Índice](README.md) | [14. Plugins: paquetes distribuibles](14-plugins.md) →
