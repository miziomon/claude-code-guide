# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Appendix A — Glossary](appendix-a-glossary.md) | [Index](README.md) | [Appendix C — Release notes](appendix-c-release-notes.md) →

---

## Appendix B — Sources

To dig deeper or verify up-to-date specifications; all addresses were last checked on October 30, 2026:

**Official Anthropic documentation:**

- **Claude Code overview**: https://code.claude.com/docs/en/overview
- **CLI reference**: https://code.claude.com/docs/en/cli-reference
- **Setup and installation**: https://code.claude.com/docs/en/setup
- **Interactive mode and shortcuts**: https://code.claude.com/docs/en/interactive-mode
- **Official cheatsheet**: https://support.claude.com/en/articles/14553413-claude-code-cheatsheet
- **GitHub repository**: https://github.com/anthropics/claude-code
- **npm package**: https://www.npmjs.com/package/@anthropic-ai/claude-code

**The history of Claude Code (section 1.1):**

- **Claude 3.7 Sonnet and Claude Code (February 24, 2025)**: https://www.anthropic.com/news/claude-3-7-sonnet
- **Claude 4 and general availability of Claude Code (May 22, 2025)**: https://www.anthropic.com/news/claude-4
- **Plugins for Claude Code (October 9, 2025)**: https://claude.com/blog/claude-code-plugins

**Official model announcements (section 1.5 and Appendix D):**

