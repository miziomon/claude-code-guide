# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Preface](00-preface.md) | [Index](README.md) | [2. Installation and setup](02-installation.md) →

---

## 1. What is Claude Code

Claude Code is the CLI (Command Line Interface) from Anthropic that brings the Claude model into the terminal. It is not a text chat. It is an **autonomous agent**: it reads the project's code, runs shell commands, edits files and manages Git. Through the MCP protocol (Model Context Protocol) it also talks to external services.

An autocomplete in the editor suggests the next line of the open file. Claude Code works on the whole **project**: it sees the directory tree, opens the files it needs, runs the tests, launches the build and reads its output. That's why you can give it requests like these:

- "Analyze this project's architecture and explain to me how authentication is organized"
- "Refactor the payments module while keeping all tests green"
- "Find the root cause of this bug and fix it"

The work moves in **cycles**. Claude receives a goal, explores the code, makes a plan, edits files or runs commands, looks at the results and continues. It takes real initiative, but you decide how much autonomy to give it.

Interactive sessions start in **auto mode**, on all plans and providers (as of v2.1.284). A second model, the classifier, checks the actions in your place and blocks the risky ones. Would you rather approve every edit and every command yourself? Switch to **Manual** mode with `Shift+Tab`, or start with `claude --permission-mode manual`. The modes and the permission rules are in [chapter 9](09-security.md#9-security-permissions-and-guardrails).

### 1.1 A brief history

Claude Code began in 2024 as an internal project at Anthropic. The company's researchers were programming with Claude mostly through scripts launched from the terminal, in among their other development tools, and much less from the web chat. Hence the idea of turning it into an official executable.

The first public version came out on February 24, 2025, together with Claude 3.7 Sonnet, as a *limited research preview*. It could hold a conversation, read and write files, run shell commands and manage Git. Over the course of 2025 came the features we now take for granted:

- **Plan Mode** separates planning from action: you check the plan before Claude touches the files.
- **MCP** connects external services (GitHub, Slack, databases, browsers) with a standard protocol that anyone can implement.
- **Hooks** run automations on specific events, for example before or after a tool is used, when the session starts or when a prompt is submitted.

*General availability* came on May 22, 2025 with the Claude 4 models and the integrations for VS Code, JetBrains and GitHub Actions. On October 9, 2025 **plugins** entered public beta with their marketplaces, where the community publishes skills, subagents and MCP integrations. **Skills**, instructions that activate on their own when needed, became the main extension mechanism. **Auto Memory** added a persistent memory that Claude itself writes, alongside the `CLAUDE.md` that you write.

In 2026 the 1-million-token context window became the norm. It started with Opus 4.6 and Sonnet 4.6 and spread to the whole of generation 5: on a large codebase it makes a big difference.

Behind this story there is a deliberate choice: bringing the model to **where the code lives**, next to `git`, `npm`, `pytest` and `docker`. You don't have to copy code into a chat. You stay in your own environment, with the tools, aliases and scripts that already work.

### 1.2 Claude Code compared to Lovable, Replit and other AI environments

Many products promise to write code with AI, but they start from different ideas. Before choosing one, look at three things: who decides the stack, where the application runs and whether you can start from a repository that already exists.

The first six tools in the table are *AI app builders*. You describe the application, see the preview in the browser, correct it prompt by prompt and publish it on their infrastructure. They're great for prototypes, MVPs and interactive landing pages. They work less well with legacy code, stack constraints and team conventions.

<!-- verified on December 22, 2026 against the official documentation of Lovable, Bolt, v0, Base44, Emergent, Google AI Studio, Replit and Figma Make -->

| Tool | Stack | GitHub | Existing repository |
|-------------|------------------|----------------|----------------|
| **Lovable** | TanStack Start and PostgreSQL, no choice | Two-way sync | Only from a ZIP, and the app is rebuilt |
| **Bolt.new** (StackBlitz) | JavaScript frameworks; no PHP or Python | Two-way sync | Yes |
| **v0** (Vercel) | Next.js, React, Tailwind CSS | Branches and pull requests | Yes |
| **Base44** (Wix) | React and Vite, with the Base44 backend | Two-way sync, paid | No, you need the Base Code product |
| **Emergent** | React or Next.js, FastAPI, MongoDB | Manual save, paid | Yes, only at creation |
| **Google AI Studio** (Build) | React and Node.js, with Firebase | Two-way sync | Yes |
| **Replit** | Your choice: Python, Go, Rust, Vue and others | Branches and pull requests | Yes |
| **Claude Code** | Whatever your project uses | Your own Git | Yes, it's the typical case |

Not in the table is **Figma Make**, which generates React code from a prompt or a design and [syncs it with GitHub](https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub). If you have it create the backend, app and data stay with Figma and the GitHub connection is not available yet. Alternatively, you connect a Supabase project of your own.

Almost all app builders let you take the code away, but check what gets left behind. The code exported from Base44, for example, keeps using the [Base44 backend](https://docs.base44.com/documentation/building-your-app/developer-tools). The risk is real: Anything, formerly Create.xyz, [closed its editor](https://www.anything.com/docs/closure) on December 11, 2026 and set the hosting shutdown for January 4, 2027.

**Replit** sits in the middle: it's a complete development environment in the browser, with an agent that edits the code and runs commands. It accepts almost any language and existing repositories. But it runs in its own cloud. It doesn't see the Postgres installed on your laptop, or your aliases and build scripts.

Another family is **agentic IDEs**: Copilot in VS Code, Google's Antigravity, Grok Build (formerly Cursor) and Devin Desktop (formerly Windsurf). They work on your local code like Claude Code, but their center is the editor, even though some also have a terminal version. Claude Code works alongside the editor you already use.

**Claude Code** starts from *your* environment. It reads the real code, even with twenty years of layers in it, runs your commands and follows the conventions you write in `CLAUDE.md`. It can also create an application from scratch, but you choose the hosting and the database. In return it asks you for a bit of study at the start and more careful guidance than an app builder needs.

How to choose:

- You have to show a client an interactive draft by tonight: an AI app builder.
- You want to develop in the browser, without setting up a local environment: Replit.
- You want to see and touch up every edit inside the editor: an agentic IDE.
- You have a serious repository, a team with its own conventions and a pipeline that runs: Claude Code.

You can also combine them: a prototype born in an app builder lands on GitHub and continues from there with Claude Code. The other terminal agents, such as Codex and OpenCode, are compared in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

### 1.3 When it's worth using

Five situations in which Claude Code saves time.

The first is **onboarding to an inherited repository**. You receive the project of a client who changed suppliers, or an internal legacy system with no documentation. Reconstructing the architecture of fifteen thousand files by hand takes days. With Claude Code you ask questions: an overview of the dependencies, the main entry points, where authentication lives, how the data layer is structured. In one morning you have the map that would have taken you a week on your own. Then you save it in a `CLAUDE.md`, ready for the next session.

The second is **test-driven refactoring**. You have a legacy module that works but is scary to touch, with twenty years of patches and incomplete tests. You ask Claude to read the module and its tests, and to propose the missing ones for the edge cases. You approve or correct them. Only then do you ask for the refactor. The suite runs at every iteration and shows right away what broke: the steps stay small and reversible.

The third is the **bug that's hard to reproduce**. A test fails every now and then in CI, and locally it's always green. Claude goes through the logs, isolates the call, forms hypotheses and tests them one by one. You direct the investigation. Often the cause surfaces in twenty minutes, compared with the hours or days of hunting alone.

The fourth is **repetitive jobs that aren't worth a script**: the boilerplate for a new endpoint, a dozen files to migrate to a new pattern, strings to update in several languages. Taken one at a time they're small. Added up, they cost hours every week.

The fifth is the **audit**. Claude reads a colleague's PR and looks for bugs, security problems or violations of the conventions. It can also check a repo's compliance before release, or a third-party library you're about to integrate. It applies the whole checklist, every time.

In other cases it **doesn't make sense**:

- the task takes thirty seconds by hand;
- the code is confidential and the company has no policy on what can leave the perimeter;
- you don't want to spend time writing clear, verifiable prompts.

Technical responsibility stays with you in any case. The mechanical part goes to the agent.

Then there's an advantage you only see after a while. The first sessions feel like an experiment: a minimal `CLAUDE.md`, a few prompts. By the third or fourth project you notice that you're reusing the same patterns, the same conventions, the same bits of prompt. That's the time to turn them into skills, slash commands and subagents. From then on every new project starts with a ready-made *kit*. It already knows your stack, the review rules, the commit language and the security checklist. The first project costs you; from the third on you start to gain.

### 1.4 The learning curve

*How steep is the curve, and how much will it change the way I work?* Less than you fear, if today you ask for code in a chat, paste it into the editor and adapt it to the project. You're already halfway there. With Claude Code the copy-paste disappears: the model writes in your repository, before your eyes, and reads the real context instead of your description of it. You keep thinking about the problem, giving clear instructions and judging the result.

The leap is going from **writing** the code to **directing and verifying** whoever writes it. You read what the agent proposes, you understand it, you accept it or correct it. You spend fewer minutes typing what you already know. You spend more deciding *what* to do, *how* to test it and *which* edge cases matter. If you program with care, you'll take to it well. If you're looking for a shortcut to avoid thinking, you'll be disappointed.

With this guide you'll be up and running after a day of active reading and a few sessions on a real project. In the first week you'll go a bit slower than usual. From the second you catch up, and with a well-made `CLAUDE.md` and a custom skill you can tell the difference without any benchmarks.

### 1.5 The Claude model timeline

Claude Code is the program, but the work is done by the model running inside it. Knowing which one you're using helps you with three things: choosing with `/model`, adjusting the effort with `/effort` (chapter 4) and understanding how much you're spending.

In little more than a year Anthropic has released over a dozen models. The two tables start from Opus 4.5 and go up to December 22, 2026. Prices and defaults change often: before doing the math, check them on Anthropic's site.

<!-- verified on December 22, 2026 against the Anthropic documentation (models overview, pricing, model-deprecations) and the Claude Code CHANGELOG -->

**From Opus 4.5 to Sonnet 5**

| Date | Model | $/MTok | In one sentence |
|-----|------|---|-------|
| Nov 24, 2025 | Opus 4.5 | 5 / 25 | Opus at a third of the price, effort arrives |
| Feb 5, 2026 | Opus 4.6 | 5 / 25 | The first 1M-token Opus |
| Feb 17, 2026 | Sonnet 4.6 | 3 / 15 | Sonnet gets to 1M too |
| Apr 16, 2026 | Opus 4.7 | 5 / 25 | Follows instructions to the letter |
| May 28, 2026 | Opus 4.8 | 5 / 25 | It learned to say "I don't know" |
| Jun 9, 2026 | Fable 5, Mythos 5 | 10 / 50 | The class above Opus |
| Jun 30, 2026 | Sonnet 5 | 2 / 10 | Better than Sonnet 4.6, and it costs less |

**From summer 2026 to today**

| Date | Model | $/MTok | In one sentence |
|-----|------|---|-------|
| Jul 24, 2026 | Opus 5 | 5 / 25 | Close to Fable 5, at half the price |
| Sep 1, 2026 | Fable 5.1, Mythos 5.1 | 10 / 50 | Rereading the cache costs a quarter |
| Sep 22, 2026 | Opus 5.5 | 4 / 20 | The price of Opus drops |
| Sep 28, 2026 | Sonnet 5.5 | 2 / 10 | Faster, with fewer tokens |
| Oct 7, 2026 | Haiku 5.5 | 0.10 / 0.50 | The small one with 1M tokens |
| Nov 9, 2026 | Fable 5.2, Mythos 5.2 | 8 / 40 | Fable costs 20% less |
| Dec 21, 2026 | Opus 5.6 | 4 / 20 | The new starting point |
| Dec 21, 2026 | Sonnet 5.6 | 2 / 10 | The new Sonnet for execution |

$/MTok means dollars per million tokens, input and output. The price of Haiku 5.5 applies up to 100,000 prompt tokens, then it goes up. The cards for the individual models and the timeline are in [Appendix D](appendix-d-models.md#appendix-d--model-timeline).

#### Today's defaults in Claude Code

An alias is a short name that always points to the latest model in the family. On the Anthropic API, this is the situation today:

| Alias | Model | Default effort |
|---|---|---|
| `opus` | Opus 5.6 | `medium` |
| `sonnet` | Sonnet 5.6 | `medium` |
| `haiku` | Haiku 5.5 | `medium` |
| `fable` | Fable 5.2 | `medium` |
| `opusplan` | Opus 5.6 in Plan Mode, Sonnet 5.6 during execution | `medium` |

They all have the 1M-token window, without the `[1m]` suffix. The default on the Pro, Max, Ultra and Team plans is Opus 5.6. On the Enterprise plan the default is still Opus 5.5: Opus 5.6 and Sonnet 5.6 can be selected only after an administrator has enabled them. On Bedrock, Google Cloud and Microsoft Foundry the aliases may point elsewhere: the list is in the [model configuration](https://code.claude.com/docs/en/model-config).

<!-- verified on December 22, 2026 against the model-deprecations page ("Model status" table) -->

Two old models need attention if you've written them into a script. Sonnet 4.5 was retired on November 30, 2026. Opus 4.5 will be retired on January 22, 2027. The dates apply to the Anthropic API and are on the [model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) page.

#### Which model to choose

Start with **Opus 5.6** and switch only if you have a reason:

- **Sonnet 5.6** to carry out a plan that's already written and for subagents of medium difficulty.
- **Haiku 5.5** for repetitive jobs, where the cost of each call matters.
- **Fable 5.2** for the few jobs on which Opus got stuck.

Until the summer the scale was simple: the more you paid, the more capable the model was. Now it's no longer that linear. In the announcement table Opus 5.6 beats Fable 5.2, which costs twice as much, in almost all the tests, even though Anthropic's guide still lists Fable as the most capable. Move up a step only when a test on your own code shows that you need to.

The price list, too, tells only part of the cost. Three other things count:

- **The tokenizer.** From Opus 4.7 onward, the same text produces about 30% more tokens. The prices of earlier models can't be compared directly.
- **The cache.** Rereading context you've already sent costs 5% of the input price on Opus 5.6 and Sonnet 5.6 and 2.5% on Fable 5.2.
- **The effort.** A higher level produces more reasoning, which you pay for as output.

The same idea comes back with `opusplan` ([section 5.5](05-plan-mode.md#55-opusplan-the-right-model-for-the-right-job)) and with the choice of model for subagents (chapter 12).

### 1.6 Model and harness: what turns a model into an agent

A model on its own doesn't open files, doesn't run tests and doesn't read a compiler's output: it receives text and produces text. What makes it an agent is the software around it. Claude Code is this layer: it provides the tools and manages the context the model sees. The documentation calls it an **agentic harness** ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). The distinction matters for the rest of the book. Permissions, `CLAUDE.md`, skills, MCP and subagents act on the harness, not on the model.

#### The brain and the body

The **model** is the brain: it reads the context, reasons, decides the next step and the tool to use. The harness is the body, with the hands and the equipment. It builds the system prompt, describes the tools, executes the calls and applies the permissions. It also decides what enters the context window and what leaves it when it fills up. Without tools, Claude can only answer with text.

That's why **the same model can give very different results in different harnesses**. The system instructions change, and so do the tools and their descriptions. The way the context is compacted changes too, along with the point at which the agent stops to ask.

Anthropic gave a measure of this in [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents). Claude Sonnet 3.5 reached the state of the art on SWE-bench Verified after a few precise tweaks to the tool *descriptions*. The model was the same. Back in 2024, in [Building effective agents](https://www.anthropic.com/research/building-effective-agents), the company was already advising people to put as much care into the interface between agent and computer (it called it ACI) as into interfaces for people.

Claude Code, too, adapts the harness to the model. Take the tools for the task list (`TaskCreate`, `TaskList` and the like). They are on by default only up to Opus 4.7 and Sonnet 4.6 and on Haiku 4.5. More recent models, the [tools reference](https://code.claude.com/docs/en/tools-reference) explains, follow multi-step work without a written checklist, and those definitions take up context.

#### The agentic loop

The documentation divides the loop into three intertwined phases: gathering context, acting, verifying the results. From the outside, it helps to break it down a bit more:

1. **Goal**: you describe what you want to achieve.
2. **Context gathering**: the agent looks for the relevant files, reads them, consults `CLAUDE.md` and the output of commands.
3. **Plan**: it decides the sequence of steps. In Plan Mode the plan is explicit and you approve it ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)).
4. **Action via tools**: it edits a file, runs a command, queries a service.
5. **Observation**: it reads the test output, the compiler error, the API response.
6. **Iteration**: it corrects course and starts again, until the task is done or it needs a decision from you.

Step 5 is what separates an agent from a code generator. At every step the agent must receive real feedback from the environment, which Anthropic calls *ground truth*. So the harness has to run tests and builds and return the outcome to the model. You stay inside the loop: you interrupt whenever you want with `Esc`, or queue a correction while the agent works.

Around the loop the harness manages three things:

- **The context.** The window contains the conversation, files read, command output, `CLAUDE.md`, memories, loaded skills and system instructions. When it reaches the compaction threshold, Claude Code summarizes the conversation, and instructions given at the beginning can get lost ([chapter 8](08-context.md#8-context-management), in particular [section 8.5](08-context.md#85-compression-compact-and-clear)).
- **Permissions.** It's the harness that determines which actions need confirmation, with the permission modes and the rules in `settings.json` ([chapter 9](09-security.md#9-security-permissions-and-guardrails)).
- **Persistent instructions.** Anthropic defines the system prompt, you write `CLAUDE.md` and the harness loads it in every session. Put lasting rules there, because the history gets compacted.

#### The fundamental tools

Coding harnesses all have more or less the same basic tools. The tables give the names Claude Code uses according to the [tools reference](https://code.claude.com/docs/en/tools-reference). These are the strings to write in permission rules, in subagent tool lists and in hook matchers.

**Working on the code**

| Function | Tool in Claude Code | Why it matters |
|----|-----|---------|
| File reading | `Read` | Without reading the real code the model works from memory and makes things up |
| Writing and editing | `Write`, `Edit` | `Edit` replaces an exact, unique piece of text: targeted changes, verifiable in a diff |
| Code search | `Glob`, `Grep` (see below) | Finding the right files before reading them saves context |
| Shell | `Bash`, `PowerShell` | Tests, build, git: this is where verification comes from |
| Long-running processes | `Bash` in the background, `Monitor` | Dev servers and watch builds without blocking the loop |

**Organizing the work and going outside the project**

| Function | Tool in Claude Code | Why it matters |
|----|-----|---------|
| Planning and tasks | `EnterPlanMode`, `ExitPlanMode`, `TaskCreate` and related | They separate thinking from doing and keep track of the steps |
| Delegation | `Agent` | A subagent works in a separate context and returns a summary |
| Questions to the user | `AskUserQuestion` | Multiple-choice questions to clarify requirements before acting |
| Web | `WebSearch`, `WebFetch` | Up-to-date documentation beyond the training cutoff |
| External integrations | MCP server tools, `ToolSearch` | They extend the agent beyond the filesystem; schemas are loaded on demand |

The full list is longer and includes, for example, `LSP`, for code diagnostics and navigation. Two details change from one environment to another:

- **Search.** On Windows `Glob` and `Grep` are on by default. On macOS, Linux and WSL Claude Code searches with `find` and `grep` through `Bash`, in built-in versions of `bfs` and `ugrep`.
- **Background commands.** In unattended sessions (Agent SDK, CI, cloud) they stop after 30 minutes, extendable up to 2 hours. With `claude -p "prompt"` the starting limit is 10 minutes. In interactive sessions there is no limit. You open the list with `/tasks`.

#### The parts of a harness

Each part of the harness is a separate lever. Two open source projects from 2026 show them well.

**DeepSeek Harness** (`dsh`) is DeepSeek's harness, written in TypeScript and MIT-licensed. Its motto is *"everything is a plugin"*: every part is a module you can replace from the configuration, including the agentic loop. Its packages are the inventory of a complete harness:

- the session and its persistence, the system prompt and the context, compaction;
- the adapter to the model, the tools with their descriptions, the shell and the filesystem;
- permissions and the sandbox;
- skills, subagents, the plan and MCP servers.

Under almost identical names, these are the parts of Claude Code you'll find in the next chapters.

**Harness²** is a research framework from Google Research (Apache 2.0, in Python), presented in October 2026 with a scientific paper. It identifies eight components that can be modified: system prompt, guardrails, memory, guidance on tool use, subagents, skills, scripts and plugins. It tries out changes on the same task and combines the ones that work, **without touching the model's weights**. On the project's benchmarks a single pass is enough to improve GLM-5 and Gemini 3.5 Flash over their starting harness. It uses OpenCode or Codex as executors and, the README points out, it is not an official Google product.

In Claude Code the system prompt belongs to Anthropic, but you control almost all the other parts. `CLAUDE.md` and skills work on the context, permission rules and the sandbox on the guardrails, subagents on delegation. Hooks, plugins and mods change the behavior around the loop. If an agent always goes wrong in the same way, check these parts before changing models.

#### A homemade harness

The smallest possible harness is built on top of the API. The mechanism is in the documentation on [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview):

1. your application calls the API with the conversation and the tool definitions (name, description, parameter schema);
2. if the model wants to use a tool, the response ends with `stop_reason: "tool_use"` and contains one or more `tool_use` blocks with the name and arguments;
3. your code performs the operation;
4. a new call sends the result back in a `tool_result` block;
5. this repeats until the model responds with the final text.

About twenty lines of code are enough. A product has to do much more: decide which actions to allow, isolate dangerous commands, keep a gigantic output from filling the context, save and resume sessions. If you don't want to rewrite everything there's the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), in Python and TypeScript. It has the same tools, the same loop and the same context management as Claude Code, with permissions, sessions, hooks, subagents and MCP.

I found out how far it is from twenty lines to a product with **Hernesto** ([github.com/mavidasnc/hernesto](https://github.com/mavidasnc/hernesto)). It's a terminal agent in Python, born as a simple CLI for chatting with models through OpenRouter. One step at a time it became a small harness. It has an agentic loop, skills and a context built from Markdown files. Its tools cover files, shell, web search and downloads, IMAP mail, sending email, Telegram messages and MCP servers.

Every additional tool required an additional rule:

- paths confined to the working folder;
- confirmation for dangerous commands, for sending an email and for moving a message to the trash;
- a spending cap per session.

The README admits the weak point: the `run_command` tool has no real sandbox. The confirmation protects against inattention, not against a model that wanted to get around it. Claude Code does have a sandbox, and the operating system enforces it. But you have to turn it on.

#### What makes a harness good

Four criteria for judging a harness, Claude Code included:

- **Permissions**: granular per tool and per path, with different modes for different contexts. In Claude Code they range from manual mode, which asks for confirmation, to auto mode, where a classifier decides ([chapter 9](09-security.md#9-security-permissions-and-guardrails), in particular [section 9.5](09-security.md#95-dangerous-modes)).
- **Sandboxing**: restrictions imposed by the operating system, which don't depend on the model's good will. The [Bash sandbox](https://code.claude.com/docs/en/sandboxing) uses Seatbelt on macOS and bubblewrap on Linux and WSL2, and is not supported on native Windows. It is off until you enable it with `/sandbox`. It limits the damage of a mistake, but Anthropic warns that it is not a security boundary: against an attack you need a container or a virtual machine ([section 9.8](09-security.md#98-sandbox-and-managed-settings)).
- **Context management**: automatic compaction, skills and MCP schemas loaded on demand, subagents with their own window ([chapter 8](08-context.md#8-context-management)).
- **Extensibility**: knowledge, tools and automations you can add without touching the product. In Claude Code this goes through skills, MCP ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), subagents ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)), hooks, plugins and mods. mods change the interface and behavior from the inside, as of v2.1.287 ([section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside)). The full map is in [section 14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map).

The app builders and agentic IDEs of [section 1.2](#12-claude-code-compared-to-lovable-replit-and-other-ai-environments) are harnesses too. What changes is where the code runs, which tools are exposed and how much control stays with you. The comparison between Claude Code and the other coding harnesses, with the same template for each, is in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

### 1.7 From prompt engineering to graph engineering

Over just a few years, quite a few labels ending in "engineering" have gone by: prompt, context, harness, loop and, most recently, graph. In part they are fads, born on a blog or in a post. Underneath, though, the point where developers put their work really has moved.

Read them as **layers that add up**, not as phases that replace one another. The prompt stays inside the context, the context inside the harness, the harness under the loop. Each layer inherits the flaws of the one below it. The table shows when each term took hold: the practice is often older.

| Phase | Period | Question | What changes |
|-----|----|--------|--------|
| Prompt engineering | 2020-2022 | How do I phrase the request? | The output depends on the phrasing |
| Context engineering | June 2025 | What should the model see? | The whole window is curated, at every turn |
| Harness engineering | February 2026 | In which environment does the agent work? | Tools, permissions, checks, permanent corrections |
| Loop engineering | June 2026 | Who writes the next prompt? | The human leaves the turn-by-turn loop |
| Graph engineering | July 2026 | Who checks whom among agents and loops? | From the single loop to the network of loops |

#### Prompt engineering

It's the oldest layer: phrasing the request so that the model produces what you need. The term spread in 2020 with GPT-3, when people discovered that a few well-chosen examples in the prompt are enough to get it to perform new tasks. Before that you had to train the model. It became popular with ChatGPT, at the end of 2022. Who coined it is disputed and I don't attribute it here. In Claude Code every session still starts from a prompt, but that prompt produces an action as well as an answer. That's the subject of [chapter 6](06-prompt-engineering.md#6-prompt-engineering-writing-effective-prompts).

#### Context engineering

In June 2025 Tobi Lütke, CEO of Shopify, [wrote on X](https://x.com/tobi/status/1935533422589399127) that he prefers "context engineering" to "prompt engineering". In his view it better describes the core skill: providing all the context that makes the task solvable. On June 25 Andrej Karpathy [picked it up](https://x.com/karpathy/status/1937902205765607626), speaking of the art of filling the window with the right information for the next step.

On September 29, 2025 Anthropic formalized the concept in [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). It refers to the strategies for maintaining the optimal set of tokens during inference. You no longer curate a single message. You curate the whole window, at every turn: system prompt, tools, files read, history, memory. In the book it's covered by [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choosing-what-goes-into-the-window), [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) on `CLAUDE.md` and Auto Memory and [chapter 8](08-context.md#8-context-management) on context management.

#### Harness engineering

On February 5, 2026 Mitchell Hashimoto described in [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) the rule he calls *engineering the harness*. Every time the agent makes a mistake, you invest the time it takes to make sure it never makes that mistake again. You give it persistent instructions and tools to check itself. In the same month OpenAI published a write-up titled simply ["Harness engineering"](https://openai.com/index/harness-engineering/), by Ryan Lopopolo, and the term took hold.

The question becomes which environment the model works in: which tools it has, which permissions, which checks correct it. It's the harness of [section 1.6](#16-model-and-harness-what-turns-a-model-into-an-agent). You'll meet it again in permissions (chapter 9), in hooks (chapter 13) and in the comparison in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

#### Loop engineering

In early June 2026 Boris Cherny, head of Claude Code at Anthropic, said in an interview that he no longer writes prompts to Claude. He writes loops that run on their own. On June 7 Addy Osmani gave the practice a name in the article [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) and placed it "one floor above the harness". He also warned that an unsupervised loop makes its mistakes unsupervised.

The developer no longer converses turn by turn. They design the system that generates the next prompt and its trigger, that is, a schedule or a repository event. Above all, they set a stopping condition that a machine can verify. In Claude Code you use `/loop` and `/schedule` (chapter 4) and the [dynamic workflows](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows) of section 15.11. The completion condition is set by `/goal` ([section 15.12](15-advanced-workflows.md#1512-giving-a-verifiable-goal-goal)).

#### Graph engineering

It's the youngest term and the most fragile. Peter Steinberger amplified it with [a post on X](https://x.com/steipete/status/2078277297791189132) on July 18, 2026. He asked whether people were still talking about loops or had already moved on to graphs. He didn't coin it: isolated uses go back to 2024. Four days later LangChain [claimed](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) to have been practicing it for three years and called it, with a certain irony, the latest product of X's content factory.

Today at least three meanings are in circulation:

- a workflow graph that imposes predetermined paths on one or more agents, in the style of LangGraph;
- a network of agents and loops that check one another;
- a use of knowledge graphs to build the context, which however belongs to context engineering.

In this book the second one applies. The single loop becomes a building block, and you decide which agents exist, who verifies whom and at which point a human being signs off. The tools are the subagents and Agent Teams of [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work) and, on a larger scale, the dynamic workflows of section 15.11.

#### The counterpoints

Three other labels aren't part of the sequence. **Vibe coding**, named by Karpathy in February 2025, is a style: you accept the generated code without reading it. It's convenient for a prototype and dangerous elsewhere. **Agentic engineering**, proposed, again by Karpathy, in early February 2026, is the general name for the work of people who orchestrate agents and supervise them. It includes harness, loop and graph. **Spec-driven development**, pushed among others by GitHub's Spec Kit in September 2025, makes the specification the source of truth. It's a close relative of Plan Mode ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)).

#### The operational lesson

The most recent names may not survive the year. The direction remains: you move away from the single answer and work on the system that produces the answers. No layer, however, makes the previous one useless. A loop built on a confused context repeats the confusion on every pass. A network of agents without reliable checks multiplies the errors.

That's why the book goes from the bottom up: first the prompt and the context, then permissions, hooks and extensions, finally subagents, workflows and verifiable goals. Move up a layer only when the one below holds.

---

> ← [Preface](00-preface.md) | [Index](README.md) | [2. Installation and setup](02-installation.md) →
