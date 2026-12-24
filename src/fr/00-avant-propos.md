# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Préface](00-preface.md) | [Sommaire](README.md) | [1. Qu'est-ce que Claude Code](01-claude-code.md) →

---

## Avant-propos

*Un guide pensé pour qui veut commencer à utiliser Claude Code de manière professionnelle.*

Ce guide est une introduction pratique à **Claude Code**, la CLI agentique d'Anthropic. Elle amène Claude dans le terminal comme collaborateur opérationnel : il lit le code, exécute des commandes, modifie des fichiers et gère des workflows complets.

Il est écrit pour les développeurs qui veulent s'en servir sérieusement, sans s'en remettre au bouche-à-oreille ou à des tutoriels épars. Le parcours va de l'installation aux workflows avancés. Les exemples viennent de projets WordPress/PHP et Node/TypeScript.

### Pourquoi ce guide

Ces derniers mois, j'ai vu passer pas mal de contenus sur Claude Code. À un moment donné, j'y ai reconnu deux catégories récurrentes.

La première, ce sont les **tutoriels vidéo** qui vous expliquent ce qu'est l'outil et s'arrêtent là. Ils sont utiles pendant les dix premières minutes, puis vous vous rendez compte que vous avez regardé une bande-annonce. Vous avez vu ce qu'il peut faire dans l'abstrait, mais vous ne savez pas encore comment l'utiliser sur un projet à vous.

La seconde, ce sont les **guides contre adresse e-mail**. Le post sur les réseaux sociaux dit *« j'ai préparé le guide définitif, laissez-moi un commentaire et je vous l'envoie »*. Suivent message privé, landing page, formulaire et newsletter, spam compris. Parfois, le PDF au bout du parcours est même bien fait, mais vous le payez trop cher en attention et en vie privée.

Je me suis alors fait une réflexion assez évidente :

> *J'utilise chaque jour un outil qui sert précisément à produire des travaux complexes en peu de temps.*
> *Pourquoi ne pas l'utiliser pour écrire le guide bien fait que j'aurais aimé lire et que je n'ai pas trouvé ?*

Ce que vous avez sous les yeux en est le résultat, vérifié sur la documentation officielle d'Anthropic et sur le changelog de Claude Code. Il n'y a ni options inventées, ni skills pêchées dans des threads Reddit non vérifiés. Vous n'avez pas de message à écrire, pas d'adresse e-mail à laisser, pas de newsletter à laquelle vous abonner. C'est un PDF sous licence **Creative Commons BY-SA 4.0** : vous le téléchargez, vous le lisez, vous l'imprimez, vous le passez à vos collègues si vous le trouvez utile.

Les signalements des lecteurs font partie du travail. Vous trouverez les contacts dans la section [Retours et errata](#retours-et-errata). Le QR code en couverture mène à la page officielle du guide.

### À qui il s'adresse

- Développeurs web (PHP, JavaScript, Python) familiers du terminal et de Git
- Professionnels qui veulent faire entrer l'IA dans leur travail quotidien de manière réfléchie
- Équipes techniques qui évaluent des outils d'IA agentiques pour le développement
- Participants aux ateliers Mavida sur le *vibe coding* (développement guidé par des prompts structurés plutôt qu'à la main) et le développement assisté par l'IA

### Ce que vous y trouverez

- **Chapitres 1 à 6, les bases** : ce que fait Claude Code, l'installation, le premier projet, les commandes essentielles, le Plan Mode et le prompt engineering. Le chapitre 1 raconte aussi comment on est passé du prompt au contexte, au harness et à la boucle.
- **Chapitres 7 à 14, les mécanismes** : mémoire persistante avec `CLAUDE.md`, gestion du contexte, sécurité, skills, MCP, subagents, hooks et plugins.
- **Chapitre 15** : workflows pratiques, surfaces autres que le terminal et tâches planifiées.
- **Chapitre 16** : Claude Code comparé aux autres harness de code.
- **Chapitre 17** : quand la CLI est le bon choix et quand il vaut mieux rester dans le chat.

### Ce que vous n'y trouverez pas

Ce n'est pas une référence complète : pour cela, il y a la documentation officielle, dont les liens sont dans l'Annexe B. L'objectif est de vous rendre productif en une ou deux journées, en sachant où approfondir quand c'est nécessaire. Vous n'y trouverez pas non plus de promesses sur les capacités de l'IA. Les risques réels sont expliqués un par un : sécurité, prompt injection, coûts cachés des tokens.

### Comment le lire

Si vous débutez, lisez dans l'ordre au moins jusqu'au chapitre 7. Si vous avez déjà installé Claude Code et cherchez des bonnes pratiques précises, partez de la table des matières. À la fin, vous trouverez quatre annexes :

- **Annexe A** : glossaire des termes récurrents ;
- **Annexe B** : sources pour vérifier et approfondir ;
- **Annexe C** : notes de version de la CLI, avec les nouveautés qui touchent aux thèmes du guide ;
- **Annexe D** : chronologie des modèles Claude, avec la fiche de chacun.

### Comment ce guide a été écrit

Ce guide sur Claude Code a été écrit avec Claude Code. Il est né en italien. Les éditions anglaise, française et espagnole sont des traductions de l'original, alignées section par section.

La source est en Markdown, divisée en fichiers plus petits rassemblés dans `src/capitoli/`, un par section. En fin de travail, les fichiers sont recomposés dans `claude-code-guide-it.md`. Un pipeline en Python, basé sur **Pandoc** et **WeasyPrint**, génère le tout avec la commande `python scripts/build_pdf.py`. Il en sort seize PDF, quatre par langue : le format A4 pour l'impression de bureau, le 17×24 cm pour le livre, et la couverture, claire et sombre.

Chaque chapitre a été discuté, écrit et affiné dans des sessions de Claude Code. Le modèle relisait le document entier pour garder les chapitres cohérents, contrôlait les références croisées et mettait à jour le `CHANGELOG.md` à chaque release. Pour les choix éditoriaux à discuter, comme un titre ou la position d'une section, j'utilisais le Plan Mode avant de toucher au fichier. Les versions suivent une sémantique proche de SemVer : minor pour les nouveaux chapitres ou sections, patch pour les corrections.

La part humaine reste entière : l'idée initiale, les coupes, la voix, la relecture finale, les décisions de ton. Claude Code m'a épargné la fatigue mécanique de garder alignés le contenu, la structure, les renvois et la build. Il m'est resté plus de temps pour bien écrire.

### Retours et errata

Claude Code change vite, et quelques erreurs ont pu échapper aux vérifications. **Si vous trouvez une coquille, un exemple qui ne fonctionne pas, une procédure obsolète ou un sujet à approfondir, signalez-le.** Les signalements sont intégrés dans les versions suivantes, et leurs auteurs sont remerciés dans les notes de version.

Écrivez à **[maurizio@mavida.com](mailto:maurizio@mavida.com)** en indiquant, si possible, le chapitre et la section. Les mises à jour, les errata et les nouvelles versions sont sur **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)**, accessible aussi par le QR code en couverture. Tout signalement est le bienvenu, même le plus petit.

---

> ← [Préface](00-preface.md) | [Sommaire](README.md) | [1. Qu'est-ce que Claude Code](01-claude-code.md) →
