# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. Le premier projet de bout en bout](03-premier-projet.md) | [Sommaire](README.md) | [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) →

---

## 4. Commandes et raccourcis essentiels

Claude Code se pilote en écrivant : il n'a ni menus déroulants ni boutons. Ce chapitre présente d'abord les trois familles de commandes, puis celles que vous utiliserez chaque jour.

### 4.1 La syntaxe par commandes : pourquoi elle fonctionne ainsi

Les trois familles agissent à des moments différents :

- **Options CLI**, passées à `claude` depuis le terminal : `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. Elles décident comment se lance une session.
- **Commandes slash**, saisies dans la session : `/init`, `/clear`, `/plan`, `/model`. Elles changent l'état ou exécutent une action.
- **Raccourcis clavier** : `Shift+Tab`, `Esc Esc`, `Alt+P`. Ils changent de mode et de paramètres pendant que vous travaillez.

Sans menu, comment découvrir ce qui existe ? Tapez `/` seul dans la session : une liste filtrable de toutes les commandes slash s'ouvre, y compris celles des plugins et les vôtres. Avec `/co`, il reste, entre autres, `/compact`, `/config`, `/copy`, `/continue` et `/cost`. Pour les options, il y a `claude --help` depuis le terminal.

C'est le même principe que git, vim et SQL : **l'efficacité avant la découvrabilité**. La première fois, apprendre une commande coûte plus qu'un clic. Ensuite, vous la tapez en une demi-seconde, cent fois par jour.

> **Commandes et demandes.** Voyez le prompt comme un shell : en bash, vous tapez `git status` ; dans Claude Code, vous tapez `/context`. Presque toutes les commandes intégrées et les raccourcis sont **déterministes** : ils agissent sur la session sans passer par le modèle. Les skills invoquées comme commandes slash, par exemple `/code-review` ou `/simplify`, sont en revanche des prompts que le modèle exécute ([section 4.4](#44-les-commandes-slash-le-cœur-de-la-session-interactive)).

Trois préfixes complètent la syntaxe (section 4.8). Ce sont `@` pour citer un fichier ou un subagent (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)), `!` pour exécuter une ligne de shell, `/` pour les commandes.

> **Les commandes changent souvent.** Il y en avait une trentaine à la mi-2025 ; en décembre 2026, la référence officielle compte environ 130 entrées, skills comprises. Vous trouverez ici les plus stables et les plus utilisées. Pour la liste complète, il y a `claude --help` depuis le terminal, `/help` ou `/` en session et la [référence CLI officielle](https://code.claude.com/docs/en/cli-reference).

### 4.2 Les options CLI essentielles

Voici les options d'usage quotidien. Les plus importantes sont détaillées plus bas.

**Ouvrir ou reprendre une session**

| Option | Ce qu'elle fait |
|---------|------------|
| `claude` | Lance une session interactive |
| `claude "prompt"` | Lance avec un prompt initial déjà écrit |
| `claude --continue` (`-c`) | Reprend la dernière session du répertoire |
| `claude --resume` (`-r`) | Ouvre un sélecteur des sessions passées pour choisir |

**Régler la session**

| Option | Ce qu'elle fait |
|---------|------------|
| `claude --model <nom>` | Choisit le modèle (ex. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <mode>` | Démarre dans un mode de permission précis (`manual` ou `default`, qui sont le même mode, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --add-dir <path>` | Ajoute des répertoires de travail accessibles en plus du `cwd` |
| `claude --dangerously-skip-permissions` | Saute toutes les confirmations. Uniquement dans des environnements isolés (voir chapitre 9) |

**Scripts et informations**

| Option | Ce qu'elle fait |
|---------|------------|
| `claude --print "prompt"` (`-p`) | Headless : exécute, affiche et quitte |
| `claude --output-format <fmt>` | Format de sortie : `text`, `json`, `stream-json` (pour les pipelines CI/CD) |
| `claude --version` (`-v`) | Affiche la version installée |
| `claude --help` (`-h`) | Liste les options principales |

#### `-p` / `--print` : le mode headless

Cette option exécute un seul prompt, affiche le résultat et quitte, sans ouvrir de session interactive. C'est la base de toute intégration CI/CD :

```bash
# Exemple : review automatique des modifications d'une PR
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline : passer un fichier via stdin
cat changelog.md | claude -p "Résume ce changelog en 5 points"
```

Avec `--output-format json`, la sortie est structurée et l'étape suivante du pipeline peut la lire. Pour limiter l'exécution, il y a `--max-turns` et `--max-budget-usd` (section 4.3).

#### `-c` / `--continue` et `-r` / `--resume`

Ces deux options reprennent une conversation de deux façons différentes :

- `claude -c` rouvre la dernière session de ce répertoire. C'est utile quand vous avez fermé le terminal il y a dix minutes.
- `claude -r` ouvre la liste des sessions passées, avec le nom, la date et le premier prompt. C'est utile pour retrouver la conversation d'il y a trois jours sur le refactoring du module auth.

Les deux acceptent aussi un prompt, pour repartir avec une nouvelle demande. Avec `-r`, il s'écrit après le nom ou l'ID de la session :

```bash
claude -c "Continue à partir du refactoring : ajoute maintenant les tests"
claude -r "refactor-auth" "Ajoute maintenant les tests"
```

#### `--model` et ses alias

Les alias sont `sonnet`, `opus`, `haiku` et `fable`. S'y ajoutent `best`, qui utilise le même modèle qu'`opus`, et le mode hybride `opusplan` (voir [chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)). Chaque alias passe tout seul au modèle le plus récent de la famille : le même `--model sonnet` peut pointer dans un mois vers une version différente. Les modèles actuels sont dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude).

En CI/CD, où le résultat doit être **reproductible**, utilisez l'ID complet, comme `claude-sonnet-5-6` ou `claude-opus-5-6`. À partir de la génération 4.6, même les ID sans date désignent une version fixe.

### 4.3 Les options CLI avancées

Ce sont des options spécialisées, regroupées par scénario. La liste à jour est dans la [référence CLI](https://code.claude.com/docs/en/cli-reference).

**Scripts et pipelines**

| Catégorie | Options principales | Quand vous en avez besoin |
|----|---------|-------|
| Exécution limitée | `--max-turns N`, `--max-budget-usd X` | Limiter le coût ou la profondeur en mode headless |
| Sortie structurée | `--output-format json` ou `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Parsing automatique en pipeline, validation de schéma |
| Performance | `--bare`, `--exclude-dynamic-system-prompt-sections` | Démarrage rapide pour les scripts, meilleur usage du cache |
| Diagnostic | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Comprendre pourquoi un hook ou un serveur MCP ne fonctionne pas ; `--safe-mode` démarre sans personnalisations (CLAUDE.md, skills, hooks, MCP) |

**Sessions**

| Catégorie | Options principales | Quand vous en avez besoin |
|----|---------|-------|
| Sessions avancées | `--fork-session`, `--session-id <UUID>`, `--name "<nom>"` (`-n`), `--no-session-persistence` | Créer une branche d'une session, en choisir l'ID, ne pas l'enregistrer sur disque |
| Sessions cloud et distantes | `--cloud "task"` (l'ancien `--remote` est un alias déprécié), `--remote-control [nom]` (`--rc`), `--teleport`, `--from-pr <numéro>` | Lancer des sessions cloud, piloter la session locale depuis claude.ai, les ramener dans le terminal |
| Worktree et équipe | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Travail parallèle sur des branches isolées avec git worktree |

**Modèle, instructions et outils**

| Catégorie | Options principales | Quand vous en avez besoin |
|----|---------|-------|
| Effort/thinking | `--effort <niveau>` : `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Choisir entre vitesse et profondeur |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Personnaliser ou étendre les instructions système |
| Subagents inline | `--agent <nom>`, `--agents '{"name":{"description":"...","prompt":"..."}}'` | Définir des subagents à la volée sans créer de fichiers |
| MCP et plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Configuration fine des outils et des intégrations |

Il y a ensuite les **sous-commandes**, qui en général n'ouvrent pas de session interactive. Voici l'état des lieux en décembre 2026.

**Installation et accès**

| Sous-commande | Ce qu'elle fait |
|--------|----------|
| `claude doctor` | Diagnostic de l'installation |
| `claude install [version]`, `claude update` | Installe ou met à jour la CLI |
| `claude auth login`, `logout`, `status` | Gère l'authentification |
| `claude setup-token` | Crée un token longue durée pour la CI |

**Configuration et données**

| Sous-commande | Ce qu'elle fait |
|--------|----------|
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Gèrent les plugins et les serveurs MCP |
| `claude import [source]` | Importe la configuration de Codex, Gemini CLI ou Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Affichent ou rétablissent les règles du classificateur de l'auto mode |
| `claude purge [path]` | Efface les données locales d'un projet (transcripts, tâches, historique) ; avec `--dry-run`, montre d'abord ce qu'elle supprimerait |

**Sessions en arrière-plan et review**

| Sous-commande | Ce qu'elle fait |
|--------|----------|
| `claude agents` | Ouvre l'*agent view*, d'où vous suivez et lancez des sessions parallèles |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Gèrent les sessions en arrière-plan une par une depuis le shell ; après `rm`, la conversation reste dans `claude --resume` |
| `claude ultrareview [target]` | La review dans le cloud en mode non interactif ; en session, on utilise `/code-review ultra` |

### 4.4 Les commandes slash : le cœur de la session interactive

Quand vous tapez `/`, vous voyez ensemble des commandes de quatre origines différentes :

- **Commandes intégrées** (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`) : elles font partie du programme.
- **Skills** (`/code-review`, `/simplify`, `/loop`, `/batch`) : ce sont des instructions écrites pour le modèle, expliquées au [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension). Elles s'invoquent avec la même syntaxe.
- **Commandes personnalisées** : vous les écrivez vous-même dans `.claude/commands/`. C'est le format le plus ancien, aujourd'hui intégré aux skills mais toujours fonctionnel (section 15.6, [Les commandes slash personnalisées](15-workflows-avances.md#156-les-commandes-slash-personnalisées)).
- **Prompts MCP** : ils sont exposés par les serveurs MCP installés, au format `/mcp__<server>__<prompt>`.

### 4.5 Les commandes slash essentielles

Voici les commandes que vous rencontrerez le plus souvent. Pour toutes les autres, lancez `/help` en session ou ouvrez la [référence officielle](https://code.claude.com/docs/en/commands).

**Projet et contexte**

| Commande | Ce qu'elle fait |
|-------|--------------|
| `/init` | Génère `CLAUDE.md` en analysant le projet |
| `/plan [description]` | Entre en Plan Mode (aucune modification des fichiers) |
| `/clear [nom]` | Nouvelle conversation à contexte vide ; le nom étiquette l'ancienne dans `/resume` (alias : `/reset`, `/new`) |
| `/compact [instructions]` | Compresse la conversation en un résumé |
| `/context [all]` | Affiche l'usage du contexte avec des suggestions ; `all` développe le détail |
| `/memory` | Gère l'Auto Memory et ouvre les fichiers `CLAUDE.md` |

**Modèle, coûts et paramètres**

| Commande | Ce qu'elle fait |
|-------|--------------|
| `/model [nom]` | Change de modèle et l'enregistre comme modèle par défaut pour les sessions suivantes |
| `/effort [niveau]` | Règle l'effort : de `low` à `xhigh`, `max`, `auto` ; aussi `status` et `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Active ou désactive le fast mode : sur l'API Anthropic, seulement avec Fable 5.2, Opus 5.5 et Opus 5 ; avec un abonnement, il consomme des crédits d'utilisation |
| `/usage` | Coût de la session, limites du forfait, statistiques (alias : `/cost`, `/stats`) |
| `/config [clé=valeur]` | Ouvre les paramètres (thème, modèle, output style) ; avec `clé=valeur`, en change un sans les ouvrir |
| `/hooks` | Affiche les hooks configurés, en lecture seule |

**Reprendre une conversation ou en créer une branche**

| Commande | Ce qu'elle fait |
|-------|--------------|
| `/resume [session]` | Reprend une conversation (alias : `/continue`) |
| `/rename [nom]` | Renomme la session courante pour la retrouver dans `/resume` ; sans nom, en génère un à partir de la conversation |
| `/rewind` | Rembobine code et conversation jusqu'à un checkpoint (alias : `/checkpoint`, `/undo`) |
| `/branch [nom]` | Crée une branche de la conversation courante et vous y déplace |
| `/fork [prompt]` | Copie la conversation dans une nouvelle session en arrière-plan |
| `/subtask <task>` | Confie une tâche annexe à un subagent qui hérite de la conversation |

**Pendant le travail**

| Commande | Ce qu'elle fait |
|-------|--------------|
| `/btw [question]` | Question en aparté qui reste hors de la conversation ; sans question, rouvre la dernière |
| `/tasks` | Travail en arrière-plan de la session : subagents (même terminés), tâches planifiées, `/loop`, goals et forks ; `x` arrête une entrée (alias : `/bashes`) |
| `/recap` | Récapitulatif en une ligne de la session courante |
| `/help` | Liste toutes les commandes disponibles |
| `/exit` ou `/quit` | Ferme la session |

**Modifications et résultats**

| Commande | Ce qu'elle fait |
|-------|--------------|
| `/diff` | Affiche les modifications non commitées et celles de chaque tour, avec un onglet par dépôt |
| `/code-review [niveau]` | Review du diff ou d'une PR ; `ultra` l'exécute dans le cloud (alias : `/review`) |
| `/security-review` | Cherche des vulnérabilités dans les modifications de la branche par rapport à la branche par défaut d'`origin` |
| `/copy [N]` | Copie la dernière réponse dans le presse-papiers ; avec `N`, la N-ième en partant de la fin. Si elle contient des blocs de code, vous choisissez lesquels (`w` enregistre dans un fichier, utile via SSH) |

> Si l'une de ces commandes n'apparaît pas dans la liste, essayez d'abord de mettre à jour avec `claude update`.

#### `/init` — générer CLAUDE.md pour un nouveau projet

C'est la première commande à lancer sur un nouveau dépôt. Depuis la racine du projet, elle analyse la structure, les fichiers de configuration et les dépendances, puis écrit une ébauche de `CLAUDE.md` à peaufiner à la main. Les détails sont dans le chapitre [7. Mémoire persistante](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory).

#### `/plan` et le Plan Mode

Claude analyse le projet, peut lancer des commandes shell d'exploration et propose un plan. Il ne modifie pas les fichiers tant que vous n'approuvez pas. C'est la façon la plus sûre d'aborder un gros travail, et elle a son propre chapitre : [5. Plan Mode](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire).

#### `/clear`, `/compact`, `/context` — la gestion du contexte

Le sujet est traité dans le chapitre [8. La gestion du contexte](08-contexte.md#8-la-gestion-du-contexte). Les trois commandes :

- `/clear` remet tout à zéro et repart d'une session propre.
- `/compact` résume la conversation, conserve les décisions clés et libère des tokens.
- `/context` montre combien de contexte vous utilisez.

Un exemple :

```
[Après avoir lu 30 fichiers et fait un gros refactoring]
/context
> Context usage: 55% (220k / 400k token)
>   Tool results: 160k (fichiers lus, sorties de build)
>   Conversation: 48k

/compact en conservant la décision d'utiliser le pattern Repository
> [conversation compressée, contexte libéré]
```

#### `/memory` — Auto Memory

Cette commande liste les fichiers `CLAUDE.md` et les ouvre, active ou désactive l'Auto Memory et ouvre le dossier des mémoires. Pour savoir quels fichiers ont été chargés, utilisez `/context all`. Voir le chapitre [7. Mémoire persistante](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory).

#### `/agents` — les subagents

Aujourd'hui, `/agents` se contente de vous rappeler comment se créent les subagents : en le demandant à Claude, ou en écrivant les fichiers dans `.claude/agents/` (projet) ou `~/.claude/agents/` (utilisateur). L'assistant interactif n'existe plus. Le reste est dans le chapitre [12. Subagents](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé).

Pour voir les subagents de la session, y compris ceux déjà terminés, utilisez `/tasks`. Là où la messagerie entre sessions est active, il y a aussi `/list-agents` (alias `/peers`), qui liste les subagents, les teammates et les autres sessions auxquelles Claude peut écrire.

#### `/hooks` — inspecter la configuration des hooks

Pour chaque événement, la commande montre combien de hooks sont enregistrés et de quel fichier de paramètres ils viennent. Elle est en lecture seule : pour les modifier, ouvrez `settings.json`. Voir le chapitre [13. Hooks](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code).

#### `/model` et `/effort` — choisir le bon modèle

`/model` ouvre la liste des modèles et change celui en cours d'utilisation. Avec `Enter`, le choix devient le modèle par défaut des sessions suivantes ; avec `s`, il ne vaut que pour la session courante. L'option `--model` et la variable `ANTHROPIC_MODEL` ne valent, dans tous les cas, que pour une seule session. Pour `opusplan`, voir le chapitre [5. Plan Mode](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire).

`/effort` règle la profondeur du raisonnement du modèle : un niveau plus élevé coûte plus cher et prend plus de temps. La valeur par défaut est `medium` sur tous les modèles derrière les alias actuels ([section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude)). Voici comment cela fonctionne :

- Le niveau s'enregistre **par modèle**, donc chacun conserve le sien. Celui enregistré pour Opus 5.5 ou Sonnet 5.5 ne passe pas aux 5.6.
- `Enter` dans le curseur, ou un niveau écrit après `/effort`, l'enregistre comme valeur par défaut. Avec `s`, il ne vaut que pour la session courante.
- `Shift+↑` et `Shift+↓` l'augmentent ou le baissent sans ouvrir le curseur ([section 4.7](#47-les-raccourcis-clavier)).
- `max` ne vaut que pour la session en cours. `auto` efface le niveau enregistré et revient à la valeur par défaut, `/effort status` affiche celui qui est utilisé.
- **Ultracode** est un interrupteur à part, pas un niveau. Quand il est actif, Claude confie les tâches conséquentes à un [workflow dynamique](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques) (section 15.11). Il s'allume et s'éteint avec `Tab` dans le curseur ou avec `/effort ultracode [on|off]`.

Pour un raisonnement plus poussé sur un seul tour, écrivez `ultrathink` dans le prompt. Sur les modèles récents, Claude Code exécute ce tour à l'effort `xhigh`, puis revient au niveau de la session. Si vous ne voulez pas de ce mot-clé, réglez `CLAUDE_CODE_DISABLE_ULTRATHINK=1`.

#### `/rewind`, `/branch`, `/fork` — les checkpoints conversationnels

Ces commandes servent à revenir en arrière ou à essayer une autre voie :

- `/rewind` ramène code et conversation à un **point antérieur**, ou bien résume la conversation à partir du message que vous choisissez. Utilisez-la quand un chemin s'est révélé mauvais.
- `/branch [nom]` crée une **branche** de la conversation et vous y déplace. L'originale reste intacte et vous la retrouvez avec `/resume`.
- `/fork [prompt]` copie la conversation dans une **nouvelle session en arrière-plan**, visible dans `claude agents`. Vous continuez dans la session courante.

Si vous voulez au contraire que le résultat revienne ici, utilisez `/subtask <task>` : elle confie le travail à un subagent qui hérite de la conversation. Le choix entre ces commandes est repris dans [Les forks de conversation](15-workflows-avances.md#1510-les-forks-de-conversation) (section 15.10).

#### `/btw` — la question en aparté

Cette commande vous permet de poser une question qui n'entre pas dans la conversation. Claude répond en se fondant sur le contexte actuel, sans utiliser d'outils :

```
/btw quelle est la différence entre @wordpress/scripts et @wordpress/create-block ?
> [Claude répond de mémoire, aucun fichier lu, aucune modification]
```

Elle convient à un éclaircissement rapide pendant une tâche longue. Sans argument, elle rouvre le dernier échange ; les réponses précédentes se parcourent avec `Shift+←` et `Shift+→` (ou `[` et `]`) et se suppriment avec `x`. L'historique disparaît quand vous fermez Claude Code.

#### `/code-review` — trouver les bugs avant le commit

C'est une skill intégrée ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) qui cherche les **bugs fonctionnels** dans les modifications de votre branche. Sur la plupart des modèles, elle ne signale que ceux-ci et les violations de votre `CLAUDE.md`. Pour les réutilisations manquées, les simplifications et les inefficacités, il y a `/simplify`, qui applique les nettoyages sans chercher de bugs. `/verify`, elle, lance l'application et vérifie qu'une modification fonctionne vraiment.

La review tourne dans un subagent en arrière-plan, avec sa propre fenêtre de contexte. Vous continuez à travailler, et les résultats arrivent dans la conversation quand ils sont prêts. Elle fonctionne avec tous les forfaits et compte dans l'usage de la session, comme n'importe quelle autre requête.

La commande accepte trois indications, dans cet ordre :

- Le niveau, de `low` à `max`. Avec `low`, vous ne voyez que les signalements les plus sûrs ; à partir de `medium`, la couverture s'élargit. Si vous ne l'écrivez pas, Claude Code réutilise le dernier que vous avez tapé, même dans une autre session, et vous en avertit. `ultra` déplace la review dans le cloud ([section 4.6](#46-les-commandes-slash-pour-des-workflows-spécifiques)).
- Les options, expliquées ci-dessous.
- Ce qu'il faut relire : le numéro d'une pull request, une branche, un intervalle de commits ou un chemin. Si vous ne l'indiquez pas, sur la plupart des modèles, la review compare toute la branche avec la branche par défaut. Elle ajoute les modifications non commitées, mais seulement celles des fichiers déjà suivis. Avec les branches empilées de Graphite ou de git-town, elle ne regarde que la branche courante.

```
# Review de la branche courante, avec le niveau utilisé la dernière fois
/code-review

# Couverture large sur la pull request 1234
/code-review high 1234

# Seulement src/auth, en appliquant tout de suite les corrections
/code-review medium --fix src/auth

# Les 15 derniers commits, sans limite de signalements
/code-review --max-findings all HEAD~15..HEAD

# Aussi les remarques mineures et les bugs qui étaient déjà là
/code-review --include-nits --include-pre-existing
```

Sur les modèles Fable et à partir d'Opus 5.5, en dessous du niveau `max`, la review masque les **remarques mineures** et les bugs préexistants. Si elle ne signale rien, il peut donc quand même y avoir quelque chose : les deux options du dernier exemple le montrent. Les problèmes de sécurité et les violations de `REVIEW.md` apparaissent toujours.

Deux autres options décident du sort des signalements :

- `--fix` demande à Claude de corriger les fichiers, en respectant votre mode de permission. Les modifications viennent d'un subagent et `/rewind` ne les annule pas toutes : pour revenir en arrière, utilisez git.
- `--comment` publie les signalements comme commentaires inline sur la pull request GitHub, ou comme note sur une merge request GitLab via la CLI `glab`.

Les règles de review de l'équipe vont dans un fichier **`REVIEW.md`** à la racine du dépôt. Vous pouvez en ajouter d'autres dans les sous-dossiers, pour les modifications qui les concernent. Claude Code lit la version qui se trouve sur la branche par défaut d'`origin`, dans l'état du dernier fetch. Tant que le fichier n'est que sur votre branche, il n'a aucun effet.

Si vous écrivez une skill de projet nommée `code-review`, elle prend la place de la skill intégrée. Pour empêcher Claude de lancer la review de sa propre initiative, réglez `"code-review": "user-invocable-only"` dans `skillOverrides` de `settings.json`.

#### `/security-review` — les vulnérabilités de la branche

Cette commande compare votre branche avec la branche par défaut du remote `origin` et cherche les risques typiques : injections, problèmes d'authentification et d'autorisation, données sensibles exposées. Claude peut aussi la lancer à partir d'une demande en langage naturel (« vérifie la sécurité de ces modifications avant la PR ») : dans ce cas, il peut d'abord vous demander confirmation.

```
# Avant d'ouvrir la pull request
/security-review
```

Il lui faut `origin/HEAD`, la référence qui indique la branche par défaut du remote. Dans un clone complet, elle est toujours là, mais elle manque dans les checkouts à branche unique, dans beaucoup de pipelines de CI et dans les dépôts sans `origin`. Dans ces cas, vous voyez l'erreur `ambiguous argument 'origin/HEAD...'`. Si le remote existe, créez la référence :

```bash
# Demande au remote quelle est sa branche par défaut
git fetch origin
git remote set-head origin --auto

# Ou bien en l'indiquant explicitement
git remote set-head origin main
```

Elle trouve les oublis les plus courants, mais ne remplace pas un audit de sécurité. La défense principale reste les permissions et les garde-fous du [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous).

### 4.6 Les commandes slash pour des workflows spécifiques

Les autres commandes, regroupées par catégorie. Les détails de chacune sont dans la [référence officielle](https://code.claude.com/docs/en/commands).

**Revue du code**

| Catégorie | Commandes |
|----|----------|
| Review dans le cloud | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Code review et vérification locale | `/code-review [niveau] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Pull request | `/ship` ouvre la PR, la relit et corrige la CI et les commentaires ; `/steward` suit une PR déjà ouverte. Le merge vous revient ([section 15.13](15-workflows-avances.md#mener-une-pull-request-à-son-terme-ship-et-steward)) |

**Travail en session**

| Catégorie | Commandes |
|----|----------|
| Exécution et batch | `/batch <instruction>`, `/loop [interval] [prompt]`, `/schedule [description]` (alias `/routines`), `/goal [condition]`, `/deep-research <question>` |
| Travail en arrière-plan | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Modèle et contexte | `/autocompact [token]`, `/add-dir <path>` |
| Artifacts (là où disponibles) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Export | `/export [filename]`, `/copy [N]` |

**Configurer Claude Code**

| Catégorie | Commandes |
|----|----------|
| Permissions et configuration | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [demande]` |
| MCP, plugins et skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Expérience terminal | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui classic` ou `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Accessibilité et saisie | `/voice`, avec un mode facultatif `hold`, `tap` ou `off` |
| Diagnostic et dépannage | `/doctor`, `/debug [description]`, `/usage` |

**Compte et autres environnements**

| Catégorie | Commandes |
|----|----------|
| Intégration IDE/web | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| Migration et intégrations | `/import [source]` (depuis Codex, Gemini CLI ou Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Auth, profil et limites | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/usage-credits` |
| État et statistiques | `/status`, `/insights`, `/changelog` (alias `/release-notes`), `/team-onboarding` |
| Apprentissage et retours | `/powerup`, `/feedback`, `/bug` |

### 4.7 Les raccourcis clavier

#### Les modes de permission (le cycle principal)

`Shift+Tab` passe d'un mode de permission à l'autre, dans cet ordre : `default` (que l'indicateur appelle *Manual*), `acceptEdits`, `plan`. Viennent ensuite, s'ils sont disponibles, `bypassPermissions` et `auto`. Depuis `auto`, la première pression ramène à `default`.

Les sessions interactives démarrent en `auto` avec tous les forfaits, il faut donc trois pressions pour arriver au **Plan Mode**. Depuis `default`, deux suffisent. Pour en sortir, appuyez jusqu'à revenir au mode voulu : le mode actif est toujours indiqué sous le prompt. Devant le menu d'approbation, en revanche, `Shift+Tab` **approuve le plan** : appuyez d'abord sur `Esc` ([chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)). Sous Windows, si le terminal ne reconnaît pas `Shift+Tab`, utilisez `Alt+M`.

#### Modèle et thinking

| Raccourci | Action |
|----|-------|
| `Alt+P` (`Option+P` sous macOS) | Ouvre la liste des modèles sans effacer le prompt en cours |
| `Alt+T` (`Option+T` sous macOS) | Active ou désactive l'extended thinking ; sans effet sur Fable, Haiku 5.5 et, à partir de la 5.5, Opus et Sonnet, qui raisonnent toujours |
| `Alt+O` (`Option+O` sous macOS) | Active ou désactive le fast mode, sur les mêmes modèles que `/fast` ([section 4.5](#45-les-commandes-slash-essentielles)) |
| `Shift+↑` / `Shift+↓` | Augmente ou baisse l'effort d'un niveau, seulement pour la session courante (depuis la v2.1.354) |
| `Ctrl+X` puis `=` ou `-` | La même chose, pour les terminaux qui ne transmettent pas `Shift+↑` (Apple Terminal, Git Bash, Konsole) |

Les raccourcis de l'effort ne fonctionnent pas avec le Claude apps gateway, ni sur l'API Anthropic si vous avez désactivé la télémétrie. Sous macOS, `Option+P` exige *Option as Meta key* dans les paramètres du terminal ; `Option+T`, non.

#### Session et flux

**Interrompre et quitter**

| Raccourci | Action |
|----|-------|
| `Ctrl+C` | Interrompt l'opération en cours ; au repos, la première pression vide la saisie et la seconde quitte |
| `Ctrl+D` | À saisie vide, quitte la session : la première pression demande confirmation, la seconde dans les 800 ms ferme. Avec du texte, efface le caractère après le curseur |
| `Esc` | Interrompt Claude en plein tour, en conservant le travail fait ; ferme les boîtes de dialogue |
| `Esc Esc` | Avec du texte dans la saisie, l'efface et l'enregistre dans l'historique ; à saisie vide, ouvre le menu de `/rewind` |

**Saisie, écran et arrière-plan**

| Raccourci | Action |
|----|-------|
| `Ctrl+L` | Redessine l'écran (saisie et conversation restent) |
| `Ctrl+S` | Met de côté le prompt en cours ; à saisie vide, le restaure |
| `Ctrl+V` | Colle une image depuis le presse-papiers (`Alt+V` sous Windows et WSL) |
| `Ctrl+T` | Affiche ou masque la checklist des tâches de Claude |
| `Ctrl+Enter` ou `Ctrl+X Ctrl+S` | Envoie tout de suite les messages en file d'attente ; la seconde forme fonctionne dans tous les terminaux |
| `?` | À saisie vide, ouvre le panneau des raccourcis |
| `Ctrl+B` | Passe en arrière-plan les commandes et les agents en cours (dans tmux : deux fois) |
| `Ctrl+X Ctrl+K` | Arrête tous les subagents en arrière-plan (deux fois en 3 secondes pour confirmer) |

Si vous appuyez sur `Enter` pendant que Claude travaille, le message est mis **en file d'attente** et n'interrompt pas le tour. Claude le lit dès que se terminent les appels aux outils en cours. Les commandes et les lignes `!` partent, elles, à la fin du tour, dans l'ordre où vous les avez écrites. Pour corriger ce qui est en file d'attente, appuyez sur `Flèche haut` depuis la première ligne de la saisie.

Quand l'auto mode bloque une commande, ou que la sandbox bloque un site, vous pouvez décider au clavier sans réécrire le prompt :

| Raccourci | Action |
|----|-------|
| `Ctrl+X Y` | Autorise toujours l'action bloquée |
| `Ctrl+X O` | L'autorise une seule fois ; pour un site bloqué par la sandbox, pour toute la session |
| `Ctrl+X D` | La refuse et passe à la demande suivante |

Avant de choisir « toujours », lisez le [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous).

#### Transcript et historique

| Raccourci | Action |
|----|-------|
| `Ctrl+O` | Ouvre le transcript viewer, avec le détail de chaque outil et appel MCP |
| `Ctrl+R` | Cherche dans l'historique des prompts |
| `Flèches haut/bas` (ou `Ctrl+P`/`Ctrl+N`) | Navigue dans l'historique |

Le transcript viewer se ferme avec `q` ou `Esc`. Les autres touches dépendent du renderer :

- Dans le classique, `Ctrl+E` développe et replie tout le contenu.
- Dans le renderer plein écran (`/tui fullscreen`), `[` écrit toute la conversation dans le scrollback, où vous pouvez chercher avec `Cmd+F` et copier. `v` l'ouvre dans `$VISUAL`/`$EDITOR`, `{` et `}` sautent d'un prompt à l'autre, `?` affiche les raccourcis.

#### Édition du prompt (style readline)

| Raccourci | Action |
|----|-------|
| `Ctrl+A` | Début de ligne |
| `Ctrl+E` | Fin de ligne |
| `Ctrl+K` | Efface jusqu'à la fin de ligne |
| `Ctrl+U` | Efface jusqu'au début de ligne |
| `Ctrl+W` | Efface jusqu'à l'espace précédent (un chemin entier d'un coup) |
| `Ctrl+Y` | Recolle le dernier texte effacé |
| `Alt+B` / `Alt+F` | Déplace le curseur d'un mot en arrière / en avant |
| `Ctrl+G` ou `Ctrl+X Ctrl+E` | Ouvre le prompt dans `$EDITOR`, pratique pour les textes longs |
| `Ctrl+_` | Annule la dernière modification de la saisie |

Ce sont les conventions de `bash`, `zsh` et Emacs.

#### Multiligne

| Méthode | Disponibilité |
|---|---|
| `\` + `Enter` | Tous les terminaux |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Windows Terminal à partir de la 1.25, Apple Terminal sous macOS 27 (natif) |
| `Option+Enter` (macOS) | Après configuration *Option as Meta* |
| `Ctrl+J` | Tous les terminaux |

Sous VS Code, Grok Build (l'ex-Cursor), Devin Desktop, Zed et Alacritty avant la 0.16, exécutez une fois `/terminal-setup`, qui configure `Shift+Enter`. Dans Windows Terminal avant la 1.25, `Shift+Enter` envoie le prompt : utilisez `Ctrl+J`.

#### Mode Vi

Si vous venez de Vim, activez-le avec `/config` → Editor mode → Vim. Vous avez les modes NORMAL, INSERT et VISUAL, les déplacements (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) et les opérateurs (`d`, `c`, `y`, `>`/`<`). La liste complète est dans la [documentation du mode interactif](https://code.claude.com/docs/en/interactive-mode).

### 4.8 La syntaxe `@`, `!`, `/` — les trois préfixes qui changent tout

Trois caractères ouvrent autant de raccourcis dans le prompt.

#### `/` — le sélecteur de commandes

En début de ligne, il ouvre la liste de toutes les commandes slash de la session. Continuez à taper pour la restreindre :

```
/co
> /compact     Compresser la conversation...
> /config      Ouvrir le panneau des paramètres...
> /context     Afficher l'usage du contexte...
> /continue    Alias de /resume...
> /copy        Copier la dernière réponse...
> /cost        Alias de /usage...
```

#### `!` — bash inline

En début de ligne, il exécute le reste **comme commande shell**, sans passer par le modèle et sans demander de permission. La sortie entre dans la conversation :

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

C'est pratique pour les contrôles rapides (`git status`, `ls`, `pwd`, `echo $VAR`). Deux détails à connaître :

- Claude répond de lui-même à la sortie dès qu'elle arrive. Avec `! npm test`, vous obtenez tout de suite l'explication des échecs, mais la réponse coûte autant qu'un prompt normal. Pour n'avoir que la sortie dans le contexte, réglez `"respondToBashCommands": false` dans `settings.json`.
- En général, ces commandes tournent **hors de la sandbox** même quand elle est active, parce que la sandbox concerne les commandes lancées par Claude. C'est aussi le cas en mode *strict*.

#### `@` — les références aux fichiers et aux subagents

N'importe où dans la phrase, il ouvre une liste qui complète deux choses :

- Les chemins des fichiers et des dossiers du projet. Écrivez `@src/`, appuyez sur `Tab` et vous arrivez à `src/claude-code-guide-it.md` : Claude lit ce fichier.
- Les subagents disponibles. `@agent-wp-security-auditor` en invoque un par son nom (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)).

On peut les combiner :

```
Relis @src/claude-code-guide-it.md à la recherche de coquilles dans les chapitres 5 et 6.
Quand tu trouves une section qui parle de sécurité,
délègue à @agent-wp-security-auditor pour un audit plus approfondi.
```

---

> ← [3. Le premier projet de bout en bout](03-premier-projet.md) | [Sommaire](README.md) | [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) →
