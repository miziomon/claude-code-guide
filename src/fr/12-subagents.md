# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP : intégrer des services externes](11-mcp.md) | [Sommaire](README.md) | [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) →

---

## 12. Subagents : orchestrer un travail spécialisé

Les **subagents** sont l'un des mécanismes les plus puissants de Claude Code, et aussi l'un des moins bien compris. Ce ne sont pas des « agents secondaires » chargés de tâches mineures : ce sont des instances de Claude dotées de **leur propre contexte, leurs propres outils, leur propre personnalité de prompt**, que la session principale peut invoquer pour déléguer un travail spécialisé. Un chapitre entier est nécessaire pour bien les cadrer, parce qu'ils changent la façon dont vous organisez les workflows complexes.

### 12.1 Ce qu'ils sont et pourquoi vous en avez besoin

L'analogie la plus utile est celle des **onglets du navigateur**. Quand vous travaillez sur une tâche complexe, l'agent principal est comme un onglet principal qui se remplit d'onglets enfants (fichiers lus, sorties d'outils, recherches) : plus il avance, plus l'onglet s'alourdit. Les subagents sont des **onglets séparés** : ils ont leur propre contexte, font leur travail, et quand ils ont terminé ils ne transmettent à l'onglet principal que le résultat, pas tout ce qu'ils ont lu pour y arriver.

En pratique, ils résolvent trois problèmes distincts :

1. **Contexte saturé**. Une recherche qui exige de lire 50 fichiers pour trouver un pattern, faite par l'agent principal, laisse 50 fichiers dans le contexte. Faite par un subagent, elle ne laisse que le résumé final. Voir aussi le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte) sur la gestion du contexte.
2. **Spécialisation**. Un agent principal généraliste peut faire une revue de code, mais un subagent avec un system prompt ciblé « code reviewer spécialisé en sécurité WordPress » le fait mieux, avec des critères stables d'une session à l'autre.
3. **Délégation multiple**. Sur une tâche composite comme *« relis cette PR sous l'angle de la sécurité, des performances et du style »*, vous pouvez déléguer les trois angles d'analyse à trois subagents différents et recevoir trois résumés indépendants, au lieu de tout garder dans le même onglet.

### 12.2 Subagent ou agent principal : la différence concrète

Techniquement, un subagent diffère de l'agent principal sur quatre dimensions :

