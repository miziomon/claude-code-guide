# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Installation et configuration](02-installation.md) | [Sommaire](README.md) | [4. Commandes et raccourcis essentiels](04-commandes.md) →

---

## 3. Le premier projet de bout en bout

Prenons un flux complet en partant de zéro, avec un plugin WordPress à analyser.

### 3.1 Étape 1 : placez-vous dans le répertoire du projet

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code utilise **toujours** le répertoire courant comme contexte de travail. Ne lancez pas `claude` depuis votre répertoire personnel si vous voulez travailler sur un projet précis.

### 3.2 Étape 2 : initialisez le projet

```bash
claude
```

Une fois dans la session interactive, exécutez :

```
/init
```

Cette commande analyse la structure du projet et génère automatiquement un fichier `CLAUDE.md` à la racine. Le fichier contient :

- Une vue d'ensemble du projet (pile technologique détectée)
- L'architecture principale
- Les commandes de build/test détectées (depuis `package.json`, `composer.json`, etc.)
- Les conventions du code

Deux variantes utiles. Si vous définissez la variable d'environnement `CLAUDE_CODE_NEW_INIT=1`, `/init` devient un parcours interactif qui, avant d'explorer le code, demande quels fichiers générer, entre `CLAUDE.md`, skills et hooks. Si en revanche vous venez d'un autre agent, `/import` apporte dans Claude Code la configuration d'OpenAI Codex, de Gemini CLI ou de Cursor présente sur la machine : fichiers d'instructions, serveurs MCP, commandes, subagents et skills ; avec `--dry-run`, il montre ce qu'il importerait sans rien écrire. Le même `/init`, quand il trouve une configuration de Codex ou de Gemini CLI, propose de l'importer.

### 3.3 Étape 3 : relisez et personnalisez CLAUDE.md

Le fichier généré automatiquement est un point de départ, pas un produit fini. Ouvrez-le et vérifiez trois choses en particulier : que les **commandes** détectées (build, test, lint) sont bien celles que vous utilisez et qu'elles fonctionnent lancées depuis la racine ; que les **conventions** déduites du code existant sont celles que vous voulez et non le reflet des incohérences du codebase ; qu'on y trouve les **règles non écrites** du projet, celles que Claude ne peut inférer d'aucun fichier et que vous seul connaissez (« pas de jQuery », « les tests tournent sur la vraie base de données »). Pour le relire sans quitter la session, utilisez `/memory`, qui liste les fichiers `CLAUDE.md` chargés, ou demandez à Claude de vous le montrer. Dix minutes maintenant suffisent pour vous épargner des corrections répétées à chaque session future (le [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory) traite en détail de ce qu'il faut mettre dans le fichier, avec des exemples complets).

### 3.4 Étape 4 : première requête

Revenez dans la session Claude et écrivez le premier prompt :

```
Analyse la structure du plugin et explique-moi :
1. Comment le code est organisé (namespaces, patterns)
2. Comment le bloc Gutenberg est enregistré
3. Où sont gérés les contrôles d'accès
Ne modifie rien, explore seulement et fais-moi un rapport.
```

Claude lira les fichiers pertinents, produira une analyse et s'arrêtera en attendant d'autres instructions.

> **Attention au mode de départ** : depuis la v2.1.284, les sessions interactives démarrent en auto mode sur tous les abonnements, donc Claude modifie la plupart des fichiers et exécute la plupart des commandes sans demander. La phrase « Ne modifie rien » est une instruction, pas un verrou. Pour une exploration vraiment en lecture seule, appuyez sur `Shift+Tab` jusqu'à voir `plan mode on` (ou démarrez avec `claude --permission-mode plan`) : en Plan Mode, les modifications restent bloquées tant que vous n'approuvez pas un plan ([chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)). Si vous préférez approuver chaque action, le mode Manual s'obtient avec le premier `Shift+Tab` depuis l'auto mode ou avec `claude --permission-mode manual`. Le fonctionnement de l'auto mode et de son classificateur est expliqué dans la [section 9.5](09-securite.md#95-les-modes-dangereux).

### 3.5 Étape 5 : quittez la session

```
/exit
```

Ou bien `/quit`, qui est un alias, ou `Ctrl+D` pressé deux fois (la première pression affiche seulement une demande de confirmation). Si vous êtes attaché à une session en arrière-plan, `/exit` se contente de vous en détacher et la session continue à travailler. Quitter ne fait rien perdre : la conversation reste enregistrée sur la machine, avec les autres sessions du projet, et vous pourrez la reprendre exactement là où vous l'avez laissée, avec tout le contexte accumulé (c'est l'Étape 6, ci-dessous). C'est pourquoi il vaut mieux fermer la session sans hésiter quand vous avez terminé un bloc de travail, au lieu de la laisser ouverte pendant des jours à accumuler du contexte.

### 3.6 Étape 6 : reprenez là où vous vous étiez arrêté

Quand vous revenez au projet :

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

L'option `--continue` (forme courte `-c`) charge la session la plus récente de ce répertoire. Les alternatives :

- `claude --resume` (ou `-r`) affiche une liste de sessions passées parmi lesquelles choisir, et accepte aussi l'ID ou le nom d'une session (`claude --resume auth-refactor`) ;
- le nom s'attribue avec `--name` au lancement ou avec `/rename` pendant le travail ;
- dans une session déjà ouverte, `/resume [session]` fait la même chose ;
- dans la liste apparaissent aussi, marquées `bg`, les sessions en arrière-plan : depuis la v2.1.285, en reprendre une encore en cours d'exécution l'ouvre directement dans ce terminal.

---

> ← [2. Installation et configuration](02-installation.md) | [Sommaire](README.md) | [4. Commandes et raccourcis essentiels](04-commandes.md) →
