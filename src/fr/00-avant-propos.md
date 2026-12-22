# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Préface](00-preface.md) | [Sommaire](README.md) | [1. Qu'est-ce que Claude Code](01-claude-code.md) →

---

## Avant-propos

*Un guide pensé pour qui veut commencer à utiliser Claude Code de manière professionnelle.*

Ce guide est une introduction pratique à **Claude Code**, la CLI agentique d'Anthropic qui amène le modèle Claude directement dans le terminal comme collaborateur opérationnel, capable de lire du code, d'exécuter des commandes, de modifier des fichiers et de gérer des workflows complets.

Le document s'adresse aux **développeurs qui veulent commencer à utiliser Claude Code de manière professionnelle**, sans s'en remettre au bouche-à-oreille ou à des tutoriels fragmentaires. Vous y trouverez le parcours complet, de l'installation aux workflows avancés, avec des exemples concrets tirés de scénarios WordPress/PHP et de projets génériques Node/TypeScript.

### Pourquoi ce guide

Ces derniers mois, pas mal de contenus sur Claude Code me sont passés sous les yeux, et à un moment donné j'y ai reconnu deux catégories récurrentes.

La première, ce sont les **tutoriels vidéo** qui vous expliquent ce qu'est l'outil et s'arrêtent là. Ils sont utiles pendant les dix premières minutes, puis vous vous rendez compte que vous avez regardé une bande-annonce : vous avez vu ce que Claude Code peut faire dans l'abstrait, mais vous ne savez toujours pas comment l'utiliser vraiment sur un projet à vous.

La seconde, ce sont les **guides contre adresse e-mail** : le post sur les réseaux sociaux *« j'ai préparé le guide définitif, laissez-moi un commentaire et je vous l'envoie »*, le classique funnel commentaire → DM → landing page → formulaire → newsletter (spam inclus). Parfois, le PDF au bout du funnel est même bien fait, mais le prix à payer en attention et en vie privée est disproportionné par rapport à la valeur.

À un moment donné, je me suis arrêté et je me suis fait une réflexion assez évidente :

> *J'utilise chaque jour un outil qui sert précisément à produire des travaux complexes en peu de temps.*
> *Pourquoi ne pas l'utiliser pour écrire le guide bien fait que j'aurais aimé lire et que je n'ai pas trouvé ?*

Ce que vous avez sous les yeux en est le résultat, vérifié intégralement sur la documentation officielle d'Anthropic : zéro option inventée, zéro skill fantaisiste pêchée dans des threads Reddit non vérifiés. Aucun DM à écrire, aucune adresse e-mail à laisser, aucune newsletter à laquelle s'abonner pour le recevoir. C'est un PDF publié sous licence **Creative Commons BY-SA 4.0** : vous le téléchargez, vous le lisez, vous l'imprimez, vous le passez à vos collègues si vous le trouvez utile.

