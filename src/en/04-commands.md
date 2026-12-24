# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. The first end-to-end project](03-first-project.md) | [Index](README.md) | [5. Plan Mode: think before you write](05-plan-mode.md) →

---

## 4. Essential commands and shortcuts

You drive Claude Code by typing: there are no dropdown menus or buttons. This chapter first explains the three families of commands, then the ones you'll use every day.

### 4.1 The command-driven syntax: why it works this way

The three families act at different times:

- **CLI flags**, passed to `claude` from the terminal: `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. They decide how a session starts.
- **Slash commands**, typed inside the session: `/init`, `/clear`, `/plan`, `/model`. They change the state or run an action.
- **Keyboard shortcuts**: `Shift+Tab`, `Esc Esc`, `Alt+P`. They change modes and settings while you work.

Without a menu, how do you find out what exists? Type `/` on its own in the session: a filterable list opens with all the slash commands, including those from plugins and your own. With `/co` you are left with `/compact`, `/config`, `/copy`, `/continue` and `/cost`, among others. For flags there is `claude --help` from the terminal.

It's the same principle as git, vim and SQL: **efficiency over discoverability**. The first time, learning a command costs more than a click. After that you type it in half a second, a hundred times a day.

> **Commands and requests.** Think of the prompt as a shell: in bash you type `git status`, in Claude Code you type `/context`. Almost all built-in commands and shortcuts are **deterministic**: they act on the session without going through the model. Skills invoked as slash commands, such as `/code-review` or `/simplify`, are instead prompts that the model executes ([section 4.4](#44-slash-commands-the-heart-of-the-interactive-session)).

Three prefixes complete the syntax (section 4.8). They are `@` to mention a file or a subagent (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)), `!` to run a line of shell, `/` for commands.

> **Commands change often.** There were about thirty in mid-2025; in December 2026 the official reference has around 130 entries, skills included. Here you'll find the most stable and widely used ones. For the full list there are `claude --help` from the terminal, `/help` or `/` in the session, and the [official CLI reference](https://code.claude.com/docs/en/cli-reference).

### 4.2 Essential CLI flags

These are the flags for everyday use. Further down you'll find the details of the most important ones.

**Opening or resuming a session**

| Flag | What it does |
|---------|------------|
| `claude` | Starts an interactive session |
| `claude "prompt"` | Starts with an initial prompt already written |
| `claude --continue` (`-c`) | Resumes the last session in the directory |
| `claude --resume` (`-r`) | Opens a picker of past sessions to choose from |

**Adjusting the session**

| Flag | What it does |
|---------|------------|
| `claude --model <name>` | Chooses the model (e.g. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <mode>` | Starts in a specific permission mode (`manual` or `default`, which are the same mode, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --add-dir <path>` | Adds accessible working directories beyond the `cwd` |
| `claude --dangerously-skip-permissions` | Skips all confirmations. Only in isolated environments (see chapter 9) |

**Scripts and information**

| Flag | What it does |
|---------|------------|
| `claude --print "prompt"` (`-p`) | Headless: runs, prints and exits |
| `claude --output-format <fmt>` | Output format: `text`, `json`, `stream-json` (for CI/CD pipelines) |
| `claude --version` (`-v`) | Shows the installed version |
| `claude --help` (`-h`) | Lists the main flags |

#### `-p` / `--print`: headless mode

It runs a single prompt, prints the result and exits, without opening an interactive session. It's the basis of every CI/CD integration:

```bash
# Example: automatic review of a PR's changes
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline: passing a file via stdin
cat changelog.md | claude -p "Summarize this changelog in 5 bullet points"
```

With `--output-format json` the output is structured and the next step in the pipeline can read it. To limit execution there are `--max-turns` and `--max-budget-usd` (section 4.3).

#### `-c` / `--continue` and `-r` / `--resume`

They resume a conversation in two different ways:

- `claude -c` reopens the last session in this directory. Use it when you closed the terminal ten minutes ago.
- `claude -r` opens the list of past sessions, with name, date and first prompt. Use it to find that conversation from three days ago about the auth module refactor.

Both also accept a prompt, to start again with a new request. With `-r` it goes after the session name or ID:

```bash
claude -c "Pick up the refactor where we left off: now add the tests"
claude -r "refactor-auth" "Now add the tests"
```

#### `--model` and its aliases

The aliases are `sonnet`, `opus`, `haiku` and `fable`. Then there are `best`, which uses the same model as `opus`, and the hybrid mode `opusplan` (see [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)). Each alias moves on its own to the most recent model in the family: a month from now the same `--model sonnet` may point to a different version. Today's models are in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline).

In CI/CD, where the result has to be **reproducible**, use the full ID, such as `claude-sonnet-5-6` or `claude-opus-5-6`. From the 4.6 generation onward, IDs without a date also refer to a fixed version.

### 4.3 Advanced CLI flags

These are specialist flags, grouped by scenario. The up-to-date list is in the [CLI reference](https://code.claude.com/docs/en/cli-reference).

**Scripts and pipelines**

| Category | Main flags | When you need them |
|----|---------|-------|
| Bounded execution | `--max-turns N`, `--max-budget-usd X` | Limiting cost or depth in headless mode |
| Structured output | `--output-format json` or `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Automatic parsing in pipelines, schema validation |
| Performance | `--bare`, `--exclude-dynamic-system-prompt-sections` | Fast startup for scripts, better use of the cache |
| Diagnostics | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Finding out why a hook or an MCP server doesn't work; `--safe-mode` starts without customizations (CLAUDE.md, skills, hooks, MCP) |

**Sessions**

| Category | Main flags | When you need them |
|----|---------|-------|
| Advanced sessions | `--fork-session`, `--session-id <UUID>`, `--name "<name>"` (`-n`), `--no-session-persistence` | Branching a session, choosing its ID, not saving it to disk |
| Cloud and remote sessions | `--cloud "task"` (the old `--remote` is a deprecated alias), `--remote-control [name]` (`--rc`), `--teleport`, `--from-pr <number>` | Starting cloud sessions, controlling the local one from claude.ai, bringing them back into the terminal |
| Worktrees and teams | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Parallel work on isolated branches with git worktree |

**Model, instructions and tools**

| Category | Main flags | When you need them |
|----|---------|-------|
| Effort/thinking | `--effort <level>`: `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Choosing between speed and depth |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Customizing or extending the system instructions |
| Inline subagents | `--agent <name>`, `--agents '{"name":{"description":"...","prompt":"..."}}'` | Defining subagents on the fly without creating files |
| MCP and plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Fine-grained configuration of tools and integrations |

Then there are the **subcommands**, which normally don't open an interactive session. This is the picture as of December 2026.

**Installation and login**

| Subcommand | What it does |
|--------|----------|
| `claude doctor` | Diagnostics of the installation |
| `claude install [version]`, `claude update` | Installs or updates the CLI |
| `claude auth login`, `logout`, `status` | Manages authentication |
| `claude setup-token` | Creates a long-lived token for CI |

**Configuration and data**

| Subcommand | What it does |
|--------|----------|
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Manage plugins and MCP servers |
| `claude import [source]` | Imports the configuration of Codex, Gemini CLI or Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Show or restore the rules of the auto mode classifier |
| `claude purge [path]` | Deletes a project's local data (transcripts, tasks, history); with `--dry-run` it first shows what it would delete |

**Background sessions and reviews**

| Subcommand | What it does |
|--------|----------|
| `claude agents` | Opens the *agent view*, from which you follow and launch parallel sessions |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Manage background sessions one by one from the shell; after `rm` the conversation stays in `claude --resume` |
| `claude ultrareview [target]` | The cloud review in non-interactive mode; in the session you use `/code-review ultra` |

### 4.4 Slash commands: the heart of the interactive session

When you type `/` you see commands from four different sources together:

- **Built-in commands** (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`): they are part of the program.
- **Skills** (`/code-review`, `/simplify`, `/loop`, `/batch`): they are instructions written for the model, explained in [chapter 10](10-skills.md#10-skills-the-extension-mechanism). You invoke them with the same syntax.
- **Custom commands**: you write them yourself in `.claude/commands/`. It's the older format, now merged into skills but still working (section 15.6, [Custom slash commands](15-advanced-workflows.md#156-custom-slash-commands)).
- **MCP prompts**: exposed by the MCP servers you have installed, in the format `/mcp__<server>__<prompt>`.

### 4.5 Essential slash commands

These are the commands you'll come across most often. For all the others run `/help` in the session or open the [official reference](https://code.claude.com/docs/en/commands).

**Project and context**

| Command | What it does |
|-------|--------------|
| `/init` | Generates `CLAUDE.md` by analyzing the project |
| `/plan [description]` | Enters Plan Mode (no changes to files) |
| `/clear [name]` | New conversation with an empty context; the name labels the old one in `/resume` (aliases: `/reset`, `/new`) |
| `/compact [instructions]` | Compresses the conversation into a summary |
| `/context [all]` | Shows context usage with suggestions; `all` expands the details |
| `/memory` | Manages Auto Memory and opens the `CLAUDE.md` files |

**Model, costs and settings**

| Command | What it does |
|-------|--------------|
| `/model [name]` | Changes the model and saves it as the default for later sessions |
| `/effort [level]` | Sets effort: from `low` to `xhigh`, `max`, `auto`; also `status` and `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Turns fast mode on or off: on the Anthropic API only with Fable 5.2, Opus 5.5 and Opus 5; on a subscription it consumes usage credits |
| `/usage` | Session cost, plan limits, statistics (aliases: `/cost`, `/stats`) |
| `/config [key=value]` | Opens the settings (theme, model, output style); with `key=value` it changes one without opening them |
| `/hooks` | Shows the configured hooks, read-only |

**Resuming or branching a conversation**

| Command | What it does |
|-------|--------------|
| `/resume [session]` | Resumes a conversation (alias: `/continue`) |
| `/rename [name]` | Renames the current session so you can find it in `/resume`; without a name it generates one from the conversation |
| `/rewind` | Rewinds code and conversation to a checkpoint (aliases: `/checkpoint`, `/undo`) |
| `/branch [name]` | Creates a branch of the current conversation and moves you to it |
| `/fork [prompt]` | Copies the conversation into a new background session |
| `/subtask <task>` | Hands a side task to a subagent that inherits the conversation |

**While you work**

| Command | What it does |
|-------|--------------|
| `/btw [question]` | Side question that stays out of the conversation; without a question it reopens the last one |
| `/tasks` | The session's background work: subagents (finished ones too), scheduled tasks, `/loop`, goals and forks; `x` stops an entry (alias: `/bashes`) |
| `/recap` | One-line summary of the current session |
| `/help` | Lists all available commands |
| `/exit` or `/quit` | Closes the session |

**Changes and results**

| Command | What it does |
|-------|--------------|
| `/diff` | Shows uncommitted changes and those from each turn, with one tab per repository |
| `/code-review [level]` | Review of the diff or of a PR; `ultra` runs it in the cloud (alias: `/review`) |
| `/security-review` | Looks for vulnerabilities in the branch's changes against the default branch of `origin` |
| `/copy [N]` | Copies the last response to the clipboard; with `N`, the Nth from the end. If it contains code blocks it lets you choose which ones (`w` saves to a file, useful over SSH) |

> If one of these commands doesn't show up in the list, try updating with `claude update` first.

#### `/init` — generating CLAUDE.md for a new project

It's the first command to run on a new repository. From the project root it analyzes structure, configuration files and dependencies, then writes a draft `CLAUDE.md` for you to refine by hand. The details are in chapter [7. Persistent memory](07-memory.md#7-persistent-memory-claudemd-and-auto-memory).

#### `/plan` and Plan Mode

Claude analyzes the project, can run exploratory shell commands and proposes a plan. It doesn't change files until you approve. It's the safest way to tackle a big job, and it has its own chapter: [5. Plan Mode](05-plan-mode.md#5-plan-mode-think-before-you-write).

#### `/clear`, `/compact`, `/context` — context management

The topic is covered in chapter [8. Context management](08-context.md#8-context-management). The three commands:

- `/clear` resets everything and starts over from a clean session.
- `/compact` summarizes the conversation, keeps the key decisions and frees tokens.
- `/context` shows how much context you're using.

An example:

```
[After reading 30 files and doing a heavy refactor]
/context
> Context usage: 55% (220k / 400k tokens)
>   Tool results: 160k (files read, build output)
>   Conversation: 48k

/compact keeping the decision to use the Repository pattern
> [conversation compressed, context freed]
```

#### `/memory` — Auto Memory

It lists the `CLAUDE.md` files and opens them, turns Auto Memory on or off and opens the memories folder. To find out which files were loaded, use `/context all`. See chapter [7. Persistent memory](07-memory.md#7-persistent-memory-claudemd-and-auto-memory).

#### `/agents` — subagents

Today `/agents` just reminds you how subagents are created: by asking Claude, or by writing the files in `.claude/agents/` (project) or `~/.claude/agents/` (user). The interactive wizard is gone. The rest is in chapter [12. Subagents](12-subagents.md#12-subagents-orchestrating-specialized-work).

To see the session's subagents, including those already finished, use `/tasks`. Where messaging between sessions is active there is also `/list-agents` (alias `/peers`), which lists subagents, teammates and other sessions Claude can write to.

#### `/hooks` — hook configuration inspection

For each event it shows how many hooks are registered and which settings file they come from. It's read-only: to change them, open `settings.json`. See chapter [13. Hooks](13-hooks.md#13-hooks-automating-claude-codes-lifecycle).

#### `/model` and `/effort` — choosing the right model

`/model` opens the list of models and changes the one in use. With `Enter` your choice becomes the default for later sessions, with `s` it applies only to the current one. The `--model` flag and the `ANTHROPIC_MODEL` variable always apply to a single session. For `opusplan` see chapter [5. Plan Mode](05-plan-mode.md#5-plan-mode-think-before-you-write).

`/effort` adjusts how much the model reasons: a higher level costs more and takes longer. The default is `medium` on all the models behind today's aliases ([section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline)). It works like this:

- The level is saved **per model**, so each one keeps its own. The level saved for Opus 5.5 or Sonnet 5.5 doesn't carry over to the 5.6 models.
- `Enter` in the slider, or a level typed after `/effort`, saves it as the default. With `s` it applies only to the current session.
- `Shift+↑` and `Shift+↓` raise or lower it without opening the slider ([section 4.7](#47-keyboard-shortcuts)).
- `max` applies only to the session in progress. `auto` clears the saved level and goes back to the default, `/effort status` shows the one in use.
- **Ultracode** is a separate switch, not a level. When it's on, Claude hands substantial tasks to a [dynamic workflow](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows) (section 15.11). You turn it on and off with `Tab` in the slider or with `/effort ultracode [on|off]`.

To get more reasoning on a single turn, write `ultrathink` in the prompt. On recent models Claude Code runs that turn at `xhigh` effort, then goes back to the session's level. If you don't want this keyword, set `CLAUDE_CODE_DISABLE_ULTRATHINK=1`.

#### `/rewind`, `/branch`, `/fork` — conversational checkpoints

You use them to go back or to try a different path:

- `/rewind` takes code and conversation back to a **previous point**, or summarizes the conversation from the message you choose. Use it when a path has turned out to be wrong.
- `/branch [name]` creates a **branch** of the conversation and moves you to it. The original stays intact and you can find it again with `/resume`.
- `/fork [prompt]` copies the conversation into a **new background session**, visible in `claude agents`. You carry on in the current one.

If instead you want the result to come back here, use `/subtask <task>`: it hands the work to a subagent that inherits the conversation. The choice between these commands is covered again in [Conversation forks](15-advanced-workflows.md#1510-conversation-forks) (section 15.10).

#### `/btw` — the side question

It lets you ask a question that doesn't become part of the conversation. Claude answers from the current context, without using tools:

```
/btw what's the difference between @wordpress/scripts and @wordpress/create-block?
> [Claude answers from memory, no files read, no edits]
```

It's good for a quick clarification during a long task. Without arguments it reopens the last exchange. You browse earlier answers with `Shift+←` and `Shift+→` (or `[` and `]`) and delete them with `x`. The history disappears when you close Claude Code.

#### `/code-review` — finding bugs before the commit

It's a bundled skill ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)) that looks for **correctness bugs** in your branch's changes. On most models it reports only those and violations of your `CLAUDE.md`. For missed reuse, simplifications and inefficiencies there is `/simplify`, which applies the cleanups without looking for bugs. `/verify`, on the other hand, starts the application and checks that a change really works.

The review runs in a background subagent, with its own context window. You keep working, and the results arrive in the conversation when they're ready. It works on every plan and counts against your session usage, like any other request.

The command accepts three pieces of information, in this order:

- The level, from `low` to `max`. With `low` you see only the most certain findings, from `medium` up the coverage widens. If you don't write it, Claude Code reuses the last one you typed, even in another session, and tells you so. `ultra` moves the review to the cloud ([section 4.6](#46-slash-commands-for-specific-workflows)).
- The flags, explained below.
- What to review: a pull request number, a branch, a commit range or a path. If you don't say, on most models the review compares the whole branch with the default one. It also includes uncommitted changes, but only in files that are already tracked. With stacked branches from Graphite or git-town it looks only at the current one.

```
# Review of the current branch, with the level used last time
/code-review

# Wide coverage on pull request 1234
/code-review high 1234

# Only src/auth, applying the fixes right away
/code-review medium --fix src/auth

# The last 15 commits, with no limit on findings
/code-review --max-findings all HEAD~15..HEAD

# Minor findings and bugs that were already there, too
/code-review --include-nits --include-pre-existing
```

On Fable models and from Opus 5.5 onward, below the `max` level, the review hides **minor findings** and pre-existing bugs. So if it reports nothing, there may still be something: the two flags in the last example show it. Security problems and violations of `REVIEW.md` always appear.

Two more flags decide what happens to the findings:

- `--fix` asks Claude to correct the files, respecting your permission mode. The changes come from a subagent and `/rewind` doesn't undo all of them: to go back, use git.
- `--comment` publishes the findings as inline comments on the GitHub pull request, or as a note on a GitLab merge request through the `glab` CLI.

The team's review rules go in a **`REVIEW.md`** file in the repository root. You can add others in subfolders, for the changes that concern them. Claude Code reads the version on the default branch of `origin`, as of the last fetch. As long as the file is only on your branch, it has no effect.

If you write a project skill called `code-review`, it takes the place of the bundled one. To stop Claude from starting the review on its own initiative, set `"code-review": "user-invocable-only"` inside `skillOverrides` in `settings.json`.

#### `/security-review` — the branch's vulnerabilities

It compares your branch with the default branch of the `origin` remote and looks for the typical risks: injection, authentication and authorization problems, exposed sensitive data. Claude can also run it from a natural-language request ("check the security of these changes before the PR"): in that case it may ask you for confirmation first.

```
# Before opening the pull request
/security-review
```

The command needs `origin/HEAD`, the reference that points to the remote's default branch. In a full clone it's always there, but it's missing in single-branch checkouts, in many CI pipelines and in repositories without `origin`. In those cases you see the error `ambiguous argument 'origin/HEAD...'`. If the remote exists, create the reference:

```bash
# Asks the remote what its default branch is
git fetch origin
git remote set-head origin --auto

# Alternatively, specifying it explicitly
git remote set-head origin main
```

It finds the most common oversights, but it doesn't replace a security audit. The main defense is still the permissions and guardrails of [chapter 9](09-security.md#9-security-permissions-and-guardrails).

### 4.6 Slash commands for specific workflows

The other commands, grouped by category. The details of each one are in the [official reference](https://code.claude.com/docs/en/commands).

**Code review**

| Category | Commands |
|----|----------|
| Cloud review | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Local code review and verification | `/code-review [level] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Pull requests | `/ship` opens the PR, reviews it and fixes CI and comments; `/steward` watches a PR that is already open. The merge is still up to you ([section 15.13](15-advanced-workflows.md#seeing-a-pull-request-through-ship-and-steward)) |

**Working in the session**

| Category | Commands |
|----|----------|
| Execution and batch | `/batch <instruction>`, `/loop [interval] [prompt]`, `/schedule [description]` (alias `/routines`), `/goal [condition]`, `/deep-research <question>` |
| Background work | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Model and context | `/autocompact [tokens]`, `/add-dir <path>` |
| Artifacts (where available) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Export | `/export [filename]`, `/copy [N]` |

**Configuring Claude Code**

| Category | Commands |
|----|----------|
| Permissions and configuration | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [request]` |
| MCP, plugins and skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Terminal experience | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui classic` or `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Accessibility and input | `/voice`, with optional mode `hold`, `tap` or `off` |
| Diagnostics and troubleshooting | `/doctor`, `/debug [description]`, `/usage` |

**Account and other environments**

| Category | Commands |
|----|----------|
| IDE/web integration | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| Migration and integrations | `/import [source]` (from Codex, Gemini CLI or Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Auth, profile and limits | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/usage-credits` |
| Status and statistics | `/status`, `/insights`, `/changelog` (alias `/release-notes`), `/team-onboarding` |
| Learning and feedback | `/powerup`, `/feedback`, `/bug` |

### 4.7 Keyboard shortcuts

#### Permission modes (the main cycle)

`Shift+Tab` moves from one permission mode to the next, in this order: `default` (which the indicator calls *Manual*), `acceptEdits`, `plan`. If they are available, `bypassPermissions` and `auto` follow. From `auto` the first press takes you back to `default`.

Interactive sessions start in `auto` on all plans, so getting to **Plan Mode** takes three presses. From `default` two are enough. To leave it, press until you're back in the mode you want: the active one is always shown below the prompt. At the approval menu, though, `Shift+Tab` **approves the plan**: press `Esc` first ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)). On Windows, if the terminal doesn't recognize `Shift+Tab`, use `Alt+M`.

#### Model and thinking

| Shortcut | Action |
|----|-------|
| `Alt+P` (`Option+P` on macOS) | Opens the list of models without clearing the prompt in progress |
| `Alt+T` (`Option+T` on macOS) | Turns extended thinking on or off; no effect on Fable, Haiku 5.5 and, from 5.5 onward, Opus and Sonnet, which always reason |
| `Alt+O` (`Option+O` on macOS) | Turns fast mode on or off, on the same models as `/fast` ([section 4.5](#45-essential-slash-commands)) |
| `Shift+↑` / `Shift+↓` | Raises or lowers the effort by one level, for the current session only (as of v2.1.354) |
| `Ctrl+X` then `=` or `-` | The same, for terminals that don't pass on `Shift+↑` (Apple Terminal, Git Bash, Konsole) |

The effort shortcuts don't work with the Claude apps gateway, nor on the Anthropic API if you've turned telemetry off. On macOS `Option+P` requires *Option as Meta key* in the terminal settings, `Option+T` doesn't.

#### Session and flow

**Interrupting and exiting**

| Shortcut | Action |
|----|-------|
| `Ctrl+C` | Interrupts the operation in progress; when idle, the first press clears the input and the second exits |
| `Ctrl+D` | With empty input it exits the session: the first press asks for confirmation, the second within 800 ms closes. With text it deletes the character after the cursor |
| `Esc` | Interrupts Claude mid-turn, keeping the work done; closes dialogs |
| `Esc Esc` | With text in the input it clears it and saves it to the history; with empty input it opens the `/rewind` menu |

**Input, screen and background**

| Shortcut | Action |
|----|-------|
| `Ctrl+L` | Redraws the screen (input and conversation remain) |
| `Ctrl+S` | Stashes the prompt in progress; with empty input it restores it |
| `Ctrl+V` | Pastes an image from the clipboard (`Alt+V` on Windows and WSL) |
| `Ctrl+T` | Shows or hides Claude's task checklist |
| `Ctrl+Enter` or `Ctrl+X Ctrl+S` | Sends the queued messages right away; the second form works in every terminal |
| `?` | With empty input, opens the shortcuts panel |
| `Ctrl+B` | Sends the running commands and agents to the background (in tmux: twice) |
| `Ctrl+X Ctrl+K` | Stops all background subagents (twice within 3 seconds to confirm) |

If you press `Enter` while Claude is working, the message goes **into the queue** and doesn't interrupt the turn. Claude reads it as soon as the tool calls in progress finish. Commands and `!` lines instead start at the end of the turn, in the order you wrote them. To correct what's in the queue, press `Up arrow` from the first line of the input.

When auto mode blocks a command, or the sandbox blocks a site, you can decide from the keyboard without rewriting the prompt:

| Shortcut | Action |
|----|-------|
| `Ctrl+X Y` | Always allows the blocked action |
| `Ctrl+X O` | Allows it just once; for a site blocked by the sandbox, for the whole session |
| `Ctrl+X D` | Denies it and moves on to the next request |

Before choosing "always", read [chapter 9](09-security.md#9-security-permissions-and-guardrails).

#### Transcript and history

| Shortcut | Action |
|----|-------|
| `Ctrl+O` | Opens the transcript viewer, with the details of every tool and MCP call |
| `Ctrl+R` | Searches the prompt history |
| `Up/Down arrows` (or `Ctrl+P`/`Ctrl+N`) | Navigate the history |

You close the transcript viewer with `q` or `Esc`. The other keys depend on the renderer:

- In the classic one, `Ctrl+E` expands and collapses all the content.
- In the fullscreen one (`/tui fullscreen`), `[` writes the entire conversation to the scrollback, where you can search with `Cmd+F` and copy. `v` opens it in `$VISUAL`/`$EDITOR`, `{` and `}` jump between prompts, `?` shows the shortcuts.

#### Prompt editing (readline-style)

| Shortcut | Action |
|----|-------|
| `Ctrl+A` | Beginning of line |
| `Ctrl+E` | End of line |
| `Ctrl+K` | Deletes to end of line |
| `Ctrl+U` | Deletes to beginning of line |
| `Ctrl+W` | Deletes back to the previous space (a whole path in one go) |
| `Ctrl+Y` | Re-pastes the last deleted text |
| `Alt+B` / `Alt+F` | Moves the cursor one word back / forward |
| `Ctrl+G` or `Ctrl+X Ctrl+E` | Opens the prompt in `$EDITOR`, handy for long texts |
| `Ctrl+_` | Undoes the last change to the input |

These are the conventions of `bash`, `zsh` and Emacs.

#### Multiline

| Method | Availability |
|---|---|
| `\` + `Enter` | All terminals |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Windows Terminal from 1.25, Apple Terminal on macOS 27 (native) |
| `Option+Enter` (macOS) | After the *Option as Meta* configuration |
| `Ctrl+J` | All terminals |

On VS Code, Grok Build (formerly Cursor), Devin Desktop, Zed and Alacritty before 0.16, run `/terminal-setup` once: it configures `Shift+Enter`. In Windows Terminal before 1.25 `Shift+Enter` sends the prompt: use `Ctrl+J`.

#### Vi mode

If you come from Vim, turn it on with `/config` → Editor mode → Vim. You get the NORMAL, INSERT and VISUAL modes, the motions (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) and the operators (`d`, `c`, `y`, `>`/`<`). The full list is in the [interactive mode documentation](https://code.claude.com/docs/en/interactive-mode).

### 4.8 The `@`, `!`, `/` syntax — the three prefixes that change everything

Three characters each open a shortcut inside the prompt.

#### `/` — the command picker

At the start of a line it opens the list of all the session's slash commands. Keep typing to narrow it down:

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

At the start of a line it runs the rest **as a shell command**, without going through the model and without asking for permission. The output enters the conversation:

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

It's handy for quick checks (`git status`, `ls`, `pwd`, `echo $VAR`). Two details to know:

- Claude responds to the output on its own as soon as it arrives. With `! npm test` you get the explanation of the failures right away, but the response costs as much as a normal prompt. To have only the output in the context, set `"respondToBashCommands": false` in `settings.json`.
- Normally these commands run **outside the sandbox** even when it's on, because the sandbox covers the commands launched by Claude. This is also true in *strict* mode.

#### `@` — references to files and subagents

Anywhere in the sentence it opens a list that completes two things:

- The paths of the project's files and folders. Write `@src/`, press `Tab` and you get to `src/claude-code-guide-it.md`: Claude reads that file.
- The available subagents. `@agent-wp-security-auditor` invokes one by name (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)).

You can combine them:

```
Review @src/claude-code-guide-it.md for typos in chapters 5 and 6.
When you find a section that talks about security,
delegate to @agent-wp-security-auditor for a deeper audit.
```

---

> ← [3. The first end-to-end project](03-first-project.md) | [Index](README.md) | [5. Plan Mode: think before you write](05-plan-mode.md) →
