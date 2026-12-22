# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Allegato A — Glossario](allegato-a-glossario.md) | [Indice](README.md) | [Allegato C — Note di rilascio](allegato-c-note-di-rilascio.md) →

---

## Allegato B — Fonti

Le fonti da cui vengono i fatti del libro, utili anche per controllare che cosa è cambiato. Gli indirizzi sono stati ricontrollati il 22 dicembre 2026.

**Documentazione ufficiale Anthropic:**

- **Panoramica Claude Code**: https://code.claude.com/docs/en/overview
- **CLI reference**: https://code.claude.com/docs/en/cli-reference
- **Setup e installazione**: https://code.claude.com/docs/en/setup
- **Interactive mode e scorciatoie**: https://code.claude.com/docs/en/interactive-mode
- **Cheatsheet ufficiale**: https://support.claude.com/en/articles/14553413-claude-code-cheatsheet
- **Repository GitHub**: https://github.com/anthropics/claude-code
- **Changelog**: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- **Pacchetto npm**: https://www.npmjs.com/package/@anthropic-ai/claude-code

**La storia di Claude Code (sezione 1.1):**

- **Claude 3.7 Sonnet e Claude Code (24 febbraio 2025)**: https://www.anthropic.com/news/claude-3-7-sonnet
- **Claude 4 e general availability di Claude Code (22 maggio 2025)**: https://www.anthropic.com/news/claude-4
- **Plugin per Claude Code (9 ottobre 2025)**: https://claude.com/resources/articles/claude-code-plugins

**AI app builder (sezione 1.2):**

- **Lovable, FAQ e GitHub**: https://docs.lovable.dev/introduction/faq e https://docs.lovable.dev/integrations/github
- **Bolt, tecnologie e GitHub**: https://support.bolt.new/reference/supported-technologies e https://support.bolt.new/integrations/git
- **v0, FAQ**: https://v0.app/docs/faqs
- **Base44, GitHub e strumenti per sviluppatori**: https://docs.base44.com/developers/app-code/local-development/github e https://docs.base44.com/documentation/building-your-app/developer-tools
- **Emergent, FAQ ed esportazione**: https://help.emergent.sh/faqs e https://help.emergent.sh/export-your-app
- **Google AI Studio, Build**: https://aistudio.google.com/docs/aistudio-build-mode
- **Replit, agente e importazione**: https://docs.replit.com/features/agent/general-agent e https://docs.replit.com/build/import-from-providers
- **Figma Make, codice React, GitHub e backend**: https://www.figma.com/solutions/ai-react-generator/, https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub e https://help.figma.com/hc/en-us/articles/32640822050199-Add-a-backend-to-a-functional-prototype-or-web-app
- **Anything, chiusura del servizio**: https://www.anything.com/docs/closure

**Annunci ufficiali dei modelli (sezione 1.5 e Allegato D):**

