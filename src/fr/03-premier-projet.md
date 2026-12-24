# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Installation et configuration](02-installation.md) | [Sommaire](README.md) | [4. Commandes et raccourcis essentiels](04-commandes.md) →

---

## 3. Le premier projet de bout en bout

Voyons un flux complet, avec un plugin WordPress à analyser.

### 3.1 Étape 1 : placez-vous dans le répertoire du projet

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code utilise **toujours** le répertoire courant comme contexte de travail. Pour travailler sur un projet précis, ne lancez pas `claude` depuis votre répertoire personnel.

### 3.2 Étape 2 : initialisez le projet

```bash
claude
```

Une fois dans la session interactive, exécutez :

```
/init
```

La commande analyse la structure du projet et génère à la racine un fichier `CLAUDE.md`, ou propose des améliorations s'il existe déjà. Le fichier contient :

- Une vue d'ensemble du projet (stack technique détectée)
- L'architecture principale
- Les commandes de build/test détectées (depuis `package.json`, `composer.json`, etc.)
- Les conventions du code

Il y a aussi deux variantes :

- Avec la variable d'environnement `CLAUDE_CODE_NEW_INIT=1`, `/init` vous demande d'abord quels fichiers générer, parmi `CLAUDE.md`, skills et hooks.
- Si vous venez d'OpenAI Codex, de Gemini CLI ou de Cursor, `/import` apporte dans Claude Code les fichiers d'instructions, les serveurs MCP, les commandes, les subagents et les skills présents sur la machine. Avec `--dry-run`, il montre ce qu'il importerait sans rien écrire. Pour Codex et Gemini CLI, c'est `/init` lui-même qui vous le propose.

### 3.3 Étape 3 : relisez et personnalisez CLAUDE.md

Le fichier généré est un point de départ. Ouvrez-le et vérifiez trois choses :

- Les **commandes** (build, test, lint) sont celles que vous utilisez et fonctionnent quand on les lance depuis la racine.
- Les **conventions** sont celles que vous voulez, et non le reflet des incohérences de la base de code.
- On y trouve les **règles non écrites**, celles que vous seul connaissez et que Claude ne peut déduire d'aucun fichier : « pas de jQuery », « les tests tournent sur la vraie base de données ».

Pour le relire sans quitter la session, utilisez `/memory`, qui ouvre les fichiers `CLAUDE.md`, ou demandez à Claude de vous le montrer. Le [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory) explique ce qu'il faut mettre dans le fichier, avec des exemples complets.

### 3.4 Étape 4 : première requête

> **Attention au mode de départ** : depuis la v2.1.284, les sessions interactives démarrent en auto mode sur tous les forfaits. Claude modifie donc presque tous les fichiers et exécute presque toutes les commandes sans demander. Écrire « Ne modifie rien » est une instruction, pas un verrou.

Avant d'écrire le prompt, choisissez le mode :

- **Lecture seule** : appuyez sur `Shift+Tab` jusqu'à voir `plan mode on`. S'il n'apparaît pas, quittez et redémarrez avec `claude --permission-mode plan`. En Plan Mode, les modifications de fichiers restent bloquées tant que vous n'approuvez pas un plan, mais une commande shell peut encore en modifier ([chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)).
- **Confirmation à chaque action** : c'est le mode Manual. Depuis l'auto mode, vous y arrivez avec le premier `Shift+Tab`, ou bien démarrez avec `claude --permission-mode manual`.
- **Auto mode** : vous n'avez rien à faire. Son fonctionnement est expliqué dans la [section 9.5](09-securite.md#95-les-modes-dangereux).

Pour cette exploration, utilisez le Plan Mode et écrivez :

```
Analyse la structure du plugin et explique-moi :
1. Comment le code est organisé (namespaces, patterns)
2. Comment le bloc Gutenberg est enregistré
3. Où sont gérés les contrôles d'accès
Ne modifie rien, explore seulement et fais-moi un rapport.
```

Claude lit les fichiers pertinents, écrit l'analyse et s'arrête en attendant d'autres instructions.

### 3.5 Étape 5 : quittez la session

```
/exit
```

Vous pouvez aussi utiliser `/quit`, qui est un alias, ou appuyer deux fois sur `Ctrl+D` (la première pression n'affiche qu'une demande de confirmation). Si vous êtes attaché à une session en arrière-plan, `/exit` se contente de vous en détacher et la session continue à travailler.

Quitter n'efface rien : la conversation reste enregistrée sur la machine et vous pouvez la reprendre là où vous l'avez laissée. Fermez donc la session quand vous avez terminé un bloc de travail, au lieu de la laisser ouverte pendant des jours à accumuler du contexte.

### 3.6 Étape 6 : reprenez là où vous vous étiez arrêté

Quand vous revenez au projet :

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

L'option `--continue` (forme courte `-c`) charge la session la plus récente de ce répertoire. Pour en reprendre une autre :

- `claude --resume` (ou `-r`) affiche une liste de sessions passées parmi lesquelles choisir. Il accepte aussi l'ID ou le nom d'une session (`claude --resume auth-refactor`).
- Le nom s'attribue avec `--name` au lancement ou avec `/rename` pendant le travail.
- Dans une session déjà ouverte, utilisez `/resume [session]`.
- Dans la liste apparaissent aussi, marquées `bg`, les sessions en arrière-plan. Depuis la v2.1.285, si vous en reprenez une encore en cours d'exécution, elle s'ouvre directement dans ce terminal.

---

> ← [2. Installation et configuration](02-installation.md) | [Sommaire](README.md) | [4. Commandes et raccourcis essentiels](04-commandes.md) →
