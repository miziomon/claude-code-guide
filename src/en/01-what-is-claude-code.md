# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Preface](00-preface.md) | [Index](README.md) | [2. Installation and setup](02-installation.md) →

---

## 1. What is Claude Code

Claude Code is the CLI (Command Line Interface) developed by Anthropic that brings the Claude model directly into the terminal. It's not just a textual chat: it's an **autonomous agent** capable of reading project code, executing shell commands, modifying files, managing Git, and dialoguing with external services via the MCP protocol (Model Context Protocol).

The difference from an IDE-integrated assistant, such as GitHub Copilot, isn't merely cosmetic. Copilot lives next to the single open file and suggests line-by-line completions; Claude Code, instead, operates at the **project** level: it sees the directory tree, opens the files it needs, runs tests, launches build commands, and reads the output. This allows it to tackle requests that an autocomplete can't even approach: *"Analyze this project's architecture and explain how authentication is organized"*, *"Refactor the payments module while keeping all tests green"*, *"Find the root cause of this bug and fix it"*.

The work model is an **iterative loop** of an agentic kind: Claude receives a goal, explores the code with reading tools, formulates a plan, executes modifications or commands, observes the results, and continues. It's not a linear *prompt → output* pipeline, but an ongoing dialogue in which the agent takes concrete initiative while the user, and this is the important point, always remains the final decider, because it's the user who establishes how much autonomy to grant. Since v2.1.284 interactive sessions start, on every plan and provider, in **auto mode** (v2.1.283 had already done so on third-party providers or with telemetry disabled): a second model, the classifier, examines the actions on your behalf and blocks the risky ones. Those who prefer to approve every modification and every command in person switch to **Manual** mode by pressing `Shift+Tab` or by starting with `claude --permission-mode manual`; the permission modes and the rules that refine them are described in [chapter 9](09-security.md#9-security-permissions-and-guardrails).

### 1.1 A brief history

Claude Code was born inside Anthropic as an internal project in 2024, on the wave of a simple observation: the most productive way the company's researchers used Claude for programming wasn't the web chat, but a series of scripts that invoked the model from the terminal, alongside the other development tools. Hence the idea of packaging the experience into a clean executable, distributed as an official tool.

The first public version appears on February 24, 2025, announced together with Claude 3.7 Sonnet as a *limited research preview*. It's already functional but essential: textual dialogue, file reading and writing, shell command execution, Git management. Over the course of 2025 the product evolves rapidly, accumulating the primitives we now take for granted. **Plan Mode** introduces the separation between planning and action, giving the user a control point before Claude touches the files. **MCP** (Model Context Protocol) opens integration with external services (GitHub, Slack, databases, browsers) through a standard protocol anyone can implement. **Hooks** enable the automation of lifecycle events (pre/post tool, session-start, prompt-submit), transforming Claude Code from an interactive CLI into a composable building block in larger pipelines.

*General availability* arrives on May 22, 2025, together with the Claude 4 models, with the integrations for VS Code, JetBrains and GitHub Actions. On October 9, 2025 **plugins** enter public beta with their marketplaces, opening the door to a vibrant community ecosystem: third-party skills, specialized subagents, curated MCP integrations. **Skills**, auto-activated playbooks for specific domains, become the primary extension mechanism, while **Auto Memory** introduces a persistent memory the model itself feeds session after session, complementing the hand-written `CLAUDE.md` file. In 2026 the models with a 1 million token context window consolidate (from Opus 4.6 and Sonnet 4.6 onwards, until becoming the standard of the entire generation 5), substantially changing what's practicable on large codebases. The trajectory is clear: a portable agentic *workspace*, not an assistant confined to an editor.

Beneath this chronology there's a precise philosophical choice. Anthropic decided to bring the model **where the code lives**, that is, the terminal, alongside `git`, `npm`, `pytest` and `docker`, rather than forcing the developer to copy code into a chat. It seems a detail, but it changes everything: it means staying in your own environment, preserving the tools, the aliases, the scripts that already work, and adding Claude as a collaborator among them.

### 1.2 Claude Code compared to Lovable, Replit and other AI environments

Claude Code is not the only tool that brings AI into software development. The 2026 landscape is populated with products that, at a distracted glance, all look like "AI that writes code", but the design choices behind them differ, and understanding these differences avoids choosing one for reasons that have little to do with the actual problem.

**Lovable** (and the similar tools in the *AI app builder* category: Vercel's v0, Bolt.new, Create.xyz) is designed to produce a web application starting from a natural language description. You generate an app, see the preview in the browser, iterate by prompts, publish. The result of a Lovable session is an app deployed on managed infrastructure, with a stack chosen by the product itself (typically React + Tailwind + a Supabase or similar backend). It works great for prototypes, MVPs and interactive landing pages; less well when you have an existing repo with stack constraints, team conventions, or legacy code to work alongside. It's an excellent tool for those starting from zero in greenfield scenarios, where the tool's editorial opinion is a *feature*, not a limit.

**Replit** (with its Agent) sits in the middle: it's a complete browser-based IDE with an agent that can modify the code of the *repl* and launch commands in the cloud sandbox environment. Compared to Lovable, it gives you back a real repository you can clone, modify by hand, push to an external Git. Compared to Claude Code, it lives entirely in the browser and in its cloud environment: it doesn't read the code on your laptop, doesn't connect to your local Postgres installation, doesn't run alongside your `nvm`, your shell aliases, your already-proven build scripts. It's a sensible choice if you prefer to develop in the browser and you're fine with a sandbox environment; less sensible if your workflow is already structured around local tools you want to keep.

**Claude Code** sits on a different axis. It doesn't generate applications from prompts and doesn't replace your IDE: it lives in the terminal, inside your environment, alongside the tools you already use. It reads *your* code, the real one, with twenty years of stratifications if needed; it executes *your* commands and respects *your* conventions expressed in `CLAUDE.md`. It's a tool for those who already have a professional development workflow and want to *amplify* it, not for those who want to bypass it. The price to pay is an initial learning curve and the obligation to keep hold of the thread of the conversation (Claude Code doesn't hold your hand like an app builder); the advantage is that the code remains yours, local, within your rules, integrated with your tools, and you know it from the first minute.

None of these three approaches is "better" in absolute terms: it depends on where you are. If you have to show a client an interactive draft by tonight and the domain is standard, an AI app builder is unbeatable. If you want to develop in the browser without configuring a local environment, Replit answers. If you have a serious repository, a team with conventions, a pipeline that runs, and you're looking for a collaborator that fits *into* your way of working instead of asking you to adopt its own, then that collaborator is Claude Code. They're complementary tools, not rivals; they often get used in different phases of the same project.

### 1.3 When it's worth using

Understanding when it's worth bringing Claude Code into play is easier by looking at a few recurring scenarios than by living it as an abstract list.

The first is **onboarding to an inherited repository**. You get a project you didn't write, perhaps from a client who switched suppliers, perhaps an internal legacy a colleague left without documentation. Opening a fifteen-thousand-file repo and having to reconstruct its architecture by induction takes days. With Claude Code the same exploration becomes a dialogue: you ask it for an overview of the dependency tree, the main entry points, where authentication lives, how the data layer is structured. In one morning you have a mental map you would have built alone in a week, and one you can crystallize in a `CLAUDE.md` to re-read at the next session.

The second is **test-driven refactoring**. You have a legacy module that works but is scary to modify, because it covers twenty years of overlapping patches and the tests are incomplete. The typical workflow with Claude Code is: first you ask it to read the module and the existing tests and propose the missing tests for edge cases; you approve them (or correct them); then you ask for the refactor. The fact that at every iteration the suite is run and you immediately see what the modification breaks transforms a "high-risk" undertaking into a sequence of small, reversible steps.

The third is **bug hunting on a regression that's hard to reproduce**. You have a test that fails intermittently in CI and locally always runs green. The difference between debugging that bug alone or with an agent is enormous: Claude can consult the logs, reproduce the isolated call, formulate hypotheses, test them, eliminate them. You review the plan and direct the investigation. Often the root surfaces in twenty minutes versus the hours or days of a solo hunt.

The fourth is the **automation of repetitive tasks that individually aren't worth a script**: generating boilerplate for a new endpoint, migrating a dozen files from an obsolete pattern to a current one, updating strings in several languages in sync. They're jobs that on their own don't justify writing an ad-hoc tool, but added up they erode hours every week. Entrusting them to an agent with a clear prompt is precisely the ideal use case.

The fifth is the **cross-audit**: reading a colleague's PR looking for bugs, security issues or convention violations; running a compliance check on a repo before release; verifying that a third-party library you're about to integrate doesn't bring surprises. Here Claude Code works as a parallel, tireless reviewer that applies a checklist without forgetting pieces.

That said: it **doesn't make sense** to call in an agent for a task you solve in thirty seconds by hand, nor for situations where code confidentiality is critical and you don't have a corporate policy governing what can leave the perimeter, nor, more banally, if you're not willing to invest a bit of time in writing clear, verifiable prompts. The agent doesn't relieve you of technical responsibility: it relieves you of the mechanical and repetitive part, leaving you more time for the interesting one.

There's also an aspect that often only gets discovered after a while: the **compound value of the ecosystem**. The first sessions seem like an experiment: you make a minimal `CLAUDE.md`, fire off a few prompts, see what it answers. But by the third or fourth project something interesting happens: you realize you reuse the same patterns, the same team conventions, the same prompt snippets. At that point it's worth promoting them to custom Skills, custom slash commands, specialized subagents. From there on, startup times on a new project plummet, because you don't start from zero but from a mature *kit* that already knows your house rules: preferred stack, review conventions, commit language, build tools, security checklist. The first project costs you, from the third you start gaining, and from that moment the ecosystem becomes an asset.

### 1.4 The learning curve

It's worth pausing for a moment on the most recurring concern of those approaching an agentic tool for the first time: *how steep is the curve, and how much am I going to disrupt the way I work?* The honest answer is: less than you fear, if you come from the *"I ask something in chat → I copy and paste the code into the editor → I adapt it to my project"* pattern. That way of working is already half the road to Claude Code. The difference lies in eliminating the copy-paste: the model writes directly in your repository, under your eyes, with the ability to read the real context instead of having to reconstruct it every time in words. What changes isn't the nature of the work (thinking about the problem, formulating a clear instruction, evaluating the result), but the *medium*: from the browser to the terminal, from pasting to supervising.

The cognitive jump, in other words, is incremental. You go from **doing** the code in first person to **directing and verifying** whoever does it. Technical responsibility remains intact: reading what the agent proposes, understanding it, accepting or correcting it. What shifts is the allocation of time: fewer minutes spent typing what you already know, more minutes spent deciding *what* needs to be done, *how* it should be tested, *which* edge cases deserve attention. For those used to programming with care, it's a natural shift of gear; for those looking for a shortcut to avoid thinking, a disappointment, because Claude Code amplifies the developer's choices without replacing them.

In practical terms, this guide takes you from zero to operational in a day of active reading and a few sessions on a real project. The first week you'll feel a bit slower than usual, because you're learning a new *medium*. From the second onwards the balance starts to turn, and on the first project where you add a well-made `CLAUDE.md` and a custom skill you'll notice it without needing benchmarks.

### 1.5 The Claude model timeline

Claude Code is the CLI, but the work is done by the model running inside it, and between late 2025 and autumn 2026 Anthropic has released models at such a pace that it's worth fixing the sequence before diving into the operational chapters. Knowing the differences between one release and the next isn't a collector's hobby of acronyms: it changes the way you choose the model with `/model` and the effort level with `/effort` (chapter 4), the cost of sessions and even the way you write prompts. The starting point is Opus 4.5, which arrived in November 2025 a few weeks after Sonnet 4.5 (September 29) and Haiku 4.5 (October 15); the latter remained the reference Haiku for a year, until Haiku 5.5 (October 7, 2026). What follows is the snapshot as of October 30, 2026, reconstructed from the official Anthropic documentation and the Claude Code changelog; like the whole book, it's a *snapshot* destined to age, so the volatile details (prices, default models of the plans, effort levels) should always be re-checked on the Anthropic site.

Two caveats for reading the prices in the table below, expressed in dollars per million tokens (input/output). The first: from Opus 4.7 onwards Anthropic uses a **new tokenizer** that, for the same text, produces about 30% more tokens (for Sonnet 5 the official estimate is between 1.0 and 1.35 times, depending on the content), so the price per million tokens of the recent models isn't directly comparable with that of Opus 4.6 or Sonnet 4.6. The second: from generation 5 onwards the real cost of a session depends more and more on the **cache** and on the **default effort**, which change from model to model, and less and less on the list price alone; I discuss this in the operational lesson at the end of the section.

<!-- verified on October 30, 2026 against the Anthropic documentation (models overview, pricing, model-deprecations) and the Claude Code CHANGELOG -->

| Date | Model | $/MTok | In one sentence |
|----------|-------------|-------|--------------------|
| Nov 24, 2025 | Opus 4.5 | 5 / 25 | Opus at a third of the price, effort arrives |
| Feb 5, 2026 | Opus 4.6 | 5 / 25 | The first 1M-token Opus |
| Feb 17, 2026 | Sonnet 4.6 | 3 / 15 | The everyday Sonnet, also at 1M |
| Apr 7, 2026 | Mythos Preview | by invitation | Restricted preview of the class above Opus |
| Apr 16, 2026 | Opus 4.7 | 5 / 25 | More literal, more reliable on agents |
| May 28, 2026 | Opus 4.8 | 5 / 25 | It learned to say "I don't know" |
| Jun 9, 2026 | Fable 5, Mythos 5 | 10 / 50 | The class above Opus |
| Jun 30, 2026 | Sonnet 5 | 2 / 10 | The most agentic Sonnet, and it costs less |
| Jul 24, 2026 | Opus 5 | 5 / 25 | Close to Fable 5, at half the price |
| Sep 1, 2026 | Fable 5.1, Mythos 5.1 | 10 / 50 | Same list price, cache at a quarter |
| Sep 22, 2026 | Opus 5.5 | 4 / 20 | The new default, almost at Fable level |
| Sep 28, 2026 | Sonnet 5.5 | 2 / 10 | Faster and more frugal with tokens |
| Oct 7, 2026 | Haiku 5.5 | 0.10 / 0.50 | The small one with 1M tokens and adaptive thinking (price up to 100K prompt tokens) |

The detailed cards for each model, with what's new compared to its predecessor, the impact on Claude Code, the price and the best use case, are collected in [Appendix D](appendix-d-models.md#appendix-d--model-timeline); here remains the summary needed to find your way around the operational chapters.

#### Today's defaults in Claude Code

On the Anthropic API the aliases resolve as follows (on Bedrock, Google Cloud and Microsoft Foundry the mapping may differ, and it's documented in the [model configuration](https://code.claude.com/docs/en/model-config)):

| Alias | Model | Default effort |
|---|---|---|
| `opus` | Opus 5.5 | `medium` |
| `sonnet` | Sonnet 5.5 | `medium` |
| `haiku` | Haiku 5.5 (since v2.1.293) | `medium` |
| `fable` | Fable 5.1 | `high` |
| `opusplan` | Opus 5.5 in Plan Mode, Sonnet 5.5 during execution | as above, per phase |

All the models in the table have the native 1M-token window, without the `[1m]` suffix.

<!-- verified on October 30, 2026 against the model-deprecations page ("Model status" table) -->

On the opposite front, that of the outgoing models, at the end of October 2026 there are two dates to keep an eye on, valid for the Anthropic API (Bedrock and Google Cloud set their own calendars). Sonnet 4.5 has been deprecated since September 30, 2026 and will be retired on November 30, 2026, with Sonnet 5.5 as the recommended replacement; Haiku 4.5 is still active and has no retirement date: the official page only says it won't be retired before October 15, 2026, that is, at any time after a notice of at least 60 days; those who still use it for bulk work would do well to move to Haiku 5.5 and to check the [model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) page periodically.

The operational lesson of this sequence is the same one that runs through the whole book, from the logic of `opusplan` ([section 5.5](05-plan-mode.md#55-opusplan-the-right-model-for-the-right-job)) to the model routing of subagents (chapter 12): there is no "best model", there is the right model for the task, and the scale from Haiku to Fable is a scale of cost as well as of capability. The last few months add two corollaries. The first is that the scale has compressed: Opus 5.5 works close to Fable 5.1 and Sonnet 5.5 close to Opus 5.5 on many tasks, so climbing a step is worth it only when your own checks, not the benchmarks of the announcements, show that the lower step isn't enough. The second is that the list price is no longer the only number to look at, because tokenizer, cache discount (from the standard 10% to the 5% of Opus 5.5 and Sonnet 5.5 and the 2.5% of Fable 5.1) and default effort change the real cost of a session more than the price per million tokens does. In the practice of late October 2026 this translates into Opus 5.5 as the default, Sonnet 5.5 for execution and medium-complexity subagents, Haiku 5.5 for bulk and mechanical work, and Fable 5.1 for the few tasks where the higher class is really needed.

### 1.6 Model and harness: what turns a model into an agent

The previous section talked about models, but a model on its own doesn't open files, doesn't run tests and doesn't read a compiler's output: it receives text and produces text. What turns it into an agent capable of working on a repository is the layer of software around it. The official documentation gives it a precise name: Claude Code is the layer around the model that provides the tools and manages the context the model sees, and this layer is what the term **agentic harness** refers to ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). Understanding the distinction helps you reason better about everything else in the book, because many of the levers in your hands (permissions, `CLAUDE.md`, skills, MCP, subagents) don't act on the model, but on the harness.

#### The brain and the body

A useful metaphor, as long as you don't take it literally, is that of the brain and the body. The **model** is the brain: it reads the context it's given, reasons, decides which step to take and with which tool. The **harness** is the body, with the hands and the tools: it builds the system prompt, makes the tools available and describes their use, materially executes the calls, applies the permissions, decides what enters the context window and what leaves it when it fills up. The documentation says it explicitly: the agentic loop is powered by two components, the models that reason and the tools that act, and without tools Claude can only answer with text.

From this follows a fact that surprises those coming from chat: **the same model can give very different results in different harnesses**. The system instructions change, the list of tools changes, their descriptions change, the way the context is compacted changes, and so does the point at which the agent has to stop and ask. Anthropic has given a concrete measure of this: in the article [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) it recounts that Claude Sonnet 3.5 reached the state of the art on SWE-bench Verified after a series of precise tweaks to the tool *descriptions*, without changing the model. Already in 2024, in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), the company suggested investing as much effort in the interface between agent and computer (it called it ACI) as goes into interfaces for human beings.

Claude Code itself adapts the harness to the model. A documented example: the tools for keeping a task list (`TaskCreate`, `TaskList` and the like) are active by default only on models up to Opus 4.7 and Sonnet 4.6 and on Haiku 4.5, while on the more recent models they're left out because, as the [tools reference](https://code.claude.com/docs/en/tools-reference) explains, those models follow multi-step work without a written checklist and the tool definitions take up context. It's the same brain changing body depending on what it needs.

#### The agentic loop

The basic operation is a loop, already mentioned at the start of the chapter. The documentation sums it up in three intertwined phases (gathering context, acting, verifying results), but for those observing it from outside it's useful to break it down a bit further:

1. **Goal**: the user describes what they want to achieve.
2. **Context gathering**: the agent searches for the relevant files, reads them, consults `CLAUDE.md` and any command output.
3. **Plan**: it decides the sequence of steps, implicitly or, in Plan Mode, explicitly and subject to your approval ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)).
4. **Action via tools**: it modifies a file, launches a command, queries a service.
5. **Observation**: it reads the result of the action, that is, the test output, the compiler error, the API response.
6. **Iteration**: it corrects course and starts again, until the task is complete or a decision from you is needed.

