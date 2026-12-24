# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Appendix A — Glossary](appendix-a-glossary.md) | [Index](README.md) | [Appendix C — Release notes](appendix-c-release-notes.md) →

---

## Appendix B — Sources

The sources behind the facts in this book, also useful for checking what has changed. All addresses were last checked on December 22, 2026.

**Official Anthropic documentation:**

- **Claude Code overview**: https://code.claude.com/docs/en/overview
- **CLI reference**: https://code.claude.com/docs/en/cli-reference
- **Setup and installation**: https://code.claude.com/docs/en/setup
- **Interactive mode and shortcuts**: https://code.claude.com/docs/en/interactive-mode
- **Official cheatsheet**: https://support.claude.com/en/articles/14553413-claude-code-cheatsheet
- **GitHub repository**: https://github.com/anthropics/claude-code
- **Changelog**: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- **npm package**: https://www.npmjs.com/package/@anthropic-ai/claude-code

**The history of Claude Code (section 1.1):**

- **Claude 3.7 Sonnet and Claude Code (February 24, 2025)**: https://www.anthropic.com/news/claude-3-7-sonnet
- **Claude 4 and general availability of Claude Code (May 22, 2025)**: https://www.anthropic.com/news/claude-4
- **Plugins for Claude Code (October 9, 2025)**: https://claude.com/resources/articles/claude-code-plugins

**AI app builders (section 1.2):**