- **Claude Opus 4.5 (November 24, 2025)**: https://www.anthropic.com/news/claude-opus-4-5
- **Claude Opus 4.6 (February 5, 2026)**: https://www.anthropic.com/news/claude-opus-4-6
- **Claude Sonnet 4.6 (February 17, 2026)**: https://www.anthropic.com/news/claude-sonnet-4-6
- **Project Glasswing and Claude Mythos Preview (April 7, 2026)**: https://www.anthropic.com/glasswing
- **Claude Opus 4.7 (April 16, 2026)**: https://www.anthropic.com/news/claude-opus-4-7
- **Claude Opus 4.8 (May 28, 2026)**: https://www.anthropic.com/news/claude-opus-4-8
- **Claude Fable 5 and Mythos 5 (June 9, 2026)**: https://www.anthropic.com/news/claude-fable-5-mythos-5
- **Claude Sonnet 5 (June 30, 2026)**: https://www.anthropic.com/news/claude-sonnet-5
- **Claude Opus 5 (July 24, 2026)**: https://www.anthropic.com/news/claude-opus-5
- **Claude Fable 5.1 and Mythos 5.1 (September 1, 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-1
- **Claude Opus 5.5 (September 22, 2026)**: https://www.anthropic.com/claude-opus-5-5
- **Claude Sonnet 5.5 (September 28, 2026)**: https://www.anthropic.com/claude-sonnet-5-5
- **Claude Haiku 5.5 (October 7, 2026), overview (docs)**: https://platform.claude.com/docs/en/models/haiku-5-5/overview
- **Models overview (docs)**: https://platform.claude.com/docs/en/models/overview
- **Model pricing (docs)**: https://platform.claude.com/docs/en/about-claude/pricing
- **Model lifecycle and deprecations (docs)**: https://platform.claude.com/docs/en/about-claude/model-deprecations
- **Model configuration in Claude Code (aliases, effort, `[1m]`)**: https://code.claude.com/docs/en/model-config

**Harness: concepts and how it works (section 1.6):**

- **How Claude Code works (agentic harness, agentic loop)**: https://code.claude.com/docs/en/how-claude-code-works
- **Tools reference**: https://code.claude.com/docs/en/tools-reference
- **Sandboxing of the Bash tool**: https://code.claude.com/docs/en/sandboxing
- **Permission modes**: https://code.claude.com/docs/en/permission-modes
- **Agent SDK, overview**: https://code.claude.com/docs/en/agent-sdk/overview
- **Tool use with Claude (API)**: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Anthropic Engineering, Writing effective tools for AI agents (September 2025)**: https://www.anthropic.com/engineering/writing-tools-for-agents
- **Anthropic Engineering, Building Effective AI Agents (December 2024)**: https://www.anthropic.com/engineering/building-effective-agents
- **DeepSeek Harness, repository and security note**: https://github.com/deepseek-ai/deepseek-harness
- **Harness², Google Research**: https://github.com/google-research/harness2
- **Hernesto, repository**: https://github.com/mavidasnc/hernesto
- **Maurizio Pelizzone, Harness AI: che cos'è e perché lo stesso modello rende diverso (in Italian)**: https://maurizio.mavida.com/2026/10/06/harness-agenti-ai/

**From prompt engineering to graph engineering (section 1.7):**

- **Tobi Lütke, "context engineering" (June 2025)**: https://x.com/tobi/status/1935533422589399127
- **Andrej Karpathy, "context engineering" (June 25, 2025)**: https://x.com/karpathy/status/1937902205765607626
- **Mitchell Hashimoto, My AI Adoption Journey (February 5, 2026)**: https://mitchellh.com/writing/my-ai-adoption-journey
- **OpenAI, Harness engineering (February 2026)**: https://openai.com/index/harness-engineering/
- **Andrej Karpathy, "agentic engineering" (February 2026)**: https://x.com/karpathy/status/2019137879310836075
- **Addy Osmani, Loop Engineering (June 7, 2026)**: https://addyosmani.com/blog/loop-engineering/
- **Peter Steinberger, post on agent graphs (July 18, 2026)**: https://x.com/steipete/status/2078277297791189132
- **LangChain, 3 years of graph engineering with LangGraph (July 22, 2026)**: https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph

**Installation, first project, commands and Plan Mode (chapters 2-5):**

- **Authentication**: https://code.claude.com/docs/en/authentication
- **Quickstart**: https://code.claude.com/docs/en/quickstart
- **Slash commands (reference)**: https://code.claude.com/docs/en/commands
- **Local review with `/code-review`**: https://code.claude.com/docs/en/code-review-local
- **`/security-review` without `origin/HEAD`**: https://code.claude.com/docs/en/errors#security-review-fails-without-origin-head
- **Fast mode**: https://code.claude.com/docs/en/fast-mode
- **Reviewing and approving the plan**: https://code.claude.com/docs/en/permission-modes#review-and-approve-a-plan
- **Queuing messages while Claude works**: https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works
- **Effort level**: https://code.claude.com/docs/en/model-config#adjust-effort-level

**Official prompting guides (chapter 6):**

- **Prompting best practices (all current models)**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Prompting Claude Opus 5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- **Prompting Claude Opus 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- **Prompting Claude Sonnet 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
- **Anthropic Engineering, Effective context engineering for AI agents (September 2025)**: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

**Prompt engineering and context engineering resources (chapter 6):**

- **Prompting Guide**: https://www.promptingguide.ai/
- **Elastic — Context engineering vs. prompt engineering**: https://www.elastic.co/search-labs/blog/context-engineering-vs-prompt-engineering
- **Chroma — Context Rot: How Increasing Input Tokens Impacts LLM Performance**: https://www.trychroma.com/research/context-rot

**Memory and context (chapters 7 and 8):**

- **Memory and `CLAUDE.md`**: https://code.claude.com/docs/en/memory
- **Data usage**: https://code.claude.com/docs/en/data-usage
- **Costs and token consumption**: https://code.claude.com/docs/en/costs
- **Prompt caching in Claude Code**: https://code.claude.com/docs/en/prompt-caching
- **Explore the context window**: https://code.claude.com/docs/en/context-window
- **Context window and auto-compaction**: https://code.claude.com/docs/en/model-config#context-window-and-auto-compaction
- **Environment variables**: https://code.claude.com/docs/en/env-vars

**Community resources cited in the guide (chapters 7 and 8):**

- **Caveman skill (Julius Brussee)**: https://github.com/JuliusBrussee/caveman
- **Superpowers (Jesse Vincent)**: https://github.com/obra/superpowers
- **claude-mem (Alex Newman / @thedotmack)**: https://github.com/thedotmack/claude-mem
- **Andrej Karpathy, thread on coding agents (January 26, 2026)**: https://x.com/karpathy/status/2015883857489522876
- **Andrej Karpathy, "docs for LLMs" (March 2025)**: https://x.com/karpathy/status/1899876370492383450
- **Forrest Chang, andrej-karpathy-skills (CLAUDE.md)**: https://github.com/multica-ai/andrej-karpathy-skills

**Security, permissions and managed settings (chapter 9):**

- **Permissions**: https://code.claude.com/docs/en/permissions
- **Security**: https://code.claude.com/docs/en/security
- **Managed settings**: https://code.claude.com/docs/en/managed-settings
- **Server-managed settings**: https://code.claude.com/docs/en/server-managed-settings
- **Settings reference**: https://code.claude.com/docs/en/settings-reference

**Skills (chapter 10):**

- **Agent Skills, the open standard**: https://agentskills.io
- **Skills in Claude Code**: https://code.claude.com/docs/en/skills
- **Skills in the anthropics/skills repository**: https://github.com/anthropics/skills/tree/main/skills
- **skill-creator in the official marketplace**: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator

**Official skill repositories (chapter 10):**

- **Anthropic — Skills**: https://github.com/anthropics/skills
- **WordPress — Agent Skills**: https://github.com/WordPress/agent-skills
- **Vercel Labs — Agent Skills**: https://github.com/vercel-labs/agent-skills
- **Trail of Bits — Skills**: https://github.com/trailofbits/skills

**Official MCP (Model Context Protocol) sources (chapter 11):**

- **MCP documentation**: https://modelcontextprotocol.io/
- **Protocol specification (current revision)**: https://modelcontextprotocol.io/specification/latest
- **Specification 2026-07-28, changelog and transports**: https://modelcontextprotocol.io/specification/2026-07-28/changelog and https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- **Anthropic — MCP announcement (November 2024)**: https://www.anthropic.com/news/model-context-protocol
- **Official Python SDK**: https://github.com/modelcontextprotocol/python-sdk
- **Python SDK, `mcp` package on PyPI (release 2.0 of July 28, 2026, 2.3 of October 2, 2026)**: https://pypi.org/project/mcp/
- **Official TypeScript SDK**: https://github.com/modelcontextprotocol/typescript-sdk
- **Reference MCP servers (Anthropic)**: https://github.com/modelcontextprotocol/servers
- **Anthropic Directory (connectors)**: https://claude.ai/directory
- **Claude Code, MCP**: https://code.claude.com/docs/en/mcp
- **Linear, MCP server**: https://linear.app/docs/mcp

**Official WordPress REST API sources (section 11.5):**

- **REST API Handbook**: https://developer.wordpress.org/rest-api/
- **Application Passwords**: https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
- **REST API: posts endpoint**: https://developer.wordpress.org/rest-api/reference/posts/

**Subagents (chapter 12):**

- **Subagents in Claude Code**: https://code.claude.com/docs/en/sub-agents
- **Subagents in the Agent SDK (depth, concurrency, spend)**: https://code.claude.com/docs/en/agent-sdk/subagents
- **Persistent subagent memory**: https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- **Agent Teams**: https://code.claude.com/docs/en/agent-teams

**Hooks and plugins (chapters 13 and 14):**

- **Hooks (reference)**: https://code.claude.com/docs/en/hooks
- **Settings (`settings.json`)**: https://code.claude.com/docs/en/settings
- **Plugins (reference)**: https://code.claude.com/docs/en/plugins-reference
- **Installing plugins**: https://code.claude.com/docs/en/plugins/install
- **Official Anthropic marketplaces**: https://code.claude.com/docs/en/plugins/anthropic-marketplaces
- **Creating a marketplace**: https://code.claude.com/docs/en/plugin-marketplaces
- **`claude plugin` commands**: https://code.claude.com/docs/en/plugins/cli-reference

**Mods (section 14.8):**

- **Mods overview**: https://code.claude.com/docs/en/plugins/mods/overview
- **Creating a mod**: https://code.claude.com/docs/en/plugins/mods/create
- **Drawing in the interface**: https://code.claude.com/docs/en/plugins/mods/interface
- **Mods reference**: https://code.claude.com/docs/en/plugins/mods/reference
- **Anthropic example mods**: https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods
- **Maurizio Pelizzone, Mod di Claude Code: 2 esperimenti, codice gratuito (usage-band and info-panel) (in Italian)**: https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/

**Advanced workflows, parallel and remote sessions, CI (chapter 15 and section 17.3):**

- **Dynamic workflows**: https://code.claude.com/docs/en/workflows
- **`/goal`**: https://code.claude.com/docs/en/goal
- **Headless mode**: https://code.claude.com/docs/en/headless
- **GitHub Actions**: https://code.claude.com/docs/en/github-actions and https://github.com/anthropics/claude-code-action
- **Checkpoints and `/rewind`**: https://code.claude.com/docs/en/checkpointing
- **Scheduled tasks and `/loop`**: https://code.claude.com/docs/en/scheduled-tasks
- **Routines**: https://code.claude.com/docs/en/routines
- **Desktop scheduled tasks**: https://code.claude.com/docs/en/desktop-scheduled-tasks
- **Remote Control**: https://code.claude.com/docs/en/remote-control
- **Claude Code on the web (cloud sessions)**: https://code.claude.com/docs/en/claude-code-on-the-web
- **Agent view**: https://code.claude.com/docs/en/agent-view
- **Desktop app**: https://code.claude.com/docs/en/desktop
- **Agent SDK with the Claude plan**: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan

**Harnesses compared (chapter 16):**

- **Claude Code, AGENTS.md in the Memory page**: https://code.claude.com/docs/en/memory#agents-md
- **Claude Code, third-party provider integrations**: https://code.claude.com/docs/en/third-party-integrations
- **Claude Code, LLM gateway**: https://code.claude.com/docs/en/llm-gateway
- **Claude Code, license**: https://github.com/anthropics/claude-code/blob/main/LICENSE.md
- **Claude, plans and pricing**: https://claude.com/pricing
- **OpenAI Codex, repository**: https://github.com/openai/codex
- **OpenAI Codex, CLI documentation** (the developers.openai.com/codex addresses redirect here): https://learn.chatgpt.com/docs/codex/cli
- **OpenAI Codex, models and pricing**: https://learn.chatgpt.com/docs/models and https://learn.chatgpt.com/docs/pricing
- **OpenAI Codex, sandbox and approvals**: https://learn.chatgpt.com/docs/sandboxing and https://learn.chatgpt.com/docs/agent-approvals-security
- **OpenAI Codex, AGENTS.md, subagents, skills, hooks, MCP**: https://learn.chatgpt.com/docs/agent-configuration/agents-md, https://learn.chatgpt.com/docs/agent-configuration/subagents, https://learn.chatgpt.com/docs/skills-and-plugins, https://learn.chatgpt.com/docs/hooks, https://learn.chatgpt.com/docs/extend/mcp
- **OpenAI Codex, Codex Cloud**: https://learn.chatgpt.com/docs/cloud
- **OpenCode, documentation**: https://opencode.ai/docs
- **OpenCode, repository**: https://github.com/anomalyco/opencode
- **OpenCode, agents, permissions, tools, rules, skills, plugins, providers**: https://opencode.ai/docs/agents, https://opencode.ai/docs/permissions, https://opencode.ai/docs/tools, https://opencode.ai/docs/rules, https://opencode.ai/docs/skills, https://opencode.ai/docs/plugins, https://opencode.ai/docs/providers
- **OpenCode, Zen and Go**: https://opencode.ai/docs/zen and https://opencode.ai/docs/go

**The rest of the landscape (section 16.6):**

- **Google, transition from Gemini CLI to Antigravity CLI**: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- **Gemini CLI, repository**: https://github.com/google-gemini/gemini-cli
- **GitHub Copilot CLI, general availability (February 2026)**: https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- **Cursor CLI, agent mode and move to the cloud**: https://cursor.com/changelog/cli-jan-16-2026
- **Cursor joins SpaceX**: https://cursor.com/blog/joining-spacex
- **Kiro CLI**: https://kiro.dev/blog/introducing-kiro-cli/ and https://kiro.dev/blog/cli-2-0/
- **Amp becomes an independent company**: https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- **Amp, official news**: https://ampcode.com/news/the-coding-agent-is-dead and https://ampcode.com/news/neo
- **Cline CLI 2.0 and Cline SDK**: https://cline.bot/blog/introducing-cline-cli-2-0 and https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime
- **Anaconda acquires Kilo Code**: https://www.anaconda.com/blog/anaconda-acquires-kilo-code
- **goose in the Agentic AI Foundation**: https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- **Crush, repository**: https://github.com/charmbracelet/crush
- **Qwen Code, repository**: https://github.com/QwenLM/qwen-code
- **Mistral Vibe CLI and Devstral 2**: https://mistral.ai/news/devstral-2-vibe-cli/
- **Warp goes open source (April 2026)**: https://www.warp.dev/newsroom/2026/4/28/warp-open-sources-its-agentic-development-environment
- **Aider, releases**: https://github.com/Aider-AI/aider/releases
- **Roo Code, archived repository**: https://github.com/RooCodeInc/Roo-Code
- **DeepSeek Harness and Harness²**: see the sources for section 1.6

---

> ← [Appendix A — Glossary](appendix-a-glossary.md) | [Index](README.md) | [Appendix C — Release notes](appendix-c-release-notes.md) →
