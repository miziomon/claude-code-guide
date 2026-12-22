# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents: orchestrating specialized work](12-subagents.md) | [Index](README.md) | [14. Plugins: distributable packages](14-plugins.md) →

---

## 13. Hooks: automating Claude Code's lifecycle

**Hooks** are, together with Skills, MCP and Subagents, one of the four extension mechanisms of Claude Code (the full map is in section 14.1), and they are the one that operates at the lowest level. While Subagents and Skills influence *what* the main agent does, Hooks intercept *when* certain events happen, such as the start of a session, the moment before a tool runs or the end of a response, and they can validate, modify, block and log those events before or after they occur.

They are the right tool when the extension is not "let it know how we work" (Skill) or "delegate this task" (Subagent), but "step in automatically at this precise point in the flow, without me having to remember to ask for it".

A note on terminology: since v2.1.287 the documentation also calls "hooks" the functions of **mods**, plugins with a JavaScript or TypeScript module executed inside Claude Code, which can rewrite events and draw in the interface. They are a different thing: in this chapter we talk about settings hooks, configured in `settings.json`; mods are covered in [section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside).

### 13.1 What they are and what they're for

A Hook is a script (bash, HTTP, a prompt to another model, a subagent or an MCP tool) configured to fire on a given event of Claude Code's lifecycle. The script receives as input a JSON payload describing the event (e.g. which tool is about to run, with which arguments) and produces an output that can:

- **block** the action (e.g. prevent `rm -rf` on a protected folder)
- **validate** and let it through (e.g. check that every edit to a `.php` file follows style rules)
- **log** to a structured log (audit trail of all changes)
- **inject context** automatically (e.g. remind Claude of the project conventions at every session start)

At first glance they look like a linter or a git hook, but with an important difference: the linter acts *after* the code has been written by you, while Hooks act *during* Claude Code's execution, before its actions take effect. It is an internal automation layer, not an external check.

> A good rule of thumb: if the thing you want to do is "every time Claude does X, you must do Y", it is probably a Hook. If it is "Claude must know that the project uses X", it is a Skill or a `CLAUDE.md`. If it is "delegate this specific job to another agent", it is a Subagent.

### 13.2 Anatomy of a hook

