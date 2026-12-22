# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. Le premier projet de bout en bout](03-premier-projet.md) | [Sommaire](README.md) | [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) →

---

## 4. Commandes et raccourcis essentiels

Claude Code est une application **pensée d'abord pour la commande** : pas de menus déroulants, pas de palette de boutons, pas de préférences cachées dans des boîtes de dialogue. Tout se fait avec trois types de syntaxe que vous apprendrez une fois et utiliserez des milliers de fois. Ce chapitre explique d'abord la philosophie, puis entre dans le détail des commandes les plus utilisées au quotidien.

### 4.1 La syntaxe par commandes : pourquoi elle fonctionne ainsi

Si vous venez d'une application de bureau, vous vous attendez à des menus, des icônes, des raccourcis avec une étiquette sous le bouton. Claude Code n'a rien de tout cela : il se pilote **en écrivant**, à travers trois familles de syntaxe :

- **Options CLI** (passées à `claude` depuis le terminal) : `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. Elles définissent **comment se lance** une session.
- **Commandes slash** (saisies dans la session interactive) : `/init`, `/clear`, `/plan`, `/model`. Elles changent l'état ou exécutent des actions **pendant** la session.
- **Raccourcis clavier** : `Shift+Tab`, `Esc Esc`, `Alt+P`. Ils modifient comportement et modes **à la volée**.

À première vue, cela peut faire peur : sans menu où « regarder », comment découvrir ce qui existe ? La réponse est le sélecteur : tapez `/` seul dans la session et la liste filtrable de toutes les commandes slash disponibles s'ouvre, les commandes intégrées, celles installées par des plugins et celles que vous avez ajoutées. Tapez `/co` et vous filtrez sur `/compact`, `/config`, `/copy`, `/continue`, `/cost`. Il en va de même pour `claude --help` depuis le terminal pour les options.

Le principe est celui adopté par git, vim, SQL et presque tous les outils professionnels du terminal : **l'efficacité avant la découvrabilité**. Apprendre une commande coûte plus que cliquer sur un bouton la première fois ; mais la commande, vous la tapez en une demi-seconde cent fois de suite, et sur une session de travail intense cela fait la différence. Une fois intériorisé que `/clear` réinitialise le contexte, vous ne cherchez plus un bouton « nouvelle conversation », parce que deux caractères sont plus rapides que n'importe quel clic.

> **Un état d'esprit utile**. Pensez au prompt comme à un shell augmenté. En bash vous tapez `git status`, dans Claude Code vous tapez `/context`. La différence n'est pas cosmétique : le modèle lit votre saisie et décide quoi faire, mais les commandes intégrées qui commencent par `/` ou les raccourcis avec modificateur sont **déterministes** : ils agissent sur l'environnement de la session, pas sur l'agent (les skills invoquées comme commandes slash, telles que `/code-review` ou `/simplify`, sont en revanche des prompts exécutés par le modèle : [section 4.4](#44-les-commandes-slash-le-cœur-de-la-session-interactive)). C'est la même distinction qu'entre une commande shell et une demande en langage naturel au modèle.

Trois préfixes spéciaux rendent l'expérience encore plus fluide : `@` pour référencer un fichier ou un subagent (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)), `!` pour exécuter une ligne de shell sans interprétation par le modèle, `/` pour le sélecteur de commandes. Je les approfondis en 4.8.

> **Avertissement sur l'évolution.** Claude Code introduit de nouvelles commandes slash presque à chaque release : des ~30 de la mi-2025 aux 90+ d'avril 2026, jusqu'aux plus de 110 entrées (commandes intégrées et skills incluses) de la référence officielle d'octobre 2026. Ce guide documente les commandes les plus stables et les plus utilisées au moment de la rédaction. Pour la liste vivante et complète : `claude --help` depuis le terminal, `/help` ou `/` dans la session, et la [référence CLI officielle](https://code.claude.com/docs/en/cli-reference).

### 4.2 Les options CLI essentielles

Ce sont les options que vous utiliserez chaque jour : je les résume dans un tableau synthétique, avant d'approfondir les plus importantes.

| Option | Forme courte | Ce qu'elle fait |
|---|---|---|
| `claude` | — | Lance une session interactive |
| `claude "prompt"` | — | Lance avec un prompt initial déjà écrit |
| `claude --continue` | `-c` | Reprend la session la plus récente dans le répertoire |
| `claude --resume` | `-r` | Ouvre un sélecteur des sessions passées pour choisir |
| `claude --print "prompt"` | `-p` | Mode non interactif (headless) : exécute, affiche, quitte |
| `claude --model <nom>` | — | Choisit le modèle (ex. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <mode>` | — | Démarre dans un mode de permission précis (`default` ou son alias `manual`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --output-format <fmt>` | — | Format de sortie : `text`, `json`, `stream-json` (pour les pipelines CI/CD) |
| `claude --add-dir <path>` | — | Ajoute des répertoires de travail accessibles en plus du `cwd` |
| `claude --dangerously-skip-permissions` | — | Saute toutes les confirmations. Uniquement dans des environnements isolés (voir chapitre 9) |
| `claude --version` | `-v` | Affiche la version installée |
| `claude --help` | `-h` | Liste les options principales |

#### `-p` / `--print` : le mode headless

C'est l'option qui ouvre Claude Code au monde de l'automatisation : elle exécute un seul prompt, affiche la sortie et quitte, sans ouvrir de session interactive. C'est le pilier de toute intégration CI/CD :

```bash
# Exemple : review automatique des modifications d'une PR
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline : passer un fichier via stdin
cat changelog.md | claude -p "Résume ce changelog en 5 points"
```

Combinée avec `--output-format json`, elle produit une sortie structurée que les étapes suivantes du pipeline peuvent parser. Voir aussi `--max-turns` et `--max-budget-usd` en 4.3 pour limiter l'exécution.

#### `-c` / `--continue` et `-r` / `--resume`

Ce sont les deux syntaxes pour reprendre une conversation, et la différence est simple :

- `claude -c` ouvre **la dernière session** dans ce répertoire. Cas d'usage : vous avez fermé la session il y a dix minutes et voulez reprendre là où vous en étiez.
- `claude -r` ouvre un **sélecteur interactif** qui montre toutes les sessions passées (avec nom, date, premier prompt). Cas d'usage : vous voulez revenir à cette conversation d'il y a trois jours sur le refactoring du module auth.

Les deux acceptent aussi un prompt supplémentaire pour repartir avec une nouvelle demande :

```bash
claude -c "Continue à partir du refactoring : ajoute maintenant les tests"
```

#### `--model` et ses alias

Trois alias principaux (`sonnet`, `opus`, `haiku` ; en octobre 2026, `haiku` pointe vers Haiku 5.5, qui exige la v2.1.293 ou ultérieure) plus le mode hybride `opusplan` (voir [chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)) et la syntaxe avec ID complet (`claude-sonnet-5-5`, `claude-opus-5-5`, etc.) ; s'y ajoutent `fable` pour la classe supérieure et `best`, qui pointe vers Fable où il est disponible et sinon vers Opus. Les alias se mettent à jour automatiquement vers le modèle le plus récent : le même `--model sonnet` écrit aujourd'hui ou dans un mois peut pointer vers des versions différentes du modèle. Pour la reproductibilité en CI/CD, utilisez l'ID complet : à partir de la génération 4.6, même les ID sans date, comme `claude-opus-5-5`, sont des snapshots fixes qui ne changent pas dans le temps.

### 4.3 Les options CLI avancées

Une sélection d'options spécialisées, regroupées par scénario. La liste à jour est toujours celle de [`claude --help`](https://code.claude.com/docs/en/cli-reference).

| Catégorie | Options principales | Quand vous en avez besoin |
|---|---|---|
| Exécution bornée | `--max-turns N`, `--max-budget-usd X` | Limiter le coût ou la profondeur en mode headless |
| Sortie structurée | `--output-format json` ou `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Parsing automatique en pipeline, validation de schéma |
| Sessions avancées | `--fork-session`, `--session-id <UUID>`, `--name "<nom>"` (`-n`), `--no-session-persistence` | Branching, ID contrôlé, sessions éphémères |
| MCP et plugins | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Configuration fine des outils et des intégrations |
| Sessions cloud et distantes | `--cloud "task"` (l'ancien `--remote` est un alias déprécié), `--remote-control [nom]` (`--rc`), `--teleport`, `--from-pr <numéro>` | Lancer des sessions cloud, piloter la session locale depuis claude.ai, les ramener dans le terminal |
| Worktree et équipe | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Travail parallèle sur des branches isolées avec git worktree |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Personnaliser ou étendre les instructions système |
| Subagents en ligne | `--agent <nom>`, `--agents '{"name":{"prompt":"..."}}'` | Définir des subagents à la volée sans créer de fichiers |
| Diagnostic | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Dépannage des hooks, de MCP, des comportements anormaux ; `--safe-mode` démarre sans personnalisations (CLAUDE.md, skills, hooks, MCP) |
| Performance | `--bare`, `--exclude-dynamic-system-prompt-sections` | Démarrage rapide pour les scripts, optimisation du cache |
| Effort/thinking | `--effort <niveau>` : `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Compromis vitesse / profondeur |

S'y ajoutent les **sous-commandes**, c'est-à-dire les commandes séparées qui n'utilisent pas le préfixe `claude` comme argument de session (l'état des lieux en octobre 2026) :

| Sous-commande | Ce qu'elle fait |
|---|---|
| `claude doctor` | Diagnostic de l'installation |
| `claude install [version]`, `claude update` | Installe ou met à jour la CLI |
| `claude auth login`, `logout`, `status` | Gère l'authentification |
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Gèrent les plugins et les serveurs MCP |
| `claude setup-token` | Token longue durée pour la CI |
| `claude agents` | Ne liste plus les subagents mais ouvre l'*agent view*, la vue depuis laquelle on surveille et on lance des sessions parallèles |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Gèrent les sessions en arrière-plan une par une depuis le shell |
| `claude ultrareview [target]` | La review cloud en mode non interactif ; en session, `/ultrareview` est depuis la v2.1.223 un alias de `/code-review ultra` |
| `claude import [source]` | Importe la configuration de Codex, Gemini CLI ou Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Les règles du classificateur de l'auto mode |
| `claude project purge [path]` | Efface tout l'état local d'un projet |

La logique est simple : les **options** modifient le lancement d'une session, les **sous-commandes** exécutent des actions d'administration sans l'ouvrir.

### 4.4 Les commandes slash : le cœur de la session interactive

Une fois dans la session, les **commandes slash** sont le moyen de dire à Claude Code « fais cette chose précise » sans ambiguïté. La distinction importante est entre :

- **Commandes slash intégrées** : elles font partie du produit de base (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`, etc.). Ce sont les briques du système.
- **Skills** invoquées comme commandes slash (`/code-review`, `/simplify`, `/loop`, `/batch`, etc.). Ce sont des playbooks documentés au [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension) et elles se comportent comme des commandes slash parce qu'Anthropic a choisi la même syntaxe : vous tapez `/`, vous voyez tout ensemble.
- **Commandes personnalisées** que vous pouvez définir vous-même dans `.claude/commands/`, le format le plus ancien, aujourd'hui intégré aux skills mais toujours fonctionnel (voir la section 15.6, [Commandes slash personnalisées](15-workflows-avances.md#156-les-commandes-slash-personnalisées)) ; elles apparaîtront dans le même sélecteur.
- **Prompts MCP** : les serveurs MCP installés peuvent exposer des commandes au format `/mcp__<server>__<prompt>`.

Tous apparaissent dans le même sélecteur quand vous tapez `/`, et vous pouvez le filtrer au clavier en écrivant les premières lettres.

### 4.5 Les commandes slash essentielles

En octobre 2026, la référence officielle liste plus de 110 entrées entre commandes intégrées et skills incluses (plus celles ajoutées par les plugins et MCP), et la liste s'allonge à chaque release. Ce tableau est une **sélection** des commandes que vous rencontrerez le plus souvent au quotidien : pour la liste vivante et complète, lancez `/help` en session ou consultez la [référence officielle](https://code.claude.com/docs/en/commands).

| Commande | Ce qu'elle fait |
|---|---|
| `/help` | Liste toutes les commandes disponibles |
| `/init` | Génère `CLAUDE.md` en analysant le projet |
| `/plan [description]` | Entre en Plan Mode (aucune modification des fichiers) |
| `/clear [nom]` | Nouvelle conversation à contexte vide ; le nom étiquette l'ancienne dans `/resume` (alias : `/reset`, `/new`) |
| `/compact [instructions]` | Compresse la conversation en un résumé |
| `/context [all]` | Affiche l'usage du contexte avec des suggestions ; `all` développe le détail |
| `/memory` | Gestion d'Auto Memory et des fichiers `CLAUDE.md` chargés |
| `/tasks` | Travail en arrière-plan de la session, subagents compris (alias : `/bashes`) |
| `/hooks` | Navigateur en lecture seule de la configuration des hooks active |
| `/model [nom]` | Change de modèle et l'enregistre comme défaut pour les sessions suivantes |
| `/effort [niveau]` | Règle l'effort : de `low` à `xhigh`, `max`, `auto` ; aussi `status` et `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Active/désactive le fast mode (seulement Opus 5.5, Opus 5, Opus 4.8) |
| `/rewind` | Rembobine code et conversation jusqu'à un checkpoint (alias : `/checkpoint`, `/undo`) |
| `/branch [nom]` | Crée une branche de la conversation courante et vous y déplace |
| `/fork [prompt]` | Copie la conversation dans une nouvelle session en arrière-plan |
| `/subtask <task>` | Confie une tâche annexe à un subagent qui hérite de la conversation |
| `/rename [nom]` | Renomme la session courante pour la retrouver dans `/resume` ; sans nom, en génère un à partir de la conversation |
| `/resume [session]` | Reprend une conversation (alias : `/continue`) |
| `/diff` | Visualiseur de diff interactif (modifications non commitées + diff par tour) |
| `/copy [N]` | Copie la dernière réponse dans le presse-papiers ; avec `N`, copie la N-ième en partant de la fin. S'il y a des blocs de code, ouvre un sélecteur (`w` enregistre dans un fichier, utile via SSH) |
| `/usage` | Coût de la session, limites de l'abonnement, statistiques (alias : `/cost`, `/stats`) |
| `/btw [question]` | Question en aparté qui ne pollue pas l'historique (pas de tool use) ; sans question, rouvre la dernière |
| `/code-review [niveau]` | Review du diff ou d'une PR ; `ultra` l'exécute dans le cloud (alias : `/review`) |
| `/security-review` | Cherche des vulnérabilités dans les modifications de la branche par rapport à la branche par défaut d'`origin` |
| `/recap` | Récapitulatif en une ligne de la session courante |
| `/config [clé=valeur]` | Panneau des réglages (thème, modèle, output style, etc.) ; avec `clé=valeur`, définit le réglage sans l'ouvrir |
| `/exit` ou `/quit` | Ferme la session |

> Si une commande du tableau n'apparaît pas dans le sélecteur, votre installation a probablement quelques releases de retard : mettez-la à jour avec `claude update`.

#### `/init` — générer CLAUDE.md pour un nouveau projet

Voir le chapitre [7. Mémoire persistante](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory). En résumé : lancée depuis la racine du projet, elle analyse la structure, les fichiers de configuration et les dépendances et produit une ébauche de `CLAUDE.md` à peaufiner à la main. C'est la première commande à lancer sur un nouveau dépôt.

#### `/plan` et le Plan Mode

Voir le chapitre [5. Plan Mode](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire). Claude analyse, peut lancer des commandes shell d'exploration et propose un plan, mais ne modifie pas les fichiers tant que vous n'approuvez pas. C'est la fonctionnalité la plus importante pour un usage sûr de la CLI.

#### `/clear`, `/compact`, `/context` — la gestion du contexte

Voir le chapitre [8. La gestion du contexte](08-contexte.md#8-la-gestion-du-contexte). En trois commandes :

- `/clear` remet tout à zéro et repart d'une session propre.
- `/compact` résume la conversation en conservant les décisions clés et libère des tokens.
- `/context` montre combien vous consommez et vous dit si c'est le moment d'intervenir.

Exemple concret :

```
[Après avoir lu 30 fichiers et fait un gros refactoring]
/context
> Context usage: 78% (156k / 200k token)
>   Tool results: 112k (fichiers lus, sorties de build)
>   Conversation: 38k

/compact en conservant la décision d'utiliser le pattern Repository
> [conversation compressée, contexte libéré]
```

#### `/memory` — Auto Memory

Voir le chapitre [7. Mémoire persistante](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory). Montre les fichiers `CLAUDE.md` chargés dans la session courante, permet d'activer ou de désactiver Auto Memory et ouvre le dossier des mémoires.

#### `/agents` — les subagents

Voir le chapitre [12. Subagents](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé). L'assistant interactif qui créait et gérait les subagents a été retiré dans la v2.1.198 : aujourd'hui, `/agents` se contente de rappeler que les subagents se créent en le demandant à Claude, ou en écrivant directement les fichiers dans `.claude/agents/` (projet) ou `~/.claude/agents/` (utilisateur). Pour voir ceux au travail dans la session courante, y compris ceux déjà terminés, on utilise `/tasks` ; `/list-agents` (alias `/peers`, seulement là où la messagerie entre sessions est active, introduite dans la v2.1.224) liste en revanche les subagents, les teammates et les autres sessions auxquelles Claude peut écrire.

#### `/hooks` — inspecter la configuration des hooks

Voir le chapitre [13. Hooks](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code). Montre la configuration des hooks active : pour chaque événement, combien de hooks sont enregistrés et depuis quel fichier de réglages. **En lecture seule** : pour modifier les hooks, vous devez éditer `settings.json` directement.

#### `/model` et `/effort` — choisir le bon modèle

Voir le chapitre [5. Plan Mode](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire) (paragraphe `opusplan`). `/model` ouvre le sélecteur et vous permet de changer à chaud ; depuis la v2.1.153, il enregistre aussi le choix comme défaut pour les sessions suivantes (dans le sélecteur, `Enter` enregistre le défaut, `s` change seulement pour la session courante, tandis que l'option `--model` et la variable `ANTHROPIC_MODEL` restent limitées à la session). `/effort` règle le « niveau d'effort » du modèle (plus il est élevé, plus augmentent le temps de raisonnement, la qualité potentielle de la sortie et le coût). Le défaut est `medium` sur Opus 5.5, Sonnet 5.5 et Haiku 5.5 et `high` sur les autres modèles qui prennent en charge l'effort. Le comportement suit celui de `/model` :

- depuis la v2.1.251, le niveau choisi est **enregistré par modèle**, de sorte que chaque modèle conserve le sien quand vous passez de l'un à l'autre ; `Enter` dans le curseur (ou un niveau écrit après `/effort`) l'enregistre comme défaut, tandis que `s` l'applique à la seule session courante (depuis la v2.1.257) ;
- `max` ne vaut toujours que pour la session en cours, `auto` efface le niveau enregistré pour le modèle actif et le ramène à son défaut, `/effort status` affiche le niveau en usage ;
- **Ultracode** n'est pas un niveau d'effort mais un interrupteur à part : quand il est actif, Claude orchestre un [workflow dynamique](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques) (section 15.11) pour les tâches conséquentes. Depuis la v2.1.284, il s'allume et s'éteint avec `Tab` dans le curseur ou avec `/effort ultracode [on|off]`, sans plus forcer le niveau à `xhigh`.

Pour demander un raisonnement plus poussé sur un seul tour sans toucher au réglage de session, il suffit d'insérer le mot `ultrathink` dans le prompt : Claude Code le reconnaît et ajoute une instruction dans le contexte, tandis que l'effort envoyé à l'API reste inchangé.

#### `/rewind`, `/branch`, `/fork` — les checkpoints conversationnels

Des commandes apparentées pour gérer le « temps » dans la session :

- `/rewind` rembobine jusqu'à un **point antérieur** de la conversation et restaure l'état (code et contexte), ou bien résume la partie de la conversation qui commence au message choisi. C'est une commande puissante pour qui expérimente : vous l'utilisez quand un chemin s'est révélé mauvais et que vous voulez revenir N étapes en arrière. Depuis la v2.1.108, `/undo` n'est plus une commande distincte mais un alias de `/rewind`.
- `/branch [nom]` crée une **branche** de la conversation au point courant et vous y déplace : la conversation d'origine reste intacte, tandis que vous continuez sur une ligne parallèle. Cas d'usage : vous avez une idée alternative et voulez l'explorer sans perdre le fil principal ; vous revenez à l'original avec `/resume`.
- `/fork [prompt]` copie, depuis la v2.1.212, la conversation dans une **nouvelle session en arrière-plan**, visible dans `claude agents`, pendant que vous continuez à travailler dans la session courante. Le comportement précédent, c'est-à-dire un subagent qui hérite de toute la conversation et rapporte ici le résultat à la fin, est passé à `/subtask <task>`. Le choix entre les trois, en pratique, est traité dans [Les forks de conversation](15-workflows-avances.md#1510-les-forks-de-conversation) (section 15.10).

#### `/btw` — la question en aparté

C'est une commande peu connue mais utile : elle vous permet de poser une question que vous **ne voulez pas dans l'historique** de la session. Claude la voit et répond en se fondant sur le contexte actuel, mais la conversation n'est pas polluée et aucun tool use n'est exécuté. Exemple :

```
/btw quelle est la différence entre @wordpress/scripts et @wordpress/create-block ?
> [Claude répond de mémoire, aucun fichier lu, aucune modification]
```

C'est parfait pour des éclaircissements rapides pendant une tâche longue, sans en faire dérailler le fil. Depuis la v2.1.212, les questions en aparté ont aussi un historique : `/btw` sans argument rouvre le panneau sur le dernier échange, les réponses précédentes se parcourent avec `Shift+←` et `Shift+→` (ou `[` et `]`) et `x` les supprime ; l'historique vit en mémoire et disparaît à la fermeture de Claude Code.

#### `/code-review` — trouver les bugs avant le commit

C'est une skill intégrée ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) qui relit les modifications de votre branche à la recherche de **bugs de correction** et, selon le modèle et le niveau d'effort, signale aussi les réutilisations manquées, les simplifications et les inefficacités. Sans argument, elle examine les commits de la branche qui ne sont pas encore dans son upstream plus les modifications non commitées ; si la branche n'a pas d'upstream, la comparaison se fait avec `main` ou avec le commit précédent. Le travail tourne dans un **subagent en arrière-plan** avec sa propre fenêtre de contexte, donc vous pouvez continuer à travailler pendant que la review avance, et les résultats arrivent dans la conversation quand elle est terminée. La review suit votre `CLAUDE.md`, même en mode `-p`, et fonctionne avec tous les abonnements : elle consomme l'usage de la session comme n'importe quelle autre requête.

Le premier argument est le **niveau** : avec `low`, vous ne voyez que les signalements dont Claude est le plus sûr, donc peu de faux positifs, tandis que de `medium` à `max` la couverture s'élargit. Si vous n'indiquez pas de niveau, Claude Code réutilise le dernier que vous avez tapé, même dans une session précédente, et le signale par un avertissement ; `ultra` est un cas à part, parce qu'il déplace la review dans le cloud (voir le tableau de la [section 4.6](#46-les-commandes-slash-pour-des-workflows-spécifiques)). Après le niveau et les options, vous pouvez indiquer **quoi** relire : le numéro d'une pull request, une branche, un intervalle de commits ou un chemin.

```
# Review de la branche courante, avec le niveau utilisé la dernière fois
/code-review

# Couverture large sur la pull request 1234
/code-review high 1234

# Seulement src/auth, en appliquant tout de suite les corrections
/code-review medium --fix src/auth

# Les 15 derniers commits, sans limite de signalements
/code-review --max-findings all HEAD~15..HEAD
```

Deux options changent le résultat final : `--fix` demande à Claude d'appliquer les corrections au working tree (les modifications passent quand même par votre mode de permission, et comme elles viennent d'un subagent, `/rewind` ne les annule pas toutes : pour revenir en arrière, utilisez git), tandis que `--comment` publie les signalements comme commentaires en ligne sur la pull request GitHub ou comme note sur une merge request GitLab, via la CLI `glab`. Si vous écrivez une skill de projet nommée `code-review`, elle prend la place de celle incluse, et pour empêcher Claude de lancer la review de sa propre initiative, il suffit de définir `"code-review": "user-invocable-only"` dans `skillOverrides` de `settings.json`. Les commandes voisines ont des rôles différents : `/simplify` ne cherche que des nettoyages du code et les applique, sans chercher de bugs, et `/verify` lance l'application pour vérifier qu'une modification fonctionne vraiment.

#### `/security-review` — les vulnérabilités de la branche

Là où `/code-review` cherche des erreurs de logique, `/security-review` regarde les mêmes modifications avec les yeux de celui qui doit les défendre : elle compare votre branche avec la branche par défaut du remote `origin` et signale les risques typiques, comme les injections, les problèmes d'authentification et d'autorisation, l'exposition de données sensibles. C'est l'une des commandes que Claude peut invoquer de lui-même via l'outil Skill, donc elle se prête aussi à une demande en langage naturel (« vérifie la sécurité de ces modifications avant la PR »).

```
# Avant d'ouvrir la pull request
/security-review
```

La seule exigence pratique est que la référence `origin/HEAD` existe, c'est-à-dire l'indication de la branche par défaut du remote. Dans un clone complet, elle est toujours là, mais elle manque dans les checkouts à branche unique, dans les pipelines de CI et dans les dépôts sans `origin` ; dans ces cas, la commande s'arrête avec une erreur `ambiguous argument 'origin/HEAD...'`, qui se résout en créant la référence :

```bash
# Demande au remote quelle est sa branche par défaut
git fetch origin
git remote set-head origin --auto

# Ou bien en l'indiquant explicitement
git remote set-head origin main
```

Il faut la prendre pour ce qu'elle est : une seconde paire d'yeux, utile pour intercepter les oublis les plus courants, pas un audit de sécurité. Les règles de permission et les garde-fous du [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous) restent la défense principale.

### 4.6 Les commandes slash pour des workflows spécifiques

Le tableau qui suit les regroupe, avec une ligne par catégorie ; toutes ces commandes sont documentées en détail dans la [référence officielle](https://code.claude.com/docs/en/commands).

| Catégorie | Commandes |
|---|---|
| Review dans le cloud | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Code review et vérification locale | `/code-review [niveau] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Exécution et batch | `/batch <instruction>`, `/loop [interval] [prompt]`, `/schedule [description]` (alias `/routines`), `/goal [condition]`, `/deep-research <question>` |
| Modèle et contexte | `/advisor [modèle]`, `/autocompact [token]`, `/add-dir <path>` |
| Diagnostic et dépannage | `/doctor`, `/debug [description]`, `/heapdump`, `/usage` |
| Export | `/export [filename]`, `/copy [N]` |
| Expérience terminal | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui default` ou `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Intégration IDE/web | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| MCP, plugins et skills | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Permissions et configuration | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [demande]` |
| État et statistiques | `/status`, `/insights`, `/release-notes`, `/team-onboarding` |
| Auth, profil et limites | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/rate-limit-options`, `/usage-credits` |
| Migration et intégrations | `/import [source]` (depuis Codex, Gemini CLI ou Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Artifacts (là où disponibles) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Accessibilité et saisie | `/voice`, avec un mode facultatif `hold`, `tap` ou `off` |
| Tâches en arrière-plan | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Apprentissage et retours | `/powerup`, `/feedback`, `/bug` |

### 4.7 Les raccourcis clavier

Je les regroupe par domaine d'usage.

#### Les modes de permission (le cycle principal)

`Shift+Tab` **fait défiler** les modes de permission : `default` (que l'indicateur appelle *Manual*) `→ acceptEdits → plan`, suivis, quand ils sont disponibles, de `bypassPermissions` et enfin d'`auto` ; depuis `auto`, la première pression ramène à `default`. Ce n'est pas un raccourci « Plan Mode » : c'est un sélecteur de mode. Comme depuis la v2.1.284 les sessions interactives démarrent en `auto` sur tous les abonnements, pour arriver au Plan Mode depuis une session tout juste ouverte, il faut trois pressions (depuis `default`, deux suffisent) ; pour en sortir, appuyez jusqu'à revenir au mode voulu. L'état courant est toujours indiqué dans la barre du prompt. Sous Windows, quand le runtime n'active pas le mode de saisie VT, le même cycle est confié à `Alt+M`.

#### Modèle et thinking

| Raccourci | Action |
|---|---|
| `Alt+P` (`Option+P` sous macOS) | Ouvre le sélecteur de modèle sans effacer le prompt en cours |
| `Alt+T` (`Option+T` sous macOS) | Active/désactive l'extended thinking ; sans effet sur Opus 5.5, Sonnet 5.5 et Fable, qui raisonnent toujours |
| `Alt+O` (`Option+O` sous macOS) | Active/désactive le fast mode (seulement Opus 5.5, Opus 5, Opus 4.8, comme `/fast` dans la [section 4.5](#45-les-commandes-slash-essentielles)) |

Sous macOS, `Option+P` exige la configuration *Option as Meta key* dans le terminal ; `Option+T` fonctionne aussi sans, depuis la v2.1.132.

#### Session et flux

| Raccourci | Action |
|---|---|
| `Ctrl+C` | Interrompt l'opération en cours ; au repos, la première pression vide la saisie et la seconde quitte |
| `Ctrl+D` | Quitte la session : la première pression demande confirmation, la seconde dans les 800 ms ferme |
| `Esc` | Interrompt Claude en plein tour, en conservant le travail fait ; ferme les dialogues |
| `Esc Esc` | Avec du texte dans la saisie, l'efface et l'enregistre dans l'historique ; à saisie vide, ouvre le menu de `/rewind` |
| `Ctrl+L` | Redessine l'écran (saisie et conversation restent) |
| `Ctrl+S` | Met de côté le prompt en cours ; à saisie vide, le restaure |
| `Ctrl+V` | Colle une image depuis le presse-papiers (`Alt+V` sous Windows et WSL) |
| `Ctrl+T` | Affiche ou masque la checklist des activités de Claude |
| `Ctrl+Enter` | Envoie tout de suite les messages en file d'attente (depuis la v2.1.275) |
| `?` | À saisie vide, ouvre le panneau des raccourcis |
| `Ctrl+B` | Passe en arrière-plan les tâches en cours (utilisateurs tmux : deux fois) |
| `Ctrl+X Ctrl+K` | Termine tous les agents en arrière-plan (deux fois en 3 secondes pour confirmer) |

Un message écrit et envoyé avec `Enter` pendant que Claude travaille n'interrompt pas le tour : il est mis **en file d'attente**, et Claude le lit dès que se terminent les appels aux outils en cours ; les commandes et les lignes `!` en file d'attente partent en revanche à la fin du tour, dans l'ordre où vous les avez écrites. `Flèche haut` depuis la première ligne de la saisie reprend ce qui est en file d'attente pour le modifier.

#### Transcript et historique

| Raccourci | Action |
|---|---|
| `Ctrl+O` | Ouvre le transcript viewer (montre les tool use détaillés, les appels MCP développés) |
| `Ctrl+R` | Recherche inversée dans l'historique des prompts |
| `Flèches haut/bas` (ou `Ctrl+P`/`Ctrl+N`) | Navigue dans l'historique |

Dans le transcript viewer (`Ctrl+O`), `q` ou `Esc` ferme. Le reste dépend du renderer : dans le classique, `Ctrl+E` développe et replie tout le contenu ; dans le renderer plein écran (`/tui fullscreen`), `[` écrit toute la conversation dans le scrollback pour `Cmd+F` et la copie, `v` l'ouvre dans `$VISUAL`/`$EDITOR`, `{` et `}` sautent entre les prompts et `?` montre les raccourcis disponibles.

#### Édition du prompt (style readline)

| Raccourci | Action |
|---|---|
| `Ctrl+A` | Début de ligne |
| `Ctrl+E` | Fin de ligne |
| `Ctrl+K` | Efface jusqu'à la fin de ligne |
| `Ctrl+U` | Efface jusqu'au début de ligne |
| `Ctrl+W` | Efface jusqu'à l'espace précédent (un chemin entier d'un coup) |
| `Ctrl+Y` | Recolle le dernier texte effacé |
| `Alt+B` / `Alt+F` | Déplace le curseur d'un mot en arrière / en avant |
| `Ctrl+G` ou `Ctrl+X Ctrl+E` | Ouvre le prompt dans `$EDITOR` pour les modifications complexes |
| `Ctrl+_` | Annule la dernière modification de la saisie |

Ce sont les mêmes conventions que `bash`/`zsh`/Emacs : si vous venez du terminal Unix, vous les connaissez déjà.

#### Multiligne

| Méthode | Disponibilité |
|---|---|
| `\` + `Enter` | Tous les terminaux (le plus fiable) |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Apple Terminal, Windows Terminal (natif) |
| `Option+Enter` (macOS) | Après configuration *Option as Meta* |
| `Ctrl+J` | N'importe quel terminal (syntaxe readline native) |

Sous VS Code, Cursor, Devin Desktop, Alacritty et Zed, il faut exécuter `/terminal-setup` la première fois, pour qu'il installe le binding de `Shift+Enter`.

#### Mode Vi

Si vous venez de Vim, activez-le avec `/config` → Editor mode → Vim. Vous aurez NORMAL/INSERT/VISUAL complets avec les motions (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) et les opérateurs (`d`, `c`, `y`, `>`/`<`). Documentation complète dans [interactive-mode#vim-editor-mode](https://code.claude.com/docs/en/interactive-mode).

### 4.8 La syntaxe `@`, `!`, `/` — les trois préfixes qui changent tout

Trois caractères isolés, placés au début de la saisie ou en ligne, activent des raccourcis puissants : ils sont la version « Claude Code » des substitutions `$` de bash ou des références Markdown.

#### `/` — le sélecteur de commandes

Tapé en début de ligne, il ouvre le sélecteur filtrable de **toutes** les commandes slash disponibles dans la session : intégrées, skills, commandes personnalisées, prompts MCP. En continuant à taper, vous restreignez la liste : c'est le moyen de découvrir ce qui existe sans lire de documentation.

```
/co
> /compact     Compresser la conversation...
> /config      Ouvrir le panneau des réglages...
> /context     Afficher l'usage du contexte...
> /continue    Alias de /resume...
> /copy        Copier la dernière réponse...
> /cost        Alias de /usage...
```

#### `!` — bash en ligne

Tapé en début de ligne, il exécute **directement la ligne comme commande shell**, sans interprétation ni approbation du modèle. La sortie entre dans la session comme message. Cela équivaut à sortir un instant du terminal Claude pour lancer une commande rapide, sans perdre le fil :

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

Parfait pour des contrôles rapides (`git status`, `ls`, `pwd`, `echo $VAR`) sans avoir à dire à Claude *« exécute s'il te plaît... »*. Deux détails à connaître :

- depuis la v2.1.186, Claude **répond automatiquement** à la sortie dès qu'elle arrive dans le transcript, ce qui est pratique avec `! npm test` (vous obtenez l'explication des échecs sans second prompt) mais coûte autant qu'un prompt normal ; si vous préférez l'ancien comportement, avec la sortie ajoutée au contexte sans réponse, définissez `"respondToBashCommands": false` dans `settings.json` ;
- les commandes tapées avec `!` tournent **hors de la sandbox** même quand vous l'avez activée, parce que la sandbox s'applique aux commandes lancées par Claude (les sessions en mode sandbox *strict* font exception).

#### `@` — les références aux fichiers et aux subagents

Tapé en ligne (au milieu d'une phrase), il ouvre un sélecteur qui autocomplète :

- **Les chemins de fichiers et de dossiers** du projet : écrivez `@src/` et complétez avec Tab jusqu'à `src/claude-code-guide-it.md`. Le chemin inséré est lu par Claude comme une référence au fichier.
- **Les subagents disponibles** : `@agent-wp-security-auditor` pour invoquer explicitement un subagent personnalisé (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)).

Exemple combiné :

```
Relis @src/claude-code-guide-it.md à la recherche de coquilles dans les chapitres 5 et 6.
Quand tu trouves une section qui parle de sécurité,
délègue à @agent-wp-security-auditor pour un audit plus approfondi.
```

Les trois préfixes ne sont pas des « commandes avancées » : ils sont la **façon quotidienne** de travailler vite dans Claude Code une fois que vous les avez assimilés.

---

> ← [3. Le premier projet de bout en bout](03-premier-projet.md) | [Sommaire](README.md) | [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) →
