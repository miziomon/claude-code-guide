# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Anexo A — Glosario](anexo-a-glosario.md) | [Índice](README.md) | [Anexo C — Notas de la versión](anexo-c-notas-de-version.md) →

---

## Anexo B — Fuentes

Las fuentes de las que proceden los hechos del libro, útiles también para comprobar qué ha cambiado. Las direcciones se volvieron a comprobar el 22 de diciembre de 2026.

**Documentación oficial de Anthropic:**

- **Visión general de Claude Code**: https://code.claude.com/docs/en/overview
- **CLI reference**: https://code.claude.com/docs/en/cli-reference
- **Configuración e instalación**: https://code.claude.com/docs/en/setup
- **Interactive mode y atajos de teclado**: https://code.claude.com/docs/en/interactive-mode
- **Cheatsheet oficial**: https://support.claude.com/en/articles/14553413-claude-code-cheatsheet
- **Repositorio GitHub**: https://github.com/anthropics/claude-code
- **Changelog**: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- **Paquete npm**: https://www.npmjs.com/package/@anthropic-ai/claude-code

**La historia de Claude Code (sección 1.1):**

- **Claude 3.7 Sonnet y Claude Code (24 de febrero de 2025)**: https://www.anthropic.com/news/claude-3-7-sonnet
- **Claude 4 y general availability de Claude Code (22 de mayo de 2025)**: https://www.anthropic.com/news/claude-4
- **Plugins para Claude Code (9 de octubre de 2025)**: https://claude.com/resources/articles/claude-code-plugins

**AI app builders (sección 1.2):**

- **Lovable, FAQ y GitHub**: https://docs.lovable.dev/introduction/faq y https://docs.lovable.dev/integrations/github
- **Bolt, tecnologías y GitHub**: https://support.bolt.new/reference/supported-technologies y https://support.bolt.new/integrations/git
- **v0, FAQ**: https://v0.app/docs/faqs
- **Base44, GitHub y herramientas para desarrolladores**: https://docs.base44.com/developers/app-code/local-development/github y https://docs.base44.com/documentation/building-your-app/developer-tools
- **Emergent, FAQ y exportación**: https://help.emergent.sh/faqs y https://help.emergent.sh/export-your-app
- **Google AI Studio, Build**: https://aistudio.google.com/docs/aistudio-build-mode
- **Replit, agente e importación**: https://docs.replit.com/features/agent/general-agent y https://docs.replit.com/build/import-from-providers
- **Figma Make, código React, GitHub y backend**: https://www.figma.com/solutions/ai-react-generator/, https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub y https://help.figma.com/hc/en-us/articles/32640822050199-Add-a-backend-to-a-functional-prototype-or-web-app
- **Anything, cierre del servicio**: https://www.anything.com/docs/closure

**Anuncios oficiales de los modelos (sección 1.5 y Anexo D):**

