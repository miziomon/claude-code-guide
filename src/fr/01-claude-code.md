# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Avant-propos](00-avant-propos.md) | [Sommaire](README.md) | [2. Installation et configuration](02-installation.md) →

---

## 1. Qu'est-ce que Claude Code

Claude Code est la CLI (Command Line Interface) d'Anthropic qui amène le modèle Claude dans le terminal. Ce n'est pas un chat textuel. C'est un **agent autonome** : il lit le code du projet, exécute des commandes shell, modifie des fichiers et gère Git. Avec le protocole MCP (Model Context Protocol), il dialogue aussi avec des services externes.

Un autocomplete dans l'éditeur suggère la ligne suivante du fichier ouvert. Claude Code travaille sur le **projet** entier : il voit l'arborescence des répertoires, ouvre les fichiers dont il a besoin, exécute les tests, lance la build et en lit la sortie. C'est pourquoi vous pouvez lui confier des demandes comme celles-ci :

- « Analyse l'architecture de ce projet et explique-moi comment l'authentification est organisée »
- « Refactorise le module de paiement en gardant tous les tests au vert »
- « Trouve la cause racine de ce bug et corrige-le »

Le travail avance par **boucles**. Claude reçoit un objectif, explore le code, formule un plan, effectue des modifications ou des commandes, observe les résultats et continue. Il prend des initiatives concrètes, mais c'est vous qui fixez le degré d'autonomie.

Les sessions interactives démarrent en **auto mode**, sur tous les forfaits et tous les fournisseurs (depuis la v2.1.284). Un second modèle, le classificateur, contrôle les actions à votre place et bloque celles qui sont risquées. Vous préférez approuver vous-même chaque modification et chaque commande ? Passez au mode **Manual** avec `Shift+Tab`, ou démarrez avec `claude --permission-mode manual`. Les modes et les règles de permission sont au [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous).

### 1.1 Un bref historique

Claude Code naît en 2024 comme projet interne d'Anthropic. Les chercheurs de l'entreprise programmaient avec Claude surtout par des scripts lancés depuis le terminal, au milieu des autres outils de développement, et beaucoup moins depuis le chat web. De là l'idée d'en faire un exécutable officiel.

La première version publique sort le 24 février 2025, en même temps que Claude 3.7 Sonnet, comme *limited research preview*. Elle sait dialoguer, lire et écrire des fichiers, exécuter des commandes shell et gérer Git. Au cours de 2025 arrivent les fonctions qui nous semblent aujourd'hui aller de soi :

- Le **Plan Mode** sépare la planification de l'action : vous contrôlez le plan avant que Claude ne touche aux fichiers.
- **MCP** relie des services externes (GitHub, Slack, bases de données, navigateur) avec un protocole standard que n'importe qui peut implémenter.
- Les **hooks** exécutent des automatisations sur des événements précis, par exemple avant ou après l'usage d'un outil, au démarrage de la session ou à l'envoi d'un prompt.

La *general availability* arrive le 22 mai 2025 avec les modèles Claude 4 et les intégrations pour VS Code, JetBrains et GitHub Actions. Le 9 octobre 2025, les **plugins** entrent en bêta publique avec leurs marketplaces, où la communauté publie des skills, des subagents et des intégrations MCP. Les **skills**, des instructions qui s'activent toutes seules quand il le faut, deviennent le principal mécanisme d'extension. L'**Auto Memory** ajoute une mémoire persistante que Claude écrit lui-même, à côté du `CLAUDE.md` que vous écrivez.

En 2026, la fenêtre de contexte de 1 million de tokens devient la norme. Elle commence avec Opus 4.6 et Sonnet 4.6 et s'étend à toute la génération 5 : sur une grande base de code, cela change beaucoup de choses.

Derrière cette histoire, il y a un choix précis : amener le modèle **là où se trouve le code**, à côté de `git`, `npm`, `pytest` et `docker`. Vous n'avez pas à copier le code dans un chat. Vous restez dans votre environnement, avec les outils, les alias et les scripts qui fonctionnent déjà.

### 1.2 Claude Code face à Lovable, Replit et aux autres environnements d'IA

Beaucoup de produits promettent d'écrire du code avec l'IA, mais ils partent d'idées différentes. Avant d'en choisir un, regardez trois choses : qui décide de la stack, où tourne l'application et si vous pouvez partir d'un dépôt qui existe déjà.

Les six premiers outils du tableau sont des *AI app builders*. Vous décrivez l'application, vous voyez l'aperçu dans le navigateur, vous la corrigez à coups de prompts et vous la publiez sur leur infrastructure. Ils conviennent très bien aux prototypes, aux MVP et aux landing pages interactives. Ils fonctionnent moins bien avec du code legacy, des contraintes de stack et des conventions d'équipe.

<!-- vérifié le 22 décembre 2026 sur la documentation officielle de Lovable, Bolt, v0, Base44, Emergent, Google AI Studio, Replit et Figma Make -->

