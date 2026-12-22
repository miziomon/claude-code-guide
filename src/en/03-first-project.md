# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Installation and setup](02-installation.md) | [Index](README.md) | [4. Essential commands and shortcuts](04-commands.md) →

---

## 3. The first end-to-end project

Let's see a complete flow starting from zero, supposing we have a WordPress plugin to analyze.

### 3.1 Step 1: Position yourself in the project directory

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code **always** uses the current directory as the working context. Don't launch `claude` from the home directory if you want to work on a specific project.

### 3.2 Step 2: Initialize the project

```bash
claude
```

Once inside the interactive session, run:

```
/init
```

This command analyzes the project structure and automatically generates a `CLAUDE.md` file in the root. The file contains:

- Project overview (detected technology stack)
- Main architecture
- Detected build/test commands (from `package.json`, `composer.json`, etc.)
- Code conventions

Two useful variants. If you set the `CLAUDE_CODE_NEW_INIT=1` environment variable, `/init` becomes an interactive path that, before exploring the code, asks which files to generate, among `CLAUDE.md`, skills and hooks. If instead you are coming from another agent, `/import` brings into Claude Code the OpenAI Codex, Gemini CLI or Cursor configuration present on the machine: instruction files, MCP servers, commands, subagents and skills; with `--dry-run` it shows what it would import without writing anything. `/init` itself, when it finds a Codex or Gemini CLI configuration, offers to import it.

### 3.3 Step 3: Review and customize CLAUDE.md

The automatically generated file is a starting point, not a finished product. Open it and check three things in particular: that the detected **commands** (build, test, lint) are really the ones you use and work when launched from the root; that the **conventions** inferred from the existing code are the intended ones and not a reflection of the codebase's inconsistencies; that the project's **unwritten rules** are there, the ones Claude cannot infer from any file and that only you know ("no jQuery", "tests run against the real database"). To reread it without leaving the session use `/memory`, which lists the loaded `CLAUDE.md` files, or ask Claude to show it to you. Ten minutes now are enough to save repeated corrections in every future session ([chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) covers in detail what to put in the file, with complete examples).

### 3.4 Step 4: First request

Return to the Claude session and write the first prompt:

```
Analyze the plugin structure and explain to me:
1. How the code is organized (namespaces, patterns)
2. How the Gutenberg block is registered
3. Where access controls are handled
Don't modify anything, just explore and report.
```

Claude will read the relevant files, produce an analysis and stop, waiting for further instructions.

> **Mind the starting mode**: since v2.1.284 interactive sessions start in auto mode on all plans, so Claude modifies most files and runs most commands without asking. The sentence "Don't modify anything" is an instruction, not a block. For a truly read-only exploration press `Shift+Tab` until you see `plan mode on` (or start with `claude --permission-mode plan`): in Plan Mode changes stay blocked until you approve a plan ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)). If you prefer to approve every action, Manual mode is reached with the first `Shift+Tab` from auto mode or with `claude --permission-mode manual`. How auto mode and its classifier work is explained in [section 9.5](09-security.md#95-dangerous-modes).

### 3.5 Step 5: Exit the session

```
/exit
```

Or `/quit`, which is an alias, or `Ctrl+D` pressed twice (the first press only shows a confirmation hint). If you are attached to a background session, `/exit` just detaches you and the session keeps working. Exiting throws nothing away: the conversation stays saved on the machine, together with the project's other sessions, and you will be able to resume it exactly where you left it, with all the accumulated context (that is Step 6, below). This is why it pays to close the session without hesitation when you have finished a block of work, instead of leaving it open for days accumulating context.

### 3.6 Step 6: Resume where you left off

When you return to the project:

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

The `--continue` flag (short form `-c`) loads the most recent session of this directory. The alternatives:

- `claude --resume` (or `-r`) shows a list of past sessions to choose from, and also accepts a session ID or name (`claude --resume auth-refactor`);
- the name is assigned with `--name` at launch or with `/rename` during work;
- inside an already open session `/resume [session]` does the same;
- the list also shows, marked `bg`, the background sessions: since v2.1.285 resuming one that is still running opens it directly in this terminal.

---

> ← [2. Installation and setup](02-installation.md) | [Index](README.md) | [4. Essential commands and shortcuts](04-commands.md) →
