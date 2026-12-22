# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins : des paquets distribuables](14-plugins.md) | [Sommaire](README.md) | [16. Les harness : Claude Code et les autres agents de code](16-harness.md) →

---

## 15. Workflows avancés et astuces

Les chapitres précédents ont posé les fondations conceptuelles : commandes, Plan Mode, mémoire, contexte, sécurité, skills, plugins, subagents, hooks. Ce chapitre est la boîte à outils : d'abord quatre **workflows pratiques** (15.1-15.4) qui combinent ces fondations dans des scénarios concrets d'usage quotidien, puis huit **astuces** (15.5-15.12) pour qui veut pousser plus loin l'efficacité de l'outil, et enfin un panorama (15.13) des façons dont Claude Code travaille en dehors de la session de terminal unique.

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
- Évite les « corrections rapides » qui masquent les symptômes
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

Après approbation :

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

Trie par rapport impact/complexité. Ne modifie rien."
```

Les astuces qui suivent (15.5-15.12) sont des trucs isolés, à piocher à volonté quand le cas d'usage se présente.

### 15.5 Le mode Vim

Si vous venez de Vim, activez le mode dans `/config` → Editor mode (l'ancienne commande `/vim` a été retirée dans la v2.1.92) : vous aurez la navigation avec `hjkl` et les commandes `d`, `y`, `p`, etc. Il vaut la peine d'en préciser le périmètre : le mode concerne l'**édition du prompt** que vous composez dans la zone de saisie, pas les fichiers du projet, que Claude modifie de son côté. Il devient précieux justement sur les prompts longs et structurés que ce guide encourage, où corriger un mot au milieu de dix lignes avec les flèches est un supplice et avec `b`, `w`, `ciw` ne prend qu'un instant. Si Vim ne fait pas partie de votre vie, ignorez cette astuce sans culpabilité : les raccourcis readline par défaut (section 4.7) couvrent déjà bien l'édition quotidienne.

### 15.6 Les commandes slash personnalisées

Vous pouvez créer des commandes slash personnalisées en enregistrant des fichiers Markdown dans `.claude/commands/` : le fichier devient le prompt que Claude exécute quand vous invoquez la commande. Depuis que les commandes personnalisées ont été absorbées par les skills (chapitre 10), `.claude/commands/deploy.md` et `.claude/skills/deploy/SKILL.md` produisent le même `/deploy` et fonctionnent de la même façon : le format à fichier unique continue de fonctionner et reste pratique pour les recettes courtes de cette section, tandis que pour les nouveaux travaux la documentation recommande la skill, qui ajoute un dossier pour les fichiers de support et le contrôle sur qui peut l'invoquer.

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
- `allowed-tools` : liste des outils que Claude peut utiliser **sans demander la permission** dans le tour où vous invoquez la commande ; la permission expire au message suivant. Le champ pré-approuve mais ne restreint pas : tous les autres outils restent disponibles et suivent les règles de permission habituelles. Pour retirer vraiment des outils pendant que la commande est active, on utilise `disallowed-tools`.
- `argument-hint` : chaîne affichée dans le sélecteur comme suggestion pour l'argument.

#### Exemple de base : un audit de sécurité

```markdown
<!-- .claude/commands/security-audit.md -->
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

```markdown
<!-- .claude/commands/audit-context.md -->
---
description: Instantané du contexte : taille des configs, serveurs MCP actifs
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

Un avertissement important sur le fonctionnement : le modèle **ne peut pas exécuter** les commandes intégrées de l'interface comme `/context` et `/usage` (dont `/cost` est aujourd'hui un alias) depuis une commande personnalisée, parce que ce sont des commandes de l'interface réservées à l'utilisateur (l'outil Skill permet à Claude d'invoquer des skills, des commandes personnalisées, des skills intégrées comme `/code-review`, dont `/review` est devenu un alias dans la v2.1.223, et une poignée de commandes intégrées explicites comme `/init` et `/security-review`, mais pas les commandes d'inspection de la session). La recette fonctionne donc en deux temps : vous lancez `/context` et `/usage`, puis vous invoquez `/audit-context` et Claude croise les données qui viennent de s'afficher à l'écran avec la taille des fichiers de configuration. C'est l'équivalent de la vérification préventive décrite dans la [section 8.4](08-contexte.md#84-la-commande-context-lire-et-agir), avec la synthèse finale produite par le modèle.

#### Recette : `/snapshot` — préserver l'état avant de compacter

```markdown
<!-- .claude/commands/snapshot.md -->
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

