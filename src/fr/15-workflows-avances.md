# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins : des paquets distribuables](14-plugins.md) | [Sommaire](README.md) | [16. Les harness : Claude Code et les autres agents de code](16-harness.md) →

---

## 15. Workflows avancés et astuces

Les chapitres précédents ont expliqué les outils un par un : commandes, Plan Mode, mémoire, contexte, sécurité, skills, plugins, subagents, hooks. Ici, vous les combinez. Le chapitre comporte trois parties :

- quatre **workflows pratiques** pour le travail quotidien (15.1-15.4) ;
- huit **astuces** pour travailler plus vite (15.5-15.12) ;
- un panorama des façons dont Claude Code travaille en dehors d'une simple session de terminal (15.13).

### 15.1 Prendre en main un dépôt existant

```
Prompt: "Tu viens d'être affecté à ce projet. Analyse la
structure, identifie :
1. Les principaux patterns architecturaux (MVC, hexagonal, etc.)
2. Comment l'authentification est gérée
3. Où se trouvent les points d'intégration avec les services externes
4. Les conventions de nommage et de style
5. Les éventuelles dettes techniques évidentes

Produis un document d'onboarding dans docs/ONBOARDING.md.
Ne modifie aucun autre code."
```

**Pourquoi ça marche :**

