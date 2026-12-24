# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Annexe A — Glossaire](annexe-a-glossaire.md) | [Sommaire](README.md) | [Annexe C — Notes de version](annexe-c-notes-de-version.md) →

---

## Annexe B — Sources

Les sources des faits cités dans le livre, utiles aussi pour contrôler ce qui a changé. Les adresses ont été revérifiées le 22 décembre 2026.

**Documentation officielle Anthropic :**

- **Vue d'ensemble de Claude Code** : https://code.claude.com/docs/en/overview
- **Référence CLI** : https://code.claude.com/docs/en/cli-reference
- **Setup et installation** : https://code.claude.com/docs/en/setup
- **Mode interactif et raccourcis** : https://code.claude.com/docs/en/interactive-mode
- **Cheatsheet officielle** : https://support.claude.com/en/articles/14553413-claude-code-cheatsheet
- **Dépôt GitHub** : https://github.com/anthropics/claude-code
- **Changelog** : https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- **Paquet npm** : https://www.npmjs.com/package/@anthropic-ai/claude-code

**L'histoire de Claude Code (section 1.1) :**

- **Claude 3.7 Sonnet et Claude Code (24 février 2025)** : https://www.anthropic.com/news/claude-3-7-sonnet
- **Claude 4 et general availability de Claude Code (22 mai 2025)** : https://www.anthropic.com/news/claude-4
- **Plugins pour Claude Code (9 octobre 2025)** : https://claude.com/resources/articles/claude-code-plugins

**AI app builders (section 1.2) :**

- **Lovable, FAQ et GitHub** : https://docs.lovable.dev/introduction/faq et https://docs.lovable.dev/integrations/github
- **Bolt, technologies et GitHub** : https://support.bolt.new/reference/supported-technologies et https://support.bolt.new/integrations/git
- **v0, FAQ** : https://v0.app/docs/faqs
- **Base44, GitHub et outils pour développeurs** : https://docs.base44.com/developers/app-code/local-development/github et https://docs.base44.com/documentation/building-your-app/developer-tools
- **Emergent, FAQ et exportation** : https://help.emergent.sh/faqs et https://help.emergent.sh/export-your-app
- **Google AI Studio, Build** : https://aistudio.google.com/docs/aistudio-build-mode
- **Replit, agent et importation** : https://docs.replit.com/features/agent/general-agent et https://docs.replit.com/build/import-from-providers
- **Figma Make, code React, GitHub et backend** : https://www.figma.com/solutions/ai-react-generator/, https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub et https://help.figma.com/hc/en-us/articles/32640822050199-Add-a-backend-to-a-functional-prototype-or-web-app
- **Anything, fermeture du service** : https://www.anything.com/docs/closure

**Annonces officielles des modèles (section 1.5 et Annexe D) :**

- **Claude Opus 4.5 (24 novembre 2025)** : https://www.anthropic.com/news/claude-opus-4-5
- **Claude Opus 4.6 (5 février 2026)** : https://www.anthropic.com/news/claude-opus-4-6
- **Claude Sonnet 4.6 (17 février 2026)** : https://www.anthropic.com/news/claude-sonnet-4-6
- **Project Glasswing et Claude Mythos Preview (7 avril 2026)** : https://www.anthropic.com/glasswing
- **Claude Opus 4.7 (16 avril 2026)** : https://www.anthropic.com/news/claude-opus-4-7
- **Claude Opus 4.8 (28 mai 2026)** : https://www.anthropic.com/news/claude-opus-4-8
- **Claude Fable 5 et Mythos 5 (9 juin 2026)** : https://www.anthropic.com/news/claude-fable-5-mythos-5
- **Claude Sonnet 5 (30 juin 2026)** : https://www.anthropic.com/news/claude-sonnet-5
- **Claude Opus 5 (24 juillet 2026)** : https://www.anthropic.com/news/claude-opus-5
- **Claude Fable 5.1 et Mythos 5.1 (1er septembre 2026)** : https://www.anthropic.com/claude-fable-and-mythos-5-1
- **Claude Opus 5.5 (22 septembre 2026)** : https://www.anthropic.com/claude-opus-5-5
- **Claude Sonnet 5.5 (28 septembre 2026)** : https://www.anthropic.com/claude-sonnet-5-5
- **Claude Haiku 5.5 (7 octobre 2026)** : https://www.anthropic.com/claude-haiku-5-5
- **Claude Fable 5.2 et Mythos 5.2 (9 novembre 2026)** : https://www.anthropic.com/claude-fable-and-mythos-5-2
- **Claude Opus 5.6 et Sonnet 5.6 (21 décembre 2026)** : https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- **Vue d'ensemble des modèles (docs)** : https://platform.claude.com/docs/en/models/overview
- **Tarifs des modèles (docs)** : https://platform.claude.com/docs/en/about-claude/pricing
- **Cycle de vie et retrait des modèles (docs)** : https://platform.claude.com/docs/en/about-claude/model-deprecations
- **Configuration des modèles dans Claude Code (alias, effort, `[1m]`)** : https://code.claude.com/docs/en/model-config

