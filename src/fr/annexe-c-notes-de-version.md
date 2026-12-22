# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Annexe B — Sources](annexe-b-sources.md) | [Sommaire](README.md) | [Annexe D — Chronologie des modèles](annexe-d-modeles.md) →

---

## Annexe C — Notes de version

Claude Code évolue à un rythme soutenu, avec des releases quasi quotidiennes de la série 2.x. Cette fiche ne remplace pas le [changelog officiel](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), qui reste la source de référence, toujours à jour : elle sert à fixer les étapes principales et à relier les fonctionnalités citées dans le livre à la version où elles sont apparues. Par choix éditorial, la seule source des numéros de version cités dans ce livre est le CHANGELOG officiel : quand la documentation indique une version différente, c'est le CHANGELOG qui fait foi, et les fonctions qui n'y figurent pas avec une entrée propre sont décrites sans numéro. Les numéros de version des releases récentes sont donc fiables ; les dates précises de chaque release mineure sont à vérifier dans le changelog, tandis que pour les jalons plus anciens j'indique les dates des annonces officielles et non les numéros de version, qui pour cette période ne sont pas documentés de façon stable.

**Les étapes fondatrices (2024-2025).** Claude Code naît comme projet interne d'Anthropic en 2024 et arrive en *limited research preview* le 24 février 2025. Au cours de l'année 2025 s'ajoutent les piliers que nous tenons aujourd'hui pour acquis : Plan Mode, le protocole MCP, les Hooks. La *general availability* arrive le 22 mai 2025, le plugin marketplace entre en bêta publique le 9 octobre 2025, et dans les mois suivants les skills s'imposent comme mécanisme principal d'extension, avec l'Auto Memory. La chronologie détaillée des modèles qui tournent dans la CLI, d'Opus 4.5 à Haiku 5.5, est dans l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles).

**Les releases récentes de la série 2.1 (2026).** Le tableau rassemble les versions où sont apparues les fonctionnalités citées dans le livre. Les dates des releases liées aux modèles coïncident avec celles des fiches de l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles), d'Opus 4.6 (5 février 2026) à Haiku 5.5 (7 octobre 2026) ; le reste se situe entre février et octobre 2026.

