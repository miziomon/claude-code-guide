# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Afterword](afterword.md) | [Index](README.md) | [Appendix B — Sources](appendix-b-sources.md) →

---

## Appendix A — Glossary

Recurring terms in the guide and in the Claude Code ecosystem, useful as a quick reference.


**Agent (agentic)**: An AI system capable of performing actions in the real world (commands, file changes, API calls), not just producing text. Claude Code is an agent, unlike classic chat. Concretely, an agent is the model plus the harness around it (see the Harness entry).

**Agent SDK**: Python and TypeScript library that exposes the same agentic loop as Claude Code (tools, permissions, sessions, hooks) so you can embed an agent in your own application. With a Claude subscription the SDK draws on the plan's limits like the CLI; the API key requirement for products aimed at other people, announced in spring 2026, has been paused since June 15, 2026, and since October 7, 2026 Max and Team include monthly API credits that can also be spent on the SDK. See section 15.13.

**Agent Teams**: Experimental Claude Code feature (requires the environment variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) in which several independent Claude instances run concurrently in separate sessions, coordinated by a shared task list and a mailbox through which teammates write to each other directly. Since v2.1.178 every session has a single implicit team, to which Claude adds a teammate when it calls the `Agent` tool with a `name` parameter. Not to be confused with subagents, which report only to the agent that launched them. See section 12.7.

**Agent view**: Screen opened by `claude agents` that gathers the background sessions, split between those at work, those waiting for an answer and those finished; from there you start new sessions and attach to existing ones. See section 15.13.

**Agentic engineering**: Umbrella label proposed by Andrej Karpathy in February 2026 for the work of those who orchestrate and supervise agents instead of writing the code; it covers harness, loop and graph engineering. Not to be confused with vibe coding, which is a style. See section 1.7.

**Agentic loop**: The repetition of context gathering, action through tools and verification of the result, until the task is done. It is the engine of every harness. See section 1.6.

**AGENTS.md**: Persistent instruction file for coding agents, read by OpenAI Codex and by OpenCode. Claude Code reads it since v2.1.277, but only when there is no `CLAUDE.md`. See chapter 16.