**Harness : concepts et fonctionnement (section 1.6) :**

- **How Claude Code works (agentic harness, boucle agentique)** : https://code.claude.com/docs/en/how-claude-code-works
- **Tools reference** : https://code.claude.com/docs/en/tools-reference
- **Sandboxing de l'outil Bash** : https://code.claude.com/docs/en/sandboxing
- **Permission modes** : https://code.claude.com/docs/en/permission-modes
- **Agent SDK, vue d'ensemble** : https://code.claude.com/docs/en/agent-sdk/overview
- **Tool use avec Claude (API)** : https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Anthropic Engineering, Writing effective tools for AI agents (septembre 2025)** : https://www.anthropic.com/research/writing-tools-for-agents
- **Anthropic Engineering, Building Effective AI Agents (décembre 2024)** : https://www.anthropic.com/research/building-effective-agents
- **DeepSeek Harness, dépôt et note de sécurité** : https://github.com/deepseek-ai/deepseek-harness
- **Harness², Google Research** : https://github.com/google-research/harness2
- **Hernesto, dépôt** : https://github.com/mavidasnc/hernesto
- **Maurizio Pelizzone, Harness AI: che cos'è e perché lo stesso modello rende diverso (en italien)** : https://maurizio.mavida.com/2026/10/06/harness-agenti-ai/

**Du prompt engineering au graph engineering (section 1.7) :**

- **Tobi Lütke, « context engineering » (juin 2025)** : https://x.com/tobi/status/1935533422589399127
- **Andrej Karpathy, « context engineering » (25 juin 2025)** : https://x.com/karpathy/status/1937902205765607626
- **Mitchell Hashimoto, My AI Adoption Journey (5 février 2026)** : https://mitchellh.com/writing/my-ai-adoption-journey
- **OpenAI, Harness engineering (février 2026)** : https://openai.com/index/harness-engineering/
- **Andrej Karpathy, « agentic engineering » (février 2026)** : https://x.com/karpathy/status/2019137879310836075
- **Addy Osmani, Loop Engineering (7 juin 2026)** : https://addyosmani.com/blog/loop-engineering/
- **Peter Steinberger, post sur les graphes d'agents (18 juillet 2026)** : https://x.com/steipete/status/2078277297791189132
- **LangChain, 3 years of graph engineering with LangGraph (22 juillet 2026)** : https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph

**Installation, premier projet, commandes et Plan Mode (chapitres 2-5) :**

- **Authentification** : https://code.claude.com/docs/en/authentication
- **Problèmes d'installation et de connexion** : https://code.claude.com/docs/en/troubleshoot-install
- **Crédits API mensuels pour les forfaits Max, Ultra et Team** : https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
- **Quickstart** : https://code.claude.com/docs/en/quickstart
- **Bonnes pratiques pour Claude Code** : https://code.claude.com/docs/en/best-practices
- **Commandes slash (référence)** : https://code.claude.com/docs/en/commands
- **Review locale avec `/code-review`** : https://code.claude.com/docs/en/code-review-local
- **Règles de review avec `REVIEW.md`** : https://code.claude.com/docs/en/code-review-customize
- **`/security-review` sans `origin/HEAD`** : https://code.claude.com/docs/en/errors#security-review-fails-without-origin-head
- **Fast mode** : https://code.claude.com/docs/en/fast-mode
- **Relecture et approbation du plan** : https://code.claude.com/docs/en/permission-modes#review-and-approve-a-plan
- **Le plan dans la barre latérale** : https://code.claude.com/docs/en/permission-modes#plan-in-a-sidebar
- **Messages en file d'attente pendant que Claude travaille** : https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works
- **Niveau d'effort** : https://code.claude.com/docs/en/model-config#adjust-effort-level

**Guides officiels de prompting (chapitre 6) :**

- **Prompting best practices (tous les modèles actuels)** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Prompting Claude Opus 5** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- **Prompting Claude Opus 5.5** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- **Prompting Claude Opus 5.6** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- **Prompting Claude Sonnet 5.5** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
- **Prompting Claude Sonnet 5.6** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- **Prompting Claude Fable 5.2** : https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- **Anthropic Engineering, Effective context engineering for AI agents (septembre 2025)** : https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

