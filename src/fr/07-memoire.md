# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) | [Sommaire](README.md) | [8. La gestion du contexte](08-contexte.md) →

---

## 7. Mémoire persistante : CLAUDE.md et Auto Memory

Claude Code dispose de **deux mécanismes de mémoire persistante** qui coexistent et se complètent : `CLAUDE.md` (un contrat statique écrit par vous) et Auto Memory (des apprentissages dynamiques écrits par le modèle). Comprendre comment ils fonctionnent ensemble est ce qui sépare un usage occasionnel d'un usage professionnel de la CLI.

La première partie de ce chapitre (7.1-7.6) couvre `CLAUDE.md` : ce que c'est, comment le générer, ce qu'il contient, des exemples de projet, la hiérarchie dans un monorepo avec imports et règles modulaires, les bonnes pratiques nées dans la communauté. La seconde (7.7-7.13) couvre Auto Memory : le système introduit dans la v2.1.32 (sous le nom auto-memory, avec la commande `/memory` à partir de la v2.1.59) dans lequel Claude note de lui-même ce qu'il apprend de vos corrections et le réapplique dans les sessions suivantes.

Le fichier `CLAUDE.md` à la racine du projet est le **contrat** entre vous et Claude. Il est lu automatiquement à chaque session et fournit le contexte persistant que vous devriez sinon répéter à chaque fois. C'est aussi la **destination naturelle des prompts qui fonctionnent et qui reviennent** : quand vous vous surprenez à écrire la même instruction dans de nombreuses sessions différentes, sa place est ici (voir le [chapitre 6](06-prompt-engineering.md#6-prompt-engineering-écrire-des-prompts-efficaces) sur le prompt engineering, en particulier le principe de « promotion » du prompt).

Si le dépôt est déjà configuré pour d'autres agents de code avec un fichier `AGENTS.md`, Claude Code le lit comme instructions de projet depuis la v2.1.277, mais par défaut seulement quand il ne trouve aucun `CLAUDE.md`, `.claude/CLAUDE.md` ou `CLAUDE.local.md` dans le répertoire de travail et dans ceux qui le précèdent. Ce comportement se change depuis `/config`, à l'entrée **Project instructions**, par exemple pour lui faire lire les deux fichiers ; la comparaison entre les conventions des différents harness se trouve au [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code).

### 7.1 Générer CLAUDE.md avec /init

Sur un nouveau projet où `CLAUDE.md` n'existe pas encore, le moyen le plus rapide de démarrer est la commande `/init`. Lancée depuis la racine du projet, elle fait analyser à Claude la base de code (structure des répertoires, `package.json`/`composer.json`/`requirements.txt`, fichiers de configuration, README, tests éventuels) et génère une ébauche de `CLAUDE.md` avec la stack détectée, les commandes principales et les conventions déduites.

```bash
# Depuis la racine du projet
claude
> /init
```

Le résultat est un **bon point de départ**, pas un fichier définitif. Il faut toujours le relire et l'enrichir à la main, pour deux raisons :

- Claude peut mal déduire les conventions quand le code existant n'est pas uniforme (par exemple la moitié du projet en camelCase, l'autre moitié en snake_case)
- les **règles tribales** qui ne sont pas écrites dans le code, comme « ici on n'utilise pas jQuery », « chaque endpoint doit avoir un schéma Zod » ou « les tests touchent la vraie base de données, jamais de mock », Claude ne peut pas les inventer : c'est à vous de les ajouter.

Considérez `/init` comme un scaffolding : il vous épargne 20 minutes d'écriture initiale, ensuite c'est à vous de jouer.

Si un `CLAUDE.md` existe déjà, `/init` ne l'écrase pas mais propose des améliorations. En définissant la variable d'environnement `CLAUDE_CODE_NEW_INIT=1`, la commande devient un parcours interactif en plusieurs phases : elle demande quels éléments préparer (fichier `CLAUDE.md`, skills et hooks), explore la base de code avec un subagent, comble les lacunes par des questions d'approfondissement et présente une proposition à relire avant d'écrire le moindre fichier. `/init` lit aussi les instructions d'autres outils, comme les règles de Cursor (`.cursor/rules/` ou `.cursorrules`) et de Copilot (`.github/copilot-instructions.md`), et, avec la variable définie, également `AGENTS.md` et les règles de Devin, Windsurf et Cline. Pour une migration plus large il existe `/import`, qui ajoute une copie ponctuelle des fichiers d'instructions comme `AGENTS.md` à la fin du `CLAUDE.md` correspondant et importe aussi les serveurs MCP, les commandes, les subagents et les skills.

### 7.2 Que mettre dans CLAUDE.md

Une bonne structure comprend :

1. **Description du projet** : ce que c'est, à qui il sert
2. **Stack technique** : langages, frameworks, versions
3. **Conventions de code** : nommage, patterns, style des commentaires
4. **Commandes principales** : build, test, lint, déploiement
5. **Architecture de haut niveau** : répertoires clés, flux de données
6. **Ce qu'il NE faut PAS faire** : anti-patterns, règles intangibles

La documentation officielle suggère aussi un critère pour décider *quand* ajouter quelque chose : Claude commet la même erreur une seconde fois, une revue de code relève quelque chose qu'il aurait dû savoir, vous vous retrouvez à répéter dans le chat une correction déjà donnée à la session précédente, ou bien un nouveau collègue aurait besoin du même contexte pour être productif. Autres précautions, vérifiées au 1er octobre 2026 :