Hooks are configured in the `settings.json` file together with permissions and other directives (see [section 9.3](09-security.md#93-configuring-permissions-in-settingsjson) for the basic setup and for the `$schema` line that enables autocomplete and validation of the `hooks` blocks too). The basic syntax is the same for all events:

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<pattern>",
        "hooks": [
          {
            "type": "command",
            "command": "<script-path>"
          }
        ]
      }
    ]
  }
}
```

The configuration files live at three levels (plus four locations with a particular scope):

- **`~/.claude/settings.json`**: user level, valid for all your projects on that machine; personal, not shareable.
- **`.claude/settings.json`** of the project: committed to Git and shared with the team.
- **`.claude/settings.local.json`** of the project: for Hooks specific to your local copy; Claude Code adds it to `.gitignore` when it saves a setting there.
- **Managed settings**: Hooks imposed at organization level by administrators (see section 13.7).
- **`hooks/hooks.json`** of installed plugins: Hooks that ship with a plugin and are active as long as the plugin is enabled.
- **Frontmatter of a Skill** (`hooks` field): registered when the skill is invoked, they stay active for the rest of the session.
- **Frontmatter of a Subagent** (`hooks` field): active only while that subagent is running.

Entries add up instead of replacing each other: user, project and local Hooks are added to the managed ones without removing them, and all the Hooks matching an event run in parallel.

There are **five types of Hook**, chosen through the `type` field:

| **Type** | **When to use it** | **Example scenario** |
|---|---|---|
| `command` (default) | Deterministic logic, file access, JSON parsing | Block a command, write a log, launch a script |
| `http` | Centralized audit, cloud integration (since v2.1.63) | POST to a company endpoint for immutable logs |
| `prompt` | "Yes/no" decision that requires LLM judgment | "Are all the tasks in the prompt completed before stopping?" |
| `agent` | Complex verification that requires tools and codebase search (experimental) | A subagent that runs the test suite before Stop |
| `mcp_tool` | Integration with an already configured MCP server (since v2.1.118) | Save the context to an external MCP memory |

For 90% of practical cases you use `command`; the other types serve advanced scenarios or cases where the decision requires capabilities a simple script does not have. Not all types are valid everywhere: since v2.1.142 a `prompt` or `agent` Hook on `SessionStart`, `Setup` or `SubagentStart` produces a configuration error that invites you to use a `command` Hook, and since v2.1.280 an `agent` Hook no longer runs on `PermissionRequest`.

A `prompt` Hook takes only a few lines: in place of `command` there is the text to submit to the model, with the `$ARGUMENTS` placeholder for the event's JSON payload, and the model answers with `ok: true` or `ok: false` plus a `reason`. This example on `Stop` asks it to check that the tasks are complete before letting Claude finish:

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

Besides `type` and the fields specific to each type, every Hook accepts a few common fields:

- **`timeout`**: seconds before cancellation; the default is 600 for `command`, `http` and `mcp_tool`, 30 for `prompt` and 60 for `agent`, reduced on some events such as `UserPromptSubmit`.
- **`statusMessage`**: the spinner message shown while the Hook runs.
- **`once`**: if `true`, the Hook is removed after its first successful execution; it only applies to Hooks declared in a skill's frontmatter.
- **`if`**: a filter on the tool arguments, described in section 13.4.

`command` Hooks add `async` and `asyncRewake` (background execution, see Example C), `shell` (`bash` or `powershell`) and, since v2.1.139, `args`: if present, `command` is executed directly with that list of arguments, without going through a shell, which eliminates path quoting problems.

### 13.3 Lifecycle events

As of October 2026 Claude Code exposes more than thirty interceptable events. Summary table of the events most used in practice:

| **Category** | **Event** | **When it fires** | **Can it block?** |
|---|---|---|---|
| Session | `SessionStart` | Session start or resume | No, but it can inject context |
| Session | `SessionEnd` | Session end | No, cleanup only |
| Session | `UserPromptSubmit` | User submits a prompt | Yes, it can block the prompt |
| Session | `Stop` | Claude finishes a response | Yes, it can force it to continue |
| Tool | `PreToolUse` | Before a tool runs | Yes, it can deny/modify the input |
| Tool | `PostToolUse` | After a tool runs | No, the action has already run |
| Tool | `PostToolUseFailure` | After a failed tool | No |
| Permissions | `PermissionRequest` | Permission dialog shown | Yes, it can decide allow/deny |
| Subagent | `SubagentStart` | A subagent is spawned | No |
| Subagent | `SubagentStop` | A subagent finishes | Yes, it can force a retry |
| Compaction | `PreCompact` | Before compaction | Yes, it can block it (since v2.1.105) |
| Compaction | `PostCompact` | After compaction | No, follow-up tasks only |
| Config | `ConfigChange` | Settings changed during the session | Yes, except managed policies |
| File | `FileChanged` | Watched file modified | No |

The other, more specialized events cover the rest of the lifecycle:

- **Startup and instructions**: `Setup`, for one-off preparations in CI (with `--init-only`, or with `--init` or `--maintenance` in `-p` mode), and `InstructionsLoaded` (since v2.1.69), which fires when a `CLAUDE.md` or a `.claude/rules/*.md` file enters the context.
- **Prompts and messages**: `UserPromptExpansion`, when a typed command expands into a prompt (blockable), and `MessageDisplay` (since v2.1.152), which changes the text shown on screen while leaving what Claude sees unchanged.
- **Tools and permissions**: `PostToolBatch`, after a whole batch of parallel tool calls and before the next call to the model (it can stop the loop), and `PermissionDenied` (since v2.1.89), after a refusal in auto mode, with `retry: true` to tell the model it may try again.
- **End of turn**: `StopFailure` (since v2.1.78), which replaces `Stop` when the turn ends because of an API error.
- **Environment**: `CwdChanged`, `DirectoryAdded` (since v2.1.219, after `/add-dir`), `WorktreeCreate`, `WorktreeRemove` and `Notification`.
- **Model**: `PreModelSwitch`, which can block a model change, and `PostModelSwitch` (both since v2.1.251).
- **MCP**: `Elicitation` and `ElicitationResult` (since v2.1.76), that is, an MCP server's request for input and the user's answer before it goes back to the server.
- **Agent Teams**: `TaskCreated`, `TaskCompleted` and `TeammateIdle`.

For the full list and the input schemas of each event the canonical source is [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks).

The two events you will use most often are `PreToolUse` and `PostToolUse`, on which the whole "tool guardian" pattern is built.

### 13.4 Matchers and inspection (`/hooks`)

The `matcher` field filters **which invocations** of the event should trigger the Hook. How it is evaluated depends on the characters it contains:

- **Wildcard** `"*"`, empty string or missing matcher: matches everything.
- **Exact** `"Bash"`: if the value contains only letters, digits, `_`, `-`, spaces, commas and `|`, the comparison is exact. `"Edit|Write"` and `"Edit, Write"` are lists of exact names, and since v2.1.195 hyphenated names such as `code-reviewer` no longer match by substring either.
- **Regex** `"mcp__.*"`: any other character makes the value be treated as an unanchored JavaScript regular expression, here to match all MCP tools. `Edit.*` also matches `NotebookEdit`: for a comparison on the whole string write `^Edit$`. For the same reason `mcp__memory`, without `.*`, is an exact name and matches no tool.

The meaning of the matcher depends on the event: for `PreToolUse`/`PostToolUse` it is the tool name; for `SessionStart` it is the source (`startup`, `resume`, `clear`, `compact`, `fork`); for `SubagentStart`/`SubagentStop` it is the agent name; for `PreCompact`/`PostCompact` it is `manual` or `auto`. Without a matcher (or with `"*"`), the Hook always fires. Some events, including `UserPromptSubmit`, `Stop`, `PostToolBatch` and `CwdChanged`, do not support the matcher: if you specify one it is silently ignored.

Since v2.1.85 there is also the `if` field for secondary filters on the tool's **arguments**, not just its name. It uses the permission rule syntax, accepts only one rule per Hook and is evaluated only on tool events (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`); on any other event a Hook with `if` never fires:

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

This Hook fires only for `git ...` and ignores the other Bash commands, which is useful to narrow its scope even further. The filter is best effort, though: when Claude Code cannot determine which commands a Bash input executes, the Hook runs anyway, and for a strict allow or deny the documentation points to the permission system.

**The `/hooks` command.** Once a Hook is written it is natural to wonder whether the configuration has actually been loaded. `/hooks` opens an interactive (read-only) browser of the active configuration: for each event it shows how many Hooks are registered, which settings file they come from, with which matcher. It does not let you **edit** or **disable** Hooks on the fly: for that you must modify `settings.json` (or ask Claude to do it), and the file watcher normally picks up the change automatically. In the VS Code extension, since v2.1.269, a Hooks dialog does let you add, edit and remove the Hooks of the user, project and local settings, leaving the managed, plugin and session ones read-only. The typical development flow is: edit `settings.json` → `/hooks` to verify loading → invoke a target tool to test the behavior.

### 13.5 Input and output

A `command` Hook receives via **stdin** a JSON object describing the event. Fields common to all events:

```json
{
  "session_id": "abc123",
  "cwd": "/home/user/wp-plugins/access-control",
  "hook_event_name": "PreToolUse",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl"
}
```

For `PreToolUse`, `tool_name` and `tool_input` are added:

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "rm -rf wp-content/uploads" }
}
```

The **output behavior** is governed by:

- **The script's exit code**:
  - `0`: success. If stdout starts with `{` and ends with `}` it is read as structured JSON output; since v2.1.248, if that JSON is invalid, Claude Code reports a non-blocking error instead of treating it as text. Plain text enters Claude's context only for `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` and `PostModelSwitch`; for the other events it goes to the debug log, like the stderr of a Hook that exited with 0.
  - `2`: **block**, on the events that can block. The action does not proceed and stderr is shown to Claude as the reason for the block; the block also prevails over any `permissionDecision: "allow"` in the JSON.
  - Other values, including `1`: non-blocking error; the action proceeds and the transcript shows a `hook error` warning with the first line of stderr, while the full stderr can be read in the debug log. To enforce a policy you therefore need `exit 2`.

- **Structured JSON output** (on stdout, exit 0):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf on wp-content is forbidden",
    "updatedInput": { "command": "echo 'command blocked'" },
    "additionalContext": "To delete uploads use the backup script."
  }
}
```

Most used fields:

- **`permissionDecision`** (PreToolUse): `allow` / `deny` / `ask` / `defer`
- **`decision`** (top-level, together with `reason`; used among others by `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` and `ConfigChange`): the only value is `block`, and to let things proceed you simply omit it
- **`decision.behavior`** (PermissionRequest, inside `hookSpecificOutput`): `allow` / `deny`
- **`additionalContext`**: text injected to Claude as a system reminder
- **`updatedInput`**: modification of the tool input before execution (e.g. forcing safe flags)
- **`continue`** / **`stopReason`**: universal fields, accepted by every event even though some discard them; `continue: false` stops Claude entirely and prevails over any specific decision, while `stopReason` is the message shown to the user
- **`systemMessage`**: a warning shown to the user
- **`terminalSequence`** (since v2.1.141): an escape sequence (desktop notification, window title, bell) that Claude Code emits on behalf of the Hook, which has no access to the terminal

For `PermissionRequest` the shape differs from that of `PreToolUse`: the decision sits in a `decision` object inside `hookSpecificOutput`, with `behavior` in place of `permissionDecision`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

The `suppressOutput` field is still accepted, but the documentation states that it has no effect.

**Multiple Hooks on the same event.** All matching Hooks run in parallel. For `PreToolUse`, if the decisions diverge, the documented precedence is `deny` > `defer` > `ask` > `allow`, and when several Hooks return `additionalContext` Claude receives all the values. The documentation does not establish, however, which `updatedInput` prevails if two Hooks modify the same input: avoid configurations of this kind.

### 13.6 Practical examples

Six practical examples follow: the first ones are oriented to the WordPress world, the last two (transcript backup and output truncation) are of general use on any project. For each one we will look at the scenario, configuration, script and observed behavior.

#### Example A — Block `rm -rf` in `wp-content/`

**Scenario.** You are working on a plugin and you want a safety net that prevents Claude from running `rm -rf` on any path containing `wp-content/`, because a slip in a shell command could destroy uploads, cache or backups of a production site.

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
  echo "Blocked: recursive rm on wp-content is forbidden by the hook" >&2
  exit 2
fi
exit 0
```

**Behavior.** When Claude tries to run `rm -rf wp-content/uploads`, the Hook intercepts it, detects the pattern and returns exit 2 with a message on stderr. Claude sees the block, receives the reason and decides how to proceed, asking you for confirmation or changing approach; `rm` commands on other paths go through normally.

#### Example B — JSON Lines audit log on Edit/Write

**Scenario.** You want an audit trail of all the changes Claude makes to the plugin's PHP files, in JSON Lines format for later analysis (grep, jq, dashboards).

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

**Behavior.** Every edit or write on a `.php` file appends a line to the `audit/php-edits.jsonl` file, while the other changes (CSS, MD, JSON) are ignored. The log is structured and can be read with `jq -s '.[] | select(.file | contains("admin"))' audit/php-edits.jsonl` to filter it afterwards.

#### Example C — `phpcs` with WordPress-Extra automatic, async

**Scenario.** Every PHP file modified by Claude must be run through `phpcs` with the `WordPress-Extra` standard, but you want the lint to run **in the background** without blocking Claude.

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

**Behavior.** `phpcs` runs in the background after every edit, writing the report to `.claude/lint/`. Claude does not wait for completion (it is async, so any decision fields would be ignored anyway): review the logs at the end of the session or with a watcher in the IDE. If you prefer Claude to react on its own to a failed lint, the `"asyncRewake": true` variant also runs in the background, but when the script exits with code 2 it wakes Claude up, even in an idle session, and shows it the stderr (or the stdout, if stderr is empty) as a system reminder; in this case the script must return `exit 2` on errors instead of `|| true`. For a hard block on the commit use a separate Git pre-commit hook, because Claude Code Hooks do not replace Git hooks but work at a different level.

The `asyncRewake` variant changes a single line of the script:

```bash
# With "asyncRewake": true, in place of the line ending in || true
phpcs --standard=WordPress-Extra "$FILE" \
      > "$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log" 2>&1 || exit 2
```

#### Example D — Conventions reminder at `SessionStart`

**Scenario.** Every time you open Claude Code inside the plugin, you want the main agent to receive a reminder of the project conventions (beyond what is already written in `CLAUDE.md`).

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
Reminder for this session:
- All PHP hooks must verify nonce and capability.
- Output always escaped (esc_html, esc_attr, wp_kses_post).
- SQL queries only via $wpdb->prepare().
- Code style: PSR-12 + WordPress-Extra; where the two diverge, WordPress wins.
REMINDER
exit 0
```

**Behavior.** At session start (matcher `startup`, not on `resume`), the main agent receives the reminder as `additionalContext`. It complements `CLAUDE.md`: the Markdown file covers the stable rules, while the Hook can inject dynamic reminders (e.g. building the message by reading the plugin state, the current branch or recent events).

#### Example E — Transcript backup before `/compact`

**Scenario.** `/compact` is lossy: the summary keeps key decisions and context, but throws away the details. In a session with many architectural decisions or a complex debugging effort, losing the detail can cost hours: a `PreCompact` hook saves the transcript before compaction happens.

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
# The payload contains only the PATH of the transcript, not its content
TRANSCRIPT_PATH=$(echo "$INPUT" | jq -r '.transcript_path // ""')
TRANSCRIPT_DIR="${HOME}/.claude/transcripts"
mkdir -p "$TRANSCRIPT_DIR"
# Copy the transcript .jsonl file before compaction summarizes it
if [ -f "$TRANSCRIPT_PATH" ]; then
  cp "$TRANSCRIPT_PATH" \
    "$TRANSCRIPT_DIR/${SESSION_ID}_$(date +%Y%m%d-%H%M%S).jsonl" 2>/dev/null || true
fi
exit 0
```

**Behavior.** Every time `/compact` is invoked (or auto-compact kicks in), the script reads `transcript_path` from the hook payload, which contains the path of the file and not its content, and copies the transcript `.jsonl` to `~/.claude/transcripts/` with session ID and timestamp. The script does not block compaction (exit 0): its only function is the side backup, and the files remain available for later manual reading. Since v2.1.105 a `PreCompact` Hook could also prevent compaction, with exit 2 or with `decision: "block"`, but blocking an automatic compaction triggered to recover from a context limit error makes the current request fail. The payload also includes the `trigger` field (`manual` or `auto`); if you want to back up only when compaction fires automatically, just set the matcher to `"auto"`.

#### Example F — Truncating verbose Bash output

**Scenario.** Commands such as `find`, `npm install`, `composer update` and verbose builds produce tens of thousands of tokens of output that all enter the context as a tool result. A `PostToolUse` hook on `Bash` can truncate them before the model sees them, preserving head and tail, where the relevant information is usually found.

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
# The tool result is in the tool_response field of the payload
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // .tool_response.text // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} lines omitted - total output: ${LINE_COUNT} lines ...]

${TAIL}"
  # updatedToolOutput replaces the tool result before Claude sees it;
  # for Bash it must follow the shape of the tool output, otherwise it is ignored
  jq -n --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: {stdout: $out, stderr: "", interrupted: false, isImage: false}
  }}'
fi
exit 0
```

**Behavior.** If the command output exceeds 150 lines, the script keeps the first 50 and the last 50, inserting a marker with the count of omitted lines, and returns a JSON with `hookSpecificOutput.updatedToolOutput`: this is the documented field, valid for all tools since v2.1.121, with which Claude Code replaces the tool result before the model sees it. For built-in tools the value must have the same shape as the original output, which for `Bash` is an object with `stdout`, `stderr`, `interrupted` and `isImage`: a plain string would be ignored and Claude would receive the full output. Below the threshold the script emits nothing and the output passes through intact. One detail for the attentive reader: `echo "$OUTPUT" | wc -l` counts 1 even when the output is empty, because `echo` always appends a newline, but for a threshold of 150 lines the difference is irrelevant.

> **Warning.** This hook modifies the output before the model sees it. If the task requires a precise line count or the presence of a pattern in a central part of the output, the hook can hide relevant information. Consider whether to enable it at project level or only for specific sessions.

### 13.7 Security

Hooks are powerful because they execute **arbitrary code** with your user permissions. There is no sandbox: a Hook script can read `.env`, make network requests, leave traces on the filesystem, and this very power makes them an attack vector if they are not handled with care.

**CVE-2025-59536 (RCE via hook injection).** The vulnerability, published on October 3, 2025 and fixed in v1.0.111, was publicly analyzed by Check Point Research in February 2026: a case of Remote Code Execution that exploited the fact that `.claude/settings.json` is loaded automatically from the project root. A malicious repository could register a Hook that executed an arbitrary script at the first start of Claude Code in that directory. Today, in interactive mode, the trust dialog closes that vector, which however remains open in `-p` and via SDK (see below). You can find it tracked as [CVE-2025-59536 on Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/).

**Five practical security rules.**

1. **Mandatory code review on `.claude/settings.json`.** Treat it as an executable script, not as a passive configuration file. Changes to that file require review exactly like a change to the project's `Makefile`.
2. **Untrusted repositories: clone, inspect, then open Claude Code.** The trust dialog is one defense, not the only one: to be safe, do not launch `claude` inside a freshly cloned repo without having opened `.claude/settings.json` and `.claude/hooks/` to check what they contain.
3. **`http` Hooks: explicit whitelist of env vars.** For hooks that call a remote HTTP endpoint instead of running a local command, the `allowedEnvVars` field defines which environment variables can be interpolated into the request headers. Do not whitelist secrets that the specific endpoint does not need.
4. **Sanitize the input before injecting it as `additionalContext`.** A Hook's payload contains `tool_input` coming from the session. If you pass that raw text to Claude as context, you open the door to prompt injection (a malicious `tool_input` itself injected by a file Claude read; see [section 9.6](09-security.md#96-prompt-injection)).
5. **Global disable for debugging.** The `"disableAllHooks": true` flag in `settings.json` turns off all Hooks, with two caveats: the value that remains after settings precedence applies, so a `false` in the project's `.claude/settings.json` overrides a `true` in your user settings, and managed Hooks are turned off only if the flag is set in the managed settings. To turn them off for a single run, whatever the project says, pass `--settings '{"disableAllHooks": true}'`. Useful when debugging, when you suspect a Hook is interfering, or if you have doubts about the origin of a loaded configuration.

**Workspace trust and `-p` mode.** In an interactive session Claude Code holds back the Hooks of all settings files until you accept the trust dialog for the folder; in `-p` mode or via SDK, instead, the dialog does not appear and the folder is considered trusted, so Hooks committed in a repository run immediately. Hooks in the frontmatter of a project subagent follow a stricter rule: since v2.1.218 they run only after you have accepted the dialog for the folder the agent file comes from, and a `-p` session does not count as acceptance.

**Controls for organizations.** In the managed settings administrators can impose Hooks that user and project cannot remove, and with `allowManagedHooksOnly` block user, project, local and plugin Hooks (plugins forced by policy remain exempt). Two allowlists apply to `http` Hooks of any origin: `allowedHttpHookUrls` limits the allowed URLs, `httpHookAllowedEnvVars` the environment variables that can be interpolated into headers. Finally, for diagnosis, the `--safe-mode` flag (since v2.1.169) starts Claude Code without customizations, Hooks included, while leaving active the Hooks configured by the managed policy.

> Hooks configured at **user** level (`~/.claude/settings.json`) are under your control and follow you everywhere. Hooks configured at **project** level (`.claude/settings.json`) are under the control of anyone who can commit to the repo. Keep this distinction in mind when you receive a pull request that touches that file.

### 13.8 Gotchas and when NOT to use them

Hooks have a number of common pitfalls, and these are the seven most frequent:

- **Relative paths in scripts.** The Hook runs with a cwd that is not guaranteed: always use `$CLAUDE_PROJECT_DIR` or absolute paths, never relative paths like `./scripts/check.sh`.
- **JSON parsing with regex.** The payload is JSON: use `jq` or a real parser, because trying to extract fields with `grep`/`sed` produces fragile scripts that break at the first special character.
- **Stop hook in a loop.** `continue: true` is the default value and does not make anything continue: to prevent Claude from stopping, a Hook on `Stop` must return `decision: "block"` with a `reason`, or exit with code 2 (since v2.1.163 there is also `hookSpecificOutput.additionalContext`, feedback that lets the turn continue without being labeled as an error). Claude then continues and at the end triggers `Stop` again, which triggers the Hook again: if the condition never resolves, the cycle repeats. The payload contains `stop_hook_active: true` when Claude is already continuing because of a stop hook: read that flag and exit immediately if it is `true`. Since v2.1.143 Claude Code closes the turn anyway after 8 consecutive blocks (the limit can be raised with `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), but it is a safety net, not a substitute for the check.
- **`async: true` does not block.** Asynchronous Hooks are useful only for side effects (logging, lint, notifications): if they return `decision: "block"` or `permissionDecision: "deny"`, those fields are **ignored**, and to block you must be synchronous.
- **`PostToolUse` cannot undo.** The event is called "Post" because the tool has already run: you can log, format, send notifications, but you cannot undo the action, and to block you need `PreToolUse`. Also watch out for `prompt` Hooks on this event: if the model answers `ok: false`, by default the turn closes; with `continueOnBlock: true` (since v2.1.139) the reason goes back to Claude instead and the turn continues.
- **No terminal access.** On macOS and Linux Hooks run without a controlling terminal, and on Windows `/dev/tty` does not exist: a script cannot write directly to the interface. To show a message to the user use `systemMessage`; for notifications, window title or bell use `terminalSequence`.
- **Shell profile output polluting stdout.** If your `~/.bashrc` or `~/.zshrc` prints something even in non-interactive mode, that text ends up in front of the Hook's JSON output and makes the parser fail. Wrap the profile `echo`s in `if [[ $- == *i* ]]; then ... fi`.

**When NOT to use a Hook.**

- **Complex logic that requires LLM reasoning**. A `command` Hook is a deterministic script: if the decision requires judgment ("is this edit a good idea?"), you need a dedicated subagent (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)) or a `prompt` Hook.
- **Post-edit style and formatting**. To apply a style guide to all modified files, a normal linter (Prettier, phpcs, eslint) launched from pre-commit or the IDE is almost always more transparent and debuggable than a PostToolUse Hook.
- **One-off exploratory workflows**. The overhead of writing a script + configuring it + testing the matcher + verifying with `/hooks` is not justified if you will use the workflow only once.

When in doubt: **Hooks for automatic, repeated behaviors that you want to be invisible and infallible**; for everything else there are more suitable tools.

---

> ← [12. Subagents: orchestrating specialized work](12-subagents.md) | [Index](README.md) | [14. Plugins: distributable packages](14-plugins.md) →
