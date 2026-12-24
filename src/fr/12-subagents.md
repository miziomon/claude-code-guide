# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP : intégrer des services externes](11-mcp.md) | [Sommaire](README.md) | [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) →

---

## 12. Subagents : orchestrer un travail spécialisé

Un **subagent** est une instance de Claude avec son propre contexte, ses propres outils et son propre system prompt. La session principale l'appelle pour lui déléguer un travail précis. Vous trouverez ici comment le créer, comment l'invoquer, combien il coûte et quand s'en passer.

### 12.1 Ce qu'ils sont et pourquoi vous en avez besoin

Pensez aux **onglets du navigateur**. L'agent principal est l'onglet principal : plus il lit de fichiers et plus il reçoit de sorties, plus il s'alourdit. Les subagents sont des onglets séparés. Ils travaillent de leur côté et, à la fin, ne transmettent à l'onglet principal que le résultat.

Ils résolvent trois problèmes :

1. **Contexte saturé**. Si l'agent principal lit 50 fichiers pour trouver un pattern, ces 50 fichiers restent dans le contexte. Si c'est un subagent qui les lit, il ne reste que le résumé. Voir aussi le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte).
2. **Spécialisation**. Un agent principal généraliste sait faire une revue de code. Un subagent avec un system prompt de « code reviewer spécialisé en sécurité WordPress » la fait mieux, avec des critères stables d'une session à l'autre.
3. **Délégation multiple**. Pour une tâche comme *« relis cette PR sous l'angle de la sécurité, des performances et du style »*, vous pouvez utiliser trois subagents et recevoir trois résumés indépendants.

### 12.2 Subagent ou agent principal : la différence concrète

Un subagent diffère de l'agent principal sur quatre points :

- **Fenêtre de contexte séparée** : il part de zéro et voit le prompt que la session principale lui transmet.
- **Outils limités** : vous pouvez choisir lesquels lui donner (par exemple seulement `Read`, `Grep`, `Glob` pour un agent en lecture seule).
- **System prompt dédié** : il a ses propres instructions, indépendantes de celles de la session principale.
- **Modèle différent** : il peut tourner sur un autre modèle (par exemple Haiku pour des tâches massives, pendant que la session principale reste sur Opus).

En règle générale, c'est Claude qui invoque le subagent avec l'outil `Agent` (il s'appelait auparavant `Task`, et l'alias `Task(...)` fonctionne encore). Vous demandez un résultat, et l'agent principal décide s'il délègue en fonction de la `description` du subagent. Vous pouvez passer outre ce choix de deux façons :