**Ressources de prompt engineering et de context engineering (chapitre 6) :**

- **Prompting Guide** : https://www.promptingguide.ai/
- **Chroma, Context Rot: How Increasing Input Tokens Impacts LLM Performance** : https://www.trychroma.com/research/context-rot

**Mémoire et contexte (chapitres 7 et 8) :**

- **Mémoire et `CLAUDE.md`** : https://code.claude.com/docs/en/memory
- **Utilisation des données** : https://code.claude.com/docs/en/data-usage
- **Coûts et consommation de tokens** : https://code.claude.com/docs/en/costs
- **Prompt caching dans Claude Code** : https://code.claude.com/docs/en/prompt-caching
- **Explore the context window** : https://code.claude.com/docs/en/context-window
- **Fenêtre de contexte et compaction automatique** : https://code.claude.com/docs/en/model-config#context-window-and-auto-compaction
- **Variables d'environnement** : https://code.claude.com/docs/en/env-vars
- **Fenêtre de contexte des modèles (API)** : https://platform.claude.com/docs/en/build-with-claude/context-windows
- **Status line** : https://code.claude.com/docs/en/statusline

**Ressources de la communauté sur la mémoire (chapitre 7) :**

- **claude-mem (Alex Newman / @thedotmack)** : https://github.com/thedotmack/claude-mem
- **Andrej Karpathy, fil sur les agents de code (26 janvier 2026)** : https://x.com/karpathy/status/2015883857489522876
- **Andrej Karpathy, « docs for LLMs » (mars 2025)** : https://x.com/karpathy/status/1899876370492383450
- **Forrest Chang, andrej-karpathy-skills (CLAUDE.md)** : https://github.com/multica-ai/andrej-karpathy-skills

**Sécurité, permissions et managed settings (chapitre 9) :**

- **Permissions** : https://code.claude.com/docs/en/permissions
- **Configurer l'auto mode** : https://code.claude.com/docs/en/auto-mode-config
- **Sandbox : activation** : https://code.claude.com/docs/en/sandbox-setup
- **Sandbox : référence** : https://code.claude.com/docs/en/sandbox-reference
- **Sandbox : configuration pour les organisations** : https://code.claude.com/docs/en/sandbox-admin-config
- **Sécurité** : https://code.claude.com/docs/en/security
- **Managed settings** : https://code.claude.com/docs/en/managed-settings
- **Server-managed settings** : https://code.claude.com/docs/en/server-managed-settings
- **Settings reference** : https://code.claude.com/docs/en/settings-reference

**Skills (chapitre 10) :**

- **Agent Skills, le standard ouvert** : https://agentskills.io
- **Les skills dans Claude Code** : https://code.claude.com/docs/en/skills
- **Les skills fournies par les serveurs MCP** : https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
- **Les skills du dépôt anthropics/skills** : https://github.com/anthropics/skills/tree/main/skills
- **skill-creator dans le marketplace officiel** : https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator

**Skills tierces et catalogue (chapitre 10) :**

- **Anthropic, Skills** : https://github.com/anthropics/skills
- **Superpowers (Jesse Vincent)** : https://github.com/obra/superpowers
- **WordPress, Agent Skills** : https://github.com/WordPress/agent-skills
- **Vercel Labs, Agent Skills** : https://github.com/vercel-labs/agent-skills
- **Trail of Bits, Skills** : https://github.com/trailofbits/skills
- **Caveman (Julius Brussee), dépôt et mesures** : https://github.com/JuliusBrussee/caveman et https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md
- **JetBrains, test de Caveman (juillet 2026)** : https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/
- **Matt Pocock, Skills (avec `handoff`)** : https://github.com/mattpocock/skills
- **Maurizio Pelizzone, la skill `handoff` à l'épreuve (en italien)** : https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/
- **`npx skills` et catalogue** : https://github.com/vercel-labs/skills et https://www.skills.sh

**Sources officielles MCP (Model Context Protocol, chapitre 11) :**