- **Longueur** : l'objectif est de rester sous les 200 lignes par fichier, parce que les fichiers plus longs consomment plus de contexte et réduisent le respect des instructions. Les procédures en plusieurs étapes vont dans une skill, les règles qui ne valent que pour une partie de la base de code dans une règle avec `paths:` (voir la [section 7.5](#75-claudemd-hiérarchique)).
- **Commentaires HTML** : les commentaires au niveau d'un bloc (`<!-- note pour les mainteneurs -->`) sont retirés avant que le contenu n'entre dans le contexte, ils servent donc à laisser des notes aux humains sans consommer de tokens ; ceux qui se trouvent dans les blocs de code restent.
- **Révision périodique** : depuis la v2.1.283, `/doctor prompt-audit` analyse `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, règles, skills, subagents et output styles à la recherche d'instructions écrites pour des modèles précédents, de références à des fichiers ou à des commandes inexistants et de contradictions, et propose des modifications qu'il n'applique qu'à votre demande.
- **Compaction** : une section `# Compact instructions` dans le `CLAUDE.md` à la racine du projet indique ce qu'il faut préserver quand la conversation est résumée avec `/compact` (voir le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte)).

### 7.3 Exemple 1 : plugin WordPress

```markdown
# WP Access Control Block

## Description
Plugin WordPress qui ajoute un bloc Gutenberg pour contrôler
la visibilité des contenus selon l'état de connexion de l'utilisateur.

## Stack
- PHP 8.1+
- WordPress 6.0+
- JavaScript avec @wordpress/scripts (JSX)
- SCSS avec la méthodologie BEM

## Conventions
- Commentaires dans le code : **italien**
- README et documentation utilisateur : **anglais**
- Nommage PHP : PSR-12, namespace `Mavida\WPAccessControl\`
- Nommage JS : camelCase, composants React en PascalCase
- CSS : BEM strict (`.block__element--modifier`)

## Commandes
- Build : `npm run build`
- Dev watch : `npm run start`
- Lint PHP : `composer lint`
- Lint JS : `npm run lint:js`
- Tests PHP : `composer test`

## Structure
- `src/` — sources JS/SCSS (JSX, SCSS)
- `build/` — sortie compilée (ne pas toucher à la main)
- `includes/` — logique PHP côté serveur
- `block.json` — manifeste du bloc

## Règles intangibles
- NE PAS utiliser jQuery dans les nouveaux composants
- NE PAS committer de fichiers dans `build/`
- Chaque hook PHP doit vérifier un nonce
- Les render callbacks côté serveur doivent être **échappés** avec les fonctions WP
```

### 7.4 Exemple 2 : projet Node/TypeScript générique

```markdown
# API Analytics Service

## Description
Microservice REST pour collecter et agréger des événements d'analytics.

## Stack
- Node.js 22 LTS
- TypeScript 5.4 (strict mode)
- Fastify 4
- PostgreSQL 16 + Prisma ORM
- Vitest pour les tests

## Conventions
- Tous les types exportés doivent se trouver dans `src/types/`
- Schémas Zod pour la validation des entrées (ne jamais faire confiance au client)
- Commentaires JSDoc pour toutes les fonctions publiques
- Pas de `any`, utiliser `unknown` et le narrowing

## Commandes
- Dev : `pnpm dev`
- Build : `pnpm build`
- Test : `pnpm test`
- Couverture de tests : `pnpm test:coverage`
- Migrations DB : `pnpm prisma migrate dev`

## Architecture
- `src/routes/` — endpoints HTTP
- `src/services/` — logique métier
- `src/repositories/` — accès aux données
- `src/schemas/` — validation Zod

## Règles intangibles
- NE PAS importer directement le client Prisma dans `routes/` — passer par `repositories/`
- Chaque endpoint doit avoir un schéma Zod pour body/params/query
- Tests obligatoires pour chaque nouveau service
```

### 7.5 CLAUDE.md hiérarchique

Claude Code ne lit pas un seul `CLAUDE.md` : il en lit **plusieurs**, dans l'ordre, du général au particulier. Les fichiers trouvés sont **concaténés** dans le contexte et ne s'écrasent pas les uns les autres : les plus spécifiques arrivent après, donc Claude les lit en dernier, mais face à des instructions contradictoires la documentation prévient qu'il peut en choisir une de façon arbitraire, et c'est pour cela qu'il vaut mieux les garder cohérents. La hiérarchie complète, dans l'ordre de chargement, est la suivante :

