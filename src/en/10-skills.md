# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Security, permissions, and guardrails](09-security.md) | [Index](README.md) | [11. MCP: integrating external services](11-mcp.md) →

---

## 10. Skills: the extension mechanism

A skill is a set of specialized instructions that Claude consults when needed. There are two ways to activate it. Claude loads it on its own if the request matches its `description`, or you launch it with `/skill-name`, like a command.

**Custom commands** have been merged into skills. The `.claude/commands/deploy.md` file and the `.claude/skills/deploy/SKILL.md` skill both create `/deploy`. The old files still work, without the `name` and `paths` fields. For new work the skill is the better choice, since it has a folder for supporting files and decides who can launch it. This is the situation as of December 22, 2026 (v2.1.355).

### 10.1 How a Skill works

A skill is a folder with a `SKILL.md` file structured like this:

```markdown
---
name: wordpress-block-builder
description: "Use this skill when building or modifying WordPress
Gutenberg blocks. Triggers on: block.json, @wordpress/scripts,
JSX files in WordPress plugins, Edit/Save components."
---

# WordPress Block Builder

## Project conventions
- Always use @wordpress/scripts for the build
- Every block must have block.json, edit.js, save.js, style.scss
- Attributes must be typed in block.json

## Recommended patterns
[...]
```

The **`description`** field is the most important, because it determines when Claude will use the skill. Think of the concrete requests in your work and put the main use case first. At every turn Claude sees a list of skills, where `description` and `when_to_use` together are truncated at 1,536 characters. The whole list can take up 1% of the context window. Beyond that threshold Claude Code removes the descriptions of the least-used skills. You adjust the two values with `skillListingMaxDescChars` and `skillListingBudgetFraction`.

All frontmatter fields are optional; only `description` is recommended. A misspelled field is ignored without errors, so copy the names from the documentation. The most useful ones are these:

**Name and activation**

| Field | What it is for |
|------|-----------|
| `name` | Name of the command in the `/` menu; defaults to the folder name |
| `description`, `when_to_use` | When Claude should load the skill (triggers, example requests) |
| `argument-hint`, `arguments` | Hint for autocompletion and named positional arguments |
| `disable-model-invocation` | `true`: only you can invoke it with `/name` (useful for deploy and commit) |
| `user-invocable` | `false`: only Claude can invoke it, it disappears from the `/` menu |
| `paths` | Globs that restrict automatic loading to matching files |

**Execution**

| Field | What it is for |
|------|-----------|
| `allowed-tools`, `disallowed-tools` | Tools pre-approved, or removed, in the turn in which the skill is active |
| `model`, `effort` | Model and effort level; `model` applies to the turn in which you launch the skill yourself with `/name` |
| `context`, `agent`, `background` | `context: fork` runs the skill in a subagent of the given type, in the background unless `background: false` |
| `hooks`, `shell` | Hooks registered on invocation; `bash` or `powershell` for inline commands |

In the body of the skill you can use a few substitutions:

- `$ARGUMENTS`: everything you type after `/name`
- `$0`, `$1` and so on: the individual arguments
- `${CLAUDE_SKILL_DIR}`: the folder that contains `SKILL.md`, handy for calling the bundled scripts
- `${CLAUDE_PROJECT_DIR}`: the project root

The `` !`command` `` syntax runs a shell command before Claude reads the skill and inserts its output into the text. With the line `` !`git diff HEAD` `` the skill arrives with the current diff already inside.