- **Claude Opus 4.5 (24 novembre 2025)**: https://www.anthropic.com/news/claude-opus-4-5
- **Claude Opus 4.6 (5 febbraio 2026)**: https://www.anthropic.com/news/claude-opus-4-6
- **Claude Sonnet 4.6 (17 febbraio 2026)**: https://www.anthropic.com/news/claude-sonnet-4-6
- **Project Glasswing e Claude Mythos Preview (7 aprile 2026)**: https://www.anthropic.com/glasswing
- **Claude Opus 4.7 (16 aprile 2026)**: https://www.anthropic.com/news/claude-opus-4-7
- **Claude Opus 4.8 (28 maggio 2026)**: https://www.anthropic.com/news/claude-opus-4-8
- **Claude Fable 5 e Mythos 5 (9 giugno 2026)**: https://www.anthropic.com/news/claude-fable-5-mythos-5
- **Claude Sonnet 5 (30 giugno 2026)**: https://www.anthropic.com/news/claude-sonnet-5
- **Claude Opus 5 (24 luglio 2026)**: https://www.anthropic.com/news/claude-opus-5
- **Claude Fable 5.1 e Mythos 5.1 (1° settembre 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-1
- **Claude Opus 5.5 (22 settembre 2026)**: https://www.anthropic.com/claude-opus-5-5
- **Claude Sonnet 5.5 (28 settembre 2026)**: https://www.anthropic.com/claude-sonnet-5-5
- **Claude Haiku 5.5 (7 ottobre 2026)**: https://www.anthropic.com/claude-haiku-5-5
- **Claude Fable 5.2 e Mythos 5.2 (9 novembre 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-2
- **Claude Opus 5.6 e Sonnet 5.6 (21 dicembre 2026)**: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- **Panoramica modelli (docs)**: https://platform.claude.com/docs/en/models/overview
- **Prezzi dei modelli (docs)**: https://platform.claude.com/docs/en/about-claude/pricing
- **Ciclo di vita e ritiro dei modelli (docs)**: https://platform.claude.com/docs/en/about-claude/model-deprecations
- **Configurazione dei modelli in Claude Code (alias, effort, `[1m]`)**: https://code.claude.com/docs/en/model-config

**Harness: concetti e funzionamento (sezione 1.6):**

- **How Claude Code works (agentic harness, ciclo agentico)**: https://code.claude.com/docs/en/how-claude-code-works
- **Tools reference**: https://code.claude.com/docs/en/tools-reference
- **Sandboxing del tool Bash**: https://code.claude.com/docs/en/sandboxing
- **Permission modes**: https://code.claude.com/docs/en/permission-modes
- **Agent SDK, panoramica**: https://code.claude.com/docs/en/agent-sdk/overview
- **Tool use con Claude (API)**: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Anthropic Engineering, Writing effective tools for AI agents (settembre 2025)**: https://www.anthropic.com/research/writing-tools-for-agents
- **Anthropic Engineering, Building Effective AI Agents (dicembre 2024)**: https://www.anthropic.com/research/building-effective-agents
- **DeepSeek Harness, repository e nota di sicurezza**: https://github.com/deepseek-ai/deepseek-harness
- **Harness², Google Research**: https://github.com/google-research/harness2
- **Hernesto, repository**: https://github.com/mavidasnc/hernesto
- **Maurizio Pelizzone, Harness AI: che cos'è e perché lo stesso modello rende diverso**: https://maurizio.mavida.com/2026/10/06/harness-agenti-ai/

**Dal prompt engineering al graph engineering (sezione 1.7):**

- **Tobi Lütke, "context engineering" (giugno 2025)**: https://x.com/tobi/status/1935533422589399127
- **Andrej Karpathy, "context engineering" (25 giugno 2025)**: https://x.com/karpathy/status/1937902205765607626
- **Mitchell Hashimoto, My AI Adoption Journey (5 febbraio 2026)**: https://mitchellh.com/writing/my-ai-adoption-journey
- **OpenAI, Harness engineering (febbraio 2026)**: https://openai.com/index/harness-engineering/
- **Andrej Karpathy, "agentic engineering" (febbraio 2026)**: https://x.com/karpathy/status/2019137879310836075
- **Addy Osmani, Loop Engineering (7 giugno 2026)**: https://addyosmani.com/blog/loop-engineering/
- **Peter Steinberger, post sui grafi di agenti (18 luglio 2026)**: https://x.com/steipete/status/2078277297791189132
- **LangChain, 3 years of graph engineering with LangGraph (22 luglio 2026)**: https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph

**Installazione, primo progetto, comandi e Plan Mode (capitoli 2-5):**

- **Autenticazione**: https://code.claude.com/docs/en/authentication
- **Problemi di installazione e di login**: https://code.claude.com/docs/en/troubleshoot-install
- **Crediti API mensili per i piani Max, Ultra e Team**: https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
- **Quickstart**: https://code.claude.com/docs/en/quickstart
- **Best practice per Claude Code**: https://code.claude.com/docs/en/best-practices
- **Slash command (reference)**: https://code.claude.com/docs/en/commands
- **Review locale con `/code-review`**: https://code.claude.com/docs/en/code-review-local
- **Regole di review con `REVIEW.md`**: https://code.claude.com/docs/en/code-review-customize
- **`/security-review` senza `origin/HEAD`**: https://code.claude.com/docs/en/errors#security-review-fails-without-origin-head
- **Fast mode**: https://code.claude.com/docs/en/fast-mode
- **Revisione e approvazione del piano**: https://code.claude.com/docs/en/permission-modes#review-and-approve-a-plan
- **Piano nella barra laterale**: https://code.claude.com/docs/en/permission-modes#plan-in-a-sidebar
- **Messaggi in coda mentre Claude lavora**: https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works
- **Livello di effort**: https://code.claude.com/docs/en/model-config#adjust-effort-level

**Guide ufficiali al prompting (capitolo 6):**

- **Prompting best practices (tutti i modelli attuali)**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Prompting Claude Opus 5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- **Prompting Claude Opus 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- **Prompting Claude Opus 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- **Prompting Claude Sonnet 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
- **Prompting Claude Sonnet 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- **Prompting Claude Fable 5.2**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- **Anthropic Engineering, Effective context engineering for AI agents (settembre 2025)**: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

**Risorse di prompt engineering e context engineering (capitolo 6):**

- **Prompting Guide**: https://www.promptingguide.ai/
- **Chroma, Context Rot: How Increasing Input Tokens Impacts LLM Performance**: https://www.trychroma.com/research/context-rot

**Memoria e contesto (capitoli 7 e 8):**

- **Memoria e `CLAUDE.md`**: https://code.claude.com/docs/en/memory
- **Uso dei dati**: https://code.claude.com/docs/en/data-usage
- **Costi e consumo dei token**: https://code.claude.com/docs/en/costs
- **Prompt caching in Claude Code**: https://code.claude.com/docs/en/prompt-caching
- **Explore the context window**: https://code.claude.com/docs/en/context-window
- **Finestra di contesto e compattazione automatica**: https://code.claude.com/docs/en/model-config#context-window-and-auto-compaction
- **Variabili d'ambiente**: https://code.claude.com/docs/en/env-vars
- **Finestra di contesto dei modelli (API)**: https://platform.claude.com/docs/en/build-with-claude/context-windows
- **Status line**: https://code.claude.com/docs/en/statusline

**Risorse della community sulla memoria (capitolo 7):**

- **claude-mem (Alex Newman / @thedotmack)**: https://github.com/thedotmack/claude-mem
- **Andrej Karpathy, thread sugli agenti di coding (26 gennaio 2026)**: https://x.com/karpathy/status/2015883857489522876
- **Andrej Karpathy, "docs for LLMs" (marzo 2025)**: https://x.com/karpathy/status/1899876370492383450
- **Forrest Chang, andrej-karpathy-skills (CLAUDE.md)**: https://github.com/multica-ai/andrej-karpathy-skills

**Sicurezza, permessi e managed settings (capitolo 9):**

- **Permessi**: https://code.claude.com/docs/en/permissions
- **Configurare l'auto mode**: https://code.claude.com/docs/en/auto-mode-config
- **Sandbox: attivazione**: https://code.claude.com/docs/en/sandbox-setup
- **Sandbox: riferimento**: https://code.claude.com/docs/en/sandbox-reference
- **Sandbox: configurazione per le organizzazioni**: https://code.claude.com/docs/en/sandbox-admin-config
- **Sicurezza**: https://code.claude.com/docs/en/security
- **Managed settings**: https://code.claude.com/docs/en/managed-settings
- **Server-managed settings**: https://code.claude.com/docs/en/server-managed-settings
- **Settings reference**: https://code.claude.com/docs/en/settings-reference

**Skill (capitolo 10):**

- **Agent Skills, lo standard aperto**: https://agentskills.io
- **Skill in Claude Code**: https://code.claude.com/docs/en/skills
- **Skill dai server MCP**: https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
- **Skill del repository anthropics/skills**: https://github.com/anthropics/skills/tree/main/skills
- **skill-creator nel marketplace ufficiale**: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator

**Skill di terzi e catalogo (capitolo 10):**

- **Anthropic, Skills**: https://github.com/anthropics/skills
- **Superpowers (Jesse Vincent)**: https://github.com/obra/superpowers
- **WordPress, Agent Skills**: https://github.com/WordPress/agent-skills
- **Vercel Labs, Agent Skills**: https://github.com/vercel-labs/agent-skills
- **Trail of Bits, Skills**: https://github.com/trailofbits/skills
- **Caveman (Julius Brussee), repository e misure**: https://github.com/JuliusBrussee/caveman e https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md
- **JetBrains, prova di Caveman (luglio 2026)**: https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/
- **Matt Pocock, Skills (con `handoff`)**: https://github.com/mattpocock/skills
- **Maurizio Pelizzone, la skill `handoff` alla prova**: https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/
- **`npx skills` e catalogo**: https://github.com/vercel-labs/skills e https://www.skills.sh

**Fonti ufficiali MCP (Model Context Protocol, capitolo 11):**

- **Documentazione MCP**: https://modelcontextprotocol.io/
- **Specifica del protocollo (revisione corrente)**: https://modelcontextprotocol.io/specification/latest
- **Specifica 2026-07-28, changelog e trasporti**: https://modelcontextprotocol.io/specification/2026-07-28/changelog e https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- **Anthropic, annuncio MCP (novembre 2024)**: https://www.anthropic.com/news/model-context-protocol
- **SDK Python ufficiale**: https://github.com/modelcontextprotocol/python-sdk
- **SDK Python, pacchetto `mcp` su PyPI (release 2.0 del 28 luglio 2026, 2.4 del 18 dicembre 2026)**: https://pypi.org/project/mcp/
- **SDK TypeScript ufficiale**: https://github.com/modelcontextprotocol/typescript-sdk
- **Server MCP di riferimento (Anthropic)**: https://github.com/modelcontextprotocol/servers
- **Anthropic Directory (connettori)**: https://claude.ai/directory
- **Claude Code, MCP**: https://code.claude.com/docs/en/mcp
- **Linear, server MCP**: https://linear.app/docs/mcp

**Fonti ufficiali WordPress REST API (sezione 11.5):**

- **REST API Handbook**: https://developer.wordpress.org/rest-api/
- **Application Passwords**: https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
- **REST API: posts endpoint**: https://developer.wordpress.org/rest-api/reference/posts/

**Subagent (capitolo 12):**

- **Subagent in Claude Code**: https://code.claude.com/docs/en/sub-agents
- **Subagent nell'Agent SDK (profondità, concorrenza, spesa)**: https://code.claude.com/docs/en/agent-sdk/subagents
- **Memoria persistente dei subagent**: https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- **Agent Teams**: https://code.claude.com/docs/en/agent-teams

**Hook e plugin (capitoli 13 e 14):**

- **Hook (reference)**: https://code.claude.com/docs/en/hooks
- **Hook, guida pratica**: https://code.claude.com/docs/en/hooks-guide
- **Check Point Research, CVE-2025-59536**: https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/
- **Impostazioni (`settings.json`)**: https://code.claude.com/docs/en/settings
- **Manifest dei plugin**: https://code.claude.com/docs/en/plugins/manifest-reference
- **Installare i plugin**: https://code.claude.com/docs/en/plugins/install
- **Marketplace ufficiali Anthropic**: https://code.claude.com/docs/en/plugins/anthropic-marketplaces
- **Creare un marketplace**: https://code.claude.com/docs/en/plugins/create-marketplace
- **Sicurezza dei plugin**: https://code.claude.com/docs/en/plugins/security
- **Comandi `claude plugin`**: https://code.claude.com/docs/en/plugins/cli-reference

**Mod (sezione 14.8):**

- **Panoramica dei mod**: https://code.claude.com/docs/en/plugins/mods/overview
- **Creare un mod**: https://code.claude.com/docs/en/plugins/mods/create
- **Disegnare nell'interfaccia**: https://code.claude.com/docs/en/plugins/mods/interface
- **Riferimento dei mod**: https://code.claude.com/docs/en/plugins/mods/reference
- **Provare un mod**: https://code.claude.com/docs/en/plugins/mods/test
- **Mod di esempio Anthropic**: https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods
- **Maurizio Pelizzone, Mod di Claude Code: 2 esperimenti, codice gratuito (usage-band e info-panel)**: https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/

**Workflow avanzati, sessioni parallele e remote, CI (capitolo 15 e sezione 17.3):**

- **Workflow dinamici**: https://code.claude.com/docs/en/workflows
- **`/goal`**: https://code.claude.com/docs/en/goal
- **Modalità headless**: https://code.claude.com/docs/en/headless
- **GitHub Actions**: https://code.claude.com/docs/en/github-actions e https://github.com/anthropics/claude-code-action
- **Checkpoint e `/rewind`**: https://code.claude.com/docs/en/checkpointing
- **Task programmati e `/loop`**: https://code.claude.com/docs/en/scheduled-tasks
- **`/ship` e `/steward`**: https://code.claude.com/docs/en/ship-command
- **Cloud scheduled task (ex routine)**: https://code.claude.com/docs/en/routines
- **Task programmati del Desktop**: https://code.claude.com/docs/en/desktop-scheduled-tasks
- **Remote Control**: https://code.claude.com/docs/en/remote-control
- **Claude Code on the web (sessioni cloud)**: https://code.claude.com/docs/en/claude-code-on-the-web
- **Agent view**: https://code.claude.com/docs/en/agent-view
- **App Desktop**: https://code.claude.com/docs/en/desktop
- **Agent SDK con il piano Claude**: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan

**Harness a confronto (capitolo 16):**

- **Claude Code, AGENTS.md nella pagina Memory**: https://code.claude.com/docs/en/memory#agents-md
- **Claude Code, integrazioni con provider terzi**: https://code.claude.com/docs/en/third-party-integrations
- **Claude Code, LLM gateway**: https://code.claude.com/docs/en/llm-gateway
- **Claude Code, Code Mode**: https://code.claude.com/docs/en/code-mode
- **Claude Code, licenza**: https://github.com/anthropics/claude-code/blob/main/LICENSE.md
- **Claude, piani e prezzi**: https://claude.com/pricing
- **OpenAI Codex, repository**: https://github.com/openai/codex
- **OpenAI Codex, documentazione CLI** (gli indirizzi developers.openai.com/codex reindirizzano qui): https://learn.chatgpt.com/docs/codex/cli
- **OpenAI Codex, modelli e prezzi**: https://learn.chatgpt.com/docs/models e https://learn.chatgpt.com/docs/pricing
- **OpenAI Codex, sandbox e approvazioni**: https://learn.chatgpt.com/docs/sandboxing e https://learn.chatgpt.com/docs/agent-approvals-security
- **OpenAI Codex, AGENTS.md, subagent, skill, hook, MCP**: https://learn.chatgpt.com/docs/agent-configuration/agents-md, https://learn.chatgpt.com/docs/agent-configuration/subagents, https://learn.chatgpt.com/docs/skills-and-plugins, https://learn.chatgpt.com/docs/hooks, https://learn.chatgpt.com/docs/extend/mcp
- **OpenAI Codex, Codex Cloud**: https://learn.chatgpt.com/docs/cloud
- **OpenCode, documentazione**: https://opencode.ai/docs
- **OpenCode, repository**: https://github.com/anomalyco/opencode
- **OpenCode, agenti, permessi, tool, regole, skill, plugin, provider**: https://opencode.ai/docs/agents, https://opencode.ai/docs/permissions, https://opencode.ai/docs/tools, https://opencode.ai/docs/instructions, https://opencode.ai/docs/skills, https://opencode.ai/docs/plugins, https://opencode.ai/docs/providers
- **OpenCode, Console e Go**: https://opencode.ai/docs/console e https://opencode.ai/docs/console/go
- **OpenCode, Claude Agent**: https://opencode.ai/docs/claude-agent
- **OpenCode, passaggio dalla versione 1**: https://opencode.ai/docs/migrate-v1

**Il resto del panorama (sezione 16.6):**

- **Google, transizione da Gemini CLI ad Antigravity CLI**: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- **Gemini CLI, repository**: https://github.com/google-gemini/gemini-cli
- **GitHub Copilot, documentazione**: https://docs.github.com/en/copilot
- **GitHub Copilot CLI, disponibilità generale (febbraio 2026)**: https://blog.github.com/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- **Cursor entra in SpaceX**: https://cursor.com/blog/joining-spacex
- **Cursor diventa Grok Build**: https://grok.com/news/cursor-is-now-grok-build
- **Grok Build CLI, novità**: https://docs.grok.com/build/whats-new
- **Grok Build, repository della vecchia CLI**: https://github.com/xai-org/grok-build
- **Devin Desktop**: https://docs.devin.ai/desktop/getting-started
- **Kiro CLI**: https://kiro.dev/blog/introducing-kiro-cli/, https://kiro.dev/changelog/cli e https://kiro.dev/pricing
- **Amp diventa società indipendente**: https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- **Amp, documentazione**: https://ampcode.com/docs
- **Cline SDK**: https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime
- **Replit acquisisce Cline (16 dicembre 2026)**: https://replit.com/news/replit-acquires-cline
- **Anaconda acquisisce Kilo Code**: https://www.anaconda.com/blog/anaconda-acquires-kilo-code
- **goose nell'Agentic AI Foundation**: https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- **Pi, sito e repository**: https://pi.dev e https://github.com/earendil-works/pi
- **Crush, repository e release**: https://github.com/charmbracelet/crush e https://github.com/charmbracelet/crush/releases
- **Qwen Code, repository**: https://github.com/QwenLM/qwen-code
- **Mistral Vibe CLI e Devstral 2**: https://mistral.ai/news/devstral-2-vibe-cli/
- **Warp diventa open source (aprile 2026)**: https://www.warp.dev/newsroom/2026/4/28/warp-open-sources-its-agentic-development-environment
- **Aider, release**: https://github.com/Aider-AI/aider/releases
- **Roo Code, repository archiviato**: https://github.com/RooCodeInc/Roo-Code
- **DeepSeek Harness e Harness²**: vedi le fonti della sezione 1.6

---

> ← [Allegato A — Glossario](allegato-a-glossario.md) | [Indice](README.md) | [Allegato C — Note di rilascio](allegato-c-note-di-rilascio.md) →
