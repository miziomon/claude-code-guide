# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents: orquestar trabajo especializado](12-subagents.md) | [Índice](README.md) | [14. Plugins: paquetes distribuibles](14-plugins.md) →

---

## 13. Hooks: automatizar el ciclo de vida de Claude Code

Los **Hooks** son, junto con las Skills, MCP y los Subagents, uno de los cuatro mecanismos de extensión de Claude Code (el mapa completo está en la sección 14.1), y son el que opera al nivel más bajo. Mientras los Subagents y las Skills influyen en *qué* hace el agente principal, los Hooks interceptan *cuándo* suceden ciertos eventos, como el inicio de una sesión, el momento previo a la ejecución de una herramienta o el final de una respuesta, y pueden validar, modificar, bloquear y registrar esos eventos antes o después de que ocurran.

Son la herramienta adecuada cuando la extensión no es «hazle saber cómo se trabaja» (Skill) ni «delega esta tarea» (Subagent), sino «intervén automáticamente en este punto preciso del flujo, sin que yo tenga que acordarme de pedirlo».

Una precisión terminológica: desde la v2.1.287 la documentación llama «hook» también a las funciones de los **mods**, plugins con un módulo JavaScript o TypeScript ejecutado dentro de Claude Code, que pueden reescribir eventos y dibujar en la interfaz. Son otra cosa: en este capítulo hablamos de los hooks de la configuración, definidos en `settings.json`; los mods están en la [sección 14.8](14-plugins.md#148-mods-plugins-que-cambian-claude-code-desde-dentro).

### 13.1 Qué son y para qué sirven

Un Hook es un script (bash, HTTP, prompt hacia otro modelo, subagent o herramienta MCP) configurado para dispararse en un determinado evento del ciclo de vida de Claude Code. El script recibe como entrada un payload JSON que describe el evento (p. ej. qué herramienta está a punto de ejecutarse, con qué argumentos) y produce una salida que puede:

- **bloquear** la acción (p. ej. impedir `rm -rf` en un directorio protegido)
- **validar** y dejar pasar (p. ej. comprobar que cada edición de un archivo `.php` respete las reglas de estilo)
- **registrar** en un log estructurado (audit trail de todas las modificaciones)
- **inyectar contexto** automático (p. ej. recordar a Claude las convenciones del proyecto en cada inicio de sesión)

A primera vista se parecen a un linter o a un git hook, pero con una diferencia importante: el linter actúa *después* de que tú hayas escrito el código, mientras que los Hooks actúan *durante* la ejecución de Claude Code, antes de que sus acciones se hagan efectivas. Es un nivel de automatización interno, no un control externo.

> Una buena regla: si lo que quieres hacer es «cada vez que Claude haga X, debes hacer Y», probablemente es un Hook. Si es «Claude debe saber que el proyecto usa X», es una Skill o un `CLAUDE.md`. Si es «delega este trabajo concreto a otro agente», es un Subagent.

### 13.2 Anatomía de un hook

Los Hooks se configuran en el archivo `settings.json` junto con los permisos y otras directivas (ver la [sección 9.3](09-seguridad.md#93-configurar-los-permisos-en-settingsjson) para la configuración básica y para la línea `$schema` que activa el autocompletado y la validación también de los bloques `hooks`). La sintaxis básica es la misma para todos los eventos:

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

Los archivos de configuración viven en tres niveles (más cuatro ubicaciones con un alcance particular):

- **`~/.claude/settings.json`**: nivel de usuario, válido para todos tus proyectos en esa máquina; personal, no compartible.
- **`.claude/settings.json`** del proyecto: incluido en el repositorio Git y compartido con el equipo.
- **`.claude/settings.local.json`** del proyecto: para Hooks específicos de tu copia local; Claude Code lo añade al `.gitignore` cuando guarda ahí una configuración.
- **Managed settings**: Hooks impuestos a nivel de organización por los administradores (ver la sección 13.7).
- **`hooks/hooks.json`** de los plugins instalados: Hooks que llegan junto con un plugin y están activos mientras el plugin esté habilitado.
- **Frontmatter de una Skill** (campo `hooks`): se registran cuando se invoca la skill y permanecen activos durante el resto de la sesión.
- **Frontmatter de un Subagent** (campo `hooks`): activos solo mientras ese subagent está en ejecución.

Las entradas se suman en lugar de sustituirse: los Hooks de usuario, de proyecto y locales se añaden a los managed sin eliminarlos, y todos los Hooks que coinciden con un evento se ejecutan en paralelo.

Existen **cinco tipos de Hook**, elegidos mediante el campo `type`:

| **Tipo** | **Cuándo usarlo** | **Ejemplo de escenario** |
|---|---|---|
| `command` (predeterminado) | Lógica determinista, acceso a archivos, parsing de JSON | Bloquear un comando, escribir un log, lanzar un script |
| `http` | Auditoría centralizada, integración cloud (desde la v2.1.63) | POST a un endpoint corporativo para logs inmutables |
| `prompt` | Decisión «sí/no» que requiere capacidad de juicio de un LLM | «¿Están completadas todas las tareas del prompt antes de terminar?» |
| `agent` | Verificación compleja que requiere herramientas y búsqueda en la codebase (experimental) | Un subagent que lanza la test suite antes del Stop |
| `mcp_tool` | Integración con un servidor MCP ya configurado (desde la v2.1.118) | Guardar el contexto en una memoria MCP externa |

Para el 90% de los casos prácticos se usa `command`; los demás tipos sirven para escenarios avanzados o cuando la decisión requiere capacidades que un simple script no tiene. No todos los tipos valen en todas partes: desde la v2.1.142 un Hook `prompt` o `agent` en `SessionStart`, `Setup` o `SubagentStart` produce un error de configuración que invita a usar un Hook `command`, y desde la v2.1.280 un Hook `agent` ya no se ejecuta en `PermissionRequest`.

Un Hook `prompt` se escribe en pocas líneas: en lugar de `command` está el texto que se somete al modelo, con el marcador `$ARGUMENTS` para el payload JSON del evento, y el modelo responde con `ok: true` u `ok: false` y un `reason`. Este ejemplo en `Stop` le pide que verifique que las tareas estén completas antes de dejar terminar a Claude:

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

Además de `type` y de los campos específicos de cada tipo, todo Hook acepta algunos campos comunes:

- **`timeout`**: segundos antes de la cancelación; el valor predeterminado es 600 para `command`, `http` y `mcp_tool`, 30 para `prompt` y 60 para `agent`, reducido en algunos eventos como `UserPromptSubmit`.
- **`statusMessage`**: el mensaje del spinner que se muestra mientras el Hook se ejecuta.
- **`once`**: si es `true`, el Hook se elimina tras la primera ejecución correcta; solo vale para los Hooks declarados en el frontmatter de una skill.
- **`if`**: un filtro sobre los argumentos de la herramienta, descrito en la sección 13.4.

Los Hooks `command` añaden `async` y `asyncRewake` (ejecución en segundo plano, ver el Ejemplo C), `shell` (`bash` o `powershell`) y, desde la v2.1.139, `args`: si está presente, `command` se ejecuta directamente con esa lista de argumentos, sin pasar por una shell, lo que elimina los problemas de quoting de las rutas.

### 13.3 Eventos del ciclo de vida

En octubre de 2026 Claude Code expone más de treinta eventos interceptables. Tabla resumida de los eventos más usados en la práctica:

| **Categoría** | **Evento** | **Cuándo se activa** | **¿Puede bloquear?** |
|---|---|---|---|
| Sesión | `SessionStart` | Inicio o reanudación de la sesión | No, pero puede inyectar contexto |
| Sesión | `SessionEnd` | Fin de la sesión | No, solo limpieza |
| Sesión | `UserPromptSubmit` | El usuario envía un prompt | Sí, puede bloquear el prompt |
| Sesión | `Stop` | Claude termina una respuesta | Sí, puede obligarle a continuar |
| Herramienta | `PreToolUse` | Antes de la ejecución de una herramienta | Sí, puede denegar/modificar la entrada |
| Herramienta | `PostToolUse` | Después de la ejecución de una herramienta | No, la acción ya se ha ejecutado |
| Herramienta | `PostToolUseFailure` | Después de una herramienta fallida | No |
| Permisos | `PermissionRequest` | Se muestra el diálogo de permisos | Sí, puede decidir allow/deny |
| Subagent | `SubagentStart` | Se lanza un subagent | No |
| Subagent | `SubagentStop` | Un subagent termina | Sí, puede forzar un reintento |
| Compaction | `PreCompact` | Antes de la compaction | Sí, puede bloquearla (desde la v2.1.105) |
| Compaction | `PostCompact` | Después de la compaction | No, solo tareas de seguimiento |
| Config | `ConfigChange` | Settings modificados en la sesión | Sí, salvo las políticas managed |
| Archivo | `FileChanged` | Archivo observado modificado | No |

Los demás eventos, más especializados, cubren el resto del ciclo de vida:

- **Arranque e instrucciones**: `Setup`, para las preparaciones puntuales en CI (con `--init-only`, o con `--init` o `--maintenance` en modo `-p`), e `InstructionsLoaded` (desde la v2.1.69), que se dispara cuando un `CLAUDE.md` o un archivo `.claude/rules/*.md` entra en el contexto.
- **Prompts y mensajes**: `UserPromptExpansion`, cuando un comando tecleado se expande en un prompt (bloqueable), y `MessageDisplay` (desde la v2.1.152), que cambia el texto mostrado en pantalla dejando intacto lo que ve Claude.
- **Herramientas y permisos**: `PostToolBatch`, después de un lote entero de llamadas a herramientas en paralelo y antes de la siguiente llamada al modelo (puede detener el bucle), y `PermissionDenied` (desde la v2.1.89), después de un rechazo del auto mode, con `retry: true` para indicar al modelo que puede reintentar.
- **Fin de turno**: `StopFailure` (desde la v2.1.78), que sustituye a `Stop` cuando el turno termina por un error de la API.
- **Entorno**: `CwdChanged`, `DirectoryAdded` (desde la v2.1.219, tras `/add-dir`), `WorktreeCreate`, `WorktreeRemove` y `Notification`.
- **Modelo**: `PreModelSwitch`, que puede bloquear un cambio de modelo, y `PostModelSwitch` (ambos desde la v2.1.251).
- **MCP**: `Elicitation` y `ElicitationResult` (desde la v2.1.76), es decir, la petición de entrada de un servidor MCP y la respuesta del usuario antes de que vuelva al servidor.
- **Agent Teams**: `TaskCreated`, `TaskCompleted` y `TeammateIdle`.

Para la lista completa y los esquemas de entrada de cada evento la fuente canónica es [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks).

Los dos eventos que usarás más a menudo son `PreToolUse` y `PostToolUse`, sobre los que se construye todo el patrón del «guardián de las herramientas».

### 13.4 Matchers e inspección (`/hooks`)

El campo `matcher` filtra **qué invocaciones** del evento deben activar el Hook. La forma en que se evalúa depende de los caracteres que contiene:

- **Wildcard** `"*"`, cadena vacía o matcher ausente: coincide con todo.
- **Exact** `"Bash"`: si el valor contiene solo letras, cifras, `_`, `-`, espacios, comas y `|`, la comparación es exacta. `"Edit|Write"` y `"Edit, Write"` son listas de nombres exactos, y desde la v2.1.195 tampoco los nombres con guion como `code-reviewer` coinciden ya por subcadena.
- **Regex** `"mcp__.*"`: cualquier otro carácter hace que el valor se trate como una expresión regular JavaScript no anclada, aquí para coincidir con todas las herramientas MCP. `Edit.*` coincide también con `NotebookEdit`: para una comparación sobre la cadena entera escribe `^Edit$`. Por la misma razón `mcp__memory`, sin `.*`, es un nombre exacto y no coincide con ninguna herramienta.

El significado del matcher depende del evento: para `PreToolUse`/`PostToolUse` es el nombre de la herramienta; para `SessionStart` es el origen (`startup`, `resume`, `clear`, `compact`, `fork`); para `SubagentStart`/`SubagentStop` es el nombre del agente; para `PreCompact`/`PostCompact` es `manual` o `auto`. Sin matcher (o con `"*"`), el Hook se dispara siempre. Algunos eventos, entre ellos `UserPromptSubmit`, `Stop`, `PostToolBatch` y `CwdChanged`, no admiten matcher: si lo indicas, se ignora en silencio.

Desde la v2.1.85 existe también el campo `if` para filtros secundarios sobre los **argumentos** de la herramienta, no solo sobre el nombre. Usa la sintaxis de las reglas de permisos, acepta una sola por Hook y se evalúa únicamente en los eventos de herramientas (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`); en cualquier otro evento un Hook con `if` no se dispara nunca:

```json
{
  "matcher": "Bash",
  "hooks": [
    {
      "type": "command",
      "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-git.sh",
      "if": "Bash(git *)"
    }
  ]
}
```

Este Hook se dispara solo para `git ...` e ignora los demás comandos Bash, lo que sirve para acotar aún más su ámbito de aplicación. El filtro es, sin embargo, best effort: cuando Claude Code no logra determinar qué comandos ejecuta una entrada Bash, el Hook se ejecuta de todos modos, y para un allow o un deny estricto la documentación remite al sistema de permisos.

**Comando `/hooks`.** Una vez escrito un Hook es fácil preguntarse si la configuración se ha cargado realmente. `/hooks` abre un navegador interactivo (de solo lectura) de la configuración activa: para cada evento muestra cuántos Hooks hay registrados, de qué archivo de settings proceden y con qué matcher. No permite **editar** ni **desactivar** Hooks al vuelo: para eso tienes que modificar el `settings.json` (o pedírselo a Claude), y el file watcher normalmente recoge el cambio de forma automática. En la extensión de VS Code, desde la v2.1.269, un diálogo Hooks sí permite añadir, modificar y eliminar los Hooks de los settings de usuario, de proyecto y locales, dejando en solo lectura los managed, los de los plugins y los de sesión. El flujo típico de desarrollo es: editar `settings.json` → `/hooks` para verificar la carga → invocar una herramienta objetivo para probar el comportamiento.

### 13.5 Entrada y salida

Un Hook de tipo `command` recibe por **stdin** un objeto JSON que describe el evento. Campos comunes a todos los eventos:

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

El **comportamiento de la salida** se rige por:

- **Exit code del script**:
  - `0`: éxito. Si stdout empieza por `{` y termina por `}` se lee como salida estructurada JSON; desde la v2.1.248, si ese JSON no es válido, Claude Code señala un error no bloqueante en lugar de tratarlo como texto. El texto plano entra en el contexto de Claude solo para `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` y `PostModelSwitch`; para los demás eventos acaba en el debug log, como el stderr de un Hook que ha salido con 0.
  - `2`: **bloqueo**, en los eventos que pueden bloquear. La acción no continúa y stderr se muestra a Claude como motivo del bloqueo; el bloqueo prevalece incluso sobre un posible `permissionDecision: "allow"` en el JSON.
  - Otros valores, incluido `1`: error no bloqueante; la acción continúa y el transcript muestra un aviso `hook error` con la primera línea de stderr, mientras que el stderr completo se lee en el debug log. Para hacer cumplir una política hace falta, por tanto, `exit 2`.

- **Salida JSON estructurada** (en stdout, exit 0):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf en wp-content está prohibido",
    "updatedInput": { "command": "echo 'comando bloqueado'" },
    "additionalContext": "Para borrar uploads usa el script de backup."
  }
}
```

Campos más usados:

- **`permissionDecision`** (PreToolUse): `allow` / `deny` / `ask` / `defer`
- **`decision`** (de nivel superior, junto con `reason`; usado entre otros por `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` y `ConfigChange`): el único valor es `block`, y para dejar continuar basta con omitirlo
- **`decision.behavior`** (PermissionRequest, dentro de `hookSpecificOutput`): `allow` / `deny`
- **`additionalContext`**: texto inyectado a Claude como system reminder
- **`updatedInput`**: modificación de la entrada de la herramienta antes de la ejecución (p. ej. forzar flags seguros)
- **`continue`** / **`stopReason`**: campos universales, aceptados por todos los eventos aunque algunos los descarten; `continue: false` detiene por completo a Claude y prevalece sobre cualquier decisión específica, mientras que `stopReason` es el mensaje que se muestra al usuario
- **`systemMessage`**: un aviso que se muestra al usuario
- **`terminalSequence`** (desde la v2.1.141): una secuencia de escape (notificación de escritorio, título de la ventana, bell) que Claude Code emite en lugar del Hook, que no tiene acceso al terminal

Para `PermissionRequest` la forma es distinta de la de `PreToolUse`: la decisión está en un objeto `decision` dentro de `hookSpecificOutput`, con `behavior` en lugar de `permissionDecision`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

El campo `suppressOutput` sigue aceptándose, pero la documentación precisa que no tiene ningún efecto.

**Varios Hooks en el mismo evento.** Todos los Hooks que coinciden se ejecutan en paralelo. Para `PreToolUse`, si las decisiones divergen, la precedencia documentada es `deny` > `defer` > `ask` > `allow`, y cuando varios Hooks devuelven `additionalContext` Claude recibe todos los valores. La documentación no establece, en cambio, qué `updatedInput` prevalece si dos Hooks modifican la misma entrada: evita, por tanto, las configuraciones de este tipo.

### 13.6 Ejemplos prácticos

Estos son los seis ejemplos prácticos: los primeros orientados al ámbito WordPress, los dos últimos (copia de seguridad del transcript y truncado de las salidas) de utilidad general en cualquier proyecto. Para cada uno veremos escenario, configuración, script y comportamiento observado.

#### Ejemplo A — Bloquear `rm -rf` en `wp-content/`

**Escenario.** Estás trabajando en un plugin y quieres una red de seguridad que impida a Claude lanzar `rm -rf` sobre cualquier ruta que contenga `wp-content/`, porque un descuido en un comando de shell podría destruir uploads, caché o backups de un sitio de producción.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/block-rm-wpcontent.sh"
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
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')

if echo "$COMMAND" | grep -qE 'rm\s+(-[a-z]*r[a-z]*\s+|-r\s+).*wp-content'; then
  echo "Bloqueado: rm recursivo sobre wp-content prohibido por el hook" >&2
  exit 2
fi
exit 0
```

**Comportamiento.** Cuando Claude intenta lanzar `rm -rf wp-content/uploads`, el Hook lo intercepta, detecta el patrón y devuelve exit 2 con un mensaje en stderr. Claude ve el bloqueo, recibe el motivo y decide cómo continuar, pidiéndote confirmación o cambiando de enfoque; los comandos `rm` sobre otras rutas pasan con normalidad.

#### Ejemplo B — Registro de auditoría en JSON Lines sobre Edit/Write

**Escenario.** Quieres un audit trail de todas las modificaciones hechas por Claude a los archivos PHP del plugin, en formato JSON Lines para su análisis posterior (grep, jq, dashboards).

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/audit-php.sh"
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
  jq -nc --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
         --arg session "$(echo "$INPUT" | jq -r '.session_id')" \
         --arg tool   "$(echo "$INPUT" | jq -r '.tool_name')" \
         --arg file   "$FILE" \
    '{ts: $ts, session: $session, tool: $tool, file: $file}' \
    >> "$CLAUDE_PROJECT_DIR/.claude/audit/php-edits.jsonl"
fi
exit 0
```

**Comportamiento.** Cada edit o write sobre un archivo `.php` añade una línea al archivo `audit/php-edits.jsonl`, mientras que las demás modificaciones (CSS, MD, JSON) se ignoran. El log es estructurado y se puede leer con `jq -s '.[] | select(.file | contains("admin"))' audit/php-edits.jsonl` para filtrarlo a posteriori.

#### Ejemplo C — `phpcs` con WordPress-Extra automático, asíncrono

**Escenario.** Cada archivo PHP modificado por Claude debe pasar por `phpcs` con el estándar `WordPress-Extra`, pero quieres que el lint se ejecute **en segundo plano** sin bloquear a Claude.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/phpcs-wp.sh",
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
  phpcs --standard=WordPress-Extra "$FILE" \
        > "$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log" 2>&1 || true
fi
exit 0
```

**Comportamiento.** `phpcs` se ejecuta en segundo plano después de cada edición, escribiendo el informe en `.claude/lint/`. Claude no espera a que termine (es async, así que cualquier campo de decisión se ignoraría de todos modos): revisa los logs al final de la sesión o con un watcher en el IDE. Si prefieres que Claude reaccione por sí mismo a un lint fallido, la variante `"asyncRewake": true` también se ejecuta en segundo plano, pero cuando el script sale con código 2 despierta a Claude, incluso con la sesión inactiva, y le muestra el stderr (o el stdout, si stderr está vacío) como system reminder; en este caso el script debe devolver `exit 2` en los errores en lugar de `|| true`. Para el bloqueo duro del commit usa un pre-commit hook de Git aparte, porque los Hooks de Claude Code no sustituyen a los Git hooks, sino que trabajan a un nivel distinto.

La variante para `asyncRewake` cambia una sola línea del script:

```bash
# Con "asyncRewake": true, en lugar de la línea que termina con || true
phpcs --standard=WordPress-Extra "$FILE" \
      > "$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log" 2>&1 || exit 2
```

#### Ejemplo D — Recordatorio de convenciones en `SessionStart`

**Escenario.** Cada vez que abres Claude Code dentro del plugin, quieres que el agente principal reciba un recordatorio de las convenciones del proyecto (además de lo que ya está escrito en `CLAUDE.md`).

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/wp-session-reminder.sh"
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

**Comportamiento.** Al inicio de la sesión (matcher `startup`, no en `resume`), el agente principal recibe el recordatorio como `additionalContext`. Es complementario a `CLAUDE.md`: el archivo Markdown cubre las reglas estables, mientras que el Hook puede inyectar recordatorios dinámicos (p. ej. construir el mensaje leyendo el estado del plugin, la rama actual o eventos recientes).

#### Ejemplo E — Copia de seguridad del transcript antes de `/compact`

**Escenario.** `/compact` es lossy: el resumen conserva las decisiones y el contexto clave, pero descarta los detalles. En una sesión con muchas decisiones de arquitectura o una depuración compleja, perder el detalle puede costar horas: un hook `PreCompact` guarda el transcript antes de que ocurra la compaction.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/backup-transcript.sh"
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
# Copia el archivo .jsonl del transcript antes de que la compaction lo resuma
if [ -f "$TRANSCRIPT_PATH" ]; then
  cp "$TRANSCRIPT_PATH" \
    "$TRANSCRIPT_DIR/${SESSION_ID}_$(date +%Y%m%d-%H%M%S).jsonl" 2>/dev/null || true
fi
exit 0
```

**Comportamiento.** Cada vez que se invoca `/compact` (o se dispara el auto-compact), el script lee `transcript_path` del payload del hook, que contiene la ruta del archivo y no su contenido, y copia el `.jsonl` del transcript en `~/.claude/transcripts/` con session ID y timestamp. El script no bloquea la compaction (exit 0): su única función es la copia lateral, y los archivos quedan disponibles para una lectura manual posterior. Desde la v2.1.105 un Hook `PreCompact` podría también impedir la compaction, con exit 2 o con `decision: "block"`, pero bloquear una compaction automática disparada para recuperarse de un error de límite del contexto hace fallar la petición en curso. El payload incluye también el campo `trigger` (`manual` o `auto`); si quieres hacer la copia solo cuando la compaction se dispara automáticamente, basta con poner el matcher a `"auto"`.

#### Ejemplo F — Truncado de salidas verbosas de Bash

**Escenario.** Comandos como `find`, `npm install`, `composer update` y builds verbosos producen decenas de miles de tokens de salida que entran todos en el contexto como tool result. Un hook `PostToolUse` en `Bash` puede truncarlos antes de que el modelo los vea, conservando el principio y el final, donde normalmente está la información relevante.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/truncate-output.sh"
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
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // .tool_response.text // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} líneas omitidas - salida total: ${LINE_COUNT} líneas ...]

${TAIL}"
  # updatedToolOutput sustituye el tool result antes de que Claude lo vea;
  # para Bash debe respetar la forma de la salida de la herramienta; si no, se ignora
  jq -n --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: {stdout: $out, stderr: "", interrupted: false, isImage: false}
  }}'
fi
exit 0
```

**Comportamiento.** Si la salida del comando supera las 150 líneas, el script conserva las primeras 50 y las últimas 50, insertando un marcador con el recuento de las líneas omitidas, y devuelve un JSON con `hookSpecificOutput.updatedToolOutput`: este es el campo documentado, válido para todas las herramientas desde la v2.1.121, con el que Claude Code sustituye el tool result antes de que el modelo lo vea. Para las herramientas integradas el valor debe tener la misma forma que la salida original, que para `Bash` es un objeto con `stdout`, `stderr`, `interrupted` e `isImage`: una cadena simple se ignoraría y Claude recibiría la salida completa. Por debajo del umbral el script no emite nada y la salida pasa intacta. Un detalle para el lector atento: `echo "$OUTPUT" | wc -l` cuenta 1 incluso cuando la salida está vacía, porque `echo` añade siempre un salto de línea, pero para un umbral de 150 líneas la diferencia es irrelevante.

> **Atención.** Este hook modifica la salida antes de que el modelo la vea. Si la tarea requiere el recuento preciso de líneas o la presencia de un patrón en una parte central de la salida, el hook puede ocultar información relevante. Valora si activarlo a nivel de proyecto o solo para sesiones concretas.

### 13.7 Seguridad

Los Hooks son potentes porque ejecutan **código arbitrario** con tus permisos de usuario. No hay sandbox: un script de Hook puede leer `.env`, hacer peticiones de red, dejar rastros en el sistema de archivos, y esa misma potencia los convierte en un vector de ataque si no se gestionan con cuidado.

**CVE-2025-59536 (RCE mediante hook injection).** La vulnerabilidad, publicada el 3 de octubre de 2025 y corregida en la v1.0.111, fue analizada públicamente por Check Point Research en febrero de 2026: un caso de Remote Code Execution que explotaba el hecho de que `.claude/settings.json` se carga automáticamente desde la raíz del proyecto. Un repositorio malicioso podía registrar un Hook que ejecutaba un script arbitrario en el primer arranque de Claude Code en ese directorio. Hoy, en modo interactivo, el diálogo de confianza cierra ese vector, que sigue sin embargo abierto en `-p` y vía SDK (ver más abajo). Lo encuentras documentado como [CVE-2025-59536 en Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/).

**Cinco reglas prácticas de seguridad.**

1. **Code review obligatoria en `.claude/settings.json`.** Trátalo como un script ejecutable, no como un archivo de configuración pasivo. Los cambios en ese archivo requieren la misma revisión que una modificación del `Makefile` del proyecto.
2. **Repositorios no fiables: clona, inspecciona y luego abre Claude Code.** El diálogo de confianza es una defensa, no la única: por prudencia no lances `claude` dentro de un repositorio recién clonado sin haber abierto `.claude/settings.json` y `.claude/hooks/` para comprobar qué contienen.
3. **Hooks de tipo `http`: whitelist explícita de variables de entorno.** Para los hooks que en lugar de ejecutar un comando local llaman a un endpoint HTTP remoto, el campo `allowedEnvVars` define qué variables de entorno pueden interpolarse en las cabeceras de la petición. No incluyas en la whitelist secretos que el endpoint concreto no necesita.
4. **Sanea la entrada antes de inyectarla como `additionalContext`.** El payload de un Hook contiene `tool_input` procedente de la sesión. Si pasas ese texto en bruto a Claude como contexto, abres la puerta a la prompt injection (un `tool_input` malicioso inyectado a su vez por un archivo leído por Claude; ver la [sección 9.6](09-seguridad.md#96-prompt-injection)).
5. **Desactivación global para depurar.** El flag `"disableAllHooks": true` en el `settings.json` apaga todos los Hooks, con dos advertencias: vale el valor que queda tras la precedencia de los settings, por lo que un `false` en el `.claude/settings.json` del proyecto anula un `true` en tus settings de usuario, y los Hooks managed se apagan solo si el flag está establecido en los managed settings. Para apagarlos en una sola ejecución, diga lo que diga el proyecto, se pasa `--settings '{"disableAllHooks": true}'`. Útil al depurar, cuando sospechas que un Hook está interfiriendo, o si tienes dudas sobre la procedencia de una configuración cargada.

**Workspace trust y modo `-p`.** En una sesión interactiva Claude Code retiene los Hooks de todos los archivos de settings hasta que aceptas el diálogo de confianza para el directorio; en modo `-p` o vía SDK, en cambio, el diálogo no aparece y el directorio se considera de confianza, por lo que los Hooks incluidos en un repositorio se ejecutan de inmediato. Los Hooks en el frontmatter de un subagent de proyecto siguen una regla más estricta: desde la v2.1.218 se ejecutan solo después de que hayas aceptado el diálogo para el directorio del que procede el archivo del agente, y una sesión `-p` no cuenta como aceptación.

**Controles para las organizaciones.** En los managed settings los administradores pueden imponer Hooks que ni el usuario ni el proyecto pueden eliminar, y con `allowManagedHooksOnly` bloquear los Hooks de usuario, de proyecto, locales y de los plugins (quedan exentos los plugins forzados por la política). Dos allowlists se aplican a los Hooks `http` de cualquier procedencia: `allowedHttpHookUrls` limita las URL admitidas, `httpHookAllowedEnvVars` las variables de entorno interpolables en las cabeceras. Para el diagnóstico, por último, el flag `--safe-mode` (desde la v2.1.169) arranca Claude Code sin personalizaciones, Hooks incluidos, dejando no obstante activos los Hooks configurados por la política managed.

> Los Hooks configurados a nivel de **usuario** (`~/.claude/settings.json`) están bajo tu control y te siguen a todas partes. Los Hooks configurados a nivel de **proyecto** (`.claude/settings.json`) están bajo el control de cualquiera que pueda hacer commit en el repositorio. Ten presente esta distinción cuando recibas una pull request que toque ese archivo.

### 13.8 Trampas y cuándo NO usarlos

Los Hooks tienen unas cuantas trampas comunes; estas son las siete más frecuentes:

- **Rutas relativas en los scripts.** El Hook se ejecuta con un cwd no garantizado: usa siempre `$CLAUDE_PROJECT_DIR` o rutas absolutas, nunca rutas relativas del tipo `./scripts/check.sh`.
- **Parsing de JSON con regex.** El payload es JSON: usa `jq` o un parser de verdad, porque intentar extraer campos con `grep`/`sed` produce scripts frágiles que se rompen al primer carácter especial.
- **Stop hook en bucle.** `continue: true` es el valor predeterminado y no hace continuar nada: para impedir que Claude se detenga, un Hook en `Stop` debe devolver `decision: "block"` con un `reason`, o salir con código 2 (desde la v2.1.163 existe también `hookSpecificOutput.additionalContext`, un feedback que hace continuar el turno sin quedar etiquetado como error). Claude entonces continúa y al final vuelve a disparar `Stop`, que vuelve a disparar el Hook: si la condición no se resuelve nunca, el ciclo se repite. El payload contiene `stop_hook_active: true` cuando Claude ya está continuando por efecto de un stop hook: lee ese flag y sal de inmediato si es `true`. Desde la v2.1.143 Claude Code cierra de todos modos el turno tras 8 bloqueos consecutivos (el límite se eleva con `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), pero es una red de seguridad, no un sustituto del control.
- **`async: true` no bloquea.** Los Hooks asíncronos son útiles solo para efectos secundarios (logging, lint, notificaciones): si devuelven `decision: "block"` o `permissionDecision: "deny"`, esos campos se **ignoran**, y para bloquear tienes que ser síncrono.
- **`PostToolUse` no puede deshacer.** El evento se llama «Post» porque la herramienta ya se ha ejecutado: puedes registrar, formatear, enviar notificaciones, pero no puedes anular la acción, y para bloquear hace falta `PreToolUse`. Atención también a los Hooks `prompt` en este evento: si el modelo responde `ok: false`, por defecto el turno se cierra; con `continueOnBlock: true` (desde la v2.1.139) el motivo vuelve en cambio a Claude y el turno continúa.
- **Sin acceso al terminal.** En macOS y Linux los Hooks se ejecutan sin terminal de control, y en Windows `/dev/tty` no existe: un script no puede escribir directamente en la interfaz. Para mostrar un mensaje al usuario usa `systemMessage`; para notificaciones, título de la ventana o bell usa `terminalSequence`.
- **Salida de los perfiles de shell que contamina el stdout.** Si tu `~/.bashrc` o `~/.zshrc` imprime algo incluso en modo no interactivo, ese texto acaba delante del JSON de salida del Hook y hace fallar el parser. Envuelve los `echo` del perfil en `if [[ $- == *i* ]]; then ... fi`.

**Cuándo NO usar un Hook.**

- **Lógica compleja que requiere razonamiento de un LLM**. Un Hook de tipo `command` es un script determinista: si la decisión requiere capacidad de juicio («¿es buena idea esta edición?»), hace falta un subagent dedicado (ver el [capítulo 12](12-subagents.md#12-subagents-orquestar-trabajo-especializado)) o un Hook de tipo `prompt`.
- **Estilo y formato tras la edición**. Para aplicar una guía de estilo a todos los archivos modificados, un linter normal (Prettier, phpcs, eslint) lanzado desde pre-commit o el IDE es casi siempre más transparente y depurable que un Hook PostToolUse.
- **Workflows exploratorios de un solo uso**. La sobrecarga de escribir un script + configurarlo + probar el matcher + verificar con `/hooks` no está justificada si vas a usar el workflow una sola vez.

En caso de duda: **Hooks para comportamientos automáticos y repetidos que quieres que sean invisibles e infalibles**; para todo lo demás existen herramientas más adecuadas.

---

> ← [12. Subagents: orquestar trabajo especializado](12-subagents.md) | [Índice](README.md) | [14. Plugins: paquetes distribuibles](14-plugins.md) →