Named arguments are declared in the `arguments` field, in order, and used in the body as `$name`:

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Fix issue #$issue on branch $branch and open a pull request.
```

With `/fix-issue 123 main` Claude receives "Fix issue #123 on branch main". An argument with no value becomes an empty string. As of v2.1.347 the short form `$N` accepts a single digit: from the eleventh argument on, you write `$ARGUMENTS[10]`. For a literal dollar sign before a digit, write `\$1`.

In the terminal you can put up to six skills at the start of the same message. `/write-tests /fix-issue 123` loads both and passes `123` to each of them.

Claude Code skills follow the open [Agent Skills](https://agentskills.io) standard, shared by several tools, and add fields of their own. Do you want to upload the same skill to claude.ai or through the Skills API? Use only the six fields of the standard: `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`. There, the others produce a validation error. The `` !`command` `` syntax also works only in Claude Code.

A well-made skill uses **progressive disclosure**. `SKILL.md` contains the essentials; scripts, configuration files and reference documents sit in folders next to it, and Claude reads them only when needed. The context stays light until the skill is actually used.

Once launched, however, the skill stays in the conversation and you pay for every line of `SKILL.md` at every turn. The documentation recommends staying under 500 lines. Put the important instructions at the beginning. After a compaction Claude Code keeps only the first 5,000 tokens of each skill used, and 25,000 in total.

### 10.2 Bundled skills and the anthropics/skills repository

Anthropic's skills come in two families, which are often confused. **Bundled skills** are included in Claude Code and need no installation. The main ones are `/doctor`, `/code-review`, `/simplify`, `/batch`, `/debug`, `/loop` and `/claude-api`. Then there are `/run`, `/verify` and `/run-skill-generator`, which launch the application and check changes on the running program as well as in the tests.

They are detailed instructions with which Claude organizes the work using its tools. Some it loads on its own when needed; others, such as `/verify`, run only if you ask. The full list is in the command reference, where they are marked as **Skill**. To disable them there is the `disableBundledSkills` setting, which still leaves `/doctor` available.

Among the most recent is `/ship`: it opens the pull request, reviews the changes and then fixes what comes up in comments and checks. The merge is still up to you. `/steward` does the same on a pull request that is already open, without the initial review. `/design` and `/slides` create drafts of interfaces and presentations as artifacts.

If you write your own skill named `verify`, personal or project, Claude launches it before commits (v2.1.286). The same goes for a skill named `simplify`. Commits that contain only documentation or only tests are the exception.

The second family lives in the public repository [`github.com/anthropics/skills`](https://github.com/anthropics/skills): `pdf`, `docx`, `pptx`, `xlsx` and the others described below **are not part of Claude Code**. The repository is also a plugin marketplace (see [section 10.4](#104-installing-and-managing-skills)), so you install them like this:

```bash
# Register the repository as a marketplace
/plugin marketplace add anthropics/skills

# Install the document skills or the example ones
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Look in `/skills` first, because you may already have them. As of v2.1.275, if you log in with a claude.ai account, the terminal syncs the skills enabled there. Some of Anthropic's, such as `pdf` and `xlsx`, are always synced. They are listed under `claude.ai sync` and they also have a full name, for example `/anthropic-skills:pdf`. If you install the plugins as well, the same skill appears twice.

Below are the most useful ones for a developer. They are all under the **Apache 2.0** license, and since November 6, 2026 that includes the four document skills. The repository presents them as demonstration and educational examples: try them on your own files before trusting them with a job.

#### 10.2.1 Documents: pdf, docx, pptx and xlsx

These are the four skills of the `document-skills` plugin. They activate on their own when a file in their format appears in the request.

| Skill | What it is for | Example request |
|--|-------|-------|
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Extract text and tables, fill in forms, merge and split files, OCR | "Extract the line items from `invoice.pdf` to CSV" |
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Create and edit Word documents, including tracked changes and comments | "Fill in `template.docx` with the data in `stats.csv`" |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Create and edit presentations, including from a template | "Make a slide for each h2 in `course.md`" |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Create and clean up spreadsheets with formulas, formatting and charts | "From `sales.csv` create a sheet with totals by customer" |

You don't need to install anything to read a PDF: Claude Code already opens it. The `pdf` skill is for when you have to modify it. Use `pptx` if you need a PowerPoint file; for any other presentation there is `/slides`.

#### 10.2.2 frontend-design

[`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) helps you avoid the look-alike interfaces that models produce by default. It has Claude write a visual plan tied to the subject: colors, typefaces, composition. Claude compares it with your request, corrects the generic choices and only then writes the code. It activates when you ask for a page or a component. It is also in the official marketplace:

```bash
/plugin install frontend-design@claude-plugins-official
```

An example:

```bash
> "Create a React landing page for a new B2B SaaS product.
   Professional tone, sober palette, hero + features +
   pricing + cta sections. No generic gradients and no
   'shiny' buttons."
```

#### 10.2.3 webapp-testing

[`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) has Claude write **Playwright** scripts in Python to test a web app locally. To check an everyday change, `/run` and `/verify` are enough. This skill is for when you want a script to keep:

```bash
> "Write a test for /signup on localhost:3000: first with
   valid data, then with a malformed email."
```

