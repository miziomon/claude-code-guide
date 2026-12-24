# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Afterword](afterword.md) | [Index](README.md) | [Appendix B — Sources](appendix-b-sources.md) →

---

## Appendix A — Glossary

Recurring terms in the guide and in the Claude Code ecosystem. Each entry points to the section that covers it.


**Agent (agentic)**: An AI system that takes actions (commands, file changes, API calls) as well as producing text. Claude Code is an agent, classic chat is not. Concretely, it is the model plus the harness around it (see the Harness entry).

**Agent SDK**: Python and TypeScript library with the same agentic loop as Claude Code: tools, permissions, sessions, hooks. You use it to put an agent inside your own application. With a Claude subscription it draws on the plan's limits, like the CLI. For products aimed at other people, Anthropic requires an API key unless it has approved otherwise. As of October 7, 2026, Max, Ultra and Team include monthly API credits, which also apply to the SDK. See sections 15.7 and 15.13.

**Agent Teams**: Experimental feature, enabled with the variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Several Claude instances work together, with a shared task list and a mailbox through which they write to each other directly. Every session has a single implicit team, to which Claude adds a teammate by calling the `Agent` tool with a `name` parameter. Subagents, by contrast, report only to whoever launched them. See section 12.7.

**Agent view**: Screen opened by `claude agents` that shows all background sessions: those at work, those waiting for an answer, those finished. From there you start new sessions and enter existing ones. See section 15.13.

**Agentic engineering**: Label proposed by Andrej Karpathy in February 2026 for the work of people who direct and check agents instead of writing the code. It covers harness, loop and graph engineering. Vibe coding is something else: it is a style. See section 1.7.

**Agentic IDE**: Code editor with a built-in agent, such as Copilot in VS Code, Grok Build (formerly Cursor) and Devin Desktop (formerly Windsurf). See section 1.2.

**Agentic loop**: The repeated cycle of gathering context, acting through tools and verifying the result, until the task is done. It is the engine of every harness. See section 1.6.

**AGENTS.md**: Persistent instruction file for coding agents, read by OpenAI Codex and OpenCode. Claude Code has read it since v2.1.277, by default only if it finds no `CLAUDE.md`. See section 16.7.

**AI app builder**: Web service that creates an application from a description, shows you a preview and publishes it on its own infrastructure. Lovable, Bolt and v0 are of this type. See section 1.2.

**Auto-allow**: Sandbox option that approves most of the commands run inside it without asking. As of v2.1.325 it is off by default; as of v2.1.345 it has no effect in auto mode. See section 9.8.

