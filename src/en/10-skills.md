# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Security, permissions, and guardrails](09-security.md) | [Index](README.md) | [11. MCP: integrating external services](11-mcp.md) →

---

## 10. Skills: the extension mechanism

Skills are specialized "playbooks" that Claude can consult automatically when it detects that a certain type of task is in play. There are two ways to activate them: Claude loads the skill on its own when the request matches its `description`, or you invoke it by typing `/skill-name`, exactly like a command. **Custom commands have been merged into skills**: a `.claude/commands/deploy.md` file and a `.claude/skills/deploy/SKILL.md` skill both create `/deploy` and work the same way; the old files in `.claude/commands/` keep working, but for new work the skill is the better choice, since it adds a folder for supporting files and control over who can invoke it (as of October 1, 2026, CLI v2.1.286).

### 10.1 How a Skill works

A Skill is a folder with a `SKILL.md` file structured like this:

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

The `description` field, which determines **when** Claude will use the skill, is the most important piece: write it thinking of the concrete triggers of your workflow, putting the main use case first. In the listing Claude sees at every turn, the combined text of `description` and `when_to_use` is truncated to 1,536 characters per entry, and the whole listing has a budget equal to 1% of the context window: beyond that threshold Claude Code drops the descriptions of the less frequently used skills.

All frontmatter fields are optional (only `description` is recommended) and a misspelled field is ignored without errors, so it pays to copy the names exactly as they appear in the documentation. The most useful ones in daily work are these:

| Field | What it is for |
|---|---|
| `name` | Name of the command in the `/` menu; defaults to the folder name |
| `description`, `when_to_use` | When Claude should load the skill (triggers, example requests) |
| `argument-hint`, `arguments` | Hint for autocompletion and named positional arguments |
| `disable-model-invocation` | `true`: only you can invoke it with `/name` (useful for deploy and commit) |
| `user-invocable` | `false`: only Claude can invoke it, it disappears from the `/` menu |
| `allowed-tools`, `disallowed-tools` | Tools pre-approved, or removed, in the turn in which the skill is active |
| `model`, `effort` | Model and effort level while the skill is active |
| `context`, `agent` | `context: fork` runs the skill in a subagent of the given type |
| `paths` | Globs that restrict automatic loading to matching files |
| `hooks`, `shell` | Hooks registered on invocation; `bash` or `powershell` for inline commands |

In the body of the skill you can use a few substitutions: `$ARGUMENTS` receives everything you type after `/name`, `$0`, `$1` and so on the individual arguments, `${CLAUDE_SKILL_DIR}` the folder that contains `SKILL.md` (handy for calling scripts bundled with the skill regardless of the current directory) and `${CLAUDE_PROJECT_DIR}` the project root. The `` !`command` `` syntax instead runs a shell command before Claude reads the skill and inserts its output into the text: a `` !`git diff HEAD` `` line delivers the skill with the current diff already embedded.

Named arguments are declared with the `arguments` field and used in the body as `$name`, in the order they appear:

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Fix issue #$issue on branch $branch and open a pull request.
```

With `/fix-issue 123 main` Claude receives "Fix issue #123 on branch main"; a named argument with no value expands to an empty string.

Claude Code skills follow the open [Agent Skills](https://agentskills.io) standard, shared by several tools, and extend it with fields of their own. If you plan to upload the same skill to claude.ai or through the Skills API, limit the frontmatter to the six fields of the standard (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`): the others, on those paths, produce a validation error, and the `` !`command` `` substitution only works in Claude Code.

A well-made skill leverages **progressive disclosure**: the `SKILL.md` file contains only what is essential to activate it; heavier resources (auxiliary Python scripts, configuration JSON, reference documents) live in adjacent folders and are loaded only when Claude decides they are needed, so the skill does not bloat the context until the moment of actual use. Once invoked, however, the content of `SKILL.md` stays in the conversation for the following turns and every line becomes a recurring cost: the documentation recommends keeping the file under 500 lines and moving reference material into separate files.

### 10.2 Bundled skills and the anthropics/skills repository

