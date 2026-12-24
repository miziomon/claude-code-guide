# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) | [Index](README.md) | [8. Context management](08-context.md) →

---

## 7. Persistent memory: CLAUDE.md and Auto Memory

Claude Code has two persistent memory mechanisms, which complement each other. **`CLAUDE.md`** contains the instructions you write. **Auto Memory** contains the notes Claude takes on its own while it works with you.

The first part of the chapter (7.1-7.6) covers `CLAUDE.md`: how to generate it, what it contains, how to organize it on several levels. The second (7.7-7.13) covers Auto Memory.

The `CLAUDE.md` file in the project root is the contract between you and Claude. Claude Code reads it at every session, so you don't have to repeat the context every time. It's also the right place for prompts that work and that you find yourself rewriting in many sessions (see [chapter 6](06-prompt-engineering.md#6-prompt-engineering-writing-effective-prompts)).

Is your repository already configured for other agents with an `AGENTS.md` file? As of v2.1.277 Claude Code reads it as project instructions. By default it does so only if it finds no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory or in those above it. You can change this behavior from `/config`, under **Project instructions**, for example to have both files read. The comparison between the conventions of the different harnesses is in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

### 7.1 Generating CLAUDE.md with /init

On a project without a `CLAUDE.md` the fastest way to start is `/init`. Claude analyzes the folder structure, the configuration files (`package.json`, `composer.json`, `requirements.txt`), the README and the tests. Then it generates a draft with stack, main commands and conventions.

```bash
# From the project root
claude
> /init
```

You should always review the draft and complete it by hand, for two reasons:

- Claude can get the conventions wrong when the code isn't uniform (e.g. half the project in camelCase, half in snake_case);
- some rules aren't written in the code and Claude can't guess them: "we don't use jQuery here", "every endpoint must have a Zod schema", "tests hit the real database, never mocks".

If a `CLAUDE.md` already exists, `/init` doesn't overwrite it but proposes improvements.

With the environment variable `CLAUDE_CODE_NEW_INIT=1` the command becomes an interactive process. It asks you which elements to set up (`CLAUDE.md`, skills, hooks), explores the codebase with a subagent and asks questions about what's missing. Before writing any file it shows you a proposal to review.

`/init` also reads the instructions of other tools:

- the Cursor rules (`.cursor/rules/` or `.cursorrules`);
- the Copilot ones (`.github/copilot-instructions.md`);
- with the variable set, also `AGENTS.md` and the rules of Devin Desktop, formerly Windsurf (`.devin/rules/`, `.windsurf/rules/` or `.windsurfrules`), and of Cline (`.clinerules`).

For a broader migration there is `/import`. It appends a one-time copy of instruction files such as `AGENTS.md` to the corresponding `CLAUDE.md`, and brings along MCP servers, commands, subagents and skills.

### 7.2 What to put in CLAUDE.md

A good structure includes:

1. **Project description**: what it is, who it's for
2. **Technology stack**: languages, frameworks, versions
3. **Code conventions**: naming, patterns, comment style
4. **Main commands**: build, test, lint, deploy
5. **High-level architecture**: key folders, data flow
6. **What NOT to do**: anti-patterns, hard rules

When is it worth adding a line? The official documentation lists four cases:

- Claude makes the same mistake a second time;
- a code review finds something Claude should have known;
- you repeat in chat a correction you already gave in the previous session;
- a new colleague would need the same information.

Other tips, verified as of December 22, 2026:

- **Length**: stay under 200 lines per file. Longer files consume context and Claude follows them less well. Multi-step procedures go in a skill. Rules that apply to only one part of the codebase go in a rule with `paths:` (see [section 7.5](#75-hierarchical-claudemd)).
- **HTML comments**: Claude Code strips block-level comments (`<!-- notes for maintainers -->`) before loading the file. So you can leave notes for colleagues without consuming tokens. Those inside code blocks remain.
- **Periodic review**: `/doctor prompt-audit` (as of v2.1.283) looks for instructions written for earlier models, references to nonexistent files or commands, and contradictions. It checks `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, rules, skills, subagents and output styles; as of v2.1.354 saved memories too. It applies the changes only if you ask it to.
- **Compaction**: a `# Compact instructions` section in the `CLAUDE.md` at the project root says what to keep when `/compact` summarizes the conversation (see [chapter 8](08-context.md#8-context-management)).
- **Language**: the documentation doesn't specify one. I keep mine in Italian, with technical terms in English, because I'm the one who rereads it.

Think about the sessions where you aren't there, too. "If something is unclear, stop and ask" works in an interactive session. In a scheduled or background job nobody answers, and Claude may get stuck. Separate the two cases:

```markdown
- If something is unclear:
  - in an interactive session, stop, say what
    confuses you and ask;
  - in an autonomous session (scheduled, in the background,
    with nobody there), state your assumption and proceed,
    except for destructive or irreversible actions.
```

Sessions that work without you are covered in [section 15.13](15-advanced-workflows.md#1513-beyond-the-terminal-parallel-scheduled-and-remote-sessions).

To Claude, `CLAUDE.md` is context, not an enforced configuration. A prohibition without exceptions goes in a hook or in a permission rule (chapters 9 and 13).

### 7.3 Example 1: WordPress plugin

```markdown
# WP Access Control Block

## Description
WordPress plugin that adds a Gutenberg block to control
content visibility based on the user's login state.

## Stack
- PHP 8.1+
- WordPress 6.0+
- JavaScript with @wordpress/scripts (JSX)
- SCSS with BEM methodology

## Conventions
- Code comments: **Italian**
- README and user documentation: **English**
- PHP naming: PSR-12, namespace `Mavida\WPAccessControl\`
- JS naming: camelCase, React components in PascalCase
- CSS: BEM strict (`.block__element--modifier`)

## Commands
- Build: `npm run build`
- Dev watch: `npm run start`
- PHP lint: `composer lint`
- JS lint: `npm run lint:js`
- PHP tests: `composer test`

## Structure
- `src/` — JS/SCSS sources (JSX, SCSS)
- `build/` — compiled output (do not touch manually)
- `includes/` — server-side PHP logic
- `block.json` — block manifest

## Hard rules
- DO NOT use jQuery in new components
- DO NOT commit files in `build/`
- Every PHP hook must have nonce verification
- Server-side render callbacks must be **escaped** with WP functions
```

### 7.4 Example 2: generic Node/TypeScript project

```markdown
# API Analytics Service

## Description
REST microservice to collect and aggregate analytics events.

## Stack
- Node.js 22 LTS
- TypeScript 5.4 (strict mode)
- Fastify 4
- PostgreSQL 16 + Prisma ORM
- Vitest for tests

## Conventions
- All exported types must live in `src/types/`
- Zod schemas for input validation (never trust the client)
- JSDoc comments for all public functions
- No `any`, use `unknown` and narrow

## Commands
- Dev: `pnpm dev`
- Build: `pnpm build`
- Test: `pnpm test`
- Test coverage: `pnpm test:coverage`
- DB migrations: `pnpm prisma migrate dev`

## Architecture
- `src/routes/` — HTTP endpoints
- `src/services/` — business logic
- `src/repositories/` — data access
- `src/schemas/` — Zod validation

## Hard rules
- DO NOT import the Prisma client directly in `routes/` — go through `repositories/`
- Every endpoint must have a Zod schema for body/params/query
- Mandatory tests for every new service
```

### 7.5 Hierarchical CLAUDE.md

Claude Code can read more than one `CLAUDE.md`, from the general to the specific. The files are **concatenated** in the context and don't override one another: the more specific ones come last. If two instructions contradict each other, though, Claude may pick one arbitrarily. Keep them consistent. The loading order is this:

1. **managed policy** file: `/Library/Application Support/ClaudeCode/CLAUDE.md` on macOS, `/etc/claude-code/CLAUDE.md` on Linux and WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` on Windows; it's distributed by corporate IT, applies to all users of the machine and can't be excluded
2. `~/.claude/CLAUDE.md`: global user rules (or the `CLAUDE.md` in the folder set by `CLAUDE_CONFIG_DIR`)
3. `<monorepo-root>/CLAUDE.md`: monorepo rules
4. `<project>/CLAUDE.md` or `<project>/.claude/CLAUDE.md`: rules of the single project, shared with the team through git
5. `<project>/CLAUDE.local.md`: personal preferences for the project (see section 7.13)

At startup Claude Code loads the `CLAUDE.md` and `CLAUDE.local.md` files of the working directory and of those above it, starting from the highest (the filesystem root is excluded). In each directory `CLAUDE.local.md` comes after `CLAUDE.md`.

Files in **subdirectories**, on the other hand, are loaded on demand, when Claude reads, writes or edits a file in that subdirectory. To see what was loaded at startup use `/context all`, under **Memory files**.

#### Global user rules (`~/.claude/CLAUDE.md`)

This is your personal file and it applies to all the projects you open from this machine. You'll find it in:

- **Linux/macOS**: `~/.claude/CLAUDE.md`
- **Windows**: `C:\Users\<your-user>\.claude\CLAUDE.md`

It contains the preferences that don't depend on the project: comment language, response style, tools you always use, things never to do.

If you set `CLAUDE_CONFIG_DIR` to use another configuration folder, as of v2.1.347 the instructions in `~/.claude` are no longer loaded. To keep them, do two things:

- write `@~/.claude/CLAUDE.md` in the `CLAUDE.md` of the new folder;
- make its `rules` folder a symbolic link to `~/.claude/rules`.

The variable's value must be an absolute path, because Claude Code doesn't expand the tilde. In an alias, like the one in [section 2.8](02-installation.md#28-authentication), the shell expands it.

#### What is a monorepo

A monorepo is a single Git repository with several related projects. For example several WordPress plugins from the same company, or an API, a frontend and a shared library.

A typical structure:

```
my-monorepo/
├── CLAUDE.md                    ← rules common to all sub-projects
├── plugins/
│   ├── access-control/
│   │   └── CLAUDE.md            ← rules specific to this plugin
│   └── analytics/
│       └── CLAUDE.md            ← rules specific to this plugin
└── shared/
    └── utils/
```

The monorepo's `CLAUDE.md` contains what is common: naming conventions, base stack, build commands. The `CLAUDE.md` files of the individual projects contain the rules that apply only there.

#### Differences from a single project

In a standalone project there are two levels, user rules and project rules. The project's `CLAUDE.md` contains everything that in a monorepo you would split across two files. That's perfectly fine: the levels are only there to avoid duplication.

#### Practical three-level example

Suppose you develop WordPress plugins in a monorepo.

**`~/.claude/CLAUDE.md`**, with the personal preferences valid everywhere:

```markdown
# Personal preferences

- Code comments: Italian
- Responses: concise, get straight to the point, no preambles
- When proposing PHP code, always follow PSR-12
- Do not propose jQuery solutions if a vanilla JS alternative exists
- Before large structural changes, ask for confirmation
```

**`<monorepo-root>/CLAUDE.md`**, with the rules common to all plugins in the monorepo:

```markdown
# WordPress Plugins Monorepo

## Common stack
- PHP 8.1+, WordPress 6.4+
- Build with @wordpress/scripts (npm)
- Tests with PHPUnit + WP Test Suite

## Common conventions
- Root namespace: `MyCompany\`
- All plugins are prefixed `mc-` (e.g. `mc-access-control`)
- Translation files live in `<plugin>/languages/`

## Orchestrated commands
- Build all plugins: `npm run build:all`
- Test all plugins: `composer test:all`

## Hard rules
- Every hook must verify nonce and capability
- No unescaped output: use `esc_html`, `esc_attr`, `wp_kses_post`
```

**`<monorepo-root>/plugins/access-control/CLAUDE.md`**, with the rules valid only for this plugin:

```markdown
# Plugin: Access Control

## Description
Gutenberg block to control content visibility
based on the user's login state.

## Specifics
- Block name: `mycompany/access-control`
- Server-side rendering via `render_callback` (no JS in the frontend)
- Visibility rules are in `includes/Visibility/Rules.php`

## What NOT to touch
- Do not modify `block.json` without regenerating the asset manifest
- The `mc_access_control_can_view` filters are public API: no breaking changes
```

When you open Claude Code inside `plugins/access-control/`, Claude sees all three levels together. You write each rule only once, at the right level.

#### Excluding specific files with `claudeMdExcludes`

In a very large monorepo the `CLAUDE.md` files of other teams, in the directories above yours, may contain instructions that are useless for your work. With `claudeMdExcludes` you skip them, by giving paths or glob patterns to match against the files' absolute path. Put it in `.claude/settings.local.json`, so the exclusion stays on your machine:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

The key works at every level (user, project, local or managed policy) and the arrays from the different levels are merged. The managed policy `CLAUDE.md` can't be excluded.

#### Importing files with the `@path` syntax

A `CLAUDE.md` can include other files with the `@path/to/file` syntax. The imported files are loaded into the context at startup, together with the `CLAUDE.md` that references them. The rules, verified against the documentation as of December 22, 2026, are these:

- paths can be relative or absolute; relative ones start from the **file that contains the import**, not from the working directory;
- an imported file can import others, up to **four hops**;
- a path with spaces needs a backslash before each space (`@Design\ Docs/api.md`); in quotes it isn't imported;
- on Windows you write paths with forward slashes (`@C:/Users/me/docs/api.md`): with backslashes the file isn't loaded;
- imports inside code spans and code blocks are ignored: to mention a path without importing it, wrap it in backticks.

A project import that points **outside the working directory**, for example into the home folder, is considered external. The first time, Claude Code shows you the list of files and asks for approval. If you refuse, the imports stay disabled and the request doesn't come back. The protection is there because in a shared project someone else may have committed those files. Imports in your user files, such as `~/.claude/CLAUDE.md` and `~/.claude/rules/`, are loaded without confirmation.

```markdown
Project overview in @README.md, npm commands in @package.json.

# Additional instructions
- Git workflow: @docs/git-instructions.md
```

Be careful: imports organize a long file, but they **don't reduce its cost in context**, because everything is loaded at startup. To save tokens use the rules with `paths:` described below.

Imports are handy for sharing instructions with other harnesses. Write a `CLAUDE.md` that contains `@AGENTS.md`, followed by just the Claude-specific instructions, and maintain a single common file (see [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents)).

#### Modular rules: `.claude/rules/` and `~/.claude/rules/`

In larger projects you can split the instructions into several Markdown files inside `.claude/rules/`, one per topic (`testing.md`, `api-design.md`). Claude Code reads the subfolders too, for example `frontend/` or `backend/`.

A rule without frontmatter is loaded at startup, with the same priority as `.claude/CLAUDE.md`. With the `paths:` field in the YAML frontmatter it becomes **conditional**. It enters the context only when Claude reads, writes or edits a file that matches one of the glob patterns:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API rules

- Every endpoint validates its input
- Use the standard error response format
```

`paths` is the only field Claude Code reads in a rule; the others are ignored without errors. It accepts a YAML list or a comma-separated string. With braces you indicate several extensions in a single pattern (`src/**/*.{ts,tsx}`). It's the most effective tool for keeping the main `CLAUDE.md` short: instructions about one part of the codebase don't weigh on the other sessions.

Personal rules, valid across all projects, go in `~/.claude/rules/`. Claude Code loads them before the project ones, but neither set prevails. If they contradict each other, Claude may follow either one.

The project folder supports symbolic links, useful for sharing rules across several repositories. But a link that points outside the working directory counts as an external import. The linked rules are loaded only after approval, and only if they don't have the `paths:` field. For personal rules the simplest route is still `~/.claude/rules/`.

### 7.6 Karpathy's lesson and Forrest Chang's four rules

On January 26, 2026 Andrej Karpathy, cofounder of OpenAI and former AI director at Tesla, published on X [a thread](https://x.com/karpathy/status/2015883857489522876) that has been widely quoted. He said that in a few weeks his work had flipped. Before, he wrote 80% of the code by hand and left 20% to agents, now it was the other way around. He called it *"easily the biggest change to my basic coding workflow in 2 decades of programming"*.

The most useful part is the diagnosis. Models no longer make syntax errors, but *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*. They get the concepts wrong, like a junior developer in a hurry.

#### The diagnosis: three recurring flaws

Karpathy describes three flaws:

- **Silent assumptions.** Models decide on your behalf and don't check (*"they make wrong assumptions on your behalf and just run along with them without checking"*). They don't ask for clarification and don't point out inconsistencies.
- **Chronic over-engineering.** They complicate code and APIs, add abstractions and don't clean up the dead code they generated.
- **Unrequested changes.** They change or remove code and comments they "don't like" while working on something else.

The most quoted advice in the thread is a single sentence: *"Don't tell it what to do, give it success criteria and watch it go"*. Give Claude verifiable success criteria and let it iterate until it meets them.

#### Forrest Chang's file and the four rules

The next day Forrest Chang (real name Jiayuan Zhang, founder of the startup Multica) turned the diagnosis into a 65-line `CLAUDE.md`. It's in the [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) repository, which collected about 5,800 stars on the first day and has about 243,000 as of December 22, 2026. Many people call it "Karpathy's CLAUDE.md", but the file is Chang's. Karpathy has never publicly endorsed it.

The four rules, with the original wording from the file:

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*): state your assumptions, present the alternative interpretations instead of silently picking one, stop and ask when something is unclear.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*): no unrequested features, no abstractions for code used only once; if two hundred lines could have been fifty, rewrite them.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*): no drive-by refactoring; remove the imports and functions orphaned by your own changes, but not dead code that was already there.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*): turn vague requests into verifiable goals. "Add validation" becomes "write the tests for invalid inputs, then make them pass".

Chang's file doesn't describe the project: it contains only **constraints** on Claude's behavior. It's also short, so it costs very little context. Too many rules, on the other hand, dilute one another, as I explain in [chapter 8](08-context.md#8-context-management).

Use it as a base to adapt to your project, alongside the descriptive sections seen in 7.2 and not in their place. The four rules say *how* the agent works. Stack, commands and architecture are things only you can provide.

#### Two methodological notes

The first is about numbers. Percentages with no methodology or primary source circulate about the file, such as errors reduced "from 40% to 3%": ignore them.

The second is about effectiveness. A `CLAUDE.md` softens tendencies that come from the model's training, but it doesn't eliminate them. You still have to review what the agent produces.

Back in [March 2025](https://x.com/karpathy/status/1899876370492383450) Karpathy observed that almost all technical documentation is written for people clicking through HTML pages, while *"99.9% of attention is about to be LLM attention"*. He proposed that every project have a single Markdown file designed for a model's context window. `CLAUDE.md` applies the same idea to project instructions.

---

### 7.7 Auto Memory: what it is and what changes

Without persistent memory every session starts from zero, and the correction you give today has to be repeated tomorrow. With Auto Memory Claude notes the corrections that will be useful to it and reapplies them in later sessions.

Claude doesn't save something at every session: it judges whether the information will be useful in future conversations. The documentation, as of December 22, 2026, distinguishes four types of memories, recorded in the `type` field of each file's frontmatter:

- `user`: your role, your skills and your working preferences;
- `feedback`: the corrections you give Claude and the approaches you confirm;
- `project`: work in progress, deadlines and decisions that Claude can't derive from the code or from the git history;
- `reference`: where to find information external to the project, such as an issue tracker or a dashboard.

Claude **doesn't save** what it can derive from the codebase, such as architecture, file paths and bug fixes. Nor does it save what is already written in your `CLAUDE.md` files.

You can also ask it to remember something specific: "remember that the API tests require a local Redis instance". The note ends up in Auto Memory. To add it to `CLAUDE.md` you have to ask for that explicitly or edit the file yourself.

> **Concrete example.** You work on a PHP codebase that uses `snake_case` for function names, but Claude proposes `camelCase`. You correct it, and Auto Memory notes the convention. In the next session Claude can propose `snake_case` without you repeating it.

### 7.8 Requirements and enabling

- **Minimum version**: Claude Code 2.1.59. Check with `claude --version` and update if necessary.
- **Default state**: active, you don't have to do anything.
- **Management command**: `/memory` lists `CLAUDE.md`, `CLAUDE.local.md` and the other memory locations, user and project. It also shows files not yet created: if you select one, it creates it. From here you turn Auto Memory on or off and open the memories folder. To find out which files were loaded at startup, use `/context all` instead.
- **Persistent disabling**: the `/memory` switch saves the `autoMemoryEnabled` key in the user settings (`~/.claude/settings.json`). To turn the feature off in a single project, set the same key in that project's settings:

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Disabling via env**: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` turns the feature off for the single session, useful in CI/CD. Watch out for the value `0`: it doesn't mean "don't disable" but "force on", even when `autoMemoryEnabled: false` would turn it off.
- **Moving the folder**: `autoMemoryDirectory` saves the memories to a path of your choice, for example a synchronized or encrypted folder. It accepts an absolute path or one that starts with `~/` and works in any scope (user, project, local, policy or `--settings`). If it comes from a repository's settings, the same workspace trust rule applies as for hooks.

### 7.9 Where memories live

Standard path:

- **Linux/macOS**: `~/.claude/projects/<project>/memory/`
- **Windows**: `C:\Users\<your-user>\.claude\projects\<project>\memory\`

The `<project>` segment comes from the **Git repository**: all the worktrees and subdirectories of the same repo share the same memory. Outside a Git repo, the root of the working directory is what counts.

Be careful: what counts is the local repository, not the remote's URL. Two clones of the same project in different paths have separate memories. To share them, point them to the same folder with `autoMemoryDirectory` in `settings.json`. The memory stays on your machine in any case: it isn't synchronized between computers or cloud environments.

As of v2.1.234 you can also choose the name of the `<project>` folder yourself, by setting `CLAUDE_CODE_PROJECT_DIR_NAME` alongside `CLAUDE_CONFIG_DIR`. All the projects started with that configuration then share a single memory. Remember that with `CLAUDE_CONFIG_DIR` the instructions in `~/.claude` are no longer loaded (section 7.5).

The periodic transcript cleanup, controlled by `cleanupPeriodDays`, doesn't touch memories. They stay until you or Claude edit or delete them.

### 7.10 Anatomy of the memory folder

Inside `memory/` there is an **index**, accompanied by one file for each memory (the topic files).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← index (one line per memory)
├── user_role.md           ← one memory
├── feedback_testing.md    ← one memory
└── ...                    ← other topic files created by Claude
```

- **`MEMORY.md`** is the index and it's loaded at every session, but only the **first 200 lines** or the **first 25 KB**, whichever threshold comes first. When the file gets close to the limit, Claude Code reminds Claude to shorten it: one line per entry, details in the topic files, obsolete entries merged or removed. If it goes over, the write succeeds but Claude receives an error asking it to rewrite the index. As of v2.1.354 you see it too, with a warning at startup and a line in `/status`.
- **Topic files** (`user_role.md`, `feedback_testing.md`, etc.) aren't loaded at startup. Claude reads them on demand, when it needs the information, so they can be long without filling the context.

When Claude writes a memory with YAML frontmatter, Claude Code records the time in the `modified` field (as of v2.1.214). That way both you and Claude can tell how recent a piece of information is.

`CLAUDE.md`, on the other hand, is read in full at startup (up to 4 MiB; a larger file is skipped). For the `CLAUDE.md` files in subdirectories and rules with `paths:` the limit is lower. It's 150,000 characters with recent 1M-token models, 40,000 with a 200K window. Beyond that threshold Claude receives only the beginning of the file.

### 7.11 Auto Memory and subagents

Subagents (see chapter 12) don't receive the main session's Auto Memory. Forks are the exception: they inherit the parent's conversation. A subagent can, however, have a memory **of its own**: you enable it with the `memory` field in the frontmatter of its definition. The value decides the scope and the folder:

- `user`: `~/.claude/agent-memory/<agent-name>/`, for what the subagent has to remember across all projects;
- `project`: `.claude/agent-memory/<agent-name>/`, for project knowledge that can be shared through git;
- `local`: `.claude/agent-memory-local/<agent-name>/`, for project knowledge not to be versioned.

With memory on, the subagent receives the instructions for managing it and the first 200 lines (or 25 KB) of its `MEMORY.md`. Claude Code also enables the Read, Write and Edit tools for it. It's useful for recurring tasks: a code review agent, for example, learns over time the style you prefer. If Auto Memory is off, the `memory` field has no effect.

The `omitClaudeMd` field (as of v2.1.271) does the opposite. With the value `true` the subagent starts without the user, project and local `CLAUDE.md` files; the managed policy ones remain. It's useful when the delegation prompt already contains everything.

### 7.12 When to disable it

Auto Memory files stay on your computer (see [section 7.9](#79-where-memories-live)). But when a session loads them, their content travels to the API together with the rest of the conversation.

Whether your data is used for training doesn't depend on Auto Memory but on your account. For the Free, Pro, Max and Ultra plans the privacy setting decides. For the commercial plans (Team, Enterprise, API and third-party platforms) Anthropic states that it doesn't train its generative models on code and prompts sent to Claude Code. The exception is anyone who joins programs such as the Development Partner Program (*Data usage* page of the documentation, as of December 22, 2026).

So disabling it is mainly about local control, in three cases:

- **Codebases with sensitive data**: if real data appears in chat (PII, secrets, clinical data), it's better not to leave traces of it in a file. It could end up in a backup or be read by someone with access to the machine.
- **Regulated projects**: in healthcare, finance or GDPR contexts, some corporate policies prohibit persistent memory outside controlled systems.
- **Exploratory sessions**: you're trying an approach you may abandon and you don't want Claude to propose it again in the future as if it were a rule.

When in doubt, start with the feature on and disable it per session or per project when needed.

### 7.13 CLAUDE.md vs Auto Memory: when to use what

| **Aspect** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Who writes it | You | Claude |
| What it contains | Instructions and rules | Learnings and patterns that emerged while working |
| Scope | Project, user, organization | Per repository (a single folder, shared between worktrees) |
| Loaded in session | Always, in full (those in subdirectories on demand) | `MEMORY.md` always (first 200 lines or 25 KB), topic files on demand |
| Typical content | Stack, conventions, commands, hard rules | Recurring build commands, style nuances, already-corrected errors |

Put the **hard rules** in `CLAUDE.md` and leave to Auto Memory the nuances that emerge while working. If a memory is important and stable, **promote it**: move it to `CLAUDE.md` by hand. There is a technical reason. As of v2.1.348 `MEMORY.md` is no longer presented to Claude as instructions to follow to the letter. The CHANGELOG points to `CLAUDE.md` as the place for strict rules.

> There is also **`CLAUDE.local.md`**. You write it yourself, like `CLAUDE.md`, but it applies only to your local copy, and Claude reads it last in its directory. It's for personal preferences on a shared project: the URL of your sandbox, test data, paths to local tools. Three cautions:
>
> - **git**: it isn't excluded automatically, add it to `.gitignore` by hand (with `CLAUDE_CODE_NEW_INIT=1`, the personal option of `/init` does it for you);
> - **worktrees**: if git ignores it, the file exists only in the worktree where you created it. To share personal instructions between worktrees, import a file from the home folder (`@~/.claude/project-instructions.md`);
> - **`AGENTS.md`**: if the project relies on `AGENTS.md`, the presence of `CLAUDE.local.md` makes Claude stop reading it. To avoid this, set **Project instructions** to `claude-md-and-agents-md`.

**Community alternative: `claude-mem`.** It's a plugin (see ch. 14) that tackles the same problem in another way. It automatically records tool calls and has a second agent summarize them. It saves everything in a local SQLite database, with semantic and keyword indexes. It's useful if you work across many sessions and want to be able to ask "have we already solved this?".

The license is Apache 2.0 (as of December 22, 2026). Before installing it, consider three things:

- a local HTTP service keeps listening;
- anonymous telemetry and automatic updates are on by default (you can turn both off);
- the storage is binary and can't be versioned in git.

I would start with the native system, and consider `claude-mem` only if you really need to search past sessions. The link to the repo is in Appendix B.

---

> ← [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) | [Index](README.md) | [8. Context management](08-context.md) →
