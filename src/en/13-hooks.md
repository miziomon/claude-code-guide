# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents: orchestrating specialized work](12-subagents.md) | [Index](README.md) | [14. Plugins: distributable packages](14-plugins.md) →

---

## 13. Hooks: automating Claude Code's lifecycle

**Hooks** are one of the four extension mechanisms of Claude Code, together with Skills, MCP and Subagents (the full map is in section 14.1). They intercept specific events: the start of a session, the moment before a tool runs, the end of a response. At that point they can check, modify, block or log what is happening.

A Skill explains to Claude how the work is done, and a Subagent receives a task. A Hook steps in on its own at a point in the flow, without you having to remember to ask for it.

The documentation also uses the word "hooks" for the functions of **mods**, plugins with a JavaScript or TypeScript module executed inside Claude Code. They are a different thing, and you'll find them in [section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside). Here we talk about the hooks configured in `settings.json`.

### 13.1 What they are and what they're for

A Hook is an action that fires on a certain event. It is usually a script, but it can also be an HTTP request, a prompt to another model, a subagent or an MCP tool. It receives a JSON payload that describes the event, for example which tool is about to start and with which arguments. With its response it can:

- **block** the action (e.g. prevent `rm -rf` on a protected folder)
- **validate** and let it through (e.g. check that every edit to a `.php` file follows the style rules)
- **log** to a structured log
- **inject context** (e.g. remind Claude of the project conventions at every startup)

It resembles a linter or a git hook, but it acts at a different moment. The linter checks code that is already written, the Hook works *during* Claude Code's execution and can stop an action before it takes effect.

> A good rule: if you think "every time Claude does X, Y must happen", it is a Hook. If you think "Claude must know that the project uses X", it is a Skill or a `CLAUDE.md`. If you think "another agent should do this job", it is a Subagent.

### 13.2 Anatomy of a hook

