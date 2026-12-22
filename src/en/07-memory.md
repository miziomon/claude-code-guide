# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) | [Index](README.md) | [8. Context management](08-context.md) →

---

## 7. Persistent memory: CLAUDE.md and Auto Memory

Claude Code has **two persistent memory mechanisms** that coexist and complement each other: `CLAUDE.md` (a static contract written by you) and Auto Memory (dynamic learnings written by the model). Understanding how they work together is what separates casual use of the CLI from professional use.

The first part of this chapter (7.1-7.6) covers `CLAUDE.md`: what it is, how to generate it, what it contains, project examples, hierarchy on monorepos with imports and modular rules, best practices born in the community. The second (7.7-7.13) covers Auto Memory: the system introduced in v2.1.32 (under the auto-memory name and with the `/memory` command since v2.1.59) in which Claude autonomously notes what it learns from your corrections and reapplies it in subsequent sessions.

The `CLAUDE.md` file in the project root is the **contract** between you and Claude. It is read automatically at every session and provides the persistent context you would otherwise have to repeat every time. It is also the **natural destination for prompts that work and recur**: when you find yourself writing the same instruction in many different sessions, its place is here (see [chapter 6](06-prompt-engineering.md#6-prompt-engineering-writing-effective-prompts) on prompt engineering, in particular the principle of prompt "promotion").

If the repository is already configured for other coding agents with an `AGENTS.md` file, since v2.1.277 Claude Code reads it as project instructions, but by default only when it finds no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory and in those above it. The behavior can be changed from `/config`, under **Project instructions**, for example to have both files read; the comparison between the conventions of the different harnesses is in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

### 7.1 Generating CLAUDE.md with /init

On a new project where `CLAUDE.md` does not yet exist, the fastest way to start is the `/init` command. Launched from the project root, Claude analyzes the codebase (folder structure, `package.json`/`composer.json`/`requirements.txt`, configuration files, README, any tests) and generates a draft `CLAUDE.md` with the detected stack, main commands and inferred conventions.

```bash
# From the project root
claude
> /init
```

The output is a **good starting point**, not a definitive file. It should always be re-read and enriched by hand, for two reasons:

- Claude can infer conventions poorly when the existing code is not uniform (e.g. half the project in camelCase, half in snake_case)
- the **tribal rules** that are not written in the code, such as "we don't use jQuery here", "every endpoint must have a Zod schema" or "tests hit the real database, never mocks", are something Claude cannot make up: you have to add them yourself.

Think of `/init` as scaffolding: it saves you 20 minutes of initial writing, then it is up to you.

If a `CLAUDE.md` already exists, `/init` does not overwrite it but proposes improvements. By setting the environment variable `CLAUDE_CODE_NEW_INIT=1` the command becomes an interactive, multi-phase flow: it asks which elements to set up (`CLAUDE.md` file, skills and hooks), explores the codebase with a subagent, fills the gaps with follow-up questions and presents a proposal to review before writing any file. `/init` also reads the instructions of other tools, such as Cursor rules (`.cursor/rules/` or `.cursorrules`) and Copilot rules (`.github/copilot-instructions.md`), and with the variable set also `AGENTS.md` and the rules of Devin, Windsurf and Cline. For a broader migration there is `/import`, which appends a one-time copy of instruction files such as `AGENTS.md` to the corresponding `CLAUDE.md` and brings along MCP servers, commands, subagents and skills.

### 7.2 What to put in CLAUDE.md

A good structure includes:

1. **Project description**: what it is, who it is for
2. **Technology stack**: languages, frameworks, versions
3. **Code conventions**: naming, patterns, comment style
4. **Main commands**: build, test, lint, deploy
5. **High-level architecture**: key folders, data flow
6. **What NOT to do**: anti-patterns, hard rules

The official documentation also suggests a criterion for deciding *when* to add something: Claude makes the same mistake a second time, a code review catches something it should have known, you find yourself repeating in chat a correction you already gave in the previous session, or a new colleague would need the same context to be productive. Other tips, verified as of October 1, 2026:

- **Length**: the goal is to stay under 200 lines per file, because longer files consume more context and reduce adherence to the instructions. Multi-step procedures belong in a skill, rules that apply to only one part of the codebase belong in a rule with `paths:` (see [section 7.5](#75-hierarchical-claudemd)).
- **HTML comments**: block-level comments (`<!-- notes for maintainers -->`) are stripped before the content enters the context, so they are useful for leaving notes to humans without consuming tokens; those inside code blocks remain.
- **Periodic review**: since v2.1.283 `/doctor prompt-audit` analyzes `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, rules, skills, subagents and output styles looking for instructions written for earlier models, references to nonexistent files or commands and contradictions, and proposes changes that it applies only at your request.
- **Compaction**: a `# Compact instructions` section in the `CLAUDE.md` at the project root indicates what to preserve when the conversation is summarized with `/compact` (see [chapter 8](08-context.md#8-context-management)).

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

Claude Code does not read just one `CLAUDE.md`: it reads **more than one**, in order, from the general to the specific. The files found are **concatenated** in the context and do not override one another: the more specific ones come later, so Claude reads them last, but when faced with contradictory instructions the documentation warns that it may pick one arbitrarily, which is why it pays to keep them consistent. The complete hierarchy, in loading order, is:

1. **managed policy** file: `/Library/Application Support/ClaudeCode/CLAUDE.md` on macOS, `/etc/claude-code/CLAUDE.md` on Linux and WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` on Windows; it is distributed by corporate IT, applies to all users of the machine and cannot be excluded
2. `~/.claude/CLAUDE.md`: **global user rules**
3. `<monorepo-root>/CLAUDE.md`: **monorepo rules**
4. `<project>/CLAUDE.md` or `<project>/.claude/CLAUDE.md`: **single project rules**, shared with the team through git
5. `<project>/CLAUDE.local.md`: **personal preferences for the project** (see section 7.13)

In practice, at startup Claude Code loads the `CLAUDE.md` and `CLAUDE.local.md` files of the working directory and of all the directories above it, ordered from the filesystem root downward; in each directory `CLAUDE.local.md` is appended after `CLAUDE.md`. The files living in **subdirectories** of the working directory, on the other hand, are not loaded at startup: they are loaded **on demand**, when Claude reads a file in that subdirectory. To check what has really been loaded, `/context` is enough, under **Memory files**.

#### Global user rules (`~/.claude/CLAUDE.md`)

This is your personal file, valid for **all projects** you open from this machine. You find it in:

- **Linux/macOS**: `~/.claude/CLAUDE.md`
- **Windows**: `C:\Users\<your-user>\.claude\CLAUDE.md`

You put your **cross-cutting preferences** in there: comment language, response style, tools you always use, things never to do regardless of the project. It is the right place for "I write comments in Italian" or "never propose jQuery solutions if a vanilla alternative exists".

#### What is a monorepo

A **monorepo** is a single Git repository that contains **multiple related projects** instead of having one for each. It is very common in modern development: a company that maintains several WordPress plugins together, or a team that keeps an API, a frontend and a shared library in the same repo.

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

The monorepo-level `CLAUDE.md` captures what is **common**: naming conventions, base stack, orchestrated build commands. The `CLAUDE.md` files of the individual projects cover the **specifics**: rules that apply only to that sub-project.

#### Differences from a single project

When you work on an isolated project (not in a monorepo), the hierarchy shrinks to two levels, user rules plus project rules, and the project's `CLAUDE.md` contains everything that in a monorepo would be spread across two files. There is nothing wrong with this: the hierarchy exists to avoid duplication, not to be mandatory.

#### Practical three-level example

Suppose you develop WordPress plugins and keep your work in a monorepo.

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

When you open Claude Code inside `plugins/access-control/`, it sees all three levels combined: your preferences + monorepo conventions + plugin specifics. You write each rule **once, at the right level**, and reuse it automatically wherever it makes sense.

#### Excluding specific files with `claudeMdExcludes`

In a very large monorepo it can happen that the `CLAUDE.md` files of other teams, located in the directories above yours, contain instructions irrelevant to your work. The `claudeMdExcludes` setting lets you skip them by indicating paths or glob patterns, which are matched against the absolute path of the files; it is best placed in `.claude/settings.local.json`, so that the exclusion stays local to your machine:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

The key can be configured at any level (user, project, local or managed policy) and the arrays of the different levels are merged. The only file that cannot be excluded is the managed policy `CLAUDE.md`.

#### Importing files with the `@path` syntax

A `CLAUDE.md` can include other files with the `@path/to/file` syntax: the imported files are expanded and loaded into the context at startup, together with the `CLAUDE.md` that references them. The rules, verified against the documentation as of October 1, 2026, are these:

- relative and absolute paths are allowed, and relative ones are resolved against the **file that contains the import**, not the working directory;
- an imported file can import others, up to a maximum depth of **four hops**;
- a path with spaces requires a backslash before each space (`@Design\ Docs/api.md`), while a path enclosed in quotes is not imported at all;
- imports inside code spans and code blocks are ignored, so to mention a path without importing it you just wrap it in backticks;
- an import in a project file that points **outside the working directory**, for example into the home folder, is considered external: the first time, Claude Code shows an approval dialog with the list of files and, if you refuse, the imports stay disabled without the request coming back. The protection exists because the files of a shared project may have been committed by others; imports in user files, such as `~/.claude/CLAUDE.md` and `~/.claude/rules/`, are instead loaded without confirmation.

```markdown
Project overview in @README.md, npm commands in @package.json.

# Additional instructions
- Git workflow: @docs/git-instructions.md
```

An important caveat: imports **organize** a long file but **do not reduce its cost in context**, because the imported files are loaded at startup as well. If the goal is to save tokens, the right tool is the rules with `paths:` described below. A typical use of imports is sharing instructions with other harnesses: a `CLAUDE.md` that contains `@AGENTS.md`, followed only by the Claude-specific instructions, lets you maintain a single file common to all tools (see [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents)).

#### Modular rules: `.claude/rules/` and `~/.claude/rules/`

In larger projects the instructions can be split into several Markdown files inside `.claude/rules/`, one topic per file (`testing.md`, `api-design.md`); the folder is explored recursively, so it can be organized into subfolders such as `frontend/` or `backend/`. A rule without frontmatter is loaded at startup with the same priority as `.claude/CLAUDE.md`. With the `paths:` field in the YAML frontmatter, instead, the rule becomes **conditional**: it enters the context only when Claude reads a file that matches one of the glob patterns listed.

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API rules

- Every endpoint validates its input
- Use the standard error response format
```

`paths` is the only frontmatter field that Claude Code reads from a rule (the others are ignored without errors), it accepts a YAML list or a comma-separated string and supports braces to indicate multiple extensions in a single pattern (`src/**/*.{ts,tsx}`). It is the most effective tool for keeping the main `CLAUDE.md` lean, because instructions concerning only one part of the codebase do not weigh on the sessions that do not touch it.

Personal rules valid across all projects on the machine go in `~/.claude/rules/`. Claude Code loads them before the project ones, which therefore appear later in the context, but neither set prevails over the other: if a user rule and a project rule contradict each other, Claude may follow either. The project folder also supports symbolic links, useful for sharing a set of rules across several repositories; a link pointing outside the working directory, however, is treated as an external import and the linked rules are loaded only after the project's external imports have been approved, so the simplest route for personal rules remains `~/.claude/rules/`.

### 7.6 Karpathy's lesson and Forrest Chang's four rules

On January 26, 2026 Andrej Karpathy, cofounder of OpenAI and former AI director at Tesla, published on X [a thread](https://x.com/karpathy/status/2015883857489522876) destined to become one of the most cited texts of the year in the agentic tools community. He recounted having moved, within a few weeks, from a workflow made up of 80% manual writing and 20% agents to one exactly reversed, and called the shift *"easily the biggest change to my basic coding workflow in 2 decades of programming"*. The value of the thread, though, lies not in the enthusiasm, which Karpathy has had in abundance for years, but in the clarity of the diagnosis: the models' mistakes are no longer syntax errors but *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*.

#### The diagnosis: three recurring flaws

The diagnosis identifies three recurring flaws that anyone who has used Claude Code for more than a week will recognize instantly. The first is **silent assumptions**: the models decide something on your behalf and proceed without verifying it (*"they make wrong assumptions on your behalf and just run along with them without checking"*), they do not manage their own confusion, do not ask for clarification and do not surface the inconsistencies they run into. The second is **chronic over-engineering**: they complicate code and APIs, bloat abstractions and do not clean up the dead code they themselves generated. The third is the tendency to **modify or remove code and comments "they don't like"** as a side effect of a change requested elsewhere. The most quoted operational advice of the thread, which turns the usual way of writing prompts upside down, is a single sentence: *"Don't tell it what to do, give it success criteria and watch it go"*, that is, don't tell it what to do, but give it verifiable success criteria and let it iterate until it meets them.

#### Forrest Chang's file and the four rules

The next day, January 27, 2026, the developer known on GitHub as **Forrest Chang** (real name Jiayuan Zhang, founder of the startup Multica) turned that diagnosis into therapy: a single 65-line `CLAUDE.md` file, without a line of executable code, published in the [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) repository. The file encodes Karpathy's observations into four behavioral rules that Claude Code reads at the start of every session, and it has become one of the fastest-growing repositories in GitHub's history: about 5,800 stars on the first day and about 227,000 by the end of October 2026, nine months after publication. A necessary clarification, since half the internet calls it "Karpathy's CLAUDE.md": Karpathy identified the problems, but the file was written by Chang, and Karpathy has never publicly endorsed it.

The four rules, with the original wording from the file:

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*): state assumptions explicitly, present the alternative interpretations instead of silently picking one, stop and ask when something is unclear.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*): the minimum code that solves the problem, no unrequested features, no abstractions for code used only once; if two hundred lines could have been fifty, rewrite them.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*): touch only what is needed, no drive-by refactoring, remove the imports and functions orphaned by your own changes but not pre-existing dead code.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*): turn vague requests into verifiable goals, so that "add validation" becomes "write the tests for invalid inputs, then make them pass".

The reason I discuss it in this chapter is that Chang's file is the most successful example of `CLAUDE.md` understood as a **document of constraints** rather than a description of the project: it explains nothing to the model, it interrupts its default behaviors before they cause damage. Its strength lies in brevity, because 65 lines fit in any context window at negligible cost, whereas the indiscriminate accumulation of rules produces the dilution I discuss in [chapter 8](08-context.md#8-context-management). The right way to use it is not to install it and forget it, but to treat it as a skeleton to adapt to your own project's conventions, alongside the descriptive sections seen in 7.2 and not in their place: the four rules govern *how* the agent works, while stack, commands and architecture remain information that only you can provide.

#### Two methodological notes

Two methodological notes, in the anti-hype spirit of this guide. The first: viral numbers with no methodology and no primary source circulate around the file, such as the supposed reduction of "errors from 40% to 3%"; the rule applied to Caveman in section 10.3.5 holds here too, namely that benchmarks without a method are left where they are, because the file's documented value lies in its spread and in the quality of its synthesis, not in miraculous percentages. The second: a `CLAUDE.md`, however well written, mitigates tendencies that originate at the model's training level but does not eliminate them; the four rules reduce the frequency of unwanted behaviors, they do not remove the need to re-read what the agent produces.

Finally, there is a thread connecting this story to an older insight by Karpathy himself. Already in [March 2025](https://x.com/karpathy/status/1899876370492383450) he observed that almost all technical documentation is still written for humans clicking through HTML pages, while *"99.9% of attention is about to be LLM attention"*, and proposed that every project expose a single Markdown file designed to fit into a model's context window. The `CLAUDE.md` you learned to write in this chapter is exactly that idea turned into daily practice: documentation designed for the reader who will actually consume it, that is, the agent.

`CLAUDE.md` is the **static** half of Claude Code's persistent memory: you write it and it contains the rules. There is also a **dynamic** half that Claude feeds on its own over time: Auto Memory, introduced in v2.1.32, manageable with `/memory` since v2.1.59 and covered in the second part of this chapter.

---

### 7.7 Auto Memory: what it is and what changes

The idea is simple: without persistent memory every session starts from zero, and the correction you give today has to be repeated tomorrow. Auto Memory, the **learning diary** that sits alongside the static contract of `CLAUDE.md`, closes this loop: when one of your corrections recurs, Claude autonomously notes the rule and reapplies it in subsequent sessions.

Claude does not save something at every session: it decides based on an internal criterion, namely whether the information will be useful in future conversations. The documentation, as of October 1, 2026, distinguishes four types of memories, recorded in the `type` field of each file's frontmatter:

- `user`: your role, your skills and your working preferences;
- `feedback`: the corrections you give Claude and the approaches you confirm;
- `project`: work in progress, deadlines and decisions that Claude cannot derive from the code or from the git history;
- `reference`: where to find information external to the project, such as an issue tracker or a dashboard.

Just as useful is knowing what is **not** saved: everything Claude can derive from the codebase, such as architecture, file paths and bug fixes, and everything already written in your `CLAUDE.md` files. If you want it to remember something specific you can also ask explicitly ("remember that the API tests require a local Redis instance"): the note ends up in Auto Memory, while to add it to `CLAUDE.md` you have to ask for it expressly or edit the file yourself. In practice the mechanism works better on recurring patterns than on single occurrences.

> **Concrete example.** You work on a PHP codebase that uses `snake_case` for function names, while Claude initially proposes `camelCase` (the JavaScript-style default). You correct it once, twice, three times, and Auto Memory notes the project convention; by the fourth session, before you even open your mouth, Claude already proposes `snake_case` and the explicit correction is no longer needed: the model has learned.

### 7.8 Requirements and enabling

- **Minimum version**: Claude Code 2.1.59. Check with `claude --version` and update if necessary.
- **Default state**: **active**, you do not have to do anything to enable it.
- **Management command**: `/memory` lists the `CLAUDE.md` and `CLAUDE.local.md` files and the other memory locations of the user and project scopes, including files not yet created (selecting one creates it), lets you turn Auto Memory on or off and opens the memory folder in the editor. To find out which files have actually been loaded in the current session, the right command is `/context`.
- **Persistent disabling**: the `/memory` toggle saves the `autoMemoryEnabled` key in the user settings (`~/.claude/settings.json`); to turn the feature off in a single project, just set the same key in that project's settings:

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Disabling via env**: the environment variable `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` turns the feature off for the single session, which is useful in CI/CD or in one-off sessions; with the value `0`, conversely, it forces it on even when `autoMemoryEnabled: false` or `--bare` mode would disable it. Mind the semantics, which are the opposite of what the name suggests: `0` does not mean "don't disable" but "force on", so set it only when you really want to override the settings.
- **Moving the folder**: the `autoMemoryDirectory` setting lets you save memories to a custom path, for example a directory synchronized with another device via cloud or an encrypted location. It is read from any scope (user, project, local, policy or `--settings`) and accepts an absolute path or one starting with `~/`; when it comes from a repository's settings, Claude Code applies it with the same workspace trust rule used for hooks.

### 7.9 Where memories live

Standard path:

- **Linux/macOS**: `~/.claude/projects/<project>/memory/`
- **Windows**: `C:\Users\<your-user>\.claude\projects\<project>\memory\`

The `<project>` segment is derived from the **Git repository**: all worktrees and subdirectories of the same repo share the same memory directory. Outside a Git repo the root of the working directory is used. Beware, though: the derivation does not go through the remote URL but through the local identity of the repository, so two separate clones of the same project in different paths keep distinct memories. If you need a memory shared between several copies, you can point them to the same folder with the `autoMemoryDirectory` key in `settings.json`; the memory in any case stays local to the machine and is not synchronized between computers or cloud environments.

Since v2.1.234, moreover, the environment variable `CLAUDE_CODE_PROJECT_DIR_NAME`, set alongside `CLAUDE_CONFIG_DIR`, fixes the name of the `<project>` folder regardless of the repository you launch Claude in, so that all projects started with that configuration directory share a single memory. Finally, memories are excluded from the periodic transcript cleanup governed by `cleanupPeriodDays`: they stay until you or Claude modify or delete them.

### 7.10 Anatomy of the memory folder

Inside `memory/` there is not a single file, but an **index** accompanied by **one file per memory** (the topic files).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← index (one line per memory)
├── user_role.md           ← one memory
├── feedback_testing.md    ← one memory
└── ...                    ← other topic files created by Claude
```

- **`MEMORY.md`** is the index. It is loaded **at every session**, but with a double cap: the **first 200 lines** or the **first 25 KB**, whichever threshold is reached first; everything beyond that does not enter the context at startup. It is Claude itself that keeps the index concise, moving detailed notes into the topic files: when the file approaches one of the limits Claude Code reminds it to shorten it (one line per entry, obsolete entries merged or removed), and if it exceeds them the write still succeeds, but Claude receives an error asking it to rewrite the index, because the excess part would be lost at the next load.
- **Topic files** (`user_role.md`, `feedback_testing.md`, etc.) are not loaded at startup: Claude reads them **on demand**, with the normal file tools, when it needs the information. They can be arbitrarily long without saturating the session context.

Since v2.1.214, when Claude writes a memory that begins with a YAML frontmatter, Claude Code records the time of writing in the `modified` field (an ISO 8601 timestamp), so that both you and Claude can judge how recent a piece of information is; the field is added at the next write to files created with earlier versions as well, but never to a file without frontmatter.

This is the **key technical difference from CLAUDE.md**, which is instead always read in full (up to 4 MiB; a larger file is skipped). Auto Memory is designed to **scale**: you can accumulate knowledge over time without paying for it in tokens at every session.

### 7.11 Auto Memory and subagents

Subagents (see chapter 12) do not receive the main session's Auto Memory, with the exception of forks, which inherit the parent's conversation. They can, however, keep a memory of **their own**, separate from that of the main session, enabled with the `memory` field in the frontmatter of their definition; the value sets the scope and therefore the folder:

- `user`: `~/.claude/agent-memory/<agent-name>/`, for what the subagent must remember across all projects;
- `project`: `.claude/agent-memory/<agent-name>/`, for project-specific knowledge that can be shared through git;
- `local`: `.claude/agent-memory-local/<agent-name>/`, for project-specific knowledge not to be versioned.

With memory active, the subagent's system prompt includes the instructions for managing it and the first 200 lines (or 25 KB) of its `MEMORY.md`, and the Read, Write and Edit tools are enabled automatically. It is an option designed for specialized subagents that perform recurring tasks, for example a code review agent that learns the preferred review style over time, without polluting the memory of the general work. If Auto Memory is off, the `memory` field has no effect. A related field, but of the opposite sign, is `omitClaudeMd` (since v2.1.271): set to `true`, it starts the subagent without the user, project and local `CLAUDE.md` files (the managed policy ones remain), and is useful when everything it needs arrives from the delegation prompt.

### 7.12 When to disable it

Auto Memory files stay on your computer and are not synchronized between machines (see [section 7.9](#79-where-memories-live)); their content, however, when loaded into a session enters the context and travels to the API together with the rest of the conversation, like any prompt. Whether the data is used for training does not depend on Auto Memory but on the terms of your account: for the Free, Pro and Max plans the account's privacy setting decides, while for the commercial plans (Team, Enterprise, API and third-party platforms) Anthropic states that it does not train generative models on code and prompts sent to Claude Code, unless you explicitly join programs such as the Development Partner Program (*Data usage* page of the documentation, as of October 1, 2026). Disabling is therefore above all a matter of **local control** in specific scenarios:

- **Codebases with sensitive data**: if fragments of real data (PII, secrets, clinical data) appear in chat, you prefer not to leave traces even in a local file that could be copied for backup, synchronized elsewhere, or read by someone with physical access to the machine.
- **Regulated projects**: in healthcare, finance or GDPR contexts, some corporate policies prohibit any form of persistent memory outside controlled systems. Disabling Auto Memory is the safe choice to remain compliant.
- **Exploratory sessions**: you are experimenting with an approach you will probably abandon and you do not want Claude to learn patterns from a transient solution and then propose them back to you in the future as if they were established rules.

When in doubt, start with the feature active and disable it per session or per project when needed.

### 7.13 CLAUDE.md vs Auto Memory: when to use what

| **Aspect** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Who writes it | You | Claude |
| What it contains | Instructions and rules | Learnings and patterns that emerged while working |
| Scope | Project, user, organization | Per repository (a single folder, shared between worktrees) |
| Loaded in session | Always, in full (those in subdirectories on demand) | `MEMORY.md` always (first 200 lines or 25 KB), topic files on demand |
| Typical content | Stack, conventions, commands, hard rules | Recurring build commands, style nuances, already-corrected errors |

**Recommended pattern**: use `CLAUDE.md` for the **hard rules**, that is, the things you do not want to renegotiate every time, and leave to Auto Memory the **nuances** that emerge while working. If you notice that a learned memory is important and stable, **promote it** by manually transferring it to `CLAUDE.md`. From that moment it is a contractual rule, no longer just an observation that Claude might forget if it revises the file.

> For those who already know the distinction, there is a complementary third way: **`CLAUDE.local.md`**, a manual Markdown file like `CLAUDE.md`, loaded alongside it and read last in its directory. You write it and it is specific to your local copy: it is useful for the personal preferences of a single dev on a shared project (the URL of your sandbox, preferred test data, paths to local tools), without imposing them on the team. Three cautions:
>
> - **git**: it is **not excluded from git automatically**, it has to be added to `.gitignore` by hand (with `CLAUDE_CODE_NEW_INIT=1`, choosing the personal option of `/init` does it for you);
> - **worktrees**: if you work with several worktrees of the same repository, a gitignored `CLAUDE.local.md` exists only in the worktree where you created it, and to share personal instructions between worktrees it is better to import a file from the home folder (`@~/.claude/project-instructions.md`);
> - **`AGENTS.md`**: in a project that relies on `AGENTS.md`, its mere presence makes Claude stop reading `AGENTS.md`, unless you set **Project instructions** to `claude-md-and-agents-md`.

**Community alternative: `claude-mem`.** It is a Claude Code **plugin** (not a single skill: see chapter 14 for the distinction) that tackles the same context-continuity problem with a philosophically opposite approach. Instead of declarative learnings written by Claude into readable Markdown files, `claude-mem` automatically records session transcripts, compresses them semantically via the Anthropic API and indexes them in a hybrid storage (SQLite + FTS5 + Chroma vector DB). The result is an automatic, searchable and opaque memory, useful if you work across many sessions and need cross-session semantic recall of the "have we already solved this?" kind. The system is very mature on the feature front, but carries non-trivial trade-offs: **AGPL-3.0** license (problematic for closed projects), single maintainer, local HTTP worker on port 37777 (an attack surface to evaluate) and the binary nature of the storage, which does not version in git. For the repo link see Appendix B. The book recommends the native system by default; `claude-mem` is worth evaluating only when cross-session search is a concrete need and the trade-offs are consciously accepted.

---

> ← [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) | [Index](README.md) | [8. Context management](08-context.md) →