It is worth distinguishing right away between two families that are often confused. **Bundled skills** are included in Claude Code and available in every session without installing anything: the main ones include `/doctor`, `/code-review`, `/batch`, `/debug`, `/loop` and `/claude-api`, plus the trio `/run`, `/verify` and `/run-skill-generator` for launching the application and verifying changes on the running program rather than on tests alone. They are prompt-based skills, that is, detailed instructions with which Claude orchestrates the work using its tools, and they are invoked like any other skill by typing `/` followed by the name; some Claude loads on its own when relevant, others, such as `/verify`, start only on your request. The full list is in the command reference of the official documentation, where bundled skills are marked as **Skill**; to disable them all there is the `disableBundledSkills` setting.

The second family lives in the public repository [`github.com/anthropics/skills`](https://github.com/anthropics/skills), and this is where `pdf`, `docx`, `pptx`, `xlsx` and the other skills described below belong: **they are not part of Claude Code**. The repository is also a plugin marketplace, so they are installed like this (see also [section 10.4](#104-installing-and-managing-skills)):

```bash
# Register the repository as a marketplace
/plugin marketplace add anthropics/skills

# Install the document skills or the example ones
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

There is one exception to know about: if you log in to Claude Code with a claude.ai account, since v2.1.275 the terminal syncs the skills enabled on the account, and some Anthropic skills such as `pdf` and `xlsx` are always synced; in that case they appear in `/skills` under `claude.ai sync` and can also be invoked by their full name, for example `/anthropic-skills:pdf`.

Below are the eight most relevant skills of the repository, each with reference metadata, an operational description and a concrete usage example. The repository states that the skills are provided for demonstration and educational purposes; many are released under the Apache 2.0 license, while the four document skills (`docx`, `pdf`, `pptx`, `xlsx`) are *source-available*, that is, readable but not open source. The "Invocation" field indicates the typical triggers Claude reacts to by activating the skill.

#### 10.2.1 pdf

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) |
| **License** | Source-available (proprietary) |
| **Invocation** | `.pdf` attachments, requests for extraction/fill/merge on PDF files |

**Extended description.** Creation, text extraction, form filling and merge/split of PDF files. The skill handles field positioning and typing when the user indicates a template and the data to insert. It activates automatically when PDF attachments appear in the conversation or when the user requests operations on this format.

**Usage example.**

```bash
> "Open invoice-2026-04.pdf and extract the rows of the items
   table in CSV format (code, description, qty, amount)"
```

#### 10.2.2 docx

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/docx`](https://github.com/anthropics/skills/tree/main/skills/docx) |
| **License** | Source-available (proprietary) |
| **Invocation** | `.docx` files, requests to generate/modify Word documents from templates |

**Extended description.** Creation and modification of Word documents preserving styles, headings, tables and images. Typical for periodic reports produced from corporate templates, keeping the existing formatting and layout while replacing dynamic content.

**Usage example.**

```bash
> "Open monthly-report-template.docx and fill it with the data
   in stats-april.csv. Replace only the {{...}} placeholders,
   leave the rest of the formatting unchanged."
```

#### 10.2.3 pptx

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) |
| **License** | Source-available (proprietary) |
| **Invocation** | `.pptx` files, requests to generate presentations or slide decks |

**Extended description.** Generation and modification of PowerPoint presentations with layouts, images, tables and shapes. Particularly useful for repetitive slide decks (status meetings, training sessions) generated from outlines in Markdown or JSON.

**Usage example.**

```bash
> "Generate an 8-slide presentation starting from the file
   training-claude-code.md. One slide for each h2 found,
   bullet list of the contents below."
```

#### 10.2.4 xlsx

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) |
| **License** | Source-available (proprietary) |
| **Invocation** | `.xlsx`, `.csv` files, requests for reports / dashboards / pivot tables |

**Extended description.** Excel spreadsheets with formulas, conditional formatting, pivot tables and charts. Suited for quick dashboards, data consolidations and reports that would require a lot of manual setup in a new sheet.

**Usage example.**

```bash
> "Starting from sales-q1.csv generate an xlsx with a 'Data'
   sheet (raw), a 'Pivot' sheet (pivot by customer x month),
   a 'Top10' sheet (top 10 items with a bar chart)."
```

#### 10.2.5 frontend-design

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) |
| **License** | Apache 2.0 |
| **Invocation** | Requests for web pages, React components, HTML layouts, landing pages |

