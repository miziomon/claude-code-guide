# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Advanced workflows and tips](15-advanced-workflows.md) | [Index](README.md) | [17. Conclusions: why CLI and not just chat](17-conclusions.md) →

---

## 16. Harnesses: Claude Code and the other coding agents

In [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent) we separated the **model**, which reasons and produces text, from the **harness**. The harness is the program that gives the model access to files, the shell and the web, and manages the agentic loop, context and permissions. Here we put Claude Code next to other coding harnesses and measure them with the same yardstick.

Why a comparison in a book about Claude Code? For three practical reasons:

- **The same model performs differently in different harnesses.** The tools, the compaction, the confirmations and the system instructions change. It helps to know this when you judge "the AI".
- **Claude Code is not the only sensible choice.** With other models, open source requirements or vendor constraints, something else may suit you better.
- **Many concepts in this book apply elsewhere too.** Persistent instructions, skills, MCP, hooks and subagents now exist in the other harnesses as well, with different names and details.

This is the chapter that ages fastest: products, models, prices and features change within weeks. Before you buy anything, recheck the official sources, listed in [Appendix B](appendix-b-sources.md#appendix-b--sources).

>
> **Facts verified on December 22, 2026.** We reread the documentation of Claude Code, Codex and OpenCode, their prices and the official pages of the tools in section 16.6. Where the text gives another date, that one applies.
>

### 16.1 Comparison criteria: the common template

Each harness is described with the same ten-item template.

1. **Supported models**: only the vendor's own or third-party ones too, including local models.
2. **Architecture**: open or closed source, license, language, installation.
3. **Agentic loop, permissions and sandbox**: what it can do without asking, and whether the operating system isolates it.
4. **Native tools**: the tools the model finds ready to use.
5. **Extensibility**: persistent instructions (`CLAUDE.md`, `AGENTS.md`), skills, plugins, hooks, MCP, subagents or equivalents.
6. **UX**: terminal, IDE extensions, desktop app, web.
7. **Context and costs**: compaction, access modes (subscription, API key, credits).
8. **Strengths**.
9. **Limitations**.
10. **Who it is for**.

Two clarifications. The first: the template compares harnesses, not models. A substantial part of the result depends on the model and on the reasoning level.

The second: security has two levels. Permission rules decide when the harness asks for confirmation. The sandbox is a fence imposed by the operating system. It holds even when a command does something the rules had not anticipated, for example a Python script that opens files on its own. The difference matters when you let the agent work alone.

### 16.2 Claude Code (Anthropic)

This book has been talking about Claude Code for fifteen chapters. Here we set out the points of comparison and refer to those chapters for the rest.

**Supported models.** Claude models only. You can get access in three ways:

- with a Pro, Max, Ultra, Team or Enterprise subscription;
- with a Console account and an API key;
- through a cloud provider: Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform (formerly Vertex AI) or Microsoft Foundry.

The free claude.ai plan does not include Claude Code. Anthropic does not support routing to non-Claude models through a gateway. Choosing the model and the effort is covered in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline) and, for `opusplan`, in [chapter 5](05-plan-mode.md#5-plan-mode-think-before-you-write).

**Architecture.** Proprietary, closed-source software. The public repository `anthropics/claude-code` contains the README, changelog, examples and plugins, not the product's code. The license reads: "© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service". It installs as a native binary, with the official installer, Homebrew, WinGet, apt, dnf, apk or npm. The details are in [chapter 2](02-installation.md#2-installation-and-setup).

**Agentic loop, permissions and sandbox.** There are six permission modes: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` and `bypassPermissions`. On top of these come the `allow`, `ask` and `deny` rules per tool and pattern. `deny` rules always apply, even in `bypassPermissions`. As of v2.1.284, interactive sessions in the terminal and in VS Code start in auto mode, unless you have set something else. A classifier evaluates the actions in your place.

The operating system sandbox covers shell commands and their child processes. It is off until you enable it with `/sandbox`. It uses Seatbelt on macOS and bubblewrap on Linux and WSL2, and routes the network through a proxy with no preauthorized domains. Native Windows and WSL1 are not supported. The documentation warns that it is not a security boundary: anyone who manages to choose the commands, for example with a malicious repository, can get around it. The details are in [chapter 9](09-security.md#9-security-permissions-and-guardrails).

**Native tools.** The tools cover reading and editing files, search, shell, web, subagents, task list, plan mode, worktrees, scheduling, skills, MCP and questions to the user. On macOS, Linux and WSL search goes through `find` and `grep` via the shell, in bundled versions of `bfs` and `ugrep`. There the Glob and Grep tools are not active by default, but they come back if you deny the Bash tool in the permissions.

As of v2.1.323 there is also Code Mode, experimental and off by default. Claude writes JavaScript code that calls several tools in a single step, instead of requesting them one at a time. Limits and activation are in the [documentation](https://code.claude.com/docs/en/code-mode).

**Extensibility.** This is the area where Claude Code offers the most:

- hierarchical `CLAUDE.md` files and Auto Memory ([chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory));
- skills ([chapter 10](10-skills.md#10-skills-the-extension-mechanism));
- MCP ([chapter 11](11-mcp.md#11-mcp-integrating-external-services));
- subagents ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work));
- hooks ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle));
- plugins with marketplaces ([chapter 14](14-plugins.md#14-plugins-distributable-packages));
- as of v2.1.287, mods: JavaScript or TypeScript plugins that run inside Claude Code, redraw its interface and intercept tools and prompts ([section 14.8](14-plugins.md#148-mods-plugins-that-change-claude-code-from-the-inside)).

The overall map is in [section 14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map). Claude Code also reads `AGENTS.md`, under certain conditions: you will find them in section 16.7.

**UX.** The CLI is the complete surface. Around it there are the VS Code extension, the JetBrains plugin (in beta), the desktop app (macOS and Windows, Linux in beta), the web and the Claude mobile app. It integrates with GitHub Actions and GitLab CI/CD. In Slack there is Claude Tag, available on the Team and Enterprise plans. All surfaces use the same engine. To build your own agents there is the Agent SDK, in Python and TypeScript, with the same loop and the same tools.

**Context and costs.** Compaction is manual or automatic, `/context` shows where the tokens go, and the models that support it have a 1M window. This is covered in [chapter 8](08-context.md#8-context-management). As of December 22, 2026 there are three individual plans:

- Pro: $20 a month;
- Max: $100 a month, with 5x Pro usage every five hours and every week;
- Ultra: $200 a month, with 10x Pro usage per week and no five-hour window for verified accounts.

API usage is pay-as-you-go. The full table is in [section 2.1](02-installation.md#21-compatible-plans).

**Strengths.** The extension system is the broadest of the three: hooks with many events, plugins and mods, subagents with a choice of model, Auto Memory. There are many surfaces and a single engine. You can also use it through the major cloud providers, where your company may already have a contract.

**Limitations.** It is tied to Claude models. The code is closed: you cannot modify the agentic loop, and an update can change the behavior without you seeing why. There are many mechanisms, and they take time to learn. Finally, the sandbox has to be enabled by hand and does not cover native Windows.

**Who it is for.** Those who have already chosen Claude models, and teams that want common rules for permissions, hooks and plugins. Those who move from the terminal to the IDE to the web with the same configuration.

### 16.3 OpenAI Codex

**What "Codex" means today.** The name refers to a family of OpenAI products:

- the Codex CLI, the terminal agent, open source;
- the IDE extension, for VS Code, Grok Build (formerly Cursor) and Devin Desktop (formerly Windsurf); Xcode and JetBrains have integrations of their own;
- Codex Cloud, which runs tasks in cloud environments, with or without a GitHub or GitLab repository;
- the Codex experience inside the ChatGPT desktop app, which absorbed the Codex app in July 2026.

There are also code review on GitHub (`@codex review`), a GitHub Action and an SDK. The documentation is at `learn.chatgpt.com`. Here we focus on the CLI, the direct equivalent of Claude Code.

**Supported models.** With ChatGPT access, Codex uses OpenAI models. The documentation recommends two: **GPT-6.3 Astra** for complex work and **GPT-6.2 Sol** for everyday tasks. GPT-6.1 Terra, fast and efficient, and GPT-6 Luna, for focused, high-volume tasks, are still available. Old models are retired quickly: GPT-5.5 was retired on October 14, 2026 for those who sign in with ChatGPT. As of December 23, conversations on GPT-5.6 Sol and Terra move to their successors automatically.

Unlike Claude Code, Codex allows third-party providers (`model_provider` in `config.toml`). The built-in ones include Ollama, LM Studio and Amazon Bedrock. The `--oss` flag runs the agent on a local model. There is one constraint: a custom provider must expose an endpoint compatible with OpenAI's Responses API. Chat Completions-only endpoints do not work.

**Architecture.** The CLI is open source under the **Apache-2.0** license in the `openai/codex` repository, written almost entirely in Rust. The SDK and the app server are there too. The IDE extension and Codex Cloud are not open source. It installs with the official script, npm (`@openai/codex`), Homebrew or the binaries from the GitHub releases.

**Agentic loop, permissions and sandbox.** Security combines two choices. The sandbox mode can be `read-only`, `workspace-write` or `danger-full-access`. The approval policy can be `on-request`, `never` or a granular configuration. In folders under version control Codex proposes `workspace-write` with `on-request`: it reads, edits and runs commands in the workspace, and asks for confirmation to leave it. In other folders it starts read-only.

The sandbox is **on by default**, with the network closed. It works at the operating system level on all three platforms: Seatbelt on macOS, bubblewrap on Linux and WSL2, a native sandbox on Windows. The `.git`, `.agents`, `.codex` and `.aws` directories stay read-only even in the workspace. In Codex Cloud, Internet access is configured per environment, including with a list of domains.

The `--yolo` flag, an alias of `--dangerously-bypass-approvals-and-sandbox`, removes the sandbox and the confirmations. The same warnings apply as for `bypassPermissions`, in [section 9.5](09-security.md#95-dangerous-modes). An automatic reviewer (`auto_review`) can evaluate approval requests in your place, a bit like Claude Code's auto mode.

**Native tools.** The documentation has no single list: the various references mention the shell, `apply_patch` to edit files, `view_image`, `update_plan` for the plan and `spawn_agent` for subagents. Then there are web search and the tools of MCP servers. Web search uses a cached index; with `--search` it goes live. Codex edits files with a patch, while Claude Code replaces strings. Codex also has a Code Mode of its own, still under development and off by default.

**Extensibility.** The mechanisms are very similar to Claude Code's, sometimes with the same names.

- **`AGENTS.md`** is the persistent instruction file: a global one in `~/.codex/`, then one for each level from the repository root to the current directory. Codex concatenates them, and the closest instructions prevail. `AGENTS.override.md` takes precedence. The total is limited to 32 KiB by default and `/init` generates the skeleton.
- **Configuration** in `~/.codex/config.toml` and, for trusted projects, in `.codex/config.toml`. The same file applies to the CLI, IDE and desktop app.
- **MCP** as a client, with STDIO and Streamable HTTP servers (`codex mcp add`). The command that exposed Codex as an MCP server has been removed: the app server takes its place.
- **Skills** in the `SKILL.md` format, based on the open Agent Skills standard. Codex looks for them in `.agents/skills` and in `$HOME/.agents/skills`, and you invoke them with the `$` prefix.
- **Hooks** with events you know from [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle): `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` and others.
- **Subagents** on by default, with three built-in agents (`default`, `worker`, `explorer`) and your own agents in TOML files (`~/.codex/agents/`, `.codex/agents/`).
- **Plugins** that bundle skills, MCP servers and hooks, with a marketplace.

The `/import` command brings instructions, settings, skills, hooks, subagents and recent chats from Claude Code or Cursor into Codex. The reverse path exists: in Claude Code, `/import codex` ([section 3.2](03-first-project.md#32-step-2-initialize-the-project)) brings in instruction files, MCP servers, commands, subagents and skills. It also works with Gemini CLI and Cursor, and with `--dry-run` you see a preview without writing anything.

**UX.** The CLI has many slash commands: `/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`. For scripts and CI there is the non-interactive mode `codex exec`. You can attach images and hand a session over to the desktop app with `/app`. The `/review` command checks the changes without touching the files.

**Context and costs.** `/compact` summarizes the conversation, and automatic compaction starts at a configurable threshold. On the API, GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna have a window of 1.05 million tokens and a maximum output of 128K. In Codex the default context is smaller: 272,000 tokens for GPT-6.3 Astra and 500,000 for GPT-6.2 Sol.

Codex is included in all ChatGPT plans, with substantial differences (prices as of December 22, 2026):

- Free ($0) and Go ($8 a month): GPT-6 Luna only, in the desktop app;
- Plus ($20 a month): web, CLI, IDE, iOS and desktop, with GPT-6.3 Astra and GPT-6.2 Sol;
- Pro (from $100 a month, with $200 and $500 tiers): for now without the five-hour window;
- Business: $20 per user per month with annual billing, $25 with monthly billing.

The Plus limits are estimates of messages every five hours and vary a lot from one model to another. Some plans also have weekly limits. Once the quota runs out, on Plus and Pro you can buy credits. Local messages and cloud chats draw on the same quota. With an API key you pay as you go, but you lose the cloud features, such as code review on GitHub and Slack.

**Strengths.** The CLI is open source and the sandbox is on by default, even on native Windows. Codex accepts third-party providers and local models. Its extensions are now comparable to Claude Code's and follow shared standards (`AGENTS.md`, Agent Skills, MCP). It uses the ChatGPT subscription, which many people already have.

**Limitations.** The best experience remains tied to OpenAI models and the ChatGPT login, and external providers must speak the Responses API. The pace of change is extremely high: less than four weeks passed between GPT-6.2 Astra (November 17, 2026) and GPT-6.3 Astra (December 11).

**Who it is for.** Those who have a ChatGPT subscription or work with OpenAI models, and those who want an open source harness with a sandbox that is on from the start. Also teams on Windows that want isolation without going through WSL.

### 16.4 OpenCode

**Who develops it.** OpenCode is an open source coding agent by **Anomaly** (in the terms of service, Anomaly Innovations, Inc.). The official repository is `anomalyco/opencode`, and the old `sst/opencode` address redirects there. Beware of the name clash: `opencode-ai/opencode` is another project, archived and continued under the name Crush. Always start from `opencode.ai`.

This profile describes OpenCode 2, released in September 2026. Many guides online still talk about version 1, which has different tool names, permission format and plugins.

**Supported models.** This is where OpenCode stands out the most, because it does not depend on one vendor. It uses the Models.dev catalog, which in December 2026 lists over 300 providers, and it recognizes local models from Ollama, LM Studio and vLLM on its own. You can also sign in with a ChatGPT Plus or Pro subscription, or with GitHub Copilot.

With Claude you have two routes. The first is an API key. The second is the Claude Agent provider, which according to the OpenCode documentation uses your Claude plan through Claude Code, installed on the same machine. Claude Code calls the model, while tools, permissions, compaction and subagents are OpenCode's. Your `CLAUDE.md` files, hooks and MCP servers from Claude Code are not loaded. According to Anthropic's help center, use from third-party apps draws on the plan's limits.

The team also sells two optional services. OpenCode Console gives access to selected models, pay-as-you-go. OpenCode Go is a subscription to open coding models: $10 a month, $40 for Go Plus, $20 per person for Go Teams. The limits are in dollars, for each model.

**Architecture.** The license is **MIT**; the code is in Rust and TypeScript. The architecture is client/server: `opencode` starts a server in the background, and the TUI is only one of the possible clients. `opencode serve` launches the server on its own, with an HTTP API described in OpenAPI 3.1. There is also an SDK. It installs with the official script, with npm, Bun, pnpm or Yarn, with Homebrew or with Docker. Windows package managers are not supported: there, use npm or download the binary.

**Agentic loop, permissions and sandbox.** There are two primary agents. Build is the default and can use all the tools. Plan explores and plans, and cannot edit the project's files. Permissions are an ordered list of rules with an action, a resource and an effect (`allow`, `ask` or `deny`). The last matching rule wins. For example, this one asks for confirmation before every push:

```json
{ "action": "shell", "resource": "git push *", "effect": "ask" }
```

The thing to know is the default: **almost everything is `allow`**, including access to folders outside the project. The exception is reading `.env` files, which asks for confirmation. The shell runs with the same privileges as your user, and we found no operating system sandbox in the documentation. If you want isolation you have to provide it yourself, with a container, a VM or a dedicated user.

**Native tools.** The main ones are `read`, `write`, `edit`, `patch` (for GPT models, in place of `edit` and `write`), `glob`, `grep`, `shell`, `webfetch`, `websearch`, `skill`, `question` and `subagent`. For web search you choose an external service, such as Exa or Tavily. The `execute` tool is OpenCode's Code Mode: the agent writes JavaScript to combine several tools, and by default MCP servers go through it too. The built-in subagents are General, for multi-step work, and Explore, which searches and reads without editing. They always run in the background.

**Extensibility.**

- **`AGENTS.md`** is the instruction file, in the root, in subfolders and in `~/.config/opencode/AGENTS.md`. In folders where it is missing, OpenCode reads `CLAUDE.md`; for global instructions it falls back to `~/.claude/CLAUDE.md`. The `OPENCODE_DISABLE_CLAUDE_CODE` variable turns this compatibility off. The `instructions` field of `opencode.json` adds other files, including via globs or URLs.
- **Configuration** in `opencode.json` (or `.jsonc`), on several levels: system, global and project. *Policies* let an organization forbid providers or commands.
- **Skills** in the `SKILL.md` format, looked up in `.opencode/skills`, `.claude/skills` and `.agents/skills`, and in the corresponding global directories. Skills written for Claude Code load without conversion.
- **Custom agents** as Markdown files in `.opencode/agents/` or in the JSON configuration.
- **MCP** servers, local and remote, with OAuth. Their tools use up context: add only the servers you need.
- **Plugins** in JavaScript or TypeScript, which add tools, hooks, commands, agents and parts of the interface. Those written for version 1 have to be adapted.

**UX.** The main surface is the TUI. Then there are the desktop app for macOS, Windows and Linux, the web interface and a phone app, which connect with `opencode pair`. Editors that speak the Agent Client Protocol, such as Zed, use it with `opencode acp`. For scripts and CI there is `opencode run`. The `/undo` and `/redo` commands also act on files, but only inside a Git repository.

**Context and costs.** Automatic compaction is on by default. It summarizes the conversation near the limit and keeps roughly the last 15,000 tokens. OpenCode is free: you pay for the model, with an API key, a compatible subscription, Console or Go.

**Strengths.** You choose the model you want, including a local or open one. The MIT license and the client/server architecture help those who integrate it into a product. It reads `CLAUDE.md` and `.claude/skills`, so trying it on a project already set up for Claude Code costs little.

**Limitations.** The defaults are permissive. Before letting it work alone on important code, configure the permissions or use an isolated environment. The quality depends on the model you choose. Version 2 dropped a few things: the integration with language servers is gone and the todo list is off by default. The project moves fast, with several releases a week.

**Who it is for.** Those who use open or local models for cost, privacy or data sovereignty, and those who want to compare several models on the same task. Also those who need to integrate an agent into their own product via HTTP.

### 16.5 Comparison table

The two tables summarize the previous sections. The exceptions are in the text.

**The product**

| Criterion | Claude Code (Anthropic) | Codex CLI (OpenAI) | OpenCode (Anomaly) |
|---|-----|-----|-----|
| **Code** | Closed, proprietary | Apache-2.0, Rust (IDE and cloud closed) | MIT, Rust and TypeScript |
| **Models** | Claude only (also via Bedrock, Google Cloud, Foundry) | OpenAI; third-party via Responses API; local | Almost all providers; local |
| **Access** | Paid plans, API | ChatGPT plans, API key | Free; you pay the provider |
| **Surfaces** | CLI, VS Code, JetBrains, desktop, web, mobile | CLI, IDE, ChatGPT app, cloud | TUI, desktop, web, mobile, editors via ACP, HTTP server |
| **Ideal for** | Those who use Claude models | Those who have ChatGPT or want the sandbox | Those who want a free choice of model |

**The agent**

| Criterion | Claude Code | Codex CLI | OpenCode |
|---|-----|-----|-----|
| **Permissions** | 6 modes, allow/ask/deny rules, auto mode | Sandbox + approval policy, auto review | allow/ask/deny rules; almost everything allow |
| **OS sandbox** | Has to be enabled; not native Windows | On by default, also on Windows | Not documented |
| **Native tools** | Files, search, shell, web, subagents, task list, scheduling, skills, MCP | Shell, patch, plan, subagents, web search, MCP | Files, search, shell, web, skills, subagents, `execute` |
| **Instructions** | `CLAUDE.md` or `AGENTS.md` | Hierarchical `AGENTS.md` | `AGENTS.md` or `CLAUDE.md` |
| **Extensions** | Skills, MCP, hooks, subagents, plugins, mods | Skills, MCP, hooks, subagents, plugins | Skills, MCP, TS plugins, custom agents |
| **Compaction** | Manual and automatic, 1M windows | `/compact`, automatic at a configurable threshold | Automatic by default, keeps the latest exchanges |

### 16.6 The rest of the landscape

Around these three there is a crowded market, where every month a product launches, changes its name, gets acquired or shuts down. This is a map, not a ranking, of the harnesses that carry real weight in December 2026.

**The big cloud vendors.**

- **Antigravity CLI and Gemini CLI (Google)**: Gemini CLI is open source, under the Apache 2.0 license. On May 19, 2026 Google announced its transition to Antigravity CLI (command `agy`). The new CLI is written in Go, coordinates several agents and is not open source. As of June 18, 2026 Gemini CLI no longer serves free, Google AI Pro and Ultra accounts. It remains for Gemini Code Assist Standard and Enterprise customers and for those with paid API keys. The README warns, however, that it is not optimized for Gemini 4 models.

- **GitHub Copilot CLI**: included in all Copilot plans, from the free one to Max ($100 a month), under a proprietary license. It has plan mode, autopilot, subagents, MCP, hooks, plugins and skills, and a local sandbox you enable with `/sandbox enable`. You can choose among models from several vendors, including Claude, GPT and Gemini. With `/delegate` you hand the work to Copilot in the cloud. It suits those who already work inside GitHub.

- **Kiro CLI (AWS)**: the successor to the Amazon Q Developer CLI. It was released on November 17, 2025 together with the Kiro IDE, which focuses on spec-driven development. As of version 3.0 it uses the same harness as the IDE and the web version. It has custom agents, hooks, skills, MCP and headless mode for CI/CD, also on Windows. By default an automatic selector (Auto) picks the model, but you can specify one from Anthropic, OpenAI, xAI or an open-weight one. There is a free plan; paid ones start at $20 a month. It is the natural choice for teams on AWS.

**IDE-first.**

- **Grok Build (formerly Cursor)**: in August 2026 SpaceX bought Cursor, and in the fall it merged it with its own agent, Grok Build. Cursor became the desktop app. The old Cursor CLI was folded into the `grok` TUI, which uses its harness. It has plan mode, hooks, MCP and subagents that exchange messages, and with the `&` prefix it hands the session to a cloud agent. It also accepts third-party models, including Claude, but not on the lower plans. The public repository of the old Grok CLI (Apache 2.0) has been idle since September 29, 2026.

- **Amp (Amp Inc.)**: started inside Sourcegraph, it has been an independent company since December 2025. It uses models from several labs and has a CLI, a web interface and apps for desktop and phone. It focuses on *orbs*, cloud machines created for each conversation, in which the agent keeps working with your computer off. The basic plan is free and accepts your own API keys.

- **Cline**: an extension for VS Code and JetBrains, a CLI, a desktop app and a reusable SDK (`@cline/sdk`). The code is Apache 2.0, except for the JetBrains plugin. On December 16, 2026 Replit announced that it had acquired it. Sign-ups for the service are closed, and credits already purchased can be used until January 15, 2027. The code stays on GitHub, but before adopting it, wait to see who will maintain it.

- **Kilo Code (Anaconda)**: VS Code and JetBrains extensions and a CLI, under the MIT license, with access to more than 500 models at the vendor's price. Anaconda acquired it in July 2026.

**Open source from the community.**

- **goose**: a general-purpose agent with a CLI and a desktop app, open source (Apache 2.0) and multi-model. It started at Block and belongs to the Linux Foundation's Agentic AI Foundation, the same one that stewards MCP and AGENTS.md. It is of interest to those looking for neutral governance.

- **Pi (Earendil)**: a terminal agent created by Mario Zechner, under the MIT license, which reached version 1.11 on December 21, 2026. The core is minimal, without subagents or plan mode. You add them with TypeScript extensions and packages, or you ask Pi to write them. It works with more than 40 providers and with local models. It has no permission system and does not ask for confirmation before each command: to isolate it you need a container or a VM.

- **Crush (Charm)**: a terminal agent with a very polished TUI, multiple sessions, LSP and MCP. It works with the main providers and with local models. It reached version 1.0 on December 10, 2026. The FSL-1.1-MIT license is not open source in the strict sense: each version becomes MIT after two years.

- **Warp**: a terminal turned "agentic development environment". The client has been open source since April 2026 (AGPL v3, with the UI framework under MIT). It can host third-party agents such as Claude Code and Codex. Since August 2026 its agent also exists as a separate CLI, which runs in any terminal.

- **Aider**: the pioneer of terminal pair programming, Apache 2.0, with a repository map and automatic Git commits. The latest version on PyPI is from February 2026 (0.86.2) and the latest commit from May 2026: the project seems to have stalled.

**Research labs and model makers.**

- **Qwen Code (Alibaba)**: started as a fork of Gemini CLI and then developed independently, Apache 2.0 license. It is designed for Qwen models, but accepts the OpenAI, Anthropic and Gemini APIs and local models. Version 1.0 is in testing.

- **Mistral Vibe**: open source CLI (Apache 2.0) from the French company Mistral, released in December 2025 together with the Devstral 2 model.

- **DeepSeek Harness (`dsh`)**: DeepSeek's harness, MIT license, in TypeScript. Every part, agentic loop included, is a replaceable plugin (we used it as an example in [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent)). It starts with `npx @deepseek-ai/dsh web`, which opens a local web interface. It is in *developer preview*, with breaking changes announced. The security note says it has not been audited and recommends a disposable virtual machine or a container. It is better suited to study than to daily use.

Alongside the tools there is research. **Harness²** from Google Research (Apache 2.0, Python) is a framework that automatically improves an agent's harness. It works on eight components, such as system prompt, skills and plugins, without modifying the model's weights, and uses OpenCode or Codex as executors. The README specifies that it is not an official Google product.

Some have also shut down. **Roo Code**, a fork of Cline, was discontinued on May 15, 2026, with the repository archived. As alternatives the team pointed to Cline, now owned by Replit, and Zoo Code, a community fork. This is the risk of tying yourself to a single harness.

Before adopting one of these tools, check its license, supported models and project status on the vendor's site.

### 16.7 How to choose

There is no winner, partly because a good share of the result comes from the model ([section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent)). The three harnesses look more and more alike: same standards, same event names, commands to import from one another. Differences in features may vanish with the next release: focus on the structural ones.

**When another harness is a better fit than Claude Code.**

- **You want or need to use non-Anthropic models.** Claude Code does not support them. For an OpenAI model choose Codex. If you want to switch models freely, or use open models, choose OpenCode.
- **You need an open source harness.** If you have to inspect it, modify it or distribute it inside a product, Claude Code is ruled out from the start. Codex CLI and OpenCode are not.
- **Data or network constraints.** If the code must not leave the corporate network, you need an open harness with a local model: OpenCode, or Codex with `--oss`. But assess on your own task how much a local model loses compared with a frontier one.
- **Vendor constraints.** If the company already uses ChatGPT, the extra cost of Codex can be zero. The reverse is also true: with an AWS, Google Cloud or Azure contract, Claude Code via Bedrock, Google Cloud or Foundry avoids one more vendor.
- **Sandbox already on, or native Windows.** Codex turns it on by itself, even on Windows. In Claude Code you enable it yourself, and on Windows you need WSL2.

**When Claude Code remains the most solid choice.** When you already use Claude models and need mature, well-documented hooks, plugins and subagents. Or when you work across terminal, IDE and web with the same configuration. And it is the tool this book has prepared you for.

**Using more than one is normal.** You can keep one for daily work and a second one for a code review with another model. The second also helps you understand whether a problem depends on the model or on the harness. The real cost is maintaining two configurations.

**Portable instructions: `AGENTS.md` and `CLAUDE.md`.** `AGENTS.md` is the instruction file of Codex and OpenCode. As of v2.1.277 Claude Code reads it too, but with different rules:

- Claude Code, by default, reads `AGENTS.md` **only when it finds no `CLAUDE.md`** in the working directory or above it. A setting lets it read both. It does not read `AGENTS.override.md` or the `.agents/` folder. If you have both files, the documentation recommends importing `@AGENTS.md` inside `CLAUDE.md` ([section 7.5](07-memory.md#importing-files-with-the-path-syntax)). On Windows it advises against a symbolic link between the two.
- Codex concatenates the `AGENTS.md` files from the repository root to the current directory, as seen in 16.3.
- OpenCode reads `AGENTS.md` and, in folders where it is missing, falls back to `CLAUDE.md`.

With several harnesses on the same repository, put the shared instructions in `AGENTS.md`: stack, commands, conventions, rules that must never be broken. Then write a short `CLAUDE.md` that imports `@AGENTS.md`. Add only what concerns Claude Code, for example the project's skills, hooks or subagents.

The same goes for skills. Codex follows the open Agent Skills standard; OpenCode uses the same `SKILL.md` format and also reads `.claude/skills`. So a well-written skill has a good chance of working elsewhere. It is not guaranteed: the frontmatter fields and the ways of invoking it do not fully match. And a skill that calls tools specific to one harness does not work in the others.

**The practical lesson.** Choose the harness as you would choose a build system: based on models, license, data, platform and contracts. Try it on your real tasks, with the model you will actually use. Be wary of comparisons that don't say which model and which reasoning level they used. And invest in what survives a change of tool: versioned instructions, tests that act as guardrails ([section 9.7](09-security.md#97-tests-as-correctness-guardrails)), MCP servers that any harness can use.

---

> ← [15. Advanced workflows and tips](15-advanced-workflows.md) | [Index](README.md) | [17. Conclusions: why CLI and not just chat](17-conclusions.md) →
