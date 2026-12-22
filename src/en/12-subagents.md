# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP: integrating external services](11-mcp.md) | [Index](README.md) | [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) →

---

## 12. Subagents: orchestrating specialized work

**Subagents** are one of Claude Code's most powerful mechanisms, and also one of the least understood. They aren't "secondary agents" doing minor things: they are instances of Claude with **their own context, their own tools, their own prompt personality**, which the main session can invoke to delegate specialized work. An entire chapter is needed to frame them properly because they change the way you set up complex workflows.

### 12.1 What they are and why you need them

The most useful analogy is **browser tabs**. When you work on a complex task, the main agent is like a main tab that fills up with child tabs (files read, tool output, searches): the further it goes, the heavier the tab gets. Subagents are **separate tabs**: they have their own context, do their work, and when they finish they pass only the result to the main tab, not everything they read to get there.

In practice they solve three distinct problems:

1. **Saturated context**. A search that requires reading 50 files to find a pattern, done by the main agent, leaves 50 files in the context. Done by a subagent, it leaves only the final summary. See also [chapter 8](08-context.md#8-context-management) on context management.
2. **Specialization**. A generalist main agent can do a code review, but a subagent with a system prompt targeted at "code reviewer specialized in WordPress security" does it better, with stable criteria from one session to the next.
3. **Multiple delegation**. On a structured task such as *"review this PR for security, performance and style"* you can delegate the three angles of analysis to three different subagents and receive three independent summaries, instead of keeping everything in the same tab.

### 12.2 Subagent vs main agent: the concrete difference

Technically, a subagent differs from the main agent on four dimensions:

- **Separate context window**: it starts from zero and sees only the prompt the main session passes to it.
- **Tool restrictions**: you can limit the tools available to it (e.g. only `Read`, `Grep`, `Glob` for a read-only agent).
- **Dedicated system prompt**: it has its own instructional "personality", independent from that of the main session.
- **Model override**: it can run on a different model (e.g. Haiku for speed on massive tasks while the main session stays on Opus, today Claude Code's default model).

Normally the subagent is invoked by Claude through the `Agent` tool (renamed from `Task`; the `Task(...)` alias is still active for backward compatibility): you ask the main agent for a result, and the main agent decides whether to delegate to a subagent based on the latter's `description`. You still have two ways to override this choice: the `@` mention, which guarantees the use of a specific agent for a single task (see [section 12.6](#126-automatic-vs-explicit-invocation)), and the `claude --agent <name>` flag, which runs the entire session as that subagent, with its tools, its model and its system prompt in place of Claude Code's own; to make it the default for a project, just set `"agent": "<name>"` in `.claude/settings.json`, and the flag, if present, takes precedence over the setting.

### 12.3 Built-in subagents

Claude Code includes a few subagents available out of the box. The three relevant for daily use are:

- **Explore**: since v2.1.198 it inherits the main session's model, capped at Opus on the Anthropic API (it used to always run on Haiku), and it is read-only (`Glob`, `Read`, `Grep`, `Bash`). The main agent invokes it for codebase searches when a query requires reading many files. It accepts a depth level: `quick` (targeted lookup), `medium` (moderate exploration), `very thorough` (exhaustive search across multiple naming conventions).
- **Plan**: used in Plan Mode (see [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)). It inherits the session's model and is read-only: it exists because in Plan Mode searches too must stay within the non-destructive perimeter.
- **general-purpose**: the generalist agent for multi-step tasks when you don't have a specialized agent. It has access to all the tools available to subagents and uses the model set by `CLAUDE_CODE_SUBAGENT_MODEL`, if you have set it and nothing else assigns a model, otherwise the session's model (the full order is in [section 12.8](#who-decides-a-subagents-model)). It's the one the main agent invokes when you say *"delegate this to a subagent"* without specifying which one.

Explore and Plan, to stay fast and cheap, don't load the `CLAUDE.md` files or the git status snapshot; all the other subagents, built-in and custom, do load them.

There are also three built-in agents of more internal use: `claude`, a "catch-all" agent with all the tools available to subagents, which Claude uses when a task doesn't match a more specific agent and which is also the default agent for background sessions; `statusline-setup`, which runs on Sonnet and configures the status line when you launch `/statusline`; `claude-code-guide`, which runs on Haiku and answers questions about the CLI itself. I name them only for completeness.

### 12.4 Creating a custom subagent

You have two ways to create a subagent: **ask Claude**, or **write the file** by hand. The result is the same, because in both cases the subagent is a Markdown file.

**Asking Claude.** Describe in natural language the agent you need and where to save it (for example *"create in `~/.claude/agents/` a read-only subagent that reviews PHP code, on Sonnet"*): Claude writes the file with `name`, `description`, `tools`, `model` and a first draft of the system prompt, which you then refine by hand. Up to v2.1.197 the same thing was done with the interactive `/agents` wizard; since v2.1.198 the wizard no longer exists and the command merely reminds you of these two paths (the leftover entry in the command menu disappeared in v2.1.281). To see the subagents at work in the current session there is `/tasks`.

**Writing the file.** A subagent is a Markdown file with YAML frontmatter. The path determines the scope:

- **Project**: `.claude/agents/<name>.md`, committed in the repo and shared with the team.
- **User**: `~/.claude/agents/<name>.md`, personal, following you across all the projects on the machine.

A concrete example in the WordPress space, a subagent dedicated to the security audit of plugins:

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

You are a security auditor specialized in WordPress plugins.

For every PHP file you analyze, verify in this order:

1. **Nonce verification** on every handler that modifies state
   (form submit, AJAX action, REST endpoint).
2. **Capability check** (`current_user_can()`) before privileged
   actions.
3. **Input sanitization**: all `$_GET`, `$_POST`, `$_REQUEST`
   passed through `sanitize_text_field`, `sanitize_email`,
   `absint`, etc., according to the expected type.
4. **Output escaping**: every printed string must pass through
   `esc_html`, `esc_attr`, `esc_url`, `wp_kses_post` according
   to the context.
5. **SQL queries**: always use `$wpdb->prepare()` for queries with
   variables. Never direct concatenation.
6. **File operations**: validate paths, avoid path traversal.

Normative references:

- Plugin Security Handbook: https://developer.wordpress.org/plugins/security/
- WordPress Coding Standards: https://developer.wordpress.org/coding-standards/

Structured output for each file:

- File and line
- Severity: critical / high / medium / low
- Vulnerability identified
- Recommended fix with an example of corrected code

Do not modify code. Limit yourself to the report.
```

The tools are limited to `Read`, `Grep`, `Glob`: the agent **cannot** modify files, run shell commands or access the network. It is a read-only reviewer by design: exactly what you want from a security audit.

The frontmatter fields (official documentation as of October 30, 2026, CLI v2.1.311); only `name` and `description` are required, and a misspelled field is ignored without errors, so respect the camelCase:

| Field | Type | Function |
|---|---|---|
| `name` | string (required) | Unique ID, for example `code-reviewer`; it cannot start with `-` or contain `:` |
| `description` | string (required) | When the main agent should delegate to this subagent |
| `tools` | list | Allowlist of permitted tools (default: inherits all) |
| `disallowedTools` | list | Denylist of forbidden tools (applied before `tools`) |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` or full ID |
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | number | Maximum turns; after that the output comes back marked as partial |
| `skills` | list | Skills loaded in full into the context at startup |
| `mcpServers` | list | MCP servers for this agent, by name or with an inline definition |
| `hooks` | object | Hooks active only while the agent runs (see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) |
| `effort` | string | Effort level, from `low` to `max`; takes precedence over the session's |
| `background` | boolean | `true` keeps it in the background even if Claude asks for it in the foreground |
| `omitClaudeMd` | boolean | `true` doesn't load the user, project and local `CLAUDE.md` (v2.1.271) |
| `initialPrompt` | string | First turn sent automatically when the agent runs as a session (`--agent`) |
| `experimental` | object | Experimental options; `cacheTtl: 5m` or `1h` for the prompt cache (v2.1.248) |
| `color` | string | Display color in the session |
| `memory` | string | Auto Memory scope: `user`, `project`, `local`, or absent |
| `isolation` | string | Set to `worktree` to isolate the agent in a temporary git worktree |

Two clarifications about permissions. If you leave `permissionMode` empty, the subagent inherits the main session's mode; if the main session is in `bypassPermissions`, `acceptEdits` or auto mode, the subagent runs in that same mode and the value you wrote is ignored, whereas from `default`, `dontAsk` or `plan` your field applies, with one exception: a subagent that declares `bypassPermissions` stays in the session's mode. Moreover, for security reasons, subagents distributed via plugins (see [chapter 14](14-plugins.md#14-plugins-distributable-packages)) ignore `hooks`, `mcpServers` and `permissionMode`.

### 12.5 Precedence hierarchy

If a subagent with the same name exists at multiple levels, **the most specific one** wins. The order of precedence, from highest to lowest:

1. **Managed settings** (organizational configuration, rare in individual setups)
2. **`--agents` CLI flag** (subagents defined for the single session via a launch flag)
3. **The project's `.claude/agents/`**
4. **The user's `~/.claude/agents/`**
5. **Agents provided by installed plugins**

Within the project, Claude Code looks for `.claude/agents/` folders walking up from the current directory to the repository root: if two of these nested folders define the same `name`, since v2.1.178 the definition closest to the working directory wins: with `repo/.claude/agents/reviewer.md` and `repo/packages/api/.claude/agents/reviewer.md`, when working in `repo/packages/api` the second one applies. The `agents/` folders are also scanned in their subfolders, so you can organize the definitions in `agents/review/` or `agents/research/`; the identity, however, remains only that of the `name` field, so two files with the same `name` in the same `agents/` folder, subfolders included, produce unpredictable loading, which `/doctor` reports.

Practical convention: keep in `~/.claude/agents/` the **personal and generic** agents (e.g. `code-reviewer-style`, `commit-message-writer`), and in the repo's `.claude/agents/` the agents **specific to that project**, shared with the team via Git. Plugin agents use the `<plugin>:<agent-name>` namespace so they don't collide; in plugins, unlike the user and project scopes, the subfolder also becomes part of the name, so the file `agents/review/security.md` of the plugin `my-plugin` becomes `my-plugin:review:security`.

### 12.6 Automatic vs explicit invocation

There are two ways to activate a subagent.

**Automatic.** The main agent reads the `description` of all available subagents and decides whether to delegate based on the match with the current task. That's why the `description` is the most important field in the frontmatter: write it with the **concrete triggers** of the workflow in mind, not as a marketing paragraph.

```yaml
# Bad (vague, doesn't trigger well)
description: Agent for WordPress security.

# Good (specific, indicates real triggers)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explicit.** When you want to force the use of a specific agent, you mention it with `@`:

```
@agent-wp-security-auditor analyze the latest changes to the
plugin in wp-content/plugins/access-control/
```

Typing `@` opens a typeahead picker that shows you the available agents; choosing one from the picker inserts the mention in the form `@"wp-security-auditor (agent)"`, while the form `@agent-<name>` can be typed by hand and is resolved on submit. For agents provided by plugins the syntax is `@agent-<plugin>:<name>`. The mention decides which subagent starts, not its prompt: the message still goes to Claude, which writes the task for the subagent based on what you asked.

If instead you want the entire session to work as a given agent, launch `claude --agent wp-security-auditor` or set the `agent` setting (see [section 12.2](#122-subagent-vs-main-agent-the-concrete-difference)).

### 12.7 Parallelism: multi-delegation patterns

A note of honesty on this point, because "parallel agents" get sold around rather lightly.

Subagents in Claude Code can run in two modes. In **foreground** the main agent launches one, waits for the result and launches another, with permission prompts reaching you as usual; in **background**, which today is the default mode, several subagents run concurrently while you keep working, and it is the mechanism the official documentation describes for the parallel research pattern (several independent subagents launched simultaneously on different areas of the codebase) and the one that powers built-in features such as `/simplify`, with four review agents in parallel, and `/batch`, with one background subagent per unit of work.

On the permissions front, since v2.1.186, when a background subagent reaches a call that requires authorization, Claude Code brings the request into the main session indicating which subagent is making it: you can approve, or press `Esc` to deny that single call without stopping the subagent. Keep in mind that an answer valid beyond the single call, such as a permission granted for the rest of the session, applies to the entire session, main conversation included.

That said, the advantage that really matters remains **context isolation**: whether they run in series or concurrently, each subagent works in its own tab and only the summary reaches the main agent.

"Parallel deep review" pattern:

```
You: "Review this PR from three angles: security, performance,
     style. Delegate each angle to a dedicated subagent and
     summarize the three reports at the end."

Claude:
  → Agent(wp-security-auditor)    [security analysis]    ← 60s
    Result: 3 security issues in 2 files

  → Agent(performance-reviewer)   [performance analysis] ← 45s
    Result: 2 N+1 queries, 1 missing cache

  → Agent(style-reviewer)         [style analysis]       ← 30s
    Result: 5 PSR-12 violations, 2 obsolete comments

  Unified summary for the PR.
  Total time: ≈60 s in background, instead of 135 s in series.
```

The real advantage is that **the main agent didn't bloat** by reading the files: each subagent did it in its own tab and only the final aggregation remains in the main one; if the three agents run in the background, the total time approaches that of the slowest of the three, instead of the sum.

#### Nested subagents and concurrency limits

A subagent can in turn delegate to subagents of its own, and so a single request can turn into a tree of agents, each of which consumes tokens on its own account. The default behavior has changed several times within a few versions: the five-level limit arrives with v2.1.172, v2.1.181 extends it to foreground subagents, v2.1.217 disabled it by default and v2.1.219 re-enabled it with a cap of **three levels** below the main conversation. Once the limit is reached, the subagent no longer receives the `Agent` tool and does the delegated work itself, returning a single summary. Today the deterministic controls are two environment variables, both available since v2.1.217:

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** sets how many levels of subagents are allowed below the main conversation: the default is `3`, and with `1` you disable nesting.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** sets how many subagents can run at the same time: the default is 20, and beyond that threshold the request to launch another one fails with `Concurrent subagent limit reached` until one of them finishes. The limit doesn't apply to sessions with `ultracode` active (see [section 15.11](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows)).

There is no cap, instead, on the total number of subagents launched in a session: the limit of 200 was removed in v2.1.224. Both variables are set in the `env` block of `settings.json`; this configuration, for example, turns off nesting and limits parallel subagents to five:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

If you build your own agents with the Agent SDK, the two variables (passed through the `env` option) are joined by a spending cap for the whole query, `max_budget_usd` in Python and `maxBudgetUsd` in TypeScript: once the threshold is reached, the SDK refuses new subagents, stops the background ones still active and closes the query with the result `error_max_budget_usd`.

**If you need agents that talk to each other**, there is the **Agent Teams** feature: multiple independent instances of Claude Code running concurrently in separate sessions, coordinated via a shared task list and a message mailbox (teammates write to each other directly, not only to the lead as with subagents), suited to prolonged parallelism that exceeds the context window of a single session. It requires the env `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (or the equivalent in `settings.json`); the feature has existed since v2.1.32, but the behavior described here is the one since v2.1.178.

Since v2.1.178 there is no longer a team creation step: the `TeamCreate` and `TeamDelete` tools have been removed. In practice:

- with the variable active every session has a single **implicit team**, to which Claude adds a teammate every time it calls the `Agent` tool with a `name` parameter (except for forks and calls that pass `isolation`);
- the rather unintuitive consequence is that even an ordinary subagent that Claude gives a name to (something it does on its own initiative, so it can call it back later) starts as a teammate, without asking you for confirmation; if you want to go back to classic subagents, set the variable to `0`;
- teammates are born only in interactive sessions: with `-p` and in the Agent SDK a named subagent remains a subagent;
- to define reusable roles no dedicated configuration is needed: by asking Claude to create a teammate *"using the security-reviewer agent type"*, Claude Code applies to the teammate the tools, model and instructions of that subagent definition;
- the display mode is chosen with the `teammateMode` setting in `~/.claude/settings.json`: the default is `"in-process"`, that is, all teammates in the main terminal, while `"auto"`, `"tmux"` and `"iterm2"` enable side-by-side panes.

> **⚠️ Experimental feature, to be handled with care.** Anthropic declares Agent Teams *experimental and disabled by default* on the [official page](https://code.claude.com/docs/en/agent-teams). Relevant known limitations:
>
> - `/resume` and `/rewind` don't restore in-process teammates: after a resume you may have to regenerate the team
> - task state can "lag behind": a task not marked as completed blocks the tasks that depend on it
> - shutdown is slow (teammates finish their current turn before exiting)
> - **only one team per session**, no nested teams, lead not reassignable
> - subagents launched by an in-process teammate run only in the foreground
> - permissions can be set only at spawn (later changes teammate by teammate)
> - **split-pane requires tmux or iTerm2**: it doesn't work in the VS Code terminal, in Windows Terminal or in Ghostty
>
> For most workflows the standard multiple delegation to subagents (described above) is enough. Reach for Agent Teams when you really need teammates that talk to each other: parallel code reviews from different perspectives, debugging with competing hypotheses, cross-layer refactors where each teammate owns a different layer.

If you decide to use them, the dedicated hook events `TeammateIdle`, `TaskCreated` and `TaskCompleted` (see [section 13.3, Lifecycle events](13-hooks.md#133-lifecycle-events)) let you apply the quality gates that the Anthropic documentation suggests to discipline teammate behavior: block malformed tasks at creation, reject "completed" if the tests fail, restart an idle teammate when it still has pending work.

### 12.8 Cost optimization via model routing

The frontmatter's `model` field enables one of Claude Code's most underestimated patterns: **routing simple tasks to Haiku** instead of the main session's model, which since v2.1.280 is Opus on all paid plans (on the Anthropic API the aliases today point to Opus 5.5, Sonnet 5.5 and Haiku 5.5; the full history is in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline)). Haiku costs a fraction of Opus and Sonnet (input/output) and on well-defined tasks, such as pattern matching across many files, classification and structured extraction, the quality is more than adequate.

Typical case: you need to audit 50 PHP files to find which ones use `$wpdb->query()` with concatenation instead of `$wpdb->prepare()`. It's a pattern recognition task, not architectural reasoning.

```yaml
---
name: wp-sql-injection-scanner
description: |
  Use this agent to scan PHP files for direct concatenation in
  $wpdb queries (potential SQL injection). Triggers on: requests
  to audit SQL safety, mentions of $wpdb, manual SQL hardening.
tools: Read, Grep, Glob
model: haiku    # Haiku is more than enough, and costs far less
---

You are a SQL injection scanner for WordPress.

Look for all files that call $wpdb->query(),
$wpdb->get_results(), $wpdb->get_var(), $wpdb->get_row()
with SQL strings that concatenate variables (`.` or interpolation).

For each occurrence:
- File and line
- Snippet of the offending query
- Corrected version using $wpdb->prepare()

Ignore cases where the query is 100% static (no variables).
```

The main agent (Opus, with the default settings) coordinates and produces the final report; the subagent (Haiku) does the massive scanning work. The token bill drops noticeably, and the gap is wider today that the main agent runs on Opus by default, which costs much more than Haiku. The same principle applies to extractions, summaries and classifications; see also the logic of [`opusplan` in chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write) for another application of the "right model for the right job" pattern.

#### Who decides a subagent's model

The frontmatter's `model` field isn't the only lever. When it launches a subagent, Claude Code chooses the model in this order:

1. the `model` parameter that Claude passes to the single invocation;
2. the `model` field in the subagent's frontmatter, where `inherit` means "the main conversation's model";
3. the `CLAUDE_CODE_SUBAGENT_MODEL` environment variable, if set with a model alias or ID;
4. the main conversation's model.

`CLAUDE_CODE_SUBAGENT_MODEL` also applies to Agent Teams teammates and to workflow agents, but since v2.1.251 it is precisely a **default** and no longer an override: frontmatter and per-invocation choice take precedence. If you really want a single model for all subagents, add `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257 or later); set on its own, this variable makes all subagents run on the main conversation's model.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

For the opposite effect, that is, preventing a subagent from starting on Opus when the main agent would request it, there is the permission syntax on tool parameters introduced in v2.1.178: the rule `Agent(model:opus)` in the `deny` list of the permissions blocks calls to the `Agent` tool whose `model` parameter is `opus`. The rule acts on the tool's input, that is, precisely on the per-invocation choice which in the order seen above takes precedence over everything else; the model of a custom subagent, instead, is governed directly in its frontmatter. With the same family of rules, `Agent(agent-name)` in `deny` disables a single subagent (built-in ones too, for example `Agent(Explore)`) and `Agent` without parentheses takes away Claude's ability to delegate.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 When NOT to use them

Subagents aren't always the right choice:

- **Short tasks**. If the task requires reading 2-3 files, the main agent does it directly in less time. The setup overhead (describing the task to the subagent, waiting, parsing the result) outweighs the benefit.
- **When the summary loses information**. If you need the main agent to see **the content** of certain files, and not just a summary, delegation cripples you. The subagent gives you back its synthesis, not the raw data.
- **Iterative work**. If you're doing an incremental refactor that requires continuous back-and-forth (edit, test, edit again), a subagent doesn't help: the main agent is already the right tool, simply with a periodic `/compact` to keep the context from bloating.
- **High-risk tasks where you want direct control**. In destructive operations (delete, force push, DB migrations) the subagent's interpretation errors are costly: keep them on the main agent in Plan Mode.

When in doubt, start with the main agent: if you realize you've read 30 files just to produce 200 tokens of output, that was a job for a subagent.

#### Opus 5 and the tendency to delegate

With Opus 5 this section becomes less theoretical. Anthropic's official prompting guide for Opus 5 warns that the model delegates to subagents more readily than its predecessors: delegation pays off on substantial, genuinely independent streams of work, but on small tasks it multiplies costs and time. Claude Code adds its own instruction that curbs delegation on Opus 5, but only when it uses its own system prompt, that is, the `claude_code` preset; if you work with the Agent SDK and a custom system prompt (or none), that instruction is missing and it's up to you to write it. The guide proposes this example:

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

An instruction like this steers the model but doesn't bind it. For a limit that holds regardless, the same guide points to the deterministic controls seen in [section 12.7](#127-parallelism-multi-delegation-patterns): `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` and, in the Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills and Hooks compared

Among Claude Code's extension mechanisms there are **three** that are easy to confuse (the fourth, MCP, is in [chapter 11](11-mcp.md#11-mcp-integrating-external-services)). It's worth pinning them down together because they do different things and are often combined.

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|---|---|---|
| What it is | Specialized agent with a separate context | Reusable playbook inserted into the main context | Script that intercepts lifecycle events |
| Who writes it | You (`.md` file with YAML frontmatter) | You (`SKILL.md` file with YAML frontmatter) | You (shell command, HTTP endpoint, MCP tool, prompt or agent) |
| How it activates | Delegation by the main agent or explicit `@agent-name` | Automatic match on the `description` or `/skill-name` | Automatically on an event |
| Context scope | Separate context window | Inline in the main context | Side effect; can inject context with `additionalContext` |
| Output | Summary to the main agent | Content integrated into the conversation | Decision (`allow/deny/ask` on `PreToolUse`) or action |
| Where they live | `.claude/agents/`, `~/.claude/agents/`, plugins | `.claude/skills/`, `~/.claude/skills/`, plugins | `settings.json` files (managed too), plugins, skill and subagent frontmatter |
| Typical use case | Isolated research, specialized review, massive tasks | Project conventions, recurring playbooks, domain knowledge | Command validation, auditing, blocking risky operations |

In one line: **a Skill enriches the main agent, a Subagent replaces it for the delegated task, a Hook does something around the main agent without being part of it**.

The three mechanisms are often **combined**: a Skill can instruct the main agent to delegate a certain task to a specific Subagent, and that Subagent can have a Hook that validates its tool calls before they are executed.

For the complete treatment of Hooks (events, types, examples, security) see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle).

---

> ← [11. MCP: integrating external services](11-mcp.md) | [Index](README.md) | [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) →
