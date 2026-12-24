# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Installation and setup](02-installation.md) | [Index](README.md) | [4. Essential commands and shortcuts](04-commands.md) →

---

## 3. The first end-to-end project

Let's walk through a complete flow, with a WordPress plugin to analyze.

### 3.1 Step 1: Go to the project directory

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code **always** uses the current directory as its working context. To work on a specific project, don't launch `claude` from your home directory.

### 3.2 Step 2: Initialize the project

```bash
claude
```

Once inside the interactive session, run:

```
/init
```

The command analyzes the project structure and generates a `CLAUDE.md` file in the root, or suggests improvements if there already is one. The file contains:

- Project overview (detected technology stack)
- Main architecture
- Detected build/test commands (from `package.json`, `composer.json`, etc.)
- Code conventions

There are also two variants:

- With the environment variable `CLAUDE_CODE_NEW_INIT=1`, `/init` first asks you which files to generate: `CLAUDE.md`, skills or hooks.
- If you're coming from OpenAI Codex, Gemini CLI or Cursor, `/import` brings the instruction files, MCP servers, commands, subagents and skills on your machine into Claude Code. With `--dry-run` it shows what it would import without writing anything. For Codex and Gemini CLI, `/init` itself offers to do it.

### 3.3 Step 3: Review and customize CLAUDE.md

The generated file is a starting point. Open it and check three things:

- The **commands** (build, test, lint) are the ones you use and they work when launched from the root.
- The **conventions** are the ones you want, not a reflection of the codebase's inconsistencies.
- The **unwritten rules** are there, the ones only you know and that Claude can't work out from any file: "no jQuery", "tests run against the real database".

To reread it without leaving the session use `/memory`, which opens the `CLAUDE.md` files, or ask Claude to show it to you. [Chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) explains what to put in the file, with complete examples.

### 3.4 Step 4: First request

> **Mind the starting mode**: as of v2.1.284 interactive sessions start in auto mode on all plans. So Claude edits almost all files and runs almost all commands without asking. Writing "Don't modify anything" is an instruction, not a block.

Before writing the prompt, choose the mode:

- **Read-only**: press `Shift+Tab` until you see `plan mode on`. If it doesn't appear, exit and restart with `claude --permission-mode plan`. In Plan Mode file edits stay blocked until you approve a plan, but a shell command can still change files ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)).
- **Confirmation for every action**: this is Manual mode. From auto mode you get there with the first `Shift+Tab`, or you start with `claude --permission-mode manual`.
- **Auto mode**: you don't have to do anything. How it works is explained in [section 9.5](09-security.md#95-dangerous-modes).

For this exploration use Plan Mode and write:

```
Analyze the plugin structure and explain to me:
1. How the code is organized (namespaces, patterns)
2. How the Gutenberg block is registered
3. Where access controls are handled
Don't modify anything, just explore and report.
```

Claude reads the relevant files, writes the analysis and stops, waiting for further instructions.

### 3.5 Step 5: Exit the session

```
/exit
```

Or use `/quit`, which is an alias, or press `Ctrl+D` twice (the first press only shows a confirmation hint). If you're attached to a background session, `/exit` just detaches you and the session keeps working.

Exiting doesn't delete anything: the conversation stays saved on your machine and you can pick it up where you left off. Go ahead and close the session when you've finished a block of work, instead of leaving it open for days accumulating context.

### 3.6 Step 6: Resume where you left off

When you return to the project:

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

The `--continue` flag (short form `-c`) loads the most recent session in this directory. To resume a different one:

- `claude --resume` (or `-r`) shows a list of past sessions to choose from. It also accepts the ID or name of a session (`claude --resume auth-refactor`).
- You assign the name with `--name` at launch or with `/rename` while you work.
- Inside a session that's already open, use `/resume [session]`.
- The list also includes background sessions, marked `bg`. As of v2.1.285, if you resume one that is still running it opens directly in this terminal.

---

> ← [2. Installation and setup](02-installation.md) | [Index](README.md) | [4. Essential commands and shortcuts](04-commands.md) →