- avec la mention `@`, qui demande un agent précis pour une seule tâche (voir [section 12.6](#126-invocation-automatique-ou-explicite)) ;
- avec `claude --agent <nom>`, qui fait tourner toute la session comme ce subagent, avec ses outils, son modèle et son system prompt. Pour en faire l'agent par défaut d'un projet, définissez `"agent": "<nom>"` dans `.claude/settings.json` ; l'option l'emporte sur le paramètre.

### 12.3 Les subagents intégrés

Claude Code possède déjà quelques subagents prêts à l'emploi. Ceux que vous rencontrez tous les jours sont au nombre de trois :

- **Explore** cherche dans la base de code quand il faut lire beaucoup de fichiers. Il hérite du modèle de la session principale ; si la session est sur Fable, avec un abonnement ou avec l'API Anthropic, il descend à Opus. Il n'a pas `Edit`, `Write` ni `NotebookEdit`, mais il a `Bash` : une commande shell peut quand même modifier des fichiers. Il accepte trois niveaux d'approfondissement : `quick` (recherche ciblée), `medium` (exploration modérée) et `very thorough` (recherche exhaustive).
- **Plan** conçoit un plan d'implémentation en Plan Mode (voir [chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)). Il hérite du modèle de la session et a les mêmes outils qu'Explore. C'est Claude qui décide d'utiliser ou non Explore et Plan.
- **general-purpose** est l'agent généraliste pour les tâches en plusieurs étapes. Il a tous les outils disponibles pour les subagents. Il utilise le modèle indiqué par `CLAUDE_CODE_SUBAGENT_MODEL`, si vous l'avez définie et que rien d'autre n'en assigne un, sinon celui de la session (l'ordre complet est dans la [section 12.8](#qui-décide-du-modèle-dun-subagent)). C'est celui qui démarre quand vous dites *« délègue ça à un subagent »* sans préciser lequel.

Pour rester rapides et économiques, Explore et Plan ne chargent ni les fichiers `CLAUDE.md` ni l'état de git. Les autres les chargent.

Il existe aussi quatre agents à usage plus interne :

- `claude` a tous les outils disponibles pour les subagents et sert quand aucun agent plus spécifique ne convient. C'est aussi l'agent par défaut des sessions en arrière-plan.
- `statusline-setup` tourne sur Sonnet et configure la status line quand vous lancez `/statusline`.
- `claude-code-guide` tourne sur Haiku et répond aux questions sur la CLI.
- `web-fetch` lit les pages web, en général sur Haiku.

### 12.4 Créer un subagent personnalisé

Vous pouvez **le demander à Claude** ou **écrire le fichier** à la main. Le résultat est le même : un fichier Markdown.

**En le demandant à Claude.** Décrivez l'agent dont vous avez besoin et où l'enregistrer, par exemple *« crée dans `~/.claude/agents/` un subagent en lecture seule qui relit le code PHP, sur Sonnet »*. Claude écrit le fichier avec `name`, `description`, `tools`, `model` et une ébauche du system prompt, que vous peaufinez ensuite.

Pour voir les subagents à l'œuvre, il y a `/tasks`, qui montre aussi le modèle de chacun. Ceux qui ont terminé restent sous « Earlier in this session » : vous pouvez en rouvrir le transcript et envoyer un autre message (v2.1.319).

**En écrivant le fichier.** Un subagent est un fichier Markdown avec un frontmatter YAML. Le dossier en détermine le scope :

- **Projet** : `.claude/agents/<nom>.md`, commité dans le dépôt et partagé avec l'équipe.
- **Utilisateur** : `~/.claude/agents/<nom>.md`, personnel, valable dans tous les projets de la machine.

Voici un subagent pour l'audit de sécurité des plugins WordPress :

```markdown
---
name: wp-security-auditor
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries, REST API
  endpoints, AJAX handlers.
tools: Read, Grep, Glob
model: sonnet
color: red
---

Tu es un auditeur de sécurité spécialisé dans les plugins WordPress.

Pour chaque fichier PHP que tu analyses, vérifie dans l'ordre :

1. **Vérification du nonce** sur chaque handler qui modifie l'état
   (envoi de formulaire, action AJAX, endpoint REST).
2. **Contrôle des capabilities** (`current_user_can()`) avant les actions
   privilégiées.
3. **Assainissement des entrées** : tous les `$_GET`, `$_POST`, `$_REQUEST`
   passés par `sanitize_text_field`, `sanitize_email`,
   `absint`, etc., selon le type attendu.
4. **Échappement des sorties** : chaque chaîne affichée doit passer par
   `esc_html`, `esc_attr`, `esc_url`, `wp_kses_post` selon
   le contexte.
5. **Requêtes SQL** : toujours utiliser `$wpdb->prepare()` pour les requêtes
   avec variables. Jamais de concaténation directe.
6. **Opérations sur les fichiers** : valider les chemins, éviter le path traversal.

Références normatives :

- Plugin Security Handbook: https://developer.wordpress.org/plugins/security/
- WordPress Coding Standards: https://developer.wordpress.org/coding-standards/

Sortie structurée pour chaque fichier :

- Fichier et ligne
- Sévérité : critical / high / medium / low
- Vulnérabilité identifiée
- Correctif recommandé avec exemple de code corrigé

Ne modifie pas le code. Limite-toi au rapport.
```

Avec seulement `Read`, `Grep` et `Glob`, l'agent **ne peut pas** modifier de fichiers, lancer de commandes shell ni accéder au réseau. Pour un audit de sécurité, c'est ce que vous voulez.

Les tableaux listent les champs du frontmatter (documentation officielle au 22 décembre 2026, CLI v2.1.355). Seuls `name` et `description` sont obligatoires. Un champ mal écrit est ignoré sans erreur, donc respectez le camelCase.

**Identité, modèle et outils**

| Champ | Type | Rôle |
|-----------|-------|------------------------|
| `name` | string | ID unique, par exemple `code-reviewer` ; ne peut ni commencer par `-` ni contenir `:` |
| `description` | string | Quand déléguer à ce subagent |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` ou ID complet |
| `effort` | string | Niveau d'effort, de `low` à `max` ; l'emporte sur celui de la session (voir [section 12.8](#128-optimiser-les-coûts-par-le-routage-des-modèles)) |
| `tools` | liste | Allowlist des outils autorisés (par défaut : hérite de tout) |
| `disallowedTools` | liste | Denylist des outils interdits (appliquée avant `tools`) |
| `mcpServers` | liste | Serveurs MCP, par nom ou avec définition inline |

**Contexte et mémoire**

| Champ | Type | Rôle |
|-----------|-------|------------------------|
| `skills` | liste | Skills chargées en entier dans le contexte au démarrage |
| `memory` | string | Scope de l'Auto Memory : `user`, `project`, `local`, ou absent |
| `omitClaudeMd` | booléen | `true` ne charge pas les `CLAUDE.md` utilisateur, projet et local (v2.1.271) |
| `autoCompactWindow` | nombre | Fenêtre d'auto-compact du subagent, à partir de `100000` tokens ; ne peut qu'abaisser celle de la session (v2.1.296) |
| `experimental` | objet | Options expérimentales ; `cacheTtl: 5m` ou `1h` pour le cache de prompt (v2.1.248) |

**Permissions et exécution**

| Champ | Type | Rôle |
|-----------|-------|------------------------|
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | nombre | Nombre maximal de tours ; ensuite, la sortie revient marquée comme partielle |
| `background` | booléen | `true` le garde en arrière-plan même si Claude le demande au premier plan |
| `isolation` | string | Mettez `worktree` pour isoler l'agent dans un worktree git temporaire |
| `initialPrompt` | string | Premier tour envoyé automatiquement quand l'agent tourne comme session (`--agent`) |
| `hooks` | objet | Hooks actifs seulement pendant que l'agent tourne (voir [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) |
| `color` | string | Couleur d'affichage dans la session |

Deux précisions sur les permissions. Si vous laissez `permissionMode` vide, le subagent hérite du mode de la session principale. Si vous le remplissez, c'est le mode de la session qui compte :

- en `bypassPermissions`, `acceptEdits` ou auto mode, le subagent tourne dans ce même mode et votre valeur est ignorée ;
- en `plan`, le subagent reste en Plan Mode ;
- en `default` ou `dontAsk`, c'est votre champ qui s'applique, sauf `bypassPermissions` : dans ce cas, le subagent garde le mode de la session.

Par sécurité, les subagents distribués avec un plugin (voir [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables)) ignorent `hooks`, `mcpServers` et `permissionMode`.

### 12.5 La hiérarchie de priorité

Si le même nom existe à plusieurs niveaux, l'ordre de priorité est le suivant, du plus élevé au plus bas :

1. **Managed settings** (configuration de l'organisation)
2. **Option `--agents`** (subagents définis au lancement pour une seule session)
3. **`.claude/agents/`** du projet
4. **`~/.claude/agents/`** de l'utilisateur
5. **Agents fournis par les plugins installés**

Dans le projet, Claude Code cherche les dossiers `.claude/agents/` en remontant du répertoire courant jusqu'à la racine du dépôt. Si deux dossiers imbriqués définissent le même `name`, c'est le plus proche du répertoire de travail qui l'emporte. Avec `repo/.claude/agents/reviewer.md` et `repo/packages/api/.claude/agents/reviewer.md`, si vous travaillez dans `repo/packages/api`, c'est le second qui s'applique.

Vous pouvez ranger les définitions dans des sous-dossiers comme `agents/review/` ou `agents/research/`. L'identité reste celle du champ `name`. Avec deux fichiers portant le même `name` dans le même dossier `agents/`, sous-dossiers compris, un seul des deux est chargé ; `/doctor` signale le doublon.

Une convention pratique : dans `~/.claude/agents/`, les agents personnels et génériques (par exemple `code-reviewer-style`, `commit-message-writer`), dans `.claude/agents/`, ceux qui sont propres au projet, partagés via Git.

Les agents des plugins utilisent l'espace de noms `<plugin>:<agent-name>`, ils n'entrent donc pas en collision. Ici, le sous-dossier fait lui aussi partie du nom : le fichier `agents/review/security.md` du plugin `my-plugin` devient `my-plugin:review:security`.

### 12.6 Invocation automatique ou explicite

Un subagent démarre de deux façons.

**Automatique.** L'agent principal lit la `description` des subagents disponibles et délègue si la tâche correspond. C'est le champ le plus important du frontmatter : écrivez-y les **déclencheurs concrets** de votre workflow.

```yaml
# Mauvais (vague, se déclenche mal)
description: Agent for WordPress security.

# Bon (précis, indique des déclencheurs réels)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explicite.** Pour utiliser un agent précis, mentionnez-le avec `@` :

```
@agent-wp-security-auditor analyse les dernières modifications du
plugin dans wp-content/plugins/access-control/
```

En tapant `@`, vous ouvrez une liste des agents disponibles. Si vous en choisissez un, la mention prend la forme `@"wp-security-auditor (agent)"`. La forme `@agent-<nom>` s'écrit à la main et est résolue à l'envoi. Pour les agents des plugins, la syntaxe est `@agent-<plugin>:<nom>`.

La mention décide quel subagent démarre, pas son prompt. Le message arrive à Claude, qui rédige la tâche pour le subagent à partir de votre demande.

Si vous voulez que toute la session travaille comme un certain agent, lancez `claude --agent wp-security-auditor` ou définissez le paramètre `agent` (voir [section 12.2](#122-subagent-ou-agent-principal-la-différence-concrète)).

### 12.7 Le parallélisme : les patterns de délégation multiple

Les subagents tournent selon deux modes. Au **premier plan**, l'agent principal attend le résultat avant de continuer. En **arrière-plan**, le mode par défaut, plusieurs subagents travaillent ensemble pendant que vous continuez.

C'est le bon mécanisme pour la recherche parallèle, avec plusieurs subagents sur des zones différentes de la base de code. Il sert aussi à `/simplify`, avec quatre agents de review en parallèle, et à `/batch`, avec un subagent pour chaque unité de travail. Dans les sessions interactives, pour que Claude attende, vous devez mettre `CLAUDE_CODE_FORK_SUBAGENT` à `0` dans le bloc `env` de `settings.json` et le lui demander.

Quand un subagent en arrière-plan a besoin d'une permission, la demande apparaît dans la session principale avec le nom du subagent. Vous pouvez approuver, ou appuyer sur `Esc` pour refuser cet appel sans arrêter le subagent. Attention : une réponse valable pour le reste de la session vaut aussi pour la conversation principale.

Un exemple avec trois relecteurs :

```
Vous : « Relis cette PR sous trois angles : sécurité, performances,
        style. Délègue chaque angle à un subagent dédié et
        résume les trois rapports à la fin. »

Claude :
  → Agent(wp-security-auditor)    [analyse sécurité]     ← 60s
    Résultat : 3 problèmes de sécurité dans 2 fichiers

  → Agent(performance-reviewer)   [analyse performances] ← 45s
    Résultat : 2 requêtes N+1, 1 cache manquant

  → Agent(style-reviewer)         [analyse style]        ← 30s
    Résultat : 5 violations PSR-12, 2 commentaires obsolètes

  Résumé unifié pour la PR.
  Temps total : ≈60 s en arrière-plan, au lieu de 135 s en série.
```

L'avantage principal est l'**isolation du contexte**. Chaque subagent lit les fichiers dans son propre onglet, et seuls les trois rapports arrivent dans l'agent principal. En arrière-plan, on gagne aussi du temps : le total se rapproche de celui du plus lent des trois.

**L'échange entre développeur et relecteur.** Les subagents servent aussi l'un après l'autre : l'un écrit, un autre contrôle. Le relecteur n'a pas vu naître le code, il le juge donc sans connaître les intentions de son auteur. Pour une phase de travail importante, comme un nouveau module d'un plugin, demandez à Claude de procéder ainsi :

1. L'agent principal, ou un subagent développeur, termine la phase.
2. Un subagent relecteur en lecture seule, par exemple `wp-security-auditor`, contrôle le résultat et renvoie une liste de problèmes. Il ne corrige rien.
3. L'auteur du code règle les problèmes, puis le relecteur contrôle à nouveau.
4. Après trois passages, on s'arrête. S'il reste des problèmes ouverts, Claude vous les liste et c'est vous qui décidez.

Écrivez le nombre maximal de passages dans la demande. Utilisez ce schéma pour le travail par phases. Sur une petite modification, le contrôle coûte plus qu'il ne rapporte (voir [section 12.9](#129-quand-ne-pas-les-utiliser)).

#### Subagents imbriqués et limites de concurrence

Un subagent peut déléguer à ses propres subagents. Une seule demande peut ainsi devenir un arbre d'agents, et chacun consomme des tokens. Par défaut, il y a un plafond de **trois niveaux** sous la conversation principale (v2.1.219). Arrivé à la limite, le subagent ne reçoit plus l'outil `Agent` et fait le travail lui-même.

Deux variables d'environnement fixent les limites :

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** indique combien de niveaux sont autorisés : la valeur par défaut est `3`, et avec `1` vous désactivez l'imbrication.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** indique combien de subagents peuvent tourner en même temps : la valeur par défaut est 64, ou 32 sur les machines avec 4 Go de mémoire ou moins (v2.1.349). Au-delà du seuil apparaît `Concurrent subagent limit reached`, et Claude démarre les autres à mesure que les premiers se terminent.

La seconde limite ne vaut pas pour les sessions avec `ultracode` actif (voir [section 15.11](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques)), pour les agents des workflows ni pour les teammates. Avec 64 subagents en parallèle, une demande générique peut coûter cher : si vous payez à la consommation, abaissez cette limite. Cette configuration désactive l'imbrication et limite à cinq les subagents en parallèle :

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

Avec l'Agent SDK, vous passez les deux variables dans l'option `env` et vous pouvez ajouter un plafond de dépense : `max_budget_usd` en Python, `maxBudgetUsd` en TypeScript. Une fois le seuil atteint, le SDK refuse les nouveaux subagents, arrête ceux qui sont en arrière-plan et clôt la requête avec le résultat `error_max_budget_usd`.

**Agent Teams** sert quand les agents doivent dialoguer entre eux. Plusieurs instances de Claude Code travaillent ensemble, avec une liste de tâches partagée et une boîte aux lettres. Les teammates s'écrivent directement, alors qu'un subagent rend compte à l'agent principal. Pour activer la fonctionnalité, définissez `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` dans l'environnement ou dans `settings.json`. En pratique :

- chaque session a une seule équipe implicite. Claude ajoute un teammate chaque fois qu'il appelle l'outil `Agent` avec un paramètre `name` (sauf pour les forks et les appels qui passent `isolation`) ;
- même un subagent ordinaire auquel Claude donne un nom démarre donc comme teammate, sans vous demander confirmation. Pour revenir aux subagents classiques, mettez la variable à `0` ;
- les teammates ne naissent que dans les sessions interactives : avec `-p` et dans l'Agent SDK, un subagent qui a un nom reste un subagent ;
- pour un rôle réutilisable, demandez un teammate *« en utilisant l'agent type security-reviewer »* : il reçoit les outils, le modèle et les instructions de cette définition de subagent ;
- le paramètre `teammateMode` dans `~/.claude/settings.json` décide comment vous les voyez. La valeur par défaut est `"in-process"`, tous dans le terminal principal ; `"auto"`, `"tmux"` et `"iterm2"` activent les panneaux côte à côte.

> **⚠️ Fonctionnalité expérimentale, à manier avec prudence.** Anthropic déclare Agent Teams expérimentale et désactivée par défaut sur la [page officielle](https://code.claude.com/docs/en/agent-teams). Les principales limitations :
>
> - si vous fermez puis reprenez la session, les teammates in-process restent arrêtés : demandez au lead d'en créer de nouveaux
> - une tâche finie peut ne pas apparaître comme terminée, et elle bloque celles qui en dépendent
> - l'arrêt est lent : les teammates finissent d'abord la requête en cours
> - il y a **une seule équipe par session**, pas d'équipes imbriquées, et le lead ne peut pas être changé
> - les subagents lancés par un teammate in-process ne tournent qu'au premier plan
> - chaque teammate démarre avec le mode de permission du lead : vous ne pouvez pas en choisir un autre au lancement
> - les panneaux côte à côte exigent tmux ou iTerm2 ; sous Windows, tmux dans WSL
>
> En général, la délégation à plusieurs subagents suffit. Utilisez Agent Teams pour des revues de code sous des perspectives différentes, du débogage avec des hypothèses concurrentes ou des refactorisations où chaque teammate a sa propre couche.

Si vous décidez de les utiliser, les événements de hook `TeammateIdle`, `TaskCreated` et `TaskCompleted` (voir [section 13.3, Les événements du cycle de vie](13-hooks.md#133-les-événements-du-cycle-de-vie)) vous donnent des contrôles automatiques. Vous pouvez bloquer une tâche mal formée, refuser le « terminé » si les tests échouent, remettre au travail un teammate qui s'est arrêté trop tôt.

### 12.8 Optimiser les coûts par le routage des modèles

Avec le champ `model`, vous pouvez **envoyer les tâches simples à Haiku** plutôt qu'au modèle de la session principale. Sur les forfaits payants, le modèle de départ est Opus. Sur l'API Anthropic, les alias pointent aujourd'hui vers Opus 5.6, Sonnet 5.6 et Haiku 5.5 ; les prix et la chronologie sont dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude). Haiku coûte une fraction du prix des deux autres. Pour la recherche de patterns dans beaucoup de fichiers, la classification et l'extraction structurée, sa qualité suffit.

Un cas typique : vous devez trouver, parmi 50 fichiers PHP, lesquels utilisent `$wpdb->query()` avec une concaténation au lieu de `$wpdb->prepare()`. C'est de la reconnaissance de patterns, pas du raisonnement architectural.

```yaml
---
name: wp-sql-injection-scanner
description: |
  Use this agent to scan PHP files for direct concatenation in
  $wpdb queries (potential SQL injection). Triggers on: requests
  to audit SQL safety, mentions of $wpdb, manual SQL hardening.
tools: Read, Grep, Glob
model: haiku    # Haiku suffit amplement, et coûte bien moins cher
---

Tu es un scanner d'injections SQL pour WordPress.

Cherche tous les fichiers qui appellent $wpdb->query(),
$wpdb->get_results(), $wpdb->get_var(), $wpdb->get_row()
avec des chaînes SQL qui concatènent des variables (`.` ou interpolation).

Pour chaque occurrence :
- Fichier et ligne
- Extrait de la requête incriminée
- Version corrigée avec $wpdb->prepare()

Ignore les cas où la requête est 100 % statique (aucune variable).
```

L'agent principal sur Opus coordonne et écrit le rapport final, le subagent sur Haiku fait le scan. Pour les subagents de difficulté moyenne, comme l'exécution d'un plan déjà écrit, la voie du milieu est `model: sonnet`. La même logique guide [`opusplan` au chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire).

L'effort pèse aussi sur la facture. Un subagent qui tourne sur le modèle de la session en reprend l'effort. Sur un modèle différent, il utilise le niveau que vous avez enregistré pour ce modèle, ou son niveau par défaut (v2.1.317). Pour le fixer, écrivez le champ `effort` dans le frontmatter. `CLAUDE_CODE_SUBAGENT_EFFORT` donne une valeur par défaut à tous les subagents qui ne l'indiquent pas (v2.1.316).

#### Qui décide du modèle d'un subagent

Quand il lance un subagent, Claude Code choisit le modèle dans cet ordre :

1. le paramètre `model` que Claude passe à l'invocation en question ;
2. le champ `model` du frontmatter, où `inherit` signifie « le modèle de la conversation principale » ;
3. la variable d'environnement `CLAUDE_CODE_SUBAGENT_MODEL`, si elle est définie avec un alias ou un ID de modèle ;
4. le modèle de la conversation principale, ou celui du subagent qui l'a lancé s'il est imbriqué.

`CLAUDE_CODE_SUBAGENT_MODEL` vaut aussi pour les teammates et pour les agents des workflows, mais c'est une **valeur par défaut**. Le frontmatter et le choix par invocation ont la priorité, et, à elle seule, la variable ne change pas le modèle d'Explore et de Plan. Si vous voulez un seul modèle pour tous les subagents, ajoutez `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257). Définie seule, cette seconde variable fait tourner les subagents sur le modèle de la conversation principale.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

Pour l'effet inverse, c'est-à-dire empêcher qu'un subagent démarre sur Opus, mettez la règle `Agent(model:opus)` dans la liste `deny` des permissions. Elle bloque les appels à l'outil `Agent` dont le paramètre `model` vaut `opus` ; si Claude ne passe pas le paramètre, la règle ne se déclenche pas. Le modèle d'un subagent personnalisé se règle dans son frontmatter.

Dans la même liste, `Agent(nom-agent)` désactive un subagent précis, même intégré (par exemple `Agent(Explore)`). `Agent` sans parenthèses retire à Claude la possibilité de déléguer.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 Quand NE PAS les utiliser

Les subagents ne sont pas toujours le bon choix :

- **Tâches courtes**. Si 2 ou 3 fichiers suffisent, l'agent principal va plus vite. Décrire la tâche, attendre et lire le résultat coûte plus que le travail lui-même.
- **Quand le résumé perd de l'information**. Si l'agent principal doit voir le contenu des fichiers, la délégation vous dessert : il reçoit une synthèse, pas les données.
- **Travail itératif**. Dans une refactorisation, vous corrigez le tir à chaque étape : je modifie, je teste, je modifie encore. Le bon outil est l'agent principal, avec un `/compact` de temps en temps.
- **Tâches à haut risque**. Dans les opérations destructrices (suppressions, force push, migrations de base de données), une mauvaise interprétation coûte cher : gardez-les sur l'agent principal, en Plan Mode.

Dans le doute, partez avec l'agent principal. Si vous vous apercevez que vous avez lu 30 fichiers pour produire 200 tokens de sortie, c'était un travail pour un subagent.

#### Opus 5 et la tendance à déléguer

Le guide officiel des prompts pour Opus 5 avertit que le modèle délègue plus volontiers que ses prédécesseurs. La délégation est rentable sur des chantiers conséquents et indépendants, mais sur les petites tâches elle multiplie les coûts et les délais. Fable 5.2 délègue lui aussi volontiers dans les produits de code qui l'y invitent, et les subagents peuvent peser lourd dans le coût d'une session.

Sur Opus 5, Claude Code ajoute une instruction qui freine la délégation, mais seulement avec son propre system prompt, c'est-à-dire le preset `claude_code`. Si vous utilisez l'Agent SDK avec un system prompt personnalisé, ou sans system prompt, c'est à vous de l'écrire. Le guide propose cet exemple :

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

La phrase « do not use subagents to verify » concerne les contrôles que le modèle lance de sa propre initiative sur son propre travail. Le relecteur que vous mettez en place pour une phase entière ([section 12.7](#127-le-parallélisme-les-patterns-de-délégation-multiple)) est un cas différent. Le même guide dit qu'Opus 5 gère bien les paires auteur et vérificateur.

Une instruction oriente le modèle mais ne le contraint pas. Pour une limite qui tienne quoi qu'il arrive, utilisez les contrôles de la section 12.7 : `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` et, dans l'Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills et Hooks comparés

Ces trois mécanismes d'extension se confondent facilement (le quatrième, MCP, est au [chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)).

**Ce qu'ils sont**

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Ce que c'est | Agent spécialisé avec un contexte séparé | Playbook réutilisable dans le contexte principal | Script qui intercepte les événements du cycle de vie |
| Comment il s'écrit | Fichier `.md` avec frontmatter YAML | Fichier `SKILL.md` avec frontmatter YAML | Commande shell, endpoint HTTP, outil MCP, prompt ou agent |
| Où il se trouve | `.claude/agents/`, `~/.claude/agents/`, plugin | `.claude/skills/`, `~/.claude/skills/`, plugin | `settings.json` (managed compris), plugin, frontmatter de skill et de subagent |
| Cas d'usage typique | Recherche isolée, revue spécialisée, tâches massives | Conventions de projet, playbooks récurrents, connaissance métier | Validation de commandes, audit, blocage d'opérations risquées |

**Comment ils travaillent**

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Comment il s'active | Délégation de l'agent principal ou `@agent-name` explicite | Correspondance automatique sur la `description` ou `/skill-name` | Automatiquement sur événement |
| Scope du contexte | Fenêtre de contexte séparée | Inline dans le contexte principal | Effet de bord ; peut injecter du contexte avec `additionalContext` |
| Sortie | Résumé à l'agent principal | Contenu intégré à la conversation | Décision (`allow/deny/ask` sur `PreToolUse`) ou action |

En une ligne : **une Skill enrichit l'agent principal, un Subagent le remplace pour la tâche déléguée, un Hook intervient autour de l'agent principal sans en faire partie**.

Souvent, ils se combinent : une Skill fait déléguer une tâche à un Subagent, et un Hook en contrôle les appels d'outils.

---

> ← [11. MCP : intégrer des services externes](11-mcp.md) | [Sommaire](README.md) | [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) →
