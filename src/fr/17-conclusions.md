# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Les harness : Claude Code et les autres agents de code](16-harness.md) | [Sommaire](README.md) | [Postface](postface.md) →

---

## 17. Conclusions : pourquoi la CLI et pas seulement le chat

Après avoir traité l'installation, les commandes, le Plan Mode, CLAUDE.md, les Skills et tout le reste, il reste une question légitime qu'il vaut la peine de formuler : *pourquoi utiliser Claude Code CLI quand je peux simplement coller le code dans un chat du navigateur ?*

Le chat reste un outil tout à fait valable, et dans certains scénarios c'est même le choix le plus efficace, mais trois différences font de la CLI un outil qualitativement différent, pas une simple variante du canal.

### 17.1 Le contexte persistant : arrêter de se présenter à chaque fois

Dans le chat traditionnel, chaque nouvelle session part de zéro et le modèle ne sait rien de votre projet : les conventions de nommage, la stack, les règles intangibles, les commandes de build. À chaque fois vous devez tout réexpliquer, ou espérer que Claude devine à partir du code que vous collez.

Avec la CLI, **`CLAUDE.md` est un contrat permanent** : il est lu automatiquement à chaque session, il est hiérarchique (global utilisateur, monorepo, projet) et vous pouvez le régénérer avec `/init` chaque fois que le projet évolue, tandis que les commandes `--continue` et `--resume` vous permettent de reprendre des conversations interrompues des jours plus tôt dans le même état de contexte ; à cela s'ajoutent l'Auto Memory, qui conserve d'une session à l'autre ce que Claude apprend sur le projet ([section 7.7](07-memoire.md#77-auto-memory-ce-que-cest-et-ce-qui-change)), et les sessions dans le cloud, qui continuent même portable fermé ([section 15.13](15-workflows-avances.md#1513-au-delà-du-terminal-sessions-parallèles-planifiées-et-à-distance)).

Cela change la façon dont vous pensez votre environnement de développement : au lieu de reconfigurer mentalement l'IA à chaque ouverture, vous configurez une fois et vous travaillez, avec la même logique que les fichiers `.editorconfig`, `.eslintrc` et `.gitignore` qui fixent les règles du projet une fois pour toutes.

### 17.2 L'autonomie agentique : il exécute, il ne se contente pas de suggérer

Dans le chat, Claude produit du texte et vous êtes le pont humain : vous copiez le code dans l'éditeur, vous sauvegardez, vous ouvrez le terminal, vous lancez le test, vous lisez l'erreur, vous revenez au chat, vous collez l'erreur, vous attendez la correction, vous copiez la correction, vous la collez dans l'éditeur, et ainsi de suite ; chaque passage est une interruption du flux.

Dans la CLI, Claude **est** le terminal : il lit les fichiers, exécute les commandes, voit les erreurs, fait des commits, ouvre des PR, interroge des bases de données via MCP, parcourt les répertoires, lance les tests. Le cycle « écrire → tester → corriger » devient ainsi une conversation continue qui n'oblige jamais à sortir de l'outil :

```
Vous :   "Le test auth/login.test.js échoue. Trouve pourquoi et corrige."

Claude : [lit le test]
         [lit le code testé]
         [exécute npm test -- auth/login.test.js]
         [analyse la sortie]
         [identifie le bug]
         [modifie le code]
         [relance le test]
         [tout est vert]
         "Corrigé. Le problème venait de la gestion de l'expiration du token.
          J'ai modifié validateToken() aux lignes 34-38."
```

Cette autonomie a un revers, et c'est la raison pour laquelle des chapitres entiers sont consacrés à la sécurité et au Plan Mode, mais quand elle est bien gérée elle multiplie la productivité de façon non linéaire : vous ne faites pas une chose plus vite, vous faites des choses que dans le chat vous ne feriez tout simplement pas, parce que le coût d'orchestration manuelle est trop élevé.

### 17.3 L'intégration dans le vrai flux de travail

Le développement professionnel ne se résume pas à écrire du code : c'est git, la suite de tests, le linting, la CI/CD, la revue de code, les dépendances, les environnements. Le chat vit **à côté** de ce flux de travail ; la CLI vit **dedans**.

**Git natif.** Claude Code fait des commits, ouvre des branches, résout les conflits de merge, écrit des messages de commit Conventional Commits et gère les stashes ; ce n'est pas vous qui lui expliquez le diff, parce qu'il le lit directement dans `git diff`.

**Tests et lint en boucle.** La CLI exécute la suite de tests, lit les erreurs du linter et réessaie jusqu'à ce que ça passe, sans copier-coller entre fenêtres et sans « attends, je t'envoie la sortie ».

**CI/CD headless.** L'option `-p` transforme Claude en outil de pipeline, composable avec n'importe quelle autre commande via un pipe :

```bash
gh pr diff 142 | claude -p "Fais une security review de ce diff : \
  liste les problèmes par ordre de gravité" > review-pr-142.md
```

Insérez une étape de ce genre dans un workflow GitHub Actions (la variante avec `--output-format json`, analysable par les étapes suivantes, est dans la [section 15.7](15-workflows-avances.md#157-le-mode-headless-pour-la-cicd)) et vous avez une revue de code par IA automatique à chaque push ; essayez d'obtenir la même chose avec un chat dans un navigateur. Si le dépôt est sur GitHub, l'action officielle `anthropics/claude-code-action@v1`, configurable avec `/install-github-app`, apporte le même mécanisme directement dans les issues et les pull requests : il suffit de mentionner `@claude` dans un commentaire.

### 17.4 Quand le chat reste le bon choix

Soyons honnêtes : dans certains cas, ouvrir claude.ai est le meilleur réflexe :

- **Brainstorming conceptuel** sans code précis : « Quels patterns puis-je utiliser pour implémenter un système de feature flags ? »
- **Apprentissage d'un nouveau framework** : vous avez besoin de pédagogie, pas d'exécution
- **Questions d'architecture abstraites** : « Vaut-il la peine d'introduire CQRS dans ce contexte ? »
- **Revue de snippets isolés** tirés d'un code que vous n'avez pas en local : vous collez la fonction dans le chat et vous en discutez le détail, sans qu'un agent ait besoin de voir tout le dépôt
- **Discussions avec Claude sur des sujets hors code** : écriture, analyse de documents, planification

Il faut ajouter qu'à l'automne 2026 la frontière ne passe plus entre terminal et navigateur : Claude Code tourne aussi dans le navigateur (Claude Code on the web, avec des sessions dans le cloud), dans l'app mobile, dans l'app Desktop, et avec Remote Control une session locale se suit et se pilote depuis le téléphone ([section 15.13](15-workflows-avances.md#1513-au-delà-du-terminal-sessions-parallèles-planifiées-et-à-distance)). La distinction qui compte est entre un assistant qui converse et un agent qui travaille sur votre code avec vos outils, quelle que soit la fenêtre depuis laquelle vous l'observez.

La règle pratique : si la réponse est **« du code à intégrer dans mon projet »**, utilisez la CLI. Si la réponse est **« une idée, un principe, une explication »**, le chat suffit.

### 17.5 En résumé

Claude Code CLI n'est pas « Claude-en-chat avec une autre interface », mais un outil agentique qui transforme un assistant linguistique en **collègue junior opérationnel** : il peut faire des choses, pas seulement les conseiller. Pour qui développe professionnellement, la différence est la même qu'entre avoir un consultant qui envoie des e-mails et avoir un stagiaire à la table d'à côté : les deux sont utiles, mais dans des contextes différents.

Mon conseil, si vous débutez : installez Claude Code, essayez sur un petit projet non critique, écrivez un `CLAUDE.md` correct, utilisez toujours le Plan Mode pour les tâches non triviales et, après une semaine, faites le bilan : la courbe est raide les deux premiers jours, puis elle s'aplanit.

---

> ← [16. Les harness : Claude Code et les autres agents de code](16-harness.md) | [Sommaire](README.md) | [Postface](postface.md) →