1. le fichier de **managed policy** : `/Library/Application Support/ClaudeCode/CLAUDE.md` sous macOS, `/etc/claude-code/CLAUDE.md` sous Linux et WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` sous Windows ; il est distribué par la DSI, vaut pour tous les utilisateurs de la machine et ne peut pas être exclu
2. `~/.claude/CLAUDE.md` : **règles globales de l'utilisateur**
3. `<monorepo-root>/CLAUDE.md` : **règles du monorepo**
4. `<project>/CLAUDE.md` ou `<project>/.claude/CLAUDE.md` : **règles du projet**, partagées avec l'équipe via git
5. `<project>/CLAUDE.local.md` : **préférences personnelles sur le projet** (voir la section 7.13)

Concrètement, au démarrage Claude Code charge les `CLAUDE.md` et les `CLAUDE.local.md` du répertoire de travail et de tous ceux qui le précèdent, ordonnés de la racine du système de fichiers vers le bas ; dans chaque répertoire, `CLAUDE.local.md` est ajouté après `CLAUDE.md`. Les fichiers qui se trouvent dans les **sous-répertoires** du répertoire de travail, en revanche, ne sont pas chargés au démarrage : ils sont chargés **à la demande**, quand Claude lit un fichier dans ce sous-répertoire. Pour vérifier ce qui a vraiment été chargé, `/context` suffit, à l'entrée **Memory files**.

#### Les règles globales de l'utilisateur (`~/.claude/CLAUDE.md`)

C'est votre fichier personnel, valable sur **tous les projets** que vous ouvrez depuis cette machine. Vous le trouvez dans :

- **Linux/macOS** : `~/.claude/CLAUDE.md`
- **Windows** : `C:\Users\<votre-utilisateur>\.claude\CLAUDE.md`

Vous y mettez vos **préférences transversales** : langue des commentaires, style des réponses, outils que vous utilisez toujours, choses à ne jamais faire quel que soit le projet. C'est le bon endroit pour « j'écris les commentaires en italien » ou « ne me propose jamais de solution avec jQuery s'il existe une alternative vanilla ».

#### Qu'est-ce qu'un monorepo

Un **monorepo** est un dépôt Git unique qui contient **plusieurs projets liés** au lieu d'en avoir un par projet. C'est très courant dans le développement moderne : une entreprise qui maintient ensemble plusieurs plugins WordPress, ou une équipe qui garde dans le même dépôt une API, un frontend et une bibliothèque partagée.

Une structure typique :

```
my-monorepo/
├── CLAUDE.md                    ← règles communes à tous les sous-projets
├── plugins/
│   ├── access-control/
│   │   └── CLAUDE.md            ← règles propres à ce plugin
│   └── analytics/
│       └── CLAUDE.md            ← règles propres à ce plugin
└── shared/
    └── utils/
```

Le `CLAUDE.md` au niveau du monorepo capture ce qui est **commun** : conventions de nommage, stack de base, commandes de build orchestrées. Les `CLAUDE.md` des projets individuels couvrent les **spécificités** : des règles qui ne valent que pour ce sous-projet.

#### Les différences avec un projet unique

Quand vous travaillez sur un projet isolé (hors monorepo), la hiérarchie se réduit à deux niveaux, règles utilisateur plus règles projet, et le `CLAUDE.md` du projet contient tout ce qui, dans un monorepo, serait réparti sur deux fichiers. Il n'y a rien de mal à cela : la hiérarchie existe pour éviter la duplication, pas pour être obligatoire.

#### Exemple pratique à trois niveaux

Supposons que vous développiez des plugins WordPress et que vous gardiez votre travail dans un monorepo.

**`~/.claude/CLAUDE.md`**, avec les préférences personnelles valables partout :

```markdown
# Préférences personnelles

- Commentaires dans le code : italien
- Réponses : concises, va droit au but, pas de préambule
- Quand tu proposes du code PHP, suis toujours PSR-12
- Ne propose pas de solution avec jQuery s'il existe une alternative vanilla JS
- Avant toute grosse modification structurelle, demande confirmation
```

**`<monorepo-root>/CLAUDE.md`**, avec les règles communes à tous les plugins du monorepo :

```markdown
# Monorepo de plugins WordPress

## Stack commune
- PHP 8.1+, WordPress 6.4+
- Build avec @wordpress/scripts (npm)
- Tests avec PHPUnit + WP Test Suite

## Conventions communes
- Namespace racine : `MyCompany\`
- Tous les plugins sont préfixés `mc-` (ex. `mc-access-control`)
- Les fichiers de traduction vivent dans `<plugin>/languages/`

## Commandes orchestrées
- Build de tous les plugins : `npm run build:all`
- Tests de tous les plugins : `composer test:all`

## Règles intangibles
- Chaque hook doit vérifier nonce et capability
- Aucune sortie non échappée : utiliser `esc_html`, `esc_attr`, `wp_kses_post`
```

**`<monorepo-root>/plugins/access-control/CLAUDE.md`**, avec les règles valables uniquement pour ce plugin :

```markdown
# Plugin : Access Control

## Description
Bloc Gutenberg pour contrôler la visibilité des contenus
selon l'état de connexion de l'utilisateur.

## Spécificités
- Nom du bloc : `mycompany/access-control`
- Rendu côté serveur via `render_callback` (pas de JS en frontend)
- Les règles de visibilité sont dans `includes/Visibility/Rules.php`

## Ce qu'il NE faut PAS toucher
- Ne pas modifier `block.json` sans régénérer l'asset manifest
- Les filtres `mc_access_control_can_view` sont une API publique : pas de breaking change
```

Quand vous ouvrez Claude Code dans `plugins/access-control/`, il voit les trois niveaux combinés : vos préférences + les conventions du monorepo + les spécificités du plugin. Vous écrivez chaque règle **une seule fois, au bon niveau**, et vous la réutilisez automatiquement partout où elle a un sens.

#### Exclure des fichiers précis avec `claudeMdExcludes`

Dans un très grand monorepo, il peut arriver que les `CLAUDE.md` d'autres équipes, présents dans les répertoires supérieurs, contiennent des instructions sans rapport avec votre travail. Le réglage `claudeMdExcludes` permet de les sauter en indiquant des chemins ou des patterns glob, comparés au chemin absolu des fichiers ; il vaut mieux le placer dans `.claude/settings.local.json`, pour que l'exclusion reste locale à votre machine :

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