**Auto-compact**: Automatic compaction of the conversation as it approaches the context window limit, using the same mechanism as `/compact`. The threshold is set with `/autocompact` (saved as `autoCompactWindow`), with the `--autocompact` flag or with `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; `DISABLE_AUTO_COMPACT=1` turns it off while leaving `/compact` available. See section 8.5.

**Auto Memory**: Persistent memory that Claude Code feeds on its own during sessions (introduced in v2.1.32, manageable with `/memory` since v2.1.59). Unlike `CLAUDE.md`, written by the user, Auto Memory is written by the model: it accumulates learnings, patterns and recurring corrections of the project. It lives in `~/.claude/projects/<project>/memory/` and is organized as an index (`MEMORY.md`) plus topic files loaded on demand.

**Auto mode**: Permission mode in which a separate model, the classifier, reviews actions before execution and blocks those that go beyond the request or look risky, while reads and edits inside the working directory pass without a prompt. Since v2.1.284 it is the mode interactive sessions start in when no setting chooses another; it is turned off with `disableAutoMode`. It reduces prompts, it does not guarantee safety. See [section 9.5](09-security.md#95-dangerous-modes), which also describes auto mode.

**Chain of Thought (CoT)**: Prompt engineering technique that explicitly asks the model to "reason step by step" before answering, instead of producing the conclusion directly. It forces the logical steps into the open and improves accuracy on complex tasks (debugging, architectural decisions, multi-stage problems).

**Checkpoints and rewind**: Claude Code's safety net: at every prompt a checkpoint of the files changed by the editing tools is saved, and `/rewind` (aliases `/checkpoint` and `/undo`) or `Esc Esc` on an empty input restore code, conversation or both. It does not track changes made with Bash commands and does not replace version control. See sections 4.5 and 15.9.

**Classifier**: Separate model that, in auto mode, reviews every action before execution and blocks those that go beyond the request, touch unrecognized infrastructure or appear driven by hostile content read during the work. It does not see tool results; after three blocks in a row or twenty in the session, auto mode is suspended and Claude Code goes back to asking for confirmation. See [section 9.5](09-security.md#95-dangerous-modes).

**`.claude/rules/`**: Folder of modular rules in Markdown, one topic per file, explored recursively. A rule without frontmatter is loaded at startup like `.claude/CLAUDE.md`; with the `paths:` field it enters the context only when Claude works on matching files. Personal rules valid for every project go in `~/.claude/rules/`. See section 7.5.

**CLAUDE.md**: Markdown file in the project root that holds persistent context: stack, conventions, commands, rules. Read automatically at every session.

**CLI (Command Line Interface)**: Command-line interface. The `claude` tool is used from the terminal rather than from a browser.

**Cloud session**: Claude Code session that runs on a virtual machine managed by Anthropic, on a clone of the GitHub repository, and keeps going even with the laptop closed. It is started from claude.ai/code, from the mobile or Desktop app, or with `claude --cloud "<task>"` (the old `--remote` is a deprecated alias); `claude --teleport` brings it back into the terminal. See section 15.13.

**Compaction**: Replacement of the conversation history with a summary that keeps key decisions and context, so as to free the window without losing the thread. It is run by hand with `/compact`, optionally with a hint on what to prioritize, or it kicks in on its own near the limit (see the Auto-compact entry). See [section 8.5](08-context.md#85-compression-compact-and-clear).

**Context engineering**: Discipline that Anthropic defines as the set of strategies for curating and maintaining the optimal set of tokens during inference: not *how* to phrase the request, but *which* information (system prompt, tools, files read, history, memory) to put in the window at each turn. The term took hold in June 2025; in Claude Code it takes shape in `CLAUDE.md`, Auto Memory, compaction and delegation to subagents. See sections 1.7 and 6.4.4 and chapter 8.

**Dynamic workflow and Ultracode**: Orchestration script that Claude generates and runs in the background to have dozens of subagents work in parallel, collecting their results outside the conversation context. It is started with the keyword `ultracode` in a prompt, with the Ultracode switch of `/effort` (which lets Claude decide when it is needed) or with ready-made workflows such as `/deep-research`; `/workflows` shows their progress. It consumes far more tokens than a normal conversation. See section 15.11.

**Effort**: Level of effort the model puts into reasoning and tool use (`low`, `medium`, `high`, `xhigh`, `max`, depending on the model), balancing speed, cost and depth. It is set with `/effort` or with the `--effort` flag; since v2.1.251 the level is saved per model. On recent models it replaces `MAX_THINKING_TOKENS` as the main lever. See section 4.5.

**Extended thinking**: Reasoning the model carries out in a separate block before answering, the native version of Chain of Thought. On Opus 5.5, Sonnet 5.5, Haiku 5.5 and the Fable models it is always on and cannot be turned off; in Claude Code it is governed through the effort (`/effort`) and, for the current turn only, with the `ultrathink` keyword, while `Ctrl+O` expands the reasoning in the interface. See [section 6.6](06-prompt-engineering.md#66-the-generation-5-models-what-to-remove-from-prompts-and-what-to-add).

**Few-shot prompting**: Technique that teaches the desired style or format by providing two or more examples before the actual request. Particularly effective for voice consistency (FAQ, microcopy) and for reproducing structured formats that are hard to describe in words.

**Goal (`/goal`)**: Command that sets a completion condition: Claude keeps working, turn after turn, until an evaluator (normally Haiku) judges it reached or impossible. It is the simplest form of loop engineering. See section 15.12.

**Graph engineering**: Term that emerged in July 2026, still fragile and used with several meanings. In this book it means designing a network of agents and loops that check one another, deciding who verifies whom and at which point a human steps in. See section 1.7.

**Guardrail**: Deterministic constraint that lives *outside* the model and limits Claude's actions regardless of what the model "decides". It is not a suggestion in the system prompt (optative): it is a gate downstream of the decision. In Claude Code guardrails are layered on four levels: declarative permissions (`settings.json`), programmatic hooks (`PreToolUse`), execution modes (Plan Mode, `--dangerously-skip-permissions`) and human review. The common calibration principle: the generator does not validate itself. See chapter 9 for the full treatment.

**Harness (agentic harness)**: The software layer around the model that provides the tools, executes the calls, applies the permissions and manages the context, turning the model into an operational agent. Claude Code, OpenAI Codex and OpenCode are harnesses. See section 1.6 and chapter 16.

**Harness engineering**: Work on the environment the agent operates in (tools, permissions, checks, persistent instructions) so that a mistake made once is not repeated. The term settled in February 2026, with Mitchell Hashimoto and with a write-up from OpenAI. See sections 1.6 and 1.7.

**Headless mode**: Non-interactive execution through the `-p` flag. Claude receives a prompt, produces output, exits. Used for CI/CD and automation.

**Hook**: Script (bash, HTTP, prompt, agent or MCP tool) configured in `settings.json` that intercepts Claude Code lifecycle events: `PreToolUse`, `PostToolUse`, `SessionStart`, `UserPromptSubmit`, and others. Used to validate, log, inject context or block operations. Different from a Subagent (which performs delegated work) and from a Skill (which enriches the main agent's context): a Hook acts **around** the main agent without being part of it. For the full treatment see chapter 13. Not to be confused with the hooks of a Mod, which are functions executed inside Claude Code (section 14.8).

**Hope coding**: Prompt engineering antipattern: throwing generic requests at the AI "hoping" it guesses what we wanted, without specifying context, constraints or output format. It produces random results and contrasts with *conscious Vibe coding* (see the Vibe coding entry) based on structured prompts.

**JSON-RPC**: Text-based communication protocol (built on JSON) for remote procedure calls. It is the base layer on which MCP packages all its messages between client and server. It defines request, response and notification in a standardized format.

**Loop engineering**: Design of the cycle that works without turn-by-turn human intervention: the trigger, the generation of the next prompt and a stop condition a machine can verify. The name spread in June 2026 with an article by Addy Osmani; in Claude Code the building blocks are `/loop`, `/schedule`, dynamic workflows and `/goal`. See section 1.7.

**LSP (Language Server Protocol)**: Protocol through which editors obtain diagnostics, definitions and code references from a language server. In Claude Code `LSP` is also the name of the read tool that gives Claude the same information, and a plugin can ship LSP servers declared in `.lsp.json`. See [section 1.6](01-what-is-claude-code.md#16-model-and-harness-what-turns-a-model-into-an-agent) and [section 14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map).

**Managed settings**: Settings distributed by the organization (system-level `managed-settings.json` file, MDM profiles or policies, server-managed settings from the claude.ai console) with the highest precedence, which no user, project or flag can override. Some keys, such as `allowManagedPermissionRulesOnly` or `allowManagedHooksOnly`, take effect only from here. See section 9.8.

**Marketplace**: Published index of installable plugins, normally a Git repository with an expected structure, registered with `/plugin marketplace add`. There are three from Anthropic (the official `claude-plugins-official`, added on its own at first launch, the community one and the demo one), third-party marketplaces not reviewed by Anthropic, and the organization's private marketplaces. See [section 14.4](14-plugins.md#144-plugin-marketplace).

**MAX_THINKING_TOKENS**: Environment variable that sets a token budget for extended thinking. It is no longer the main lever for containing output tokens: Fable, Sonnet 5 and later, Haiku 5.5 and Opus 4.7 and later always use adaptive reasoning and ignore non-zero values, and on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable not even `0` turns thinking off. On these models you adjust the effort with `/effort` (see the Effort entry). See [section 8.10](08-context.md#810-prompt-cache-and-consumption-observability).

**MCP (Model Context Protocol)**: Open protocol, open-sourced by Anthropic in November 2024, that standardizes how an AI application (host) connects to external data sources and tools. Client-server model based on JSON-RPC 2.0; transport via stdio (local) or Streamable HTTP (remote), while the old HTTP+SSE is deprecated. The current revision of the specification, 2026-07-28, makes the protocol stateless and removes the `initialize` handshake. Three primitives: tools, resources, prompts. See chapter 11 for the full treatment.

**MCP server**: Process that implements the MCP protocol and exposes one or more capabilities (tools, resources, prompts) to a compatible AI host. It can be written in any language for which an SDK exists (Python, TypeScript, Java, C#, Rust, Kotlin, Swift). Typically local (stdio) for personal integrations, hosted (Streamable HTTP) for team integrations.

**MCP tool**: One of the three primitives of an MCP server: a callable function exposed by a server. It has a name, a text description readable by the AI, and a JSON schema for its arguments. When the model decides to call it, the host sends a `tools/call` JSON-RPC request to the server. It is the most used primitive in custom MCP servers.

**MEMORY.md**: Index file of a project's Auto Memory, located in `~/.claude/projects/<project>/memory/`. Loaded at every session (limit ~200 lines, ~25 KB), it lists and describes the topic files in the folder, which are then loaded on demand when their content is relevant.

**Meta-prompting**: Prompt engineering technique that consists in asking the AI itself to write the prompt to be used in a later session. Pattern: the model, in the role of "Expert Prompt Engineer", analyzes raw specifications, asks clarifying questions, produces a final structured prompt. Useful for new or complex tasks that deserve formalization.

**Mod**: Plugin that contains a JavaScript or TypeScript module executed inside the Claude Code process (since v2.1.287). Its functions, called hooks like those in the settings but different from them, receive events (tool calls, prompts, interface drawing) and can observe them, rewrite them or answer in their place: they add panels, bands above the prompt and commands, and redraw parts of the interface, but not the permission request. It runs with the user's permissions and without a sandbox. See section 14.8.

**Native installer**: Official installation method introduced by Anthropic in 2025: a `curl` or `PowerShell` command with no Node.js dependency, with auto-update.

**OAuth**: Authentication protocol used at the first launch of `claude`. It opens the browser, you log in with your Anthropic account, the session persists.

**Panel of Experts (Round table)**: Prompt engineering technique that simulates a discussion among virtual experts, each with their own point of view and area of expertise. Particularly valuable for exploring an idea, questioning your own convictions, choosing a stack or stress-testing an architecture: the value lies not in the final synthesis but in making explicit the trade-offs each decision entails. See section 6.4.3 for the full prompt template.

**Permission mode**: Mode that sets how much confirmation Claude Code asks for before acting. There are six: `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` and `bypassPermissions`; it is changed with `Shift+Tab`, with the `--permission-mode` flag or with the `defaultMode` setting. See [section 9.2](09-security.md#92-the-permissions-system).

**Plan Mode**: Analysis-only mode in which Claude reads the project, can run exploratory shell commands and proposes a plan, but does not change any file until you approve it. It is activated with `/plan` or by cycling through the permission modes with `Shift+Tab` (`default → acceptEdits → plan`, then `bypassPermissions` and `auto` when available). See chapter 5.

**Plugin**: Distributable package, installed from a marketplace with `/plugin install` or `claude plugin install`, that bundles several components: skills, subagents, commands, hooks, MCP and LSP servers, executables and default settings. For plugins with a JavaScript or TypeScript module executed inside Claude Code see the Mod entry. See chapter 14.

**PostToolUse**: Lifecycle hook event that fires **after** a tool has completed its execution. Unlike `PreToolUse`, it cannot block the action (already happened), but it can log results, filter noisy output before it reaches the model, or trigger follow-up operations (e.g. linting, audit log). See examples B and F in [section 13.6](13-hooks.md#136-practical-examples).

**PreCompact**: Lifecycle hook event that fires immediately **before** the `/compact` compaction (automatic or manual) compresses the session transcript. It lets you save the full transcript before the summary replaces it. See Example E in [section 13.6](13-hooks.md#136-practical-examples).

**PreToolUse**: Lifecycle hook event that fires **before** a tool is executed. It can block the operation (exit 2 with a message on stderr) or modify its arguments. It is the only event with real veto power: used for safety rules (e.g. blocking `rm -rf` on critical paths). See Example A in [section 13.6](13-hooks.md#136-practical-examples).

**Prompt cache**: Anthropic mechanism that keeps the stable prefixes of the prompt (MCP tools, system prompt, initial messages) across consecutive turns. It reduces the cost of input tokens by up to 90% for blocks already cached. The cache lasts 5 minutes or one hour: Claude Code requests the one-hour cache for the main conversation only with a subscription within the usage included in the plan, and the TTL is chosen with the `promptCacheTtl` setting. The prefix hierarchy follows the order: tools → system → messages. Its effectiveness can be read in the Prompt cache line of `/usage` (alias `/cost`). See [section 8.10](08-context.md#810-prompt-cache-and-consumption-observability).

**Prompt engineering**: Discipline of formulating effective requests for an LLM. It is built on four fundamental ingredients (context, task, constraints, output format) plus an optional one (role). On the flagship models of 2026 "role prompting" has been scaled back in favor of structural constraints and XML-like delimiters (`<context>`, `<task>`, `<constraints>`, `<output_format>`). See chapter 6 for the full treatment.

**Prompt injection**: Attack in which malicious instructions are injected into files, comments or responses from external services to manipulate the AI's behavior.

**Remote Control**: Feature that connects claude.ai/code or the Claude mobile app to a session that keeps running on your machine, with the local file system, MCP servers and configuration. It is started with `claude remote-control`, `claude --remote-control` or `/remote-control`; it requires a subscription and the computer switched on. See section 15.13.

**REPL (Read-Eval-Print Loop)**: Interactive read-eval-print cycle. The Claude Code interactive session is a REPL.

**Routine**: Saved configuration (prompt, repository, connectors) that runs on Anthropic's cloud infrastructure on a schedule, via API or in response to GitHub events, even with the computer off. It is created with `/schedule`, from the Desktop app or from claude.ai/code/routines; it acts without permission requests and on your behalf. In research preview. See section 15.13.

**Sandbox (operating system)**: Isolation enforced by the operating system (Seatbelt on macOS, bubblewrap on Linux and WSL2; not available on native Windows) that limits the writable files and the reachable network domains for the commands of the `Bash`, `PowerShell` and `Monitor` tools and their child processes. It is enabled with `/sandbox` and configured with the `sandbox.*` settings keys. It is distinct from the harness permission rules, which decide *whether* a command may start, not *what* it may touch once started. See section 9.8.

**Session**: Ongoing conversation with Claude Code, persistent across restarts. Every session has its own context and history.

**SessionStart**: Lifecycle hook event that fires when a session starts (matcher `startup`) or when an existing session is resumed (matcher `resume`). Typically used to inject initial context, dynamic reminders or system state (current branch, project variables). See Example D in [section 13.6](13-hooks.md#136-practical-examples).

**Skill**: Specialized module (a folder with `SKILL.md` and optional resources) that Claude loads on its own when the description matches the task, or that is invoked explicitly with `/skill-name`: after custom commands were merged into skills, every skill is also a slash command. Claude Code includes some bundled skills, such as `/code-review`, `/loop` and `/doctor`. See chapter 10.

**Slash command**: Command that starts with `/` inside an interactive session (e.g. `/init`, `/compact`, `/plan`). Different from the launch flags, which start with `--`.

**Streamable HTTP**: MCP transport for remote servers defined by the 2026-07-28 specification: every message is a POST to a single endpoint, and the response arrives as a JSON object or as an SSE stream tied to that request. In Claude Code it is registered with `--transport http`. It replaces the old, deprecated HTTP+SSE. See section 11.2.

**Subagent**: Claude instance with a separate context, launched by the main agent through the `Agent` tool (renamed from `Task`) to carry out research or specialized tasks without "polluting" the main session's context, to which it returns a summary. Since v2.1.198 subagents run in the background by default. See chapter 12.

**Token**: Unit of measurement of text for an LLM (roughly 4 characters in English, a little less in Italian). API costs are calculated in input and output tokens. Claude Code uses tokens every time it reads a file, receives a prompt or produces a response.

**Tool search**: Mechanism, on by default, that defers MCP tool definitions: at startup only the tool names and the server instructions enter the context, and Claude retrieves the full schema with the `ToolSearch` tool only when needed. It is controlled with the `ENABLE_TOOL_SEARCH` variable and the `alwaysLoad` field. See section 11.7.

**Tool use**: The API mechanism through which the model asks for a tool to be executed (`tool_use` block) and receives the outcome (`tool_result` block). A harness is, in its minimal form, the program that runs this exchange in a loop. See section 1.6.

**Transcript**: The complete text log of a Claude Code session: all user messages, model responses and tool outputs. The transcript grows at every turn and is the main driver of context growth. Compaction via `/compact` replaces it with a summary; `PreCompact` hooks can save it before that happens. See [section 13.6](13-hooks.md#136-practical-examples), Example E.

**UserPromptSubmit**: Lifecycle hook event that fires every time the user sends a message. It can filter, enrich or block the prompt before it reaches the model. See [section 13.4](13-hooks.md#134-matchers-and-inspection-hooks).

**Vibe coding**: Term that became popular in 2024-2025 to describe the AI-assisted development style: instead of writing code by hand, you write a structured prompt that describes what it must do, and the AI generates the implementation.

**Worktree**: Separate checkout of a git repository on its own branch. `claude -w <name>` (long form `--worktree`) starts a session in a worktree under `.claude/worktrees/<name>`, so that several parallel sessions do not step on each other's toes; background sessions move into a worktree on their own before changing files. See section 15.13.

**WSL2 (Windows Subsystem for Linux)**: Linux environment integrated into Windows 10/11. Recommended for using Claude Code on Windows while avoiding many compatibility problems.

---

> ← [Afterword](afterword.md) | [Index](README.md) | [Appendix B — Sources](appendix-b-sources.md) →
