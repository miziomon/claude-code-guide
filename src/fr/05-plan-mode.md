# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Commandes et raccourcis essentiels](04-commandes.md) | [Sommaire](README.md) | [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) →

---

## 5. Plan Mode : réfléchir avant d'écrire

En **Plan Mode**, Claude lit le projet, peut lancer des commandes shell d'exploration et propose un plan. Les modifications de fichiers restent bloquées tant que vous n'approuvez pas. C'est probablement la première fonction à apprendre pour utiliser Claude Code en toute sécurité.

### 5.1 Pourquoi c'est important

Sans Plan Mode, Claude exécute tout de suite : vous demandez une « petite correction » et vous vous retrouvez avec 12 fichiers modifiés en 15 secondes. Avec le Plan Mode, on réfléchit d'abord au plan, puis on touche au code.

### 5.2 Comment l'activer

Vous avez trois façons d'y entrer :

- **`/plan`** fonctionne depuis n'importe quel mode de permission. Vous pouvez ajouter tout de suite la tâche : `/plan corrige le bug d'authentification`.
- **`Shift+Tab`** passe au mode de permission suivant. Appuyez jusqu'à lire `⏸ plan mode on` dans la barre de prompt.
- **`claude --permission-mode plan`** lance la session directement en planification.

Le cycle de `Shift+Tab` est `default → acceptEdits → plan`, puis `bypassPermissions` et `auto` quand ils sont disponibles (voir la [section 4.7](04-commandes.md#47-les-raccourcis-clavier)). Depuis `default`, il faut donc deux pressions. Depuis `auto`, qui est depuis la v2.1.284 le mode de départ avec tous les forfaits, il en faut trois, parce que la première ramène à `default`.

> **Vérifiez toujours l'indicateur** : si la session a démarré en mode plein écran, avec un terminal d'au moins 110 colonnes de large, `/plan` peut ouvrir le plan dans une barre latérale. Dans ce cas, vous restez dans le mode de permission où vous étiez, `Shift+Tab` saute `plan` et les modifications **ne sont pas** bloquées. Si vous ne lisez pas `plan mode on`, quittez et relancez avec `claude --permission-mode plan`.

Pour que toutes les sessions de terminal d'un projet démarrent en Plan Mode, réglez `"defaultMode": "plan"` dans `permissions` de `.claude/settings.json`.

> **Note Windows** : si `Shift+Tab` ne change pas de mode, utilisez `Alt+M` ou la commande `/plan`. Cela arrive quand le runtime n'active pas le mode de saisie VT.

### 5.3 Les outils disponibles en Plan Mode

Claude utilise les outils de lecture et de recherche :

- `Read` pour lire les fichiers
- `Glob` et `Grep` pour chercher, mais seulement sous Windows : depuis la v2.1.117, sous macOS, Linux et WSL, Claude cherche avec `find` et `grep` via `Bash`
- `WebFetch` et `WebSearch` pour la recherche en ligne
- `Agent` (l'outil autrefois appelé `Task`) pour déléguer des recherches à des subagents, quand Claude le juge utile

**`Bash` est autorisé lui aussi**, pour les commandes d'exploration. Qui les contrôle dépend de la session :

- Si l'auto mode est disponible, son classificateur les examine à votre place : celles qu'il approuve s'exécutent, celles qu'il refuse sont bloquées. C'est le comportement par défaut, réglé par le paramètre `useAutoModeDuringPlan`.
- Si l'auto mode n'est pas disponible, ou si vous avez mis `useAutoModeDuringPlan` à `false`, Claude Code demande votre approbation. Les commandes qu'il reconnaît comme étant en lecture seule font exception.

Les **modifications de fichiers** (`Edit`, `Write`, `NotebookEdit`) restent bloquées jusqu'à l'approbation du plan. Le blocage ne concerne que ces outils : une commande shell qui tourne pendant la planification peut quand même changer des fichiers.

Il y a un cas où le blocage ne s'applique pas : les sessions interactives de terminal lancées avec le mode `bypassPermissions` disponible dans le cycle. Claude reçoit encore l'instruction de ne rien modifier, mais Claude Code ne la fait pas respecter.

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

Pour trouver les occurrences de `error_log()`, Claude lance `grep` via `Bash`. Si l'auto mode est disponible, le classificateur approuve de lui-même les commandes en lecture seule et ne vous demande rien.

#### Approuver (ou refuser) le plan

Quand le plan est prêt, Claude le présente et demande comment procéder avec un menu à trois entrées :

- **Yes, and use auto mode** : approuve et continue en auto mode. Si l'auto mode n'est pas disponible, l'entrée devient **Yes, auto-accept edits**. Si vous avez lancé la session avec le mode `bypassPermissions` disponible, elle propose de passer à celui-ci.
- **Yes, manually approve edits** : approuve, mais chaque modification vous sera soumise une par une.
- **No, keep planning** : vous restez en Plan Mode et dites à Claude ce qu'il faut changer.

Avant de choisir, vous pouvez appuyer sur `Ctrl+G` pour ouvrir le plan dans votre éditeur de texte et le corriger.

> **Attention à `Shift+Tab`** : devant ce menu, il **approuve le plan**. Pour sortir sans approuver, appuyez d'abord sur `Esc`, puis sur `Shift+Tab`. Quand le menu n'est pas ouvert, en revanche, `Shift+Tab` sort du Plan Mode en passant au mode suivant du cycle.

Si l'exploration a rempli la fenêtre de contexte, le paramètre `showClearContextOnPlanAccept` est utile. Il ajoute en tête du menu une quatrième entrée, qui approuve le plan et vide en même temps le contexte accumulé pendant la planification.

Après l'approbation, pour revenir à la planification, repassez par `Shift+Tab` ou faites précéder le prompt suivant de `/plan`.

### 5.5 opusplan : le bon modèle pour chaque tâche

Pour analyser un problème complexe, il faut un modèle qui raisonne bien. Exécuter un plan déjà approuvé est souvent un travail plus mécanique : modifications répétitives, code selon un pattern déjà défini, commandes à lancer.

**`opusplan`** est un alias de modèle qui suit cette répartition : il utilise **Opus pendant le Plan Mode** et passe tout seul à Sonnet quand vous approuvez le plan. Vous l'activez ainsi :

```bash
# Pendant une session
/model opusplan