La clé peut être configurée à n'importe quel niveau (utilisateur, projet, local ou managed policy) et les tableaux des différents niveaux s'additionnent. Le seul fichier qui ne peut pas être exclu est le `CLAUDE.md` de managed policy.

#### Importer des fichiers avec la syntaxe `@path`

Un `CLAUDE.md` peut inclure d'autres fichiers avec la syntaxe `@chemin/du/fichier` : les fichiers importés sont développés et chargés dans le contexte au démarrage, avec le `CLAUDE.md` qui les appelle. Les règles, vérifiées sur la documentation au 1er octobre 2026, sont les suivantes :

- les chemins relatifs et absolus sont acceptés, et les relatifs se résolvent par rapport au **fichier qui contient l'import**, pas au répertoire de travail ;
- un fichier importé peut en importer d'autres, jusqu'à une profondeur maximale de **quatre niveaux** ;
- un chemin contenant des espaces exige une barre oblique inverse avant chaque espace (`@Design\ Docs/api.md`), tandis qu'un chemin entre guillemets n'est pas importé du tout ;
- les imports dans les code spans et les blocs de code sont ignorés, donc pour citer un chemin sans l'importer il suffit de l'entourer de backticks ;
- un import dans un fichier de projet qui pointe **hors du répertoire de travail**, par exemple dans le home, est considéré comme externe : la première fois, Claude Code affiche une fenêtre d'approbation avec la liste des fichiers et, si vous refusez, les imports restent désactivés sans que la demande revienne. Cette protection existe parce que les fichiers d'un projet partagé peuvent avoir été commités par d'autres ; les imports dans les fichiers utilisateur, comme `~/.claude/CLAUDE.md` et `~/.claude/rules/`, sont en revanche chargés sans confirmation.

```markdown
Vue d'ensemble du projet dans @README.md, commandes npm dans @package.json.

# Instructions supplémentaires
- Flux git : @docs/git-instructions.md
```

Un avertissement important : les imports **organisent** un fichier long mais **n'en réduisent pas le coût en contexte**, parce que les fichiers importés sont eux aussi chargés au démarrage. Si l'objectif est d'économiser des tokens, le bon outil est celui des règles avec `paths:` décrites ci-dessous. Un usage typique des imports est le partage des instructions avec d'autres harness : un `CLAUDE.md` qui contient `@AGENTS.md`, suivi des seules instructions propres à Claude, permet de maintenir un fichier unique commun à tous les outils (voir le [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code)).

#### Règles modulaires : `.claude/rules/` et `~/.claude/rules/`

Dans les projets plus grands, les instructions peuvent être découpées en plusieurs fichiers Markdown dans `.claude/rules/`, un sujet par fichier (`testing.md`, `api-design.md`) ; le dossier est exploré récursivement, on peut donc l'organiser en sous-dossiers comme `frontend/` ou `backend/`. Une règle sans frontmatter est chargée au démarrage avec la même priorité que `.claude/CLAUDE.md`. Avec le champ `paths:` dans le frontmatter YAML, en revanche, la règle devient **conditionnelle** : elle n'entre dans le contexte que lorsque Claude lit un fichier qui correspond à l'un des patterns glob indiqués.

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# Règles pour les API