Point 5 is what distinguishes an agent from a code generator. Anthropic insists that at every step the agent must receive a *"ground truth"* from the environment (the result of a call, the outcome of running the code): that's why it matters that the harness can run tests and builds and return the outcome to the model, instead of limiting itself to writing files. You stay inside the loop: you can interrupt at any time with `Esc` or queue a correction while the agent works.

Around the loop the harness manages three things the model can't manage on its own. The first is the **context**: the window contains the conversation, the files read, command output, `CLAUDE.md`, memories, loaded skills and system instructions; when it approaches the limit, Claude Code first removes the oldest tool outputs and then summarizes the conversation, with the risk that instructions given at the beginning get lost ([chapter 8](08-context.md#8-context-management), in particular [section 8.5](08-context.md#85-compression-compact-and-clear)). The second is **permissions**: it's the harness, not the model, that establishes which actions require confirmation, through the permission modes and the rules in `settings.json` ([chapter 9](09-security.md#9-security-permissions-and-guardrails)). The third is the relationship between **system prompt and persistent instructions**: Claude Code's system prompt is defined by Anthropic, while `CLAUDE.md` is the part you write and that the harness injects into every session. That's why the documentation recommends putting durable rules in `CLAUDE.md` rather than entrusting them to the conversation history, which compaction can prune.

#### The fundamental tools

Every coding harness, regardless of the vendor, revolves around a fairly stable core of tools. The table lists them by function and reports, alongside, the exact name of the tool in Claude Code according to the official [tools reference](https://code.claude.com/docs/en/tools-reference): these are the strings you'll use in permission rules, in subagent tool lists and in hook matchers.

| Function | Tool in Claude Code | Why it matters |
|---|---|---|
| File reading | `Read` | Without reading the real code the model works from memory and makes things up |
| Writing and editing | `Write`, `Edit` | `Edit` replaces an exact, unique text: targeted changes, verifiable in a diff |
| Code search | `Glob`, `Grep` (see the clarification below the table) | Finding the right files before reading them saves context |
| Shell | `Bash`, `PowerShell` | Tests, build, git: this is where verification comes from |
| Web | `WebSearch`, `WebFetch` | Up-to-date documentation beyond the training cutoff |
| Long-running processes | `Bash` in background, `Monitor` | Dev servers and watch builds without blocking the loop |
| Planning and tasks | `EnterPlanMode`, `ExitPlanMode`, `TaskCreate` and related | They separate thinking from doing and keep track of the steps |
| Delegation | `Agent` | A subagent works in a separate context and returns a summary |
| Questions to the user | `AskUserQuestion` | Multiple-choice questions to clarify requirements before acting |
| External integrations | MCP server tools, `ToolSearch` | They extend the agent beyond the filesystem; schemas are loaded on demand |

Two clarifications, because the details change from platform to platform. On Windows `Glob` and `Grep` are part of the default set; on macOS, Linux and WSL Claude Code omits them and searches with `find` and `grep` through `Bash`, which in that context run built-in versions of `bfs` and `ugrep`. As for long-running processes, in unattended sessions (`-p`, Agent SDK, CI, cloud sessions) a command launched in the background has a time limit of 30 minutes, extendable up to 2 hours (since v2.1.285; since v2.1.288 the limit no longer applies in interactive terminal, desktop and VS Code sessions), and is managed with `/tasks`. Finally, the table isn't the complete list: the tools reference documents quite a few others, for example `LSP` (code diagnostics and navigation through a language server).

#### The parts of a harness

So far we've talked about the harness as a single block, but it's worth taking it apart, because each of its parts is a distinct lever. Two open source projects published in 2026 help to see them, precisely because they expose them explicitly.

The first is **DeepSeek Harness** (`dsh`), DeepSeek's open source harness, MIT-licensed and written in TypeScript, which presents itself with the motto *"everything is a plugin"*: every part of the product, including the adapter to the model, the tool registry, the session log and the agentic loop itself, is a module that can be replaced via configuration, with no privileged core to modify. Scrolling through the packages of its repository you get, in effect, the inventory of a complete harness: the **session** and its persistence, the **system prompt** and the context, the adapter to the **model**, the **tools** with their descriptions, the **shell** and the **filesystem**, context **compaction**, **permissions** and the **sandbox**, **skills**, **subagents**, the **plan**, **MCP** servers. They are, under almost identical names, the same pieces that in Claude Code you find scattered between this chapter and the following ones.

The second is **Harness²** from Google Research, a research framework (Apache 2.0, in Python, presented in October 2026 together with a scientific paper) that starts from a definition very close to the one in this section: the harness is the system around the model that allows it to act as an agent, that is, prompt, tools, memory, skills and orchestration. Harness² identifies eight modifiable components (system prompt, guardrails, memory, guidance on tool use, subagents, skills, scripts and plugins) and improves them automatically, trying out changes on the same task and composing the ones that work, **without touching the model's weights**. On the project's benchmarks a single pass of this kind improves the results of models such as GLM-5 and Gemini 3.5 Flash compared to their starting harness. It isn't a product (it uses OpenCode or Codex as executors and the README specifies that it's not an official Google product), but it's the most direct demonstration of this section's thesis: with the same brain, working on the body changes the result.

For those using Claude Code the lesson is practical. You can't touch the system prompt, but almost all the other parts you can: `CLAUDE.md` and skills work on the context, permission rules and the sandbox on the guardrails, subagents on delegation, hooks, plugins and mods on the behavior around the loop. When an agent fails in a repeatable way, before changing model it's worth asking which of these parts is misconfigured.

#### A homemade harness

To understand how much work a harness does it's worth looking at the smallest possible one, the one you build on top of the API. The mechanism is described in the documentation on [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview):

1. your application calls the API passing the conversation and the tool definitions (name, description, parameter schema);
2. if the model decides to use a tool, the response ends with `stop_reason: "tool_use"` and contains one or more `tool_use` blocks with the tool name and the arguments;
3. your code performs the operation;
4. a new call sends the result back in a `tool_result` block;
5. this repeats until the model responds with the final text.

This is, literally, a harness: about twenty lines of code. The model executes nothing, it only asks; everything else is done by the program around it. And it's precisely "everything else" that separates a lab loop from a production harness: deciding which actions to allow without asking, isolating dangerous commands, preventing a gigantic output from saturating the context, saving and resuming sessions, letting the user add their own tools. Those who want a more robust starting point without rewriting everything have the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), which offers in Python and TypeScript the same tools, the same agentic loop and the same context management as Claude Code, with permissions, sessions, hooks, subagents and MCP.

How far it is from the twenty lines to a product you find out by doing. That's what I did with **Hernesto** ([github.com/mavidasnc/hernesto](https://github.com/mavidasnc/hernesto)), a terminal agent in Python born as a simple CLI for chatting with models through OpenRouter and grown, one step at a time, into a small harness: an agentic loop, tools for files, shell, web search and download, IMAP mail, sending email, Telegram messages and MCP servers, a context built from Markdown files, and skills. Every additional tool required an additional rule: paths confined to the working folder, patterns of dangerous commands that ask for confirmation, mandatory confirmations for sending an email or moving a message to the trash, a spending cap per session. And the README admits the most important limit, which is also the most useful lesson: the `run_command` tool has no real sandbox, so the confirmation protects against distraction, not against a model that wanted to get around it. That's exactly the distance separating a homemade harness from one like Claude Code, which enforces that fence at the operating system level.

#### What makes a harness good

Put together, the pieces point to four criteria for judging a harness, Claude Code included.

- **Permissions**: granular per tool and per path, with different modes for different contexts; in Claude Code they range from the manual one, which asks before every modification and command, to auto mode, in which a classifier evaluates the actions and blocks the risky ones, today the starting mode of interactive sessions ([chapter 9](09-security.md#9-security-permissions-and-guardrails), in particular [section 9.5](09-security.md#95-dangerous-modes)).
- **Sandboxing**: a boundary enforced by the operating system, not by the model's good will. Claude Code's [Bash sandbox](https://code.claude.com/docs/en/sandboxing) uses Seatbelt on macOS and bubblewrap on Linux and WSL2 to limit the files and network domains reachable by commands (on native Windows it isn't supported).
- **Context management**: automatic compaction, on-demand loading of skills and MCP schemas, subagents with their own window ([chapter 8](08-context.md#8-context-management)).
- **Extensibility**: the ability to add knowledge, tools and automations without touching the product, which in Claude Code goes through skills, MCP ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), subagents ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)), hooks, plugins and mods, which since v2.1.287 change interface and behavior from the inside ([section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside)), summarized in the map of [section 14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map).

With this key, [section 1.2](#12-claude-code-compared-to-lovable-replit-and-other-ai-environments) can be seen from another angle: there we compared product categories (app builders, browser IDEs, CLIs) from the point of view of those who use them, here we looked under the hood. App builders and in-IDE agents are harnesses too, just with different choices about where the code runs, which tools are exposed and how much control stays with the user. The point-by-point comparison between Claude Code and the other coding harnesses, with the same template for each, is in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

### 1.7 From prompt engineering to graph engineering

Anyone following the debate on agents has seen, in a few years, a series of labels go by that all end in "engineering": prompt, context, harness, loop and, most recently, graph. Read in a row they look like fads taking turns, and in part they are, because each term is born on a blog or a post and spreads at the speed of social media. Beneath the label, however, there's a real shift in the point where the developer puts their work, and the most useful way to read it is as a series of **layers that add up**, not of phases that replace one another: the prompt stays inside the context, the context stays inside the harness, the harness stays under the loop, and each layer inherits the flaws of the one beneath it. The table reports the period in which each term took hold, not the date the practice was born, which is often earlier.

| Phase | Period | Question | What changes | Where in the book | Reference |
|----------|-------|-----------|-------------|--------|--------|
| Prompt engineering | 2020-2022 | How do I phrase the request? | The output depends on the phrasing | Ch. 6 | — |
| Context engineering | June 2025 | What should the model see? | The whole window is curated, at every turn | Sec. 6.4.4, chs. 7, 8 | [Lütke](https://x.com/tobi/status/1935533422589399127), [Karpathy](https://x.com/karpathy/status/1937902205765607626) |
| Harness engineering | February 2026 | In which environment does the agent work? | Tools, permissions, checks, permanent corrections | Sec. 1.6, chs. 9, 13, 16 | [OpenAI](https://openai.com/index/harness-engineering/), [Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) |
| Loop engineering | June 2026 | Who writes the next prompt? | The human leaves the turn-by-turn loop | Secs. 15.11, 15.12 | [Osmani](https://addyosmani.com/blog/loop-engineering/) |
| Graph engineering | July 2026 | Who controls whom among agents and loops? | From the single loop to the network of loops | Ch. 12, sec. 15.11 | [Steinberger](https://x.com/steipete/status/2078277297791189132), [LangChain](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) |

#### Prompt engineering

It's the oldest layer and the best known: the art of phrasing the request so that the model produces what's needed. The term spreads with GPT-3, in 2020, when it becomes evident that a few well-chosen examples inside the prompt are enough to make it perform new tasks, and explodes with ChatGPT at the end of 2022; its paternity is disputed among several authors and I don't attribute it here. Compared to before, when teaching a model a task required training it, the lever becomes the text of the request. In Claude Code the prompt is still the starting point of every session, with the peculiarity that in a terminal the prompt doesn't produce an answer but an action: it's the subject of [chapter 6](06-prompt-engineering.md#6-prompt-engineering-writing-effective-prompts).

#### Context engineering

In June 2025 Tobi Lütke, CEO of Shopify, writes on X that he prefers "context engineering" to "prompt engineering", because it better describes the core skill, that is, providing all the context that makes the task solvable; a few days later, on June 25, Andrej Karpathy picks it up, speaking of the art of filling the context window with the right information for the next step. On September 29, 2025 Anthropic formalizes the concept in [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), defining it as the set of strategies for curating and maintaining the optimal set of tokens during inference. The change is one of scale: you no longer optimize a message, but the entire state of the window (system prompt, tools, files read, history, memory), and you do it at every turn. In the book it corresponds to [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choosing-what-goes-into-the-window), to [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) on `CLAUDE.md` and Auto Memory and to [chapter 8](08-context.md#8-context-management) on context management.

#### Harness engineering

On February 5, 2026 Mitchell Hashimoto recounts in [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) the rule he calls *engineering the harness*: every time the agent makes a mistake, you invest the time needed so that it never makes it again, with persistent instructions and tools that let it check itself. In the same month OpenAI publishes a write-up titled precisely "Harness engineering", by Ryan Lopopolo, and the term takes hold. The question stops being what the model sees and becomes which environment it works in: which tools it has, which permissions, which checks correct it. It's what [section 1.6](#16-model-and-harness-what-turns-a-model-into-an-agent) calls the harness, and what the following chapters spell out in permissions (chapter 9), hooks (chapter 13) and the comparison between harnesses in [chapter 16](16-harnesses.md#16-harnesses-claude-code-and-the-other-coding-agents).

#### Loop engineering

In early June 2026 Boris Cherny, head of Claude Code at Anthropic, says in an interview that he no longer writes prompts to Claude, but loops that run on their own; on June 7 Addy Osmani gives the practice a name in the article [Loop Engineering](https://addyosmani.com/blog/loop-engineering/), placing it "one floor above the harness" and warning that a loop left unsupervised fails, precisely, unsupervised. The term is a few months old, but it already has converging definitions and a first empirical study on arXiv. The change is sharp: the developer no longer converses turn by turn, but designs the system that generates the next prompt, the trigger (a schedule, a repository event) and above all a stopping condition that a machine can verify. In Claude Code the building blocks are `/loop` and `/schedule` (chapter 4), the [dynamic workflows](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows) of section 15.11 and `/goal`, which fixes the completion condition ([section 15.12](15-advanced-workflows.md#1512-giving-a-verifiable-goal-goal)).

#### Graph engineering

It's the youngest term and the most fragile. It was amplified by Peter Steinberger with a post on X on July 18, 2026 asking whether people were still talking about loops or had already moved on to graphs; he didn't coin it, because isolated uses date back to 2024, and four days later LangChain claimed to have been practicing it for three years, defining it with a certain irony as the latest product of X's content factory. Today at least three meanings circulate: a workflow graph that imposes predetermined paths on one or more agents, in the style of LangGraph; a network of agents and loops that check each other; a use of knowledge graphs to build the context, which however belongs to context engineering. In this book I use it in the second sense: the single loop becomes a building block, and the developer's job consists of deciding which agents exist, who verifies whom and at which point a human being signs off. The corresponding building blocks are the subagents and Agent Teams of [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work) and, on a larger scale, the dynamic workflows of section 15.11. In six months the label may have deflated; the problem it describes, coordinating several agents without losing control, will remain.

#### The counterpoints

Alongside this sequence circulate labels that aren't part of it, and it's worth knowing where to place them. **Vibe coding**, christened by Karpathy in February 2025, isn't an engineering but a style: accepting generated code without reading it, convenient for a prototype and dangerous elsewhere. **Agentic engineering**, proposed by the same Karpathy in early February 2026, is instead an umbrella label for the work of those who orchestrate agents and supervise them instead of writing the code, and it contains harness, loop and graph. **Spec-driven development**, pushed among others by GitHub's Spec Kit in September 2025, is a parallel practice that makes the specification the source of truth, and is a close relative of Plan Mode ([chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write)).

#### The operational lesson

The dates in this section will age quickly, and the most recent names may not survive the year; what remains is the direction. At each layer the developer moves away from the single answer and closer to the system that produces the answers, but no layer makes the previous one useless: a loop built on a confused context repeats the confusion at every turn, and a network of agents without reliable checks multiplies errors instead of correcting them. That's why the book proceeds from the bottom up: first the prompt and the context, then permissions, hooks and extensions, finally subagents, workflows and verifiable goals. It's worth climbing a layer only when the one below holds, and that's a rule that doesn't depend on the next label to come.

---

> ← [Preface](00-preface.md) | [Index](README.md) | [2. Installation and setup](02-installation.md) →