# Au lancement
claude --model opusplan

# Dans settings.json (persistant)
{ "model": "opusplan" }
```

>
> **`opusplan` et la fenêtre de 1M.** En Plan Mode, `opusplan` utilise la **même fenêtre de contexte que l'alias `opus`**. Sa taille dépend des modèles vers lesquels pointent les alias :
>
> - Avec les modèles actuels de l'API Anthropic (Opus 5.6 en planification, Sonnet 5.6 en exécution, voir la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude)), les deux phases disposent de la fenêtre de 1M, avec tous les forfaits et sans configuration.
> - Si vous avez fixé les alias sur Opus 4.6 et Sonnet 4.6, la fenêtre reste à 200K. Pour avoir 1M sur les deux phases, utilisez l'alias **`opusplan[1m]`**, sélectionnable aussi depuis `/model` depuis la v2.1.265 ([source officielle](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Sinon, `claude --model opus` (ou `/model opus` en session) met tout sur Opus. Vous payez Opus aussi à l'exécution, donc réservez-le aux cas qui le justifient, comme un audit transversal entre modules ou un refactoring qui traverse des dizaines de fichiers.
>

#### Pourquoi c'est logique (économie de tokens)

En décembre 2026, sur l'API Anthropic, Opus 5.6 coûte 4/20 dollars par million de tokens (entrée/sortie) et Sonnet 5.6 2/10, soit la moitié. C'est d'ordinaire à l'exécution que s'accumule l'essentiel des tokens : lecture de fichiers, écriture de code, sortie des outils. Si vous la confiez à Sonnet et gardez Opus pour le plan, la dépense baisse.

De combien, cela dépend de la répartition de la session entre les deux phases : Anthropic ne publie pas d'estimations. Si la conversation est compactée pendant la planification, c'est aussi Opus qui écrit le résumé, et cela peut coûter plus cher. Pour mesurer la consommation en temps réel, utilisez [`/context`, au chapitre 8](08-contexte.md#8-la-gestion-du-contexte).

#### Le principe : Opus n'est pas toujours nécessaire

On pense facilement qu'il vaut mieux utiliser toujours le meilleur modèle. Mais Opus fait la différence sur le **raisonnement complexe**, pas sur toutes les tâches. Pour renommer une variable, appliquer un pattern déjà décidé ou faire un refactoring guidé par une regex, Sonnet convient et va plus vite.

> Appeler Opus pour une modification répétitive, c'est comme lancer toute la suite de tests end-to-end pour vérifier le changement d'une constante : vous payez du temps et des tokens pour une garantie dont vous n'avez pas besoin.

#### Quand NE PAS l'utiliser

- **Tâches simples et bien délimitées** : pour un bug isolé ou une modification dans un seul fichier, Sonnet suffit. Avec `opusplan` actif, vous utiliseriez Opus inutilement chaque fois que vous entrez en Plan Mode par habitude.
- **Sessions sans Plan Mode** : si vous ne planifiez jamais, `opusplan` n'utilise que Sonnet. Autant régler `sonnet`.
- **Travail avec un abonnement** : Opus est compris dans le forfait, donc vous n'économisez rien sur la facture. Tout au plus, vous consommez plus lentement les limites d'usage.

#### Disponibilité

`opusplan` figure dans le [tableau officiel des alias de modèle](https://code.claude.com/docs/en/model-config#model-aliases) à côté de `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` et `opus[1m]`. Il travaille sur le couple Opus et Sonnet : il n'implique pas Fable, qui se choisit avec `fable`. Si vous ne le trouvez pas, vérifiez la version avec `claude --version` et mettez à jour avec `claude update`.

---

> ← [4. Commandes et raccourcis essentiels](04-commandes.md) | [Sommaire](README.md) | [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) →