- Objectif clair avec une liste numérotée
- Sortie précise (un fichier à un emplacement connu)
- Contrainte explicite (« ne modifie rien d'autre »)

### 15.2 La chasse aux bugs avec le TDD

```
Prompt: "Bug report : quand un utilisateur avec le rôle 'editor' essaie de
modifier un post 'private', il reçoit une erreur 500. Log joint :
[coller le log].

Workflow demandé :
1. Active le Plan Mode et analyse le code concerné
2. Écris D'ABORD un test qui reproduit le bug (il doit échouer)
3. Corrige le bug avec la modification MINIMALE nécessaire
4. Vérifie que le test passe
5. Lance la suite complète pour exclure toute régression"
```

**Pourquoi ça marche :**

- Impose une approche TDD disciplinée
- Évite les « corrections rapides » qui masquent le symptôme
- Le test écrit en premier devient la documentation du bug

### 15.3 Refactoriser en sécurité

```
Prompt: "Le module includes/class-order-processor.php est devenu
ingérable (800 lignes, responsabilités multiples). Je veux
le refactoriser.

Phase 1 — CARACTÉRISATION (Plan Mode) :
- Identifie toutes les responsabilités actuellement mélangées
- Propose une décomposition en classes plus petites
- Liste les tests qui DOIVENT exister avant de toucher au code

Arrête-toi ici et attends mon approbation du plan."
```

Après votre approbation :

```
"Passe à la Phase 2 :
- Écris les tests de caractérisation qui figent le
  comportement actuel
- Lance-les et confirme qu'ils passent tous
- Fais un commit avec le message 'test: caractérisation pré-refactoring'"
```

Et ensuite :

```
"Phase 3 — refactoring incrémental :
- Extrais une responsabilité à la fois
- Après chaque extraction, lance les tests
- Si ne serait-ce qu'UN test échoue, arrête-toi et demande"
```

### 15.4 Audit de performance

```
Prompt: "Analyse le build de production et identifie les 5 problèmes
de performance au plus fort impact. Pour chacun :
- Fichiers et lignes concernés
- Impact estimé (ms, Ko, requêtes HTTP)
- Correctif proposé
- Complexité du correctif (faible/moyenne/élevée)

Trie selon le ratio impact/complexité. Ne modifie rien."
```

Les astuces qui suivent (15.5-15.12) se lisent dans n'importe quel ordre.

### 15.5 Le mode Vim

Si vous venez de Vim, activez le mode dans `/config` → Editor mode. Vous aurez la navigation avec `hjkl` et les commandes `d`, `y`, `p` et similaires. Il ne concerne que l'**édition du prompt** dans la zone de saisie, pas les fichiers du projet, que Claude modifie de son côté.

Il est pratique pour les prompts longs et structurés que ce guide recommande. Avec `b`, `w` et `ciw`, vous corrigez un mot au milieu de dix lignes sans passer par les flèches. Si vous n'utilisez pas Vim, les raccourcis readline par défaut (section 4.7) suffisent au quotidien.

### 15.6 Les commandes slash personnalisées

Vous pouvez créer des commandes slash personnalisées en enregistrant des fichiers Markdown dans `.claude/commands/`. Le contenu du fichier est le prompt que Claude exécute quand vous invoquez la commande.

Les commandes personnalisées ont été fusionnées dans les **skills** (chapitre 10) : `.claude/commands/deploy.md` et `.claude/skills/deploy/SKILL.md` produisent le même `/deploy`. Le fichier unique fonctionne toujours et reste pratique pour des recettes courtes comme celles de cette section. Pour les nouveaux travaux, la documentation recommande la skill, qui peut avoir un dossier de fichiers de support.

#### Structure d'un fichier de commande

```markdown
---
description: Brève description affichée dans le sélecteur
allowed-tools: Read, Bash, Glob
argument-hint: "[zone-à-analyser]"
---

Ici le prompt de la commande. Vous pouvez utiliser $ARGUMENTS pour désigner
l'éventuel argument passé (ex. /security-audit src/auth).
```

Le **frontmatter YAML** est facultatif mais recommandé :

- `description` : apparaît dans le sélecteur `/` et dans la liste des commandes disponibles.
- `allowed-tools` : les outils que Claude peut utiliser **sans demander la permission** dans le tour où vous invoquez la commande. Au message suivant, la permission expire. Les autres outils restent disponibles avec les règles de permission habituelles. Pour en retirer pendant que la commande est active, utilisez `disallowed-tools`.
- `argument-hint` : la suggestion d'argument affichée dans le sélecteur.

Pour lire les arguments un par un, utilisez `$ARGUMENTS[0]`, `$ARGUMENTS[1]` et ainsi de suite. Les formes courtes `$0` et `$1` n'acceptent qu'un seul chiffre.

#### Exemple de base : un audit de sécurité

Le fichier est `.claude/commands/security-audit.md` :

```markdown
---
description: Audit OWASP top-10 pour le code PHP du plugin
allowed-tools: Read, Grep, Glob
---
Effectue un audit de sécurité centré sur :
1. Injection SQL dans les requêtes directes
2. XSS dans les sorties non échappées
3. CSRF sans vérification de nonce
4. Path traversal dans les opérations sur le système de fichiers
5. Identifiants codés en dur

Pour chaque problème trouvé : fichier, ligne, sévérité (low/medium/high/critical),
correctif suggéré.
```

#### Recette : `/audit-context` — un instantané de la consommation avant une tâche lourde

Le fichier est `.claude/commands/audit-context.md` :

```markdown
---
description: "Instantané du contexte : taille des configs, serveurs MCP actifs"
allowed-tools: Bash, Read
---
L'utilisateur vient de lancer /context et /usage : leurs sorties sont visibles
dans la conversation ci-dessus.

1. Lance wc -l CLAUDE.md .claude/settings.json 2>/dev/null pour mesurer
   la taille des fichiers de configuration du projet.
2. S'il existe, lis la section mcpServers de .mcp.json et liste les serveurs
   configurés au niveau du projet.

Puis résume en trois lignes : pourcentage de contexte utilisé (d'après les
données de /context), entrées les plus lourdes, et s'il y a quelque chose à faire
avant de continuer (compacter, désactiver un serveur MCP inutilisé, etc.).
```

La recette fonctionne en deux temps, parce que Claude **ne peut pas exécuter** lui-même `/context` et `/usage` (dont `/cost` est un alias). Ce sont des commandes de l'interface, qui vous sont réservées. Vous les lancez d'abord, puis vous invoquez `/audit-context`. Claude croise les données qui viennent de s'afficher avec la taille des fichiers de configuration. C'est la vérification préventive de la [section 8.4](08-contexte.md#84-la-commande-context-lire-et-agir), avec la synthèse rédigée par le modèle.

Avec l'outil Skill, en revanche, Claude peut invoquer les skills, les commandes personnalisées et les skills intégrées comme `/code-review`. Il peut aussi lancer quelques commandes intégrées, par exemple `/init` et `/security-review` (pour cette dernière, il peut vous demander confirmation).

#### Recette : `/snapshot` — préserver l'état avant de compacter

Le fichier est `.claude/commands/snapshot.md` :

```markdown
---
description: Enregistre un brief de la session dans docs/snapshots/ avant /compact
allowed-tools: Bash, Write
---
Avant de procéder à /compact ou /clear, crée un instantané textuel de
l'état actuel de la session.

1. Liste les fichiers modifiés : git diff --name-only HEAD (ou git status --short).
2. Résume en 10 puces au maximum les décisions d'architecture prises, les problèmes
   résolus et les tâches encore ouvertes.
3. Écris le résumé dans docs/snapshots/ sous le nom snapshot-YYYYMMDD-HHMM.md.

Le fichier d'instantané sert de brief pour la session suivante qui reprend
ce travail avec --resume. Reste concis : 200-300 mots, des puces,
pas d'introduction.
```

Lancez `/snapshot`, puis `/compact` : les détails importants restent dans un fichier et le contexte se libère. Quand vous reprenez avec `--resume`, le brief est déjà dans `docs/snapshots/`. Si le travail passe à un autre agent ou à un autre dossier, il y a la skill `handoff` ([section 10.3.6](10-skills.md#1036-mattpocockskills)).

> **Commande slash ou hook.** Les commandes slash personnalisées, c'est vous qui les invoquez quand vous en avez besoin. Les hooks (chapitre 13) se déclenchent tout seuls, à chaque événement auquel ils sont liés. Les deux se complètent : le hook de l'[Exemple E](13-hooks.md#exemple-e--sauvegarde-du-transcript-avant-compact) sauvegarde toujours le transcript, `/snapshot` écrit un résumé lisible.

### 15.7 Le mode headless pour la CI/CD

L'option `-p` (print) exécute Claude en mode non interactif, adapté aux pipelines :

```bash
# Exemple GitHub Actions
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

Avec `--output-format json`, la sortie est structurée et l'étape suivante peut la lire. S'il vous faut des champs précis, ajoutez `--json-schema` : le résultat suit le schéma et arrive dans le champ `structured_output`.

En CI, la même commande doit démarrer dans les mêmes conditions sur chaque machine. C'est le rôle de **`--bare`**, qui ne charge ni hooks, ni skills, ni plugins, ni serveurs MCP, ni auto memory, ni `CLAUDE.md`. Claude ne garde que les outils essentiels. La documentation recommande ce mode pour les scripts et les pipelines, et il deviendra à l'avenir le comportement par défaut de `-p`.

Avant de l'adopter, vérifiez deux points :

- **Authentification** : `--bare` ne lit ni les identifiants OAuth ni le trousseau du système, donc la connexion avec l'abonnement ne fonctionne pas. Il faut `ANTHROPIC_API_KEY`, ou un `apiKeyHelper` passé avec `--settings`. Amazon Bedrock, Google Cloud Agent Platform et Microsoft Foundry utilisent leurs propres identifiants, comme toujours.
- **Restrictions** : depuis la v2.1.286, seuls les serveurs MCP indiqués sur la ligne de commande sont connectés. Le modèle ne reçoit pas de system reminder et aucune tâche ne démarre en arrière-plan. Une commande shell qui atteint le timeout est arrêtée.

En CI, indiquez aussi le modèle avec son ID complet, pas avec un alias (voir les [options CLI essentielles](04-commandes.md#42-les-options-cli-essentielles)). Ainsi, le pipeline ne change pas de comportement quand l'alias passe à un nouveau modèle.

Dans un pipeline, personne ne peut répondre aux demandes de permission. Avec `--permission-prompts none`, tout ce qui demanderait une confirmation est refusé et l'exécution continue. Les règles de permission et le mode choisi décident de toute façon en premier.

```bash
claude -p "Mets à jour les dépendances et lance les tests" \
       --permission-mode auto --permission-prompts none
```

Le **code de sortie** indique à l'étape suivante comment l'exécution s'est passée : `0` si elle réussit, une autre valeur si elle échoue. Depuis la v2.1.337, `claude -p` sort avec `1` aussi quand l'auto mode n'a pas pu contrôler une action : un pipeline jusque-là vert peut donc échouer. Pour revenir au comportement précédent, il y a `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.

Attention aussi aux sessions reprises avec `-p --continue` ou `-p --resume`. Si la session a été créée avec un autre compte ou une autre clé API, l'exécution peut s'arrêter : cela arrive, par exemple, quand on passe de son ordinateur à la CI. Si ce passage est voulu, ajoutez `--allow-account-switch`.

Sur GitHub, inutile d'écrire à la main l'étape avec `claude -p` : il y a l'**action officielle** `anthropics/claude-code-action@v1`. Elle exécute Claude Code dans les workflows du dépôt et répond aux mentions `@claude` dans les issues et les pull requests. Si vous lui passez un `prompt`, elle démarre toute seule sur n'importe quel événement, cron compris.

Pour la configurer, lancez `/install-github-app` depuis une session dans le dépôt (cela ne fonctionne qu'avec github.com). La commande installe la GitHub App et prépare la pull request avec les fichiers du workflow. Elle enregistre aussi comme secret une clé API (`ANTHROPIC_API_KEY`) ou un token de l'abonnement (`CLAUDE_CODE_OAUTH_TOKEN`). Pour un secret partagé entre plusieurs dépôts, utilisez la clé API, parce que le token reste lié à l'abonnement de la personne qui l'a généré.

>
> **Les coûts du headless.** Avec la connexion de l'abonnement, `claude -p`, l'Agent SDK et les applications tierces consomment les limites normales du forfait. Anthropic avait annoncé un crédit mensuel séparé à partir du 15 juin 2026, mais ce jour-là elle a **suspendu** le changement. Avec une clé API, vous payez à la consommation.
>
> Depuis le 7 octobre 2026, les forfaits Max, Ultra et Team incluent des crédits API mensuels. Ils couvrent aussi `claude -p` et l'Agent SDK, si vous utilisez une clé API de la Console liée au forfait (chapitre 2). Ces données ont été vérifiées le 22 décembre 2026. Avant d'estimer les coûts d'un pipeline, consultez à nouveau la page de support officielle (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Le récapitulatif de session

Si vous quittez le terminal et revenez après quelques minutes, Claude Code affiche un résumé d'une ligne de ce qui s'est passé dans la session. Avec `/recap`, vous le demandez quand vous voulez.

Le récapitulatif automatique se prépare en arrière-plan. Il s'affiche si au moins trois minutes se sont écoulées depuis le dernier tour, si le terminal n'a pas le focus et si la session compte au moins trois tours. Il n'apparaît jamais deux fois de suite, ni en mode non interactif. Pour le désactiver, ouvrez `/config`, entrée **Session recap**. Automatique ou demandé, il est limité à 400 caractères.

Il ne remplace pas le transcript, mais il suffit pour retrouver le fil dans deux cas :

- **Vous revenez d'une réunion** et vous ne savez plus où vous en étiez avec Claude.
- **Vous passez le travail à un collègue**, ou à vous-même le lendemain, et vous devez raconter la session sans la relire en entier. S'il faut les détails, exportez la conversation avec `/export`.

### 15.9 Les checkpoints Git stratégiques

Avant une tâche risquée, demandez explicitement :

> *« Avant de continuer, fais un commit avec le message 'checkpoint pre-refactoring' pour qu'on ait un point de retour sûr. »*

Si quelque chose tourne mal, `git reset --hard` suivi du hash de ce commit vous ramène au point de départ. Attention : cette commande efface tout ce qui est venu après, y compris les modifications non commitées.

Claude Code enregistre aussi ses propres **checkpoints** : un à chaque prompt qui lance un tour, avec les fichiers modifiés par ses outils d'édition. Pour revenir en arrière, utilisez `/rewind` (alias `/checkpoint` et `/undo`), ou appuyez deux fois sur `Esc` quand la zone de saisie est vide. Depuis le menu, vous restaurez le code, la conversation ou les deux.

Les checkpoints ne suivent toutefois pas les fichiers touchés uniquement par des commandes Bash, comme un `rm` ou un `mv`. Pour les tâches risquées, le commit reste le point de retour le plus fiable.

### 15.10 Les forks de conversation

Un prompt n'a pas donné le résultat espéré et vous voulez le reformuler ? Ouvrez le menu de rewind de la [section 15.9](#159-les-checkpoints-git-stratégiques) et choisissez un message précédent. La conversation revient à ce point (et le code aussi, si vous le voulez) et vous retrouvez le prompt dans la zone de saisie, prêt à être modifié. Ce qui venait après sort de la conversation. Si la zone de saisie contient du texte, le double `Esc` se contente de la vider et garde le brouillon dans l'historique.

Pour essayer une autre voie **sans perdre** la conversation actuelle, il y a trois commandes :

- `/branch` crée une branche de la conversation et vous y déplace. L'originale reste et vous la retrouvez avec `/resume`. En ligne de commande, l'équivalent est `claude --continue --fork-session`.
- `/fork` copie la conversation dans une nouvelle session en arrière-plan, visible dans l'agent view (section 15.13). Vous continuez à travailler ici.
- `/subtask` confie une tâche annexe à un subagent qui hérite de toute la conversation. Le résultat revient dans cette session.

### 15.11 L'orchestration à grande échelle : les workflows dynamiques

Les Agent Teams (chapitre 12) coordonnent quelques agents qui dialoguent entre eux. Si le travail est vaste et se divise en de nombreuses parties indépendantes, Claude Code dispose des **workflows dynamiques**. Ce sont des scripts d'orchestration que le modèle écrit et exécute : ils lancent des dizaines de subagents en parallèle, recueillent les résultats et les synthétisent.

Le script tourne en arrière-plan et la session reste réactive. Les résultats intermédiaires sont dans le script : ils ne remplissent donc pas le contexte de la conversation.

Vous pouvez les lancer de trois façons :

- **Le mot-clé `ultracode`** dans un prompt lance un workflow pour cette seule tâche. Une demande en toutes lettres fonctionne aussi, par exemple « utilise un workflow ». Le mot ne compte que si c'est vous qui le tapez : dans un webhook ou dans un commentaire de pull request relayé dans la session, il ne lance rien. Vous pouvez le désactiver dans `/config` (entrée Ultracode keyword trigger).
- **Le paramètre Ultracode** laisse Claude décider : il planifie un workflow pour chaque demande conséquente. C'est un interrupteur dans le curseur de `/effort` : il s'active avec `Tab`, ou avec `/effort ultracode on` et `off`. Il ne change pas l'effort et reste allumé à n'importe quel niveau. Seul le démarrage avec `claude --effort ultracode` règle aussi l'effort sur `xhigh`.
- **`/deep-research <question>`** est un workflow prêt à l'emploi. Il cherche sur le web sous plusieurs angles, croise les sources, soumet les affirmations à un vote et renvoie un rapport avec les citations.

Avec le forfait Pro, les workflows dynamiques doivent d'abord être activés depuis l'entrée Dynamic workflows de `/config`. Pendant qu'ils tournent, **`/workflows`** affiche les phases, les agents actifs et les tokens dépensés, et permet de les mettre en pause ou de les arrêter. Depuis la v2.1.345, la touche `p` relance aussi un workflow qui a échoué ou qui a été arrêté. Les agents qui avaient déjà terminé ne repartent pas.

Pour la taille, il y a une **guideline**, un conseil donné à Claude sur le nombre d'agents à utiliser :

- `small` : moins de 5 agents, la valeur par défaut avec le forfait Pro ;
- `medium` : moins de 10, la valeur par défaut avec les autres forfaits ;
- `large` : moins de 50 ;
- `unrestricted` : aucune indication.

Elle se change depuis l'entrée Dynamic workflow size de `/config`, avec `/config workflowSizeGuideline=small` ou avec la clé `workflowSizeGuideline` dans un fichier de paramètres.

Les **plafonds stricts**, eux, sont au nombre de deux. Seize agents au maximum travaillent en parallèle, moins si la machine a peu de CPU. La variable `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` change ce nombre, de 1 à 256. Une seule exécution ne dépasse pas mille agents au total.

Si un workflow planifie plus de 25 agents, ou dépasse une estimation de 1,5 million de tokens, l'avertissement `Large workflow` s'affiche. Avec Ultracode allumé, il n'y a pas d'avertissement, parce qu'en l'activant vous avez déjà accepté les grandes exécutions.

Un workflow **consomme beaucoup plus de tokens** que la même demande dans une conversation normale, parce qu'il fait travailler de nombreux agents ensemble. Il est rentable quand le problème est vraiment grand : l'audit d'un monorepo entier, une migration sur des centaines de fichiers, une recherche qui ne tient pas dans une seule fenêtre de contexte. Pour une modification ciblée, l'agent principal suffit, avec éventuellement un subagent.

Allumez Ultracode pour une session de travail à grande échelle et éteignez-le tout de suite après. Avec un abonnement, chaque demande puise dans les limites de session et hebdomadaires, qui s'épuisent alors plus vite. Avant de lancer un workflow sur tout le dépôt, essayez-le sur un seul dossier. Regardez ensuite dans `/workflows` combien de tokens dépense chaque agent.

### 15.12 Donner un objectif vérifiable : `/goal`

Avec **`/goal`**, vous ne dites pas à Claude *quoi faire*, mais *quand il a fini*. Vous fixez une condition d'achèvement et Claude continue à travailler, tour après tour, jusqu'à ce qu'elle soit satisfaite.

Après chaque tour, un **évaluateur**, un modèle petit et rapide (en général Haiku), rend l'un de ces trois verdicts :

- *pas encore* : Claude continue et se sert de la justification comme guide pour le tour suivant ;
- *atteint* : l'objectif est clos ;
- *impossible* : la condition ne pourra jamais être satisfaite. L'objectif est clos et la justification reste dans le transcript.

Vous pouvez l'annuler à tout moment avec `/goal clear`. Un exemple :

```
/goal tous les tests dans test/auth passent et le lint est propre
```

La commande convient bien au travail fondé sur les tests : écrivez un test qui échoue, puis donnez comme objectif de le faire passer. Gardez quatre règles en tête :

- **Longueur** : la condition peut aller jusqu'à 8 000 caractères (4 000 avant la v2.1.354).
- **Limite de tours** : pour les tâches ouvertes, ajoutez une clause comme « arrête-toi après N tours ».
- **Preuves visibles** : l'évaluateur ne juge que ce que Claude montre dans la conversation. Il n'exécute pas de commandes de son côté.
- **Permissions** : `/goal` ne change pas le mode en cours. Pour que les tours se poursuivent sans vous, il faut l'auto mode, sinon Claude s'arrête pour demander.

Si un tour se termine par une **erreur**, tout dépend de son type. L'objectif est clos avec un avertissement si c'est à vous d'intervenir : authentification, crédit épuisé, modèle indisponible, contexte que la compaction n'arrive pas à libérer. Avec les autres erreurs, il reste actif. Dans les sessions interactives, Claude Code réessaie de lui-même jusqu'à trois fois après une surcharge ou une connexion perdue. Face à une limite d'utilisation, en revanche, il met l'objectif en pause.

Si un subagent ou une commande en arrière-plan sont encore en cours, l'évaluation est reportée. Après 30 minutes d'attente, un *check-in* se déclenche : Claude contrôle les tâches en cours et arrête celles qui sont bloquées. L'intervalle se règle avec `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`. La valeur `0` désactive à la fois les check-ins et les nouvelles tentatives automatiques.

`/goal` se combine bien avec les modèles adaptés au travail autonome de longue durée, comme Fable 5.2. C'est la forme la plus simple de ce que la [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering) appelle le *loop engineering*. Vous ne guidez pas chaque tour : vous concevez la condition d'arrivée, la vérification qui la démontre et la limite qui arrête la boucle. Les workflows dynamiques y ajoutent le travail en parallèle. Les boucles planifiées et les sessions en arrière-plan de la section suivante font sortir la boucle de la session ouverte. Si la condition est vague, la boucle tourne longtemps et consomme beaucoup sans arriver à un résultat.

### 15.13 Au-delà du terminal : sessions parallèles, planifiées et à distance

Jusqu'ici, le livre a supposé une session ouverte dans un terminal, avec vous devant. Mais Claude Code travaille aussi autrement : plusieurs sessions en parallèle, des prompts répétés à intervalles, des exécutions planifiées dans le cloud, des sessions locales pilotées depuis le téléphone.

Chaque session supplémentaire consomme les limites de l'abonnement comme une session interactive. Et plus vous laissez d'autonomie, plus ce que vous avez décidé avant compte : prompt, permissions, condition d'arrivée. Les données qui suivent sont celles de la documentation au 22 décembre 2026. Plusieurs de ces fonctionnalités sont encore en research preview.

#### Sessions parallèles : worktrees et agent view

*En bref : plusieurs sessions sur la même machine, chacune dans un worktree isolé, avec l'agent view pour les surveiller depuis un seul terminal.*

Deux sessions sur le même dépôt peuvent écraser mutuellement leurs modifications. Pour l'éviter, il y a `claude -w <nom>` (forme longue `--worktree`), qui démarre Claude dans un **git worktree** isolé sous `.claude/worktrees/<nom>`. C'est un checkout séparé, sur sa propre branche ; il faut au moins un commit dans le dépôt. Deux terminaux avec deux noms différents donnent deux sessions qui ne se touchent pas.

Pour ne pas garder dix terminaux ouverts, il y a l'**agent view** (en research preview), qui s'ouvre avec `claude agents`. Elle montre toutes les sessions en arrière-plan, réparties entre celles qui travaillent, celles qui attendent une réponse et celles qui sont terminées. Chaque prompt tapé là lance une nouvelle session. Avec la barre d'espace, vous voyez la dernière sortie et vous répondez sans entrer ; avec `Entrée`, vous ouvrez la conversation complète.

Une session peut passer en arrière-plan de trois façons :

- depuis le shell, `claude --bg "<prompt>"` l'y démarre directement ;
- dans une session, `/background` (alias `/bg`) l'y déplace et libère le terminal ;
- `/fork` en envoie une copie en arrière-plan.

Avant de modifier des fichiers, une session démarrée en arrière-plan (depuis l'agent view, avec `--bg` ou avec `/fork`) se déplace d'elle-même dans son propre worktree. Celle que vous déplacez avec `/background`, en revanche, continue à modifier les fichiers là où elle travaillait déjà. Et dans un dépôt sans commit, toutes modifient directement le dossier. Les sessions survivent à la fermeture du terminal et à la mise en veille de l'ordinateur, mais s'arrêtent à l'extinction.

**Commitez avant de supprimer une session** : son worktree est supprimé avec elle, y compris les modifications non commitées. Et surveillez le quota : dix sessions en parallèle le consomment environ dix fois plus vite qu'une seule. En général, au-delà de trois ou quatre sessions, vous n'arrivez plus à relire tout ce qu'elles produisent.

#### Répéter un prompt : `/loop`

*En bref : le même prompt répété à intervalles tant que la session reste ouverte.*

`/loop` est une skill intégrée qui répète un prompt tant que la session reste ouverte. Par exemple, `/loop 5m vérifie si le déploiement est terminé` l'exécute toutes les cinq minutes.

- **Sans intervalle**, c'est Claude qui choisit à chaque fois une attente entre une minute et une heure. La boucle prend fin quand un tour se termine sans planifier le suivant.
- **Sans prompt**, elle exécute une maintenance prédéfinie : poursuivre le travail en suspens, s'occuper de la pull request de la branche, faire du ménage. Vous pouvez la remplacer par un fichier `.claude/loop.md`.

Elle convient pour surveiller un build ou une review pendant quelques heures. Elle s'arrête avec la session, et les tâches récurrentes expirent de toute façon après 30 jours (7 avant la v2.1.330). Si le prompt lance une skill qui déclare `allowed-tools` ou des hooks, Claude demande la permission. Pour l'éviter, ajoutez `Skill(nom)` à `permissions.allow`.

La différence avec `/goal` tient à ce qui lance le tour suivant. `/goal` repart dès que le précédent se termine et s'arrête une fois la condition satisfaite ; `/loop` repart à l'expiration d'un intervalle.

#### Mener une pull request à son terme : `/ship` et `/steward`

*En bref : Claude ouvre la pull request, la relit et corrige la CI et les commentaires ; le merge vous revient.*

`/ship` est une skill intégrée à lancer quand la modification est terminée. Elle commite, fait le push, ouvre la pull request si elle n'existe pas et la relit avec `/code-review`. Ensuite, elle la **surveille** tant que la session reste ouverte : elle corrige les contrôles en échec, résout les conflits et répond aux commentaires des relecteurs. `/steward` saute la review initiale et surveille une pull request déjà ouverte.

Elles fonctionnent sur GitHub, GitLab, Bitbucket et Azure DevOps. Sur GitHub, il faut la CLI `gh`, déjà connectée à votre compte. Pour qu'elles avancent sans vous, il faut l'auto mode et un ordinateur allumé. La surveillance dure 7 jours au maximum, prend fin si vous fermez la session et s'arrête avec `/ship stop`.

Avant de lancer `/ship`, vérifiez quatre points :

- **Fichiers locaux** : elle peut commiter toutes les modifications non commitées, y compris les nouveaux fichiers. Regardez `git status` et mettez de côté ce qui est étranger à la modification, avec `git stash push -u -- <fichier>`.
- **Secrets** : elle ne les reconnaît qu'au nom du fichier, comme `.env`. Une clé écrite dans un autre fichier finit dans le commit.
- **Merge** : Claude a pour instruction de ne pas le faire, mais il travaille avec vos identifiants. Si l'auto-merge est actif, la pull request peut être fusionnée dès que les contrôles passent. Désactivez-le et protégez la branche de destination.
- **Confiance** : pendant la surveillance, le code de ceux qui écrivent sur votre branche ou sur la branche de destination peut s'exécuter sur votre ordinateur. N'utilisez les deux commandes que si vous faites confiance à toutes ces personnes.

#### Le travail planifié : cloud scheduled tasks et tâches Desktop

*En bref : des exécutions planifiées sans session ouverte, dans le cloud avec les cloud scheduled tasks ou en local avec les tâches Desktop.*

Pour une exécution qui ne dépend pas d'une session ouverte, il y a deux voies.

Les **cloud scheduled tasks**, qui s'appelaient auparavant routines, sont des configurations enregistrées avec un prompt, un dépôt et des connecteurs. Elles tournent sur l'infrastructure cloud d'Anthropic, même portable fermé. Elles sont en research preview avec les forfaits Pro, Max, Ultra, Team et Enterprise. Elles se créent sur claude.ai/code/routines, depuis l'application Desktop ou depuis la CLI avec `/schedule` (alias `/routines`), par exemple `/schedule daily PR review at 9am`. Elles démarrent à heure fixe, avec un intervalle minimum d'une heure, ou bien via l'API et sur des événements GitHub.

Elles travaillent en autonomie, en général en auto mode, sur un clone frais du dépôt et non sur vos fichiers locaux. Si une action exige malgré tout une permission, l'exécution attend que vous répondiez depuis sa page. **Tout ce qu'elles font apparaît à votre nom** : commits, pull requests, messages sur les connecteurs. Ne leur donnez que les dépôts et les connecteurs nécessaires.

Les **tâches planifiées de Desktop** sont l'alternative locale. Elles ont accès à vos fichiers et à vos outils, mais ne démarrent que si l'application est ouverte et l'ordinateur éveillé. Au réveil, Desktop rattrape une seule exécution manquée des sept derniers jours. Une tâche de neuf heures peut donc démarrer à vingt-trois heures, et le prompt doit le prévoir.

#### Piloter à distance : Remote Control

*En bref : une session qui tourne sur votre machine, suivie et guidée depuis le téléphone ou le navigateur.*

Remote Control relie claude.ai/code ou l'application mobile de Claude à une session qui **continue de tourner sur votre machine**. Système de fichiers, serveurs MCP et configuration restent locaux. Le téléphone ou le navigateur affichent la session et lui envoient vos messages.

Il se lance de trois façons :

- `claude remote-control`, en mode serveur ;
- `claude --remote-control`, pour une session interactive que vous utilisez aussi depuis le terminal ;
- `/remote-control`, dans une session existante. `/remote-control off` la déconnecte et `/rename` lui donne un nom.

Le processus local ne fait que des requêtes HTTPS sortantes et n'ouvre aucun port entrant. L'ordinateur doit rester allumé, avec le processus `claude` en cours d'exécution. Il faut un **abonnement** : les clés API ne sont pas prises en charge. Il ne fonctionne pas avec Amazon Bedrock, Google Cloud Agent Platform ou Microsoft Foundry, ni derrière une passerelle.

#### Les sessions cloud

*En bref : une session sur une machine virtuelle d'Anthropic, qui travaille sur un clone du dépôt même portable fermé.*

Une session cloud tourne sur une machine virtuelle gérée par Anthropic. Vous la lancez depuis claude.ai/code (Claude Code on the web), depuis l'onglet Code de l'application mobile ou depuis Desktop, en choisissant **Cloud** à la place de Local. Depuis le terminal, la commande est `claude --cloud "<task>"` ; l'ancien `--remote` est un alias déprécié.

La machine clone le **remote GitHub** sur la branche courante, pas votre checkout : faites d'abord le push des commits locaux. Dans certains cas, par exemple si le dépôt n'a pas de remote, `claude --cloud` envoie plutôt une copie du dépôt local. Pour cloner depuis un remote et ouvrir des pull requests, il faut GitHub.

Pour ramener dans le terminal la conversation et la branche d'une session cloud, utilisez `claude --teleport`, ou `/teleport` dans une session. Depuis le terminal, l'inverse n'est pas possible : une session locale déjà démarrée ne peut pas être envoyée dans le cloud. Les sessions cloud partagent les limites d'utilisation avec le reste du compte.

#### L'application Desktop et l'Agent SDK

*En bref : une interface graphique pour les mêmes mécanismes et une bibliothèque pour intégrer la boucle agentique dans votre propre application.*

L'**application Desktop** (macOS et Windows, Linux en bêta) a un onglet Code avec des sessions parallèles isolées et la relecture visuelle des diffs. Elle montre aussi l'aperçu de l'application en cours d'exécution et l'état des pull requests. Choisissez-la si vous préférez une interface graphique : les mécanismes sont ceux décrits plus haut.

L'**Agent SDK** est une bibliothèque Python et TypeScript avec la même boucle agentique que Claude Code : outils, permissions, sessions et hooks. Il sert quand l'agent doit vivre dans votre propre application. Pour les produits destinés à des tiers, sauf autorisation, Anthropic exige l'authentification par clé API et non par la connexion à claude.ai.

Partez de la session interactive. Passez à un mode plus autonome seulement quand la tâche est répétitive, vérifiable et a une condition d'arrivée claire. Si vous n'arrivez pas à écrire le `/goal` d'un travail, ce travail n'est pas prêt à tourner la nuit dans le cloud. Le tableau compare les modes.

| Mode | Où ça tourne | Quand l'utiliser | Limites principales |
|-----|-----|------|--------|
| `claude -w` | Votre machine, worktree | Deux ou trois tâches parallèles que vous suivez | Un terminal par session |
| Agent view (`claude agents`, `--bg`) | Votre machine, en arrière-plan | Plusieurs tâches indépendantes à surveiller | Research preview ; s'arrête à l'extinction ; quota multiplié |
| `/loop` | Session ouverte | Polling de builds, déploiements, PR | S'arrête avec la session ; expire après 30 jours |
| `/ship`, `/steward` | Session ouverte | Mener une pull request jusqu'au merge | Commite les modifications locales ; utilise vos identifiants ; 7 jours maximum |
| Tâches Desktop | Votre machine, application ouverte | Travail récurrent sur des fichiers locaux | Ordinateur éveillé ; rattrape une seule exécution |
| Cloud scheduled task (`/schedule`) | Cloud Anthropic | Travail récurrent ou sur événements, sans vous | Research preview ; clone frais ; agit en votre nom |
| Remote Control | Votre machine | Suivre depuis le téléphone une session locale | Abonnement seulement ; ordinateur allumé |
| Session cloud (`--cloud`) | Cloud Anthropic | Tâches longues à lancer et à reprendre ailleurs | GitHub pour cloner et ouvrir des pull requests ; consomme les limites du compte |
| Agent SDK | Votre processus | Des agents dans votre propre application | Du code à écrire et à maintenir ; avec l'abonnement, consomme les limites du forfait (voir Annexe A, entrée Agent SDK) |

---

> ← [14. Plugins : des paquets distribuables](14-plugins.md) | [Sommaire](README.md) | [16. Les harness : Claude Code et les autres agents de code](16-harness.md) →