**Extended description.** Guidelines and patterns for producing distinctive UIs that avoid the "generic AI" style (gradients, excessive shadows, pastel palettes). Pushes Claude toward more deliberate typographic choices, palettes and compositions, reducing the tendency toward bland visual defaults.

**Usage example.**

```bash
> "Create a React landing page for a new B2B SaaS product.
   Professional tone, sober palette, hero + features +
   pricing + cta sections. No generic gradients and no
   'shiny' buttons."
```

#### 10.2.6 webapp-testing

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) |
| **License** | Apache 2.0 |
| **Invocation** | Requests to "test" a web app, smoke tests, end-to-end verification |

**Extended description.** End-to-end testing of web applications with Playwright in headless mode. It activates when Claude is asked to test a web app running locally: the skill orchestrates navigation, form filling, assertions and comparison screenshots.

**Usage example.**

```bash
> "Start the app on localhost:3000, navigate to /signup,
   fill in the form with valid data, verify that after
   submit the confirmation message appears. Then repeat
   with a malformed email and verify the error."
```

#### 10.2.7 skill-creator

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) |
| **License** | Apache 2.0 |
| **Invocation** | Explicit requests to "create a skill" or "skill scaffolding" |

**Extended description.** Meta-skill that interviews the user, gathers requirements and produces a new skill (frontmatter, content, any auxiliary scripts). Recommended entry point for those who have never written a skill: Claude asks targeted questions (triggers, output format, examples) and generates the `.claude/skills/<name>/` folder ready to use. In Claude Code the official documentation proposes the version distributed as a plugin in the official marketplace (`/plugin install skill-creator@claude-plugins-official`), which besides creating the skill also evaluates it: it runs the test cases with and without the skill in isolated subagents, compares two versions blind and suggests corrections to the `description` when the skill triggers on the wrong requests.

**Usage example.**

```bash
> "I want to create a skill that helps me write ADRs
   (Architecture Decision Records) consistent with my
   team's template. Help me set it up with skill-creator."
```

#### 10.2.8 mcp-builder