Comme il s'agit d'un document ouvert et vivant, les signalements des lecteurs font partie du processus : vous trouverez les contacts pour les errata et les suggestions dans la section [Retours et errata](#retours-et-errata) ci-dessous, ou vous pouvez scanner le QR code en couverture pour accéder à la page officielle du guide.

### À qui il s'adresse

- Développeurs web (PHP, JavaScript, Python) familiers du terminal et de Git
- Professionnels qui veulent intégrer l'IA dans leur workflow quotidien de manière réfléchie
- Équipes techniques qui évaluent l'adoption d'outils d'IA agentiques dans leurs processus de développement
- Participants aux ateliers Mavida sur le *vibe coding* (développement guidé par des prompts structurés plutôt que par l'écriture manuelle du code) et le développement assisté par l'IA

### Ce que vous y trouverez

Les six premiers chapitres couvrent les bases : ce que fait Claude Code et comment la manière de travailler avec les modèles a évolué (du prompt au contexte, jusqu'au harness et à la boucle), comment l'installer, comment structurer le premier projet, les commandes essentielles, le Plan Mode et les principes du prompt engineering. Les chapitres 7 à 14 approfondissent les mécanismes qui font la différence entre un usage occasionnel et un usage professionnel : mémoire persistante avec `CLAUDE.md`, gestion du contexte, sécurité (sandbox et managed settings compris), skills, MCP, subagents, hooks et plugins. Le chapitre 15 rassemble des workflows pratiques et des astuces avancées, y compris les surfaces autres que le terminal et les tâches planifiées ; le chapitre 16 compare Claude Code aux autres harness de code, tandis que le chapitre 17 se termine par une réflexion honnête sur les cas où la CLI surpasse le chat et ceux où il vaut mieux rester dans le navigateur.

### Ce que vous n'y trouverez pas

Ce n'est pas une référence exhaustive : pour cela, il y a la documentation officielle (dont les liens sont dans l'Annexe B). L'objectif est de permettre au lecteur de travailler de manière productive en une ou deux journées, en sachant où approfondir quand c'est nécessaire. Vous n'y trouverez pas non plus de hype sur les capacités de l'IA : le ton est technique, honnête sur les limites et attentif aux risques réels (sécurité, prompt injection, coûts cachés des tokens).

### Comment le lire

Si vous débutez, lisez dans l'ordre au moins jusqu'au chapitre 7 (CLAUDE.md). Si en revanche vous avez déjà installé Claude Code et cherchez des bonnes pratiques précises, utilisez la table des matières comme référence thématique. À la fin, vous trouverez un glossaire des termes récurrents (Annexe A), les sources officielles pour vérifier et approfondir (Annexe B), les notes de version de la CLI avec les nouveautés qui touchent aux thèmes du guide (Annexe C) et la chronologie des modèles Claude avec la fiche de chacun (Annexe D).

### Comment ce guide a été écrit

Ce guide est méta-circulaire : il a été écrit en utilisant Claude Code lui-même. Il est né en italien ; les éditions anglaise et française sont des traductions de l'original, alignées section par section. La source est en Markdown : le texte s'écrit dans des fichiers plus petits, un par section, rassemblés dans `src/capitoli/` (les chapitres français sont dans `src/capitoli-fr/`), qui en fin de travail sont recomposés dans le fichier canonique `claude-code-guide-it.md`. Un pipeline de build en Python, basé sur **Pandoc** et **WeasyPrint**, le convertit avec une seule commande `python scripts/build_pdf.py` en douze PDF, quatre par édition (italienne, anglaise et française) : le format A4 pour l'impression de bureau, le format 17×24 cm pour la version livre et la couverture du livre, en variante claire et sombre.

Chaque chapitre a été discuté, écrit et affiné au cours de sessions de Claude Code, le modèle relisant le document entier pour maintenir la cohérence entre les chapitres, vérifiant les références croisées et mettant à jour le `CHANGELOG.md` à chaque release. Quand un choix éditorial méritait d'être discuté (un titre, la position d'une section, le ton d'un passage), j'utilisais le Plan Mode pour nous mettre d'accord avant de toucher au fichier. Le versionnement a suivi une sémantique proche de SemVer (incréments minor pour les nouveaux chapitres ou sections, patch pour les corrections éditoriales), consigné précisément dans le `CHANGELOG.md` du dépôt.

La part humaine reste entière : l'idée initiale, les coupes éditoriales, la voix, la relecture finale, les décisions de ton. Ce que Claude Code m'a épargné, c'est la fatigue mécanique de garder synchronisé un document en évolution sur plusieurs dimensions (contenu, structure, références croisées, build), ce qui m'a laissé plus de temps pour ce qui compte, c'est-à-dire bien écrire. C'est exactement le type de workflow que ce guide décrit dans le reste de ses pages.

### Retours et errata

Ce guide est un document vivant : malgré le soin apporté à la vérification, des erreurs, des imprécisions ou des omissions restent toujours possibles, d'autant que Claude Code lui-même évolue rapidement. **Si vous trouvez une coquille, un exemple qui ne fonctionne pas, une procédure devenue obsolète ou un sujet qui mériterait d'être approfondi, signalez-le.** Les signalements seront recueillis et intégrés dans les prochaines versions, avec mention des contributeurs dans les notes de version.

Vous pouvez envoyer vos retours en écrivant à **[maurizio@mavida.com](mailto:maurizio@mavida.com)** en indiquant, si possible, le chapitre et la section concernés. La page officielle du guide, qui rassemble les éventuelles mises à jour, les errata et les versions suivantes, est accessible sur **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)** ou via le QR code en couverture. Tout signalement, même minime, est le bienvenu et contribue à améliorer le travail pour ceux qui liront le guide après vous.

---

> ← [Préface](00-preface.md) | [Sommaire](README.md) | [1. Qu'est-ce que Claude Code](01-claude-code.md) →