- Chaque endpoint valide son entrée
- Utiliser le format standard des réponses d'erreur
```

`paths` est le seul champ du frontmatter que Claude Code lit dans une règle (les autres sont ignorés sans erreur), il accepte une liste YAML ou une chaîne séparée par des virgules et prend en charge les accolades pour indiquer plusieurs extensions dans un seul pattern (`src/**/*.{ts,tsx}`). C'est l'outil le plus efficace pour garder le `CLAUDE.md` principal léger, parce que les instructions qui ne concernent qu'une partie de la base de code ne pèsent pas sur les sessions qui n'y touchent pas.

Les règles personnelles valables sur tous les projets de la machine vont dans `~/.claude/rules/`. Claude Code les charge avant celles du projet, qui apparaissent donc plus loin dans le contexte, mais aucun des deux ensembles ne prévaut sur l'autre : si une règle utilisateur et une règle de projet se contredisent, Claude peut suivre l'une ou l'autre. Le dossier de projet prend aussi en charge les liens symboliques, utiles pour partager un ensemble de règles entre plusieurs dépôts ; un lien qui pointe hors du répertoire de travail, cependant, est traité comme un import externe et les règles liées ne se chargent qu'après l'approbation des imports externes du projet, si bien que la voie la plus simple pour les règles personnelles reste `~/.claude/rules/`.

### 7.6 La leçon de Karpathy et les quatre règles de Forrest Chang

Le 26 janvier 2026, Andrej Karpathy, cofondateur d'OpenAI et ancien directeur de l'IA chez Tesla, a publié sur X [un fil](https://x.com/karpathy/status/2015883857489522876) destiné à devenir l'un des textes les plus cités de l'année dans la communauté des outils agentiques. Il y racontait être passé, en quelques semaines, d'un flux de travail composé à 80 % d'écriture manuelle et à 20 % d'agents à un flux exactement inverse, et qualifiait ce changement de *"easily the biggest change to my basic coding workflow in 2 decades of programming"*. La valeur du fil, pourtant, ne tient pas à l'enthousiasme, dont Karpathy ne manque pas depuis des années, mais à la lucidité du diagnostic : les erreurs des modèles ne sont plus des erreurs de syntaxe, mais *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*, des erreurs conceptuelles subtiles du genre de celles que commettrait un développeur junior pressé.

#### Le diagnostic : trois défauts récurrents

Le diagnostic identifie trois défauts récurrents que quiconque a utilisé Claude Code pendant plus d'une semaine reconnaîtra au premier coup d'œil. Le premier est celui des **hypothèses silencieuses** : les modèles décident quelque chose à votre place et continuent sans le vérifier (*"they make wrong assumptions on your behalf and just run along with them without checking"*), ils ne gèrent pas leur propre confusion, ne demandent pas d'éclaircissements et ne font pas remonter les incohérences qu'ils rencontrent. Le deuxième est l'**over-engineering chronique** : ils compliquent le code et les API, gonflent les abstractions et ne nettoient pas le code mort qu'ils ont eux-mêmes généré. Le troisième est la tendance à **modifier ou supprimer du code et des commentaires « qui ne leur plaisent pas »** comme effet secondaire d'une intervention demandée ailleurs. Le conseil opérationnel le plus cité du fil, qui renverse la façon habituelle d'écrire des prompts, tient en une phrase : *"Don't tell it what to do, give it success criteria and watch it go"*, autrement dit ne lui dites pas quoi faire, donnez-lui des critères de succès vérifiables et laissez-le itérer jusqu'à ce qu'il les satisfasse.

#### Le fichier de Forrest Chang et les quatre règles

Le lendemain, le 27 janvier 2026, le développeur connu sur GitHub sous le nom de **Forrest Chang** (de son vrai nom Jiayuan Zhang, fondateur de la startup Multica) a transformé ce diagnostic en thérapie : un seul fichier `CLAUDE.md` de 65 lignes, sans une ligne de code exécutable, publié dans le dépôt [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Le fichier codifie les observations de Karpathy en quatre règles de comportement que Claude Code lit au démarrage de chaque session, et il est devenu l'un des dépôts à la croissance la plus rapide de l'histoire de GitHub : environ 5 800 étoiles le premier jour et environ 227 000 fin octobre 2026, neuf mois après sa publication. Une précision s'impose, puisque la moitié d'internet l'appelle « le CLAUDE.md de Karpathy » : Karpathy a identifié les problèmes, mais le fichier, c'est Chang qui l'a écrit, et Karpathy ne l'a jamais publiquement approuvé.

Les quatre règles, avec les formules originales du fichier :

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*) : déclarer explicitement ses hypothèses, présenter les interprétations alternatives au lieu d'en choisir une en silence, s'arrêter et demander quand quelque chose n'est pas clair.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*) : le minimum de code qui résout le problème, aucune fonctionnalité non demandée, aucune abstraction pour du code utilisé une seule fois ; si deux cents lignes pouvaient en faire cinquante, on les réécrit.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*) : ne toucher qu'à ce qui est nécessaire, pas de refactoring au passage, retirer les imports et les fonctions rendus orphelins par ses propres modifications mais pas le code mort préexistant.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*) : transformer les demandes vagues en objectifs vérifiables, de sorte que « ajoute la validation » devient « écris les tests pour les entrées invalides, puis fais-les passer ».

Si j'en parle dans ce chapitre, c'est que le fichier de Chang est l'exemple le plus réussi de `CLAUDE.md` conçu comme **document de contraintes** plutôt que comme description du projet : il n'explique rien au modèle, il interrompt ses comportements par défaut avant qu'ils ne fassent des dégâts. Sa force tient à sa brièveté, parce que 65 lignes entrent dans n'importe quelle fenêtre de contexte pour un coût négligeable, là où l'accumulation indiscriminée de règles produit la dilution dont je parle au [chapitre 8](08-contexte.md#8-la-gestion-du-contexte). La bonne façon de l'utiliser n'est pas de l'installer et de l'oublier, mais de le traiter comme un squelette à adapter aux conventions de son propre projet, à côté des sections descriptives vues en 7.2 et non à leur place : les quatre règles gouvernent la *manière* dont l'agent travaille, tandis que stack, commandes et architecture restent des informations que vous seul pouvez fournir.

#### Deux remarques de méthode

Deux remarques de méthode, dans l'esprit anti-hype de ce guide. La première : autour du fichier circulent des chiffres viraux sans méthodologie ni source primaire, comme la prétendue réduction des « erreurs de 40 % à 3 % » ; la règle appliquée à Caveman dans la section 10.3.5 vaut ici aussi, à savoir que les benchmarks sans méthode se laissent de côté, parce que la valeur documentée du fichier tient à sa diffusion et à la qualité de sa synthèse, pas à des pourcentages miraculeux. La seconde : un `CLAUDE.md`, aussi bien écrit soit-il, atténue des tendances qui naissent au niveau de l'entraînement du modèle mais ne les élimine pas ; les quatre règles réduisent la fréquence des comportements indésirables, elles ne suppriment pas le besoin de relire ce que l'agent produit.

Il y a enfin un fil qui relie cette histoire à une intuition plus ancienne de Karpathy lui-même. Dès [mars 2025](https://x.com/karpathy/status/1899876370492383450), il observait que presque toute la documentation technique est encore écrite pour des humains qui cliquent entre des pages HTML, alors que *"99.9% of attention is about to be LLM attention"*, et proposait que chaque projet expose un seul fichier Markdown conçu pour entrer dans la fenêtre de contexte d'un modèle. Le `CLAUDE.md` que vous avez appris à écrire dans ce chapitre est exactement cette idée devenue pratique quotidienne : une documentation conçue pour le lecteur qui la consommera vraiment, c'est-à-dire l'agent.

`CLAUDE.md` est la moitié **statique** de la mémoire persistante de Claude Code : vous l'écrivez et elle contient les règles. Il existe cependant aussi une moitié **dynamique** que Claude alimente lui-même au fil du temps : l'Auto Memory, introduite dans la v2.1.32, gérable avec `/memory` depuis la v2.1.59 et traitée dans la seconde partie de ce chapitre.

---

### 7.7 Auto Memory : ce que c'est et ce qui change

L'idée est simple : sans mémoire persistante, chaque session part de zéro, et la correction que vous donnez aujourd'hui devra être répétée demain. Auto Memory, le **journal d'apprentissage** qui accompagne le contrat statique de `CLAUDE.md`, ferme cette boucle : quand l'une de vos corrections se répète, Claude note de lui-même la règle et la réapplique dans les sessions suivantes.

Claude n'enregistre pas quelque chose à chaque session : il décide selon un critère interne, à savoir si l'information sera utile dans de futures conversations. La documentation, au 1er octobre 2026, distingue quatre types de mémoires, enregistrés dans le champ `type` du frontmatter de chaque fichier :

- `user` : votre rôle, vos compétences et vos préférences de travail ;
- `feedback` : les corrections que vous donnez à Claude et les approches que vous confirmez ;
- `project` : le travail en cours, les échéances et les décisions que Claude ne peut pas déduire du code ou de l'historique git ;
- `reference` : où trouver des informations extérieures au projet, comme un issue tracker ou un tableau de bord.

Il est tout aussi utile de savoir ce qui n'est **pas** enregistré : tout ce que Claude peut déduire de la base de code, comme l'architecture, les chemins des fichiers et les corrections de bugs, et tout ce qui est déjà écrit dans vos `CLAUDE.md`. Si vous voulez qu'il retienne quelque chose de précis, vous pouvez aussi le demander explicitement (« souviens-toi que les tests des API exigent une instance Redis locale ») : la note va dans Auto Memory, tandis que pour l'ajouter à `CLAUDE.md` vous devez le demander expressément ou modifier le fichier vous-même. En pratique, le mécanisme fonctionne mieux sur les patterns récurrents que sur les occurrences isolées.

> **Exemple concret.** Vous travaillez sur une base de code PHP qui utilise `snake_case` pour les noms de fonction, alors que Claude propose au départ `camelCase` (le défaut à la JavaScript). Vous corrigez une fois, deux fois, trois fois, et Auto Memory note la convention du projet ; à la quatrième session, avant même que vous n'ouvriez la bouche, Claude propose déjà `snake_case` et la correction explicite n'est plus nécessaire : le modèle a appris.

### 7.8 Prérequis et activation

- **Version minimale** : Claude Code 2.1.59. Vérifiez avec `claude --version` et mettez à jour si nécessaire.
- **État par défaut** : **active**, vous n'avez rien à faire pour l'activer.
- **Commande de gestion** : `/memory` liste les fichiers `CLAUDE.md`, `CLAUDE.local.md` et les autres emplacements de mémoire des scopes utilisateur et projet, y compris les fichiers pas encore créés (en sélectionner un le crée), permet d'activer ou de désactiver Auto Memory et ouvre le dossier des mémoires dans l'éditeur. Pour savoir quels fichiers ont effectivement été chargés dans la session en cours, la bonne commande est `/context`.
- **Désactivation persistante** : l'interrupteur de `/memory` enregistre la clé `autoMemoryEnabled` dans les réglages utilisateur (`~/.claude/settings.json`) ; pour éteindre la fonction dans un seul projet, il suffit de définir la même clé dans les settings de ce projet :

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Désactivation par variable d'environnement** : la variable `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` éteint la fonctionnalité pour la session en cours, ce qui est utile en CI/CD ou dans des sessions ponctuelles ; avec la valeur `0`, au contraire, elle la force active même quand `autoMemoryEnabled: false` ou le mode `--bare` la désactiveraient. Attention à la sémantique, qui est l'inverse de ce que le nom laisse entendre : `0` ne signifie pas « ne pas désactiver » mais « forcer l'activation », il ne faut donc la définir que lorsque vous voulez vraiment passer outre les réglages.
- **Déplacer le dossier** : le réglage `autoMemoryDirectory` vous permet d'enregistrer les mémoires dans un chemin personnalisé, par exemple un répertoire synchronisé avec un autre appareil via le cloud ou un emplacement chiffré. Il est lu depuis n'importe quel scope (utilisateur, projet, local, policy ou `--settings`) et accepte un chemin absolu ou commençant par `~/` ; quand il vient des settings d'un dépôt, Claude Code l'applique avec la même règle de workspace trust que celle prévue pour les hooks.

### 7.9 Où vivent les mémoires

Chemins standard :

- **Linux/macOS** : `~/.claude/projects/<project>/memory/`
- **Windows** : `C:\Users\<votre-utilisateur>\.claude\projects\<project>\memory\`

Le segment `<project>` est dérivé du **dépôt Git** : tous les worktrees et sous-répertoires d'un même dépôt partagent le même répertoire de mémoire. Hors d'un dépôt Git, c'est la racine du répertoire de travail qui est utilisée. Attention toutefois : la dérivation ne passe pas par l'URL du remote mais par l'identité locale du dépôt, donc deux clones séparés du même projet à des chemins différents conservent des mémoires distinctes. S'il vous faut une mémoire partagée entre plusieurs copies, vous pouvez les faire pointer vers le même dossier avec la clé `autoMemoryDirectory` dans `settings.json` ; la mémoire reste de toute façon locale à la machine et n'est pas synchronisée entre ordinateurs ou environnements cloud.

Depuis la v2.1.234, en outre, la variable d'environnement `CLAUDE_CODE_PROJECT_DIR_NAME`, définie à côté de `CLAUDE_CONFIG_DIR`, fixe le nom du dossier `<project>` indépendamment du dépôt dans lequel vous lancez Claude, de sorte que tous les projets démarrés avec ce répertoire de configuration partagent une mémoire unique. Les mémoires, enfin, sont exclues du nettoyage périodique des transcripts réglé par `cleanupPeriodDays` : elles restent tant que vous ou Claude ne les modifiez ni ne les supprimez.

### 7.10 Anatomie du dossier de mémoire

Dans `memory/` il n'y a pas un fichier unique, mais un **index** accompagné d'un **fichier par mémoire** (les topic files).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← index (une ligne par mémoire)
├── user_role.md           ← une mémoire
├── feedback_testing.md    ← une mémoire
└── ...                    ← autres topic files créés par Claude
```