Hooks are configured in `settings.json`, together with permissions. [Section 9.3](09-security.md#93-configuring-permissions-in-settingsjson) explains the basic setup and the `$schema` line, which enables autocomplete and validation for the `hooks` blocks too. The syntax is the same for all events:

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

You can write them in three files:

- `~/.claude/settings.json`: user level, applies to all your projects on the machine.
- The project's `.claude/settings.json`: committed to Git and shared with the team.
- The project's `.claude/settings.local.json`: only for your copy. Claude Code adds it to `.gitignore` when it saves a setting there.

Four other places have a particular scope:

- **Managed settings**: Hooks imposed by the organization's administrators (see section 13.7).
- A plugin's `hooks/hooks.json`: active as long as the plugin is enabled.
- **Frontmatter of a Skill** (`hooks` field): registered when the skill is invoked, they stay active for the rest of the session.
- **Frontmatter of a Subagent** (`hooks` field): active only while that subagent is running.

Entries add up: user, project and local Hooks are added to the managed ones. All the Hooks that match an event run in parallel.

The `type` field selects one of the **five types of Hook**:

| **Type** | **When to use it** | **Example scenario** |
|---|---|---|
| `command` (default) | Deterministic logic, file access, JSON parsing | Block a command, write a log, launch a script |
| `http` | Centralized audit, cloud integration (as of v2.1.63) | POST to a company endpoint for immutable logs |
| `prompt` | "Yes/no" decision that requires LLM judgment | "Are all the tasks in the prompt completed before stopping?" |
| `agent` | Complex verification that requires tools and codebase search (experimental) | A subagent that checks the files before Stop |
| `mcp_tool` | Integration with an already configured MCP server (as of v2.1.118) | Save the context to an external MCP memory |

For 90% of cases `command` is enough. Not all types are valid everywhere. `prompt` and `agent` work on tool, prompt and end-of-turn events. They do not work on `SessionStart`, `Setup`, `SubagentStart`, `PreCompact`, `PreSkillShellCommand` and others. An `agent` Hook does not run on `PermissionRequest` either.

A `prompt` Hook contains the text to submit to the model, with the `$ARGUMENTS` placeholder for the JSON payload. The model answers with `ok: true`, or with `ok: false` and a `reason`. This example on `Stop` checks that the tasks are complete before letting Claude finish:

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

Every Hook accepts a few common fields:

- `timeout`: seconds before cancellation. The default is 600 for `command`, `http` and `mcp_tool`, 30 for `prompt` and 60 for `agent`, reduced on some events such as `UserPromptSubmit`.
- `statusMessage`: the message shown while the Hook runs.
- `once`: if `true`, the Hook is removed after its first successful run. It applies only in a skill's frontmatter.
- `if`: a filter on the tool's arguments, described in section 13.4.

`command`, `http` and `mcp_tool` Hooks also have **`onFailure`**, the field to remember for every Hook that has to block something. Normally a Hook that does not start, times out or exits with an unexpected code **lets the action through**. One wrong path and the check is gone. With `"onFailure": "block"` the failure blocks the action (v2.1.295; for `mcp_tool` v2.1.328). In some cases `mcp_tool` Hooks already block on their own, if the connection to the server drops: to let the action through, write `"onFailure": "continue"` (v2.1.353). The field has no effect on `Stop`, `SubagentStop`, `TaskCompleted` and `TeammateIdle`, nor on background Hooks.

`command` Hooks accept four more fields:

- `async` and `asyncRewake` for background execution (see Example C);
- `shell`, which is either `bash` or `powershell`;
- `args`, a list of arguments. If present, `command` starts directly, without a shell and without quoting problems.

On Windows, though, `args` cannot launch a `.sh` file. That is why the examples in this chapter go through the shell and put `$CLAUDE_PROJECT_DIR` in quotes: without them, a path with a space breaks the command.

### 13.3 Lifecycle events

As of December 2026 Claude Code exposes 35 events you can intercept. These are the most used.

**Session and turn**

| **Event** | **When it fires** | **Can it block?** |
|------|-------|--------|
| `SessionStart` | Session start or resume | No, but it can inject context |
| `SessionEnd` | Session end | No, cleanup only |
| `UserPromptSubmit` | User submits a prompt | Yes, it can block the prompt |
| `Stop` | Claude finishes a response | Yes, it can force it to continue |

**Tools, permissions and subagents**

| **Event** | **When it fires** | **Can it block?** |
|------|-------|--------|
| `PreToolUse` | Before a tool runs | Yes, it can deny/modify the input |
| `PostToolUse` | After a tool runs | No, the action has already run |
| `PostToolUseFailure` | After a failed tool | No |
| `PermissionRequest` | Permission dialog shown | Yes, but only with a JSON decision |
| `SubagentStart` | A subagent is spawned | No |
| `SubagentStop` | A subagent finishes | Yes, it can make it continue |

**Compaction, configuration and files**

| **Event** | **When it fires** | **Can it block?** |
|------|-------|--------|
| `PreCompact` | Before compaction | Yes, it can block it (as of v2.1.105) |
| `PostCompact` | After compaction | No, follow-up tasks only |
| `ConfigChange` | Settings changed during the session | Yes, except managed policies |
| `FileChanged` | Watched file modified | No |

The others cover the rest of the lifecycle:

- **Startup and instructions**: `Setup` is for one-off preparations in CI (with `--init-only`, or with `--init` or `--maintenance` in `-p` mode). `InstructionsLoaded` fires when a `CLAUDE.md` or a `.claude/rules/*.md` file enters the context.
- **Prompts and messages**: `UserPromptExpansion` fires when a typed command expands into a prompt, and it can block it. `MessageDisplay` changes the text shown on screen, not what Claude sees.
- **Commands inside skills**: `PreSkillShellCommand` (v2.1.332) fires before the shell commands embedded in a skill or a command, the ones written with `!`. `PreToolUse` does not see them: if you use a Hook to stop dangerous commands, register it on both events. It can only block, not approve or rewrite. Earlier versions do not recognize it and show a warning at startup.
- **Tools and permissions**: `PostToolBatch` fires after a batch of parallel tool calls and can stop the turn before the next call to the model. `PermissionDenied` fires after a refusal by auto mode. With `retry: true` you tell Claude to repeat the call, but only if you were the one who asked for it.
- **End of turn**: `StopFailure` replaces `Stop` when the turn ends because of an API error. `Interrupt` (v2.1.335) fires when the turn is interrupted, and the `source` field says by whom: `user`, `session` or `system`. They do not block: they are for logging and cleanup.
- **Environment**: `CwdChanged`, `DirectoryAdded` (after `/add-dir`), `WorktreeCreate`, `WorktreeRemove` and `Notification`.
- **Model**: `PreModelSwitch`, which can block a model change, and `PostModelSwitch`.
- **MCP**: `Elicitation` and `ElicitationResult`, that is, an MCP server's request for input and your answer before it goes back to the server.
- **Agent Teams**: `TaskCreated`, `TaskCompleted` and `TeammateIdle`.

The full list, with the input schemas of each event, is at [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks). You will mostly use `PreToolUse` and `PostToolUse`.

### 13.4 Matchers and inspection (`/hooks`)

The `matcher` field determines **which invocations** of the event trigger the Hook. How it is read depends on the characters it contains:

- **Everything**: `"*"`, empty string or no matcher.
- **Exact name**, such as `"Bash"`: applies if there are only letters, digits, `_`, `-`, spaces, commas and `|`. `"Edit|Write"` and `"Edit, Write"` are lists of exact names, and a name with a hyphen such as `code-reviewer` also matches only in full.
- **Regular expression**, such as `"mcp__.*"` for all MCP tools: any other character activates an unanchored JavaScript regex. `Edit.*` also catches `NotebookEdit`; for a comparison on the whole string write `^Edit$`. Watch out for `mcp__memory`: without `.*` it is an exact name and matches no tool.

The meaning changes with the event:

- for `PreToolUse`/`PostToolUse` it is the tool name;
- for `SessionStart` it is the source (`startup`, `resume`, `clear`, `compact`, `fork`);
- for `SubagentStart`/`SubagentStop` it is the agent name;
- for `PreCompact`/`PostCompact` it is `manual` or `auto`.

Some events, including `UserPromptSubmit`, `Stop`, `PostToolBatch` and `CwdChanged`, do not support the matcher: if you specify one, it is silently ignored.

On `PreToolUse` and `PermissionRequest` the `Bash` matcher also covers commands launched by the Monitor tool (v2.1.314). There the Hook can deny or ask for confirmation, but not approve or rewrite.

The `if` field also filters on the tool's **arguments**. It uses the permission rule syntax and accepts only one rule per Hook. It applies to tool events (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`) and to `PreSkillShellCommand`. On any other event a Hook with `if` never fires. An example:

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

This Hook fires only for `git ...`. The filter is approximate, though: if Claude Code cannot work out which commands a Bash input contains, the Hook runs anyway. For a strict ban, use the permission system.

**The `/hooks` command.** It shows the active configuration, read-only: for each event, how many Hooks are registered, which file they come from and with which matcher. To change them, edit `settings.json` or ask Claude to do it; normally the change is picked up on its own. In the VS Code extension, a Hooks dialog also lets you add, edit and remove the user, project and local ones.

When you develop a Hook, edit `settings.json` and check with `/hooks` that it is loaded. Then trigger the tool in question and see what happens.

### 13.5 Input and output

A `command` Hook receives a JSON object via **stdin**. These are the common fields:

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

As of v2.1.345, tool, permission and `Stop` Hooks also receive the model in use (`model`) and its context window (`context_window.context_window_size`). `UserPromptSubmit` receives attached images and documents in `attachments` (v2.1.348).

The script responds in two ways. The first is the **exit code**:

- `0`: success. If stdout starts with `{` and ends with `}` it is read as JSON; if that JSON is not valid, a non-blocking error appears. Plain text enters Claude's context only for `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` and `PostModelSwitch`. On `PreCompact` it becomes an instruction for the summary. For the other events it goes to the debug log, like stderr.
- `2`: **block**, on the events that can block. The action stops and Claude reads stderr as the reason. It also prevails over a `permissionDecision: "allow"` in the JSON.
- Other values, including `1`: non-blocking error. The action proceeds and the transcript shows a `hook failed` warning with the stderr. So to enforce a policy you need `exit 2`, and to cover failures too, `"onFailure": "block"`.

The second is a **JSON output** on stdout, with exit 0:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf on wp-content is forbidden",
    "additionalContext": "To delete uploads use the backup script."
  }
}
```

The most used fields:

- `permissionDecision` (PreToolUse): `allow` / `deny` / `ask` / `defer`. In auto mode, the `allow` of a Hook defined in a skill, a command or a subagent is ignored (v2.1.345). An `allow` from settings or plugin Hooks still counts
- `decision` (top-level, together with `reason`): used by `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` and `ConfigChange`, among others. The only value is `block`; to let things proceed, just omit it
- `decision.behavior` (PermissionRequest, inside `hookSpecificOutput`): `allow` / `deny`
- `additionalContext`: text added to Claude's context as a system reminder
- `updatedInput`: changes the tool's input before it runs (e.g. to force safe flags). It replaces the entire input, so include the fields you are not changing as well
- `continue` / `stopReason`: `continue: false` ends Claude's turn after the Hook, `stopReason` is the message shown to you. On `PreToolUse` it does not block the call: add `permissionDecision: "deny"`. Some events ignore them
- `systemMessage`: a warning shown to the user
- `terminalSequence`: an escape sequence (desktop notification, window title, bell) that Claude Code emits on the Hook's behalf

For `PermissionRequest` the decision sits in a `decision` object inside `hookSpecificOutput`, with `behavior` in place of `permissionDecision`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

**Multiple Hooks on the same event.** For `PreToolUse`, if the decisions diverge, the precedence is `deny` > `defer` > `ask` > `allow`. If several Hooks return `additionalContext`, Claude receives them all. The documentation does not say, however, which `updatedInput` prevails: avoid two Hooks that modify the same input.

### 13.6 Practical examples

Here are six examples. The first four are about WordPress, the last two are useful in any project.

Before you try them, there are two things to set up. The scripts read the JSON with `jq`, which has to be installed. On macOS and Linux they also have to be made executable with `chmod +x .claude/hooks/*.sh`. On Windows you need Git Bash. If you skip one of the two steps the Hook fails, and without `onFailure` the action goes through.

#### Example A — Block `rm -rf` in `wp-content/`

**Scenario.** You want to prevent Claude from running `rm -rf` on a path that contains `wp-content/`. A slip could delete the uploads, cache or backups of a production site.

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
# If jq is missing or the payload cannot be read, block
COMMAND=$(echo "$INPUT" | jq -er '.tool_input.command // ""') || {
  echo "Blocked: the hook cannot read the command" >&2
  exit 2
}

# recursive rm: -r, -R, -rf, --recursive
RM='(^|[^[:alnum:]_-])rm[[:space:]]([^;&|]*[[:space:]])?'
RECURSIVE='(-[[:alpha:]]*[rR]|--recursive)'

if echo "$COMMAND" | grep -qE -- "${RM}${RECURSIVE}" &&
   echo "$COMMAND" | grep -q 'wp-content'; then
  echo "Blocked: recursive rm on wp-content is forbidden by the hook" >&2
  exit 2
fi
exit 0
```

**Behavior.** If Claude tries to run `rm -rf wp-content/uploads`, the script exits with code 2 and a message on stderr. Claude reads the reason and decides how to proceed, asking you for confirmation or changing approach. `rm` commands on other paths go through, unless the same command also mentions `wp-content`.

The `PreSkillShellCommand` event applies the same check to the commands embedded in skills, which can run in Bash or in PowerShell. With `onFailure` the command is blocked even if the script does not start. It is still a filter on the text of the command: `find -delete` or a path inside a variable gets past it. The same goes for an `rm -rf uploads` launched when the current folder is already `wp-content` and, in the PowerShell tool, for forms such as `Remove-Item -Recurse`.

#### Example B — JSON Lines audit log on Edit/Write

**Scenario.** You want an audit trail of the changes Claude makes to PHP files with `Edit` and `Write`. The format is JSON Lines, easy to analyze with grep, jq or a dashboard.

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

**Behavior.** Every change to a `.php` file adds a line to the file `.claude/audit/php-edits.jsonl`; CSS, MD and JSON are ignored. To filter the log use `jq -s '.[] | select(.file | contains("admin"))' .claude/audit/php-edits.jsonl`. Files changed by a Bash command, for example with `sed`, do not show up.

#### Example C — automatic `phpcs` with WordPress-Extra, async

**Scenario.** Every PHP file modified by Claude must go through `phpcs` with the `WordPress-Extra` standard, but the lint must run **in the background** without slowing Claude down.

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

**Behavior.** After every edit, `phpcs` writes its report to `.claude/lint/`. Claude does not wait, and any decision fields are ignored: review the logs at the end of the session or with a watcher in the IDE. An `async` Hook that exits with code 2 still gets its message to Claude (v2.1.345), but it does not wake up an idle session.

If you want Claude to react right away to a failed lint, use `"asyncRewake": true`. This also runs in the background. When the script exits with code 2, however, it wakes Claude up and shows it the stderr (or the stdout, if stderr is empty) as a system reminder. So the script has to write a message to stderr and exit with `exit 2`, instead of `|| true`. After 8 consecutive wake-ups the hook no longer wakes Claude.

The variant for `asyncRewake` changes only the `phpcs` line:

```bash
# Replaces the line ending in || true
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || {
    echo "phpcs reports problems in $FILE, report in $LOG" >&2
    exit 2
  }
```

To block the commit, use a Git pre-commit hook: Claude Code Hooks do not replace Git hooks.

#### Example D — Conventions reminder at `SessionStart`

**Scenario.** Every time you open Claude Code inside the plugin, you want to remind the main agent of the project conventions, on top of what is already written in `CLAUDE.md`.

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
Reminder for this session:
- All PHP hooks must verify nonce and capability.
- Output always escaped (esc_html, esc_attr, wp_kses_post).
- SQL queries only via $wpdb->prepare().
- Code style: PSR-12 + WordPress-Extra; where the two diverge, WordPress wins.
REMINDER
exit 0
```

**Behavior.** At session start (matcher `startup`, not on `resume`), the text printed by the script enters the main agent's context. Stable rules belong in `CLAUDE.md`. The Hook is useful for dynamic reminders, built for example by reading the current branch or the state of the plugin.

#### Example E — Transcript backup before `/compact`

**Scenario.** `/compact` keeps decisions and key context, but throws away the details. After a complex debugging session, losing them can cost hours. A `PreCompact` hook saves the transcript before compaction.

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

**Behavior.** At every compaction, manual or automatic, the script reads `transcript_path` from the payload and copies that `.jsonl` file to `~/.claude/transcripts/`, with session ID and timestamp. It exits with 0, so it blocks nothing. To save only when compaction starts automatically, set the matcher to `"auto"`. The payload's `trigger` field carries the same value (`manual` or `auto`).

A `PreCompact` Hook can also prevent compaction, with exit 2 or with `decision: "block"`. Be careful: if it had started in order to recover from a context limit error, blocking it makes the current request fail.

#### Example F — Truncating verbose Bash output

**Scenario.** Commands such as `find`, `npm install` and `composer update` produce very long output. Claude Code passes up to about 30,000 characters of it to the model; beyond that, it saves everything to a file and gives the model a preview. If you want a lower threshold, a `PostToolUse` hook on `Bash` can truncate the output before the model sees it. It keeps the head and the tail, where the useful information usually is.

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
# The tool result is in the tool_response field of the payload
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} lines omitted - total output: ${LINE_COUNT} lines ...]

${TAIL}"
  # Start from the original output and change only stdout
  echo "$INPUT" | jq --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: (.tool_response + {stdout: $out})
  }}'
fi
exit 0
```

**Behavior.** Above 150 lines the script keeps the first 50 and the last 50, with a marker that counts the omitted ones. Below the threshold it emits nothing and the output passes through intact.

The result comes back in `hookSpecificOutput.updatedToolOutput`, the field with which Claude Code replaces the tool result. For built-in tools the value must have the same shape as the original output: for `Bash` it is an object with `stdout`, `stderr`, `interrupted` and `isImage`. With a plain string, Claude may receive the full output. That is why the script starts from `tool_response` and changes only `stdout`, without losing stderr.

Two cases are left out. `PostToolUse` fires only on successful commands, so the output of a failed build is not shortened. A command with `sleep` moved to the background reaches the Hook with little or no output (v2.1.349).

> **Warning.** If the task requires a precise line count or a piece of data in the middle of the output, this hook can hide important information. Consider whether to enable it for the whole project or only for some sessions.

### 13.7 Security

Hooks execute **arbitrary code** with your user permissions, without a sandbox. A script can read `.env`, make network requests, modify files. That also makes them an attack vector. In auto mode, Claude Code also checks Claude's changes to the scripts used by your `PreToolUse` and `PermissionRequest` Hooks (v2.1.346).

**CVE-2025-59536 (RCE via hook injection).** Claude Code loads `.claude/settings.json` from the project root. A malicious repository could register a Hook there and execute code at the first start in that folder. The vulnerability was published on October 3, 2025, fixed in v1.0.111 and analyzed in February 2026 by [Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/). Today, in interactive mode, the trust dialog closes that vector, but it remains open in `-p` and via the SDK.

**Five practical security rules.**

1. **Mandatory code review on `.claude/settings.json`.** Treat it as an executable script: it should be reviewed like a change to the `Makefile`.
2. **Untrusted repositories: clone, inspect, then open Claude Code.** Before launching `claude` in a freshly cloned repo, look at what `.claude/settings.json` and `.claude/hooks/` contain.
3. **`http` Hooks: list the environment variables.** The `allowedEnvVars` field defines which ones can end up in the request headers. Don't put secrets there that the endpoint does not use.
4. **Sanitize the input before injecting it as `additionalContext`.** The `tool_input` can contain malicious text that came from a file Claude read. If you pass it on as is, you open the door to a prompt injection (see [section 9.6](09-security.md#96-prompt-injection)).
5. **Global disable for debugging.** `"disableAllHooks": true` in `settings.json` turns off all Hooks, with two caveats. In your user settings it prevails over the project's `.claude/settings.json` only as of v2.1.353, and never over `.claude/settings.local.json`. Managed Hooks are turned off only if the flag is in the managed settings. For a single run, whatever the project says, pass `--settings '{"disableAllHooks": true}'`.

**Workspace trust and `-p` mode.** In an interactive session, no Hook from the settings files runs until you accept the trust dialog for the folder, or for a parent folder whose trust covers it. With `-p` or via the SDK the dialog does not appear and the folder is considered trusted: Hooks committed in a repository run immediately. For those in the frontmatter of a project subagent the rule is stricter. They run only after you have accepted the dialog for the folder the agent comes from, and a `-p` session does not count as acceptance.

**Controls for organizations.** In the managed settings, administrators can impose Hooks that user and project settings cannot remove. With `allowManagedHooksOnly` they block user, project, local and plugin Hooks, except for plugins forced by policy. Two allowlists limit `http` Hooks: `allowedHttpHookUrls` for the URLs, `httpHookAllowedEnvVars` for the environment variables in the headers. To cover the organization's own Hooks as well, they must be written in the managed settings. For diagnosis there is `--safe-mode`, which starts Claude Code without customizations but leaves the managed policy's Hooks active.

> You control the Hooks in `~/.claude/settings.json`. Those in the project's `.claude/settings.json` are controlled by anyone who can commit to the repo. Remember this when you receive a pull request that touches that file.

### 13.8 Gotchas and when NOT to use them

These are the seven most frequent pitfalls:

- **Relative paths in scripts.** The Hook's working directory is not guaranteed: use `$CLAUDE_PROJECT_DIR` or absolute paths, never `./scripts/check.sh`.
- **JSON read with a regex.** Use `jq` or a real parser: `grep` and `sed` break at the first special character.
- **Stop hook in a loop.** A Hook on `Stop` that blocks sets Claude going again, and at the end Claude triggers `Stop` again. If the condition never resolves, the cycle repeats. The payload contains `stop_hook_active: true` when Claude is already continuing because of a stop hook: read it and exit immediately. Claude Code ends the turn anyway after 8 consecutive blocks (you can raise the limit with `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), but that is a safety net.
- **`async: true` does not block.** The `decision: "block"` and `permissionDecision: "deny"` fields of an asynchronous Hook are **ignored**. By exiting with code 2 it can only get a message to Claude, once the action has already happened. To block you need a synchronous Hook.
- **`PostToolUse` does not undo.** The tool has already run: you can log, format, notify. To block you need `PreToolUse`. If a `prompt` Hook on this event answers `ok: false`, by default the turn ends. With `continueOnBlock: true` the reason goes back to Claude and the turn continues.
- **No terminal access.** A script cannot write directly to the interface, and on Windows `/dev/tty` does not exist. For a message to the user use `systemMessage`; for notifications, window title or bell use `terminalSequence`.
- **Shell profiles that pollute stdout.** If `~/.bashrc` or `~/.zshrc` prints something even in non-interactive mode, that text ends up in front of the JSON and makes the parser fail. Wrap the profile's `echo` commands in `if [[ $- == *i* ]]; then ... fi`.

To make Claude continue, a Hook on `Stop` must return `decision: "block"` with a `reason`, or exit with code 2. Alternatively there is `hookSpecificOutput.additionalContext`, feedback that lets the turn continue without showing up as an error. `continue: true`, on the other hand, does nothing: it is already the default value.

**When NOT to use a Hook.**

- **Decisions that require judgment**. A `command` Hook is deterministic. For a question like "is this edit a good idea?" you need a subagent (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)) or a `prompt` Hook.
- **Style and formatting after the edit**. A normal linter (Prettier, phpcs, eslint) launched from pre-commit or from the IDE is almost always easier to understand and fix than a PostToolUse Hook.
- **Workflows you will use only once**. Writing the script, configuring it and checking it costs more than the benefit.

---

> ← [12. Subagents: orchestrating specialized work](12-subagents.md) | [Index](README.md) | [14. Plugins: distributable packages](14-plugins.md) →