- **Lovable, FAQ and GitHub**: https://docs.lovable.dev/introduction/faq and https://docs.lovable.dev/integrations/github
- **Bolt, technologies and GitHub**: https://support.bolt.new/reference/supported-technologies and https://support.bolt.new/integrations/git
- **v0, FAQ**: https://v0.app/docs/faqs
- **Base44, GitHub and developer tools**: https://docs.base44.com/developers/app-code/local-development/github and https://docs.base44.com/documentation/building-your-app/developer-tools
- **Emergent, FAQ and export**: https://help.emergent.sh/faqs and https://help.emergent.sh/export-your-app
- **Google AI Studio, Build**: https://aistudio.google.com/docs/aistudio-build-mode
- **Replit, agent and import**: https://docs.replit.com/features/agent/general-agent and https://docs.replit.com/build/import-from-providers
- **Figma Make, React code, GitHub and backend**: https://www.figma.com/solutions/ai-react-generator/, https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub and https://help.figma.com/hc/en-us/articles/32640822050199-Add-a-backend-to-a-functional-prototype-or-web-app
- **Anything, service shutdown**: https://www.anything.com/docs/closure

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
- **Claude Haiku 5.5 (October 7, 2026)**: https://www.anthropic.com/claude-haiku-5-5
- **Claude Fable 5.2 and Mythos 5.2 (November 9, 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-2
- **Claude Opus 5.6 and Sonnet 5.6 (December 21, 2026)**: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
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
- **Anthropic Engineering, Writing effective tools for AI agents (September 2025)**: https://www.anthropic.com/research/writing-tools-for-agents
- **Anthropic Engineering, Building Effective AI Agents (December 2024)**: https://www.anthropic.com/research/building-effective-agents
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
- **Installation and login problems**: https://code.claude.com/docs/en/troubleshoot-install
- **Monthly API credits for the Max, Ultra and Team plans**: https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
- **Quickstart**: https://code.claude.com/docs/en/quickstart
- **Best practices for Claude Code**: https://code.claude.com/docs/en/best-practices
- **Slash commands (reference)**: https://code.claude.com/docs/en/commands
- **Local review with `/code-review`**: https://code.claude.com/docs/en/code-review-local
- **Review rules with `REVIEW.md`**: https://code.claude.com/docs/en/code-review-customize
- **`/security-review` without `origin/HEAD`**: https://code.claude.com/docs/en/errors#security-review-fails-without-origin-head
- **Fast mode**: https://code.claude.com/docs/en/fast-mode
- **Reviewing and approving the plan**: https://code.claude.com/docs/en/permission-modes#review-and-approve-a-plan
- **Plan in the sidebar**: https://code.claude.com/docs/en/permission-modes#plan-in-a-sidebar
- **Queuing messages while Claude works**: https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works
- **Effort level**: https://code.claude.com/docs/en/model-config#adjust-effort-level

**Official prompting guides (chapter 6):**

- **Prompting best practices (all current models)**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Prompting Claude Opus 5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- **Prompting Claude Opus 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- **Prompting Claude Opus 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- **Prompting Claude Sonnet 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
- **Prompting Claude Sonnet 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- **Prompting Claude Fable 5.2**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- **Anthropic Engineering, Effective context engineering for AI agents (September 2025)**: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

**Prompt engineering and context engineering resources (chapter 6):**

- **Prompting Guide**: https://www.promptingguide.ai/
- **Chroma, Context Rot: How Increasing Input Tokens Impacts LLM Performance**: https://www.trychroma.com/research/context-rot

**Memory and context (chapters 7 and 8):**

- **Memory and `CLAUDE.md`**: https://code.claude.com/docs/en/memory
- **Data usage**: https://code.claude.com/docs/en/data-usage
- **Costs and token consumption**: https://code.claude.com/docs/en/costs
- **Prompt caching in Claude Code**: https://code.claude.com/docs/en/prompt-caching
- **Explore the context window**: https://code.claude.com/docs/en/context-window
- **Context window and auto-compaction**: https://code.claude.com/docs/en/model-config#context-window-and-auto-compaction
- **Environment variables**: https://code.claude.com/docs/en/env-vars
- **Model context windows (API)**: https://platform.claude.com/docs/en/build-with-claude/context-windows
- **Status line**: https://code.claude.com/docs/en/statusline

**Community resources on memory (chapter 7):**

- **claude-mem (Alex Newman / @thedotmack)**: https://github.com/thedotmack/claude-mem
- **Andrej Karpathy, thread on coding agents (January 26, 2026)**: https://x.com/karpathy/status/2015883857489522876
- **Andrej Karpathy, "docs for LLMs" (March 2025)**: https://x.com/karpathy/status/1899876370492383450
- **Forrest Chang, andrej-karpathy-skills (CLAUDE.md)**: https://github.com/multica-ai/andrej-karpathy-skills

**Security, permissions and managed settings (chapter 9):**

- **Permissions**: https://code.claude.com/docs/en/permissions
- **Configuring auto mode**: https://code.claude.com/docs/en/auto-mode-config
- **Sandbox: setup**: https://code.claude.com/docs/en/sandbox-setup
- **Sandbox: reference**: https://code.claude.com/docs/en/sandbox-reference
- **Sandbox: configuration for organizations**: https://code.claude.com/docs/en/sandbox-admin-config
- **Security**: https://code.claude.com/docs/en/security
- **Managed settings**: https://code.claude.com/docs/en/managed-settings
- **Server-managed settings**: https://code.claude.com/docs/en/server-managed-settings
- **Settings reference**: https://code.claude.com/docs/en/settings-reference

**Skills (chapter 10):**

- **Agent Skills, the open standard**: https://agentskills.io
- **Skills in Claude Code**: https://code.claude.com/docs/en/skills
- **Skills from MCP servers**: https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
- **Skills in the anthropics/skills repository**: https://github.com/anthropics/skills/tree/main/skills
- **skill-creator in the official marketplace**: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator

**Third-party skills and catalog (chapter 10):**

- **Anthropic, Skills**: https://github.com/anthropics/skills
- **Superpowers (Jesse Vincent)**: https://github.com/obra/superpowers
- **WordPress, Agent Skills**: https://github.com/WordPress/agent-skills
- **Vercel Labs, Agent Skills**: https://github.com/vercel-labs/agent-skills
- **Trail of Bits, Skills**: https://github.com/trailofbits/skills
- **Caveman (Julius Brussee), repository and measurements**: https://github.com/JuliusBrussee/caveman and https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md
- **JetBrains, Caveman test (July 2026)**: https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/
- **Matt Pocock, Skills (including `handoff`)**: https://github.com/mattpocock/skills
- **Maurizio Pelizzone, putting the `handoff` skill to the test (in Italian)**: https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/
- **`npx skills` and catalog**: https://github.com/vercel-labs/skills and https://www.skills.sh

**Official MCP (Model Context Protocol) sources (chapter 11):**

- **MCP documentation**: https://modelcontextprotocol.io/
- **Protocol specification (current revision)**: https://modelcontextprotocol.io/specification/latest
- **Specification 2026-07-28, changelog and transports**: https://modelcontextprotocol.io/specification/2026-07-28/changelog and https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- **Anthropic, MCP announcement (November 2024)**: https://www.anthropic.com/news/model-context-protocol
- **Official Python SDK**: https://github.com/modelcontextprotocol/python-sdk
- **Python SDK, `mcp` package on PyPI (release 2.0 of July 28, 2026, 2.4 of December 18, 2026)**: https://pypi.org/project/mcp/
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
- **Hooks, practical guide**: https://code.claude.com/docs/en/hooks-guide
- **Check Point Research, CVE-2025-59536**: https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/
- **Settings (`settings.json`)**: https://code.claude.com/docs/en/settings
- **Plugin manifest**: https://code.claude.com/docs/en/plugins/manifest-reference
- **Installing plugins**: https://code.claude.com/docs/en/plugins/install
- **Official Anthropic marketplaces**: https://code.claude.com/docs/en/plugins/anthropic-marketplaces
- **Creating a marketplace**: https://code.claude.com/docs/en/plugins/create-marketplace
- **Plugin security**: https://code.claude.com/docs/en/plugins/security
- **`claude plugin` commands**: https://code.claude.com/docs/en/plugins/cli-reference

**Mods (section 14.8):**

- **Mods overview**: https://code.claude.com/docs/en/plugins/mods/overview
- **Creating a mod**: https://code.claude.com/docs/en/plugins/mods/create
- **Drawing in the interface**: https://code.claude.com/docs/en/plugins/mods/interface
- **Mods reference**: https://code.claude.com/docs/en/plugins/mods/reference
- **Testing a mod**: https://code.claude.com/docs/en/plugins/mods/test
- **Anthropic example mods**: https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods
- **Maurizio Pelizzone, Mod di Claude Code: 2 esperimenti, codice gratuito (usage-band and info-panel) (in Italian)**: https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/

**Advanced workflows, parallel and remote sessions, CI (chapter 15 and section 17.3):**

- **Dynamic workflows**: https://code.claude.com/docs/en/workflows
- **`/goal`**: https://code.claude.com/docs/en/goal
- **Headless mode**: https://code.claude.com/docs/en/headless
- **GitHub Actions**: https://code.claude.com/docs/en/github-actions and https://github.com/anthropics/claude-code-action
- **Checkpoints and `/rewind`**: https://code.claude.com/docs/en/checkpointing
- **Scheduled tasks and `/loop`**: https://code.claude.com/docs/en/scheduled-tasks
- **`/ship` and `/steward`**: https://code.claude.com/docs/en/ship-command
- **Cloud scheduled tasks (formerly routines)**: https://code.claude.com/docs/en/routines
- **Desktop scheduled tasks**: https://code.claude.com/docs/en/desktop-scheduled-tasks
- **Remote Control**: https://code.claude.com/docs/en/remote-control
- **Claude Code on the web (cloud sessions)**: https://code.claude.com/docs/en/claude-code-on-the-web
- **Agent view**: https://code.claude.com/docs/en/agent-view
- **Desktop app**: https://code.claude.com/docs/en/desktop
- **Agent SDK with the Claude plan**: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan

**Harnesses compared (chapter 16):**

- **Claude Code, AGENTS.md on the Memory page**: https://code.claude.com/docs/en/memory#agents-md
- **Claude Code, third-party provider integrations**: https://code.claude.com/docs/en/third-party-integrations
- **Claude Code, LLM gateway**: https://code.claude.com/docs/en/llm-gateway
- **Claude Code, Code Mode**: https://code.claude.com/docs/en/code-mode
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
- **OpenCode, agents, permissions, tools, rules, skills, plugins, providers**: https://opencode.ai/docs/agents, https://opencode.ai/docs/permissions, https://opencode.ai/docs/tools, https://opencode.ai/docs/instructions, https://opencode.ai/docs/skills, https://opencode.ai/docs/plugins, https://opencode.ai/docs/providers
- **OpenCode, Console and Go**: https://opencode.ai/docs/console and https://opencode.ai/docs/console/go
- **OpenCode, Claude Agent**: https://opencode.ai/docs/claude-agent
- **OpenCode, moving from version 1**: https://opencode.ai/docs/migrate-v1

**The rest of the landscape (section 16.6; DeepSeek Harness and Harness²: see 1.6):**

- **Google, transition from Gemini CLI to Antigravity CLI**: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- **Gemini CLI, repository**: https://github.com/google-gemini/gemini-cli
- **GitHub Copilot, documentation**: https://docs.github.com/en/copilot
- **GitHub Copilot CLI, general availability (February 2026)**: https://blog.github.com/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- **Cursor joins SpaceX**: https://cursor.com/blog/joining-spacex
- **Cursor becomes Grok Build**: https://grok.com/news/cursor-is-now-grok-build
- **Grok Build CLI, what's new**: https://docs.grok.com/build/whats-new
- **Grok Build, repository of the old CLI**: https://github.com/xai-org/grok-build
- **Devin Desktop**: https://docs.devin.ai/desktop/getting-started
- **Kiro CLI**: https://kiro.dev/blog/introducing-kiro-cli/, https://kiro.dev/changelog/cli and https://kiro.dev/pricing
- **Amp becomes an independent company**: https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- **Amp, documentation**: https://ampcode.com/docs
- **Cline SDK**: https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime
- **Replit acquires Cline (December 16, 2026)**: https://replit.com/news/replit-acquires-cline
- **Anaconda acquires Kilo Code**: https://www.anaconda.com/blog/anaconda-acquires-kilo-code
- **goose in the Agentic AI Foundation**: https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- **Pi, website and repository**: https://pi.dev and https://github.com/earendil-works/pi
- **Crush, repository and releases**: https://github.com/charmbracelet/crush and https://github.com/charmbracelet/crush/releases
- **Qwen Code, repository**: https://github.com/QwenLM/qwen-code
- **Mistral Vibe CLI and Devstral 2**: https://mistral.ai/news/devstral-2-vibe-cli/
- **Warp goes open source (April 2026)**: https://www.warp.dev/newsroom/2026/4/28/warp-open-sources-its-agentic-development-environment
- **Aider, releases**: https://github.com/Aider-AI/aider/releases
- **Roo Code, archived repository**: https://github.com/RooCodeInc/Roo-Code

---

> ← [Appendix A — Glossary](appendix-a-glossary.md) | [Index](README.md) | [Appendix C — Release notes](appendix-c-release-notes.md) →
