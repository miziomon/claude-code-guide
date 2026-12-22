# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. The first end-to-end project](03-first-project.md) | [Index](README.md) | [5. Plan Mode: think before you write](05-plan-mode.md) →

---

## 4. Essential commands and shortcuts

Claude Code is a **command-first** application: no dropdown menus, no button palettes, no preferences hidden in dialog windows. Everything is done through three types of syntax that you'll learn once and use thousands of times. This chapter explains the philosophy first, then dives into the details of the commands you'll use most in daily work.

### 4.1 The command-driven syntax: why it works this way

Coming from a desktop application, you expect menus, icons, shortcuts with labels under the buttons. Claude Code has none of that: you command it by **writing**, through three syntax families:

- **CLI flags** (passed to `claude` from the terminal): `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. They define **how a session is launched**.
- **Slash commands** (typed inside the interactive session): `/init`, `/clear`, `/plan`, `/model`. They change state or execute actions **during** the session.
- **Keyboard shortcuts**: `Shift+Tab`, `Esc Esc`, `Alt+P`. They modify behavior and modes **on the fly**.

At first glance it can be intimidating: without a menu to "look at", how do you discover what exists? The answer is the picker: type `/` alone in the session and it opens the filterable list of all available slash commands, the built-in ones, those installed by plugins and those you've added yourself. Type `/co` and you filter down to `/compact`, `/config`, `/copy`, `/continue`, `/cost`. The same applies to `claude --help` from the terminal for flags.

The principle is the one adopted by git, vim, SQL and almost every professional terminal tool: **efficiency over discoverability**. Learning a command costs more than clicking a button the first time; but you type the command in half a second a hundred times in a row, and over an intensive work session it makes the difference. Once you've internalized that `/clear` resets the context, you no longer go looking for a "new chat" button because two characters are faster than any click.

> **A useful mindset**. Think of the prompt as an enhanced shell. In bash you type `git status`, in Claude Code you type `/context`. The difference isn't cosmetic: the model reads your input and decides what to do, but built-in commands starting with `/` or shortcuts with a modifier are **deterministic**: they act on the session environment, not on the agent (skills invoked as slash commands, such as `/code-review` or `/simplify`, are instead prompts executed by the model: [section 4.4](#44-slash-commands-the-heart-of-the-interactive-session)). It's the same distinction as between a shell command and a linguistic request to the model.

Three special prefixes make the experience even smoother: `@` to refer to a file or a subagent (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)), `!` to execute a shell line without model interpretation, `/` for the command picker. I dig into them in 4.8.

> **Evolution disclaimer.** Claude Code introduces new slash commands almost every release: from ~30 in mid-2025 to 90+ in April 2026, up to the more than 110 entries (built-in commands and bundled skills included) of the official reference in October 2026. This guide documents the most stable and widely used commands at the time of writing. For the live and complete list: `claude --help` from the terminal, `/help` or `/` inside the session, and the [official CLI reference](https://code.claude.com/docs/en/cli-reference).

### 4.2 Essential CLI flags

These are the flags you'll use every day: I summarize them in a concise table, then dig deeper into the most important ones.

| Flag | Short form | What it does |
|---|---|---|
| `claude` | — | Starts an interactive session |
| `claude "prompt"` | — | Starts with an initial prompt already written |
| `claude --continue` | `-c` | Resumes the most recent session in the directory |
| `claude --resume` | `-r` | Opens a picker of past sessions to choose from |
| `claude --print "prompt"` | `-p` | Non-interactive mode (headless): executes, prints, exits |
| `claude --model <name>` | — | Chooses the model (e.g. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <mode>` | — | Starts in a specific permission mode (`default` or its alias `manual`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --output-format <fmt>` | — | Output format: `text`, `json`, `stream-json` (for CI/CD pipelines) |
| `claude --add-dir <path>` | — | Adds accessible working directories beyond the `cwd` |
| `claude --dangerously-skip-permissions` | — | Skips all confirmations. Only in isolated environments (see chapter 9) |
| `claude --version` | `-v` | Shows the installed version |
| `claude --help` | `-h` | Lists the main flags |

#### `-p` / `--print`: headless mode

This is the flag that opens Claude Code to the world of automation: it executes a single prompt, prints the output and exits, without opening any interactive session. It's the pillar of every CI/CD integration:

```bash
# Example: automatic review of a PR's changes
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline: passing a file via stdin
cat changelog.md | claude -p "Summarize this changelog in 5 bullet points"
```

Combined with `--output-format json` it produces structured output that subsequent pipeline steps can parse. See also `--max-turns` and `--max-budget-usd` in 4.3 for limiting execution.

#### `-c` / `--continue` and `-r` / `--resume`

These are the two syntaxes for resuming a conversation, and the difference is simple:

- `claude -c` opens **the last session** in this directory. Use case: you closed the session ten minutes ago and want to pick up from there.
- `claude -r` opens an **interactive picker** showing all past sessions (with name, date, first prompt). Use case: you want to go back to that conversation from three days ago about the auth module refactor.

Both also accept an additional prompt to restart with a new request:

```bash
claude -c "Continue from the refactor point: now add the tests"
```

#### `--model` and its aliases

Three main aliases (`sonnet`, `opus`, `haiku`; as of October 2026 `haiku` resolves to Haiku 5.5, which requires v2.1.293 or later) plus the hybrid mode `opusplan` (see [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)) and the full ID syntax (`claude-sonnet-5-5`, `claude-opus-5-5`, etc.); to these you can add `fable` for the top tier and `best`, which points to Fable where available and otherwise to Opus. Aliases update automatically to the most recent model: the same `--model sonnet` written today or a month from now may point to different versions of the model. For reproducibility in CI/CD use the full ID: from the 4.6 generation onward, even the undated IDs such as `claude-opus-5-5` are fixed snapshots that don't change over time.

### 4.3 Advanced CLI flags

A selection of specialist flags, grouped by scenario. The up-to-date list is always the one from [`claude --help`](https://code.claude.com/docs/en/cli-reference).

| Category | Main flags | When you need them |
|---|---|---|
| Bounded execution | `--max-turns N`, `--max-budget-usd X` | Limiting cost or depth in headless mode |
| Structured output | `--output-format json` or `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Automatic parsing in pipelines, schema validation |
| Advanced sessions | `--fork-session`, `--session-id <UUID>`, `--name "<name>"` (`-n`), `--no-session-persistence` | Branching, controlled ID, ephemeral sessions |
| MCP and plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Fine-grained configuration of tools and integrations |
| Cloud and remote sessions | `--cloud "task"` (the old `--remote` is a deprecated alias), `--remote-control [name]` (`--rc`), `--teleport`, `--from-pr <number>` | Starting cloud sessions, controlling the local one from claude.ai, bringing them back into the terminal |
| Worktrees and teams | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Parallel work on isolated branches with git worktree |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Customizing or extending the system instructions |
| Inline subagents | `--agent <name>`, `--agents '{"name":{"prompt":"..."}}'` | Defining subagents on the fly without creating files |
| Diagnostics | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Troubleshooting hooks, MCP, abnormal behavior; `--safe-mode` starts without customizations (CLAUDE.md, skills, hooks, MCP) |
| Performance | `--bare`, `--exclude-dynamic-system-prompt-sections` | Fast startup for scripts, cache optimization |
| Effort/thinking | `--effort <level>`: `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Trade-off between speed and depth |

To these you can add the **subcommands**, that is the separate commands that don't use the `claude` prefix as a session argument (the picture as of October 2026):

| Subcommand | What it does |
|---|---|
| `claude doctor` | Diagnostics of the installation |
| `claude install [version]`, `claude update` | Installs or updates the CLI |
| `claude auth login`, `logout`, `status` | Manages authentication |
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Manage plugins and MCP servers |
| `claude setup-token` | Long-lived token for CI |
| `claude agents` | No longer lists subagents but opens the *agent view*, the view from which you monitor and launch parallel sessions |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Manage background sessions one by one from the shell |
| `claude ultrareview [target]` | The cloud review in non-interactive mode; in the session `/ultrareview` has been an alias of `/code-review ultra` since v2.1.223 |
| `claude import [source]` | Imports the configuration of Codex, Gemini CLI or Cursor |
| `claude auto-mode defaults`, `config`, `reset` | The rules of the auto mode classifier |
| `claude project purge [path]` | Deletes all the local state of a project |

The logic is simple: **flags** modify how a session is launched, **subcommands** execute administrative actions without opening one.

### 4.4 Slash commands: the heart of the interactive session

Once inside the session, **slash commands** are the way to tell Claude Code "do this specific thing" without ambiguity. The important distinction is between:

- **Built-in slash commands**: part of the base product (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`, etc.). They are the system building blocks.
- **Skills** invoked as slash commands (`/code-review`, `/simplify`, `/loop`, `/batch`, etc.). They are playbooks documented in [chapter 10](10-skills.md#10-skills-the-extension-mechanism) and behave like slash commands because Anthropic chose the same syntax: you type `/`, you see everything together.
- **Custom commands** that you can define yourself in `.claude/commands/`, the older format, now merged into skills but still working (see section 15.6, [Custom slash commands](15-advanced-workflows.md#156-custom-slash-commands)); they will appear in the same picker.
- **MCP prompts**: installed MCP servers can expose commands in the format `/mcp__<server>__<prompt>`.

All of them end up in the same picker when you type `/`, and you can filter it from the keyboard by writing the first letters.

### 4.5 Essential slash commands

As of October 2026 the official reference lists more than 110 entries between built-in commands and bundled skills (plus those added by plugins and MCP), and the list grows with every release. This table is a **curated selection** of the commands you'll encounter most often in daily work: for the live and complete list, run `/help` in session or consult the [official reference](https://code.claude.com/docs/en/commands).

| Command | What it does |
|---|---|
| `/help` | Lists all available commands |
| `/init` | Generates `CLAUDE.md` by analyzing the project |
| `/plan [description]` | Enters Plan Mode (no changes to files) |
| `/clear [name]` | New conversation with an empty context; the name labels the old one in `/resume` (aliases: `/reset`, `/new`) |
| `/compact [instructions]` | Compresses the conversation into a summary |
| `/context [all]` | Shows context usage with suggestions; `all` expands the details |
| `/memory` | Management of Auto Memory and loaded `CLAUDE.md` files |
| `/tasks` | The session's background work, subagents included (alias: `/bashes`) |
| `/hooks` | Read-only browser of the active hook configuration |
| `/model [name]` | Changes the model and saves it as the default for later sessions |
| `/effort [level]` | Sets effort: from `low` to `xhigh`, `max`, `auto`; also `status` and `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Enables/disables fast mode (Opus 5.5, Opus 5, Opus 4.8 only) |
| `/rewind` | Rewinds code and conversation to a checkpoint (aliases: `/checkpoint`, `/undo`) |
| `/branch [name]` | Creates a branch of the current conversation and moves you to it |
| `/fork [prompt]` | Copies the conversation into a new background session |
| `/subtask <task>` | Hands a side task to a subagent that inherits the conversation |
| `/rename [name]` | Renames the current session to find it again in `/resume`; without a name it generates one from the conversation |
| `/resume [session]` | Resumes a conversation (alias: `/continue`) |
| `/diff` | Interactive diff viewer (uncommitted changes + per-turn diff) |
| `/copy [N]` | Copies the last response to the clipboard; with `N` copies the Nth from the end. If there are code blocks it opens a picker (`w` saves to file, useful over SSH) |
| `/usage` | Session cost, plan limits, statistics (aliases: `/cost`, `/stats`) |
| `/btw [question]` | Side question that doesn't pollute the history (no tool use); without a question it reopens the last one |
| `/code-review [level]` | Review of the diff or of a PR; `ultra` runs it in the cloud (alias: `/review`) |
| `/security-review` | Looks for vulnerabilities in the branch's changes against the default branch of `origin` |
| `/recap` | One-line summary of the current session |
| `/config [key=value]` | Settings panel (theme, model, output style, etc.); with `key=value` it sets the setting without opening it |
| `/exit` or `/quit` | Closes the session |

> If a command in the table doesn't show up in the picker, your installation is probably a few releases behind: update it with `claude update`.

#### `/init` — generating CLAUDE.md for a new project

See chapter [7. Persistent memory](07-memory.md#7-persistent-memory-claudemd-and-auto-memory). In short: launched from the project root, it analyzes structure, config files and dependencies and produces a draft `CLAUDE.md` to refine by hand. It's the first command to run on a new repo.

#### `/plan` and Plan Mode

See chapter [5. Plan Mode](05-plan-mode.md#5-plan-mode-think-before-you-write). Claude analyzes, can run exploratory shell commands and proposes a plan, but doesn't modify files until you approve. It's the most important feature for safe use of the CLI.

#### `/clear`, `/compact`, `/context` — context management

See chapter [8. Context management](08-context.md#8-context-management). In three commands:

- `/clear` resets everything and starts over from a clean session.
- `/compact` summarizes the conversation while keeping the key decisions and frees tokens.
- `/context` shows how much you're consuming and tells you whether it's time to act.

Concrete example:

```
[After reading 30 files and doing a heavy refactor]
/context
> Context usage: 78% (156k / 200k tokens)
>   Tool results: 112k (files read, build output)
>   Conversation: 38k

/compact keeping the decision to use the Repository pattern
> [conversation compressed, context freed]
```

#### `/memory` — Auto Memory

See chapter [7. Persistent memory](07-memory.md#7-persistent-memory-claudemd-and-auto-memory). Shows the `CLAUDE.md` files loaded in the current session, lets you turn Auto Memory on or off and opens the memories folder.

#### `/agents` — subagents

See chapter [12. Subagents](12-subagents.md#12-subagents-orchestrating-specialized-work). The interactive wizard that created and managed subagents was removed in v2.1.198: today `/agents` merely reminds you that subagents are created by asking Claude, or by writing the files directly in `.claude/agents/` (project) or `~/.claude/agents/` (user). To see the ones at work in the current session, including those already finished, you use `/tasks`; `/list-agents` (alias `/peers`, only where messaging between sessions is active, introduced in v2.1.224) instead lists subagents, teammates and other sessions Claude can write to.

#### `/hooks` — hook configuration inspection

See chapter [13. Hooks](13-hooks.md#13-hooks-automating-claude-codes-lifecycle). Shows the active hook configuration: for each event, how many hooks are registered and from which settings file. **Read-only**: to modify hooks you have to edit `settings.json` directly.

#### `/model` and `/effort` — choosing the right model

See chapter [5. Plan Mode](05-plan-mode.md#5-plan-mode-think-before-you-write) (the `opusplan` paragraph). `/model` opens the picker and lets you switch at runtime; since v2.1.153 it also saves the choice as the default for later sessions (in the picker `Enter` saves the default, `s` changes it only for the current session, while the `--model` flag and the `ANTHROPIC_MODEL` variable remain limited to the single session). `/effort` adjusts the model's "effort level" (the higher it is, the more the reasoning time, the potential output quality and the cost increase). The default is `medium` on Opus 5.5, Sonnet 5.5 and Haiku 5.5 and `high` on the other models that support effort. Its behavior follows that of `/model`:

- since v2.1.251 the chosen level is **saved per model**, so each model keeps its own when you switch from one to another; `Enter` in the slider (or a level written after `/effort`) saves it as the default, while `s` applies it to the current session only (since v2.1.257);
- `max` always applies only to the session in progress, `auto` clears the saved level for the active model and brings it back to its default, `/effort status` prints the level in use;
- **Ultracode** is not an effort level but a separate switch: when it's active, Claude orchestrates a [dynamic workflow](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows) (section 15.11) for substantial tasks. Since v2.1.284 it's turned on and off with `Tab` in the slider or with `/effort ultracode [on|off]`, without forcing the level to `xhigh` any more.

To ask for deeper reasoning on a single turn without touching the session setting, just insert the word `ultrathink` in the prompt: Claude Code recognizes it and adds an instruction to the context, while the effort sent to the API stays unchanged.

#### `/rewind`, `/branch`, `/fork` — conversational checkpoints

Related commands for managing "time" in the session:

- `/rewind` rewinds to a **previous point** in the conversation and restores the state (code and context), or summarizes the part of the conversation starting from the chosen message. It's a powerful command for those who experiment: you use it when a path has proven wrong and you want to go back N steps. Since v2.1.108 `/undo` is no longer a separate command but an alias of `/rewind`.
- `/branch [name]` creates a **branch** of the conversation at the current point and moves you to it: the original conversation stays intact, while you carry on in a parallel line. Use case: you have an alternative idea and want to explore it without losing the main thread; you go back to the original with `/resume`.
- `/fork [prompt]` since v2.1.212 copies the conversation into a **new background session**, visible in `claude agents`, while you keep working in the current one. The previous behavior, that is a subagent that inherits the entire conversation and reports the result back here when done, has moved to `/subtask <task>`. How to choose among the three in practice is covered again in [Conversation forks](15-advanced-workflows.md#1510-conversation-forks) (section 15.10).

#### `/btw` — the side question

It's a little-known but useful command: it lets you ask a question that **you don't want in the session history**. Claude sees it and answers based on the current context, but the conversation doesn't get polluted and no tool use is executed. Example:

```
/btw what's the difference between @wordpress/scripts and @wordpress/create-block?
> [Claude answers from knowledge, no files read, no edits]
```

It's perfect for quick clarifications during a long task, without derailing its thread. Since v2.1.212 side questions also have a history: `/btw` without arguments reopens the panel on the last exchange, previous answers can be browsed with `Shift+←` and `Shift+→` (or `[` and `]`) and `x` deletes them; the history lives in memory and disappears when Claude Code is closed.

#### `/code-review` — finding bugs before the commit

It's a bundled skill ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)) that rereads your branch's changes looking for **correctness bugs** and, depending on the model and the effort level, also flags missed reuse, simplifications and inefficiencies. Without arguments it examines the branch's commits that are not yet in its upstream plus the uncommitted changes; if the branch has no upstream, the comparison is made with `main` or with the previous commit. The work runs in a **background subagent** with its own context window, so you can keep working while the review proceeds, and the results arrive in the conversation when it's finished. The review follows your `CLAUDE.md`, even in `-p` mode, and works on every plan: it consumes the session's usage like any other request.

The first argument is the **level**: with `low` you see only the findings Claude is most confident about, hence few false positives, while from `medium` to `max` the coverage widens. If you don't specify a level, Claude Code reuses the last one you typed, even in a previous session, and tells you so with a notice; `ultra` is a case of its own, because it moves the review to the cloud (see the table in [section 4.6](#46-slash-commands-for-specific-workflows)). After the level and the flags you can specify **what** to review: a pull request number, a branch, a commit range or a path.

```
# Review of the current branch, with the level used last time
/code-review

# Wide coverage on pull request 1234
/code-review high 1234

# Only src/auth, applying the fixes right away
/code-review medium --fix src/auth

# The last 15 commits, with no limit on findings
/code-review --max-findings all HEAD~15..HEAD
```

Two flags change the final result: `--fix` asks Claude to apply the fixes to the working tree (the changes still go through your permission mode, and since they come from a subagent `/rewind` doesn't undo them all: to go back use git), while `--comment` publishes the findings as inline comments on the GitHub pull request or as a note on a GitLab merge request, through the `glab` CLI. If you write a project skill called `code-review`, it takes the place of the bundled one, and to prevent Claude from starting the review on its own initiative just set `"code-review": "user-invocable-only"` inside `skillOverrides` in `settings.json`. The neighboring commands have different jobs: `/simplify` looks only for code cleanups and applies them, without hunting for bugs, and `/verify` launches the application to check that a change really works.

#### `/security-review` — the branch's vulnerabilities

Where `/code-review` looks for logic errors, `/security-review` looks at the same changes through the eyes of whoever has to defend them: it compares your branch with the default branch of the `origin` remote and flags the typical risks, such as injection, authentication and authorization problems, exposure of sensitive data. It's one of the commands Claude can invoke on its own through the Skill tool, so it also lends itself to a natural-language request ("check the security of these changes before the PR").

```
# Before opening the pull request
/security-review
```

The only practical requirement is that the `origin/HEAD` reference exists, that is the indication of which is the remote's default branch. In a full clone it's always there, but it's missing in single-branch checkouts, in CI pipelines and in repositories without `origin`; in those cases the command stops with an `ambiguous argument 'origin/HEAD...'` error, which you fix by creating the reference:

```bash
# Asks the remote which is its default branch
git fetch origin
git remote set-head origin --auto

# Alternatively, specifying it explicitly
git remote set-head origin main
```

Treat it for what it is: a second pair of eyes, useful for catching the most common oversights, not a security audit. The permission rules and guardrails of [chapter 9](09-security.md#9-security-permissions-and-guardrails) remain the main defense.

### 4.6 Slash commands for specific workflows

The table below groups them, with one row per category; all these commands are documented in detail in the [official reference](https://code.claude.com/docs/en/commands).

| Category | Commands |
|---|---|
| Cloud review | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Local code review and verification | `/code-review [level] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Execution and batch | `/batch <instruction>`, `/loop [interval] [prompt]`, `/schedule [description]` (alias `/routines`), `/goal [condition]`, `/deep-research <question>` |
| Model and context | `/advisor [model]`, `/autocompact [tokens]`, `/add-dir <path>` |
| Diagnostics and troubleshooting | `/doctor`, `/debug [description]`, `/heapdump`, `/usage` |
| Export | `/export [filename]`, `/copy [N]` |
| Terminal experience | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui default` or `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| IDE/web integration | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| MCP, plugins and skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Permissions and configuration | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [request]` |
| Status and statistics | `/status`, `/insights`, `/release-notes`, `/team-onboarding` |
| Auth, profile and limits | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/rate-limit-options`, `/usage-credits` |
| Migration and integrations | `/import [source]` (from Codex, Gemini CLI or Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Artifacts (where available) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Accessibility and input | `/voice`, with optional mode `hold`, `tap` or `off` |
| Background tasks | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Learning and feedback | `/powerup`, `/feedback`, `/bug` |

### 4.7 Keyboard shortcuts

I group them by area of use.

#### Permission modes (the main cycle)

`Shift+Tab` **cycles** through the permission modes: `default` (which the indicator calls *Manual*) `→ acceptEdits → plan`, followed, when they are available, by `bypassPermissions` and finally by `auto`; from `auto` the first press takes you back to `default`. It's not a "Plan Mode" binding: it's a mode selector. Since from v2.1.284 interactive sessions start in `auto` on all plans, getting to Plan Mode from a freshly opened session takes three presses (from `default` two are enough); to leave it, press until you're back in the mode you want. The current state is always shown in the prompt bar. On Windows, when the runtime doesn't enable VT input mode, the same cycle is handled by `Alt+M`.

#### Model and thinking

| Shortcut | Action |
|---|---|
| `Alt+P` (`Option+P` on macOS) | Opens the model picker without clearing the prompt in progress |
| `Alt+T` (`Option+T` on macOS) | Toggles extended thinking; no effect on Opus 5.5, Sonnet 5.5 and Fable, which always reason |
| `Alt+O` (`Option+O` on macOS) | Toggles fast mode (Opus 5.5, Opus 5, Opus 4.8 only, like `/fast` in [section 4.5](#45-essential-slash-commands)) |

On macOS `Option+P` requires the *Option as Meta key* configuration in the terminal; `Option+T` works even without it, since v2.1.132.

#### Session and flow

| Shortcut | Action |
|---|---|
| `Ctrl+C` | Interrupts the operation in progress; when idle, the first press clears the input and the second exits |
| `Ctrl+D` | Exits the session: the first press asks for confirmation, the second within 800 ms closes |
| `Esc` | Interrupts Claude mid-turn, keeping the work done; closes dialogs |
| `Esc Esc` | With text in the input it clears it and saves it to the history; with empty input it opens the `/rewind` menu |
| `Ctrl+L` | Redraws the screen (input and conversation remain) |
| `Ctrl+S` | Stashes the prompt in progress; with empty input it restores it |
| `Ctrl+V` | Pastes an image from the clipboard (`Alt+V` on Windows and WSL) |
| `Ctrl+T` | Shows or hides Claude's task checklist |
| `Ctrl+Enter` | Sends the queued messages right away (since v2.1.275) |
| `?` | With empty input, opens the shortcuts panel |
| `Ctrl+B` | Sends the running tasks to the background (tmux users: twice) |
| `Ctrl+X Ctrl+K` | Terminates all background agents (twice within 3 seconds to confirm) |

A message written and sent with `Enter` while Claude is working doesn't interrupt the turn: it goes **into the queue**, and Claude reads it as soon as the tool calls in progress finish; queued commands and `!` lines instead start at the end of the turn, in the order you wrote them. `Up arrow` from the first line of the input picks up what's in the queue so you can edit it.

#### Transcript and history

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Opens the transcript viewer (shows detailed tool use, expanded MCP calls) |
| `Ctrl+R` | Reverse search in the prompt history |
| `Up/Down arrows` (or `Ctrl+P`/`Ctrl+N`) | Navigate the history |

Inside the transcript viewer (`Ctrl+O`) `q` or `Esc` closes. The rest depends on the renderer: in the classic one `Ctrl+E` expands and collapses all the content; in the fullscreen renderer (`/tui fullscreen`) `[` writes the entire conversation to the scrollback for `Cmd+F` and copying, `v` opens it in `$VISUAL`/`$EDITOR`, `{` and `}` jump between prompts and `?` shows the available shortcuts.

#### Prompt editing (readline-style)

| Shortcut | Action |
|---|---|
| `Ctrl+A` | Beginning of line |
| `Ctrl+E` | End of line |
| `Ctrl+K` | Deletes to end of line |
| `Ctrl+U` | Deletes to beginning of line |
| `Ctrl+W` | Deletes back to the previous space (a whole path in one go) |
| `Ctrl+Y` | Re-pastes the last deleted text |
| `Alt+B` / `Alt+F` | Moves the cursor one word back / forward |
| `Ctrl+G` or `Ctrl+X Ctrl+E` | Opens the prompt in `$EDITOR` for complex edits |
| `Ctrl+_` | Undoes the last change to the input |

These are the same conventions as `bash`/`zsh`/Emacs: if you come from the Unix terminal, you already know them.

#### Multiline

| Method | Availability |
|---|---|
| `\` + `Enter` | All terminals (most reliable) |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Apple Terminal, Windows Terminal (native) |
| `Option+Enter` (macOS) | After the *Option as Meta* configuration |
| `Ctrl+J` | Any terminal (readline-native syntax) |

On VS Code, Cursor, Devin Desktop, Alacritty and Zed you need to run `/terminal-setup` the first time, so that it installs the `Shift+Enter` binding.

#### Vi mode

If you come from Vim, activate it with `/config` → Editor mode → Vim. You'll have full NORMAL/INSERT/VISUAL with motions (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) and operators (`d`, `c`, `y`, `>`/`<`). Complete documentation at [interactive-mode#vim-editor-mode](https://code.claude.com/docs/en/interactive-mode).

### 4.8 The `@`, `!`, `/` syntax — the three prefixes that change everything

Three single characters, placed at the start of the input or inline, activate powerful shortcuts: they are the "Claude Code" version of bash's dollar substitution or of Markdown references.

#### `/` — the command picker

Typed at the start of a line, it opens the filterable picker of **all** the slash commands available in the session: built-in, skills, custom commands, MCP prompts. As you keep typing you narrow the list down: it's the way to discover what's there without reading documentation.

```
/co
> /compact     Compress conversation...
> /config      Open settings panel...
> /context     Show context usage...
> /continue    Alias of /resume...
> /copy        Copy last response...
> /cost        Alias of /usage...
```

#### `!` — inline bash

Typed at the start of a line, it executes **the line directly as a shell command**, without model interpretation or approval. The output enters the session as a message. It's the equivalent of stepping out of the Claude terminal for a moment to run a quick command, without losing the thread:

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

Perfect for quick checks (`git status`, `ls`, `pwd`, `echo $VAR`) without having to tell Claude *"please run..."*. Two details worth knowing:

- since v2.1.186 Claude **responds automatically** to the output as soon as it lands in the transcript, which is handy with `! npm test` (you get the explanation of the failures without a second prompt) but costs as much as a normal prompt; those who prefer the old behavior, with the output added to the context without a response, set `"respondToBashCommands": false` in `settings.json`;
- commands typed with `!` run **outside the sandbox** even when you've enabled it, because the sandbox applies to the commands launched by Claude (sessions in *strict* sandbox mode are the exception).

#### `@` — references to files and subagents

Typed inline (in the middle of a sentence), it opens a picker that autocompletes:

- **Project file and folder paths**: write `@src/` and tab to `src/claude-code-guide-it.md`. The inserted path is read by Claude as a reference to the file.
- **Available subagents**: `@agent-wp-security-auditor` to explicitly invoke a custom subagent (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)).

Combined example:

```
Review @src/claude-code-guide-it.md for typos in chapters 5 and 6.
When you find a section that talks about security,
delegate to @agent-wp-security-auditor for a deeper audit.
```

The three prefixes are not "advanced commands": they are the **everyday way** of working fast in Claude Code once you've absorbed them.

---

> ← [3. The first end-to-end project](03-first-project.md) | [Index](README.md) | [5. Plan Mode: think before you write](05-plan-mode.md) →