- **Fenêtre de contexte séparée** : il part de zéro et ne voit que le prompt que la session principale lui transmet.
- **Restrictions d'outils** : vous pouvez limiter les outils à sa disposition (par exemple seulement `Read`, `Grep`, `Glob` pour un agent en lecture seule).
- **System prompt dédié** : il a sa propre « personnalité » d'instructions, indépendante de celle de la session principale.
- **Modèle différent** : il peut tourner sur un autre modèle (par exemple Haiku pour la vitesse sur des tâches massives, pendant que la session principale reste sur Opus, aujourd'hui le modèle par défaut de Claude Code).

En règle générale, c'est Claude qui invoque le subagent via l'outil `Agent` (renommé depuis `Task` ; l'alias `Task(...)` reste actif pour la rétrocompatibilité) : vous demandez un résultat à l'agent principal, et celui-ci décide de déléguer ou non à un subagent selon la `description` de ce dernier. Vous avez tout de même deux moyens de passer outre ce choix : la mention avec `@`, qui garantit l'emploi d'un agent précis pour une seule tâche (voir [section 12.6](#126-invocation-automatique-ou-explicite)), et l'option `claude --agent <nom>`, qui fait tourner toute la session comme ce subagent, avec ses outils, son modèle et son system prompt à la place de celui de Claude Code ; pour en faire le défaut d'un projet, il suffit de définir `"agent": "<nom>"` dans `.claude/settings.json`, et l'option, si elle est présente, l'emporte sur le réglage.

### 12.3 Les subagents intégrés

Claude Code inclut quelques subagents disponibles d'emblée. Les trois qui comptent pour l'usage quotidien sont :

- **Explore** : depuis la v2.1.198, il hérite du modèle de la session principale, avec un plafond à Opus sur l'API Anthropic (auparavant il tournait toujours sur Haiku), et il est en lecture seule (`Glob`, `Read`, `Grep`, `Bash`). L'agent principal l'invoque pour des recherches dans la base de code quand une requête exige de lire beaucoup de fichiers. Il accepte un niveau d'approfondissement : `quick` (recherche ciblée), `medium` (exploration modérée), `very thorough` (recherche exhaustive sur plusieurs conventions de nommage).
- **Plan** : utilisé en Plan Mode (voir [chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)). Il hérite du modèle de la session et il est en lecture seule : il existe parce qu'en Plan Mode, même les recherches doivent rester dans le périmètre non destructif.
- **general-purpose** : l'agent généraliste pour les tâches en plusieurs étapes quand vous n'avez pas d'agent spécialisé. Il a accès à tous les outils disponibles pour les subagents et utilise le modèle indiqué par `CLAUDE_CODE_SUBAGENT_MODEL`, si vous l'avez définie et que rien d'autre n'assigne de modèle, sinon celui de la session (l'ordre complet est dans la [section 12.8](#qui-décide-du-modèle-dun-subagent)). C'est celui que l'agent principal invoque quand vous dites *« délègue ça à un subagent »* sans préciser lequel.

Explore et Plan, pour rester rapides et économiques, ne chargent ni les fichiers `CLAUDE.md` ni l'instantané de l'état git ; tous les autres subagents, intégrés comme personnalisés, les chargent.

Il existe ensuite trois agents intégrés d'usage plus interne : `claude`, un agent « à tout faire » avec tous les outils disponibles pour les subagents, que Claude utilise quand une tâche ne correspond à aucun agent plus spécifique et qui est aussi l'agent par défaut des sessions en arrière-plan ; `statusline-setup`, qui tourne sur Sonnet et configure la status line quand vous lancez `/statusline` ; `claude-code-guide`, qui tourne sur Haiku et répond aux questions sur la CLI elle-même. Je les cite seulement par souci d'exhaustivité.

### 12.4 Créer un subagent personnalisé

Il y a deux façons de créer un subagent : **le demander à Claude**, ou **écrire le fichier** à la main. Le résultat est le même, car dans les deux cas le subagent est un fichier Markdown.

**En le demandant à Claude.** Décrivez en langage naturel l'agent dont vous avez besoin et où l'enregistrer (par exemple *« crée dans `~/.claude/agents/` un subagent en lecture seule qui relit le code PHP, sur Sonnet »*) : Claude écrit le fichier avec `name`, `description`, `tools`, `model` et une première ébauche du system prompt, que vous peaufinez ensuite à la main. Jusqu'à la v2.1.197, la même chose se faisait avec l'assistant interactif de `/agents` ; depuis la v2.1.198, l'assistant n'existe plus et la commande se contente de vous rappeler ces deux façons de faire (l'entrée résiduelle dans le menu des commandes a disparu dans la v2.1.281). Pour voir les subagents à l'œuvre dans la session courante, il y a `/tasks`.

**En écrivant le fichier.** Un subagent est un fichier Markdown avec un frontmatter YAML. Le chemin détermine la portée :

- **Projet** : `.claude/agents/<nom>.md`, commité dans le dépôt et partagé avec l'équipe.
- **Utilisateur** : `~/.claude/agents/<nom>.md`, personnel, qui vous suit sur tous les projets de la machine.

Exemple concret dans le monde WordPress, un subagent dédié à l'audit de sécurité des plugins :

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

Vous êtes un auditeur de sécurité spécialisé dans les plugins WordPress.

Pour chaque fichier PHP que vous analysez, vérifiez dans l'ordre :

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

Ne modifiez pas le code. Limitez-vous au rapport.
```

Les outils sont limités à `Read`, `Grep`, `Glob` : l'agent **ne peut pas** modifier de fichiers, lancer de commandes shell ni accéder au réseau. C'est un relecteur en lecture seule par conception : exactement ce que vous attendez d'un audit de sécurité.

Les champs du frontmatter (documentation officielle au 30 octobre 2026, CLI v2.1.311) ; seuls `name` et `description` sont obligatoires, et un champ mal écrit est ignoré sans erreur, donc respectez le camelCase :

| Champ | Type | Rôle |
|---|---|---|
| `name` | string (required) | ID unique, par exemple `code-reviewer` ; ne peut ni commencer par `-` ni contenir `:` |
| `description` | string (required) | Quand l'agent principal doit déléguer à ce subagent |
| `tools` | liste | Allowlist des outils autorisés (défaut : hérite de tout) |
| `disallowedTools` | liste | Denylist des outils interdits (appliquée avant `tools`) |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` ou ID complet |
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | nombre | Nombre maximal de tours ; au-delà, la sortie revient marquée comme partielle |
| `skills` | liste | Skills chargées intégralement dans le contexte au démarrage |
| `mcpServers` | liste | Serveurs MCP pour cet agent, par nom ou avec définition inline |
| `hooks` | objet | Hooks actifs seulement pendant que l'agent tourne (voir [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) |
| `effort` | string | Niveau d'effort, de `low` à `max` ; l'emporte sur celui de la session |
| `background` | booléen | `true` le garde en arrière-plan même si Claude le demande au premier plan |
| `omitClaudeMd` | booléen | `true` ne charge pas les `CLAUDE.md` utilisateur, projet et local (v2.1.271) |
| `initialPrompt` | string | Premier tour envoyé automatiquement quand l'agent tourne comme session (`--agent`) |
| `experimental` | objet | Options expérimentales ; `cacheTtl: 5m` ou `1h` pour le cache des prompts (v2.1.248) |
| `color` | string | Couleur d'affichage dans la session |
| `memory` | string | Portée de l'Auto Memory : `user`, `project`, `local`, ou absent |
| `isolation` | string | Mettez `worktree` pour isoler l'agent dans un worktree git temporaire |

Deux précisions sur les permissions. Si vous laissez `permissionMode` vide, le subagent hérite du mode de la session principale ; si la session principale est en `bypassPermissions`, `acceptEdits` ou en mode auto, le subagent tourne dans ce même mode et la valeur que vous avez écrite est ignorée, tandis qu'à partir de `default`, `dontAsk` ou `plan`, c'est votre champ qui s'applique, à une exception près : un subagent qui déclare `bypassPermissions` reste dans le mode de la session. De plus, pour des raisons de sécurité, les subagents distribués via un plugin (voir [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables)) ignorent `hooks`, `mcpServers` et `permissionMode`.

### 12.5 La hiérarchie de priorité

S'il existe un subagent du même nom à plusieurs niveaux, c'est **le plus spécifique** qui gagne. L'ordre de priorité, du plus élevé au plus bas :

1. **Managed settings** (configuration de l'organisation, rare dans les installations individuelles)
2. **Option CLI `--agents`** (subagents définis pour la seule session, via une option au lancement)
3. **`.claude/agents/`** du projet
4. **`~/.claude/agents/`** de l'utilisateur
5. **Agents fournis par les plugins installés**

À l'intérieur du projet, Claude Code cherche les dossiers `.claude/agents/` en remontant du répertoire courant jusqu'à la racine du dépôt : si deux de ces dossiers imbriqués définissent le même `name`, depuis la v2.1.178 c'est la définition la plus proche du répertoire de travail qui gagne : avec `repo/.claude/agents/reviewer.md` et `repo/packages/api/.claude/agents/reviewer.md`, en travaillant dans `repo/packages/api`, c'est le second qui s'applique. Les dossiers `agents/` sont aussi parcourus dans leurs sous-dossiers, vous pouvez donc organiser les définitions dans `agents/review/` ou `agents/research/` ; l'identité reste toutefois celle du seul champ `name`, de sorte que deux fichiers avec le même `name` dans le même dossier `agents/`, sous-dossiers compris, produisent un chargement imprévisible, que `/doctor` signale.

Convention pratique : gardez dans `~/.claude/agents/` les agents **personnels et génériques** (par exemple `code-reviewer-style`, `commit-message-writer`), et dans `.claude/agents/` du dépôt les agents **spécifiques à ce projet**, partagés avec l'équipe via Git. Les agents des plugins utilisent l'espace de noms `<plugin>:<agent-name>`, ils n'entrent donc pas en collision ; dans les plugins, à la différence des portées utilisateur et projet, le sous-dossier entre lui aussi dans le nom, si bien que le fichier `agents/review/security.md` du plugin `my-plugin` devient `my-plugin:review:security`.

### 12.6 Invocation automatique ou explicite

Il y a deux façons d'activer un subagent.

**Automatique.** L'agent principal lit la `description` de tous les subagents disponibles et décide de déléguer selon la correspondance avec la tâche en cours. C'est pourquoi la `description` est le champ le plus important du frontmatter : écrivez-la en pensant aux **déclencheurs concrets** du workflow, pas comme un paragraphe marketing.

```yaml
# Mauvais (vague, ne déclenche pas bien)
description: Agent for WordPress security.

# Bon (précis, indique des déclencheurs réels)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Explicite.** Quand vous voulez forcer l'emploi d'un agent précis, vous le mentionnez avec `@` :

```
@agent-wp-security-auditor analyse les dernières modifications du
plugin dans wp-content/plugins/access-control/
```

En tapant `@`, vous ouvrez un sélecteur avec complétion qui affiche les agents disponibles ; en choisissant l'un d'eux dans le sélecteur, la mention est insérée sous la forme `@"wp-security-auditor (agent)"`, tandis que la forme `@agent-<nom>` peut s'écrire à la main et est résolue à l'envoi. Pour les agents fournis par un plugin, la syntaxe est `@agent-<plugin>:<nom>`. La mention décide quel subagent démarre, pas son prompt : le message arrive de toute façon à Claude, qui rédige la tâche pour le subagent à partir de ce que vous avez demandé.

Si vous voulez au contraire que toute la session travaille comme un certain agent, lancez `claude --agent wp-security-auditor` ou définissez le réglage `agent` (voir [section 12.2](#122-subagent-ou-agent-principal-la-différence-concrète)).

### 12.7 Le parallélisme : les patterns de délégation multiple

Une note d'honnêteté sur ce point, parce qu'on vend un peu partout des « agents parallèles » avec légèreté.

Les subagents de Claude Code peuvent tourner selon deux modes. Au **premier plan**, l'agent principal en lance un, attend le résultat et en lance un autre, avec les demandes de permission qui vous parviennent normalement ; en **arrière-plan**, qui est aujourd'hui le mode par défaut, plusieurs subagents tournent en concurrence pendant que vous continuez à travailler, et c'est le mécanisme que la documentation officielle décrit pour le pattern de la recherche parallèle (plusieurs subagents indépendants lancés simultanément sur des zones différentes de la base de code) et qui alimente des fonctionnalités intégrées comme `/simplify`, avec quatre agents de revue en parallèle, et `/batch`, avec un subagent en arrière-plan pour chaque unité de travail.

Côté permissions, depuis la v2.1.186, quand un subagent en arrière-plan arrive à un appel qui exige une autorisation, Claude Code fait remonter la demande dans la session principale en indiquant quel subagent la formule : vous pouvez approuver, ou appuyer sur `Esc` pour refuser ce seul appel sans arrêter le subagent. Gardez à l'esprit qu'une réponse valable au-delà de l'appel unique, comme une permission accordée pour le reste de la session, vaut pour toute la session, conversation principale comprise.

Cela dit, l'avantage qui compte vraiment reste l'**isolation du contexte** : qu'ils tournent en série ou en concurrence, chaque subagent travaille dans son propre onglet et l'agent principal ne reçoit que le résumé.

Pattern « deep review parallèle » :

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

L'avantage réel, c'est que **le contexte de l'agent principal n'a pas gonflé** en lisant les fichiers : chaque subagent l'a fait dans son onglet et il ne reste dans l'agent principal que l'agrégation finale ; si les trois agents tournent en arrière-plan, le temps total se rapproche de celui du plus lent des trois, au lieu de la somme.

#### Subagents imbriqués et limites de concurrence

Un subagent peut à son tour déléguer à ses propres subagents, et une seule requête peut ainsi se transformer en un arbre d'agents, dont chacun consomme des tokens pour son compte. Le comportement par défaut a changé plusieurs fois en quelques versions : la limite de cinq niveaux arrive avec la v2.1.172, la v2.1.181 l'étend aux subagents au premier plan, la v2.1.217 l'a désactivée par défaut et la v2.1.219 l'a réactivée avec un plafond de **trois niveaux** sous la conversation principale. Arrivé à la limite, le subagent ne reçoit plus l'outil `Agent` et accomplit lui-même le travail délégué, en renvoyant un seul résumé. Aujourd'hui, les contrôles déterministes sont deux variables d'environnement, toutes deux disponibles depuis la v2.1.217 :

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** fixe combien de niveaux de subagents sont autorisés sous la conversation principale : le défaut est `3`, et avec `1` vous désactivez l'imbrication.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** fixe combien de subagents peuvent tourner en même temps : le défaut est 20, et au-delà de ce seuil la demande d'en lancer un autre échoue avec `Concurrent subagent limit reached` jusqu'à ce que l'un d'eux se termine. La limite ne s'applique pas aux sessions avec `ultracode` actif (voir [section 15.11](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques)).

Il n'existe en revanche pas de plafond au nombre total de subagents lancés dans une session : celui de 200 a été retiré dans la v2.1.224. Les deux variables se définissent dans le bloc `env` de `settings.json` ; cette configuration, par exemple, coupe l'imbrication et limite à cinq les subagents en parallèle :

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

Si vous construisez vos agents avec l'Agent SDK, aux deux variables (passées via l'option `env`) s'ajoute un plafond de dépense pour toute la requête, `max_budget_usd` en Python et `maxBudgetUsd` en TypeScript : une fois le seuil atteint, le SDK refuse les nouveaux subagents, arrête ceux encore actifs en arrière-plan et clôt la requête avec le résultat `error_max_budget_usd`.

**S'il vous faut des agents qui dialoguent entre eux**, il existe la fonctionnalité **Agent Teams** : plusieurs instances indépendantes de Claude Code qui tournent en concurrence sur des sessions séparées, coordonnées via une liste de tâches partagée et une boîte aux lettres de messages (les teammates s'écrivent directement entre eux, pas seulement avec le lead comme dans les subagents), adaptée au parallélisme prolongé qui dépasse la fenêtre de contexte d'une seule session. Elle exige la variable d'environnement `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (ou son équivalent dans `settings.json`) ; la fonctionnalité existe depuis la v2.1.32, mais le comportement décrit ici est celui à partir de la v2.1.178.

Depuis la v2.1.178, il n'y a plus d'étape de création de l'équipe : les outils `TeamCreate` et `TeamDelete` ont été retirés. En pratique :

- avec la variable active, chaque session a une seule **équipe implicite**, à laquelle Claude ajoute un teammate chaque fois qu'il appelle l'outil `Agent` avec un paramètre `name` (sauf les forks et les appels qui passent `isolation`) ;
- la conséquence, peu intuitive, est qu'un subagent ordinaire auquel Claude donne un nom (ce qu'il fait de sa propre initiative, pour pouvoir le rappeler ensuite) démarre lui aussi comme teammate, sans vous demander confirmation ; si vous voulez revenir aux subagents classiques, mettez la variable à `0` ;
- les teammates ne naissent que dans les sessions interactives : avec `-p` et dans l'Agent SDK, un subagent nommé reste un subagent ;
- pour définir des rôles réutilisables, aucune configuration dédiée n'est nécessaire : en demandant à Claude de créer un teammate *« en utilisant l'agent type security-reviewer »*, Claude Code applique au teammate les outils, le modèle et les instructions de cette définition de subagent ;
- le mode d'affichage se choisit avec le réglage `teammateMode` dans `~/.claude/settings.json` : le défaut est `"in-process"`, c'est-à-dire tous les teammates dans le terminal principal, tandis que `"auto"`, `"tmux"` et `"iterm2"` activent les panneaux côte à côte.

> **⚠️ Fonctionnalité expérimentale, à manier avec prudence.** Anthropic déclare Agent Teams *experimental and disabled by default* sur la [page officielle](https://code.claude.com/docs/en/agent-teams). Limitations connues qui comptent :
>
> - `/resume` et `/rewind` ne restaurent pas les teammates in-process : après un resume, vous pourriez devoir régénérer l'équipe
> - l'état des tâches peut « prendre du retard » : une tâche non marquée comme terminée bloque les tâches qui en dépendent
> - l'arrêt est lent (les teammates finissent le tour en cours avant de quitter)
> - **une seule équipe par session**, pas d'équipes imbriquées, lead non réassignable
> - les subagents lancés par un teammate in-process ne tournent qu'au premier plan
> - permissions réglables seulement au spawn (changements ultérieurs teammate par teammate)
> - **le split-pane exige tmux ou iTerm2** : il ne fonctionne pas dans le terminal de VS Code, dans Windows Terminal ni dans Ghostty
>
> Pour la plupart des workflows, la délégation multiple standard à des subagents (décrite plus haut) suffit. Passez à Agent Teams quand vous avez vraiment besoin de teammates qui dialoguent entre eux : revues de code parallèles sous des perspectives différentes, débogage avec des hypothèses concurrentes, refactorisation transversale où chaque teammate possède une couche différente.

Si vous décidez de les utiliser, les événements hook dédiés `TeammateIdle`, `TaskCreated` et `TaskCompleted` (voir [section 13.3, Les événements du cycle de vie](13-hooks.md#133-les-événements-du-cycle-de-vie)) permettent d'appliquer les quality gates que la documentation Anthropic suggère pour discipliner le comportement des teammates : bloquer les tâches malformées à la création, refuser le « terminé » si les tests échouent, relancer un teammate inactif quand il a encore du travail en attente.

### 12.8 Optimiser les coûts par le routage des modèles

Le champ `model` du frontmatter rend possible l'un des patterns les plus sous-estimés de Claude Code : **router les tâches simples vers Haiku** plutôt que vers le modèle de la session principale, qui depuis la v2.1.280 est Opus sur tous les abonnements payants (sur l'API Anthropic, les alias pointent aujourd'hui vers Opus 5.5, Sonnet 5.5 et Haiku 5.5 ; la chronologie complète est dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude)). Haiku coûte une fraction d'Opus et de Sonnet (entrée/sortie) et, sur des tâches bien définies comme le pattern matching sur de nombreux fichiers, la classification et l'extraction structurée, la qualité est plus que suffisante.

Cas typique : vous devez auditer 50 fichiers PHP pour trouver lesquels utilisent `$wpdb->query()` avec une concaténation au lieu de `$wpdb->prepare()`. C'est une tâche de reconnaissance de patterns, pas de raisonnement architectural.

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

Vous êtes un scanner d'injections SQL pour WordPress.

Cherchez tous les fichiers qui appellent $wpdb->query(),
$wpdb->get_results(), $wpdb->get_var(), $wpdb->get_row()
avec des chaînes SQL qui concatènent des variables (`.` ou interpolation).

Pour chaque occurrence :
- Fichier et ligne
- Extrait de la requête incriminée
- Version corrigée avec $wpdb->prepare()

Ignorez les cas où la requête est 100 % statique (aucune variable).
```

L'agent principal (Opus, avec les réglages par défaut) coordonne et produit le rapport final ; le subagent (Haiku) fait le gros du travail de scan. La facture en tokens baisse sensiblement, et l'écart est plus large maintenant que l'agent principal tourne par défaut sur Opus, bien plus cher que Haiku. Le même principe vaut pour les extractions, les résumés et les classifications ; voir aussi la logique d'[`opusplan` au chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire) pour une autre application du pattern « le bon modèle pour chaque tâche ».

#### Qui décide du modèle d'un subagent

Le champ `model` du frontmatter n'est pas le seul levier. Quand il lance un subagent, Claude Code choisit le modèle dans cet ordre :

1. le paramètre `model` que Claude passe à l'invocation en question ;
2. le champ `model` du frontmatter du subagent, où `inherit` signifie « le modèle de la conversation principale » ;
3. la variable d'environnement `CLAUDE_CODE_SUBAGENT_MODEL`, si elle est définie avec un alias ou un ID de modèle ;
4. le modèle de la conversation principale.

`CLAUDE_CODE_SUBAGENT_MODEL` vaut aussi pour les teammates des Agent Teams et pour les agents des workflows, mais depuis la v2.1.251 c'est justement un **défaut** et non plus un override : le frontmatter et le choix par invocation ont la priorité. Si vous voulez vraiment un seul modèle pour tous les subagents, ajoutez `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257 ou ultérieure) ; définie seule, cette variable fait tourner tous les subagents sur le modèle de la conversation principale.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

Pour l'effet inverse, c'est-à-dire empêcher qu'un subagent démarre sur Opus quand l'agent principal le demanderait, il y a la syntaxe de permission sur les paramètres des outils introduite dans la v2.1.178 : la règle `Agent(model:opus)` dans la liste `deny` des permissions bloque les appels à l'outil `Agent` dont le paramètre `model` vaut `opus`. La règle agit sur l'entrée de l'outil, c'est-à-dire précisément sur le choix par invocation qui, dans l'ordre vu plus haut, a la priorité sur tout le reste ; le modèle d'un subagent personnalisé, lui, se gouverne directement dans son frontmatter. Avec la même famille de règles, `Agent(nom-agent)` dans `deny` désactive un subagent précis (y compris intégré, par exemple `Agent(Explore)`) et `Agent` sans parenthèses retire à Claude la possibilité de déléguer.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 Quand NE PAS les utiliser

Les subagents ne sont pas toujours le bon choix :

- **Tâches courtes**. Si la tâche demande de lire 2 ou 3 fichiers, l'agent principal le fait directement en moins de temps. Le surcoût de mise en place (description de la tâche au subagent, attente, lecture du résultat) dépasse le bénéfice.
- **Quand le résumé perd de l'information**. Si vous avez besoin que l'agent principal voie **le contenu** de certains fichiers, et pas seulement un résumé, la délégation vous handicape. Le subagent vous renvoie sa synthèse, pas les données brutes.
- **Travail itératif**. Si vous faites une refactorisation incrémentale qui demande des allers-retours continus (je modifie, je teste, je modifie encore), un subagent n'aide pas : l'agent principal est déjà le bon outil, simplement avec un `/compact` périodique pour ne pas gonfler le contexte.
- **Tâches à haut risque où vous voulez un contrôle direct**. Dans les opérations destructives (suppressions, force push, migrations de base de données), les erreurs d'interprétation du subagent coûtent cher : gardez-les sur l'agent principal en Plan Mode.

Dans le doute, partez avec l'agent principal : si vous constatez avoir lu 30 fichiers pour produire 200 tokens de sortie, c'était un travail pour un subagent.

#### Opus 5 et la tendance à déléguer

Avec Opus 5, cette section devient moins théorique. Le guide officiel d'Anthropic sur les prompts pour Opus 5 avertit que le modèle délègue aux subagents plus volontiers que ses prédécesseurs : la délégation est rentable sur des chantiers conséquents et vraiment indépendants, mais sur les petites tâches elle multiplie coûts et délais. Claude Code ajoute de lui-même une instruction qui freine la délégation sur Opus 5, mais seulement quand il utilise son propre system prompt, c'est-à-dire le preset `claude_code` ; si vous travaillez avec l'Agent SDK et un system prompt personnalisé (ou aucun), cette instruction manque et c'est à vous de l'écrire. Le guide propose cet exemple :

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

Une instruction de ce genre oriente le modèle mais ne le contraint pas. Pour une limite qui tienne quoi qu'il arrive, le même guide renvoie aux contrôles déterministes vus en [section 12.7](#127-le-parallélisme-les-patterns-de-délégation-multiple) : `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` et, dans l'Agent SDK, `max_budget_usd`.

### 12.10 Subagents, Skills et Hooks comparés

Parmi les mécanismes d'extension de Claude Code, il y en a **trois** qu'il est facile de confondre (le quatrième, MCP, est au [chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)). Il vaut la peine de les comparer côte à côte, parce qu'ils font des choses différentes et se combinent souvent.

| **Aspect** | **Subagent** | **Skill** | **Hook** |
|---|---|---|---|
| Ce que c'est | Agent spécialisé avec un contexte séparé | Playbook réutilisable inséré dans le contexte principal | Script qui intercepte les événements du cycle de vie |
| Qui l'écrit | Vous (fichier `.md` avec frontmatter YAML) | Vous (fichier `SKILL.md` avec frontmatter YAML) | Vous (commande shell, endpoint HTTP, outil MCP, prompt ou agent) |
| Comment il s'active | Délégation de l'agent principal ou `@agent-name` explicite | Correspondance automatique sur la `description` ou `/skill-name` | Automatiquement sur événement |
| Portée du contexte | Fenêtre de contexte séparée | Inline dans le contexte principal | Effet de bord ; peut injecter du contexte avec `additionalContext` |
| Sortie | Résumé à l'agent principal | Contenu intégré à la conversation | Décision (`allow/deny/ask` sur `PreToolUse`) ou action |
| Où ils vivent | `.claude/agents/`, `~/.claude/agents/`, plugin | `.claude/skills/`, `~/.claude/skills/`, plugin | Fichier `settings.json` (managed compris), plugin, frontmatter de skill et de subagent |
| Cas d'usage typique | Recherche isolée, revue spécialisée, tâches massives | Conventions de projet, playbooks récurrents, connaissance métier | Validation de commandes, audit, blocage d'opérations risquées |

En une ligne : **une Skill enrichit l'agent principal, un Subagent le remplace pour la tâche déléguée, un Hook fait quelque chose autour de l'agent principal sans en faire partie**.

Les trois mécanismes se **combinent** souvent : une Skill peut demander à l'agent principal de déléguer une certaine tâche à un Subagent précis, et ce Subagent peut avoir un Hook qui valide ses appels d'outils avant leur exécution.

Pour le traitement complet des Hooks (événements, types, exemples, sécurité), voir le [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code).

---

> ← [11. MCP : intégrer des services externes](11-mcp.md) | [Sommaire](README.md) | [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) →