- **`MEMORY.md`** est l'index. Il est chargé **à chaque session**, mais avec un double plafond : les **200 premières lignes** ou les **25 premiers Ko**, selon le seuil atteint en premier ; tout ce qui se trouve au-delà n'entre pas dans le contexte au démarrage. C'est Claude lui-même qui garde l'index concis, en déplaçant les notes de détail dans les topic files : quand le fichier s'approche de l'une des limites, Claude Code lui rappelle de le raccourcir (une ligne par entrée, entrées obsolètes fusionnées ou supprimées), et s'il la dépasse, l'écriture réussit quand même, mais Claude reçoit une erreur qui lui demande de réécrire l'index, parce que la partie excédentaire serait perdue au chargement suivant.
- Les **topic files** (`user_role.md`, `feedback_testing.md`, etc.) ne sont pas chargés au démarrage : Claude les lit **à la demande**, avec les outils habituels pour les fichiers, quand il a besoin de l'information. Ils peuvent être arbitrairement longs sans saturer le contexte de la session.

Depuis la v2.1.214, quand Claude écrit une mémoire qui commence par un frontmatter YAML, Claude Code y enregistre l'heure de l'écriture dans le champ `modified` (un horodatage ISO 8601), de sorte que vous comme Claude pouvez évaluer la fraîcheur d'une information ; le champ est ajouté à l'écriture suivante également aux fichiers créés avec des versions précédentes, mais jamais à un fichier sans frontmatter.