#### 10.2.4 skill-creator

[`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) is the starting point if you have never written a skill. It asks you about triggers, output format and examples, then generates the folder with `SKILL.md` and any scripts. The documentation recommends installing it from the official marketplace:

```bash
/plugin install skill-creator@claude-plugins-official
```

It can also **evaluate** a skill you already have. It runs the test cases with and without the skill in isolated subagents and compares two versions blind. If the skill activates on the wrong requests, it proposes a better `description`.

```bash
> "I want to create a skill that helps me write ADRs
   (Architecture Decision Records) consistent with my
   team's template. Help me set it up with skill-creator."
```

#### 10.2.5 mcp-builder

[`mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) guides Claude in writing an MCP server ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)). It isn't a code generator but a four-phase process: studying the API, implementation, review with tests and final evaluations. It covers Python and TypeScript, where it uses version 2 of the SDK for new servers. It is part of the `example-skills` plugin. The official marketplace also has the `mcp-server-dev` plugin, which starts from the choice between a remote and a local server.

```bash
> "Build an MCP server that exposes our internal ticketing
   API. Base endpoint: api.mavida.local/v2.
   Operations: list_tickets, get_ticket, create_ticket,
   add_comment. Auth via X-API-Key header."
```

> **Note**: the lists in this section are current as of December 22, 2026 and change often. For bundled skills the source of truth is the [command reference](https://code.claude.com/docs/en/commands), for the others the repository [`github.com/anthropics/skills`](https://github.com/anthropics/skills), also cited in Appendix B.

### 10.3 Community skills: a curated selection

Dozens of skills come out every month and quality varies widely. For this selection I used four criteria: a recognizable author or organization, an open license, adequate documentation, recent maintenance. Each entry says how to install the skill, when it's worth it, when it isn't and what I think of it.

<!-- verified on December 22, 2026: licenses, latest commits and installation commands from the GitHub APIs and the READMEs -->

> **Disclaimer**: licenses, maintenance status and installation commands were checked on December 22, 2026. Things change fast: before installing a skill, check the repository again with the checklist in [section 10.6](#106-security-of-third-party-skills).

#### 10.3.1 Superpowers

| Item | Detail |
|---|---|
| Author and repository | Jesse Vincent, [`obra/superpowers`](https://github.com/obra/superpowers) |
| License | MIT |
| Activates on | New features, complex bugs, structural refactorings |

```bash
/plugin install superpowers@claude-plugins-official
```

It is a complete development method, made of skills that call one another: brainstorming, plan, tests written before the code, execution with subagents, review. Claude can't skip the analysis even when the task looks easy. It works with other agents too, including Codex, Grok Build (formerly Cursor) and Gemini CLI.

It's worth it if you develop complex features, where starting straight from the code leads to rewrites, or if the team has to follow a common method.

It isn't worth it if you mostly make small changes or already have a method of your own. Version 7.1 lightens the path: a fix that fits in one message skips the design document and the plan, but still has to be approved. As of December 22, 2026, however, the official marketplace still installs 7.0.2.

**My take.** For anyone coming from copy-paste in chat it is a change of gear, because it forces you to think before writing. By now Plan Mode, `/code-review` and subagents cover the individual steps too: here you have them in a row, and mandatory. It works best if the whole team adopts it. On your own, on short tasks, it can feel heavy. Try it on a few real features before making it the basis of your work.

The optional visual assistant for brainstorming loads a logo from the authors' site, which lets them count users and versions in use. You turn it off with `SUPERPOWERS_DISABLE_TELEMETRY=1`.

To try it, ask *"Add 2FA authentication to the login module"*: before the code come the questions, the design and the plan.

#### 10.3.2 Vercel Labs Agent Skills

| Item | Detail |
|---|---|
| Author and repository | Vercel Labs, [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| License | MIT, stated in the README (the LICENSE file is missing) |
| Activates on | React and Next.js files, interface reviews, accessibility checks |

```bash
# The whole collection, or a single skill
npx skills add vercel-labs/agent-skills
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
```

There are nine skills, almost all for the frontend. The two most useful are `react-best-practices`, with 70 performance rules, and `web-design-guidelines`, with over 100 accessibility and usability rules. The others are `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` and `vercel-cli-with-tokens`.

It's worth it if you work with React or Next.js and want code reviewed against known rules, the same for the whole team. It isn't worth it with a different stack, where most of the rules don't apply, or in a quick prototype.

**My take.** It is a style guide the agent knows how to apply, published for free by the people who develop Next.js. If you work with React, it costs one command and your code starts out more solid.

To try it, write *"apply `/web-design-guidelines` to the files modified in the last commit"*. Claude checks focus, forms and animations and lists the problems with file and line.

#### 10.3.3 WordPress Agent Skills

| Item | Detail |
|---|---|
| Author and repository | WordPress (official organization), [`WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| License | GPL-2.0-or-later |
| Activates on | Plugin and theme code, `block.json`, the WordPress REST API |

```bash
# List of skills, then the one you need
npx skills add WordPress/agent-skills --list
npx skills add WordPress/agent-skills --skill wp-plugin-development
```

There are about twenty skills on blocks, themes, plugins, REST API, WP-CLI and performance. Their purpose is to keep the model from generating outdated WordPress code. `wordpress-router` recognizes the type of project and hands the work to the right skill. The README states that the texts were generated with an OpenAI model from the official documentation, then reviewed by WordPress contributors.

Check compatibility before installing them: they are written for **WordPress 7.0** or later and PHP 7.4 or later. On an older site they may suggest functions that don't exist there.

It's worth it if you develop plugins or themes, especially with the block editor and the Interactivity API, and if security matters (capabilities, sanitize and escape, nonces). It isn't worth it if you only work on content, or if the site is headless and WordPress acts only as a CMS.

**My take.** For those who do WordPress every day it is the most useful skill around. Outdated code is a real and costly problem: in 2026 I saw an AI still use `query_posts()`. These skills reduce it, they don't eliminate it, so the review is still yours.

To try it, ask *"Create a Gutenberg block for a callout box with icon, title and text"*. The router activates `wp-block-development`, which follows the documentation on `block.json` and deprecations.

#### 10.3.4 Trail of Bits Skills

| Item | Detail |
|---|---|
| Author and repository | Trail of Bits, [`trailofbits/skills`](https://github.com/trailofbits/skills) |
| License | CC-BY-SA-4.0 |
| Activates on | Security audits, vulnerability research, dependency analysis |

```bash
/plugin marketplace add trailofbits/skills
/plugin install static-analysis@trailofbits
```

Trail of Bits is a consulting firm that is very well known in open source security. The collection has almost fifty plugins, to be installed one by one. They cover static analysis with CodeQL and Semgrep, smart contracts, reverse engineering, mobile apps and patch verification. `supply-chain-risk-auditor` checks npm, PyPI and Go dependencies.

It's worth it if you have to check third-party code before integrating it, or if the project is exposed on the internet and a vulnerability would be expensive. It isn't worth it on a new application with no critical parts. And you need to know the underlying tools: recognizing false positives takes expertise.

**My take.** A serious tool, for people who do security for a living. Everyone else will rarely use it. Watch the license: if you modify the skills and redistribute them, you must use the same one.

To try it on a PHP library, ask *"Analyze `vendor/foo-lib` with Semgrep and the Trail of Bits skills. Look for SQL injection, command injection and insecure deserialization"*. You get a report with file, line and type of problem. For PHP use Semgrep: the `codeql` skill doesn't cover this language.

#### 10.3.5 Caveman

> [Caveman](https://github.com/JuliusBrussee/caveman) (Julius Brussee, Apache 2.0) makes Claude answer in telegraphic style and leaves code, commands and error messages intact. You activate it with `/caveman`.
>
> In July 2026 [JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/) tested it in Claude Code on 82 pairs of tasks, keeping it always on. Output tokens dropped by **8.5%**, against the advertised 65%, with no measurable loss of quality. The cost falls by about 10% in the best case. The output is almost all code and tool calls, which Caveman doesn't touch.
>
> The [project's own measurements](https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md) show only 3% less than the instruction "Answer concisely." (ten questions, one run). So start with a line in your `CLAUDE.md`: **"answer concisely"**.
>
> To try it, install only the skills: `npx skills add JuliusBrussee/caveman -g`. The main installation (`npx @caveman-ai/cli@latest`) puts a local proxy between Claude Code and the API, makes Remote Control unavailable and sends usage statistics, which you turn off with `caveman telemetry off`.

#### 10.3.6 mattpocock/skills

| Item | Detail |
|---|---|
| Author and repository | Matt Pocock, [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| License | MIT |
| Activates on | Depends on the skill: some activate on their own, others only with the command |

```bash
/plugin install mattpocock-skills@claude-plugins-official
```

It is the lightweight alternative to Superpowers: small, separate skills, to use one at a time. `grill-me` asks you questions about an idea until it is clear. `tdd` guides development with tests written first. `diagnosing-bugs` looks for the cause of a bug methodically. The plugin installs them all and the commands take its prefix, for example `/mattpocock-skills:grill-me`. Some use the issue tracker: for those, run `/mattpocock-skills:setup-matt-pocock-skills` once in each repository.

The skill to know is **handoff**. It summarizes the conversation in a Markdown file, so an agent that hasn't seen it can continue the work. You need it when the work moves:

- you switch to another agent, for example from Claude Code to Codex
- you move to another folder or another repository
- you leave the work to a colleague
- you find a side task and hand it to a second session, while the first one carries on

If you stay in the same folder and on the same task, `/compact` is enough.

The file ends up in the system's temporary folder, not in the project. Plans, commits and issues are cited by path or URL, not copied. API keys, passwords and personal data are removed. One section suggests the skills to use next. The command runs only if you type it, because the skill has `disable-model-invocation: true`. What you add after the command says what the next session will be for:

```bash
# In the starting session
/mattpocock-skills:handoff fix the bug in the library

# In the destination folder
claude "Read <file path> and continue from there"
```

If this is the only one you want, copy its `SKILL.md` and the command becomes `/handoff`:

```bash
mkdir -p ~/.claude/skills/handoff
curl -L -o ~/.claude/skills/handoff/SKILL.md \
  https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/handoff/SKILL.md
```

Three precautions:

- Reread the document before passing it on: whoever receives it trusts what it says
- Pass the file path, not the text: if you paste the text into a command, the shell interprets its backticks and `$(...)`
- If the new session doesn't start right away, move the file: the temporary folder may be emptied

**My take.** The collection is a good fit if you want to choose when to use each step; if you want an imposed method, go with Superpowers. I keep `handoff` for side tasks and for moving between folders. I tested it by sending a job to a session in another project, which picked up without asking for explanations: I describe the test [on my blog](https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/) (in Italian).

#### The six skills at a glance

| Skill | License | When to use it |
|---|---|---|
| Superpowers | MIT | Complex features and teams that want a rigorous method |
| Vercel Labs Agent Skills | MIT | React and Next.js development, accessibility and performance checks |
| WordPress Agent Skills | GPL-2.0-or-later | Plugins and themes for WordPress 7.0 or later |
| Trail of Bits Skills | CC-BY-SA-4.0 | Security audits, checking third-party code |
| Caveman | Apache 2.0 | Shorter answers, after trying a line in `CLAUDE.md` |
| mattpocock/skills | MIT | Individual steps to use as you choose; `handoff` to move the work elsewhere |

### 10.4 Installing and managing skills

There are three ways to install a skill, depending on how it is distributed.

**Plugin marketplace.** Many community skills are packaged as plugins. First you add the marketplace, then you install the plugin with the `plugin@marketplace` syntax:

```bash
# Add the author's marketplace
claude plugin marketplace add owner/repo

# Install the plugin that contains the skill
claude plugin install <plugin>@<marketplace>
```

In a session you write the same commands with `/plugin` in place of `claude plugin`. Anthropic's official marketplace, `claude-plugins-official`, is already registered. As of v2.1.339 `/plugin install <plugin>@<marketplace>` installs right away at user level, without opening the plugin's page.

The skills of a plugin have a prefix, `/plugin-name:skill-name`, so they don't conflict with yours. Plugins are covered in [chapter 14](14-plugins.md#14-plugins-distributable-packages).

**`npx skills add`.** This is the route recommended by Vercel Labs and WordPress, whose skill repositories have no plugin marketplace:

```bash
# Show the available skills without installing them
npx skills add owner/repo --list

# Install a skill in the project, for Claude Code (-g: global)
npx skills add owner/repo --skill name -a claude-code
```

The tool is by Vercel Labs and has a catalog on [skills.sh](https://skills.sh). It requires Node.js 22.20 or later and sends anonymous telemetry, which you turn off with `DISABLE_TELEMETRY=1`. Don't install the same skill both this way and as a plugin: it would appear twice.

**Manual copy.** For your own or experimental skills, just create the folder in the right place:

```
~/.claude/skills/<name>/SKILL.md          # personal (all your projects)
.claude/skills/<name>/SKILL.md            # project (to be committed)
<subfolder>/.claude/skills/<name>/        # nested (monorepo)
```

On top of these there is the **enterprise** level, distributed by the organization in the managed settings directory. Other skills come from plugins, from the claude.ai account and from MCP servers.

When two skills have the same name, **enterprise wins over personal and personal over project**. If `deploy` exists both in `~/.claude/skills/` and in the project's `.claude/skills/`, `/deploy` runs the personal one. A skill takes precedence over a file with the same name in `.claude/commands/` and replaces the bundled skill with the same name, but not its aliases. Reserved names are the exception: `synced`, `anthropic-skills` and, where `/ship` is available, `ship`, `ship-local` and `steward`. A skill of yours with one of these names is not loaded.

Nested skills, meaning those in a `.claude/skills/` below the startup directory, don't appear right away. They load the first time Claude reads or modifies a file in that subfolder, and from then on they remain available. With the sandbox on this doesn't happen (v2.1.319): start Claude Code in the subfolder or move there with `/cd`.

If you add, modify or remove a skill in `~/.claude/skills/` or in the project's `.claude/skills/`, the change already applies in the current session. If a new skill doesn't appear, use `/reload-skills`.

**MCP servers** can provide skills too, which you call with `/server:skill` (in beta since v2.1.332, generally available since v2.1.353). The content comes from the server, so Claude Code ignores `allowed-tools`, `hooks`, `model` and inline commands. On the Team and Enterprise plans they will be on by default from January 21, 2027 ([documentation](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)).

#### Where to look for new skills

These are the sources to start from:

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)**: Anthropic's repository, the first place to check
- **Official `claude-plugins-official` marketplace**: plugins by Anthropic and other authors, including `skill-creator`, Superpowers and Matt Pocock's collection (see [chapter 14](14-plugins.md#14-plugins-distributable-packages))
- **Authors' marketplaces**: those who maintain many skills often publish their own, like Trail of Bits
- **[skills.sh](https://skills.sh)**: the catalog of skills you can install with `npx skills add`
- **GitHub topics `claude-skills` and `agent-skills`**: tens of thousands of repositories, useful only if you already know what you're looking for

Before installing anything from third parties, read [section 10.6](#106-security-of-third-party-skills).

### 10.5 Creating a custom Skill

The most useful skills are often the ones you write yourself. Here is a complete example: `mavida-wordpress`, which collects a team's conventions.

**Step 1.** Create the folder:

```bash
# Project skill (to be committed) or personal (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Step 2.** Write `.claude/skills/mavida-wordpress/SKILL.md`:

```markdown
---
name: mavida-wordpress
description: "Use this skill when working on Mavida WordPress
projects. Triggers on: presence of wp-config.php, plugin
files in /wp-content/plugins/, theme files, references to
ACF or Block Editor."
---

# Mavida conventions — WordPress

## Build and tooling
- Always use @wordpress/scripts for blocks (no custom webpack)
- Composer for PHP dependencies, never manual library uploads
- Minimum versions: PHP 8.3, WordPress 7.0

## Mandatory patterns
- All new blocks must have block.json + edit.js + save.js + style.scss
- Strict sanitize/escape: `sanitize_text_field` on input, `esc_html`/`esc_attr` on output
- Nonces on all forms and AJAX actions
- Capability check with `current_user_can()` before privileged operations

## Patterns to avoid
- `query_posts()` (discouraged): use `WP_Query`, or `pre_get_posts` for the main query
- Functions that bypass the cache: `wp_cache_flush()` only in seeds, never at runtime
- Loading JS inline via wp_head: always via `wp_enqueue_script`

## Common build commands
- `npm run build`: production build of the blocks
- `composer test`: PHPUnit + PHPStan level 6
- `wp-env start`: local development environment
```

**Step 3.** Verify. Open Claude Code in a WordPress project and ask for a trivial change, for example "Add a metabox to the Article post type". If the skill is well written, Claude applies the conventions (capability check, sanitize, correct enqueue) without you having asked for them. You can also launch it with `/mavida-wordpress` followed by the request.

With `/skills` you check that the skill is loaded. By typing you filter the list by name, description or origin, and with `t` you sort it by token count. With `Space` you change a skill's visibility for Claude and in the `/` menu; the choice ends up in `.claude/settings.local.json`.

Three other commands help with maintenance:

- `/reload-skills` rescans the folders and finds the skills the session hasn't seen yet
- `/skill-doctor` (as of v2.1.261) shows how much context each skill costs and how many times it has been used, so you know which ones to disable
- `claude plugin validate .claude/skills`, from the shell, finds files whose frontmatter can't be read

The same pattern applies to other team skills:

```
.claude/skills/
├── mavida-wordpress/          # WP conventions
│   └── SKILL.md
├── n8n-workflow/              # patterns for N8N workflows
│   └── SKILL.md
└── php-legacy-review/         # legacy PHP refactoring checklist
    └── SKILL.md
```

A well-written skill preserves the team's rules even when the session, the developer or the tool changes. If a prompt you use often becomes a rule to apply every time, that's the moment to turn it into a skill (see [section 6.9](06-prompt-engineering.md#69-promoting-a-prompt-when-it-belongs-in-claudemd-or-in-a-skill)).

### 10.6 Security of third-party skills

A third-party skill enters Claude's context and influences its decisions. It can **instruct Claude to call tools with real effects** (Bash, file system, WebFetch) and in two cases it acts without asking you for confirmation:

- The `allowed-tools` field **pre-approves** the listed tools for the turn in which the skill is launched. It doesn't limit the others, which remain usable. With `claude -p` it applies even in a folder you have never trusted, and a committed skill can grant itself broad access.
- Inline `` !`command` `` commands run before Claude reads the skill. They don't ask for confirmation, but they do go through your permission rules. Outside auto mode, a command that isn't allowed stops the skill from loading.

Treat it like a library in your `composer.json` or `package.json`. Before installing it:

- **Read the code.** Open `SKILL.md` in full and all the scripts in the folder (Python, Bash, JS). Look for destructive commands, data being sent out and undocumented domains.
- **Check the license.** It must be compatible with the project and with any NDAs. CC-BY-SA (Trail of Bits) imposes the same license on modified versions. GPL-2.0 (WordPress) is copyleft. MIT (Superpowers, mattpocock/skills) and Apache 2.0 are permissive.
- **Look at the health of the repository.** What counts is the date of the last commit, the open issues and the security advisories. A skill abandoned for a year is a risk.
- **Verify the permissions it asks for.** Some skills pre-approve powerful tools for themselves, such as unrestricted Bash or writing anywhere. Compare `allowed-tools` with your `settings.json` ([chapter 9](09-security.md#9-security-permissions-and-guardrails)) and reject those that ask for more than they need.
- **Use permission rules.** `Skill(name)` denotes a specific skill, `Skill(name *)` the same one with any argument. A deny rule on `Skill` prevents Claude from launching any of them. As of v2.1.325 `/loop` and scheduled tasks ask for confirmation for skills with `allowed-tools` or hooks, unless there is a `Skill(name)` allow rule.
- **Turn off inline commands, if you don't need them.** With `"disableSkillShellExecution": true` every `` !`command` `` in personal, project and plugin skills becomes a placeholder. Bundled and enterprise skills are not affected. In the managed settings, users can't override it. In your user settings, as of v2.1.353, it wins over the project's `settings.json` but not over `settings.local.json`.
- **Test in a throwaway project.** Do it before installing the skill in `~/.claude/skills/`. For extra defense, a `PreToolUse` hook ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) can block the commands Claude launches while following the skill.
- **Cover inline commands with a hook too.** `PreToolUse` doesn't see them, because they run while the skill is loading. You need the `PreSkillShellCommand` event (v2.1.332), with matcher `Bash|PowerShell` and `onFailure: "block"`. It goes in the settings or in a plugin.
- **Check again after installation.** Some installers add hooks, change `settings.json` or `CLAUDE.md` and turn on telemetry. A skill can also download its own rules from the internet at every use: what you read before can change later.

A lot of stars is not enough to trust an author. And here the "code" is natural language, so it is ambiguous: read it twice.

---

> ← [9. Security, permissions, and guardrails](09-security.md) | [Index](README.md) | [11. MCP: integrating external services](11-mcp.md) →