| Key | Value |
|---|---|
| **Author / repo** | Anthropic, [`github.com/anthropics/skills/skills/mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) |
| **License** | Apache 2.0 |
| **Invocation** | Requests for MCP server scaffolding or for exposing an external API |

**Extended description.** Meta-skill mirroring `skill-creator` but for MCP servers (see [chapter 11](11-mcp.md#11-mcp-integrating-external-services)). Generates the scaffold of an MCP server starting from a description of the API or service to expose, including the SDK and the basic structure of the tools.

**Usage example.**

```bash
> "Build an MCP server that exposes our internal ticketing
   API. Base endpoint: api.mavida.local/v2.
   Operations: list_tickets, get_ticket, create_ticket,
   add_comment. Auth via X-API-Key header."
```

> **Note**: both lists change over time; the ones in this section are current as of October 1, 2026. For bundled skills the source of truth is the Claude Code [command reference](https://code.claude.com/docs/en/commands), for the others the repository [`github.com/anthropics/skills`](https://github.com/anthropics/skills), also cited in Appendix B.

### 10.3 Community skills: a curated selection

The ecosystem produces dozens of skills every month and quality varies widely. The ones that follow were selected with criteria: official repository of a recognizable author or organization, clear open license, adequate documentation, recent maintenance activity. For each you will find a card with the essential data, an extended description, cases where it is worth installing, cases where it is not, an editorial assessment and, where useful, a usage example.

> **Disclaimer**: the ecosystem is evolving very rapidly. The skills selected here were active and well maintained at the time of writing (May 2026), and the star counts and licenses reported in the cards also refer to that date and were not verified again in the October 2026 revision; always check the maintenance status of the repo before installing them, with the full checklist in [section 10.6](#106-security-of-third-party-skills).

#### 10.3.1 Superpowers

| Key | Value |
|---|---|
| **Author / repo** | Jesse Vincent, [`github.com/obra/superpowers`](https://github.com/obra/superpowers) |
| **License** | MIT |
| **Stars** | ~173k |
| **Invocation** | Activates on non-trivial tasks: new features, complex bugs, structural refactorings |

**Extended description.** A complete methodology for agents: brainstorming → planning → TDD → review → execution. Not a single skill but a framework of composable skills that imposes a structured, multi-platform workflow (Claude, Cursor, OpenAI Codex, Gemini). It forces Claude not to skip the analysis and planning phases even when the task seems solvable at a glance.

**When to use it.**

- You develop complex features where "diving into the code" leads to rewrites
- You want a rigorous out-of-the-box workflow without building conventions from scratch
- You work in a team where adherence to a shared methodology matters

**When NOT to use it.**

- You have to make small, localized changes (a three-line bug fix does not deserve brainstorm + plan + TDD)
- You are used to your own established workflow and want flexibility

**My judgment.** For those coming from the "chat + copy-paste" pattern it is a gear shift. The value is not in the individual skills but in the **discipline** it imposes: thinking before writing. It works better when adoption is team-wide, because a single developer can quickly find it heavy for short daily tasks and end up disabling it. Worth trying on a few non-trivial features before making it the basis of your workflow.

**Usage example.** After installation, give Claude a non-trivial task (*"Add 2FA authentication to the login module"*). Superpowers forces the brainstorm → plan → test-first → implement → review sequence before touching code.

#### 10.3.2 Vercel Labs Agent Skills

| Key | Value |
|---|---|
| **Author / repo** | Vercel Labs, [`github.com/vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| **License** | MIT |
| **Stars** | ~28k |
| **Invocation** | Activates on React/Next.js files, frontend code review requests, accessibility audits |

**Extended description.** A package of 9 high-level skills, mostly frontend: `react-best-practices` (40+ performance rules), `web-design-guidelines` (100+ accessibility and UX rules), `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` and `vercel-cli-with-tokens`. It codifies the rules published by Vercel Engineering in its best practice docs.

**When to use it.**

- You develop React/Next.js professionally and want code reviewed against known standards
- You need to run accessibility or performance audits on components already written
- You work with a team that wants uniformity on the frontend stack

**When NOT to use it.**

- The stack is not React/Next.js (the rules do not apply)
- You are prototyping fast and the rules slow down iteration

**My judgment.** More than a skill, it is a **codified style guide** that Vercel publishes for free. It is worth it for those inside the React ecosystem: if you are, the investment is zero (one install command) and the return is high (more solid code on the first try); if you are not, there is no point installing it.

**Usage example.** During a review you ask *"apply `vercel-labs/web-design-guidelines` to all files modified in the last commit"*. Claude runs a targeted audit (focus state, color contrast, form error handling, animations) producing a report of issues with references to the rules violated.

#### 10.3.3 WordPress Agent Skills

| Key | Value |
|---|---|
| **Author / repo** | WordPress (official organization), [`github.com/WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| **License** | GPL-2.0-or-later |
| **Stars** | ~1.4k |
| **Invocation** | Presence of `wp-config.php`, plugin/theme files, references to `block.json` or the WP REST API |

**Extended description.** A bundle of 14 WordPress domain skills built on the official docs, to curb the known problem of LLMs generating obsolete WordPress patterns (WP 4.x-era code, deprecated ACF APIs, `query_posts()` instead of `WP_Query`, etc.). It includes a "router" skill (`wordpress-router`) that classifies the task and routes it to the right specific skill.

**When to use it.**

- You develop WordPress plugins or themes, particularly with the block editor and the Interactivity API
- You want code that adheres to the official documentation rather than to dated patterns
- You work on projects where WordPress security matters (capabilities, sanitize/escape, nonces)

**When NOT to use it.**

- You only work on WordPress content (posts, pages) and not on code
- The site is headless and WP only acts as a CMS via REST/GraphQL (little benefit)

**My judgment.** For those who do WordPress daily it is the most useful skill around. The problem of "LLMs generating obsolete WP patterns" is real and costly (I have seen AI-generated code use `query_posts()` or ACF v4 in 2026), and this skill eliminates it at the root. Three stars out of three for those who work with WordPress; zero for those who do not.

**Usage example.** In a WordPress project ask *"Create a new Gutenberg block to insert a callout box with icon, title and text"*. `wordpress-router` recognizes the domain and activates `wp-block-development`, which enforces a correct `block.json`, deprecation handling and security patterns from the official docs.

#### 10.3.4 Trail of Bits Skills

| Key | Value |
|---|---|
| **Author / repo** | Trail of Bits, [`github.com/trailofbits/skills`](https://github.com/trailofbits/skills) |
| **License** | CC-BY-SA-4.0 |
| **Stars** | ~5k |
| **Invocation** | Security audit requests, code review for vulnerability assessment, malware analysis |

**Extended description.** 40+ security skills for AI-assisted analysis, testing and auditing: smart contract security, code auditing (CodeQL/Semgrep), malware analysis, reverse engineering, mobile security, verification techniques. Trail of Bits is one of the most recognizable security consulting firms in the open source world: these skills codify methodologies used in their professional audits.

**When to use it.**

- You need to review third-party code before integrating a library
- You are a security engineer and want to orchestrate CodeQL/Semgrep in a guided way
- You work on projects with external exposure where the vulnerability risk is high

**When NOT to use it.**

- You are doing greenfield application development without critical exposure (overkill)
- You are not familiar with the underlying tools (CodeQL, Semgrep): the skill orchestrates, but debugging false positives requires expertise

**My judgment.** A serious skill for a serious audience. The CC-BY-SA-4.0 license imposes share-alike on derivatives: if you modify the skills and redistribute them you are bound, so verify compatibility with your company's policies. For those doing security it is a notable boost; for everyone else it is a toolbox you will probably never use.

**Usage example.** Before integrating a third-party PHP library ask *"Run a security audit on the `vendor/foo-lib` folder using the Trail of Bits skills. Look for SQLi, command injection and insecure deserialization patterns"*. The skills orchestrate CodeQL/Semgrep and produce a report with file, line and type of vulnerability.

#### 10.3.5 Caveman

| Key | Value |
|---|---|
| **Author / repo** | Julius Brussee, [`github.com/JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **License** | MIT |
| **Stars** | ~24k |
| **Invocation** | `/caveman`, `/caveman lite`, `/caveman ultra` commands; natural triggers like *"talk like caveman"* |

**Extended description.** A skill that forces Claude to answer in telegraphic style: no articles, no pleasantries, no hedging, no meta-commentary, only technical substance. Three compression levels (`lite`, `full`, `ultra`) of increasing intensity. The skill is surgical: it compresses the discursive part of the answers (filler, articles, courtesy phrases) but leaves code blocks, technical terms, quoted error messages and commit messages intact.

**When to use it.**

- Mechanical, repetitive coding (refactoring, debugging, linting)
- You are an expert user and do not need the detailed "why"
- You are orchestrating multiple agents or background tasks where verbose output is just noise
- You are close to your plan's limit and want to squeeze out more sessions

**When NOT to use it.**

- You are learning a new framework: you need the pedagogy, the "why" is the value
- You are onboarding onto an unfamiliar codebase: you want complete explanations
- You are doing an architectural review: you want nuances, alternatives, trade-offs

**My judgment.** Caveman is an interesting case of a **viral claim worth reading carefully**. The README promises "75% of tokens saved" and that has become the project's reference number, but it pays to break the figure down to understand where the savings really land on your bill:

| Number | What it really measures |
|---|---|
| **65%** | Average compression of the model's **output** (range 22-87%, measured by the repo's benchmarks). |
| **0.6-2.5%** | Share of tokens that output represents in the **total** of a typical Claude Code session. The bulk of consumption is input: `CLAUDE.md`, conversation history, files read, tool output. |
| **1-2%** | Net savings on the bill in a **normal interactive session** (small output, dominant input). |
| **up to 15-25%** | Savings in **parallel multi-agent** scenarios or headless batch pipelines, where output becomes a larger share of the total (more subagents producing final text, less repeated input). |

In short: the viral "75%" applies only to a tiny slice of consumption in most human sessions, while the higher numbers you read around apply to particular scenarios, that is, a non-typical case presented as typical. The product itself is honest (open source MIT, reproducible benchmarks in the repo), and the principle is what I really take away: thinking of **AI verbosity as a measurable cost**. Once you start reasoning that way, you write lighter `CLAUDE.md` files and more targeted prompts, and efficiency grows even without plugins.

**Usage example.** Normal Claude answer (69 tokens):

> *"The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using `useMemo` to memoize the object."*

Answer in Caveman mode (19 tokens):

> *"New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."*

Same diagnosis, same solution, no padding.

#### The five skills at a glance

| Skill | License | When to use it |
|---|---|---|
| Superpowers | MIT | Complex features and teams that want a rigorous workflow (brainstorm → plan → TDD) |
| Vercel Labs Agent Skills | MIT | Professional React/Next.js development, accessibility and performance audits |
| WordPress Agent Skills | GPL-2.0-or-later | WordPress plugins and themes, block editor, WordPress security |
| Trail of Bits Skills | CC-BY-SA-4.0 | Security audits, third-party code review, guided CodeQL/Semgrep orchestration |
| Caveman | MIT | Mechanical coding, expert users, multi-agent pipelines where verbose output is noise |

### 10.4 Installing and managing skills

Skills are installed in two ways depending on how they are distributed, and live in three locations (four with the enterprise level).

**Plugin marketplace**: when a skill is packaged as a plugin (the typical case for the more structured community skills), you add the marketplace and install the plugin that contains it, naming plugin and marketplace with the `plugin@marketplace` syntax:

```bash
# Add the author's marketplace
claude plugin marketplace add owner/repo

# Install the plugin that contains the skill
claude plugin install <plugin>@<marketplace>
```

The skills of a plugin have a prefixed name, `/plugin-name:skill-name`, so they do not conflict with yours (plugins are covered in [chapter 14](14-plugins.md#14-plugins-distributable-packages)).

**Manual copy**: for custom or experimental skills, just create the folder in the right location:

```
~/.claude/skills/<name>/SKILL.md          # personal (all your projects)
.claude/skills/<name>/SKILL.md            # project (to be committed)
<subfolder>/.claude/skills/<name>/        # nested (monorepo)
```

To these you add the **enterprise** level, distributed by the organization in the managed settings directory. When two skills have the same name, **enterprise wins over personal and personal over project**: with a `deploy` skill both in `~/.claude/skills/` and in the project's `.claude/skills/`, `/deploy` runs the personal one. A skill with the same name as a file in `.claude/commands/` takes precedence over the command, and a skill of yours with the name of a bundled skill replaces it (but does not replace its aliases).

Nested skills are loaded lazily: those in a `.claude/skills/` below the startup directory do not appear at the beginning of the session, but the first time Claude reads or modifies a file in that subfolder, and from then on they remain available. Finally, Claude Code watches the skill folders: if you add, modify or remove a skill in `~/.claude/skills/` or in the project's `.claude/skills/`, the change already applies in the current session, without restarting; if you create a skills folder that did not exist at startup, you need `/reload-skills`.

#### Where to look for new skills

The ecosystem grows very quickly; the most reliable sources today are these:

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)**: the official Anthropic repository, the first place to check
- **Official `claude-plugins-official` marketplace**: plugins curated by Anthropic, including `skill-creator` (see [chapter 14](14-plugins.md#14-plugins-distributable-packages))
- **Public plugin marketplaces**: authors of mature skills often publish a dedicated marketplace (Trail of Bits, Vercel Labs, JuliusBrussee for Caveman)
- **GitHub topics `claude-skills` and `agent-skills`**: useful for targeted exploration

Before installing anything from third parties, read [section 10.6](#106-security-of-third-party-skills).

### 10.5 Creating a custom Skill

Nothing stops you from writing your own skills: in fact, this is the point where Claude Code truly becomes "yours". Let's look at an end-to-end example of a `mavida-wordpress` skill that codifies your team's conventions.

**Step 1, scaffolding**:

```bash
# Project skill (to be committed) or personal (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Step 2, writing `SKILL.md`** in `.claude/skills/mavida-wordpress/SKILL.md`:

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
- Minimum versions: PHP 8.2, WordPress 6.4

## Mandatory patterns
- All new blocks must have block.json + edit.js + save.js + style.scss
- Strict sanitize/escape: `sanitize_text_field` on input, `esc_html`/`esc_attr` on output
- Nonces on all forms and AJAX actions
- Capability check with `current_user_can()` before privileged operations

## Patterns to avoid
- `query_posts()` (deprecated): use `WP_Query`
- Functions that bypass the cache: `wp_cache_flush()` only in seeds, never at runtime
- Loading JS inline via wp_head: always via `wp_enqueue_script`

## Common build commands
- `npm run build`: production build of the blocks
- `composer test`: PHPUnit + PHPStan level 6
- `wp-env start`: local development environment
```

**Step 3, verification**: open Claude Code in a WordPress project and ask for a trivial change (e.g. "Add a metabox to the Article post type"). If the skill is well written, you will see Claude automatically apply the conventions (capability check, sanitize, correct enqueue) without you having asked explicitly. You can also invoke it directly with `/mavida-wordpress` followed by the request.

To check that the skill is loaded use `/skills`, which lists the available skills: by typing you filter the list by name, description or origin, with `t` you sort it by token count and with `Space` you toggle a skill's visibility for Claude and in the `/` menu (the choice is stored in `.claude/settings.local.json`). Two commands complete the maintenance work: `/reload-skills` rescans the skill and command folders when you have added skills the session has not yet seen, while `/skill-doctor` (since v2.1.261) shows how much context each skill costs and how many times it has been used, so you can spot the ones to disable.

The same pattern applies to other team skills that will come in handy day to day:

```
.claude/skills/
├── mavida-wordpress/          # WP conventions
│   └── SKILL.md
├── n8n-workflow/              # patterns for N8N workflows
│   └── SKILL.md
└── php-legacy-review/         # legacy PHP refactoring checklist
    └── SKILL.md
```

A well-written skill is a piece of "team memory" that survives changes of session, of developer and, increasingly often, of tooling. When a prompt you use often becomes a rule to enforce systematically, that is the signal it is worth promoting to a skill (see also the reflection on "promoting" a prompt in [section 6.9](06-prompt-engineering.md#69-promoting-a-prompt-when-it-goes-in-claudemd-or-in-a-custom-command)).

### 10.6 Security of third-party skills

A third-party skill is code that becomes part of Claude's context and can influence its decisions: it can **instruct Claude to call tools with real effects** (Bash, file system, WebFetch) and, in two cases, act without asking you for confirmation. The first is the `allowed-tools` field, which **pre-approves** the listed tools for the turn in which the skill is invoked (it does not limit the available ones, which all remain usable); workspace trust does not block it, so a skill committed to a repository can grant itself broad access even in a folder you have never trusted. The second is inline `` !`command` `` commands, which run before Claude reads the skill: they do not ask for confirmation, but they still go through your permission rules, and outside auto mode a disallowed command aborts the invocation. Treat it as you would treat a library you include in `composer.json` or `package.json`: with the same diligence.

**Checklist before installing a third-party skill:**

- **Mandatory code review**: read `SKILL.md` in full and inspect all the auxiliary scripts (Python, Bash, JS) present in the folder, looking for references to destructive commands, data exfiltration and undocumented calls to external domains.
- **Compatible license**: verify that the skill's license is compatible with your project and with any NDA clauses. CC-BY-SA (like Trail of Bits) imposes share-alike on derivatives; GPL-2.0 (like WordPress agent-skills) has well-known copyleft implications; MIT (Vercel Labs, Superpowers) is generally the most permissive.
- **Repo health**: check the date of the last commit, the number of stars, the ratio of open to closed issues and the presence of security advisories, because a skill abandoned for a year is a risk for any codebase that actively uses it.
- **Permissions it requests**: check `allowed-tools` in the frontmatter, because some skills pre-approve powerful tools (unrestricted Bash, WebFetch on external domains, global writes); compare them with the policy in your `settings.json` (see [chapter 9](09-security.md#9-security-permissions-and-guardrails)) and reject skills that ask for more than they justify. Permission rules apply to skills too: `Skill(name)` denotes a specific skill, `Skill(name *)` the same one with any argument, and a deny rule on `Skill` prevents Claude from invoking any of them.
- **Inline commands under control**: the `"disableSkillShellExecution": true` setting replaces every `` !`command` `` in personal, project and plugin skills with a placeholder instead of executing it (bundled and enterprise skills are not affected); it is designed mainly for managed settings, where users cannot override it.
- **Sandbox in dev**: test new skills on a throwaway project before installing them globally in `~/.claude/skills/`. If you need an additional layer of defense, a `PreToolUse` hook (see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) can block commands the skill tries to run outside the allowed perimeter.

The mental model is the same you would apply to any dependency: you do not include code you have not read, you do not trust an author just because they have many stars, and you do not enable more than you need. The difference is that here the "code" is an instruction in natural language that Claude will read and execute, and natural language is ambiguous by definition: double the attention.

---

> ← [9. Security, permissions, and guardrails](09-security.md) | [Index](README.md) | [11. MCP: integrating external services](11-mcp.md) →