- **Documentation MCP** : https://modelcontextprotocol.io/
- **Spécification du protocole (révision courante)** : https://modelcontextprotocol.io/specification/latest
- **Spécification 2026-07-28, changelog et transports** : https://modelcontextprotocol.io/specification/2026-07-28/changelog et https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- **Anthropic, annonce de MCP (novembre 2024)** : https://www.anthropic.com/news/model-context-protocol
- **SDK Python officiel** : https://github.com/modelcontextprotocol/python-sdk
- **SDK Python, paquet `mcp` sur PyPI (release 2.0 du 28 juillet 2026, 2.4 du 18 décembre 2026)** : https://pypi.org/project/mcp/
- **SDK TypeScript officiel** : https://github.com/modelcontextprotocol/typescript-sdk
- **Serveurs MCP de référence (Anthropic)** : https://github.com/modelcontextprotocol/servers
- **Anthropic Directory (connecteurs)** : https://claude.ai/directory
- **Claude Code, MCP** : https://code.claude.com/docs/en/mcp
- **Linear, serveur MCP** : https://linear.app/docs/mcp

**Sources officielles WordPress REST API (section 11.5) :**

- **REST API Handbook** : https://developer.wordpress.org/rest-api/
- **Application Passwords** : https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
- **REST API : endpoint posts** : https://developer.wordpress.org/rest-api/reference/posts/

**Subagents (chapitre 12) :**

- **Les subagents dans Claude Code** : https://code.claude.com/docs/en/sub-agents
- **Les subagents dans l'Agent SDK (profondeur, concurrence, dépense)** : https://code.claude.com/docs/en/agent-sdk/subagents
- **Mémoire persistante des subagents** : https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- **Agent Teams** : https://code.claude.com/docs/en/agent-teams

**Hooks et plugins (chapitres 13 et 14) :**

- **Hooks (référence)** : https://code.claude.com/docs/en/hooks
- **Hooks, guide pratique** : https://code.claude.com/docs/en/hooks-guide
- **Check Point Research, CVE-2025-59536** : https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/
- **Paramètres (`settings.json`)** : https://code.claude.com/docs/en/settings
- **Manifest des plugins** : https://code.claude.com/docs/en/plugins/manifest-reference
- **Installer les plugins** : https://code.claude.com/docs/en/plugins/install
- **Marketplaces officiels Anthropic** : https://code.claude.com/docs/en/plugins/anthropic-marketplaces
- **Créer un marketplace** : https://code.claude.com/docs/en/plugins/create-marketplace
- **Sécurité des plugins** : https://code.claude.com/docs/en/plugins/security
- **Commandes `claude plugin`** : https://code.claude.com/docs/en/plugins/cli-reference

**Mods (section 14.8) :**

- **Vue d'ensemble des mods** : https://code.claude.com/docs/en/plugins/mods/overview
- **Créer un mod** : https://code.claude.com/docs/en/plugins/mods/create
- **Dessiner dans l'interface** : https://code.claude.com/docs/en/plugins/mods/interface
- **Référence des mods** : https://code.claude.com/docs/en/plugins/mods/reference
- **Tester un mod** : https://code.claude.com/docs/en/plugins/mods/test
- **Mods d'exemple Anthropic** : https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods
- **Maurizio Pelizzone, Mod di Claude Code: 2 esperimenti, codice gratuito (usage-band e info-panel) (en italien)** : https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/

**Workflows avancés, sessions parallèles et distantes, CI (chapitre 15 et section 17.3) :**

- **Workflows dynamiques** : https://code.claude.com/docs/en/workflows
- **`/goal`** : https://code.claude.com/docs/en/goal
- **Mode headless** : https://code.claude.com/docs/en/headless
- **GitHub Actions** : https://code.claude.com/docs/en/github-actions et https://github.com/anthropics/claude-code-action
- **Checkpoints et `/rewind`** : https://code.claude.com/docs/en/checkpointing
- **Tâches planifiées et `/loop`** : https://code.claude.com/docs/en/scheduled-tasks
- **`/ship` et `/steward`** : https://code.claude.com/docs/en/ship-command
- **Cloud scheduled tasks (ex-routines)** : https://code.claude.com/docs/en/routines
- **Tâches planifiées du Desktop** : https://code.claude.com/docs/en/desktop-scheduled-tasks
- **Remote Control** : https://code.claude.com/docs/en/remote-control
- **Claude Code on the web (sessions cloud)** : https://code.claude.com/docs/en/claude-code-on-the-web
- **Agent view** : https://code.claude.com/docs/en/agent-view
- **App Desktop** : https://code.claude.com/docs/en/desktop
- **Agent SDK avec le forfait Claude** : https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan

**Harness comparés (chapitre 16) :**

