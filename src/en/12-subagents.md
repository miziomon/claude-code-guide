# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP: integrating external services](11-mcp.md) | [Index](README.md) | [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) →

---

## 12. Subagents: orchestrating specialized work

A **subagent** is a Claude instance with its own context, tools and system prompt. The main session calls it to delegate a specific piece of work. Here you'll find how to create one, how to invoke it, what it costs and when to do without.

### 12.1 What they are and why you need them

Think of **browser tabs**. The main agent is the main tab: the more files it reads and the more output it receives, the heavier it gets. Subagents are separate tabs. They work on their own and, at the end, pass only the result to the main tab.

They solve three problems:

1. **Saturated context**. If the main agent reads 50 files to find a pattern, those 50 files stay in the context. If a subagent reads them, only the summary stays. See also [chapter 8](08-context.md#8-context-management).
2. **Specialization**. A generalist main agent can do a code review. A subagent with a system prompt for a "code reviewer specialized in WordPress security" does it better, with stable criteria from one session to the next.
3. **Multiple delegation**. For a task such as *"review this PR for security, performance and style"* you can use three subagents and receive three independent summaries.

### 12.2 Subagent vs main agent: the concrete difference

A subagent differs from the main agent in four ways:

- **Separate context window**: it starts from zero and sees the prompt the main session passes to it.
- **Limited tools**: you can choose which ones to give it (e.g. only `Read`, `Grep`, `Glob` for a read-only agent).
- **Dedicated system prompt**: it has its own instructions, independent of those of the main session.
- **Different model**: it can run on another model (e.g. Haiku for bulk tasks while the main session stays on Opus).

Normally it is Claude that invokes the subagent, with the `Agent` tool (it used to be called `Task`, and the `Task(...)` alias still works). You ask for a result, and the main agent decides whether to delegate based on the subagent's `description`. You can override this choice in two ways:

- with the `@` mention, which asks for a specific agent for a single task (see [section 12.6](#126-automatic-vs-explicit-invocation));
- with `claude --agent <name>`, which runs the entire session as that subagent, with its tools, its model and its system prompt. To make it the default for a project, set `"agent": "<name>"` in `.claude/settings.json`; the flag takes precedence over the setting.

### 12.3 Built-in subagents

Claude Code already has some subagents ready to use. There are three you will meet every day:

- **Explore** searches the codebase when many files need to be read. It inherits the main session's model; if the session is on Fable, with a subscription or with the Anthropic API, it drops to Opus. It does not have `Edit`, `Write` or `NotebookEdit`, but it does have `Bash`: a shell command can still change files. It accepts three levels of depth: `quick` (targeted lookup), `medium` (moderate exploration) and `very thorough` (exhaustive search).
- **Plan** designs an implementation plan in Plan Mode (see [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)). It inherits the session's model and has the same tools as Explore. It is Claude that decides whether to use Explore and Plan.
- **general-purpose** is the generalist agent for multi-step tasks. It has all the tools available to subagents. It uses the model set in `CLAUDE_CODE_SUBAGENT_MODEL`, if you have set it and nothing else assigns one, otherwise the session's model (the full order is in [section 12.8](#who-decides-a-subagents-model)). It is the one that starts when you say *"delegate this to a subagent"* without specifying which one.

To stay fast and cheap, Explore and Plan do not load the `CLAUDE.md` files or the git status. The others do.

There are also four agents for more internal use:

- `claude` has all the tools available to subagents and is used when no more specific agent fits. It is also the default agent for background sessions.
- `statusline-setup` runs on Sonnet and configures the status line when you launch `/statusline`.
- `claude-code-guide` runs on Haiku and answers questions about the CLI.
- `web-fetch` reads web pages, normally on Haiku.

### 12.4 Creating a custom subagent

You can **ask Claude** or **write the file** by hand. The result is the same: a Markdown file.

**Asking Claude.** Describe the agent you need and where to save it, for example *"create in `~/.claude/agents/` a read-only subagent that reviews PHP code, on Sonnet"*. Claude writes the file with `name`, `description`, `tools`, `model` and a draft of the system prompt, which you then refine.

To see the subagents at work there is `/tasks`, which also shows the model of each one. Finished ones stay under "Earlier in this session": you can reopen their transcript and send another message (v2.1.319).

**Writing the file.** A subagent is a Markdown file with YAML frontmatter. The folder determines its scope:

- **Project**: `.claude/agents/<name>.md`, committed in the repo and shared with the team.
- **User**: `~/.claude/agents/<name>.md`, personal, valid in all the projects on the machine.

Here is a subagent for the security audit of WordPress plugins:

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

With only `Read`, `Grep` and `Glob`, the agent **cannot** modify files, run shell commands or access the network. For a security audit, that is what you want.

The tables list the frontmatter fields (official documentation as of December 22, 2026, CLI v2.1.355). Only `name` and `description` are required. A misspelled field is ignored without errors, so get the camelCase right.

**Identity, model and tools**

| Field | Type | Function |
|-----------|-------|------------------------|
| `name` | string | Unique ID, for example `code-reviewer`; it cannot start with `-` or contain `:` |
| `description` | string | When to delegate to this subagent |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` or full ID |
| `effort` | string | Effort level, from `low` to `max`; takes precedence over the session's (see [section 12.8](#128-cost-optimization-via-model-routing)) |
| `tools` | list | Allowlist of permitted tools (default: inherits all) |
| `disallowedTools` | list | Denylist of forbidden tools (applied before `tools`) |
| `mcpServers` | list | MCP servers, by name or with an inline definition |

**Context and memory**

| Field | Type | Function |
|-----------|-------|------------------------|
| `skills` | list | Skills loaded in full into the context at startup |
| `memory` | string | Auto Memory scope: `user`, `project`, `local`, or absent |
| `omitClaudeMd` | boolean | `true` does not load the user, project and local `CLAUDE.md` files (v2.1.271) |
| `autoCompactWindow` | number | The subagent's auto-compact window, from `100000` tokens up; it can only lower the session's (v2.1.296) |
| `experimental` | object | Experimental options; `cacheTtl: 5m` or `1h` for the prompt cache (v2.1.248) |

**Permissions and execution**

| Field | Type | Function |
|-----------|-------|------------------------|
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | number | Maximum turns; after that the output comes back marked as partial |
| `background` | boolean | `true` keeps it in the background even if Claude asks for it in the foreground |
| `isolation` | string | Set to `worktree` to isolate the agent in a temporary git worktree |
| `initialPrompt` | string | First turn sent automatically when the agent runs as a session (`--agent`) |
| `hooks` | object | Hooks active only while the agent runs (see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) |
| `color` | string | Display color in the session |

Two clarifications about permissions. If you leave `permissionMode` empty, the subagent inherits the main session's mode. If you fill it in, the session's mode matters:

- in `bypassPermissions`, `acceptEdits` or auto mode, the subagent runs in that same mode and your value is ignored;
- in `plan`, the subagent stays in Plan Mode;
- in `default` or `dontAsk`, your field applies, except for `bypassPermissions`: in that case the subagent keeps the session's mode.

For security, subagents distributed with a plugin (see [chapter 14](14-plugins.md#14-plugins-distributable-packages)) ignore `hooks`, `mcpServers` and `permissionMode`.

### 12.5 Precedence hierarchy

If the same name exists at several levels, this is the order of precedence, from highest to lowest:

1. **Managed settings** (the organization's configuration)
2. **`--agents` flag** (subagents defined at launch for a single session)
3. **The project's `.claude/agents/`**
4. **The user's `~/.claude/agents/`**
5. **Agents provided by installed plugins**

Within the project, Claude Code looks for `.claude/agents/` folders walking up from the current directory to the repository root. If two nested folders define the same `name`, the one closest to the working directory wins. With `repo/.claude/agents/reviewer.md` and `repo/packages/api/.claude/agents/reviewer.md`, when you work in `repo/packages/api` the second one applies.

You can sort the definitions into subfolders such as `agents/review/` or `agents/research/`. The identity remains that of the `name` field. If two files in the same `agents/` folder, subfolders included, have the same `name`, only one of them is loaded; `/doctor` reports the duplicate.

A practical convention: personal, generic agents in `~/.claude/agents/` (e.g. `code-reviewer-style`, `commit-message-writer`), project-specific ones in `.claude/agents/`, shared via Git.

Plugin agents use the `<plugin>:<agent-name>` namespace, so they don't collide. Here the subfolder becomes part of the name too: the file `agents/review/security.md` of the plugin `my-plugin` becomes `my-plugin:review:security`.

### 12.6 Automatic vs explicit invocation

A subagent starts in two ways.

**Automatic.** The main agent reads the `description` of the available subagents and delegates if the task matches. It is the most important field in the frontmatter: write the **concrete triggers** of your workflow in it.

```yaml
# Bad (vague, doesn't trigger well)
description: Agent for WordPress security.

# Good (specific, indicates real triggers)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explicit.** To use a specific agent, mention it with `@`:

```
@agent-wp-security-auditor analyze the latest changes to the
plugin in wp-content/plugins/access-control/
```

Typing `@` opens a list of the available agents. If you choose one, the mention takes the form `@"wp-security-auditor (agent)"`. The form `@agent-<name>` is typed by hand and resolved on submit. For plugin agents the syntax is `@agent-<plugin>:<name>`.

The mention decides which subagent starts, not its prompt. The message goes to Claude, which writes the task for the subagent based on your request.

If you want the entire session to work as a given agent, launch `claude --agent wp-security-auditor` or set the `agent` setting (see [section 12.2](#122-subagent-vs-main-agent-the-concrete-difference)).

### 12.7 Parallelism: multi-delegation patterns

Subagents run in two modes. In the **foreground**, the main agent waits for the result before moving on. In the **background**, the default mode, several subagents work at once while you carry on.

It is the right mechanism for parallel research, with several subagents on different areas of the codebase. It is also used by `/simplify`, with four review agents in parallel, and `/batch`, with one subagent per unit of work. In interactive sessions, to make Claude wait you have to set `CLAUDE_CODE_FORK_SUBAGENT` to `0` in the `env` block of `settings.json` and ask it to.

When a background subagent needs a permission, the request appears in the main session with the subagent's name. You can approve it, or press `Esc` to deny that call without stopping the subagent. Be careful: an answer that applies for the rest of the session also applies to the main conversation.

An example with three reviewers:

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

The main advantage is **context isolation**. Each subagent reads the files in its own tab, and only the three reports reach the main agent. In the background you also gain time: the total gets close to that of the slowest of the three.

**The developer and reviewer loop.** Subagents are also useful in sequence: one writes, another checks. The reviewer did not see the code being written, so it judges it without knowing the author's intentions. For a substantial phase of work, such as a new module of a plugin, ask Claude to proceed like this:

1. The main agent, or a developer subagent, completes the phase.
2. A read-only reviewer subagent, for example `wp-security-auditor`, checks the result and returns a list of problems. It fixes nothing.
3. Whoever wrote the code fixes the problems, then the reviewer checks again.
4. After three rounds the loop stops. If problems are still open, Claude lists them and you decide.

Write the cap on rounds into your request. Use this pattern for work done in phases. On a small change the check costs more than it gives back (see [section 12.9](#129-when-not-to-use-them)).

#### Nested subagents and concurrency limits

A subagent can delegate to subagents of its own. A single request can thus become a tree of agents, and each one consumes tokens. The default is a cap of **three levels** below the main conversation (v2.1.219). Once at the limit, the subagent no longer receives the `Agent` tool and does the work itself.

Two environment variables set the limits:

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** sets how many levels are allowed: the default is `3`, and with `1` you disable nesting.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** sets how many subagents can run at the same time: the default is 64, or 32 on machines with 4 GB of memory or less (v2.1.349). Beyond the threshold you see `Concurrent subagent limit reached`, and Claude starts the others as the first ones finish.

The second limit does not apply to sessions with `ultracode` active (see [section 15.11](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows)), to workflow agents or to teammates. With 64 subagents in parallel, a generic request can cost a lot: if you pay by usage, lower it. This configuration turns off nesting and limits parallel subagents to five:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

With the Agent SDK you pass the two variables in the `env` option and can add a spending cap: `max_budget_usd` in Python, `maxBudgetUsd` in TypeScript. Once the threshold is reached, the SDK refuses new subagents, stops the background ones and closes the query with the result `error_max_budget_usd`.

**Agent Teams** is for when agents need to talk to each other. Several Claude Code instances work together, with a shared task list and a mailbox. Teammates write to each other directly, while a subagent reports to the main agent. To enable it, set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in the environment or in `settings.json`. In practice:

- every session has a single implicit team. Claude adds a teammate every time it calls the `Agent` tool with a `name` parameter (except for forks and calls that pass `isolation`);
- so even an ordinary subagent that Claude gives a name to starts as a teammate, without asking you for confirmation. To go back to classic subagents, set the variable to `0`;
- teammates are created only in interactive sessions: with `-p` and in the Agent SDK, a named subagent remains a subagent;
- for a reusable role, ask for a teammate *"using the security-reviewer agent type"*: it receives the tools, model and instructions of that subagent definition;
- the `teammateMode` setting in `~/.claude/settings.json` decides how you see them. The default is `"in-process"`, all in the main terminal; `"auto"`, `"tmux"` and `"iterm2"` enable side-by-side panes.

> **⚠️ Experimental feature, to be handled with care.** Anthropic describes Agent Teams as experimental and disabled by default on the [official page](https://code.claude.com/docs/en/agent-teams). The main limitations:
>
> - if you close and resume the session, in-process teammates do not restart: ask the lead to create new ones
> - a finished task may not show as completed, and it blocks the ones that depend on it
> - shutdown is slow: teammates finish the request in progress first
> - there is **only one team per session**, no nested teams, and the lead cannot be changed
> - subagents launched by an in-process teammate run only in the foreground
> - every teammate starts with the lead's permission mode: you cannot choose a different one at launch
> - side-by-side panes require tmux or iTerm2; on Windows, tmux inside WSL
>
> Delegating to several subagents is usually enough. Use Agent Teams for code reviews from different perspectives, debugging with competing hypotheses or refactors where each teammate has its own layer.

If you decide to use them, the hook events `TeammateIdle`, `TaskCreated` and `TaskCompleted` (see [section 13.3, Lifecycle events](13-hooks.md#133-lifecycle-events)) give you automatic checks. You can block a malformed task, reject "completed" if the tests fail, or put back to work a teammate that stopped too early.

### 12.8 Cost optimization via model routing

With the `model` field you can **send simple tasks to Haiku** instead of the main session's model. On paid plans that is Opus by default. On the Anthropic API the aliases today point to Opus 5.6, Sonnet 5.6 and Haiku 5.5; prices and history are in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline). Haiku costs a fraction of the other two. For pattern matching across many files, classification and structured extraction, the quality is good enough.

A typical case: you need to find out which of 50 PHP files use `$wpdb->query()` with concatenation instead of `$wpdb->prepare()`. It is pattern recognition, not architectural reasoning.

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

The main agent on Opus coordinates and writes the final report, the subagent on Haiku does the scan. For subagents of medium difficulty, such as carrying out a plan already written, the middle ground is `model: sonnet`. The same logic drives [`opusplan` in chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write).

Effort affects the bill too. A subagent that runs on the session's model uses the session's effort. On a different model it uses the level you have saved for that model, or its default (v2.1.317). To pin it, write the `effort` field in the frontmatter. `CLAUDE_CODE_SUBAGENT_EFFORT` gives a default to all subagents that do not specify it (v2.1.316).

#### Who decides a subagent's model

When it launches a subagent, Claude Code chooses the model in this order:

1. the `model` parameter that Claude passes to the single invocation;
2. the `model` field in the frontmatter, where `inherit` means "the main conversation's model";
3. the `CLAUDE_CODE_SUBAGENT_MODEL` environment variable, if set with a model alias or ID;
4. the main conversation's model, or that of the subagent that launched it if it is nested.

`CLAUDE_CODE_SUBAGENT_MODEL` also applies to teammates and workflow agents, but it is a **default**. The frontmatter and the per-invocation choice take precedence, and on its own it does not change the model of Explore and Plan. If you want a single model for all subagents, add `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257). Set on its own, this second variable makes subagents run on the main conversation's model.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

For the opposite effect, that is, to prevent a subagent from starting on Opus, put the rule `Agent(model:opus)` in the `deny` list of the permissions. It blocks calls to the `Agent` tool whose `model` parameter is `opus`; if Claude does not pass the parameter, the rule does not trigger. You govern the model of a custom subagent in its frontmatter.

In the same list, `Agent(agent-name)` disables a single subagent, built-in ones included (for example `Agent(Explore)`). `Agent` without parentheses takes away Claude's ability to delegate.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 When NOT to use them

Subagents aren't always the right choice:

- **Short tasks**. If 2-3 files are enough, the main agent is faster. Describing the task, waiting and reading the result costs more than the work.
- **When the summary loses information**. If the main agent has to see the content of the files, delegation hurts you: it receives a summary, not the data.
- **Iterative work**. In a refactor you correct course at every step: edit, test, edit again. The right tool is the main agent, with a `/compact` every now and then.
- **High-risk tasks**. In destructive operations (delete, force push, DB migrations) a wrong interpretation is expensive: keep them on the main agent, in Plan Mode.

When in doubt, start with the main agent. If you realize you have read 30 files to produce 200 tokens of output, that was a job for a subagent.

#### Opus 5 and the tendency to delegate

The official prompting guide for Opus 5 warns that the model delegates more readily than its predecessors. Delegation pays off on substantial, independent streams of work, but on small tasks it multiplies cost and time. Fable 5.2 also delegates readily in coding products that invite it to, and subagents can weigh heavily on the cost of a session.

On Opus 5, Claude Code adds an instruction that curbs delegation, but only with its own system prompt, that is, the `claude_code` preset. If you use the Agent SDK with a custom system prompt, or without one, you have to write it yourself. The guide proposes this example:

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

The phrase "do not use subagents to verify" is about the checks the model launches on its own work, on its own initiative. The reviewer you set up for an entire phase ([section 12.7](#127-parallelism-multi-delegation-patterns)) is a different case. The same guide says that Opus 5 handles author and verifier pairs well.

An instruction steers the model but does not bind it. For a limit that holds regardless, use the controls from section 12.7: `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` and, in the Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills and Hooks compared

These three extension mechanisms are easy to confuse (the fourth, MCP, is in [chapter 11](11-mcp.md#11-mcp-integrating-external-services)).

**What they are**

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| What it is | Specialized agent with a separate context | Reusable playbook in the main context | Script that intercepts lifecycle events |
| How you write it | `.md` file with YAML frontmatter | `SKILL.md` file with YAML frontmatter | Shell command, HTTP endpoint, MCP tool, prompt or agent |
| Where they live | `.claude/agents/`, `~/.claude/agents/`, plugins | `.claude/skills/`, `~/.claude/skills/`, plugins | `settings.json` (managed too), plugins, skill and subagent frontmatter |
| Typical use case | Isolated research, specialized review, bulk tasks | Project conventions, recurring playbooks, domain knowledge | Command validation, auditing, blocking risky operations |

**How they work**

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| How it activates | Delegation by the main agent or explicit `@agent-name` | Automatic match on the `description` or `/skill-name` | Automatically on an event |
| Context scope | Separate context window | Inline in the main context | Side effect; can inject context with `additionalContext` |
| Output | Summary to the main agent | Content integrated into the conversation | Decision (`allow/deny/ask` on `PreToolUse`) or action |

In one line: **a Skill enriches the main agent, a Subagent replaces it for the delegated task, a Hook acts around the main agent without being part of it**.

They are often combined: a Skill has Claude delegate a task to a Subagent, and a Hook checks its tool calls.

---

> ← [11. MCP: integrating external services](11-mcp.md) | [Index](README.md) | [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) →