C'est la **différence technique clé par rapport à CLAUDE.md**, qui est au contraire toujours lu en entier (jusqu'à 4 Mio ; un fichier plus gros est ignoré). Auto Memory est conçue pour **passer à l'échelle** : vous pouvez accumuler des connaissances au fil du temps sans les payer en tokens à chaque session.

### 7.11 Auto Memory et subagents

Les subagents (voir le chapitre 12) ne reçoivent pas l'Auto Memory de la session principale, à l'exception des forks, qui héritent de la conversation du parent. Ils peuvent toutefois tenir une mémoire **propre**, séparée de celle de la session principale, activée avec le champ `memory` dans le frontmatter de leur définition ; la valeur fixe le scope et donc le dossier :

- `user` : `~/.claude/agent-memory/<nom-agent>/`, pour ce que le subagent doit retenir sur tous les projets ;
- `project` : `.claude/agent-memory/<nom-agent>/`, pour une connaissance propre au projet et partageable via git ;
- `local` : `.claude/agent-memory-local/<nom-agent>/`, pour une connaissance propre au projet à ne pas versionner.

Avec la mémoire active, le system prompt du subagent inclut les instructions pour la gérer et les 200 premières lignes (ou 25 Ko) de son `MEMORY.md`, et les outils Read, Write et Edit sont activés automatiquement. C'est une possibilité pensée pour les subagents spécialisés qui exécutent des tâches récurrentes, par exemple un agent de revue de code qui apprend au fil du temps le style de revue préféré, sans polluer la mémoire du travail général. Si Auto Memory est éteinte, le champ `memory` n'a aucun effet. Un champ voisin, mais de sens opposé, est `omitClaudeMd` (depuis la v2.1.271) : mis à `true`, il démarre le subagent sans les `CLAUDE.md` utilisateur, de projet et locaux (ceux de managed policy restent), et il est utile quand tout ce dont il a besoin arrive par le prompt de délégation.

### 7.12 Quand la désactiver