| Version | Nouveauté principale |
|-----|--------------------|
| v2.1.32 | Opus 4.6 (Annexe D) ; Agent Teams en research preview (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, section 12.7) ; Auto Memory : Claude enregistre et rappelle des mémoires de lui-même (chapitre 7) depuis le modèle ; « Summarize from here » dans le sélecteur de messages |
| v2.1.45 | Prise en charge de Sonnet 4.6 (Annexe D) |
| v2.1.59 | Auto Memory prend le nom auto-memory et se gère avec `/memory` (chapitre 7) |
| v2.1.63 | Hooks de type `http`, qui envoient le JSON de l'événement à une URL (chapitre 13) |
| v2.1.86 | Première mention dans le changelog de l'auto mode, le permission mode fondé sur un classificateur (section 9.5) ; la version de ses débuts n'est pas documentée |
| v2.1.92 | `/vim` retiré : le mode Vim s'active depuis `/config` (section 4.7) |
| v2.1.108 | `/recap` pour le récapitulatif de la session ; `/undo` devient un alias de `/rewind` (sections 4.5 et 8.5) |
| v2.1.111 | Opus 4.7 avec le niveau d'effort `xhigh` ; auto mode pour les abonnés Max, sans plus besoin de l'option `--enable-auto-mode` ; `/ultrareview` ; outil PowerShell en déploiement progressif sous Windows (section 9.5, Annexe D) |
| v2.1.117 | Dans les builds natifs pour macOS et Linux, les outils `Glob` et `Grep` laissent la place à `bfs` et `ugrep` via Bash (section 5.3) |
| v2.1.120 | Sous Windows, Git for Windows n'est plus obligatoire : en son absence, le shell est PowerShell (section 2.4) |
| v2.1.139 | `/goal` : condition d'achèvement vérifiée à chaque tour (section 15.12) |
| v2.1.143 | Un Stop hook qui bloque sans arrêt termine le tour après 8 blocages consécutifs (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`, section 13.8) |
| v2.1.147 | `/code-review` : revue du diff pour les bugs de correction (section 4.5) |
| v2.1.152 | `/reload-skills` : recharge les skills sans redémarrer la session (section 4.6) ; événement hook `MessageDisplay` (section 13.3) |
| v2.1.153 | `/model` enregistre le choix comme défaut pour les sessions suivantes (section 4.5) |
| v2.1.154 | Opus 4.8, workflows dynamiques, fast mode sur Opus 4.8, sessions en arrière-plan, lean system prompt |
| v2.1.160 | Le mot-clé des workflows devient `ultracode` (c'était `workflow` ; section 15.11) |
| v2.1.169 | `/cd` (changement de répertoire sans invalider le cache) et `--safe-mode` (section 13.7) |
| v2.1.170 | Prise en charge de Claude Fable 5, la classe au-dessus d'Opus (Annexe D) |
| v2.1.172 | Les subagents peuvent lancer leurs propres subagents, jusqu'à cinq niveaux (revu ensuite, voir v2.1.217 et v2.1.219) |
| v2.1.178 | Agent Teams avec une équipe implicite par session (`TeamCreate` et `TeamDelete` retirés) ; règles de permission sur les paramètres des outils, comme `Agent(model:opus)` (sections 12.7 et 12.8) |
| v2.1.181 | La limite de cinq niveaux vaut aussi pour les subagents en premier plan |
| v2.1.186 | Les subagents en arrière-plan remontent les prompts de permission dans la session principale au lieu de les refuser d'eux-mêmes (section 12.7) ; Claude répond de lui-même à la sortie des commandes `!` (section 4.8) |
| v2.1.197 | Prise en charge de Claude Sonnet 5, qui devient le modèle par défaut |
| v2.1.198 | Les subagents tournent en arrière-plan par défaut ; assistant de `/agents` retiré ; le subagent Explore hérite du modèle de la session principale (plafonné à Opus) au lieu de tourner sur Haiku |
| v2.1.200 | Le permission mode `default` prend le nom *Manual* (`manual` est accepté aussi) |
| v2.1.202 | Entrée Dynamic workflow size dans `/config`, une guideline sur la taille des workflows dynamiques (section 15.11) |
| v2.1.205 | `/doctor` devient un checkup complet qui diagnostique et corrige les problèmes (alias `/checkup`) |
| v2.1.210 | Le classificateur de l'auto mode utilise Sonnet 5 par défaut dans les sessions externes ; sur Bedrock, Vertex et Foundry, l'auto mode n'exige plus d'opt-in (section 9.5, Annexe D) |
| v2.1.212 | `/fork` copie la conversation dans une nouvelle session en arrière-plan ; l'ancien comportement passe à `/subtask` (section 4.5) |
| v2.1.217 | Plafond sur les subagents en exécution simultanée (20 par défaut, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) et imbrication désactivée par défaut (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`) |
| v2.1.218 | Les hooks dans le frontmatter d'un agent ne tournent que si son dossier a accepté le workspace trust |
| v2.1.219 | Prise en charge de Claude Opus 5, nouveau modèle `opus` par défaut ; fast mode sur Opus 5 ; subagents imbriqués réactivés avec une profondeur par défaut de 3 |
| v2.1.222 | `/ultraplan` retiré |
| v2.1.223 | `/review` devient un alias de `/code-review` ; la revue dans le cloud est `/code-review ultra`, dont `/ultrareview` (introduit dans la v2.1.111, avec `claude ultrareview` depuis la v2.1.120) reste un alias (sections 4.5 et 4.6) |
| v2.1.224 | Plafond de 200 subagents par session retiré (les limites de concurrence et de profondeur restent) |
| v2.1.243 | Paramètres `promptCacheTtl` et `subagentPromptCacheTtl` pour choisir le TTL du cache (section 8.10) |
| v2.1.251 | `/effort` enregistre un niveau distinct pour chaque modèle ; `CLAUDE_CODE_SUBAGENT_MODEL` devient un défaut que le `model` du frontmatter et le choix par invocation peuvent écraser ; événements hook `PreModelSwitch` et `PostModelSwitch` |
| v2.1.257 | Prise en charge de Claude Fable 5.1, nouveau modèle derrière l'alias `fable` ; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impose un seul modèle à tous les subagents ; en auto mode, demande avant la première lecture hors des répertoires de travail (`permissions.blockReadsOutsideWorkingDirectories`) |
| v2.1.259 | Managed setting `managedMcpServers` : l'organisation distribue des serveurs MCP HTTP ou SSE à tous les utilisateurs (section 9.8) |
| v2.1.260 | Sur Fable 5.1, changer `/effort` en cours de session n'invalide plus le prompt cache ; `/cost` indique la cause probable des cache miss ; panneau `/diff` en plein écran (section 8.10, Annexe D) |
| v2.1.261 | `/skill-doctor` : quelles skills chargées restent inutilisées et combien de contexte elles coûtent (section 10.5) |
| v2.1.265 | Les serveurs MCP configurés en `http` qui ne parlent que l'ancien HTTP+SSE se rabattent sur SSE, comme le prévoit la spécification (chapitre 11) |
| v2.1.271 | Workflows dynamiques : la guideline `medium` descend de 15 à 10 agents et sur les forfaits Pro le défaut devient `small` (section 15.11) ; champ `omitClaudeMd` dans le frontmatter des subagents |
| v2.1.274 | Client MCP v2 et négociation de la spécification 2026-07-28 par défaut aussi sur Bedrock, Vertex, Foundry et dans les installations sans télémétrie (chapitre 11) |
| v2.1.275 | `/plugin install <plugin> --marketplace <source>` ajoute le marketplace avant d'installer (chapitre 14) |
| v2.1.277 | Prise en charge d'`AGENTS.md`, lu à la place de `CLAUDE.md` quand celui-ci manque (chapitre 16) |
| v2.1.280 | Prise en charge de Claude Opus 5.5 ; Opus devient le défaut aussi sur les forfaits Pro et Team Standard |
| v2.1.283 | `/doctor prompt-audit` pour relire `CLAUDE.md`, skills et agents écrits pour des modèles plus anciens ; sur les fournisseurs tiers ou avec la télémétrie désactivée, les sessions interactives démarrent en auto mode quand aucun mode n'est configuré |
| v2.1.284 | Prise en charge de Claude Sonnet 5.5, nouveau modèle `sonnet` par défaut ; Ultracode devient un interrupteur à part dans le curseur de `/effort` (section 15.11) ; les sessions interactives dans le terminal et dans VS Code démarrent en auto mode sur tous les forfaits et fournisseurs quand aucun mode n'est configuré (section 9.2) |
| v2.1.285 | `/resume` et `claude --resume` ouvrent aussi une session en cours d'exécution en arrière-plan au lieu de la refuser (section 3.6) ; les commandes Bash en arrière-plan s'arrêtent après une limite de temps (30 minutes par défaut, 2 heures au maximum) (section 1.6) |
| v2.1.286 | `--bare` ne connecte que les serveurs MCP indiqués sur la ligne de commande et ne lance pas de tâches en arrière-plan (section 15.7) |
| v2.1.288 | La limite de temps des commandes en arrière-plan ne vaut que dans les sessions sans surveillance (`-p`, Agent SDK, CI, cloud) ; terminal, application de bureau et VS Code n'ont pas de limite (section 1.6) |
| v2.1.287 | Les mods : des plugins avec du code exécuté dans Claude Code qui en change l'interface et le comportement ; mod intégré *You should know* (section 14.8) |
| v2.1.292 | Les serveurs MCP locaux (stdio) négocient la révision 2026-07-28 par défaut sur toutes les installations, Bedrock, Vertex et Foundry compris ; `MCP_PROTOCOL_NEGOTIATION=legacy` rétablit l'ancien handshake (section 11.3) |
| v2.1.293 | Prise en charge de Claude Haiku 5.5, nouveau modèle derrière l'alias `haiku` sur l'API Anthropic (section 1.5, Annexe D) |
| v2.1.296 | La limite par défaut sur les descriptions des outils MCP chargés à l'avance et sur les instructions des serveurs passe de 2 048 à 4 096 caractères (section 11.7) |

Pour la liste vivante et complète, avec chaque correction et chaque ajout, la source à suivre reste le changelog officiel lié ci-dessus.

---

> ← [Annexe B — Sources](annexe-b-sources.md) | [Sommaire](README.md) | [Annexe D — Chronologie des modèles](annexe-d-modeles.md) →
