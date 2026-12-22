# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Advanced workflows and tips](15-advanced-workflows.md) | [Index](README.md) | [17. Conclusions: why CLI and not just chat](17-conclusions.md) →

---

## 16. Harnesses: Claude Code and the other coding agents

In [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent) we separated two things that in everyday language often end up under the same label: the **model**, which reasons and produces text, and the **harness**, that is, the program that gives it access to files, the shell and the web, and that manages the agentic loop, the context and the permissions. This chapter starts from there and takes one more step: it places Claude Code next to other coding harnesses and compares them with the same yardstick.

Why a comparison in a book dedicated to Claude Code? For three practical reasons. The first is that the same model, placed in different harnesses, produces different results: the available tools change, as do the way the context is compacted, the confirmations requested and the system instructions. Understanding what the harness does helps you understand what you are really evaluating when you judge "the AI". The second is that Claude Code is not the only sensible choice, and there are cases (non-Anthropic models, open source requirements, corporate constraints on vendors) where another tool is the better fit. The third is that many concepts in this book (persistent instructions, skills, MCP, hooks, subagents) now exist, with different names and details, in the other harnesses too: knowing how to recognize them makes your work more portable.

A word of caution about method. This is the most volatile chapter in the book: products, model names, prices and features change within weeks. Every fact reported here was verified against the official documentation of the respective vendors **as of October 2026**, and where an official confirmation was missing we say so explicitly. Before making purchasing decisions, recheck the sources listed in [Appendix B](appendix-b-sources.md#appendix-b--sources).

>
> **Facts verified on October 30, 2026.** At the closing of this edition, the following were rechecked against the official documentation: the names of the cloud providers through which Claude Code can be used and, for Codex, the available OpenAI models, the retirement of GPT-5.5, the context window and the ChatGPT plans with their prices. Where the text gives no date, this is the reference.
>

### 16.1 Comparison criteria: the common scheme

To keep the comparison readable, each harness is described with the same ten-item scheme.

1. **Supported models**: only the vendor's own, or third-party ones too, including local models.
2. **Architecture**: open or closed source, license, implementation language, installation method.
3. **Agentic loop, permissions and sandbox**: how the harness decides what it can do without asking, and whether there is isolation at the operating system level.
4. **Native tools**: the tools the model finds ready to use, without extensions.
5. **Extensibility**: persistent instructions (`CLAUDE.md`, `AGENTS.md`), skills, plugins, hooks, MCP, subagents or their equivalents.
6. **UX**: terminal, IDE extensions, desktop app, web.
7. **Context and costs**: compaction, access modes (subscription, API key, credits).
8. **Strengths**.
9. **Limitations**.
10. **Who it is for**.

Two clarifications. First: the scheme compares harnesses, not models. Saying "Codex is better than Claude Code" or the reverse mixes the two things up, because a substantial part of the result depends on the chosen model and on the reasoning level that was set. Second: security has two distinct levels, which are best kept separate. **Permission rules** decide when the harness asks for confirmation; the **sandbox** is a fence imposed by the operating system, which holds even when the model runs a command the rules had not anticipated (a Python script that opens files on its own, for example). A harness can have excellent rules and no sandbox, and the difference matters when you let the agent work autonomously.

### 16.2 Claude Code (Anthropic)

This book has been talking about Claude Code for fifteen chapters, so here the scheme mainly serves to pin down the points of comparison, with references to the chapters where each aspect is covered in depth.

**Supported models.** Claude models only. Access goes through a subscription (Pro, Max, Ultra, Team, Enterprise), a Console account with an API key, or cloud providers: Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform (formerly Vertex AI; Google's full name for it is Gemini Enterprise Agent Platform) and Microsoft Foundry. The documentation on LLM gateways is explicit: Anthropic does not support routing Claude Code to non-Claude models through a gateway. The free claude.ai plan does not include Claude Code. Choosing the model and the effort level is covered in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline) and in [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write) (`opusplan`).

**Architecture.** Proprietary, closed-source software. The license file of the public repository `anthropics/claude-code` reads: "© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service". The repository contains the README, the changelog, examples and plugins, not the product's code. It installs as a native binary (official installer, Homebrew, WinGet, apt/dnf/apk repositories, or npm, which installs the same binary anyway); the implementation language is not stated in the official documentation. The details are in [chapter 2](02-installation.md#2-installation-and-setup).

**Agentic loop, permissions and sandbox.** Six permission modes (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) and `allow`/`ask`/`deny` rules per tool and pattern; `deny` rules hold in every mode, including `bypassPermissions`. Since v2.1.284, auto mode (a classifier that evaluates every action in the background) is the initial mode of interactive sessions in the terminal and in VS Code, on every plan and provider, when nothing sets another mode. There is also an operating-system-level sandbox for shell commands and their child processes: Seatbelt on macOS, bubblewrap on Linux and WSL2, with the network filtered by an external proxy and no preauthorized domains; native Windows and WSL1 are not supported by the sandbox. The whole topic is in [chapter 9](09-security.md#9-security-permissions-and-guardrails).

**Native tools.** The official list is long and covers reading and editing files (Read, Edit, Write, NotebookEdit), search, shell (Bash, PowerShell, Monitor for long-running processes), web (WebFetch, WebSearch), subagents, task list, plan mode and worktrees, scheduling, skills and MCP, structured questions to the user. A detail that shows how much the harness works "under the hood": on macOS, Linux and WSL, with the native binary (since v2.1.117; the npm installation is unchanged), the Glob and Grep tools are not active by default and search goes through `find` and `grep` via the shell, run on bundled versions of `bfs` and `ugrep`; if the Bash tool is denied by the permissions, Glob and Grep become available again.

**Extensibility.** This is the area where Claude Code is most articulated: hierarchical `CLAUDE.md` files and Auto Memory ([chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory)), skills ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)), MCP ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), subagents ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)), hooks ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)), plugins with marketplaces ([chapter 14](14-plugins.md#14-plugins-distributable-packages)) and, since v2.1.287, mods: plugins with a JavaScript or TypeScript module that runs inside Claude Code and can redesign its interface and intercept tool calls and prompts ([section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside)). The overall map is in [section 14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map). One piece of news that directly concerns this chapter: since v2.1.277 Claude Code reads `AGENTS.md` natively, but by default **only if it finds no `CLAUDE.md`** in the working directory or above it. We discuss this in section 16.7.

**UX.** The CLI is the complete surface; around it there are the VS Code extension (also installable in Cursor), the JetBrains plugin (in beta), the desktop app (macOS and Windows; Linux in beta), Claude Code on the web and from the Claude mobile app, plus integrations with Slack, GitHub Actions and GitLab CI/CD. The documentation specifies that all surfaces rely on the same engine. To build your own agents there is the Agent SDK (Python and TypeScript), which exposes the same loop and the same tools.

**Context and costs.** Manual and automatic compaction, `/context` to read where the token budget goes, 1M-token windows on the models that support them: that is [chapter 8](08-context.md#8-context-management). On the financial side, as of October 30, 2026 Pro costs 20 dollars a month, Max 100 dollars a month (5x Pro usage, every five hours and every week), Ultra 200 dollars a month (10x Pro usage per week, with no five-hour window), and API usage is pay-as-you-go; the full table is in [section 2.1](02-installation.md#21-compatible-plans).

**Strengths.** The most complete and best integrated extension system of the three (hooks with many events, plugins and mods, subagents with model routing, Auto Memory); an operating system sandbox with network control; a granular and documented permission model; many surfaces with a single engine; the ability to use it through the major cloud providers, which matters in companies with existing contracts.

**Limitations.** It is tied to Claude models: if your task works better with another model, or if your company has chosen another vendor, Claude Code is not the right option. The code is closed, so you cannot inspect the system prompt or modify the agentic loop, and the behavior can change with an update without you being able to see why. The abundance of mechanisms has a real learning cost (the length of this book proves it). Finally, the sandbox does not cover native Windows.

**Who it is for.** Those who have already chosen Claude models and want the tool Anthropic invests in first; teams that want to standardize permissions, hooks and plugins; those who need to move from the terminal to the IDE to the web without changing logic.

### 16.3 OpenAI Codex

**What "Codex" means today.** The name refers to a family of OpenAI products: the **Codex CLI** (the terminal coding agent, open source), the **IDE extension** (VS Code and Cursor, Windsurf, while Xcode and JetBrains offer their own integrations in which Codex is chosen as the agent), **Codex Cloud** (tasks run in cloud containers starting from a GitHub repository, reachable from `chatgpt.com/codex`) and the Codex experience inside the **ChatGPT desktop app**: according to the official release notes, the Codex app merged into the ChatGPT desktop app in July 2026. Added to these are code review on GitHub (`@codex review`), a GitHub Action and an SDK for TypeScript and Python. The documentation has moved too: the `developers.openai.com/codex` addresses now redirect to `learn.chatgpt.com`. In this section we focus on the CLI, which is the direct equivalent of Claude Code.

**Supported models.** With access through ChatGPT, Codex uses OpenAI models. The documentation lists GPT-6 Astra as the most capable model for complex work across code, apps and research, GPT-6.1 Sol for complex, repeated, long-running work at a lower cost, GPT-6.1 Terra for writing, visual understanding and computer use, and GPT-6 Luna for focused, high-volume tasks; GPT-5.5 was retired from Codex for ChatGPT sign-ins on October 14, 2026 (API key sessions are not affected). Unlike Claude Code, Codex allows **third-party providers** via configuration (`model_provider` in `config.toml`): the built-in providers include Ollama, LM Studio and Amazon Bedrock, and the `--oss` flag runs the agent on a local model. The stated constraint is that a custom provider must expose an endpoint compatible with OpenAI's Responses API: Chat Completions-only endpoints are not supported.

**Architecture.** The CLI is open source under the **Apache-2.0** license in the `openai/codex` repository, written almost entirely in **Rust**. The SDK and the app server live in the same repository; the documentation instead declares the IDE extension and Codex Cloud **not open source**. It installs with the official script, with npm (`@openai/codex`), with Homebrew or by downloading the binaries from the GitHub releases.

**Agentic loop, permissions and sandbox.** The security model combines two axes: the **sandbox mode** (`read-only`, `workspace-write`, `danger-full-access`) and the **approval policy** (`on-request`, `never`, or a granular configuration). In folders under version control the default is `workspace-write` with `on-request` approvals: the agent reads, edits files and runs commands inside the workspace, and asks for confirmation to leave it; in folders without version control it starts read-only. The network is **disabled by default** in the local sandbox (it is enabled in the configuration), while Codex Cloud has Internet access on by default, configurable per domain. The sandbox is at the operating system level on all three platforms: Seatbelt on macOS, bubblewrap on Linux and WSL2, a dedicated native sandbox on Windows. The `.git`, `.agents` and `.codex` directories stay read-only even inside writable roots. The `--yolo` flag, an alias of `--dangerously-bypass-approvals-and-sandbox`, removes both the sandbox and the confirmations: it is the conceptual equivalent of `bypassPermissions`, with the same warnings as in [section 9.5](09-security.md#95-dangerous-modes). There is also an automatic reviewer of approval requests (`auto_review`), conceptually close to Claude Code's auto mode.

**Native tools.** The documentation does not offer a single list of tools; from the configuration and hook references we find the shell, `apply_patch` for file edits, `view_image`, `update_plan` for the plan, `spawn_agent` for subagents, web search (by default on a cached index maintained by OpenAI, in live mode with `--search`) and the tools of MCP servers. The choice to edit files through patches rather than string replacement is one of the most visible design differences compared with Claude Code.

**Extensibility.** Codex today has a set of mechanisms very similar to Claude Code's, in some cases with identical names.

- **`AGENTS.md`** is the persistent instructions file: a global one in `~/.codex/`, then one for each level from the repository root to the current directory, concatenated so that the closest instructions prevail. There is an `AGENTS.override.md` that takes precedence, the total is limited to 32 KiB by default and `/init` generates the skeleton.
- **Configuration** in `~/.codex/config.toml` and, for trusted projects, in `.codex/config.toml`; the same file applies to CLI, IDE and desktop app.
- **MCP** as a client, with STDIO and Streamable HTTP servers (`codex mcp add`). The command that exposed Codex as an MCP server was removed in September 2026 in favor of the app server.
- **Skills** in the `SKILL.md` format, explicitly based on the open Agent Skills standard, looked up in `.agents/skills` (from the repository down to the current directory) and in `$HOME/.agents/skills`; they are invoked with the `$` prefix.
- **Hooks** with events that anyone who has read [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle) recognizes at once: `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` and others.
- **Subagents** active by default, with custom agents defined in TOML files (`~/.codex/agents/`, `.codex/agents/`) and three built-in agents (`default`, `worker`, `explorer`).
- **Plugins** that bundle skills, MCP servers and hooks, with a marketplace.

There is even an `/import` command which, according to the documentation, brings the configuration, projects and chats of Claude Code or Cursor into Codex. The reverse path also exists in Claude Code, where `/import codex` ([section 3.2](03-first-project.md#32-step-2-initialize-the-project)) brings into the session the instruction files, MCP servers, commands, subagents and skills configured for Codex (and does the same with Gemini CLI and Cursor), with `--dry-run` to preview what would be imported without writing anything: a clear sign of how closely the two products are chasing each other, and of how little it now costs to switch from one to the other.

**UX.** The CLI has a TUI with a wide set of slash commands (`/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`, `/agent`), the non-interactive `codex exec` mode for scripts and CI, the ability to attach images and to hand a session over to the desktop app with `/app`. The `/review` command runs a code review on uncommitted changes, on a commit or against a base branch, without touching the working tree.

**Context and costs.** `/compact` summarizes the conversation to free up tokens and automatic compaction kicks in according to configurable thresholds. The API models page lists a 1.05 million token context window and a 128K maximum output for GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra and GPT-6 Luna. On the financial side, Codex is included in all ChatGPT plans, with substantial differences: in the Free (0 dollars) and Go (8 dollars a month) plans it is limited to GPT-6 Luna in the desktop app; Plus (20 dollars a month) opens up web, CLI, IDE and iOS; Pro starts at 100 dollars a month (with 200 and 500 tiers) and currently has no five-hour window, although the plan's weekly limits still apply; Business costs 20 dollars per user per month with annual billing. Plus limits are expressed as estimated messages per five-hour window, highly variable depending on the model, and additional credits can be purchased. With an API key you pay as you go, but you lose the cloud features (code review on GitHub, Slack and the like). A detail not to be overlooked: ChatGPT Work and Codex share the same usage budget.

**Strengths.** Open source CLI, readable and modifiable; operating system sandbox even on native Windows, with the network closed by default; openness to third-party providers and local models; an extension ecosystem now comparable to Claude Code's and aligned on shared standards (`AGENTS.md`, Agent Skills, MCP); integration with the ChatGPT subscription many people already have.

**Limitations.** The best experience remains tied to OpenAI models and the ChatGPT login; external providers must speak the Responses API. The non-open-source parts (IDE extension, cloud) and the merger with the ChatGPT app make the product's perimeter less clear-cut than the repository suggests. The pace of change is extremely high: in September 2026 alone the documentation records the retirement of a model, the removal of the MCP server mode and an app server declared experimental and unsupported in production. The usage limits of the plans are estimates, not fixed quotas.

**Who it is for.** Those who already have a ChatGPT subscription or work with OpenAI models; those who want an open source harness with a serious sandbox; teams on Windows who want isolation without going through WSL; those who want to keep the door open to local models.

### 16.4 OpenCode

**Who develops it.** OpenCode presents itself as "the open source coding agent". The official repository, indicated by the `opencode.ai` documentation, is `anomalyco/opencode`; the site attributes the project to **Anomaly** (in the terms of service the company is Anomaly Innovations, Inc., based in San Francisco), and the old `sst/opencode` address redirects to the current repository. Beware of the name clash: the `opencode-ai/opencode` repository, a distinct project written in Go, is archived and its README explains that development continued under the name **Crush**, by the original author and the Charm team. When looking for documentation, it is therefore best to always start from `opencode.ai`.

**Supported models.** This is where OpenCode stands out the most: it is **provider-agnostic**. It uses the AI SDK and the Models.dev catalog to support over 75 providers, plus local models through Ollama, LM Studio and llama.cpp. You can sign in with a ChatGPT Plus/Pro subscription and with GitHub Copilot. With Claude the situation is different: the documentation explains that plugins exist to use a Claude Pro/Max subscription inside OpenCode, that **Anthropic explicitly forbids it** and that those plugins were removed in version 1.3.0; to use Claude in OpenCode you therefore need an API key. The team also offers two optional services: **OpenCode Zen**, a curated selection of tested models with pay-as-you-go pricing, and **OpenCode Go**, a low-cost subscription for open coding models (as of October 2026, 10 dollars a month, or 40 for the Go Plus tier, with limits expressed in dollars per model).

**Architecture.** **MIT** license, main language **TypeScript**. The architecture is client/server: launching `opencode` starts a TUI and a server, and the TUI is only one of the possible clients. `opencode serve` starts a headless HTTP server with an OpenAPI 3.1 specification, from which an SDK is generated. It installs with the official script, with the Node package managers (npm, Bun, pnpm, Yarn), Homebrew, Scoop, Chocolatey, Docker and others.

**Agentic loop, permissions and sandbox.** OpenCode organizes work into **primary agents**, switched with Tab: **Build** (all tools active, the default) and **Plan** (designed for analysis and planning, with file edits and the shell set to "ask"). Permissions are configured per tool with three values, `allow`, `ask` and `deny`, with patterns for shell commands (for example `"git *": "allow"` and `"rm *": "deny"`) and different rules for each agent. The thing to know is the default: by the documentation's own admission, **most permissions are `allow`**. The exceptions are access to directories outside the project and the `doom_loop` (the same tool call repeated three times with identical input), which ask for confirmation, and `.env` files, blocked by default. The permissions page does not describe any operating-system-level sandbox: we did not find in the official documentation a mechanism equivalent to Seatbelt or bubblewrap. In practice OpenCode relies on permission rules, and those who want isolation have to provide it themselves (container, VM, dedicated user).

**Native tools.** `bash`, `read`, `write`, `edit` (exact string replacement), `apply_patch`, `grep`, `glob`, `todowrite`, `webfetch`, `websearch` (available with the OpenCode team's providers or by enabling an external search service via environment variables), `skill`, `question` to ask the user questions, and an experimental `lsp` tool to query language servers. The built-in subagents are **General** (full access, for multi-step tasks and parallel work), **Explore** (read-only, for exploring the code) and **Scout** (read-only, for external documentation and dependencies); they can also be invoked by hand with `@`.

**Extensibility.**

- **`AGENTS.md`** is the instructions file, in the project root and in `~/.config/opencode/AGENTS.md`; `/init` generates it. For **compatibility with Claude Code**, if `AGENTS.md` is missing OpenCode reads `CLAUDE.md`, and it also consults `~/.claude/CLAUDE.md`; the behavior is disabled with the `OPENCODE_DISABLE_CLAUDE_CODE` variable. The `instructions` field of `opencode.json` adds further files, including via globs or URLs.
- **Configuration** in `opencode.json` (or `.jsonc`), with several levels that merge: global, project, managed by the organization.
- **Skills** in the `SKILL.md` format, looked up in `.opencode/skills`, but also in `.claude/skills` and `.agents/skills` (and in the corresponding global directories): skills written for Claude Code work without conversion, at least as far as the format is concerned.
- **Custom agents** as Markdown files in `.opencode/agents/` or in the JSON configuration.
- **MCP** local and remote, with OAuth handled automatically; the documentation warns that MCP servers weigh on the context, citing the GitHub one as an example.
- **Plugins** as JavaScript/TypeScript modules that hook into events (tool execution, file changes, permissions, sessions) and can add custom tools. It is the equivalent of Claude Code's hooks, but in the form of code rather than configured commands.

**UX.** Terminal TUI as the main surface (on Windows the documentation recommends WSL), desktop app in beta for macOS, Windows and Linux, a local web interface (`opencode web`), an extension for VS Code, Cursor, Windsurf and VSCodium (in practice it opens `opencode` in a split terminal and passes it the current selection), non-interactive mode with `opencode run`. Sessions can be shared with a public link, and the conversation is synchronized to OpenCode's servers: for this reason sharing is manual by default and can be disabled. `/undo` and `/redo` also revert file changes, but only inside a Git repository.

**Context and costs.** Automatic compaction on by default when the context fills up, with an option to prune old tool outputs. The cost depends entirely on the chosen provider: OpenCode itself is free, you pay for the model (API key, compatible subscription, Zen or Go).

**Strengths.** Freedom to choose the model, including local and open ones; MIT license and client/server architecture that lends itself to programmatic integration; declared compatibility with Claude Code's conventions (`CLAUDE.md`, `.claude/skills`), which lowers the cost of a trial; plugins written in TypeScript with access to many events.

**Limitations.** Permissive defaults and the absence of a documented sandbox: to work autonomously on important code it must be configured carefully or confined to an isolated environment. The quality of the result depends heavily on the chosen model, and the freedom of choice shifts onto you the evaluation work that elsewhere the vendor does. No access with the Claude subscription. Some useful features are off by default (LSP and formatter integration) or experimental (the `lsp` tool), and web search depends on the provider; the desktop app is still in beta. Finally, the documentation contains some inconsistencies between pages (for example on the behavior of the Plan agent), a sign of a project that moves fast.

**Who it is for.** Those who want an open source, vendor-independent harness; those who use open or local models for reasons of cost, privacy or data sovereignty; those who want to compare several models on the same task with the same tool; those who need to integrate an agent into their own product via HTTP.

### 16.5 Comparison table

The table summarizes the previous sections. Cells are short by necessity: the details, and the exceptions, are in the text.

| Criterion | Claude Code | OpenAI Codex (CLI) | OpenCode |
|---|---|---|---|
| **Vendor** | Anthropic | OpenAI | Anomaly |
| **Models** | Claude only (also via Bedrock, Google Cloud, Foundry) | OpenAI; third-party providers with Responses API; local with `--oss` | 75+ providers, local; Claude only with API key |
| **Code** | Closed, proprietary | Apache-2.0, Rust (IDE and cloud closed) | MIT, TypeScript |
| **Permissions** | 6 modes, allow/ask/deny rules, auto mode | Sandbox + approval policy, auto review | allow/ask/deny per tool and agent; default almost all allow |
| **OS sandbox** | macOS, Linux/WSL2; not native Windows | macOS, Linux/WSL2, native Windows | Not documented |
| **Native tools** | Files, search, shell, web, subagents, task list, scheduling, skills, MCP | Shell, `apply_patch`, `update_plan`, `spawn_agent`, web search, MCP | `bash`, `read`/`write`/`edit`, `grep`/`glob`, web, `skill`, experimental `lsp` |
| **Instructions** | `CLAUDE.md`, or `AGENTS.md` in its absence | Hierarchical `AGENTS.md` | `AGENTS.md`; `CLAUDE.md` as fallback |
| **Extensions** | Skills, MCP, hooks, subagents, plugins, mods | Skills, MCP, hooks, subagents, plugins | Skills, MCP, TS plugins, custom agents |
| **Surfaces** | CLI, VS Code, JetBrains, desktop, web, mobile | CLI, IDE, ChatGPT app, cloud | TUI, desktop, IDE via terminal, HTTP server |
| **Context/compaction** | Manual and automatic, `/context`, 1M-token windows | `/compact`, automatic with configurable thresholds | Automatic by default, pruning of tool outputs |
| **Access** | Pro, Max, Ultra, Team, Enterprise, API | ChatGPT plans, API key | Free; you pay the provider |
| **Ideal for** | Those who use Claude and want the most complete ecosystem | Those who use ChatGPT or want open source with a sandbox | Those who want freedom of model |

### 16.6 The rest of the landscape

Claude Code, Codex and OpenCode are not alone: around them moves a crowded market, in which every month someone is born, changes name, gets acquired or shuts down. What follows is not a ranking, but a reasoned map of the harnesses that carry real weight as of October 2026, with a line on what they do, how they are distributed and who they may be useful to.

**The big cloud vendors.**

- **Antigravity CLI and Gemini CLI (Google)**: on May 19, 2026 Google announced the transition from Gemini CLI, open source under the Apache 2.0 license, to Antigravity CLI (command `agy`), written in Go, oriented toward multi-agent workflows and not open source. Since June 18, 2026 Gemini CLI no longer serves consumer accounts (free, Google AI Pro and Ultra), while it remains updated for Gemini Code Assist Standard and Enterprise customers, for Google Cloud projects and for those using paid API keys; the repository remains available under the Apache 2.0 license. It is the textbook case of how an open harness can become, for many users, a closed product.

- **GitHub Copilot CLI**: available to all Copilot subscribers (Pro, Pro+, Business, Enterprise) since February 25, 2026, under a proprietary license. It offers plan mode, autopilot, specialized subagents, MCP, plugins and skills in Markdown, and lets you choose among models from several vendors (at launch Claude, GPT and Gemini). With the `&` prefix it delegates work to the Copilot coding agent in the cloud, which shares the same harness. It makes sense above all for those who already live inside GitHub.

- **Kiro CLI (AWS)**: the evolution of the Amazon Q Developer CLI, launched on November 17, 2025 together with the Kiro IDE, built around spec-driven development. It supports custom agents, MCP and, since version 2.0, headless mode for CI/CD and native Windows. Commercial subscription product, at launch based on Claude models with automatic selection (Auto). A natural fit for teams already on AWS.

**IDE-first.**

- **Cursor CLI (Anysphere, now SpaceX)**: brings the Cursor editor's agent to the terminal, with Plan and Ask modes, hooks, MCP and the handoff of a local session to a Cloud Agent with the `&` prefix. Closed product; since August 2026 Cursor is part of SpaceX, and the first declared result is the Grok model line: one to watch to understand how the model policy will change.

- **Amp (Amp Inc.)**: born inside Sourcegraph and spun out as an independent company in December 2025. In 2026 it dropped its editor extensions to focus solely on the CLI, then rebuilt from scratch. A clear-cut choice that says a lot about where some vendors see the future of agents.

- **Cline**: an extension for VS Code and JetBrains, a CLI (version 2.0 since February 2026) and a Kanban app to orchestrate several agents, all open source under the Apache 2.0 license. Since May 2026 the core of the harness is a reusable SDK (`@cline/sdk`). BYOK model with over 200 supported models: it is the choice of those who want to pay the model vendor and not the harness.

- **Kilo Code (Anaconda)**: VS Code and JetBrains extensions and a CLI under the MIT license, a gateway to more than 500 models. In July 2026 it was acquired by Anaconda, which promised to keep open what is open today.

**Open source from the community.**

- **goose**: a general-purpose agent with a CLI and a desktop app, born at Block and donated to the Linux Foundation's Agentic AI Foundation, the same one that stewards MCP and AGENTS.md (repository transferred in April 2026). Open source, multi-model; interesting for those looking for neutral governance more than a product.

- **Crush (Charm)**: a terminal agent with a very polished TUI, multiple sessions, LSP and MCP integration, dozens of providers including local models via Ollama and llama.cpp. The license is FSL-1.1-MIT, that is, source-available code that becomes MIT after a period of time: it is not open source in the strict sense. Still at version 0.x.

- **Warp**: a terminal turned "agentic development environment". In April 2026 the client was made open source (AGPL v3, with the UI framework under MIT). It can also host third-party agents such as Claude Code and Codex.

- **Aider**: the pioneer of terminal pair programming, Apache 2.0, with a repository map and automatic Git commits. The repository still receives commits, but the last published release dates back to August 2025 (v0.86.0): it remains valid, but it no longer keeps pace with the others.

**Research labs and model makers.**

- **Qwen Code (Alibaba)**: born as a fork of Gemini CLI and developed independently, Apache 2.0 license. Designed for Qwen models but compatible with OpenAI, Anthropic and Gemini APIs and local models. Useful for those working with open-weight models.

- **Mistral Vibe**: Mistral's open source CLI (Apache 2.0), released in December 2025 together with the Devstral 2 model: among the tools in this map it is the only one from a European vendor.

- **DeepSeek Harness (`dsh`)**: DeepSeek's open source harness, MIT license, in TypeScript, with an architecture in which every part, agentic loop included, is a plugin replaceable from the configuration (we used it as an example in [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent)). It starts with `npx @deepseek-ai/dsh web`, which opens a local web interface, and works with DeepSeek models but also with those of other vendors. It is explicitly in *developer preview*, with breaking changes announced, and its security note is explicit: no audit, use recommended in a disposable virtual machine or in a container. More than a tool for daily work, it is an excellent harness to study and extend.

Alongside the tools there is also research. **Harness²** from Google Research (Apache 2.0, Python) is not an agent to use, but a framework that automatically improves an agent's harness, working on eight components such as system prompt, skills and plugins without modifying the model's weights, and that uses OpenCode or Codex as executors; the README specifies that it is not an official Google product. We mention it because it points to a direction: if the harness matters as much as the model, optimizing it in turn becomes a task to entrust to agents.

One piece of news deserves to be remembered even though it concerns an absence: **Roo Code**, a fork of Cline that reached three million installations, shut down its extension, cloud and router on May 15, 2026, archiving the repository; the team points to Cline and Zoo Code, a fork born from the community, as alternatives. It is a concrete reminder of the risk you run by tying your workflow to a single harness.

This picture is current as of October 2026 and will age quickly: before adopting one of these tools it is worth checking its license, supported models and project status on the vendor's site.

### 16.7 How to choose

After three profiles and a landscape, the temptation is to look for the winner. There is none, and the reason is the one in [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent): a good part of the result comes from the model, and the three harnesses in this chapter are converging so rapidly (same standards, same event names, mutual import commands) that today's functional differences may vanish with the next release. Structural differences, on the other hand, tend to remain. It is worth reasoning about those.

**When another harness is a better fit than Claude Code.**

- **You want or need to use non-Anthropic models.** This is the clearest case: Claude Code does not support them and Anthropic does not support routing to non-Claude models. If your work goes better with an OpenAI model, Codex is the natural choice; if you want to be able to switch models freely, or use open models, OpenCode.
- **You need an open source harness.** To be able to inspect it, modify it, audit it or distribute it inside a product, Claude Code is ruled out from the start; Codex CLI and OpenCode are not.
- **Data or network constraints.** If the code must not leave the corporate network, the combination of an open harness with a local model (OpenCode, or Codex with `--oss`) is the only one of the three configurations that can work without a cloud vendor. But assess honestly the quality gap between a local model and a frontier model on your specific task.
- **Vendor constraints.** If the company already has a contract with OpenAI, or has standardized on ChatGPT, the marginal cost of Codex can be zero. The reverse also applies: if the contract is with AWS, Google Cloud or Azure, Claude Code via Bedrock, Google Cloud or Foundry avoids one more vendor.
- **Native Windows with isolation.** Today Codex documents a sandbox on native Windows, Claude Code does not.

**When Claude Code remains the most solid choice.** If you already use Claude models, if you need mature and well-documented hooks, plugins and subagents, if you want a sandbox with network control without assembling it yourself, if you work on several surfaces (terminal, IDE, web) with the same configuration. And it is, of course, the tool this book has prepared you for.

**Using more than one is normal.** Nothing prevents you from keeping two harnesses installed: a main one for daily work and a second one for the cases where a different model is needed, for a second opinion in code review, or simply to check whether a problem depends on the model or on the harness. The real cost is not the installation: it is maintaining two configurations. And this is where portable instructions come into play.

**Portable instructions: `AGENTS.md` and `CLAUDE.md`.** `AGENTS.md` is the instructions file read natively by Codex and OpenCode, and as of October 2026 by Claude Code too (since v2.1.277). The rules are not identical, though, and it is worth knowing them before reorganizing a repository. To sum up:

- Claude Code, by default, reads `AGENTS.md` **only when it finds no `CLAUDE.md`**; a setting allows reading both. It does not read `AGENTS.override.md` or the `.agents/` folder. When both files exist, the documentation recommends importing `@AGENTS.md` inside `CLAUDE.md` (the import syntax is in [section 7.5](07-memory.md#importing-files-with-the-path-syntax)) and advises against the symbolic link shortcut between the two files on Windows.
- Codex concatenates the `AGENTS.md` files from the repository root to the current directory, gives precedence to `AGENTS.override.md` and truncates the total at 32 KiB by default.
- OpenCode reads `AGENTS.md` and falls back to `CLAUDE.md` if the former is missing.

A reasonable strategy for a repository used with several harnesses: the shared instructions (stack, commands, conventions, inviolable rules) in `AGENTS.md`; a short `CLAUDE.md` that imports `@AGENTS.md` and adds only what is specific to Claude Code (for example the reference to the project's skills, hooks or subagents). The same reasoning applies to skills: Codex declares that it is based on the open Agent Skills standard, OpenCode uses the same `SKILL.md` format and also reads `.claude/skills`, so a well-written skill has a good chance of traveling. The hedging is necessary, because the frontmatter fields and the invocation mechanisms do not fully coincide, and a skill that calls on tools specific to one harness will not work in the others.

**The operational lesson.** Choose the harness as you would choose an editor or a build system: based on constraints (models, license, data, platform, contracts), not on the latest announcement. Try the tool on your real tasks, with the model you will actually use, before drawing conclusions; be wary of comparisons that do not say which model and which reasoning level were used. And invest in the things that survive a change of tool: clear, versioned instructions, tests that act as guardrails ([section 9.7](09-security.md#97-tests-as-correctness-guardrails)), MCP servers that any harness can use. These, more than the choice of agent, determine the quality of the work you get.

---

> ← [15. Advanced workflows and tips](15-advanced-workflows.md) | [Index](README.md) | [17. Conclusions: why CLI and not just chat](17-conclusions.md) →
