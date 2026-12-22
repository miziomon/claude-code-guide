# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Postface](postface.md) | [Sommaire](README.md) | [Annexe B — Sources](annexe-b-sources.md) →

---

## Annexe A — Glossaire

Termes récurrents dans le guide et dans l'écosystème Claude Code, utiles comme référence rapide.


**Agent (agentique)** : Système d'IA capable d'exécuter des actions dans le monde réel (commandes, modifications de fichiers, appels d'API), et pas seulement de produire du texte. Claude Code est un agent, contrairement au chat classique. Concrètement, un agent est le modèle plus le harness qui l'entoure (voir l'entrée Harness).

**Agent SDK** : Bibliothèque Python et TypeScript qui expose la même boucle agentique que Claude Code (outils, permissions, sessions, hooks) pour intégrer un agent dans sa propre application. Avec un abonnement Claude, le SDK consomme les limites du forfait comme la CLI ; l'obligation de clé API pour les produits destinés à des tiers, annoncée au printemps 2026, est suspendue depuis le 15 juin 2026, et depuis le 7 octobre 2026 Max et Team incluent des crédits API mensuels utilisables aussi sur le SDK. Voir la section 15.13.

**Agent Teams** : Fonctionnalité expérimentale de Claude Code (elle demande la variable d'environnement `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) dans laquelle plusieurs instances indépendantes de Claude tournent en concurrence sur des sessions séparées, coordonnées par une liste de tâches partagée et par une boîte aux lettres où les teammates s'écrivent directement. Depuis la v2.1.178, chaque session a une seule équipe implicite, à laquelle Claude ajoute un teammate quand il appelle l'outil `Agent` avec un paramètre `name`. À distinguer des subagents, qui ne rendent compte qu'à l'agent qui les a lancés. Voir la section 12.7.

**Agent view** : Écran ouvert par `claude agents` qui rassemble les sessions en arrière-plan, réparties entre celles qui travaillent, celles qui attendent une réponse et celles qui sont terminées ; de là on lance de nouvelles sessions et on se rattache aux sessions existantes. Voir la section 15.13.

**Agentic engineering** : Étiquette générale proposée par Andrej Karpathy en février 2026 pour le travail de ceux qui orchestrent et supervisent des agents au lieu d'écrire le code ; elle englobe harness, loop et graph engineering. À ne pas confondre avec le vibe coding, qui est un style. Voir la section 1.7.

**AGENTS.md** : Fichier d'instructions persistantes pour les agents de code, lu par OpenAI Codex et par OpenCode. Claude Code le lit depuis la v2.1.277, mais seulement en l'absence de `CLAUDE.md`. Voir le chapitre 16.

**Auto-compact** : Compaction automatique de la conversation quand elle approche de la limite de la fenêtre de contexte, avec le même mécanisme que `/compact`. Le seuil se règle avec `/autocompact` (enregistré comme `autoCompactWindow`), avec l'option `--autocompact` ou avec `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ; `DISABLE_AUTO_COMPACT=1` la désactive en laissant `/compact` disponible. Voir la section 8.5.

**Auto Memory** : Mémoire persistante que Claude Code alimente de lui-même au fil des sessions (introduite dans la v2.1.32, gérable avec `/memory` depuis la v2.1.59). À la différence de `CLAUDE.md`, écrit par l'utilisateur, l'Auto Memory est écrite par le modèle : elle accumule apprentissages, patterns et corrections récurrentes du projet. Elle vit dans `~/.claude/projects/<project>/memory/` et s'organise en un index (`MEMORY.md`) plus des fichiers thématiques chargés à la demande.

**Auto mode** : Permission mode dans lequel un modèle séparé, le classificateur, révise les actions avant leur exécution et bloque celles qui dépassent la demande ou semblent risquées, tandis que les lectures et les modifications dans le répertoire de travail passent sans demande de confirmation. Depuis la v2.1.284, c'est le mode dans lequel démarrent les sessions interactives quand aucun paramètre n'en choisit un autre ; il se désactive avec `disableAutoMode`. Il réduit les demandes de confirmation, il ne garantit pas la sécurité. Voir la [section 9.5](09-securite.md#95-les-modes-dangereux), qui décrit aussi l'auto mode.

**Chain of Thought (CoT)** : Technique de prompt engineering qui demande explicitement au modèle de « raisonner étape par étape » avant de répondre, au lieu de produire directement la conclusion. Elle force l'explicitation des étapes logiques et améliore la précision sur les tâches complexes (débogage, décisions d'architecture, problèmes en plusieurs phases).

**Checkpoint et rewind** : Filet de sécurité de Claude Code : à chaque prompt, un checkpoint des fichiers modifiés par les outils d'édition est enregistré, et `/rewind` (alias `/checkpoint` et `/undo`) ou `Esc Esc` sur une saisie vide restaurent le code, la conversation ou les deux. Il ne suit pas les modifications faites par des commandes Bash et ne remplace pas le contrôle de version. Voir les sections 4.5 et 15.9.

**Boucle agentique (agentic loop)** : La répétition de la collecte du contexte, de l'action par les outils et de la vérification du résultat, jusqu'à ce que la tâche soit terminée. C'est le moteur de tout harness. Voir la section 1.6.

**Classificateur** : Modèle séparé qui, en auto mode, révise chaque action avant son exécution et bloque celles qui dépassent la demande, touchent une infrastructure non reconnue ou semblent guidées par un contenu hostile lu pendant le travail. Il ne voit pas les résultats des outils ; après trois blocages d'affilée ou vingt dans la session, l'auto mode se suspend et Claude Code revient à demander confirmation. Voir la [section 9.5](09-securite.md#95-les-modes-dangereux).

**`.claude/rules/`** : Dossier de règles modulaires en Markdown, un sujet par fichier, exploré récursivement. Une règle sans frontmatter se charge au démarrage comme `.claude/CLAUDE.md` ; avec le champ `paths:`, elle n'entre dans le contexte que lorsque Claude travaille sur des fichiers correspondants. Les règles personnelles valables pour tous les projets vont dans `~/.claude/rules/`. Voir la section 7.5.

**CLAUDE.md** : Fichier Markdown à la racine du projet qui contient le contexte persistant : stack, conventions, commandes, règles. Lu automatiquement à chaque session.

**CLI (Command Line Interface)** : Interface en ligne de commande. L'outil `claude` s'utilise depuis le terminal plutôt que depuis le navigateur.

**Compaction** : Remplacement de l'historique de la conversation par un résumé qui conserve les décisions et le contexte clés, de façon à libérer la fenêtre sans perdre le fil. Elle se lance à la main avec `/compact`, éventuellement avec une indication sur ce qu'il faut privilégier, ou se déclenche toute seule près de la limite (voir l'entrée Auto-compact). Voir la [section 8.5](08-contexte.md#85-la-compression-compact-et-clear).

**Context engineering** : Discipline qu'Anthropic définit comme l'ensemble des stratégies pour sélectionner et maintenir l'ensemble optimal de tokens pendant l'inférence : non pas *comment* formuler la demande, mais *quelles* informations (system prompt, outils, fichiers lus, historique, mémoire) mettre dans la fenêtre à chaque tour. Le terme s'impose en juin 2025 ; dans Claude Code il se concrétise dans `CLAUDE.md`, l'Auto Memory, la compaction et la délégation aux subagents. Voir les sections 1.7 et 6.4.4 et le chapitre 8.

**Effort** : Niveau d'engagement du modèle dans le raisonnement et dans l'usage des outils (`low`, `medium`, `high`, `xhigh`, `max`, selon le modèle), qui arbitre entre vitesse, coût et profondeur. Il se règle avec `/effort` ou avec l'option `--effort` ; depuis la v2.1.251, le niveau est enregistré pour chaque modèle. Sur les modèles récents, il remplace `MAX_THINKING_TOKENS` comme levier principal. Voir la section 4.5.

**Extended thinking** : Raisonnement que le modèle mène dans un bloc séparé avant de répondre, la version native du Chain of Thought. Sur Opus 5.5, Sonnet 5.5, Haiku 5.5 et sur les modèles Fable, il est toujours actif et ne peut pas être désactivé ; dans Claude Code on le pilote avec l'effort (`/effort`) et, pour le seul tour courant, avec le mot-clé `ultrathink`, tandis que `Ctrl+O` déploie le raisonnement dans l'interface. Voir la [section 6.6](06-prompt-engineering.md#66-les-modèles-de-génération-5-ce-quil-faut-retirer-des-prompts-et-ce-quil-faut-ajouter).

**Few-shot prompting** : Technique qui enseigne le style ou le format souhaité en fournissant deux exemples ou plus avant la demande proprement dite. Particulièrement efficace pour la cohérence de ton (FAQ, microcopy) et la reproduction de formats structurés difficiles à décrire avec des mots.

**Goal (`/goal`)** : Commande qui fixe une condition d'achèvement : Claude continue à travailler, tour après tour, jusqu'à ce qu'un évaluateur (en général Haiku) la juge atteinte ou impossible. C'est la forme la plus simple de loop engineering. Voir la section 15.12.

**Graph engineering** : Terme apparu en juillet 2026, encore fragile et employé dans plusieurs acceptions. Dans ce livre, il désigne la conception d'un réseau d'agents et de boucles qui se contrôlent mutuellement, où l'on décide qui vérifie qui et à quel endroit un être humain intervient. Voir la section 1.7.

**Garde-fou** : Contrainte déterministe qui vit *en dehors* du modèle et limite les actions de Claude indépendamment de ce que le modèle « décide ». Ce n'est pas une suggestion dans le system prompt (facultative) : c'est une barrière en aval de la décision. Dans Claude Code, les garde-fous s'empilent sur quatre niveaux : permissions déclaratives (`settings.json`), hooks programmatiques (`PreToolUse`), modes d'exécution (Plan Mode, `--dangerously-skip-permissions`) et revue humaine. Le principe commun : le générateur ne se valide pas lui-même. Voir le chapitre 9 pour le traitement complet.

**Harness (agentic harness)** : La couche logicielle autour du modèle qui fournit les outils, exécute les appels, applique les permissions et gère le contexte, transformant le modèle en agent opérationnel. Claude Code, OpenAI Codex et OpenCode sont des harness. Voir la section 1.6 et le chapitre 16.

**Harness engineering** : Travail sur l'environnement dans lequel opère l'agent (outils, permissions, vérifications, instructions persistantes) pour qu'une erreur commise une fois ne se répète pas. Le terme se consolide en février 2026, avec Mitchell Hashimoto et avec un compte rendu d'OpenAI. Voir les sections 1.6 et 1.7.

**Headless mode** : Exécution non interactive via l'option `-p`. Claude reçoit un prompt, produit une sortie, quitte. Utilisée pour la CI/CD et les automatisations.

**Hook** : Script (bash, HTTP, prompt, agent ou outil MCP) configuré dans `settings.json` qui intercepte les événements du cycle de vie de Claude Code : `PreToolUse`, `PostToolUse`, `SessionStart`, `UserPromptSubmit` et d'autres. Utilisé pour valider, journaliser, injecter du contexte ou bloquer des opérations. Différent du Subagent (il exécute un travail délégué) et de la Skill (elle enrichit le contexte de l'agent principal) : un Hook agit **autour** de l'agent principal sans en faire partie. Pour le traitement complet, voir le chapitre 13. À ne pas confondre avec les hooks d'un Mod, des fonctions exécutées à l'intérieur de Claude Code (section 14.8).

**Hope coding** : Antipattern du prompt engineering : lancer des demandes génériques à l'IA « en espérant » qu'elle devine ce que nous voulions, sans préciser contexte, contraintes ni format de sortie. Il produit des résultats aléatoires et s'oppose au *Vibe coding conscient* (voir l'entrée Vibe coding) fondé sur des prompts structurés.

**JSON-RPC** : Protocole de communication textuel (fondé sur JSON) pour les appels de procédures distantes. C'est la couche de base sur laquelle MCP emballe tous ses messages entre client et serveur. Il définit requête, réponse et notification avec un format standardisé.

**Loop engineering** : Conception de la boucle qui travaille sans intervention humaine tour par tour : le déclencheur, la génération du prompt suivant et une condition d'arrêt vérifiable par une machine. Le nom se répand en juin 2026 avec un article d'Addy Osmani ; dans Claude Code, les briques sont `/loop`, `/schedule`, les workflows dynamiques et `/goal`. Voir la section 1.7.

**LSP (Language Server Protocol)** : Protocole par lequel les éditeurs obtiennent d'un language server les diagnostics, les définitions et les références du code. Dans Claude Code, `LSP` est aussi le nom de l'outil de lecture qui offre à Claude les mêmes informations, et un plugin peut embarquer des serveurs LSP déclarés dans `.lsp.json`. Voir la [section 1.6](01-claude-code.md#16-modèle-et-harness-ce-qui-transforme-un-modèle-en-agent) et la [section 14.1](14-plugins.md#141-les-mécanismes-dextension-de-claude-code-une-carte).

**Managed settings** : Paramètres distribués par l'organisation (fichier `managed-settings.json` système, profils MDM ou politiques, server-managed settings depuis la console de claude.ai) avec la priorité la plus haute, qu'aucun utilisateur, projet ou option ne peut contourner. Certaines clés, comme `allowManagedPermissionRulesOnly` ou `allowManagedHooksOnly`, n'ont d'effet que depuis là. Voir la section 9.8.

**Marketplace** : Index publié de plugins installables, en général un dépôt Git avec une structure attendue, qui s'enregistre avec `/plugin marketplace add`. Il en existe trois d'Anthropic (l'officiel `claude-plugins-official`, ajouté de lui-même au premier lancement, le communautaire et celui de démonstration), des marketplaces tiers non revus par Anthropic et des marketplaces privés d'organisation. Voir la [section 14.4](14-plugins.md#144-les-marketplaces-de-plugins).

**MAX_THINKING_TOKENS** : Variable d'environnement qui fixe un budget de tokens pour l'extended thinking. Ce n'est plus le levier principal pour contenir les tokens de sortie : Fable, Sonnet 5 et suivants, Haiku 5.5 et Opus 4.7 et suivants utilisent toujours le raisonnement adaptatif et ignorent les valeurs différentes de zéro, et sur Opus 5.5, Sonnet 5.5, Haiku 5.5 et Fable même `0` n'éteint pas le thinking. Sur ces modèles, on règle l'effort avec `/effort` (voir l'entrée Effort). Voir la [section 8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation).

**MCP (Model Context Protocol)** : Protocole ouvert, passé en open source par Anthropic en novembre 2024, qui standardise la façon dont une application d'IA (host) se connecte à des sources de données et à des outils externes. Modèle client-serveur fondé sur JSON-RPC 2.0 ; transport via stdio (local) ou Streamable HTTP (distant), tandis que l'ancien HTTP+SSE est déprécié. La révision courante de la spécification, 2026-07-28, rend le protocole stateless et supprime le handshake `initialize`. Trois primitives : tools, resources, prompts. Voir le chapitre 11 pour le traitement complet.

**MCP server** : Processus qui implémente le protocole MCP et expose une ou plusieurs fonctionnalités (tools, resources, prompts) à un host d'IA compatible. Il peut être écrit dans n'importe quel langage pour lequel existe un SDK (Python, TypeScript, Java, C#, Rust, Kotlin, Swift). Typiquement local (stdio) pour les intégrations personnelles, hébergé (Streamable HTTP) pour les intégrations d'équipe.

**MCP tool** : L'une des trois primitives d'un serveur MCP : fonction appelable exposée par un serveur. Elle a un nom, une description textuelle lisible par l'IA, un schéma JSON des arguments. Quand le modèle décide de l'appeler, le host envoie une requête `tools/call` JSON-RPC au serveur. C'est la primitive la plus utilisée dans les serveurs MCP personnalisés.

**MEMORY.md** : Fichier index de l'Auto Memory d'un projet, situé dans `~/.claude/projects/<project>/memory/`. Chargé à chaque session (limite d'environ 200 lignes, environ 25 Ko), il liste et décrit les fichiers thématiques du dossier, qui sont ensuite chargés à la demande quand leur contenu est pertinent.

**Méta-prompting** : Technique de prompt engineering qui consiste à demander à l'IA elle-même d'écrire le prompt à utiliser dans une session ultérieure. Pattern : le modèle, dans le rôle d'« Expert Prompt Engineer », analyse des spécifications brutes, pose des questions de clarification, produit un prompt final structuré. Utile pour les tâches nouvelles ou complexes qui méritent une formalisation.

**Mod** : Plugin qui contient un module JavaScript ou TypeScript exécuté à l'intérieur du processus de Claude Code (depuis la v2.1.287). Ses fonctions, appelées hooks comme celles des paramètres mais différentes d'elles, reçoivent les événements (appels d'outils, prompts, dessin de l'interface) et peuvent les observer, les réécrire ou y répondre à leur place : elles ajoutent des panneaux, des bandeaux au-dessus du prompt et des commandes, redessinent des parties de l'interface, mais pas la demande de permission. Il tourne avec les permissions de l'utilisateur et sans sandbox. Voir la section 14.8.

**Native installer** : Méthode d'installation officielle introduite par Anthropic en 2025 : une commande `curl` ou `PowerShell` sans dépendance à Node.js, avec mise à jour automatique.

**OAuth** : Protocole d'authentification utilisé au premier lancement de `claude`. Il ouvre le navigateur, vous vous connectez avec votre compte Anthropic, la session persiste.

**Panel d'experts (table ronde)** : Technique de prompt engineering qui simule une discussion entre experts virtuels, chacun avec son point de vue et son domaine de compétence. Particulièrement précieuse pour explorer une idée, remettre en question ses convictions, choisir une stack ou mettre une architecture à l'épreuve : la valeur n'est pas dans la synthèse finale mais dans l'explicitation des compromis que chaque décision implique. Voir la section 6.4.3 pour le modèle de prompt complet.

**Permission mode** : Mode qui règle la quantité de confirmations que Claude Code demande avant d'agir. Il y en a six : `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` et `bypassPermissions` ; on en change avec `Shift+Tab`, avec l'option `--permission-mode` ou avec le paramètre `defaultMode`. Voir la [section 9.2](09-securite.md#92-le-système-de-permissions).

**Plan Mode** : Mode d'analyse seule dans lequel Claude lit le projet, peut lancer des commandes shell d'exploration et propose un plan, mais ne modifie aucun fichier tant que vous ne l'approuvez pas. Il s'active avec `/plan` ou en faisant défiler les modes de permission avec `Shift+Tab` (`default → acceptEdits → plan`, puis `bypassPermissions` et `auto` quand ils sont disponibles). Voir le chapitre 5.

**Plugin** : Paquet distribuable, installé depuis un marketplace avec `/plugin install` ou `claude plugin install`, qui regroupe plusieurs composants : skills, subagents, commandes, hooks, serveurs MCP et LSP, exécutables et paramètres par défaut. Pour les plugins dotés d'un module JavaScript ou TypeScript exécuté à l'intérieur de Claude Code, voir l'entrée Mod. Voir le chapitre 14.

**PostToolUse** : Événement du cycle de vie des hooks qui se déclenche **après** qu'un outil a terminé son exécution. À la différence de `PreToolUse`, il ne peut pas bloquer l'action (déjà accomplie), mais il peut journaliser les résultats, filtrer les sorties bruyantes avant qu'elles n'arrivent au modèle, ou déclencher des opérations de suivi (par exemple linting, journal d'audit). Voir les exemples B et F dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**PreCompact** : Événement du cycle de vie des hooks qui se déclenche immédiatement **avant** que la compaction `/compact` (automatique ou manuelle) ne comprime le transcript de la session. Il permet de sauvegarder le transcript complet avant que le résumé ne le remplace. Voir l'Exemple E dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**PreToolUse** : Événement du cycle de vie des hooks qui se déclenche **avant** qu'un outil ne soit exécuté. Il peut bloquer l'opération (exit 2 avec un message sur stderr) ou modifier les arguments. C'est le seul événement doté d'un vrai droit de veto : utilisé pour les règles de sécurité (par exemple le blocage de `rm -rf` sur des chemins critiques). Voir l'Exemple A dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**Prompt cache** : Mécanisme d'Anthropic qui conserve les préfixes stables du prompt (outils MCP, system prompt, messages initiaux) d'un tour à l'autre. Il réduit le coût des tokens d'entrée jusqu'à 90 % pour les blocs déjà en cache. Le cache dure 5 minutes ou une heure : Claude Code ne demande l'heure pour la conversation principale qu'avec un abonnement, dans la limite de l'usage inclus dans le forfait, et le TTL se choisit avec le paramètre `promptCacheTtl`. La hiérarchie des préfixes suit l'ordre : tools → system → messages. Son efficacité se lit sur la ligne Prompt cache de `/usage` (alias `/cost`). Voir la [section 8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation).

**Prompt engineering** : Discipline de la formulation de demandes efficaces pour un LLM. Elle s'articule en quatre ingrédients fondamentaux (contexte, tâche, contraintes, format de sortie) plus un facultatif (rôle). Sur les modèles de pointe de 2026, le « role prompting » est relégué au second plan au profit des contraintes structurelles et de l'usage de délimiteurs de type XML (`<contexte>`, `<tache>`, `<contraintes>`, `<format_sortie>`). Voir le chapitre 6 pour le traitement complet.

**Prompt injection** : Attaque dans laquelle des instructions malveillantes sont injectées dans des fichiers, des commentaires ou des réponses de services externes pour manipuler le comportement de l'IA.

**Remote Control** : Fonction qui relie claude.ai/code ou l'application mobile de Claude à une session qui continue de tourner sur votre machine, avec le système de fichiers, les serveurs MCP et la configuration locaux. Elle se lance avec `claude remote-control`, `claude --remote-control` ou `/remote-control` ; elle demande un abonnement et un ordinateur allumé. Voir la section 15.13.

**REPL (Read-Eval-Print Loop)** : Boucle interactive lire-exécuter-afficher. La session interactive de Claude Code est un REPL.

**Routine** : Configuration enregistrée (prompt, dépôt, connecteurs) qui tourne sur l'infrastructure cloud d'Anthropic selon une planification, via l'API ou en réponse à des événements GitHub, même ordinateur éteint. Elle se crée avec `/schedule`, depuis l'application Desktop ou depuis claude.ai/code/routines ; elle agit sans demande de permission et en votre nom. En research preview. Voir la section 15.13.

**Sandbox (du système d'exploitation)** : Isolation imposée par le système d'exploitation (Seatbelt sous macOS, bubblewrap sous Linux et WSL2 ; non disponible sous Windows natif) qui limite les fichiers accessibles en écriture et les domaines réseau joignables par les commandes des outils `Bash`, `PowerShell` et `Monitor` et par leurs processus enfants. Elle s'active avec `/sandbox` et se configure avec les clés `sandbox.*` des paramètres. Elle est distincte des règles de permission du harness, qui décident *si* une commande peut démarrer, pas *ce qu'elle* peut toucher une fois lancée. Voir la section 9.8.

**Session** : Conversation en cours avec Claude Code, persistante entre les redémarrages. Chaque session a son propre contexte et son propre historique.

**Session cloud** : Session de Claude Code qui tourne sur une machine virtuelle gérée par Anthropic, sur un clone du dépôt GitHub, et qui se poursuit même portable fermé. Elle se lance depuis claude.ai/code, depuis l'application mobile ou Desktop ou avec `claude --cloud "<task>"` (l'ancien `--remote` est un alias déprécié) ; `claude --teleport` la ramène dans le terminal. Voir la section 15.13.

**SessionStart** : Événement du cycle de vie des hooks qui se déclenche au démarrage d'une session (matcher `startup`) ou à la reprise d'une session existante (matcher `resume`). Typiquement utilisé pour injecter un contexte initial, des rappels dynamiques ou des états du système (branche courante, variables du projet). Voir l'Exemple D dans la [section 13.6](13-hooks.md#136-exemples-pratiques).

**Skill** : Module spécialisé (dossier avec un `SKILL.md` et d'éventuelles ressources) que Claude charge de lui-même quand la description correspond à la tâche, ou que l'on invoque explicitement avec `/nom-skill` : depuis la fusion des commandes personnalisées dans les skills, chaque skill est aussi une commande slash. Claude Code inclut quelques skills intégrées, comme `/code-review`, `/loop` et `/doctor`. Voir le chapitre 10.

**Commande slash** : Commande qui commence par `/` dans une session interactive (par exemple `/init`, `/compact`, `/plan`). À distinguer des options de lancement, qui commencent par `--`.

**Streamable HTTP** : Transport MCP pour les serveurs distants défini par la spécification 2026-07-28 : chaque message est un POST vers un endpoint unique, et la réponse arrive comme objet JSON ou comme flux SSE lié à cette requête. Dans Claude Code, il s'enregistre avec `--transport http`. Il remplace l'ancien HTTP+SSE, déprécié. Voir la section 11.2.

**Subagent** : Instance de Claude avec un contexte séparé, lancée par l'agent principal via l'outil `Agent` (renommé depuis `Task`) pour mener des recherches ou des tâches spécialisées sans « polluer » le contexte de la session principale, à laquelle elle renvoie un résumé. Depuis la v2.1.198, les subagents tournent en arrière-plan par défaut. Voir le chapitre 12.

**Token** : Unité de mesure du texte pour un LLM (environ 4 caractères en anglais, un peu moins en français). Les coûts de l'API se calculent en tokens d'entrée et de sortie. Claude Code consomme des tokens chaque fois qu'il lit un fichier, reçoit un prompt ou produit une réponse.

**Tool search** : Mécanisme actif par défaut qui diffère les définitions des outils MCP : au démarrage, seuls les noms des outils et les instructions des serveurs entrent dans le contexte, et Claude récupère le schéma complet avec l'outil `ToolSearch` seulement quand il en a besoin. Il se règle avec la variable `ENABLE_TOOL_SEARCH` et avec le champ `alwaysLoad`. Voir la section 11.7.

**Tool use** : Le mécanisme de l'API par lequel le modèle demande l'exécution d'un outil (bloc `tool_use`) et en reçoit le résultat (bloc `tool_result`). Un harness est, dans sa forme minimale, le programme qui exécute cet échange en boucle. Voir la section 1.6.

**Transcript** : Le journal textuel complet d'une session Claude Code : tous les messages de l'utilisateur, les réponses du modèle et les sorties des outils. Le transcript grossit à chaque tour et constitue le principal responsable de la croissance du contexte. La compaction via `/compact` le remplace par un résumé ; les hooks `PreCompact` peuvent le sauvegarder avant que cela n'arrive. Voir la [section 13.6](13-hooks.md#136-exemples-pratiques), Exemple E.

**UserPromptSubmit** : Événement du cycle de vie des hooks qui se déclenche chaque fois que l'utilisateur envoie un message. Il peut filtrer, enrichir ou bloquer le prompt avant qu'il n'atteigne le modèle. Voir la [section 13.4](13-hooks.md#134-matchers-et-inspection-hooks).

**Vibe coding** : Terme devenu populaire en 2024-2025 pour décrire le style de développement assisté par l'IA : au lieu d'écrire le code à la main, on écrit un prompt structuré qui décrit ce qu'il doit faire, et l'IA génère l'implémentation.

**Workflow dynamique et Ultracode** : Script d'orchestration que Claude génère et exécute en arrière-plan pour faire travailler en parallèle des dizaines de subagents, en recueillant leurs résultats hors du contexte de la conversation. Il se lance avec le mot-clé `ultracode` dans un prompt, avec l'interrupteur Ultracode de `/effort` (qui laisse Claude décider quand c'est nécessaire) ou avec des workflows prêts à l'emploi comme `/deep-research` ; `/workflows` en montre l'avancement. Il consomme beaucoup plus de tokens qu'une conversation normale. Voir la section 15.11.

**Worktree** : Checkout séparé d'un dépôt git sur sa propre branche. `claude -w <nom>` (forme longue `--worktree`) démarre une session dans un worktree sous `.claude/worktrees/<nom>`, de sorte que plusieurs sessions parallèles ne se marchent pas sur les pieds ; les sessions en arrière-plan passent d'elles-mêmes dans un worktree avant de modifier des fichiers. Voir la section 15.13.

**WSL2 (Windows Subsystem for Linux)** : Environnement Linux intégré à Windows 10/11. Recommandé pour utiliser Claude Code sous Windows en évitant bien des problèmes de compatibilité.

---

> ← [Postface](postface.md) | [Sommaire](README.md) | [Annexe B — Sources](annexe-b-sources.md) →