**Auto-compact**: Automatic compaction, which starts when the conversation gets close to the threshold. The threshold depends on the *auto-compact window*: 400,000 tokens by default on models with a native 1M window. You change it with `/autocompact`, with the `--autocompact` flag or with `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; the value is saved per model. `DISABLE_AUTO_COMPACT=1` turns it off and leaves `/compact` available. See section 8.5.

**Auto Memory**: Persistent memory that Claude writes on its own during sessions: corrections, preferences, discoveries about the project. `CLAUDE.md`, on the other hand, is written by you. It lives in `~/.claude/projects/<project>/memory/`, with an index (`MEMORY.md`) and topic files loaded when needed. You manage it with `/memory`. See section 7.7.

**Auto mode**: Permission mode in which a second model, the classifier, reviews actions in your place and blocks the risky ones. Reads and edits in the working directory normally go through without review. As of v2.1.284 interactive sessions start this way, unless you have set something else. You turn it off with `disableAutoMode`. It reduces confirmations, it does not guarantee safety. See [section 9.5](09-security.md#95-dangerous-modes).

**Chain of Thought (CoT)**: Prompt engineering technique that asks the model to reason step by step before answering. It helps with multi-stage tasks, such as debugging and architectural decisions. On models where thinking is always on, try raising the effort first. See chapter 6.

**Checkpoints and rewind**: At every prompt that starts a turn, Claude Code saves the files changed by its editing tools. With `/rewind` (aliases `/checkpoint` and `/undo`) or `Esc Esc` on an empty input you restore the code, the conversation or both. Files touched only by Bash commands are not tracked: you still need Git. See sections 4.5 and 15.9.

**Classifier**: Separate model that reviews actions before they run in auto mode. It blocks those that go beyond the request, touch unrecognized infrastructure or seem driven by hostile content. After three blocks in a row, or twenty in the session, auto mode is suspended and Claude Code goes back to asking for confirmation. See [section 9.5](09-security.md#95-dangerous-modes).

**`.claude/rules/`**: Folder of rules in Markdown, one topic per file. A rule without frontmatter is loaded at startup. With the `paths:` field it enters the context only when Claude works on matching files. Rules that apply to all your projects go in `~/.claude/rules/`. See section 7.5.

**CLAUDE.md**: Markdown file with the project's persistent context: stack, conventions, commands, rules. Claude Code reads it at every session. See chapter 7.

**CLI (Command Line Interface)**: Command-line interface. You use the `claude` tool from the terminal rather than from a browser.

**Cloud scheduled task (formerly routine)**: Saved configuration with a prompt, repositories and connectors, which runs on Anthropic's cloud infrastructure even with your computer off. It starts on a schedule, via API or from GitHub events. You create it with `/schedule` (alias `/routines`), from the Desktop app or from claude.ai/code/routines. It normally works in auto mode and acts on your behalf. It is in research preview. See section 15.13.

**Cloud session**: Session that runs on an Anthropic virtual machine and keeps going with your laptop closed. It works on a clone of the GitHub repository; in some cases `claude --cloud` uploads a copy of the local one. With `claude --teleport` you bring it back into the terminal. See section 15.13.

**Code Mode**: Experimental mode, off by default, in which Claude writes JavaScript code that calls several tools in a single step (as of v2.1.323). See section 16.2.

**Compaction**: Replacement of the history with a summary that keeps decisions and key context. You run it with `/compact`, optionally saying what to keep. Otherwise it starts on its own (see the Auto-compact and Idle compaction entries). See [section 8.5](08-context.md#85-compression-compact-and-clear).

**Context engineering**: Work on *which* information to put in the window at each turn: system prompt, tools, files read, history, memory. Prompt engineering deals instead with *how* to phrase the request. In Claude Code it involves `CLAUDE.md`, Auto Memory, compaction and subagents. See sections 1.7 and 6.4.4 and chapter 8.

**Dynamic workflow and Ultracode**: Script that Claude writes and runs in the background to put dozens of subagents to work in parallel. You start it with the word `ultracode` in a prompt, with the Ultracode switch in `/effort` or with ready-made commands such as `/deep-research`. `/workflows` shows its progress. It uses far more tokens than a normal conversation. See section 15.11.

**Effort**: How hard the model works at reasoning and tool use: `low`, `medium`, `high`, `xhigh`, `max`, depending on the model. You set it with `/effort`, with `--effort` or, for the current session only, with `Shift+↑` and `Shift+↓`. The level is saved per model. See section 4.5.

**Extended thinking**: Reasoning the model does in a separate block before answering. It is always on in Fable, in Haiku 5.5 and, from 5.5 onward, in Opus and Sonnet. You adjust it with the effort or, for a single turn, with the word `ultrathink`, which raises it to `xhigh`. To read summaries of it, set `showThinkingSummaries: true`. See chapter 6.

**Few-shot prompting**: Technique that teaches a style or a format with two or more examples before the request. It is useful when the result is hard to describe in words. See chapter 6.

**Goal (`/goal`)**: Command that sets a completion condition. Claude works, turn after turn, until an evaluator (normally Haiku) judges it reached or impossible. It is the simplest form of loop engineering. See section 15.12.

**Graph engineering**: Term that emerged in July 2026 and is used with several meanings. In this book it means designing a network of agents and loops that check one another: who verifies whom, and where a person steps in. See section 1.7.

**Guardrail**: Constraint that lives *outside* the model and limits its actions, whatever the model decides. In Claude Code there are five layers: sandbox, permissions, hooks, permission modes and human review. The common principle is that the generator does not validate itself. See section 9.1.

**Handoff**: Passing work from one session, agent or person to another, with a document that summarizes it. It is also the name of the Matt Pocock skill that writes that document. See [section 10.3.6](10-skills.md#1036-mattpocockskills).

**Harness (agentic harness)**: The software around the model that provides the tools, executes the calls, applies the permissions and manages the context. Claude Code, OpenAI Codex and OpenCode are harnesses. See section 1.6 and chapter 16.

**Harness engineering**: Work on the agent's environment (tools, permissions, checks, instructions) so that a mistake made once is not repeated. The term spread in February 2026. See sections 1.6 and 1.7.

**Headless mode**: Non-interactive execution with the `-p` flag: Claude receives a prompt, produces the output and exits. It is used in CI/CD and in scripts. See section 15.7.

**Hook**: Action that fires on its own at a Claude Code event, such as `PreToolUse` or `SessionStart`. It can be a command, an HTTP request, a prompt, a subagent or an MCP tool. You use it to validate, log, add context or block. If a hook breaks, the action normally goes through: to block it you need `"onFailure": "block"`. The hooks of a Mod are something else (section 14.8). See chapter 13.

**Hope coding**: Throwing generic requests at the AI and hoping it guesses, without giving context, constraints or a format. See chapter 6.

**Idle compaction**: Compaction that kicks in when a conversation above 200,000 tokens sits idle for almost an hour, before the cache expires. It is on by default and you turn it off from `/config`. See section 8.5.

**JSON-RPC**: Text-based protocol, built on JSON, for remote procedure calls. MCP uses it for all messages between client and server.

**Loop engineering**: Designing a cycle that works without you at every turn: what starts it, which prompt comes next, which verifiable condition stops it. In Claude Code the building blocks are `/loop`, `/schedule`, dynamic workflows and `/goal`. See section 1.7.

**LSP (Language Server Protocol)**: Protocol through which editors receive diagnostics, definitions and code references. In Claude Code `LSP` is also the tool that gives Claude the same information. A plugin can include LSP servers in the `.lsp.json` file. See sections 1.6 and 14.1.

**Managed settings**: Settings distributed by the organization, with the highest precedence: users, projects and flags cannot override them. Some keys, such as `allowManagedPermissionRulesOnly`, take effect only from here. See section 9.8.

**Marketplace**: Index of installable plugins, usually a Git repository, that you register with `/plugin marketplace add`. Anthropic's official one is `claude-plugins-official`, already registered; `claude-community` and `claude-code-plugins` are deprecated. There are also third-party marketplaces, which Anthropic does not review, and private ones. See [section 14.4](14-plugins.md#144-plugin-marketplace).

**MAX_THINKING_TOKENS**: Environment variable that sets a token budget for thinking. Recent models use adaptive reasoning and ignore non-zero values: on those models you adjust the effort instead. See [section 8.10](08-context.md#810-prompt-cache-and-usage-monitoring).

**MCP (Model Context Protocol)**: Open protocol, published by Anthropic in November 2024, that connects an AI application (host) to external data and tools. It is client-server and based on JSON-RPC 2.0. Local servers communicate via stdio, remote ones via Streamable HTTP. There are three primitives: tools, resources and prompts. See chapter 11.

**MCP server**: Process that exposes tools, resources or prompts to a compatible host, written in a language that has an SDK. It is usually local for personal use and remote for teams. See chapter 11.

**MCP tool**: Function exposed by an MCP server, with a name, a description and a JSON schema for its arguments. It is the most used primitive. See section 11.2.

**MEMORY.md**: Index of a project's Auto Memory. At startup Claude Code reads its first 200 lines, or 25 KB. The topic files it lists are loaded only when needed. See section 7.10.

**Meta-prompting**: Asking the AI to write the prompt you will use in a later session. It is useful for new or complex tasks. See chapter 6.

**Mod**: Plugin with a JavaScript or TypeScript module that runs inside Claude Code (as of v2.1.287). It can observe, rewrite or handle events, and add panels, bands and commands. It runs with your permissions, without a sandbox, and can approve a call before you are asked. See section 14.8.

**Native installer**: Official installation method: a `curl` or PowerShell command, without Node.js, with automatic updates. See chapter 2.

**OAuth**: Authentication protocol used the first time you launch `claude`: the browser opens, you log in with your account and the session stays valid. Many remote MCP servers use it too.

**Panel of Experts (Round table)**: Prompt engineering technique that simulates a discussion among experts with different points of view. Its purpose is to bring out the trade-offs of a decision, more than to reach a synthesis. See section 6.4.3.

**Permission mode**: Mode that determines how many confirmations Claude Code asks for. There are six: `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` and `bypassPermissions`. You change it with `Shift+Tab`, with `--permission-mode` or with the `defaultMode` setting. See [section 9.1](09-security.md#91-claude-code-guardrails-defense-in-depth) and [section 9.5](09-security.md#95-dangerous-modes).

**Plan Mode**: Mode in which Claude explores the project and proposes a plan. File edits stay blocked until you approve it, but a shell command can still change files. You activate it with `/plan` or with `Shift+Tab`. See chapter 5.

**Plugin**: Package that bundles skills, subagents, commands, hooks, MCP servers and LSP servers. You install it from a marketplace with `/plugin install` or `claude plugin install`. See chapter 14 and the Mod entry.

**PostToolUse**: Hook event that fires **after** a tool runs. It cannot undo the action, but it can log it, shorten the output or start other operations, such as a lint. See examples B, C and F in [section 13.6](13-hooks.md#136-practical-examples).

**PreCompact**: Hook event that fires **before** compaction, manual or automatic. It can save the transcript or block the operation. See Example E in [section 13.6](13-hooks.md#136-practical-examples).

**PreSkillShellCommand**: Hook event that fires before the shell commands embedded in a skill (v2.1.332). `PreToolUse` does not see them: to stop dangerous commands you need both. See [section 13.3](13-hooks.md#133-lifecycle-events).

**PreToolUse**: Hook event that fires **before** a tool runs. It can block it (exit 2, with the reason on stderr) or change its arguments. It is the most used event for security rules, but not the only one that blocks: see the table in [section 13.3](13-hooks.md#133-lifecycle-events).

**Prompt cache**: Mechanism that keeps the initial, unchanged part of the prompt from one turn to the next. Rereading it normally costs 10% of the input price, and even less on the most recent models. It lasts 5 minutes or one hour, depending on how you access Claude and on the `promptCacheTtl` setting. See [section 8.10](08-context.md#810-prompt-cache-and-usage-monitoring).

**Prompt engineering**: Work on how requests to a model are phrased. There are four ingredients (context, task, constraints, output format), plus the role, which is optional. See chapter 6.

**Prompt injection**: Attack in which malicious instructions, hidden in files, comments or responses from external services, try to manipulate the AI. See [section 9.6](09-security.md#96-prompt-injection).

**Remote Control**: Feature that connects claude.ai/code or the mobile app to a session that keeps running on your machine. You start it with `claude remote-control`, `claude --remote-control` or `/remote-control`. You need a subscription, and the computer has to stay on. See section 15.13.

**REPL (Read-Eval-Print Loop)**: Interactive cycle in which you type, the program executes and shows the result. The Claude Code session works this way.

**REVIEW.md**: File with the team's review rules, in the repository root. `/code-review` reads it, in the version found on the default branch of `origin`. See section 4.5.

**Sandbox**: Restrictions the operating system imposes on shell commands and their child processes: which files they can write, which domains they can reach. It is off until you enable it with `/sandbox`. It uses Seatbelt on macOS and bubblewrap on Linux and WSL2; it is not available on native Windows. As of v2.1.341 it also hides the most common credentials. It limits the damage of a mistake, but it is not a security boundary. See section 9.8.

**Session**: Conversation with Claude Code, with its own context and history. You can resume it even after a restart.

**SessionStart**: Hook event that fires when a session starts or resumes, and after `/clear` or a compaction. You use it to add context, such as the current branch. See Example D in [section 13.6](13-hooks.md#136-practical-examples).

**`/ship` and `/steward`**: Bundled skills that see a pull request through. `/ship` opens it, reviews it and fixes CI and comments; `/steward` watches a pull request that is already open. The merge is still up to you. See section 15.13.

**Skill**: Folder with a `SKILL.md` file and any resources it needs. Claude loads it when the description matches the task, or you launch it yourself with `/skill-name`. *Bundled skills*, such as `/code-review` and `/loop`, are included in Claude Code. Others come from plugins and MCP servers. See chapter 10.

**Slash command**: Command that starts with `/` inside a session, such as `/init` or `/compact`. Launch flags start with `--` instead. See chapter 4.

**Streamable HTTP**: MCP transport for remote servers. Every message is a POST to a single endpoint; the response is a JSON object or an SSE stream. In Claude Code you register it with `--transport http`. The old HTTP+SSE is deprecated. See section 11.2.

**Subagent**: Claude instance with a separate context, launched with the `Agent` tool for a specific search or task. It returns only a summary to the main session. By default it works in the background. See chapter 12.

**Token**: Unit of measurement of text for a model: about 2.5 characters in English with models from Opus 4.7 onward, somewhat more with earlier ones. API costs are calculated on input and output tokens.

**Tool search**: Mechanism, on by default, that loads only the names of MCP tools at startup. Claude retrieves the full schema with `ToolSearch` when it needs it. You control it with `ENABLE_TOOL_SEARCH` and with the `alwaysLoad` field. See section 11.7.

**Tool use**: The API mechanism through which the model asks for a tool to be executed (`tool_use` block) and receives the outcome (`tool_result` block). See section 1.6.

**Transcript**: The complete log of a session: messages, responses and tool output. Compaction replaces it, in the context, with a summary; a `PreCompact` hook can save a copy first. See Example E in [section 13.6](13-hooks.md#136-practical-examples).

**UserPromptSubmit**: Hook event that fires when you send a message. It can add context or block the prompt before it reaches the model. See [section 13.3](13-hooks.md#133-lifecycle-events).

**Vibe coding**: Development style in which you describe in words what the program should do and the AI writes the code. See section 1.7.

**Workspace trust**: Prompt in which an interactive session asks whether you trust a new folder. If you accept, the repository's hooks and settings can run commands on your computer. With `-p` the prompt does not appear. See [section 9.6](09-security.md#96-prompt-injection).

**Worktree**: Separate checkout of a Git repository, on its own branch. `claude -w <name>` starts a session in a worktree, so parallel sessions do not overwrite each other's files. See section 15.13.

**WSL2 (Windows Subsystem for Linux)**: Linux environment built into Windows 10 and 11. On Windows you need it to use the sandbox. See chapter 2.

---

> ← [Afterword](afterword.md) | [Index](README.md) | [Appendix B — Sources](appendix-b-sources.md) →
