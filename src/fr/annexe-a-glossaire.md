# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Postface](postface.md) | [Sommaire](README.md) | [Annexe B — Sources](annexe-b-sources.md) →

---

## Annexe A — Glossaire

Termes récurrents dans le guide et dans l'écosystème Claude Code. Chaque entrée renvoie à la section qui en parle.


**Agent (agentique)** : Système d'IA qui accomplit des actions (commandes, modifications de fichiers, appels d'API) en plus de produire du texte. Claude Code est un agent, le chat classique non. Concrètement, c'est le modèle plus le harness qui l'entoure (voir l'entrée Harness).

**Agent SDK** : Bibliothèque Python et TypeScript avec la même boucle agentique que Claude Code : outils, permissions, sessions, hooks. Elle sert à intégrer un agent dans votre propre application. Avec un abonnement Claude, elle consomme les limites du forfait, comme la CLI. Pour les produits destinés à des tiers, sauf autorisation, Anthropic exige une clé API. Depuis le 7 octobre 2026, Max, Ultra et Team incluent des crédits API mensuels, valables aussi pour le SDK. Voir les sections 15.7 et 15.13.

**Agent Teams** : Fonctionnalité expérimentale, à activer avec la variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Plusieurs instances de Claude travaillent ensemble, avec une liste de tâches partagée et une boîte aux lettres par laquelle elles s'écrivent directement. Chaque session a une seule équipe implicite, à laquelle Claude ajoute un teammate en appelant l'outil `Agent` avec un paramètre `name`. Les subagents, eux, ne rendent compte qu'à celui qui les a lancés. Voir la section 12.7.

**Agent view** : Écran ouvert par `claude agents` avec toutes les sessions en arrière-plan : celles qui travaillent, celles qui attendent une réponse, celles qui sont terminées. De là, vous lancez de nouvelles sessions et vous entrez dans celles qui existent déjà. Voir la section 15.13.

**Agentic engineering** : Étiquette proposée par Andrej Karpathy en février 2026 pour le travail de ceux qui dirigent et contrôlent des agents au lieu d'écrire le code. Elle englobe harness, loop et graph engineering. Le vibe coding est autre chose : c'est un style. Voir la section 1.7.

**AGENTS.md** : Fichier d'instructions persistantes pour les agents de code, lu par OpenAI Codex et par OpenCode. Claude Code le lit depuis la v2.1.277, par défaut seulement s'il ne trouve pas de `CLAUDE.md`. Voir la section 16.7.

**AI app builder** : Service web qui crée une application à partir d'une description, en montre un aperçu et la publie sur sa propre infrastructure. Lovable, Bolt et v0 sont de ce type. Voir la section 1.2.

**Auto-allow** : Option de la sandbox qui approuve sans rien demander la plupart des commandes exécutées à l'intérieur. Depuis la v2.1.325, elle est désactivée par défaut ; depuis la v2.1.345, elle n'a aucun effet en auto mode. Voir la section 9.8.

**Auto-compact** : Compaction automatique, qui démarre quand la conversation approche du seuil. Le seuil dépend de la *fenêtre d'auto-compact* : 400 000 tokens par défaut sur les modèles à 1M natif. Elle se change avec `/autocompact`, avec l'option `--autocompact` ou avec `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ; la valeur est enregistrée pour chaque modèle. `DISABLE_AUTO_COMPACT=1` désactive la compaction automatique et laisse `/compact` disponible. Voir la section 8.5.

**Auto Memory** : Mémoire persistante que Claude écrit de lui-même pendant les sessions : corrections, préférences, découvertes sur le projet. Le `CLAUDE.md`, lui, c'est vous qui l'écrivez. Elle se trouve dans `~/.claude/projects/<project>/memory/`, avec un index (`MEMORY.md`) et des fichiers thématiques chargés au besoin. Elle se gère avec `/memory`. Voir la section 7.7.

**Auto mode** : Mode de permission dans lequel un second modèle, le classificateur, examine les actions à votre place et bloque celles qui sont risquées. Les lectures et les modifications dans le répertoire de travail passent en général sans examen. Depuis la v2.1.284, les sessions interactives démarrent dans ce mode si vous n'avez rien réglé d'autre. Il se désactive avec `disableAutoMode`. Il réduit les confirmations, il ne garantit pas la sécurité. Voir la [section 9.5](09-securite.md#95-les-modes-dangereux).

**Boucle agentique (agentic loop)** : La répétition de trois étapes, collecte du contexte, action par les outils et vérification du résultat, jusqu'à ce que la tâche soit terminée. C'est le moteur de tout harness. Voir la section 1.6.

**Chain of Thought (CoT)** : Technique de prompt engineering qui demande au modèle de raisonner étape par étape avant de répondre. Elle aide dans les tâches en plusieurs phases, comme le débogage et les décisions d'architecture. Sur les modèles dont le thinking est toujours actif, mieux vaut d'abord augmenter l'effort. Voir le chapitre 6.

**Checkpoint et rewind** : À chaque prompt qui lance un tour, Claude Code sauvegarde les fichiers modifiés par ses outils d'édition. Avec `/rewind` (alias `/checkpoint` et `/undo`) ou `Esc Esc` sur une saisie vide, vous restaurez le code, la conversation ou les deux. Les fichiers touchés uniquement par des commandes Bash ne sont pas suivis : Git reste nécessaire. Voir les sections 4.5 et 15.9.

**Classificateur** : Modèle séparé qui, en auto mode, examine les actions avant leur exécution. Il bloque celles qui dépassent la demande, touchent une infrastructure non reconnue ou semblent guidées par un contenu hostile. Après trois blocages d'affilée, ou vingt dans la session, l'auto mode se suspend et Claude Code recommence à demander confirmation. Voir la [section 9.5](09-securite.md#95-les-modes-dangereux).

**`.claude/rules/`** : Dossier de règles en Markdown, un sujet par fichier. Une règle sans frontmatter se charge au démarrage. Avec le champ `paths:`, elle n'entre dans le contexte que lorsque Claude travaille sur des fichiers correspondants. Les règles valables pour tous les projets vont dans `~/.claude/rules/`. Voir la section 7.5.

**CLAUDE.md** : Fichier Markdown avec le contexte persistant du projet : stack, conventions, commandes, règles. Claude Code le lit à chaque session. Voir le chapitre 7.

**CLI (Command Line Interface)** : Interface en ligne de commande. L'outil `claude` s'utilise depuis le terminal plutôt que depuis le navigateur.

**Cloud scheduled task (ex-routine)** : Configuration enregistrée avec un prompt, un dépôt et des connecteurs, qui tourne sur l'infrastructure cloud d'Anthropic même quand l'ordinateur est éteint. Elle démarre à heure fixe, via l'API ou sur des événements GitHub. Elle se crée avec `/schedule` (alias `/routines`), depuis l'application Desktop ou depuis claude.ai/code/routines. Elle travaille en général en auto mode et agit en votre nom. Elle est en research preview. Voir la section 15.13.

**Code Mode** : Mode expérimental, désactivé par défaut, dans lequel Claude écrit du code JavaScript qui appelle plusieurs outils en une seule étape (depuis la v2.1.323). Voir la section 16.2.

**Commande slash** : Commande qui commence par `/` dans une session, comme `/init` ou `/compact`. Les options de lancement commencent, elles, par `--`. Voir le chapitre 4.

**Compaction** : Remplacement de l'historique par un résumé qui conserve les décisions et le contexte essentiels. Elle se lance avec `/compact`, en indiquant si besoin ce qu'il faut conserver. Sinon, elle démarre toute seule (voir les entrées Auto-compact et Idle compaction). Voir la [section 8.5](08-contexte.md#85-la-compression-compact-et-clear).

**Context engineering** : Travail sur *quelles* informations mettre dans la fenêtre à chaque tour : system prompt, outils, fichiers lus, historique, mémoire. Le prompt engineering, lui, s'occupe de *comment* formuler la demande. Dans Claude Code, il passe par `CLAUDE.md`, l'Auto Memory, la compaction et les subagents. Voir les sections 1.7 et 6.4.4 et le chapitre 8.

**Effort** : Niveau d'engagement du modèle dans le raisonnement et dans l'usage des outils : `low`, `medium`, `high`, `xhigh`, `max`, selon le modèle. Il se règle avec `/effort`, avec `--effort` ou, pour la seule session en cours, avec `Shift+↑` et `Shift+↓`. Le niveau est enregistré pour chaque modèle. Voir la section 4.5.

**Extended thinking** : Raisonnement que le modèle mène dans un bloc séparé avant de répondre. Il est toujours actif sur Fable, sur Haiku 5.5 et, à partir de la version 5.5, sur Opus et Sonnet. Il se règle avec l'effort ou, pour un seul tour, avec le mot `ultrathink`, qui le porte à `xhigh`. Pour en lire les résumés, réglez `showThinkingSummaries: true`. Voir le chapitre 6.

**Few-shot prompting** : Technique qui enseigne un style ou un format avec deux exemples ou plus avant la demande. Elle est utile quand le résultat est difficile à décrire avec des mots. Voir le chapitre 6.

**Garde-fou** : Contrainte qui vit *en dehors* du modèle et limite ses actions, quoi que le modèle décide. Dans Claude Code, il y a cinq couches : sandbox, permissions, hooks, modes de permission et revue humaine. Le principe commun est que le générateur ne se valide pas lui-même. Voir la section 9.1.

**Goal (`/goal`)** : Commande qui fixe une condition d'achèvement. Claude travaille, tour après tour, jusqu'à ce qu'un évaluateur (en général Haiku) la juge atteinte ou impossible. C'est la forme la plus simple de loop engineering. Voir la section 15.12.

**Graph engineering** : Terme apparu en juillet 2026 et employé dans plusieurs acceptions. Dans ce livre, il désigne la conception d'un réseau d'agents et de boucles qui se contrôlent mutuellement : qui vérifie qui, et où une personne intervient. Voir la section 1.7.

**Handoff** : Passage de relais entre sessions, agents ou personnes, avec un document qui résume le travail. C'est aussi le nom de la skill de Matt Pocock qui rédige ce document. Voir la [section 10.3.6](10-skills.md#1036-mattpocockskills).

**Harness (agentic harness)** : Le logiciel autour du modèle qui fournit les outils, exécute les appels, applique les permissions et gère le contexte. Claude Code, OpenAI Codex et OpenCode sont des harness. Voir la section 1.6 et le chapitre 16.

**Harness engineering** : Travail sur l'environnement de l'agent (outils, permissions, vérifications, instructions) pour qu'une erreur commise une fois ne se répète pas. Le terme se répand en février 2026. Voir les sections 1.6 et 1.7.

**Headless mode** : Exécution non interactive avec l'option `-p` : Claude reçoit un prompt, produit la sortie et quitte. On l'utilise en CI/CD et dans les scripts. Voir la section 15.7.

**Hook** : Action qui se déclenche toute seule sur un événement de Claude Code, comme `PreToolUse` ou `SessionStart`. Ce peut être une commande, une requête HTTP, un prompt, un subagent ou un outil MCP. Il sert à valider, journaliser, ajouter du contexte ou bloquer. Si un hook tombe en panne, l'action passe en général : pour la bloquer, il faut `"onFailure": "block"`. Les hooks d'un Mod sont autre chose (section 14.8). Voir le chapitre 13.

**Hope coding** : Lancer des demandes génériques à l'IA en espérant qu'elle devine, sans donner de contexte, de contraintes ni de format. Voir le chapitre 6.

**IDE avec agent** : Éditeur de code avec un agent intégré, comme Copilot dans VS Code, Grok Build (l'ex-Cursor) et Devin Desktop (l'ex-Windsurf). Voir la section 1.2.

**Idle compaction (compaction au repos)** : Compaction qui se déclenche quand une conversation de plus de 200 000 tokens reste inactive pendant près d'une heure, avant que le cache n'expire. Elle est active par défaut et se désactive depuis `/config`. Voir la section 8.5.

**JSON-RPC** : Protocole textuel, fondé sur JSON, pour les appels de procédures distantes. MCP l'utilise pour tous les messages entre client et serveur.

**Loop engineering** : Conception d'une boucle qui travaille sans vous à chaque tour : ce qui la lance, quel prompt suit, quelle condition vérifiable l'arrête. Dans Claude Code, les briques sont `/loop`, `/schedule`, les workflows dynamiques et `/goal`. Voir la section 1.7.

**LSP (Language Server Protocol)** : Protocole par lequel les éditeurs reçoivent les diagnostics, les définitions et les références du code. Dans Claude Code, `LSP` est aussi l'outil qui donne à Claude les mêmes informations. Un plugin peut inclure des serveurs LSP dans le fichier `.lsp.json`. Voir les sections 1.6 et 14.1.

**Managed settings** : Paramètres distribués par l'organisation, avec la priorité la plus haute : ni les utilisateurs, ni les projets, ni les options ne peuvent passer outre. Certaines clés, comme `allowManagedPermissionRulesOnly`, n'ont d'effet que depuis là. Voir la section 9.8.

**Marketplace** : Index de plugins installables, en général un dépôt Git, qui s'enregistre avec `/plugin marketplace add`. Celui d'Anthropic, officiel, est `claude-plugins-official`, déjà enregistré ; `claude-community` et `claude-code-plugins` sont dépréciés. Il existe aussi des marketplaces tiers, qu'Anthropic ne vérifie pas, et des marketplaces privés. Voir la [section 14.4](14-plugins.md#144-les-marketplaces-de-plugins).

**MAX_THINKING_TOKENS** : Variable d'environnement qui fixe un budget de tokens pour le thinking. Les modèles récents utilisent le raisonnement adaptatif et ignorent les valeurs différentes de zéro : pour eux, c'est l'effort que l'on règle. Voir la [section 8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation).

**MCP (Model Context Protocol)** : Protocole ouvert, publié par Anthropic en novembre 2024, qui relie une application d'IA (host) à des données et à des outils externes. Il est client-serveur et fondé sur JSON-RPC 2.0. Les serveurs locaux communiquent via stdio, les serveurs distants via Streamable HTTP. Les primitives sont au nombre de trois : tools, resources et prompts. Voir le chapitre 11.

**MCP server** : Processus qui expose des outils, des ressources ou des prompts à un host compatible, écrit dans un langage pour lequel il existe un SDK. Il est en général local pour l'usage personnel et distant pour les équipes. Voir le chapitre 11.

**MCP tool** : Fonction exposée par un serveur MCP, avec un nom, une description et un schéma JSON des arguments. C'est la primitive la plus utilisée. Voir la section 11.2.

**MEMORY.md** : Index de l'Auto Memory d'un projet. Au démarrage, Claude Code en lit les 200 premières lignes, ou 25 Ko. Les fichiers thématiques qu'il liste ne se chargent qu'au besoin. Voir la section 7.10.

**Méta-prompting** : Demander à l'IA d'écrire le prompt à utiliser dans une session ultérieure. C'est utile pour les tâches nouvelles ou complexes. Voir le chapitre 6.

**Mod** : Plugin avec un module JavaScript ou TypeScript exécuté à l'intérieur de Claude Code (depuis la v2.1.287). Il peut observer, réécrire ou prendre en charge les événements, et ajouter des panneaux, des bandeaux et des commandes. Il tourne avec vos permissions, sans sandbox, et peut approuver un appel avant que la question ne vous soit posée. Voir la section 14.8.

**Native installer** : Méthode d'installation officielle : une commande `curl` ou PowerShell, sans Node.js, avec mise à jour automatique. Voir le chapitre 2.

**OAuth** : Protocole d'authentification utilisé au premier lancement de `claude` : le navigateur s'ouvre, vous vous connectez avec votre compte et la session reste valide. Beaucoup de serveurs MCP distants l'utilisent aussi.

**Panel d'experts (table ronde)** : Technique de prompt engineering qui simule une discussion entre experts aux points de vue différents. Elle sert à faire ressortir les compromis d'une décision, plus qu'à obtenir une synthèse. Voir la section 6.4.3.

**Permission mode** : Mode qui détermine combien de confirmations demande Claude Code. Il y en a six : `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` et `bypassPermissions`. On en change avec `Shift+Tab`, avec `--permission-mode` ou avec le paramètre `defaultMode`. Voir la [section 9.1](09-securite.md#91-les-garde-fous-de-claude-code-la-défense-en-profondeur) et la [section 9.5](09-securite.md#95-les-modes-dangereux).

**Plan Mode** : Mode dans lequel Claude explore le projet et propose un plan. Les modifications de fichiers restent bloquées tant que vous ne l'approuvez pas, mais une commande shell peut encore en modifier. Il s'active avec `/plan` ou avec `Shift+Tab`. Voir le chapitre 5.

**Plugin** : Paquet qui réunit des skills, des subagents, des commandes, des hooks, des serveurs MCP et LSP. Il s'installe depuis un marketplace avec `/plugin install` ou `claude plugin install`. Voir le chapitre 14 et l'entrée Mod.

**PostToolUse** : Événement de hook qui se déclenche **après** l'exécution d'un outil. Il ne peut pas annuler l'action, mais il peut la journaliser, raccourcir la sortie ou lancer d'autres opérations, comme un lint. Voir les exemples B, C et F dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**PreCompact** : Événement de hook qui se déclenche **avant** la compaction, manuelle ou automatique. Il peut sauvegarder le transcript ou bloquer l'opération. Voir l'Exemple E dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**PreSkillShellCommand** : Événement de hook qui se déclenche avant les commandes shell intégrées à une skill (v2.1.332). `PreToolUse` ne les voit pas : pour arrêter les commandes dangereuses, il faut les deux. Voir la [section 13.3](13-hooks.md#133-les-événements-du-cycle-de-vie).

**PreToolUse** : Événement de hook qui se déclenche **avant** l'exécution d'un outil. Il peut la bloquer (exit 2, avec le motif sur stderr) ou modifier les arguments de l'outil. C'est le plus utilisé pour les règles de sécurité, mais pas le seul qui bloque : voir le tableau de la [section 13.3](13-hooks.md#133-les-événements-du-cycle-de-vie).

**Prompt cache** : Mécanisme qui conserve d'un tour à l'autre la partie initiale et inchangée du prompt. La relire coûte en général 10 % du prix d'entrée, et encore moins sur les modèles les plus récents. Il dure 5 minutes ou une heure, selon le type d'accès et le paramètre `promptCacheTtl`. Voir la [section 8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation).

**Prompt engineering** : Travail sur la formulation des demandes à un modèle. Les ingrédients sont au nombre de quatre (contexte, tâche, contraintes, format de sortie), plus le rôle, facultatif. Voir le chapitre 6.

**Prompt injection** : Attaque dans laquelle des instructions malveillantes, cachées dans des fichiers, des commentaires ou des réponses de services externes, cherchent à manipuler l'IA. Voir la [section 9.6](09-securite.md#96-prompt-injection).

**Remote Control** : Fonctionnalité qui relie claude.ai/code ou l'application mobile à une session qui continue de tourner sur votre machine. Elle se lance avec `claude remote-control`, `claude --remote-control` ou `/remote-control`. Il faut un abonnement et l'ordinateur allumé. Voir la section 15.13.

**REPL (Read-Eval-Print Loop)** : Boucle interactive dans laquelle vous écrivez, puis le programme exécute et affiche le résultat. La session de Claude Code fonctionne ainsi.

**REVIEW.md** : Fichier avec les règles de review de l'équipe, à la racine du dépôt. C'est `/code-review` qui le lit, dans la version présente sur la branche par défaut d'`origin`. Voir la section 4.5.

**Sandbox** : Restrictions imposées par le système d'exploitation aux commandes shell et à leurs processus enfants : quels fichiers ils peuvent écrire, quels domaines ils peuvent joindre. Elle est désactivée tant que vous ne l'activez pas avec `/sandbox`. Elle utilise Seatbelt sous macOS et bubblewrap sous Linux et WSL2 ; elle n'existe pas sous Windows natif. Depuis la v2.1.341, elle masque aussi les identifiants les plus courants. Elle limite les dégâts d'une erreur, mais ce n'est pas une frontière de sécurité. Voir la section 9.8.

**Session** : Conversation avec Claude Code, avec son propre contexte et son propre historique. Elle peut se reprendre même après un redémarrage.

**Session cloud** : Session qui tourne sur une machine virtuelle d'Anthropic et se poursuit même portable fermé. Elle travaille sur un clone du dépôt GitHub ; dans certains cas, `claude --cloud` envoie une copie du dépôt local. Avec `claude --teleport`, vous la ramenez dans le terminal. Voir la section 15.13.

**SessionStart** : Événement de hook qui se déclenche au démarrage ou à la reprise d'une session, et après `/clear` ou une compaction. Il sert à ajouter du contexte, comme la branche courante. Voir l'Exemple D dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**`/ship` et `/steward`** : Skills intégrées qui mènent une pull request à son terme. `/ship` l'ouvre, la relit et corrige la CI et les commentaires ; `/steward` surveille une pull request déjà ouverte. Le merge vous revient. Voir la section 15.13.

**Skill** : Dossier avec un fichier `SKILL.md` et d'éventuelles ressources. Claude la charge quand la description correspond à la tâche, ou vous la lancez vous-même avec `/nom-skill`. Les *skills intégrées*, comme `/code-review` et `/loop`, sont livrées avec Claude Code. D'autres viennent de plugins et de serveurs MCP. Voir le chapitre 10.

**Streamable HTTP** : Transport MCP pour les serveurs distants. Chaque message est un POST vers un endpoint unique ; la réponse est un objet JSON ou un flux SSE. Dans Claude Code, il s'enregistre avec `--transport http`. L'ancien HTTP+SSE est déprécié. Voir la section 11.2.

**Subagent** : Instance de Claude avec un contexte séparé, lancée avec l'outil `Agent` pour une recherche ou une tâche précise. Elle ne renvoie à la session principale qu'un résumé. Par défaut, elle travaille en arrière-plan. Voir le chapitre 12.

**Token** : Unité de mesure du texte pour un modèle : environ 2,5 caractères en anglais avec les modèles à partir d'Opus 4.7, un peu plus avec les précédents. Les coûts de l'API se calculent sur les tokens d'entrée et de sortie.

**Tool search** : Mécanisme, actif par défaut, qui ne charge au démarrage que les noms des outils MCP. Claude récupère le schéma complet avec `ToolSearch` quand il en a besoin. Il se règle avec `ENABLE_TOOL_SEARCH` et avec le champ `alwaysLoad`. Voir la section 11.7.

**Tool use** : Le mécanisme de l'API par lequel le modèle demande l'exécution d'un outil (bloc `tool_use`) et en reçoit le résultat (bloc `tool_result`). Voir la section 1.6.

**Transcript** : Le journal complet d'une session : messages, réponses et sorties des outils. La compaction le remplace, dans le contexte, par un résumé ; un hook `PreCompact` peut en sauvegarder une copie avant. Voir l'Exemple E dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**UserPromptSubmit** : Événement de hook qui se déclenche quand vous envoyez un message. Il peut ajouter du contexte ou bloquer le prompt avant qu'il n'arrive au modèle. Voir la [section 13.3](13-hooks.md#133-les-événements-du-cycle-de-vie).

**Vibe coding** : Style de développement dans lequel vous décrivez avec des mots ce que doit faire le programme et l'IA écrit le code. Voir la section 1.7.

**Workflow dynamique et Ultracode** : Script que Claude écrit et exécute en arrière-plan pour faire travailler en parallèle des dizaines de subagents. Il se lance avec le mot `ultracode` dans un prompt, avec l'interrupteur Ultracode de `/effort` ou avec des commandes prêtes à l'emploi comme `/deep-research`. `/workflows` en montre l'avancement. Il consomme beaucoup plus de tokens qu'une conversation normale. Voir la section 15.11.

**Workspace trust** : Demande par laquelle une session interactive vous interroge sur la confiance à accorder à un nouveau dossier. Si vous acceptez, les hooks et les paramètres du dépôt peuvent exécuter des commandes sur votre ordinateur. Avec `-p`, la demande n'apparaît pas. Voir la [section 9.6](09-securite.md#96-prompt-injection).

**Worktree** : Checkout séparé d'un dépôt Git, sur sa propre branche. `claude -w <nom>` démarre une session dans un worktree : ainsi, plusieurs sessions parallèles n'écrasent pas mutuellement leurs fichiers. Voir la section 15.13.

**WSL2 (Windows Subsystem for Linux)** : Environnement Linux intégré à Windows 10 et 11. Sous Windows, il est nécessaire pour utiliser la sandbox. Voir le chapitre 2.

---

> ← [Postface](postface.md) | [Sommaire](README.md) | [Annexe B — Sources](annexe-b-sources.md) →