- **Claude Opus 4.5 (24 de noviembre de 2025)**: https://www.anthropic.com/news/claude-opus-4-5
- **Claude Opus 4.6 (5 de febrero de 2026)**: https://www.anthropic.com/news/claude-opus-4-6
- **Claude Sonnet 4.6 (17 de febrero de 2026)**: https://www.anthropic.com/news/claude-sonnet-4-6
- **Project Glasswing y Claude Mythos Preview (7 de abril de 2026)**: https://www.anthropic.com/glasswing
- **Claude Opus 4.7 (16 de abril de 2026)**: https://www.anthropic.com/news/claude-opus-4-7
- **Claude Opus 4.8 (28 de mayo de 2026)**: https://www.anthropic.com/news/claude-opus-4-8
- **Claude Fable 5 y Mythos 5 (9 de junio de 2026)**: https://www.anthropic.com/news/claude-fable-5-mythos-5
- **Claude Sonnet 5 (30 de junio de 2026)**: https://www.anthropic.com/news/claude-sonnet-5
- **Claude Opus 5 (24 de julio de 2026)**: https://www.anthropic.com/news/claude-opus-5
- **Claude Fable 5.1 y Mythos 5.1 (1 de septiembre de 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-1
- **Claude Opus 5.5 (22 de septiembre de 2026)**: https://www.anthropic.com/claude-opus-5-5
- **Claude Sonnet 5.5 (28 de septiembre de 2026)**: https://www.anthropic.com/claude-sonnet-5-5
- **Claude Haiku 5.5 (7 de octubre de 2026)**: https://www.anthropic.com/claude-haiku-5-5
- **Claude Fable 5.2 y Mythos 5.2 (9 de noviembre de 2026)**: https://www.anthropic.com/claude-fable-and-mythos-5-2
- **Claude Opus 5.6 y Sonnet 5.6 (21 de diciembre de 2026)**: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- **Visión general de los modelos (docs)**: https://platform.claude.com/docs/en/models/overview
- **Precios de los modelos (docs)**: https://platform.claude.com/docs/en/about-claude/pricing
- **Ciclo de vida y retirada de los modelos (docs)**: https://platform.claude.com/docs/en/about-claude/model-deprecations
- **Configuración de los modelos en Claude Code (alias, effort, `[1m]`)**: https://code.claude.com/docs/en/model-config

**Harness: conceptos y funcionamiento (sección 1.6):**

- **How Claude Code works (agentic harness, ciclo agéntico)**: https://code.claude.com/docs/en/how-claude-code-works
- **Tools reference**: https://code.claude.com/docs/en/tools-reference
- **Sandboxing de la herramienta Bash**: https://code.claude.com/docs/en/sandboxing
- **Permission modes**: https://code.claude.com/docs/en/permission-modes
- **Agent SDK, visión general**: https://code.claude.com/docs/en/agent-sdk/overview
- **Tool use con Claude (API)**: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Anthropic Engineering, Writing effective tools for AI agents (septiembre de 2025)**: https://www.anthropic.com/research/writing-tools-for-agents
- **Anthropic Engineering, Building Effective AI Agents (diciembre de 2024)**: https://www.anthropic.com/research/building-effective-agents
- **DeepSeek Harness, repositorio y nota de seguridad**: https://github.com/deepseek-ai/deepseek-harness
- **Harness², Google Research**: https://github.com/google-research/harness2
- **Hernesto, repositorio**: https://github.com/mavidasnc/hernesto
- **Maurizio Pelizzone, Harness AI: che cos'è e perché lo stesso modello rende diverso (en italiano)**: https://maurizio.mavida.com/2026/10/06/harness-agenti-ai/

**Del prompt engineering al graph engineering (sección 1.7):**

- **Tobi Lütke, «context engineering» (junio de 2025)**: https://x.com/tobi/status/1935533422589399127
- **Andrej Karpathy, «context engineering» (25 de junio de 2025)**: https://x.com/karpathy/status/1937902205765607626
- **Mitchell Hashimoto, My AI Adoption Journey (5 de febrero de 2026)**: https://mitchellh.com/writing/my-ai-adoption-journey
- **OpenAI, Harness engineering (febrero de 2026)**: https://openai.com/index/harness-engineering/
- **Andrej Karpathy, «agentic engineering» (febrero de 2026)**: https://x.com/karpathy/status/2019137879310836075
- **Addy Osmani, Loop Engineering (7 de junio de 2026)**: https://addyosmani.com/blog/loop-engineering/
- **Peter Steinberger, post sobre los grafos de agentes (18 de julio de 2026)**: https://x.com/steipete/status/2078277297791189132
- **LangChain, 3 years of graph engineering with LangGraph (22 de julio de 2026)**: https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph

**Instalación, primer proyecto, comandos y Plan Mode (capítulos 2-5):**

- **Autenticación**: https://code.claude.com/docs/en/authentication
- **Problemas de instalación y de inicio de sesión**: https://code.claude.com/docs/en/troubleshoot-install
- **Créditos API mensuales para los planes Max, Ultra y Team**: https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
- **Quickstart**: https://code.claude.com/docs/en/quickstart
- **Buenas prácticas para Claude Code**: https://code.claude.com/docs/en/best-practices
- **Slash commands (reference)**: https://code.claude.com/docs/en/commands
- **Revisión local con `/code-review`**: https://code.claude.com/docs/en/code-review-local
- **Reglas de revisión con `REVIEW.md`**: https://code.claude.com/docs/en/code-review-customize
- **`/security-review` sin `origin/HEAD`**: https://code.claude.com/docs/en/errors#security-review-fails-without-origin-head
- **Fast mode**: https://code.claude.com/docs/en/fast-mode
- **Revisión y aprobación del plan**: https://code.claude.com/docs/en/permission-modes#review-and-approve-a-plan
- **Plan en la barra lateral**: https://code.claude.com/docs/en/permission-modes#plan-in-a-sidebar
- **Mensajes en cola mientras Claude trabaja**: https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works
- **Nivel de effort**: https://code.claude.com/docs/en/model-config#adjust-effort-level

**Guías oficiales de prompting (capítulo 6):**

- **Prompting best practices (todos los modelos actuales)**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Prompting Claude Opus 5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- **Prompting Claude Opus 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- **Prompting Claude Opus 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- **Prompting Claude Sonnet 5.5**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
- **Prompting Claude Sonnet 5.6**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- **Prompting Claude Fable 5.2**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- **Anthropic Engineering, Effective context engineering for AI agents (septiembre de 2025)**: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents

**Recursos de prompt engineering y context engineering (capítulo 6):**

- **Prompting Guide**: https://www.promptingguide.ai/
- **Chroma, Context Rot: How Increasing Input Tokens Impacts LLM Performance**: https://www.trychroma.com/research/context-rot

**Memoria y contexto (capítulos 7 y 8):**

- **Memoria y `CLAUDE.md`**: https://code.claude.com/docs/en/memory
- **Uso de los datos**: https://code.claude.com/docs/en/data-usage
- **Costes y consumo de tokens**: https://code.claude.com/docs/en/costs
- **Prompt caching en Claude Code**: https://code.claude.com/docs/en/prompt-caching
- **Explore the context window**: https://code.claude.com/docs/en/context-window
- **Ventana de contexto y compactación automática**: https://code.claude.com/docs/en/model-config#context-window-and-auto-compaction
- **Variables de entorno**: https://code.claude.com/docs/en/env-vars
- **Ventana de contexto de los modelos (API)**: https://platform.claude.com/docs/en/build-with-claude/context-windows
- **Status line**: https://code.claude.com/docs/en/statusline

**Recursos de la comunidad sobre la memoria (capítulo 7):**

- **claude-mem (Alex Newman / @thedotmack)**: https://github.com/thedotmack/claude-mem
- **Andrej Karpathy, hilo sobre los agentes de programación (26 de enero de 2026)**: https://x.com/karpathy/status/2015883857489522876
- **Andrej Karpathy, «docs for LLMs» (marzo de 2025)**: https://x.com/karpathy/status/1899876370492383450
- **Forrest Chang, andrej-karpathy-skills (CLAUDE.md)**: https://github.com/multica-ai/andrej-karpathy-skills

**Seguridad, permisos y managed settings (capítulo 9):**

- **Permisos**: https://code.claude.com/docs/en/permissions
- **Configurar el auto mode**: https://code.claude.com/docs/en/auto-mode-config
- **Sandbox: activación**: https://code.claude.com/docs/en/sandbox-setup
- **Sandbox: referencia**: https://code.claude.com/docs/en/sandbox-reference
- **Sandbox: configuración para las organizaciones**: https://code.claude.com/docs/en/sandbox-admin-config
- **Seguridad**: https://code.claude.com/docs/en/security
- **Managed settings**: https://code.claude.com/docs/en/managed-settings
- **Server-managed settings**: https://code.claude.com/docs/en/server-managed-settings
- **Settings reference**: https://code.claude.com/docs/en/settings-reference

**Skills (capítulo 10):**

- **Agent Skills, el estándar abierto**: https://agentskills.io
- **Skills en Claude Code**: https://code.claude.com/docs/en/skills
- **Skills desde los servidores MCP**: https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
- **Skills del repositorio anthropics/skills**: https://github.com/anthropics/skills/tree/main/skills
- **skill-creator en el marketplace oficial**: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator

**Skills de terceros y catálogo (capítulo 10):**

- **Anthropic, Skills**: https://github.com/anthropics/skills
- **Superpowers (Jesse Vincent)**: https://github.com/obra/superpowers
- **WordPress, Agent Skills**: https://github.com/WordPress/agent-skills
- **Vercel Labs, Agent Skills**: https://github.com/vercel-labs/agent-skills
- **Trail of Bits, Skills**: https://github.com/trailofbits/skills
- **Caveman (Julius Brussee), repositorio y mediciones**: https://github.com/JuliusBrussee/caveman y https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md
- **JetBrains, prueba de Caveman (julio de 2026)**: https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/
- **Matt Pocock, Skills (con `handoff`)**: https://github.com/mattpocock/skills
- **Maurizio Pelizzone, la skill `handoff` a prueba (en italiano)**: https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/
- **`npx skills` y catálogo**: https://github.com/vercel-labs/skills y https://www.skills.sh

**Fuentes oficiales de MCP (Model Context Protocol, capítulo 11):**

- **Documentación de MCP**: https://modelcontextprotocol.io/
- **Especificación del protocolo (revisión actual)**: https://modelcontextprotocol.io/specification/latest
- **Especificación 2026-07-28, changelog y transportes**: https://modelcontextprotocol.io/specification/2026-07-28/changelog y https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
- **Anthropic, anuncio de MCP (noviembre de 2024)**: https://www.anthropic.com/news/model-context-protocol
- **SDK Python oficial**: https://github.com/modelcontextprotocol/python-sdk
- **SDK Python, paquete `mcp` en PyPI (versión 2.0 del 28 de julio de 2026, 2.4 del 18 de diciembre de 2026)**: https://pypi.org/project/mcp/
- **SDK TypeScript oficial**: https://github.com/modelcontextprotocol/typescript-sdk
- **Servidores MCP de referencia (Anthropic)**: https://github.com/modelcontextprotocol/servers
- **Anthropic Directory (conectores)**: https://claude.ai/directory
- **Claude Code, MCP**: https://code.claude.com/docs/en/mcp
- **Linear, servidor MCP**: https://linear.app/docs/mcp

**Fuentes oficiales de la REST API de WordPress (sección 11.5):**

- **REST API Handbook**: https://developer.wordpress.org/rest-api/
- **Application Passwords**: https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
- **REST API: posts endpoint**: https://developer.wordpress.org/rest-api/reference/posts/

**Subagents (capítulo 12):**

- **Subagents en Claude Code**: https://code.claude.com/docs/en/sub-agents
- **Subagents en el Agent SDK (profundidad, concurrencia, gasto)**: https://code.claude.com/docs/en/agent-sdk/subagents
- **Memoria persistente de los subagents**: https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- **Agent Teams**: https://code.claude.com/docs/en/agent-teams

**Hooks y plugins (capítulos 13 y 14):**

- **Hooks (reference)**: https://code.claude.com/docs/en/hooks
- **Hooks, guía práctica**: https://code.claude.com/docs/en/hooks-guide
- **Check Point Research, CVE-2025-59536**: https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/
- **Ajustes (`settings.json`)**: https://code.claude.com/docs/en/settings
- **Manifest de los plugins**: https://code.claude.com/docs/en/plugins/manifest-reference
- **Instalar los plugins**: https://code.claude.com/docs/en/plugins/install
- **Marketplaces oficiales de Anthropic**: https://code.claude.com/docs/en/plugins/anthropic-marketplaces
- **Crear un marketplace**: https://code.claude.com/docs/en/plugins/create-marketplace
- **Seguridad de los plugins**: https://code.claude.com/docs/en/plugins/security
- **Comandos `claude plugin`**: https://code.claude.com/docs/en/plugins/cli-reference

**Mods (sección 14.8):**

- **Visión general de los mods**: https://code.claude.com/docs/en/plugins/mods/overview
- **Crear un mod**: https://code.claude.com/docs/en/plugins/mods/create
- **Dibujar en la interfaz**: https://code.claude.com/docs/en/plugins/mods/interface
- **Referencia de los mods**: https://code.claude.com/docs/en/plugins/mods/reference
- **Probar un mod**: https://code.claude.com/docs/en/plugins/mods/test
- **Mods de ejemplo de Anthropic**: https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods
- **Maurizio Pelizzone, Mod di Claude Code: 2 esperimenti, codice gratuito (usage-band e info-panel) (en italiano)**: https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/

**Workflows avanzados, sesiones paralelas y remotas, CI (capítulo 15 y sección 17.3):**

- **Workflows dinámicos**: https://code.claude.com/docs/en/workflows
- **`/goal`**: https://code.claude.com/docs/en/goal
- **Modo headless**: https://code.claude.com/docs/en/headless
- **GitHub Actions**: https://code.claude.com/docs/en/github-actions y https://github.com/anthropics/claude-code-action
- **Checkpoints y `/rewind`**: https://code.claude.com/docs/en/checkpointing
- **Tareas programadas y `/loop`**: https://code.claude.com/docs/en/scheduled-tasks
- **`/ship` y `/steward`**: https://code.claude.com/docs/en/ship-command
- **Cloud scheduled tasks (antes rutinas)**: https://code.claude.com/docs/en/routines
- **Tareas programadas del Desktop**: https://code.claude.com/docs/en/desktop-scheduled-tasks
- **Remote Control**: https://code.claude.com/docs/en/remote-control
- **Claude Code on the web (sesiones en la nube)**: https://code.claude.com/docs/en/claude-code-on-the-web
- **Agent view**: https://code.claude.com/docs/en/agent-view
- **App de escritorio**: https://code.claude.com/docs/en/desktop
- **Agent SDK con el plan Claude**: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan

**Harness comparados (capítulo 16):**

- **Claude Code, AGENTS.md en la página Memory**: https://code.claude.com/docs/en/memory#agents-md
- **Claude Code, integraciones con proveedores externos**: https://code.claude.com/docs/en/third-party-integrations
- **Claude Code, LLM gateway**: https://code.claude.com/docs/en/llm-gateway
- **Claude Code, Code Mode**: https://code.claude.com/docs/en/code-mode
- **Claude Code, licencia**: https://github.com/anthropics/claude-code/blob/main/LICENSE.md
- **Claude, planes y precios**: https://claude.com/pricing
- **OpenAI Codex, repositorio**: https://github.com/openai/codex
- **OpenAI Codex, documentación de la CLI** (las direcciones developers.openai.com/codex redirigen aquí): https://learn.chatgpt.com/docs/codex/cli
- **OpenAI Codex, modelos y precios**: https://learn.chatgpt.com/docs/models y https://learn.chatgpt.com/docs/pricing
- **OpenAI Codex, sandbox y aprobaciones**: https://learn.chatgpt.com/docs/sandboxing y https://learn.chatgpt.com/docs/agent-approvals-security
- **OpenAI Codex, AGENTS.md, subagents, skills, hooks, MCP**: https://learn.chatgpt.com/docs/agent-configuration/agents-md, https://learn.chatgpt.com/docs/agent-configuration/subagents, https://learn.chatgpt.com/docs/skills-and-plugins, https://learn.chatgpt.com/docs/hooks, https://learn.chatgpt.com/docs/extend/mcp
- **OpenAI Codex, Codex Cloud**: https://learn.chatgpt.com/docs/cloud
- **OpenCode, documentación**: https://opencode.ai/docs
- **OpenCode, repositorio**: https://github.com/anomalyco/opencode
- **OpenCode, agentes, permisos, herramientas, reglas, skills, plugins, proveedores**: https://opencode.ai/docs/agents, https://opencode.ai/docs/permissions, https://opencode.ai/docs/tools, https://opencode.ai/docs/instructions, https://opencode.ai/docs/skills, https://opencode.ai/docs/plugins, https://opencode.ai/docs/providers
- **OpenCode, Console y Go**: https://opencode.ai/docs/console y https://opencode.ai/docs/console/go
- **OpenCode, Claude Agent**: https://opencode.ai/docs/claude-agent
- **OpenCode, paso desde la versión 1**: https://opencode.ai/docs/migrate-v1

**El resto del panorama (sección 16.6; DeepSeek Harness y Harness²: véase 1.6):**

- **Google, transición de Gemini CLI a Antigravity CLI**: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- **Gemini CLI, repositorio**: https://github.com/google-gemini/gemini-cli
- **GitHub Copilot, documentación**: https://docs.github.com/en/copilot
- **GitHub Copilot CLI, disponibilidad general (febrero de 2026)**: https://blog.github.com/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- **Cursor se une a SpaceX**: https://cursor.com/blog/joining-spacex
- **Cursor se convierte en Grok Build**: https://grok.com/news/cursor-is-now-grok-build
- **Grok Build CLI, novedades**: https://docs.grok.com/build/whats-new
- **Grok Build, repositorio de la antigua CLI**: https://github.com/xai-org/grok-build
- **Devin Desktop**: https://docs.devin.ai/desktop/getting-started
- **Kiro CLI**: https://kiro.dev/blog/introducing-kiro-cli/, https://kiro.dev/changelog/cli y https://kiro.dev/pricing
- **Amp se convierte en empresa independiente**: https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- **Amp, documentación**: https://ampcode.com/docs
- **Cline SDK**: https://cline.bot/blog/introducing-cline-sdk-the-upgraded-agent-runtime
- **Replit adquiere Cline (16 de diciembre de 2026)**: https://replit.com/news/replit-acquires-cline
- **Anaconda adquiere Kilo Code**: https://www.anaconda.com/blog/anaconda-acquires-kilo-code
- **goose en la Agentic AI Foundation**: https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- **Pi, sitio web y repositorio**: https://pi.dev y https://github.com/earendil-works/pi
- **Crush, repositorio y releases**: https://github.com/charmbracelet/crush y https://github.com/charmbracelet/crush/releases
- **Qwen Code, repositorio**: https://github.com/QwenLM/qwen-code
- **Mistral Vibe CLI y Devstral 2**: https://mistral.ai/news/devstral-2-vibe-cli/
- **Warp pasa a ser open source (abril de 2026)**: https://www.warp.dev/newsroom/2026/4/28/warp-open-sources-its-agentic-development-environment
- **Aider, releases**: https://github.com/Aider-AI/aider/releases
- **Roo Code, repositorio archivado**: https://github.com/RooCodeInc/Roo-Code

---

> ← [Anexo A — Glosario](anexo-a-glosario.md) | [Índice](README.md) | [Anexo C — Notas de la versión](anexo-c-notas-de-version.md) →
