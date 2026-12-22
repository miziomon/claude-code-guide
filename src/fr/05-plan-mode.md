# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Commandes et raccourcis essentiels](04-commandes.md) | [Sommaire](README.md) | [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) →

---

## 5. Plan Mode : réfléchir avant d'écrire

Le **Plan Mode** est probablement la fonctionnalité la plus importante à maîtriser pour utiliser Claude Code en toute sécurité. C'est un mode d'analyse pure dans lequel Claude lit le projet, peut lancer des commandes shell d'exploration et propose un plan, mais **ne modifie aucun fichier** tant que vous ne l'avez pas approuvé explicitement.

### 5.1 Pourquoi c'est important

Sans Plan Mode, Claude a tendance à exécuter extrêmement vite : vous demandez une « petite correction » et vous vous retrouvez avec 12 fichiers modifiés en 15 secondes. Le Plan Mode inverse ce flux, parce qu'il vous amène d'abord à réfléchir et seulement ensuite à exécuter.

### 5.2 Comment l'activer

`Shift+Tab` **fait défiler** les modes de permission (`default → acceptEdits → plan`, puis `bypassPermissions` et `auto` quand ils sont disponibles, comme expliqué dans la [section 4.7](04-commandes.md#47-les-raccourcis-clavier)). Pour activer le Plan Mode en partant du mode `default`, vous appuyez deux fois : la première passe à `acceptEdits`, la seconde à `plan`. Depuis `auto`, qui est depuis la v2.1.284 le mode de départ des sessions interactives sur tous les abonnements, la première pression ramène à `default`, et il en faut donc trois. L'état courant est indiqué dans la barre de prompt par `⏸ plan mode on`. Sinon, quel que soit le mode courant, vous pouvez utiliser la commande explicite **`/plan`** pour y entrer directement, éventuellement suivie de la description de la tâche (`/plan corrige le bug d'authentification`).

Le Plan Mode peut aussi être choisi dès le départ : `claude --permission-mode plan` lance la session en planification, tandis que `"defaultMode": "plan"` dans `.claude/settings.json` en fait le mode initial des sessions de terminal de ce projet.

> **Note Windows** : si `Shift+Tab` ne change pas de mode, parce que le runtime n'active pas le mode de saisie VT, le cycle est confié à `Alt+M` ; dans tous les cas, la commande `/plan` reste disponible.

### 5.3 Les outils disponibles en Plan Mode

Claude utilise les outils de lecture et de recherche :

- `Read` pour lire les fichiers ; `Glob` et `Grep` pour chercher, mais seulement sous Windows, parce que depuis la v2.1.117, sous macOS, Linux et WSL, ils ne font pas partie du jeu par défaut et Claude cherche avec `find` et `grep` via `Bash`
- `WebFetch`, `WebSearch` : recherche en ligne
- `Agent` (l'outil autrefois appelé `Task`) : déléguer des recherches à des subagents

**`Bash` est autorisé lui aussi**, pour les commandes d'exploration, et son traitement dépend de la session. Si l'auto mode est disponible et que le réglage `useAutoModeDuringPlan` est actif, ce qui est le cas par défaut, le classificateur de l'auto mode examine les commandes à votre place : celles qu'il approuve s'exécutent, celles qu'il refuse sont bloquées. Si l'auto mode n'est pas disponible, ou si vous avez mis `useAutoModeDuringPlan` à `false`, les commandes hors de l'ensemble intégré de commandes en lecture seule demandent votre approbation.

En revanche, **les modifications de fichiers restent bloquées** (`Edit`, `Write`, `NotebookEdit`) jusqu'à l'approbation du plan. Une seule configuration fait exception : dans les sessions interactives de terminal lancées avec le mode `bypassPermissions` disponible dans le cycle, Claude reçoit encore l'instruction de ne rien modifier, mais Claude Code n'applique plus les blocages.

### 5.4 Exemple de workflow avec le Plan Mode

```
[/plan, ou Shift+Tab jusqu'à "plan mode on"]

Prompt : "Je dois migrer le système de logging de error_log() vers Monolog.
Analyse toutes les occurrences et propose un plan de migration incrémental."

Claude répond avec :
- La liste des 23 fichiers concernés
- Une stratégie de migration en 4 phases
- Les risques et les points d'attention
- Une estimation de complexité pour chaque phase

[Relisez le plan]
[Si ok : choisissez une option "Yes" dans le menu d'approbation]
[Claude exécute le plan]
```

Pour recenser les occurrences de `error_log()`, Claude lance `grep` via `Bash` : dans une session où l'auto mode est disponible, comme expliqué dans la [section 5.3](#53-les-outils-disponibles-en-plan-mode), le classificateur approuve de lui-même les commandes en lecture seule et ne vous demande rien.

#### Approuver (ou refuser) le plan

Quand le plan est prêt, Claude le présente et demande comment procéder avec un menu à trois entrées :

- **Yes, and use auto mode** : approuve et continue en auto mode. Si l'auto mode n'est pas disponible pour la session, l'entrée devient **Yes, auto-accept edits** ; si vous avez lancé la session avec le mode `bypassPermissions` disponible, elle propose de passer à celui-ci.
- **Yes, manually approve edits** : approuve, mais chaque modification vous sera soumise une par une.
- **No, keep planning** : reste en Plan Mode et vous dites à Claude ce qu'il faut changer.

Avant de choisir, vous pouvez appuyer sur `Ctrl+G` pour ouvrir le plan dans votre éditeur de texte et le corriger directement. Si vous activez le réglage `showClearContextOnPlanAccept`, une quatrième entrée apparaît en tête du menu : elle approuve le plan et vide en même temps le contexte accumulé pendant la planification, ce qui est utile quand l'exploration a rempli la fenêtre. Attention à `Shift+Tab` : appuyé en Plan Mode, il **sort sans approuver** le plan, parce qu'il se contente de passer au mode suivant du cycle. Une fois le plan approuvé, pour revenir à la planification il suffit d'y revenir avec `Shift+Tab` ou de faire précéder le prompt suivant de `/plan`.

### 5.5 opusplan : le bon modèle pour chaque tâche

Le Plan Mode donne le meilleur de lui-même quand le modèle a des capacités de raisonnement élevées pour analyser un problème complexe. Une fois le plan approuvé, en revanche, l'exécution est souvent un travail plus mécanique : appliquer des modifications répétitives, écrire du code selon un pattern déjà défini, lancer des commandes. Les deux phases n'ont pas besoin de la même puissance, et c'est précisément de là que vient l'idée derrière **`opusplan`**.

`opusplan` est un alias de modèle qui utilise **Opus pendant le Plan Mode** et **bascule automatiquement sur Sonnet à l'exécution**. Vous l'activez ainsi :

```bash
# Pendant une session
/model opusplan

# Au lancement
claude --model opusplan

# Dans settings.json (persistant)
{ "model": "opusplan" }
```

À partir de là, Claude utilise Opus quand vous entrez dans `/plan`, puis revient à Sonnet dès que vous approuvez le plan et que l'on passe à l'action.

>
> **`opusplan` et la fenêtre de 1M.** En plan mode, `opusplan` utilise la **même fenêtre de contexte que l'alias `opus`**, pas une valeur fixe réduite. Ce que cela implique dépend du modèle vers lequel pointent les alias :
>
> - Avec les modèles actuels de l'API Anthropic (Opus 5.5 en planification, Sonnet 5.5 en exécution, voir la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude)), les deux phases disposent de la fenêtre native de 1M, sur tous les abonnements et sans configuration supplémentaire.
> - Si vous avez fixé les alias sur des modèles pour lesquels le million doit être demandé explicitement (Opus 4.6 et Sonnet 4.6), ou si vous travaillez via un fournisseur cloud qui expose une fenêtre plus petite, la planification reste à 200K. Pour forcer 1M sur **les deux** phases, utilisez l'alias **`opusplan[1m]`**, sélectionnable aussi depuis `/model` depuis la v2.1.265 ([source officielle](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Sinon, `claude --model opus[1m]` (ou `/model opus[1m]` en session) met tout sur Opus à 1M : vous payez Opus aussi à l'exécution, donc réservez-le aux cas qui le justifient (audit transversal entre modules, refactoring qui traverse des dizaines de fichiers). Pour le quotidien, `opusplan` reste le bon choix.
>

#### Pourquoi c'est logique (économie de tokens)

Opus coûte **plus cher que Sonnet** par token, en entrée comme en sortie : en octobre 2026, sur l'API Anthropic, Opus 5.5 coûte 4/20 dollars par million de tokens et Sonnet 5.5 2/10, soit le double. Le poids de la planification dans le total dépend du mélange planification/exécution de votre session, et Anthropic ne publie ni estimations ni pourcentages officiels ; c'est pourtant dans l'exécution (lecture de fichiers, écriture de code, sortie des outils) que s'accumule d'ordinaire l'essentiel du travail mécanique. Laisser Opus faire la réflexion lourde seulement là où elle est vraiment nécessaire, c'est-à-dire dans la planification, et déléguer l'exécution à Sonnet réduit sensiblement la facture globale sans perdre en qualité là où ça compte, avec une économie appréciable quand les sessions sont équilibrées entre les deux phases. Pour mesurer la consommation effective en temps réel, voir la commande [`/context` au chapitre 8](08-contexte.md#8-la-gestion-du-contexte).

#### Le principe : Opus n'est pas toujours nécessaire

Il existe une tendance répandue à utiliser « toujours le meilleur modèle », en présumant qu'Opus produit de meilleurs résultats dans tous les cas. Ce n'est pas le cas : Opus est le meilleur modèle **pour le raisonnement complexe**, pas pour toutes les tâches. Pour renommer une variable, appliquer un pattern déjà décidé, faire un refactoring mécanique guidé par une regex, Sonnet est parfaitement adapté et bien plus rapide à générer la sortie.

> Appeler Opus pour une modification répétitive, c'est comme lancer toute la suite de tests end-to-end pour vérifier le changement d'une constante : vous payez du temps et des tokens pour une garantie dont vous n'avez pas besoin.

Le principe « le bon modèle pour chaque tâche » est un atout, pas une limitation : il vous aide à construire des sessions économiquement soutenables sans sacrifier la qualité dans les phases qui l'exigent.

#### Quand NE PAS l'utiliser

`opusplan` n'est pas toujours le bon choix :

- **Tâches simples et bien délimitées** : la correction d'un bug isolé, une modification dans un seul fichier. Sonnet seul est plus que suffisant, et activer opusplan vous ferait utiliser Opus inutilement si vous entrez en Plan Mode par réflexe.
- **Sessions où vous n'entrez jamais en Plan Mode** : opusplan n'a de sens que si vous exploitez `/plan`. Si vous travaillez toujours en mode direct, vous n'utiliseriez que Sonnet même avec opusplan actif, et autant alors régler `sonnet` directement.
- **Abonnements où Opus est déjà inclus (par ex. Max)** : si vous êtes sur un abonnement où Opus est compris sans coût marginal supplémentaire, l'« économie » ne se matérialise pas sur la facture. Cela reste utile par discipline (Opus seulement là où il faut), mais l'argument économique perd de son poids.

#### Disponibilité

`opusplan` est aujourd'hui un alias intégré stable, listé dans le [tableau officiel des alias de modèle](https://code.claude.com/docs/en/model-config#model-aliases) à côté de `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` et `opus[1m]`. Notez qu'`opusplan` travaille sur le couple Opus et Sonnet : il n'implique pas Fable, vers lequel pointent `fable` et, là où il est disponible, `best`. Si vous ne le trouvez pas, mettez Claude Code à jour : `claude --version` puis `claude update`.

---

> ← [4. Commandes et raccourcis essentiels](04-commandes.md) | [Sommaire](README.md) | [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) →