Les fichiers d'Auto Memory restent sur votre ordinateur et ne sont pas synchronisés entre machines (voir la [section 7.9](#79-où-vivent-les-mémoires)) ; leur contenu, cependant, quand il est chargé dans une session, entre dans le contexte et voyage vers l'API avec le reste de la conversation, comme n'importe quel prompt. L'éventuel usage des données pour l'entraînement ne dépend pas d'Auto Memory mais des conditions de votre compte : pour les abonnements Free, Pro et Max, c'est le réglage de confidentialité du compte qui décide, tandis que pour les offres commerciales (Team, Enterprise, API et plateformes tierces) Anthropic déclare ne pas entraîner ses modèles génératifs sur le code et les prompts envoyés à Claude Code, sauf adhésion explicite à des programmes comme le Development Partner Program (page *Data usage* de la documentation, au 1er octobre 2026). La désactivation est donc surtout une question de **contrôle local** dans des scénarios précis :

- **Base de code avec des données sensibles** : si des fragments de données réelles apparaissent dans le chat (PII, secrets, données cliniques), vous préférez n'en laisser aucune trace, même dans un fichier local qui pourrait être copié pour une sauvegarde, synchronisé ailleurs ou lu par quelqu'un qui a un accès physique à la machine.
- **Projets réglementés** : dans la santé, la finance ou sous le RGPD, certaines politiques d'entreprise interdisent toute forme de mémoire persistante en dehors des systèmes contrôlés. Désactiver Auto Memory est le choix sûr pour rester conforme.
- **Sessions exploratoires** : vous expérimentez une approche que vous abandonnerez probablement et vous ne voulez pas que Claude apprenne des patterns d'une solution transitoire pour vous les reproposer plus tard comme s'il s'agissait de règles établies.

Dans le doute, partez avec la fonction active et désactivez-la par session ou par projet quand c'est nécessaire.

### 7.13 CLAUDE.md ou Auto Memory : quoi utiliser et quand

| **Aspect** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Qui l'écrit | Vous | Claude |
| Ce qu'il contient | Instructions et règles | Apprentissages et patterns apparus en travaillant |
| Scope | Projet, utilisateur, organisation | Par dépôt (un seul dossier, partagé entre les worktrees) |
| Chargé en session | Toujours, en entier (ceux des sous-répertoires à la demande) | `MEMORY.md` toujours (200 premières lignes ou 25 Ko), topic files à la demande |
| Contenu typique | Stack, conventions, commandes, règles intangibles | Commandes de build récurrentes, nuances de style, erreurs déjà corrigées |

**Pattern recommandé** : utilisez `CLAUDE.md` pour les **règles intangibles**, c'est-à-dire les choses que vous ne voulez pas renégocier à chaque fois, et laissez à Auto Memory les **nuances** qui émergent en travaillant. Si vous constatez qu'une mémoire apprise est importante et stable, **promouvez-la** en la transférant à la main dans `CLAUDE.md`. À partir de ce moment, c'est une règle contractuelle, et plus seulement une observation que Claude pourrait oublier s'il révise le fichier.

> Pour qui connaît déjà la distinction, il existe une troisième voie complémentaire : **`CLAUDE.local.md`**, un fichier Markdown manuel comme `CLAUDE.md`, chargé à côté de lui et lu en dernier dans son répertoire. Vous l'écrivez vous-même et il est propre à votre copie locale : il est utile pour les préférences personnelles d'un développeur sur un projet partagé (URL de votre sandbox, données de test préférées, chemins d'outils locaux), sans les imposer à l'équipe. Trois précautions :
>
> - **git** : **il n'est pas exclu de git automatiquement**, il faut l'ajouter à la main au `.gitignore` (avec `CLAUDE_CODE_NEW_INIT=1`, choisir l'option personnelle de `/init` le fait pour vous) ;
> - **worktree** : si vous travaillez avec plusieurs worktrees du même dépôt, un `CLAUDE.local.md` ignoré par git n'existe que dans le worktree où vous l'avez créé, et pour partager des instructions personnelles entre worktrees il vaut mieux importer un fichier depuis le home (`@~/.claude/instructions-projet.md`) ;
> - **`AGENTS.md`** : dans un projet qui s'appuie sur `AGENTS.md`, sa seule présence fait que Claude cesse de lire `AGENTS.md`, à moins de régler **Project instructions** sur `claude-md-and-agents-md`.

**Alternative communautaire : `claude-mem`.** C'est un **plugin** Claude Code (pas une skill isolée : voir le chapitre 14 pour la distinction) qui aborde le même problème de continuité du contexte avec une approche philosophiquement opposée. Au lieu d'apprentissages déclaratifs écrits par Claude dans des fichiers Markdown lisibles, `claude-mem` enregistre automatiquement les transcripts de session, les compresse sémantiquement via l'API Anthropic et les indexe dans un stockage hybride (SQLite + FTS5 + base vectorielle Chroma). Le résultat est une mémoire automatique, interrogeable et opaque, utile si vous travaillez sur de nombreuses sessions et avez besoin d'un rappel sémantique transversal du type « a-t-on déjà résolu ça ? ». Le système est très mûr côté fonctionnalités, mais il apporte des compromis loin d'être anodins : licence **AGPL-3.0** (problématique pour les projets fermés), mainteneur unique, worker HTTP local sur le port 37777 (surface d'attaque à évaluer) et la nature binaire du stockage, qui ne se versionne pas dans git. Pour le lien vers le dépôt, voir l'Annexe B. Ce livre recommande le système natif par défaut ; `claude-mem` n'est à envisager que lorsque la recherche transversale entre sessions est un besoin concret et que les compromis sont acceptés en connaissance de cause.

---

> ← [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) | [Sommaire](README.md) | [8. La gestion du contexte](08-contexte.md) →