| Outil | Stack | GitHub | Dépôt existant |
|-------------|------------------|----------------|----------------|
| **Lovable** | TanStack Start et PostgreSQL, sans choix possible | Synchronisation dans les deux sens | Seulement depuis un ZIP, et l'app est reconstruite |
| **Bolt.new** (StackBlitz) | Frameworks JavaScript ; ni PHP ni Python | Synchronisation dans les deux sens | Oui |
| **v0** (Vercel) | Next.js, React, Tailwind CSS | Branches et pull requests | Oui |
| **Base44** (Wix) | React et Vite, avec le backend de Base44 | Synchronisation dans les deux sens, payante | Non, il faut le produit Base Code |
| **Emergent** | React ou Next.js, FastAPI, MongoDB | Enregistrement à la main, payant | Oui, seulement à la création |
| **Google AI Studio** (Build) | React et Node.js, avec Firebase | Synchronisation dans les deux sens | Oui |
| **Replit** | Libre : Python, Go, Rust, Vue et autres | Branches et pull requests | Oui |
| **Claude Code** | Celle de votre projet | Votre Git | Oui, c'est le cas typique |

Hors du tableau, il y a aussi **Figma Make**, qui génère du code React à partir d'un prompt ou d'un design et le [synchronise avec GitHub](https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub). Si vous lui faites créer le backend, l'app et les données restent chez Figma et la liaison avec GitHub n'est pas encore disponible. Autre possibilité : relier votre propre projet Supabase.

