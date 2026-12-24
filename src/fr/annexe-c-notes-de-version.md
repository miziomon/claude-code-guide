# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Annexe B — Sources](annexe-b-sources.md) | [Sommaire](README.md) | [Annexe D — Chronologie des modèles](annexe-d-modeles.md) →

---

## Annexe C — Notes de version

Une nouvelle version de Claude Code, série 2.x, sort presque chaque jour. Cette fiche relie les fonctions citées dans le livre à la version où elles sont apparues. Pour le reste, il y a le [changelog officiel](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

Les numéros de version de ce livre viennent uniquement de là. Si la documentation en indique un autre, c'est le changelog qui fait foi. Si une fonction n'y figure pas, le texte ne donne pas de numéro. Le changelog n'indique pas les dates de sortie : celles des étapes les plus anciennes viennent des annonces officielles.

**Les étapes fondatrices (2024-2025).** Claude Code naît comme projet interne d'Anthropic en 2024.

- **24 février 2025** : il sort en *limited research preview*. Au cours de l'année arrivent le Plan Mode, la prise en charge de MCP et les hooks.
- **22 mai 2025** : *general availability*.
- **9 octobre 2025** : le plugin marketplace entre en bêta publique. Dans les mois suivants, les skills s'imposent.

**Les versions de la série 2.1 (2026).** Les versions du tableau vont de février à décembre 2026. La chronologie des modèles, d'Opus 4.5 à Sonnet 5.6, est dans l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles). Le livre est vérifié sur la v2.1.355, qui ne contient que des corrections.


| Version | Nouveauté principale |
|---|-----------------|
| v2.1.32 | Opus 4.6 (Annexe D) ; Agent Teams, en research preview (section 12.7) ; Auto Memory (chapitre 7) |
| v2.1.45 | Sonnet 4.6 (Annexe D) |
| v2.1.59 | L'Auto Memory se gère avec `/memory` (section 7.8) |
| v2.1.63 | Hooks de type `http` (section 13.2) |
| v2.1.105 | Un hook `PreCompact` peut bloquer la compaction (section 13.3) |
| v2.1.111 | Opus 4.7 avec le niveau d'effort `xhigh` ; auto mode pour les abonnés Max |
| v2.1.117 | Dans les builds natifs pour macOS et Linux, les outils `Glob` et `Grep` laissent la place à `bfs` et `ugrep` via Bash (section 1.6) |
| v2.1.118 | Hooks de type `mcp_tool` (section 13.2) |
| v2.1.120 | Sous Windows, Git for Windows n'est plus obligatoire : en son absence, le shell est PowerShell (section 2.4) |
| v2.1.139 | `/goal` : condition d'achèvement vérifiée à chaque tour (section 15.12) |
| v2.1.147 | `/code-review` : revue du diff pour les bugs fonctionnels (section 4.5) |
| v2.1.154 | Opus 4.8 ; workflows dynamiques (section 15.11) ; champ `defaultEnabled` dans les plugins (section 14.3) |
| v2.1.170 | Claude Fable 5, la classe au-dessus d'Opus (Annexe D) |
| v2.1.178 | Agent Teams avec une équipe implicite par session ; règles de permission sur les paramètres des outils, comme `Agent(model:opus)` (sections 12.7 et 12.8) |
| v2.1.197 | Claude Sonnet 5, alors modèle par défaut (Annexe D) |
| v2.1.198 | Les subagents tournent en arrière-plan par défaut ; Explore hérite du modèle de la session, plafonné à Opus (sections 12.3 et 12.7) |
| v2.1.200 | Le mode `default` prend le nom *Manual* ; `manual` est accepté aussi (section 9.1) |
| v2.1.212 | `/fork` copie la conversation dans une session en arrière-plan ; l'ancien comportement passe à `/subtask` (section 15.10) |
| v2.1.214 | Champ `modified` dans le frontmatter des mémoires (section 7.10) |
| v2.1.219 | Claude Opus 5 (Annexe D) ; subagents imbriqués jusqu'à trois niveaux par défaut (section 12.7) |
| v2.1.234 | `CLAUDE_CODE_PROJECT_DIR_NAME` pour choisir le dossier de projet (section 7.9) |
| v2.1.243 | Paramètres `promptCacheTtl` et `subagentPromptCacheTtl` pour la durée du cache (section 8.10) |
| v2.1.248 | `experimental.cacheTtl` dans le frontmatter des subagents (section 12.4) |
| v2.1.251 | `/effort` enregistre un niveau pour chaque modèle (section 4.5) ; `CLAUDE_CODE_SUBAGENT_MODEL` devient une valeur par défaut (section 12.8) ; événements de hook `PreModelSwitch` et `PostModelSwitch` (section 13.3) |
| v2.1.257 | Claude Fable 5.1 (Annexe D) ; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impose un seul modèle aux subagents (section 12.8) ; `permissions.blockReadsOutsideWorkingDirectories` (section 9.4) |
| v2.1.259 | Managed setting `managedMcpServers` : l'organisation distribue des serveurs MCP distants (section 11.6) |
| v2.1.261 | `/skill-doctor` : combien de contexte coûtent les skills et lesquelles restent inutilisées (section 10.5) |
| v2.1.265 | Les serveurs MCP `http` qui ne parlent que l'ancien HTTP+SSE passent d'eux-mêmes à SSE (section 11.2) |
| v2.1.271 | Champ `omitClaudeMd` dans le frontmatter des subagents (section 12.4) ; la guideline `medium` des workflows descend à 10 agents et sur Pro la valeur par défaut est `small` (section 15.11) |
| v2.1.275 | Les skills activées sur claude.ai arrivent aussi dans le terminal (section 10.2) ; `/plugin install <plugin> --marketplace <source>` (section 14.4) |
| v2.1.277 | Prise en charge d'`AGENTS.md`, lu quand il n'y a pas de `CLAUDE.md` (section 16.7) |
| v2.1.280 | Claude Opus 5.5 (Annexe D) |
| v2.1.283 | `/doctor prompt-audit` relit les instructions écrites pour des modèles plus anciens (section 7.2) |
| v2.1.284 | Claude Sonnet 5.5 (Annexe D) ; les sessions interactives démarrent en auto mode, si vous n'avez rien réglé d'autre (section 9.5) ; Ultracode devient un interrupteur à part (section 15.11) |
| v2.1.285 | `/resume` ouvre aussi une session qui tourne en arrière-plan (section 3.6) |
| v2.1.286 | `--bare` ne connecte que les serveurs MCP indiqués sur la ligne de commande (section 15.7) ; la skill `verify` se lance avant les commits (section 10.2) |
| v2.1.287 | Les mods : des plugins avec du code exécuté dans Claude Code (section 14.8) |
| v2.1.288 | La limite de temps des commandes en arrière-plan ne vaut que dans les sessions sans surveillance (section 1.6) ; `claude project purge` devient `claude purge` |
| v2.1.293 | Claude Haiku 5.5 (section 1.5, Annexe D) |
| v2.1.295 | `"onFailure": "block"` dans les hooks `command` et `http` : si le hook tombe en panne, l'action est bloquée (section 13.2) |
| v2.1.296 | Champ `autoCompactWindow` dans le frontmatter des subagents (section 12.4) ; instructions des serveurs MCP jusqu'à 4 096 caractères (section 11.7) |
| v2.1.299 | Idle compaction : les grandes conversations inactives sont compactées avant l'expiration du cache (section 8.5) |
| v2.1.304 | Tool search actif aussi derrière un gateway (section 11.7) ; après une compaction, Claude reçoit de nouveau la liste des skills (section 8.5) |
| v2.1.311 | `ultrathink` porte le tour à l'effort `xhigh` dans le terminal (section 6.4.1) |
| v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories` (section 9.4) ; les hooks sur `Bash` voient aussi les commandes de Monitor (section 13.4) |
| v2.1.316 | `CLAUDE_CODE_DISABLE_ULTRATHINK` et `ultrathink` aussi dans VS Code (sections 4.5 et 6.4.1) ; `CLAUDE_CODE_SUBAGENT_EFFORT` (section 12.8) |
| v2.1.317 | Un subagent sur un modèle différent utilise l'effort enregistré pour ce modèle (section 12.8) |
| v2.1.319 | Tâches MCP en arrière-plan (section 11.2) ; `permissions.denyInsteadOfPrompting` (section 9.5) ; subagents terminés que l'on peut rouvrir depuis `/tasks` (section 12.4) ; avec la sandbox, les skills imbriquées ne se chargent pas toutes seules (section 10.4) |
| v2.1.321 | Claude Fable 5.2 (Annexe D) ; en auto mode et avec le bypass, les mods écrits par Claude s'activent sans demander (section 14.8) |
| v2.1.323 | Code Mode, expérimental (section 16.2) ; `engines["claude-code"]` dans les plugins (section 14.6) ; `/security-review` demande confirmation quand c'est Claude qui la lance (section 4.5) |
| v2.1.325 | Les commandes en sandbox suivent les permissions normales : l'auto-allow doit être activé (section 9.8) ; `/loop` demande confirmation pour les skills avec `allowed-tools` ou des hooks (sections 10.6 et 15.13) |
| v2.1.326 | Avec `opusplan`, la compaction en Plan Mode utilise Opus (section 5.5) |
| v2.1.327 | `claude mcp add-json <name> -` lit le JSON depuis stdin (section 11.3) ; `/tui classic` (section 4.6) |
| v2.1.328 | Auto mode avec Opus 4.6 et Sonnet 4.6 sur Bedrock, Google Cloud et Foundry (section 9.5) ; `onFailure` aussi dans les hooks `mcp_tool` (section 13.2) |
| v2.1.330 | Les tâches de `/loop` durent jusqu'à 30 jours au lieu de 7 (section 15.13) |
| v2.1.331 | `optionalDependencies` dans les plugins (section 14.6) |
| v2.1.332 | Événement de hook `PreSkillShellCommand` (section 13.3) ; skills depuis les serveurs MCP, en bêta (section 11.2) ; les routines s'appellent cloud scheduled tasks (section 15.13) |
| v2.1.333 | `/code-review` suit le `REVIEW.md` du dépôt (section 4.5) ; un mod peut dessiner par-dessus la demande de permission (section 14.8) |
| v2.1.334 | Fenêtre d'auto-compact par défaut à environ 400 000 tokens, en déploiement progressif (section 8.5) ; `REVIEW.md` aussi dans les sous-dossiers (section 4.5) |
| v2.1.335 | Événement de hook `Interrupt` (section 13.3) ; `claude mcp add --web` (section 11.3) |
| v2.1.336 | Le `used_percentage` de la status line se rapporte à la fenêtre d'auto-compact (section 8.3) |
| v2.1.337 | `claude -p` se termine avec le code 1 si l'auto mode n'a pas pu contrôler une action (sections 9.5 et 15.7) ; `/plugin install` accepte une adresse Git (section 14.4) |
| v2.1.339 | `/plugin install <nom>@<marketplace>` installe tout de suite au scope user ; les sessions ouvertes chargent d'elles-mêmes les nouveaux plugins (sections 14.4 et 14.8) |
| v2.1.340 | En `acceptEdits`, `mv` demande toujours confirmation (section 9.1) |
| v2.1.341 | La sandbox masque les identifiants les plus courants (sections 9.4 et 9.8) ; `--allow-account-switch` pour reprendre avec `-p` la session d'un autre compte (section 15.7) |
| v2.1.345 | En auto mode, les hooks de skills, de commandes et de subagents ne peuvent pas approuver (sections 9.5 et 13.5) et l'auto-allow de la sandbox n'a aucun effet (section 9.8) ; `p` dans `/workflows` reprend un workflow arrêté (section 15.11) ; Claude Tag sort de la bêta sur Team et Enterprise (section 16.2) ; `/release-notes` devient `/changelog` (section 4.6) |
| v2.1.346 | L'auto mode contrôle les modifications apportées par Claude aux scripts des hooks (section 13.7) |
| v2.1.347 | Avec `CLAUDE_CONFIG_DIR`, les instructions dans `~/.claude` ne se chargent plus (sections 2.8 et 7.5) ; `rm` du répertoire personnel ou du disque refusé (section 9.5) ; les règles `allow` ne couvrent pas les commandes lancées par `xargs` (section 9.3) ; `$N` à un chiffre dans les skills (section 10.1) |
| v2.1.348 | `MEMORY.md` n'est plus présenté à Claude comme des instructions à suivre à la lettre (section 7.13) ; pièces jointes dans l'entrée de `UserPromptSubmit` (section 13.5) |
| v2.1.349 | Limite par défaut de subagents en parallèle portée de 20 à 64, ou 32 avec peu de mémoire (section 12.7) ; événements depuis les serveurs MCP, en bêta (section 11.2) ; chaque collaborateur installe les plugins de projet (section 14.4) |
| v2.1.352 | Règles `deny` et `ask` sur un paramètre des outils MCP (section 11.6) ; avertissement si `CLAUDE_CONFIG_DIR` commence par `~` (section 2.8) |
| v2.1.353 | Skills des serveurs MCP disponibles pour tous (section 10.4) ; `disableAllHooks` et `disableSkillShellExecution` de l'utilisateur l'emportent sur le `settings.json` du projet (sections 10.6 et 13.7) ; les hooks `mcp_tool` bloquent dans certains cas l'action si le serveur tombe (section 13.2) ; dans un dépôt sans commit, les sessions en arrière-plan modifient directement le dossier (section 15.13) |
| v2.1.354 | Opus 5.6 et Sonnet 5.6 (Annexe D) ; `Shift+↑` et `Shift+↓` pour l'effort (section 4.7) ; conditions de `/goal` jusqu'à 8 000 caractères (section 15.12) ; avertissement si `MEMORY.md` dépasse la limite (section 7.10) ; `prompt-audit` contrôle aussi les mémoires (section 7.2) |

---

> ← [Annexe B — Sources](annexe-b-sources.md) | [Sommaire](README.md) | [Annexe D — Chronologie des modèles](annexe-d-modeles.md) →