- **Claude Code, AGENTS.md dans la page Memory** : https://code.claude.com/docs/en/memory#agents-md
- **Claude Code, intégrations avec des fournisseurs tiers** : https://code.claude.com/docs/en/third-party-integrations
- **Claude Code, LLM gateway** : https://code.claude.com/docs/en/llm-gateway
- **Claude Code, Code Mode** : https://code.claude.com/docs/en/code-mode
- **Claude Code, licence** : https://github.com/anthropics/claude-code/blob/main/LICENSE.md
- **Claude, forfaits et tarifs** : https://claude.com/pricing
- **OpenAI Codex, dépôt** : https://github.com/openai/codex
- **OpenAI Codex, documentation CLI** (les adresses developers.openai.com/codex redirigent ici) : https://learn.chatgpt.com/docs/codex/cli
- **OpenAI Codex, modèles et tarifs** : https://learn.chatgpt.com/docs/models et https://learn.chatgpt.com/docs/pricing
- **OpenAI Codex, sandbox et approbations** : https://learn.chatgpt.com/docs/sandboxing et https://learn.chatgpt.com/docs/agent-approvals-security
- **OpenAI Codex, AGENTS.md, subagents, skills, hooks, MCP** : https://learn.chatgpt.com/docs/agent-configuration/agents-md, https://learn.chatgpt.com/docs/agent-configuration/subagents, https://learn.chatgpt.com/docs/skills-and-plugins, https://learn.chatgpt.com/docs/hooks, https://learn.chatgpt.com/docs/extend/mcp
- **OpenAI Codex, Codex Cloud** : https://learn.chatgpt.com/docs/cloud
- **OpenCode, documentation** : https://opencode.ai/docs
- **OpenCode, dépôt** : https://github.com/anomalyco/opencode
- **OpenCode, agents, permissions, outils, règles, skills, plugins, fournisseurs** : https://opencode.ai/docs/agents, https://opencode.ai/docs/permissions, https://opencode.ai/docs/tools, https://opencode.ai/docs/instructions, https://opencode.ai/docs/skills, https://opencode.ai/docs/plugins, https://opencode.ai/docs/providers
- **OpenCode, Console et Go** : https://opencode.ai/docs/console et https://opencode.ai/docs/console/go
- **OpenCode, Claude Agent** : https://opencode.ai/docs/claude-agent
- **OpenCode, migration depuis la version 1** : https://opencode.ai/docs/migrate-v1

**Le reste du paysage (section 16.6 ; DeepSeek Harness et Harness² : voir 1.6) :**

- **Google, transition de Gemini CLI vers Antigravity CLI** : https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- **Gemini CLI, dépôt** : https://github.com/google-gemini/gemini-cli
- **GitHub Copilot, documentation** : https://docs.github.com/en/copilot
- **GitHub Copilot CLI, disponibilité générale (février 2026)** : https://blog.github.com/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- **Cursor rejoint SpaceX** : https://cursor.com/blog/joining-spacex
- **Cursor devient Grok Build** : https://grok.com/news/cursor-is-now-grok-build
- **Grok Build CLI, nouveautés** : https://docs.grok.com/build/whats-new
- **Grok Build, dépôt de l'ancienne CLI** : https://github.com/xai-org/grok-build
- **Devin Desktop** : https://docs.devin.ai/desktop/getting-started
- **Kiro CLI** : https://kiro.dev/blog/introducing-kiro-cli/, https://kiro.dev/changelog/cli et https://kiro.dev/pricing
- **Amp devient une société indépendante** : https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- **Amp, documentation** : https://ampcode.com/docs
- **Cline SDK** : https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime
- **Replit rachète Cline (16 décembre 2026)** : https://replit.com/news/replit-acquires-cline
- **Anaconda rachète Kilo Code** : https://www.anaconda.com/blog/anaconda-acquires-kilo-code
- **goose dans l'Agentic AI Foundation** : https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- **Pi, site et dépôt** : https://pi.dev et https://github.com/earendil-works/pi
- **Crush, dépôt et releases** : https://github.com/charmbracelet/crush et https://github.com/charmbracelet/crush/releases
- **Qwen Code, dépôt** : https://github.com/QwenLM/qwen-code
- **Mistral Vibe CLI et Devstral 2** : https://mistral.ai/news/devstral-2-vibe-cli/
- **Warp passe en open source (avril 2026)** : https://www.warp.dev/newsroom/2026/4/28/warp-open-sources-its-agentic-development-environment
- **Aider, releases** : https://github.com/Aider-AI/aider/releases
- **Roo Code, dépôt archivé** : https://github.com/RooCodeInc/Roo-Code

---

> ← [Annexe A — Glossaire](annexe-a-glossaire.md) | [Sommaire](README.md) | [Annexe C — Notes de version](annexe-c-notes-de-version.md) →