Presque tous les app builders vous laissent emporter le code, mais vérifiez ce qui reste derrière. Le code exporté de Base44, par exemple, continue d'utiliser le [backend de Base44](https://docs.base44.com/documentation/building-your-app/developer-tools). Le risque est concret : Anything, l'ex-Create.xyz, [a fermé son éditeur](https://www.anything.com/docs/closure) le 11 décembre 2026 et a fixé l'arrêt de l'hébergement au 4 janvier 2027.

**Replit** se situe entre les deux : c'est un environnement de développement complet dans le navigateur, avec un agent qui modifie le code et lance des commandes. Il accepte presque tous les langages et les dépôts existants. Mais il tourne dans son propre cloud. Il ne voit pas le Postgres installé sur votre portable, ni vos alias et vos scripts de build.

Une autre famille est celle des **IDE avec agent** : Copilot dans VS Code, Antigravity de Google, Grok Build (l'ex-Cursor) et Devin Desktop (l'ex-Windsurf). Ils travaillent sur votre code local comme Claude Code, mais leur centre est l'éditeur, même si certains ont aussi une version pour le terminal. Claude Code s'ajoute à l'éditeur que vous utilisez déjà.

**Claude Code** part de *votre* environnement. Il lit le vrai code, même avec vingt ans de strates, exécute vos commandes et suit les conventions que vous écrivez dans `CLAUDE.md`. Il peut aussi créer une application de zéro, mais l'hébergement et la base de données, c'est vous qui les choisissez. En échange, il vous demande un peu d'étude au début et plus d'attention pour le guider que n'en demande un app builder.

Comment choisir :

- Vous devez montrer à un client une ébauche interactive d'ici ce soir : un AI app builder.
- Vous voulez développer dans le navigateur, sans configurer d'environnement local : Replit.
- Vous voulez voir et retoucher chaque modification dans l'éditeur : un IDE avec agent.
- Vous avez un dépôt sérieux, une équipe avec ses conventions et un pipeline qui tourne : Claude Code.

Vous pouvez aussi les combiner : un prototype né dans un app builder arrive sur GitHub et se poursuit de là avec Claude Code. Les autres agents de terminal, comme Codex et OpenCode, sont comparés au [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code).

### 1.3 Quand l'utiliser

Voici cinq situations où Claude Code fait gagner du temps.

La première est l'**onboarding sur un dépôt hérité**. Vous recevez le projet d'un client qui a changé de prestataire, ou un legacy interne sans documentation. Reconstruire à la main l'architecture de quinze mille fichiers demande des journées. Avec Claude Code, vous posez des questions : un panorama des dépendances, les principaux points d'entrée, où vit l'authentification, comment la couche de données est structurée. En une matinée, vous avez la carte que vous auriez mis une semaine à construire seul. Vous l'enregistrez ensuite dans un `CLAUDE.md`, prête pour la prochaine session.

La deuxième est le **refactoring guidé par les tests**. Vous avez un module legacy qui fonctionne mais que l'on a peur de toucher, avec vingt ans de patchs et des tests incomplets. Demandez à Claude de lire le module et les tests, et de proposer ceux qui manquent pour les cas limites. Vous les approuvez ou vous les corrigez. Ce n'est qu'après que vous demandez le refactoring. La suite tourne à chaque itération et montre tout de suite ce qui a cassé : les étapes restent petites et réversibles.

La troisième est le **bug difficile à reproduire**. Un test échoue de temps en temps en CI, et en local il est toujours au vert. Claude consulte les logs, isole l'appel, formule des hypothèses et les teste une par une. Vous dirigez l'enquête. Souvent, la cause apparaît en vingt minutes, contre les heures ou les jours d'une chasse en solitaire.

La quatrième, ce sont les **travaux répétitifs qui ne valent pas un script** : le boilerplate d'un nouvel endpoint, une douzaine de fichiers à migrer vers un nouveau pattern, des chaînes à mettre à jour en plusieurs langues. Pris un par un, c'est peu de chose. Additionnés, ils coûtent des heures chaque semaine.

La cinquième est l'**audit**. Claude lit la PR d'un collègue et cherche des bugs, des problèmes de sécurité ou des violations des conventions. Il peut aussi contrôler la conformité d'un dépôt avant la mise en production, ou une bibliothèque tierce que vous vous apprêtez à intégrer. Il applique la checklist en entier, à chaque fois.

Dans d'autres cas, **cela n'a pas de sens** :

- la tâche se règle à la main en trente secondes ;
- le code est confidentiel et l'entreprise n'a pas de politique sur ce qui peut sortir du périmètre ;
- vous ne voulez pas consacrer de temps à écrire des prompts clairs et vérifiables.

La responsabilité technique reste de toute façon la vôtre. L'agent prend la partie mécanique.

Il y a ensuite un avantage que l'on ne voit qu'au bout d'un moment. Les premières sessions ressemblent à une expérience : un `CLAUDE.md` minimal, quelques prompts. Au troisième ou quatrième projet, vous vous rendez compte que vous réutilisez les mêmes patterns, les mêmes conventions, les mêmes morceaux de prompt. C'est le moment d'en faire des skills, des commandes slash et des subagents. À partir de là, chaque nouveau projet démarre avec un *kit* tout prêt. Il connaît déjà votre stack, les règles de review, le langage des commits et la checklist de sécurité. Le premier projet vous coûte, à partir du troisième vous commencez à y gagner.

### 1.4 La courbe d'apprentissage

*À quel point la courbe est-elle raide, et à quel point ma façon de travailler va-t-elle changer ?* Moins que vous ne le craignez, si aujourd'hui vous demandez le code dans un chat, le collez dans l'éditeur et l'adaptez au projet. Vous êtes déjà à mi-chemin. Avec Claude Code, le copier-coller disparaît : le modèle écrit dans votre dépôt, sous vos yeux, et lit le contexte réel au lieu de votre description. Vous continuez à réfléchir au problème, à donner des instructions claires et à évaluer le résultat.

Le saut consiste à passer de **faire** le code à **diriger et vérifier** celui qui le fait. Vous lisez ce que l'agent propose, vous le comprenez, vous l'acceptez ou vous le corrigez. Vous passez moins de minutes à taper ce que vous savez déjà. Vous en passez plus à décider *quoi* faire, *comment* le tester et *quels* cas limites comptent. Ceux qui programment avec soin y trouvent leur compte. Ceux qui cherchent un raccourci pour ne pas réfléchir sont déçus.

Avec ce guide, vous devenez opérationnel en une journée de lecture active et quelques sessions sur un projet réel. La première semaine, vous irez un peu plus lentement que d'habitude. Dès la deuxième, vous rattrapez le retard, et avec un `CLAUDE.md` bien fait et une skill personnalisée, la différence se voit sans benchmark.

### 1.5 La chronologie des modèles Claude

Claude Code est le programme, mais c'est le modèle qui tourne à l'intérieur qui fait le travail. Savoir lequel vous utilisez vous sert à trois choses : choisir avec `/model`, régler l'effort avec `/effort` (chapitre 4) et comprendre combien vous dépensez.

En un peu plus d'un an, Anthropic a publié plus d'une douzaine de modèles. Les deux tableaux partent d'Opus 4.5 et vont jusqu'au 22 décembre 2026. Les prix et les choix par défaut changent souvent : avant de faire vos calculs, vérifiez-les sur le site d'Anthropic.

<!-- vérifié le 22 décembre 2026 sur la documentation Anthropic (models overview, pricing, model-deprecations) et sur le CHANGELOG de Claude Code -->

**D'Opus 4.5 à Sonnet 5**

| Date | Modèle | $/MTok | En une phrase |
|-----|------|---|-------|
| 24 nov. 2025 | Opus 4.5 | 5 / 25 | Opus au tiers du prix, l'effort arrive |
| 5 fév. 2026 | Opus 4.6 | 5 / 25 | Le premier Opus à 1M tokens |
| 17 fév. 2026 | Sonnet 4.6 | 3 / 15 | Sonnet passe lui aussi à 1M |
| 16 avr. 2026 | Opus 4.7 | 5 / 25 | Il suit les instructions à la lettre |
| 28 mai 2026 | Opus 4.8 | 5 / 25 | Il a appris à dire « je ne sais pas » |
| 9 juin 2026 | Fable 5, Mythos 5 | 10 / 50 | La classe au-dessus d'Opus |
| 30 juin 2026 | Sonnet 5 | 2 / 10 | Meilleur que Sonnet 4.6, et moins cher |

**De l'été 2026 à aujourd'hui**

| Date | Modèle | $/MTok | En une phrase |
|-----|------|---|-------|
| 24 juil. 2026 | Opus 5 | 5 / 25 | Proche de Fable 5, à moitié prix |
| 1er sept. 2026 | Fable 5.1, Mythos 5.1 | 10 / 50 | Relire le cache coûte quatre fois moins |
| 22 sept. 2026 | Opus 5.5 | 4 / 20 | Le prix d'Opus baisse |
| 28 sept. 2026 | Sonnet 5.5 | 2 / 10 | Plus rapide, avec moins de tokens |
| 7 oct. 2026 | Haiku 5.5 | 0,10 / 0,50 | Le petit à 1M tokens |
| 9 nov. 2026 | Fable 5.2, Mythos 5.2 | 8 / 40 | Fable coûte 20 % de moins |
| 21 déc. 2026 | Opus 5.6 | 4 / 20 | Le nouveau point de départ |
| 21 déc. 2026 | Sonnet 5.6 | 2 / 10 | Le nouveau Sonnet pour exécuter |

$/MTok indique les dollars par million de tokens, en entrée et en sortie. Le prix de Haiku 5.5 vaut jusqu'à 100 000 tokens de prompt, puis il augmente. Les fiches de chaque modèle et la frise chronologique sont dans l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles).

#### Les choix par défaut actuels de Claude Code

Un alias est un nom court qui pointe toujours vers le modèle le plus récent de la famille. Sur l'API Anthropic, la situation est aujourd'hui la suivante :

| Alias | Modèle | Effort par défaut |
|---|---|---|
| `opus` | Opus 5.6 | `medium` |
| `sonnet` | Sonnet 5.6 | `medium` |
| `haiku` | Haiku 5.5 | `medium` |
| `fable` | Fable 5.2 | `medium` |
| `opusplan` | Opus 5.6 en Plan Mode, Sonnet 5.6 en exécution | `medium` |

Tous ont la fenêtre de 1M tokens, sans suffixe `[1m]`. Le modèle par défaut des forfaits Pro, Max, Ultra et Team est Opus 5.6. Sur le forfait Enterprise, c'est encore Opus 5.5 : Opus 5.6 et Sonnet 5.6 ne peuvent être choisis qu'une fois activés par un administrateur. Sur Bedrock, Google Cloud et Microsoft Foundry, les alias peuvent pointer vers autre chose : la liste est dans la [configuration des modèles](https://code.claude.com/docs/en/model-config).

<!-- vérifié le 22 décembre 2026 sur la page model-deprecations (tableau "Model status") -->

Deux anciens modèles demandent de l'attention si vous les avez écrits dans un script. Sonnet 4.5 a été retiré le 30 novembre 2026. Opus 4.5 sera retiré le 22 janvier 2027. Les dates valent pour l'API Anthropic et figurent sur la page des [dépréciations des modèles](https://platform.claude.com/docs/en/about-claude/model-deprecations).

#### Quel modèle choisir

Partez d'**Opus 5.6** et ne changez que si vous avez une raison :

- **Sonnet 5.6** pour exécuter un plan déjà écrit et pour les subagents de difficulté moyenne.
- **Haiku 5.5** pour les travaux répétitifs, où le coût de chaque appel compte.
- **Fable 5.2** pour les rares travaux sur lesquels Opus a buté.

Jusqu'à l'été, l'échelle était simple : plus vous payiez, plus le modèle était capable. Ce n'est plus aussi linéaire. Dans le tableau de l'annonce, Opus 5.6 dépasse dans presque toutes les épreuves Fable 5.2, qui coûte le double, même si le guide d'Anthropic désigne encore Fable comme le plus capable. Ne montez d'un cran que lorsqu'un essai sur votre code montre que c'est nécessaire.

Le tarif non plus ne dit pas tout du coût. Trois autres choses comptent :

- **Le tokenizer.** À partir d'Opus 4.7, le même texte produit environ 30 % de tokens en plus. Les prix des modèles précédents ne se comparent pas directement.
- **Le cache.** Relire le contexte déjà envoyé coûte 5 % du prix d'entrée sur Opus 5.6 et Sonnet 5.6 et 2,5 % sur Fable 5.2.
- **L'effort.** Un niveau plus élevé produit plus de raisonnement, qui se paie au prix de la sortie.

La même idée revient avec `opusplan` ([section 5.5](05-plan-mode.md#55-opusplan-le-bon-modèle-pour-chaque-tâche)) et avec le choix du modèle pour les subagents (chapitre 12).

### 1.6 Modèle et harness : ce qui transforme un modèle en agent

Un modèle seul n'ouvre pas de fichiers, ne lance pas de tests et ne lit pas la sortie d'un compilateur : il reçoit du texte et produit du texte. Ce qui en fait un agent, c'est le logiciel qui l'entoure. Claude Code est cette couche : il fournit les outils et gère le contexte que le modèle voit. La documentation l'appelle **agentic harness** ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). La distinction sert pour tout le reste du livre. Les permissions, `CLAUDE.md`, les skills, MCP et les subagents agissent sur le harness, pas sur le modèle.

#### Le cerveau et le corps

Le **modèle** est le cerveau : il lit le contexte, raisonne, décide de l'étape suivante et de l'outil à utiliser. Le harness est le corps, avec les mains et l'outillage. Il construit le system prompt, décrit les outils, exécute les appels et applique les permissions. Il décide aussi de ce qui entre dans la fenêtre de contexte et de ce qui en sort quand elle se remplit. Sans outils, Claude ne peut que répondre avec du texte.

C'est pourquoi **le même modèle peut donner des résultats très différents dans des harness différents**. Les instructions système, les outils et leurs descriptions changent. La compaction du contexte et le point où l'agent s'arrête pour demander changent aussi.

Anthropic en a donné une mesure dans [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents). Claude Sonnet 3.5 a atteint l'état de l'art sur SWE-bench Verified après quelques retouches précises aux *descriptions* des outils. Le modèle était le même. Dès 2024, dans [Building effective agents](https://www.anthropic.com/research/building-effective-agents), l'entreprise conseillait de soigner l'interface entre agent et ordinateur (elle l'appelait ACI) autant que celles destinées aux personnes.

Claude Code adapte lui aussi le harness au modèle. Prenez les outils pour la liste de tâches (`TaskCreate`, `TaskList` et similaires). Ils ne sont actifs par défaut que jusqu'à Opus 4.7 et Sonnet 4.6 et sur Haiku 4.5. Les modèles plus récents, explique la [tools reference](https://code.claude.com/docs/en/tools-reference), suivent un travail en plusieurs étapes sans checklist écrite, et ces définitions occupent du contexte.

#### La boucle agentique

La documentation divise la boucle en trois phases qui s'entremêlent : rassembler le contexte, agir, vérifier les résultats. Pour qui l'observe de l'extérieur, il vaut mieux la décomposer un peu plus :

1. **Objectif** : vous décrivez ce que vous voulez obtenir.
2. **Collecte du contexte** : l'agent cherche les fichiers pertinents, les lit, consulte `CLAUDE.md` et la sortie des commandes.
3. **Plan** : il décide de la séquence d'étapes. En Plan Mode, le plan est explicite et c'est vous qui l'approuvez ([chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)).
4. **Action via les outils** : il modifie un fichier, lance une commande, interroge un service.
5. **Observation** : il lit la sortie des tests, l'erreur du compilateur, la réponse de l'API.
6. **Itération** : il corrige le cap et repart, jusqu'à ce que la tâche soit terminée ou qu'une décision de votre part soit nécessaire.

Le point 5 distingue un agent d'un générateur de code. À chaque étape, l'agent doit recevoir de l'environnement un retour réel, qu'Anthropic appelle *ground truth*. Le harness doit donc faire tourner les tests et la build et en renvoyer le résultat au modèle. Vous restez dans la boucle : vous interrompez quand vous voulez avec `Esc`, ou vous mettez une correction en file d'attente pendant que l'agent travaille.

Autour de la boucle, le harness gère trois choses :

- **Le contexte.** La fenêtre contient la conversation, les fichiers lus, la sortie des commandes, `CLAUDE.md`, les mémoires, les skills chargées et les instructions système. Quand elle atteint le seuil de compaction, Claude Code résume la conversation, et les instructions données au début peuvent se perdre ([chapitre 8](08-contexte.md#8-la-gestion-du-contexte), en particulier la [section 8.5](08-contexte.md#85-la-compression-compact-et-clear)).
- **Les permissions.** C'est le harness qui établit quelles actions demandent confirmation, avec les modes de permission et les règles dans `settings.json` ([chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous)).
- **Les instructions persistantes.** Le system prompt est défini par Anthropic ; le `CLAUDE.md`, c'est vous qui l'écrivez et le harness le charge à chaque session. Mettez-y les règles durables, car l'historique est compacté.

#### Les outils fondamentaux

Les harness de code ont à peu près les mêmes outils de base. Les tableaux donnent les noms utilisés par Claude Code selon la [tools reference](https://code.claude.com/docs/en/tools-reference). Ce sont les chaînes à écrire dans les règles de permission, dans les listes d'outils des subagents et dans les matchers des hooks.

**Travailler sur le code**

| Fonction | Outil dans Claude Code | Pourquoi cela compte |
|----|-----|---------|
| Lecture de fichiers | `Read` | Sans lire le code réel, le modèle travaille de mémoire et invente |
| Écriture et modification | `Write`, `Edit` | `Edit` remplace un texte exact et unique : modifications ciblées, vérifiables dans un diff |
| Recherche dans le code | `Glob`, `Grep` (voir plus bas) | Trouver les bons fichiers avant de les lire économise du contexte |
| Shell | `Bash`, `PowerShell` | Tests, build, git : c'est de là que vient la vérification |
| Processus longs | `Bash` en arrière-plan, `Monitor` | Serveurs de développement et watch builds sans bloquer la boucle |

**Organiser le travail et sortir du projet**

| Fonction | Outil dans Claude Code | Pourquoi cela compte |
|----|-----|---------|
| Planification et tâches | `EnterPlanMode`, `ExitPlanMode`, `TaskCreate` et apparentés | Séparent la réflexion de l'action et gardent la trace des étapes |
| Délégation | `Agent` | Un subagent travaille dans un contexte séparé et renvoie un résumé |
| Questions à l'utilisateur | `AskUserQuestion` | Questions à choix multiples pour clarifier les exigences avant d'agir |
| Web | `WebSearch`, `WebFetch` | Documentation à jour au-delà de la date d'entraînement |
| Intégrations externes | outils des serveurs MCP, `ToolSearch` | Étendent l'agent au-delà du système de fichiers ; les schémas se chargent à la demande |

La liste complète est plus longue et comprend par exemple `LSP`, pour les diagnostics et la navigation dans le code. Deux détails changent d'un environnement à l'autre :

- **Recherche.** Sous Windows, `Glob` et `Grep` sont actifs par défaut. Sous macOS, Linux et WSL, Claude Code cherche avec `find` et `grep` via `Bash`, avec des versions intégrées de `bfs` et `ugrep`.
- **Commandes en arrière-plan.** Dans les sessions sans surveillance (Agent SDK, CI, cloud), elles s'arrêtent après 30 minutes, extensibles jusqu'à 2 heures. Avec `claude -p "prompt"`, la limite de départ est de 10 minutes. Dans les sessions interactives, il n'y a pas de limite. La liste s'ouvre avec `/tasks`.

#### Les composants d'un harness

Chaque partie du harness est un levier distinct. Deux projets open source de 2026 les montrent bien.

**DeepSeek Harness** (`dsh`) est le harness de DeepSeek, en TypeScript et sous licence MIT. Sa devise est *« everything is a plugin »* : chaque partie est un module que vous remplacez depuis la configuration, y compris la boucle agentique. Ses paquets sont l'inventaire d'un harness complet :

- la session et sa persistance, le system prompt et le contexte, la compaction ;
- l'adaptateur vers le modèle, les outils avec leurs descriptions, le shell et le système de fichiers ;
- les permissions et la sandbox ;
- les skills, les subagents, le plan et les serveurs MCP.

Sous des noms presque identiques, ce sont les pièces de Claude Code que vous trouverez dans les prochains chapitres.

**Harness²** est un framework de recherche de Google Research (Apache 2.0, en Python), présenté en octobre 2026 avec un article scientifique. Il identifie huit composants modifiables : system prompt, garde-fous, mémoire, indications sur l'usage des outils, subagents, skills, scripts et plugins. Il essaie des modifications sur la même tâche et combine celles qui fonctionnent, **sans toucher aux poids du modèle**. Sur les benchmarks du projet, un seul passage suffit pour améliorer GLM-5 et Gemini 3.5 Flash par rapport à leur harness de départ. Il utilise OpenCode ou Codex comme exécuteurs et, précise le README, ce n'est pas un produit officiel de Google.

Dans Claude Code, le system prompt appartient à Anthropic, mais presque toutes les autres parties, c'est vous qui les réglez. `CLAUDE.md` et les skills travaillent sur le contexte, les règles de permission et la sandbox sur les garde-fous, les subagents sur la délégation. Les hooks, les plugins et les mods changent le comportement autour de la boucle. Si un agent se trompe toujours de la même façon, contrôlez ces parties avant de changer de modèle.

#### Un harness fait maison

Le plus petit harness possible se construit au-dessus de l'API. Le mécanisme est dans la documentation sur le [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) :

1. votre application appelle l'API avec la conversation et la définition des outils (nom, description, schéma des paramètres) ;
2. si le modèle veut utiliser un outil, la réponse se termine par `stop_reason: "tool_use"` et contient un ou plusieurs blocs `tool_use` avec le nom et les arguments ;
3. votre code exécute l'opération ;
4. un nouvel appel renvoie le résultat dans un bloc `tool_result` ;
5. on répète jusqu'à ce que le modèle réponde avec le texte final.

Une vingtaine de lignes de code suffit. Un produit doit faire bien plus : décider quelles actions autoriser, isoler les commandes dangereuses, éviter qu'une sortie gigantesque ne remplisse le contexte, sauvegarder et reprendre les sessions. Pour ne pas tout réécrire, il y a l'[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), en Python et TypeScript. Il a les mêmes outils, la même boucle et la même gestion du contexte que Claude Code, avec permissions, sessions, hooks, subagents et MCP.

Tout le chemin qu'il y a entre ces vingt lignes et un produit, je l'ai découvert avec **Hernesto** ([github.com/mavidasnc/hernesto](https://github.com/mavidasnc/hernesto)). C'est un agent de terminal en Python, né comme simple CLI pour discuter avec les modèles via OpenRouter. Pas à pas, il est devenu un petit harness. Il a une boucle agentique, des skills et un contexte construit à partir de fichiers Markdown. Ses outils couvrent les fichiers, le shell, la recherche et le téléchargement sur le web, le courrier IMAP, l'envoi d'e-mails, les messages Telegram et les serveurs MCP.

Chaque outil supplémentaire a demandé une règle supplémentaire :

- des chemins confinés au répertoire de travail ;
- une confirmation pour les commandes dangereuses, pour l'envoi d'un e-mail et pour le déplacement d'un message vers la corbeille ;
- un plafond de dépense par session.

Le README admet le point faible : l'outil `run_command` n'a pas de vraie sandbox. La confirmation protège de la distraction, pas d'un modèle qui voudrait la contourner. Claude Code, lui, a une sandbox, et c'est le système d'exploitation qui la fait respecter. Mais vous devez l'activer.

#### Ce qui fait un bon harness

Quatre critères pour juger un harness, Claude Code compris :

- **Permissions** : granulaires par outil et par chemin, avec des modes différents pour des contextes différents. Dans Claude Code, elles vont du mode manuel, qui demande confirmation, au mode auto, où c'est un classificateur qui décide ([chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous), en particulier la [section 9.5](09-securite.md#95-les-modes-dangereux)).
- **Sandboxing** : des restrictions imposées par le système d'exploitation, qui ne dépendent pas de la bonne volonté du modèle. La [sandbox de Bash](https://code.claude.com/docs/en/sandboxing) utilise Seatbelt sous macOS et bubblewrap sous Linux et WSL2, et elle n'est pas prise en charge sous Windows natif. Elle est désactivée tant que vous ne l'activez pas avec `/sandbox`. Elle limite les dégâts d'une erreur, mais Anthropic avertit que ce n'est pas une frontière de sécurité : contre une attaque, il faut un conteneur ou une machine virtuelle ([section 9.8](09-securite.md#98-sandbox-et-managed-settings)).
- **Gestion du contexte** : compaction automatique, skills et schémas MCP chargés à la demande, subagents avec leur propre fenêtre ([chapitre 8](08-contexte.md#8-la-gestion-du-contexte)).
- **Extensibilité** : des connaissances, des outils et des automatisations à ajouter sans toucher au produit. Dans Claude Code, cela passe par les skills, MCP ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)), les subagents ([chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)), les hooks, les plugins et les mods. Les mods changent l'interface et le comportement de l'intérieur, depuis la v2.1.287 ([section 14.8](14-plugins.md#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur)). La carte complète est dans la [section 14.1](14-plugins.md#141-les-mécanismes-dextension-de-claude-code-une-carte).

Les app builders et les IDE avec agent de la [section 1.2](#12-claude-code-face-à-lovable-replit-et-aux-autres-environnements-dia) sont eux aussi des harness. Ce qui change, c'est l'endroit où tourne le code, les outils exposés et le contrôle qui vous reste. La comparaison entre Claude Code et les autres harness de code, avec le même schéma pour chacun, est au [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code).

### 1.7 Du prompt engineering au graph engineering

En quelques années, on a vu passer pas mal d'étiquettes qui finissent par « engineering » : prompt, context, harness, loop et, en dernier, graph. Ce sont en partie des modes, nées sur un blog ou dans un post. Mais en dessous, l'endroit où le développeur met son travail s'est réellement déplacé.

Lisez-les comme des **couches qui s'additionnent**, et non comme des phases qui se remplacent. Le prompt reste dans le contexte, le contexte dans le harness, le harness sous la boucle. Chaque couche hérite des défauts de celle du dessous. Le tableau indique quand chaque terme s'est imposé : la pratique est souvent antérieure.

| Phase | Période | Question | Ce qui change |
|-----|----|--------|--------|
| Prompt engineering | 2020-2022 | Comment formuler la demande ? | La sortie dépend de la formulation |
| Context engineering | juin 2025 | Que doit voir le modèle ? | On soigne toute la fenêtre, à chaque tour |
| Harness engineering | février 2026 | Dans quel environnement travaille l'agent ? | Outils, permissions, vérifications, corrections permanentes |
| Loop engineering | juin 2026 | Qui écrit le prompt suivant ? | L'humain sort de la boucle tour par tour |
| Graph engineering | juillet 2026 | Qui contrôle qui entre agents et boucles ? | De la boucle unique au réseau de boucles |

#### Prompt engineering

C'est la couche la plus ancienne : formuler la demande de façon que le modèle produise ce dont on a besoin. Le terme se répand en 2020 avec GPT-3, quand on découvre que quelques exemples bien choisis dans le prompt suffisent à faire exécuter des tâches nouvelles. Avant, il fallait entraîner le modèle. Il devient populaire avec ChatGPT, à la fin de 2022. Sa paternité est disputée et je ne l'attribue pas ici. Dans Claude Code, chaque session part encore d'un prompt, mais ce prompt produit une action et pas seulement une réponse. C'est le sujet du [chapitre 6](06-prompt-engineering.md#6-prompt-engineering-écrire-des-prompts-efficaces).

#### Context engineering

En juin 2025, Tobi Lütke, CEO de Shopify, [écrit sur X](https://x.com/tobi/status/1935533422589399127) qu'il préfère « context engineering » à « prompt engineering ». Selon lui, l'expression décrit mieux la compétence centrale : fournir tout le contexte qui rend la tâche résoluble. Le 25 juin, Andrej Karpathy [renchérit](https://x.com/karpathy/status/1937902205765607626) et parle de l'art de remplir la fenêtre avec les bonnes informations pour l'étape suivante.

Le 29 septembre 2025, Anthropic formalise le concept dans [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). Ce sont les stratégies pour maintenir l'ensemble optimal de tokens pendant l'inférence. On ne soigne plus un seul message. On soigne toute la fenêtre, à chaque tour : system prompt, outils, fichiers lus, historique, mémoire. Dans le livre, le sujet est traité dans la [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choisir-ce-qui-entre-dans-la-fenêtre), le [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory) sur `CLAUDE.md` et l'Auto Memory et le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte) sur la gestion du contexte.

#### Harness engineering

Le 5 février 2026, Mitchell Hashimoto décrit dans [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) la règle qu'il appelle *engineering the harness*. Chaque fois que l'agent se trompe, vous investissez le temps nécessaire pour qu'il ne répète plus jamais cette erreur. Vous lui donnez des instructions persistantes et des outils pour se vérifier tout seul. Le même mois, OpenAI publie un compte rendu intitulé justement [« Harness engineering »](https://openai.com/index/harness-engineering/), signé par Ryan Lopopolo, et le terme se consolide.

La question devient : dans quel environnement travaille le modèle ? Quels outils a-t-il, quelles permissions, quelles vérifications le corrigent ? C'est le harness de la [section 1.6](#16-modèle-et-harness-ce-qui-transforme-un-modèle-en-agent). Vous le retrouvez dans les permissions (chapitre 9), dans les hooks (chapitre 13) et dans la comparaison du [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code).

#### Loop engineering

Début juin 2026, Boris Cherny, responsable de Claude Code chez Anthropic, raconte dans une interview qu'il n'écrit plus de prompts à Claude. Il écrit des boucles qui tournent toutes seules. Le 7 juin, Addy Osmani donne un nom à la pratique dans l'article [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) et la situe « un étage au-dessus du harness ». Il avertit aussi qu'une boucle sans surveillance se trompe sans surveillance.

Le développeur ne dialogue plus tour par tour. Il conçoit le système qui génère le prompt suivant et son déclencheur, c'est-à-dire un horaire ou un événement du dépôt. Surtout, il fixe une condition d'arrêt qu'une machine puisse vérifier. Dans Claude Code, vous utilisez `/loop` et `/schedule` (chapitre 4) et les [workflows dynamiques](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques) de la section 15.11. La condition d'achèvement, c'est `/goal` qui la fixe ([section 15.12](15-workflows-avances.md#1512-donner-un-objectif-vérifiable-goal)).

#### Graph engineering

C'est le terme le plus jeune et le plus fragile. Peter Steinberger l'amplifie avec [un post sur X](https://x.com/steipete/status/2078277297791189132) du 18 juillet 2026. Il y demande si l'on parle encore de boucles ou si l'on est déjà passé aux graphes. Il ne l'a pas forgé : des usages isolés remontent à 2024. Quatre jours plus tard, LangChain [affirme](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) le pratiquer depuis trois ans et le qualifie, avec une certaine ironie, de dernier produit de la fabrique à contenus de X.

Aujourd'hui circulent au moins trois sens :

- un graphe de workflow qui impose des parcours prédéterminés à un ou plusieurs agents, dans le style de LangGraph ;
- un réseau d'agents et de boucles qui se contrôlent mutuellement ;
- un usage des knowledge graphs pour construire le contexte, qui relève toutefois du context engineering.

Dans ce livre, c'est le deuxième qui s'applique. La boucle unique devient une brique, et vous décidez quels agents existent, qui vérifie qui et à quel endroit un être humain signe. Les outils sont les subagents et les Agent Teams du [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé) et, à plus grande échelle, les workflows dynamiques de la section 15.11.

#### Les contrepoints

Trois autres étiquettes ne font pas partie de la séquence. Le **vibe coding**, baptisé par Karpathy en février 2025, est un style : vous acceptez le code généré sans le lire. C'est commode pour un prototype et dangereux ailleurs. L'**agentic engineering**, proposé par le même Karpathy début février 2026, est le nom général du travail de ceux qui orchestrent des agents et les supervisent. Il englobe harness, loop et graph. Le **spec-driven development**, poussé entre autres par le Spec Kit de GitHub en septembre 2025, fait de la spécification la source de vérité. C'est un proche parent du Plan Mode ([chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire)).

#### La leçon opérationnelle

Les noms les plus récents pourraient ne pas survivre à l'année. La direction, elle, reste : vous vous éloignez de la réponse unique et vous travaillez sur le système qui les produit. Mais aucune couche ne rend inutile la précédente. Une boucle construite sur un contexte confus répète la confusion à chaque tour. Un réseau d'agents sans vérifications fiables multiplie les erreurs.

C'est pourquoi le livre part du bas : d'abord le prompt et le contexte, puis les permissions, les hooks et les extensions, enfin les subagents, les workflows et les objectifs vérifiables. Ne montez d'une couche que lorsque celle du dessous tient.

---

> ← [Avant-propos](00-avant-propos.md) | [Sommaire](README.md) | [2. Installation et configuration](02-installation.md) →