Depuis une session : `/snapshot` suivi de `/compact` est la séquence qui préserve les détails clés sans garder tout le transcript dans le contexte, pour que la prochaine session `--resume` trouve le brief prêt dans `docs/snapshots/`.

> **Commande slash ou hook.** Les commandes slash personnalisées sont **à la demande** : c'est vous qui les invoquez quand vous en avez besoin. Les hooks (chap. 13) sont **automatiques** : ils se déclenchent sur des événements du cycle de vie indépendamment de votre décision. Par exemple, la sauvegarde du transcript de l'[Exemple E](13-hooks.md#exemple-e--sauvegarde-du-transcript-avant-compact) du chap. 13 est complémentaire de `/snapshot` : le hook sauvegarde automatiquement, la commande slash produit un résumé lisible.

### 15.7 Le mode headless pour la CI/CD

L'option `-p` (print) exécute Claude en mode non interactif, idéal pour les pipelines :

```bash
# Exemple GitHub Actions
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

`--output-format json` produit une sortie structurée que les étapes suivantes peuvent parser ; en lui associant `--json-schema` vous obtenez un résultat conforme à un schéma précis, renvoyé dans le champ `structured_output`, pratique quand une étape en aval doit lire des champs connus.

Pour la CI, ce qui compte, c'est la **reproductibilité** : la même commande doit donner le même résultat sur chaque machine. L'option `--bare` sert exactement à cela, parce qu'elle saute la découverte automatique des hooks, skills, plugins, serveurs MCP, auto memory et `CLAUDE.md`, ne laissant à Claude que les outils essentiels et aucune configuration locale qui varie d'un poste à l'autre. La documentation la présente comme le mode recommandé pour les scripts et les pipelines, destiné à devenir le défaut de `-p` dans une version future. Deux détails comptent avant de l'adopter. Le premier est l'authentification : en mode bare, Claude Code ne lit jamais les identifiants OAuth ni le trousseau du système, donc la connexion de l'abonnement ne fonctionne pas et il faut `ANTHROPIC_API_KEY` (ou un `apiKeyHelper` passé avec `--settings`), tandis qu'Amazon Bedrock, Google Cloud Agent Platform et Microsoft Foundry continuent d'utiliser leurs propres identifiants. Le second est que depuis la v2.1.286 le mode est encore plus restrictif : seuls les serveurs MCP indiqués sur la ligne de commande sont connectés, le modèle ne reçoit pas de system reminder, aucune tâche en arrière-plan ne démarre et une commande shell qui atteint le timeout est arrêtée au lieu de passer en arrière-plan. Toujours au nom de la reproductibilité, en CI il vaut mieux fixer le modèle avec son ID complet plutôt qu'avec un alias (comme le rappellent les [options CLI essentielles](04-commandes.md#42-les-options-cli-essentielles)), pour que le pipeline ne change pas de comportement quand un alias se met à pointer vers un nouveau modèle.

Sur GitHub, inutile d'écrire à la main l'étape avec `claude -p` : l'action officielle `anthropics/claude-code-action@v1` exécute Claude Code dans les workflows du dépôt, répond aux mentions `@claude` dans les issues et les pull requests ou, si vous lui passez un `prompt`, tourne automatiquement sur n'importe quel événement, cron compris. Le moyen le plus rapide de la configurer est de lancer `/install-github-app` depuis une session dans le dépôt (cela ne fonctionne qu'avec les dépôts hébergés sur github.com) : la commande installe la GitHub App, enregistre comme secret une clé API (`ANTHROPIC_API_KEY`) ou un token de l'abonnement (`CLAUDE_CODE_OAUTH_TOKEN`) et prépare la pull request avec les fichiers du workflow. Pour un secret partagé entre plusieurs dépôts, la documentation recommande la clé API, parce que le token OAuth reste lié à l'abonnement de la personne qui l'a généré.

>
> **Les coûts du headless.** Anthropic avait annoncé qu'à partir du 15 juin 2026 l'usage de `claude -p`, de l'Agent SDK et de la GitHub Action sur les plans par abonnement sortirait des limites de l'abonnement pour puiser dans un crédit mensuel Agent SDK séparé. Le 15 juin, le changement a été **suspendu** : début octobre 2026 (date de la dernière vérification sur la page de support citée à la fin de cet encadré), `claude -p`, l'Agent SDK et les applications tierces continuent de puiser dans les limites normales de l'abonnement et le crédit annoncé n'est pas disponible ; Anthropic a déclaré qu'elle communiquerait toute nouveauté avant son entrée en vigueur. Avec une clé API, en revanche, on paie à la consommation comme toujours, et c'est la voie qu'Anthropic elle-même indiquait pour l'automatisation partagée en production. Avant d'estimer les coûts d'un pipeline, mieux vaut revérifier la page de support officielle (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Le récapitulatif de session

Si vous quittez le terminal et revenez après quelques minutes d'inactivité, Claude Code affiche automatiquement un récapitulatif d'une ligne de ce qui s'est passé dans la session ; vous pouvez de toute façon le forcer à tout moment avec `/recap`. D'après la documentation d'octobre 2026, le récapitulatif automatique se prépare en arrière-plan quand au moins trois minutes se sont écoulées depuis le dernier tour terminé et que le terminal n'a pas le focus, n'apparaît que dans les sessions d'au moins trois tours et jamais deux fois de suite, et se désactive dans `/config` à l'entrée **Session recap** ; le récapitulatif automatique comme celui de `/recap` sont limités à 400 caractères et n'apparaissent jamais en mode non interactif. Précisément parce qu'il tient en une ligne, le récapitulatif ne remplace pas le transcript, mais il suffit à retrouver le fil, et il est précieux dans deux scénarios récurrents : le **changement de contexte personnel**, quand vous revenez d'une réunion et ne savez plus où vous en étiez avec l'agent, et le **handoff**, quand vous devez raconter à un collègue (ou à vous-même le lendemain, par exemple via `/export`) ce qui s'est passé dans la session sans relire tout le transcript.

### 15.9 Les checkpoints Git stratégiques

Avant une tâche risquée, demandez explicitement :

> *« Avant de continuer, fais un commit avec le message 'checkpoint pre-refactoring' pour qu'on ait un point de retour sûr. »*

Si quelque chose tourne mal, `git reset --hard` suivi du hash de ce commit vous ramène au point de départ, en effaçant tout ce qui a été fait ensuite (y compris les modifications non commitées, donc utilisez-le en connaissance de cause).

Claude Code a aussi son propre filet de sécurité : à chaque prompt qui démarre un tour, il enregistre un checkpoint des fichiers modifiés par ses outils d'édition, et `/rewind` (alias `/checkpoint` et `/undo`) ou bien `Échap` pressé deux fois avec la zone de saisie vide ouvre le menu pour restaurer le code, la conversation ou les deux. Les checkpoints ne suivent toutefois pas les modifications faites par des commandes Bash, comme un `rm` ou un `mv`, et ne remplacent pas le contrôle de version : pour les tâches risquées, le commit explicite reste le point de retour le plus fiable.

### 15.10 Les forks de conversation

Depuis le menu de rewind de la [section 15.9](#159-les-checkpoints-git-stratégiques), choisissez un message précédent : vous ramenez la conversation (et éventuellement le code) à ce point et retrouvez le prompt d'origine dans la zone de saisie, prêt à être réécrit. C'est utile quand un prompt n'a pas donné le résultat espéré et que vous voulez le reformuler, mais la suite de la conversation est rembobinée ; si la zone de saisie contient du texte, le double `Échap` se contente de la vider, en sauvegardant le brouillon dans l'historique.

Quand vous voulez au contraire essayer une autre voie **sans perdre** la conversation telle qu'elle est, les commandes à connaître en octobre 2026 sont au nombre de trois, et depuis la v2.1.212 il ne faut plus les confondre :

- `/branch` crée une branche de la conversation à ce point et vous y déplace, en conservant l'originale, que vous retrouvez avec `/resume` (en ligne de commande, l'équivalent est `claude --continue --fork-session`).
- `/fork` copie la conversation dans une nouvelle session en arrière-plan, visible dans l'agent view (section 15.13), pendant que vous continuez à travailler ici ; la commande se comporte ainsi depuis la v2.1.212.
- `/subtask` confie une tâche annexe à un subagent qui hérite de toute la conversation et rapporte le résultat dans cette session : c'est le comportement que `/fork` avait avant la v2.1.212.

### 15.11 L'orchestration à grande échelle : les workflows dynamiques

Les Agent Teams (chapitre 12) coordonnent quelques agents qui dialoguent entre eux ; quand le travail est au contraire vaste et parallélisable sur de nombreux fronts, Claude Code peut monter d'un cran avec les **workflows dynamiques**. Ce sont des scripts d'orchestration que le modèle lui-même génère et exécute : au lieu de déléguer une tâche à un subagent à la fois, il écrit un petit programme qui lance des dizaines de subagents en parallèle, en recueille les résultats et les synthétise. Le script tourne en arrière-plan et la session reste réactive ; surtout, les résultats intermédiaires vivent dans le script et non dans le contexte de la conversation, qui ne gonfle donc pas.

Il y a trois façons de les mettre en route :

- Le mot-clé **`ultracode`** dans un prompt lance un workflow pour cette seule tâche, sans changer les réglages de la session (avant la v2.1.160 le mot était `workflow`) ; le demander en toutes lettres, par exemple « utilise un workflow », vaut aussi comme demande explicite. Le mot-clé ne compte que dans un prompt que vous tapez vous-même : depuis la v2.1.210 il ne lance rien s'il arrive d'un webhook ou d'un commentaire de pull request relayé dans la session, et si vous le trouvez envahissant, vous pouvez le désactiver dans `/config` (entrée Ultracode keyword trigger).
- **Ultracode** comme réglage de session laisse Claude décider quand une tâche mérite un workflow, et il en planifie un pour chaque demande conséquente. Depuis la v2.1.284 c'est un interrupteur à part dans le curseur de `/effort` (il s'active avec `Tab`, ou avec `/effort ultracode on` et `off`) : il ne force plus l'effort `xhigh` et reste allumé à n'importe quel niveau, tandis que le démarrage avec `claude --effort ultracode` règle aussi `xhigh`.
- **`/deep-research <question>`** est un workflow prêt à l'emploi : il distribue des recherches web sur plusieurs sources, les croise, vote les affirmations et renvoie un rapport avec les citations.

Sur les plans Pro, les workflows dynamiques doivent d'abord être activés à l'entrée Dynamic workflows de `/config`. Pendant qu'ils tournent, **`/workflows`** affiche l'avancement (phases, agents actifs, tokens dépensés) et permet de mettre en pause ou d'arrêter.

La taille se gouverne à deux niveaux. Le premier est une **guideline** qui dit à Claude combien d'agents viser, et c'est un conseil, pas un plafond : `small` (moins de 5 agents), `medium` (moins de 10), `large` (moins de 50) ou `unrestricted`. Le défaut est `medium`, dont la v2.1.271 a abaissé le seuil de 15 à 10 agents ; depuis la même version, sur un plan Pro, on part au contraire de `small`. On le change à l'entrée Dynamic workflow size de `/config`, avec `/config workflowSizeGuideline=small` ou avec la clé `workflowSizeGuideline` dans un fichier de settings. Le second niveau, ce sont les limites strictes du runtime : par défaut, seize agents au maximum travaillent en parallèle (moins si la machine a peu de CPU, et depuis la v2.1.269 la variable `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` accepte des valeurs de 1 à 256) et une seule exécution ne dépasse pas mille agents au total. Quand un workflow planifie plus de 25 agents, ou une estimation de plus de 1,5 million de tokens, la ligne d'avancement affiche un avertissement `Large workflow`, qui n'apparaît pas avec Ultracode allumé parce que l'activer revient à accepter les grandes exécutions.

Le revers de la médaille, c'est le coût : une tâche traitée comme workflow consomme beaucoup plus de tokens que la même demande dans une conversation normale, parce qu'elle met de nombreux modèles au travail ensemble. Cela vaut la peine quand l'échelle du problème le justifie vraiment, par exemple un audit qui traverse tout un monorepo, une migration sur des centaines de fichiers ou une recherche qui exige de lire plus que ce qui tient dans une seule fenêtre de contexte. Pour la modification ciblée isolée, l'agent principal, avec éventuellement un subagent, reste le bon choix. Pour la même raison, Ultracode doit être allumé pour une session de travail à grande échelle et éteint tout de suite après : avec un abonnement, chaque demande puise dans les limites de session et hebdomadaires, qui s'épuisent plus vite avec l'interrupteur allumé. Avant de lancer un workflow sur tout le dépôt, la documentation suggère de l'essayer sur une petite portion, un dossier plutôt que tout le code, et de regarder dans `/workflows` combien de tokens dépense chaque agent.

### 15.12 Donner un objectif vérifiable : `/goal`

Il existe un moyen de dire à Claude non pas *quoi faire* mais *quand il a fini* : la commande **`/goal`** fixe une condition d'achèvement et laisse le modèle continuer à travailler, tour après tour, jusqu'à ce que cette condition soit satisfaite. Après chaque tour, un évaluateur, un modèle petit et rapide (en principe Haiku), vérifie si l'objectif est atteint, pour que la boucle ne continue pas à l'infini. L'évaluateur renvoie l'un de trois verdicts : *pas encore* (Claude continue en utilisant la justification comme guide pour le tour suivant), *atteint* (l'objectif se ferme) ou *impossible*, quand il juge que la condition ne pourra jamais être satisfaite, et dans ce cas aussi l'objectif se ferme de lui-même avec la justification dans le transcript. Vous pouvez de toute façon le réinitialiser à tout moment avec `/goal clear`.

```
/goal tous les tests dans test/auth passent et le lint est propre
```

C'est le complément naturel des workflows fondés sur la vérification (écrire un test qui échoue, puis demander de le faire passer) : au lieu de vérifier vous-même à chaque étape, vous déléguez la vérification à une condition explicite. Quelques limites à garder en tête : la condition ne peut pas dépasser 4 000 caractères, il vaut mieux ajouter une clause de sécurité du type « arrête-toi après N tours » pour les tâches ouvertes, et l'évaluateur ne juge que ce que Claude expose dans la conversation, il n'exécute pas de commandes de son côté. `/goal` ne change pas le mode de permission : pour que les tours se poursuivent sans vous, il faut l'auto mode, sinon Claude s'arrête pour demander comme d'habitude.

La boucle est plus robuste qu'il n'y paraît, et il vaut mieux savoir comment elle se comporte quand quelque chose tourne mal. Une erreur qui exige votre intervention (authentification, crédit épuisé, contexte que la compaction n'arrive pas à libérer, modèle indisponible) ferme l'objectif avec un avertissement ; les autres erreurs le laissent actif, et dans les sessions interactives, depuis la v2.1.269, Claude Code réessaie de lui-même après une surcharge ou une connexion perdue, jusqu'à trois fois, ou met l'objectif en pause devant une limite d'utilisation. Si un subagent ou une commande en arrière-plan sont encore en cours, l'évaluation glisse au tour suivant, et après 30 minutes d'attente un *check-in* se déclenche, dans lequel Claude vérifie les tâches en cours et arrête celles qui sont bloquées (l'intervalle se règle avec `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`, et `0` désactive à la fois les check-ins et les tentatives automatiques). Elle se combine bien avec les modèles à longue autonomie comme Fable 5.1, auxquels il est logique d'assigner un objectif et de les laisser travailler jusqu'au résultat.

`/goal` est la forme la plus simple de ce que la [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering) appelle le *loop engineering* : au lieu de guider chaque tour, vous concevez la boucle qui travaille sans vous, c'est-à-dire la condition d'arrivée, la vérification qui la démontre et la limite qui l'arrête. Les workflows dynamiques de la section précédente ajoutent la dimension parallèle, et les boucles planifiées et les sessions en arrière-plan de la section suivante la déplacent hors de la session ouverte ; dans tous les cas, le travail de conception reste le vôtre, et une boucle avec une condition vague tourne longtemps et consomme beaucoup sans arriver nulle part.

### 15.13 Au-delà du terminal : sessions parallèles, planifiées et à distance

Tout le livre, jusqu'ici, suppose une session ouverte dans un terminal avec vous devant. Au cours de l'année 2026, Claude Code a pourtant multiplié les endroits où il peut travailler : plusieurs sessions en parallèle sur la même machine, des prompts répétés à intervalles, des exécutions planifiées dans le cloud, des sessions locales pilotées depuis le téléphone. Ce sont des outils utiles, mais aucun n'est gratuit : chaque session supplémentaire consomme les limites de l'abonnement comme une session interactive, et chaque niveau d'autonomie supplémentaire déplace le contrôle du moment de l'exécution vers le moment de la conception. Les données qui suivent sont celles de la documentation de début octobre 2026, et plusieurs de ces fonctions sont encore en research preview.

#### Sessions parallèles : worktrees et agent view

*En bref : plusieurs sessions sur la même machine, chacune dans un worktree isolé, avec l'agent view pour les surveiller depuis un seul terminal.*

Le problème de deux sessions sur le même dépôt est banal et concret : les modifications se marchent sur les pieds. La solution est `claude -w <nom>` (forme longue `--worktree`), qui démarre Claude dans un git worktree isolé sous `.claude/worktrees/<nom>`, c'est-à-dire un checkout séparé sur sa propre branche ; il faut au moins un commit dans le dépôt. Deux terminaux avec deux noms différents donnent deux sessions qui ne se touchent pas.

Pour ne pas garder dix terminaux ouverts, il y a l'**agent view** (en research preview), qui s'ouvre avec `claude agents` : un écran avec toutes les sessions en arrière-plan, réparties entre celles qui travaillent, celles qui attendent une réponse de votre part et celles qui sont terminées. Chaque prompt tapé là démarre une nouvelle session ; avec la barre d'espace vous jetez un œil à la dernière sortie et répondez sans entrer, avec `Entrée` vous vous raccrochez à la conversation complète. Depuis le shell, `claude --bg "<prompt>"` démarre directement une session en arrière-plan, tandis que dans une session `/background` (alias `/bg`) la bascule en arrière-plan en libérant le terminal et `/fork` en envoie une copie en arrière-plan. Avant de modifier des fichiers, chaque session en arrière-plan se déplace d'elle-même dans son propre worktree. Les sessions survivent à la fermeture du terminal et à la mise en veille de l'ordinateur, mais s'arrêtent à l'extinction, et les worktrees créés par Claude sont supprimés avec la session : committez avant de la supprimer. La vraie limite est ailleurs : dix sessions en parallèle consomment le quota environ dix fois plus vite qu'une seule, et votre attention ne se multiplie pas de la même façon. Au-delà de trois ou quatre sessions, en général, le goulet d'étranglement devient la relecture.

#### Répéter un prompt : `/loop`

*En bref : le même prompt répété à intervalles tant que la session reste ouverte.*

`/loop` est une skill intégrée qui répète un prompt tant que la session reste ouverte : `/loop 5m vérifie si le déploiement est terminé` l'exécute toutes les cinq minutes ; sans intervalle, c'est Claude qui choisit à chaque fois une attente entre une minute et une heure, et sans prompt il exécute un prompt de maintenance prédéfini (poursuivre le travail en suspens, s'occuper de la pull request de la branche, faire du ménage), remplaçable par un fichier `.claude/loop.md`. C'est le bon outil pour surveiller un build ou une review pendant quelques heures. Ce n'est pas un planificateur : il meurt avec la session et les tâches récurrentes expirent de toute façon après sept jours. Il se distingue aussi de `/goal`, qui relance le tour quand le précédent se termine et s'arrête quand une condition est satisfaite, alors que `/loop` repart à l'expiration d'un intervalle.

#### Le travail planifié : routines et tâches Desktop

*En bref : des exécutions planifiées sans session ouverte, dans le cloud avec les routines ou en local avec les tâches Desktop.*

Pour une exécution qui ne dépend pas d'une session ouverte, il y a deux voies. Les **routines** (en research preview, sur les plans Pro, Max, Team et Enterprise) sont des configurations enregistrées, avec prompt, dépôt et connecteurs, qui tournent sur l'infrastructure cloud d'Anthropic même portable fermé ; elles se créent sur claude.ai/code/routines, depuis l'application Desktop ou depuis la CLI avec `/schedule`, par exemple `/schedule daily PR review at 9am`. En plus de la planification, avec un intervalle minimum d'une heure, elles acceptent des déclencheurs via API et depuis des événements GitHub. Le revers est qu'elles tournent en autonomie, sans demande de permission, sur un clone frais du dépôt et non sur vos fichiers locaux, et que tout ce qu'elles font apparaît à votre nom : commits, pull requests, messages sur les connecteurs. Il faut donc les limiter aux dépôts et aux connecteurs strictement nécessaires.

Les **tâches planifiées de Desktop** sont l'alternative locale : elles ont accès à vos fichiers et à vos outils, mais ne démarrent que pendant que l'application est ouverte et que l'ordinateur est éveillé. Au réveil, Desktop rattrape une seule exécution manquée des sept derniers jours, donc une tâche de neuf heures peut démarrer à vingt-trois heures, et le prompt doit le prévoir.

#### Piloter à distance : Remote Control

*En bref : une session qui tourne sur votre machine, suivie et guidée depuis le téléphone ou le navigateur.*

Remote Control relie claude.ai/code ou l'application mobile de Claude à une session qui **continue de tourner sur votre machine** : système de fichiers, serveurs MCP et configuration restent locaux, et le téléphone ou le navigateur ne sont qu'une fenêtre. Il se lance avec `claude remote-control` (mode serveur), avec `claude --remote-control` pour une session interactive utilisable aussi depuis le terminal, ou avec `/remote-control` dans une session existante. Le processus local ne fait que des requêtes HTTPS sortantes et n'ouvre aucun port entrant. Il requiert un abonnement (les clés API ne sont pas prises en charge), ne fonctionne pas avec Amazon Bedrock, Google Cloud Agent Platform ou Microsoft Foundry ni derrière une passerelle, et suppose que l'ordinateur reste allumé avec le processus `claude` en cours d'exécution.

#### Les sessions cloud

*En bref : une session sur une machine virtuelle d'Anthropic, qui travaille sur un clone du dépôt même portable fermé.*

Une session cloud, elle, tourne sur une machine virtuelle gérée par Anthropic et continue même portable fermé. Elle se lance depuis claude.ai/code (Claude Code on the web), depuis l'onglet Code de l'application mobile, depuis Desktop en choisissant **Cloud** à la place de **Local**, ou depuis le terminal avec `claude --cloud "<task>"`, qui remplace l'ancien `--remote`, encore accepté comme alias déprécié. La machine clone le remote GitHub à la branche courante, pas votre checkout, donc les commits locaux doivent d'abord être publiés. Le passage inverse est `claude --teleport` (ou `/teleport` dans une session), qui ramène dans le terminal la conversation et la branche d'une session cloud ; l'inverse, envoyer dans le cloud une session locale déjà démarrée, n'est pas possible. Les sessions cloud partagent les limites d'utilisation avec le reste du compte et, pour cloner et ouvrir des pull requests, requièrent GitHub.

#### L'application Desktop et l'Agent SDK

*En bref : une interface graphique pour les mêmes mécanismes et une bibliothèque pour porter la boucle agentique dans une application à vous.*

L'**application Desktop** (macOS et Windows, Linux en bêta) a un onglet Code avec des sessions parallèles isolées, la relecture visuelle des diffs, l'aperçu de l'application en cours d'exécution et le suivi des pull requests : c'est le choix naturel pour qui préfère une interface graphique, et elle donne accès aux mêmes mécanismes décrits plus haut. L'**Agent SDK**, enfin, expose la même boucle agentique que Claude Code sous forme de bibliothèque Python et TypeScript, avec outils, permissions, sessions et hooks, et sert quand l'agent doit vivre dans une application à vous. Pour les produits destinés à d'autres, sauf approbation, Anthropic exige l'authentification par clé API et non par la connexion à claude.ai.

| Mode | Où ça tourne | Quand l'utiliser | Limites principales |
|---|---|---|---|
| `claude -w` | Votre machine, worktree | Deux ou trois tâches parallèles suivies par vous | Un terminal par session |
| Agent view (`claude agents`, `--bg`) | Votre machine, en arrière-plan | Plusieurs tâches indépendantes à surveiller | Research preview ; s'arrête à l'extinction ; quota multiplié |
| `/loop` | Session ouverte | Polling de builds, déploiements, PR | Meurt avec la session ; expire après 7 jours |
| Tâches Desktop | Votre machine, application ouverte | Travail récurrent sur des fichiers locaux | Ordinateur éveillé ; rattrape une seule exécution |
| Routines (`/schedule`) | Cloud Anthropic | Travail récurrent ou sur événements, sans vous | Research preview ; clone frais ; aucune demande de permission |
| Remote Control | Votre machine | Suivre depuis le téléphone une session locale | Abonnement seulement ; ordinateur allumé |
| Session cloud (`--cloud`) | Cloud Anthropic | Tâches longues à lancer et reprendre ailleurs | Requiert GitHub ; consomme les limites du compte |
| Agent SDK | Votre processus | Des agents dans une application à vous | Du code à écrire et à maintenir ; avec l'abonnement, consomme les limites du plan (voir Annexe A, entrée Agent SDK) |

La règle pratique est conservatrice : on part de la session interactive et on passe à un mode plus autonome seulement quand la tâche est répétitive, vérifiable et a une condition d'arrivée claire. Si vous ne sauriez pas écrire le `/goal` d'un travail, ce travail n'est pas prêt à tourner la nuit dans le cloud.

---

> ← [14. Plugins : des paquets distribuables](14-plugins.md) | [Sommaire](README.md) | [16. Les harness : Claude Code et les autres agents de code](16-harness.md) →
