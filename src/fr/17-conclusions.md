# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Les harness : Claude Code et les autres agents de code](16-harness.md) | [Sommaire](README.md) | [Postface](postface.md) →

---

## 17. Conclusions : pourquoi la CLI et pas seulement le chat

Il reste une question légitime : *pourquoi utiliser Claude Code CLI quand je peux coller le code dans un chat du navigateur ?*

Le chat convient très bien, et dans certains cas c'est le meilleur choix. Les différences qui comptent sont au nombre de trois.

### 17.1 Le contexte persistant : arrêter de se présenter à chaque fois

Dans un nouveau chat, sans autre préparation, Claude ne sait rien de votre projet : conventions de nommage, stack, règles intangibles, commandes de build. Vous devez tout réexpliquer, ou espérer qu'il le devine à partir du code que vous collez.

Avec la CLI, vous écrivez ces choses une seule fois dans le **`CLAUDE.md`**, et Claude Code le lit à chaque session. Quand le projet change, `/init` vous propose comment le mettre à jour. Avec `--continue` et `--resume`, vous reprenez une conversation interrompue des jours plus tôt. L'Auto Memory conserve ce que Claude apprend sur le projet ([section 7.7](07-memoire.md#77-auto-memory-ce-que-cest-et-ce-qui-change)). Les sessions dans le cloud continuent même portable fermé ([section 15.13](15-workflows-avances.md#1513-au-delà-du-terminal-sessions-parallèles-planifiées-et-à-distance)).

C'est la même logique que `.editorconfig`, `.eslintrc` et `.gitignore` : les règles sont dans un fichier du projet, pas dans votre tête.

### 17.2 L'autonomie agentique : il exécute, il ne se contente pas de suggérer

Dans le chat, Claude produit du texte et vous servez de passerelle. Vous copiez le code dans l'éditeur, vous enregistrez, vous lancez le test, vous lisez l'erreur, vous la collez dans le chat, vous attendez la correction et vous recommencez.

Dans la CLI, Claude travaille **à l'intérieur du terminal** : il lit les fichiers, exécute les commandes, voit les erreurs, fait des commits, ouvre des PR, interroge des bases de données via MCP. Le cycle « écrire, tester, corriger » tient tout entier dans une conversation :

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

Cette autonomie comporte des risques : c'est pourquoi le livre consacre des chapitres entiers à la sécurité et au Plan Mode. Mais si vous la gérez bien, vous abordez aussi des travaux que vous ne commenceriez même pas dans le chat, parce que les coordonner à la main coûte trop cher.

### 17.3 L'intégration dans le vrai flux de travail

Le développement professionnel comprend aussi git, les tests, le linting, la CI/CD, la revue de code, les dépendances et les environnements. Le chat reste en dehors de tout cela, la CLI travaille dedans.

**Git natif.** Claude Code fait des commits, ouvre des branches, résout les conflits de merge, écrit des messages de commit Conventional Commits et gère les stashes. Vous n'avez pas à lui expliquer le diff : il le lit dans `git diff`.

**Tests et lint en boucle.** Il exécute la suite de tests, lit les erreurs du linter et réessaie jusqu'à ce que ça passe. Vous ne copiez rien d'une fenêtre à l'autre.

**CI/CD headless.** Avec l'option `-p`, Claude devient une commande de pipeline, composable avec les autres via un pipe :

```bash
gh pr diff 142 | claude -p "Fais une security review de ce diff : \
  liste les problèmes par ordre de gravité" > review-pr-142.md
```

Mettez une étape de ce genre dans un workflow GitHub Actions et vous avez une revue de code automatique à chaque push. La variante avec `--output-format json`, que les étapes suivantes peuvent lire, est dans la [section 15.7](15-workflows-avances.md#157-le-mode-headless-pour-la-cicd).

Si le dépôt est sur GitHub, il y a aussi l'action officielle `anthropics/claude-code-action@v1`, que vous configurez avec `/install-github-app`. Elle amène Claude dans les issues et les pull requests : il suffit de mentionner `@claude` dans un commentaire.

### 17.4 Quand le chat reste le bon choix

Dans ces cas, il vaut mieux ouvrir claude.ai :

- **Brainstorming conceptuel** sans code précis : « Quels patterns puis-je utiliser pour implémenter un système de feature flags ? »
- **Apprentissage d'un nouveau framework** : vous avez besoin d'une explication, pas d'une exécution
- **Questions d'architecture abstraites** : « Vaut-il la peine d'introduire CQRS dans ce contexte ? »
- **Revue de snippets isolés** tirés d'un code que vous n'avez pas en local : vous collez la fonction et vous en discutez
- **Sujets autres que le code** : écriture, analyse de documents, planification

En décembre 2026, la frontière ne passe plus entre terminal et navigateur. Claude Code tourne aussi dans le navigateur (Claude Code on the web, avec des sessions dans le cloud), dans l'app mobile et dans l'app Desktop. Avec Remote Control, vous suivez et pilotez depuis votre téléphone une session locale ([section 15.13](15-workflows-avances.md#1513-au-delà-du-terminal-sessions-parallèles-planifiées-et-à-distance)). La vraie distinction est entre un assistant qui converse et un agent qui travaille sur votre code avec vos outils.

La règle pratique : si la réponse que vous cherchez est du code à intégrer dans le projet, utilisez la CLI. Si c'est une idée, un principe ou une explication, le chat suffit.

### 17.5 Par où commencer

Si vous débutez, installez Claude Code et essayez-le sur un petit projet non critique. Écrivez un `CLAUDE.md` correct et utilisez le Plan Mode pour les tâches non triviales. Les deux premiers jours sont les plus fatigants, ensuite cela devient plus facile. Au bout d'une semaine, décidez s'il est fait pour vous.

---

> ← [16. Les harness : Claude Code et les autres agents de code](16-harness.md) | [Sommaire](README.md) | [Postface](postface.md) →
