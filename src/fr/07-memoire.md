# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) | [Sommaire](README.md) | [8. La gestion du contexte](08-contexte.md) →

---

## 7. Mémoire persistante : CLAUDE.md et Auto Memory

Claude Code a deux mécanismes de mémoire persistante, qui se complètent. **`CLAUDE.md`** contient les instructions que vous écrivez. **Auto Memory** contient les notes que Claude prend de lui-même pendant qu'il travaille avec vous.

La première partie du chapitre (7.1-7.6) concerne `CLAUDE.md` : comment on le génère, ce qu'il contient, comment on l'organise sur plusieurs niveaux. La seconde (7.7-7.13) concerne Auto Memory.

Le fichier `CLAUDE.md` à la racine du projet est le contrat entre vous et Claude. Claude Code le lit à chaque session, ce qui vous évite de répéter le contexte à chaque fois. C'est aussi la bonne place pour les prompts qui fonctionnent et que vous vous retrouvez à réécrire dans de nombreuses sessions (voir [chapitre 6](06-prompt-engineering.md#6-prompt-engineering-écrire-des-prompts-efficaces)).

Votre dépôt est déjà configuré pour d'autres agents avec un fichier `AGENTS.md` ? Depuis la v2.1.277, Claude Code le lit comme instructions de projet. Par défaut, il ne le fait que s'il ne trouve ni `CLAUDE.md`, ni `.claude/CLAUDE.md`, ni `CLAUDE.local.md` dans le répertoire de travail et dans ses répertoires parents. Vous pouvez changer ce comportement depuis `/config`, à l'entrée **Project instructions**, par exemple pour lire les deux fichiers. La comparaison entre les conventions des différents harness est au [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code).

### 7.1 Générer CLAUDE.md avec /init

Sur un projet sans `CLAUDE.md`, la façon la plus rapide de démarrer est `/init`. Claude analyse la structure des dossiers, les fichiers de configuration (`package.json`, `composer.json`, `requirements.txt`), le README et les tests. Puis il génère une ébauche avec la stack, les commandes principales et les conventions.

```bash
# Depuis la racine du projet
claude
> /init
```

L'ébauche doit toujours être relue et complétée à la main, pour deux raisons :

- Claude peut se tromper sur les conventions quand le code n'est pas uniforme (par ex. la moitié du projet en camelCase, l'autre moitié en snake_case) ;
- certaines règles ne sont pas écrites dans le code et Claude ne peut pas les deviner : « ici, on n'utilise pas jQuery », « chaque endpoint doit avoir un schéma Zod », « les tests touchent la vraie base de données, jamais de mock ».

Si un `CLAUDE.md` existe déjà, `/init` ne l'écrase pas mais propose des améliorations.

Avec la variable d'environnement `CLAUDE_CODE_NEW_INIT=1`, la commande devient un parcours interactif. Elle vous demande quels éléments préparer (`CLAUDE.md`, skills, hooks), explore la base de code avec un subagent et pose des questions sur ce qui manque. Avant d'écrire le moindre fichier, elle vous montre une proposition à relire.

`/init` lit aussi les instructions d'autres outils :

- les règles de Cursor (`.cursor/rules/` ou `.cursorrules`) ;
- celles de Copilot (`.github/copilot-instructions.md`) ;
- avec la variable définie, également `AGENTS.md` et les règles de Devin Desktop, l'ex-Windsurf (`.devin/rules/`, `.windsurf/rules/` ou `.windsurfrules`), et de Cline (`.clinerules`).

Pour une migration plus large, il y a `/import`. Elle copie une seule fois les fichiers d'instructions comme `AGENTS.md` à la fin du `CLAUDE.md` correspondant, et emporte aussi les serveurs MCP, les commandes, les subagents et les skills.

### 7.2 Que mettre dans CLAUDE.md

Une bonne structure comprend :

1. **Description du projet** : ce que c'est, à qui il sert
2. **Stack technique** : langages, frameworks, versions
3. **Conventions de code** : nommage, patterns, style des commentaires
4. **Commandes principales** : build, test, lint, déploiement
5. **Architecture de haut niveau** : dossiers clés, flux de données
6. **Ce qu'il NE faut PAS faire** : anti-patterns, règles intangibles

Quand faut-il ajouter une ligne ? La documentation officielle indique quatre cas :

- Claude commet la même erreur une deuxième fois ;
- une revue de code trouve quelque chose que Claude aurait dû savoir ;
- vous répétez dans le chat une correction déjà donnée à la session précédente ;
- un nouveau collègue aurait besoin de la même information.

Autres conseils, vérifiés au 22 décembre 2026 :

- **Longueur** : restez sous les 200 lignes par fichier. Les fichiers plus longs consomment du contexte et Claude les suit moins bien. Les procédures en plusieurs étapes vont dans une skill. Les règles qui ne valent que pour une partie de la base de code vont dans une règle avec `paths:` (voir [section 7.5](#75-claudemd-hiérarchique)).
- **Commentaires HTML** : Claude Code retire les commentaires au niveau d'un bloc (`<!-- notes pour les mainteneurs -->`) avant de charger le fichier. Vous pouvez donc laisser des notes à vos collègues sans consommer de tokens. Ceux qui se trouvent dans les blocs de code restent.
- **Révision périodique** : `/doctor prompt-audit` (depuis la v2.1.283) cherche les instructions écrites pour des modèles précédents, les références à des fichiers ou à des commandes inexistants et les contradictions. Il contrôle `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, les règles, les skills, les subagents et les output styles ; depuis la v2.1.354, aussi les mémoires enregistrées. Il n'applique les modifications que si vous le lui demandez.
- **Compaction** : une section `# Compact instructions` dans le `CLAUDE.md` à la racine du projet indique ce qu'il faut conserver quand `/compact` résume la conversation (voir [chapitre 8](08-contexte.md#8-la-gestion-du-contexte)).
- **Langue** : la documentation n'en indique aucune. Je garde le mien en italien, avec les termes techniques en anglais, parce que c'est moi qui le relis.

Pensez aussi aux sessions où vous n'êtes pas là. « Si quelque chose n'est pas clair, arrête-toi et demande » fonctionne dans une session interactive. Dans un travail planifié ou en arrière-plan, personne ne répond, et Claude risque de rester bloqué. Distinguez les deux cas :

```markdown
- Si quelque chose n'est pas clair :
  - dans une session interactive, arrête-toi, indique
    ce qui te pose problème et demande ;
  - dans une session autonome (planifiée, en arrière-plan,
    sans personne devant), déclare ton hypothèse et continue,
    sauf pour les actions destructrices ou irréversibles.
```

Les sessions qui travaillent sans vous sont traitées dans la [section 15.13](15-workflows-avances.md#1513-au-delà-du-terminal-sessions-parallèles-planifiées-et-à-distance).

Pour Claude, le `CLAUDE.md` est du contexte, pas une configuration imposée. Une interdiction sans exception va dans un hook ou dans une règle de permission (chapitres 9 et 13).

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
- NE PAS commiter de fichiers dans `build/`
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

Claude Code peut lire plusieurs `CLAUDE.md`, du général au particulier. Les fichiers sont **concaténés** dans le contexte et ne s'écrasent pas : les plus spécifiques arrivent en dernier. Mais si deux instructions se contredisent, Claude peut en choisir une de façon arbitraire. Gardez-les cohérentes. L'ordre de chargement est le suivant :

1. le fichier de **managed policy** : `/Library/Application Support/ClaudeCode/CLAUDE.md` sous macOS, `/etc/claude-code/CLAUDE.md` sous Linux et WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` sous Windows ; il est distribué par le service informatique de l'entreprise, vaut pour tous les utilisateurs de la machine et ne peut pas être exclu
2. `~/.claude/CLAUDE.md` : règles globales de l'utilisateur (ou le `CLAUDE.md` du dossier indiqué par `CLAUDE_CONFIG_DIR`)
3. `<monorepo-root>/CLAUDE.md` : règles du monorepo
4. `<project>/CLAUDE.md` ou `<project>/.claude/CLAUDE.md` : règles du projet, partagées avec l'équipe via git
5. `<project>/CLAUDE.local.md` : préférences personnelles sur le projet (voir section 7.13)

Au démarrage, Claude Code charge les `CLAUDE.md` et les `CLAUDE.local.md` du répertoire de travail et de ses répertoires parents, en partant du plus haut (la racine du système de fichiers est exclue). Dans chaque répertoire, `CLAUDE.local.md` arrive après `CLAUDE.md`.

Les fichiers des **sous-répertoires**, eux, se chargent à la demande, quand Claude lit, écrit ou modifie un fichier dans ce sous-répertoire. Pour voir ce qui a été chargé au démarrage, utilisez `/context all`, à l'entrée **Memory files**.

#### Les règles globales de l'utilisateur (`~/.claude/CLAUDE.md`)

C'est votre fichier personnel et il vaut pour tous les projets que vous ouvrez depuis cette machine. Vous le trouvez dans :

- **Linux/macOS** : `~/.claude/CLAUDE.md`
- **Windows** : `C:\Users\<votre-utilisateur>\.claude\CLAUDE.md`

Il contient les préférences qui ne dépendent pas du projet : langue des commentaires, style des réponses, outils que vous utilisez toujours, choses à ne jamais faire.

Si vous réglez `CLAUDE_CONFIG_DIR` pour utiliser un autre dossier de configuration, depuis la v2.1.347 les instructions de `~/.claude` ne sont plus chargées. Pour les conserver, faites deux choses :

- écrivez `@~/.claude/CLAUDE.md` dans le `CLAUDE.md` du nouveau dossier ;
- faites de son dossier `rules` un lien symbolique vers `~/.claude/rules`.

La valeur de la variable doit être un chemin absolu, parce que Claude Code ne développe pas le tilde. Dans un alias, comme celui de la [section 2.8](02-installation.md#28-authentification), c'est le shell qui le développe.

#### Qu'est-ce qu'un monorepo

Un monorepo est un dépôt Git unique avec plusieurs projets liés. Par exemple plusieurs plugins WordPress de la même entreprise, ou une API, un frontend et une bibliothèque partagée.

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

Le `CLAUDE.md` du monorepo contient ce qui est commun : conventions de nommage, stack de base, commandes de build. Les `CLAUDE.md` de chaque projet contiennent les règles qui ne valent que là.

#### Les différences avec un projet unique

Dans un projet isolé, il y a deux niveaux, les règles de l'utilisateur et les règles du projet. Le `CLAUDE.md` du projet contient tout ce que, dans un monorepo, vous répartiriez sur deux fichiers. C'est très bien ainsi : les niveaux ne servent qu'à éviter les doublons.

#### Exemple pratique à trois niveaux

Supposons que vous développiez des plugins WordPress dans un monorepo.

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

Quand vous ouvrez Claude Code dans `plugins/access-control/`, Claude voit les trois niveaux ensemble. Vous écrivez chaque règle une seule fois, au bon niveau.

#### Exclure des fichiers précis avec `claudeMdExcludes`

Dans un très grand monorepo, les `CLAUDE.md` d'autres équipes, dans les répertoires parents, peuvent contenir des instructions inutiles pour votre travail. Avec `claudeMdExcludes`, vous les sautez en indiquant des chemins ou des patterns glob à comparer au chemin absolu des fichiers. Placez cette clé dans `.claude/settings.local.json`, pour que l'exclusion reste sur votre machine :

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

La clé fonctionne à tous les niveaux (utilisateur, projet, local ou managed policy) et les tableaux des différents niveaux s'additionnent. Le `CLAUDE.md` de managed policy ne peut pas être exclu.

#### Importer des fichiers avec la syntaxe `@path`

Un `CLAUDE.md` peut inclure d'autres fichiers avec la syntaxe `@chemin/du/fichier`. Les fichiers importés sont chargés dans le contexte au démarrage, avec le `CLAUDE.md` qui les appelle. Les règles, vérifiées sur la documentation au 22 décembre 2026, sont les suivantes :

- les chemins peuvent être relatifs ou absolus ; les relatifs partent du **fichier qui contient l'import**, pas du répertoire de travail ;
- un fichier importé peut en importer d'autres, jusqu'à **quatre niveaux** ;
- un chemin avec des espaces exige une barre oblique inverse avant chaque espace (`@Design\ Docs/api.md`) ; entre guillemets, il n'est pas importé ;
- sous Windows, les chemins s'écrivent avec la barre oblique normale (`@C:/Users/me/docs/api.md`) : avec les barres inverses, le fichier n'est pas chargé ;
- les imports dans les code spans et les blocs de code sont ignorés : pour citer un chemin sans l'importer, entourez-le de backticks.

Un import de projet qui pointe **hors du répertoire de travail**, par exemple dans le répertoire personnel, est considéré comme externe. La première fois, Claude Code vous montre la liste des fichiers et demande votre approbation. Si vous refusez, les imports restent désactivés et la demande ne revient pas. Cette protection existe parce que, dans un projet partagé, ces fichiers peuvent avoir été commités par quelqu'un d'autre. Les imports dans vos fichiers utilisateur, comme `~/.claude/CLAUDE.md` et `~/.claude/rules/`, se chargent sans confirmation.

```markdown
Vue d'ensemble du projet dans @README.md, commandes npm dans @package.json.

# Instructions supplémentaires
- Flux git : @docs/git-instructions.md
```

Attention : les imports organisent un fichier long, mais **ne réduisent pas le coût en contexte**, parce que tout est chargé au démarrage. Pour économiser des tokens, utilisez les règles avec `paths:` décrites ci-dessous.

Les imports sont pratiques pour partager les instructions avec d'autres harness. Écrivez un `CLAUDE.md` qui contient `@AGENTS.md`, suivi des seules instructions pour Claude, et entretenez un seul fichier commun (voir [chapitre 16](16-harness.md#16-les-harness-claude-code-et-les-autres-agents-de-code)).

#### Règles modulaires : `.claude/rules/` et `~/.claude/rules/`

Dans les projets plus grands, vous pouvez répartir les instructions dans plusieurs fichiers Markdown sous `.claude/rules/`, un par sujet (`testing.md`, `api-design.md`). Claude Code lit aussi les sous-dossiers, par exemple `frontend/` ou `backend/`.

Une règle sans frontmatter se charge au démarrage, avec la même priorité que `.claude/CLAUDE.md`. Avec le champ `paths:` dans le frontmatter YAML, elle devient **conditionnelle**. Elle n'entre dans le contexte que lorsque Claude lit, écrit ou modifie un fichier qui correspond à l'un des patterns glob :

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# Règles pour les API

- Chaque endpoint valide son entrée
- Utiliser le format standard des réponses d'erreur
```

`paths` est le seul champ que Claude Code lit dans une règle ; les autres sont ignorés sans erreur. Il accepte une liste YAML ou une chaîne séparée par des virgules. Avec les accolades, vous indiquez plusieurs extensions dans un seul pattern (`src/**/*.{ts,tsx}`). C'est l'outil le plus efficace pour garder court le `CLAUDE.md` principal : les instructions sur une partie de la base de code ne pèsent pas sur les autres sessions.

Les règles personnelles, valables pour tous les projets, vont dans `~/.claude/rules/`. Claude Code les charge avant celles du projet, mais aucune des deux ne prévaut. Si elles se contredisent, Claude peut suivre l'une ou l'autre.

Le dossier de projet prend en charge les liens symboliques, utiles pour partager les règles entre plusieurs dépôts. Un lien qui pointe hors du répertoire de travail est toutefois traité comme un import externe. Les règles liées ne se chargent qu'après l'approbation, et seulement si elles n'ont pas le champ `paths:`. Pour les règles personnelles, la voie la plus simple reste `~/.claude/rules/`.

### 7.6 La leçon de Karpathy et les quatre règles de Forrest Chang

Le 26 janvier 2026, Andrej Karpathy, cofondateur d'OpenAI et ancien directeur de l'IA chez Tesla, a publié sur X [un fil](https://x.com/karpathy/status/2015883857489522876) très cité. Il racontait qu'en quelques semaines son travail s'était inversé. Avant, il écrivait à la main 80 % du code et laissait 20 % aux agents ; maintenant, c'est le contraire. Il parlait de *"easily the biggest change to my basic coding workflow in 2 decades of programming"*.

La partie la plus utile est le diagnostic. Les modèles ne font plus d'erreurs de syntaxe, mais des *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*. Ils se trompent sur les concepts, comme un développeur junior pressé.

#### Le diagnostic : trois défauts récurrents

Les défauts que décrit Karpathy sont au nombre de trois :

- **Hypothèses silencieuses.** Les modèles décident à votre place et ne vérifient pas (*"they make wrong assumptions on your behalf and just run along with them without checking"*). Ils ne demandent pas d'éclaircissements et ne signalent pas les incohérences.
- **Over-engineering chronique.** Ils compliquent le code et les API, ajoutent des abstractions et ne nettoient pas le code mort qu'ils ont généré.
- **Modifications non demandées.** Ils changent ou suppriment du code et des commentaires qui « ne leur plaisent pas » pendant qu'ils travaillent sur autre chose.

Le conseil le plus cité du fil tient en une phrase : *"Don't tell it what to do, give it success criteria and watch it go"*. Donnez à Claude des critères de succès vérifiables et laissez-le itérer jusqu'à ce qu'il les satisfasse.

#### Le fichier de Forrest Chang et les quatre règles

Le lendemain, Forrest Chang (de son vrai nom Jiayuan Zhang, fondateur de la startup Multica) a transformé le diagnostic en un `CLAUDE.md` de 65 lignes. Il se trouve dans le dépôt [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), qui a recueilli environ 5 800 étoiles le premier jour et en a environ 243 000 au 22 décembre 2026. Beaucoup l'appellent « le CLAUDE.md de Karpathy », mais le fichier est de Chang. Karpathy ne l'a jamais approuvé publiquement.

Les quatre règles, avec les formules originales du fichier :

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*) : déclarer ses hypothèses, présenter les interprétations alternatives au lieu d'en choisir une en silence, s'arrêter et demander quand quelque chose n'est pas clair.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*) : aucune fonctionnalité non demandée, aucune abstraction pour du code utilisé une seule fois ; si deux cents lignes pouvaient en faire cinquante, on les réécrit.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*) : pas de refactoring au passage ; retirer les imports et les fonctions rendus orphelins par ses propres modifications, mais pas le code mort préexistant.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*) : transformer les demandes vagues en objectifs vérifiables. « Ajoute la validation » devient « écris les tests pour les entrées invalides, puis fais-les passer ».

Le fichier de Chang ne décrit pas le projet : il ne contient que des **contraintes** sur le comportement de Claude. Il est aussi court, donc il coûte très peu de contexte. Trop de règles, au contraire, se diluent les unes les autres, comme je l'explique au [chapitre 8](08-contexte.md#8-la-gestion-du-contexte).

Utilisez-le comme base à adapter à votre projet, à côté des sections descriptives vues en 7.2 et non à leur place. Les quatre règles disent *comment* travaille l'agent. La stack, les commandes et l'architecture, vous seul pouvez les fournir.

#### Deux remarques de méthode

La première concerne les chiffres. Des pourcentages sans méthodologie ni source primaire circulent sur ce fichier, comme les erreurs réduites « de 40 % à 3 % » : ignorez-les.

La seconde concerne l'efficacité. Un `CLAUDE.md` atténue des tendances qui naissent de l'entraînement du modèle, mais ne les élimine pas. Ce que l'agent produit doit de toute façon être relu.

Dès [mars 2025](https://x.com/karpathy/status/1899876370492383450), Karpathy observait que presque toute la documentation technique est écrite pour des personnes qui cliquent entre des pages HTML, alors que *"99.9% of attention is about to be LLM attention"*. Il proposait que chaque projet ait un seul fichier Markdown conçu pour la fenêtre de contexte d'un modèle. `CLAUDE.md` applique la même idée aux instructions de projet.

---

### 7.7 Auto Memory : ce que c'est et ce qui change

Sans mémoire persistante, chaque session part de zéro, et la correction que vous donnez aujourd'hui devra être répétée demain. Avec Auto Memory, Claude note les corrections qui lui seront utiles et les réapplique dans les sessions suivantes.

Claude n'enregistre pas quelque chose à chaque session : il évalue si l'information servira dans de futures conversations. La documentation, au 22 décembre 2026, distingue quatre types de mémoires, enregistrés dans le champ `type` du frontmatter de chaque fichier :

- `user` : votre rôle, vos compétences et vos préférences de travail ;
- `feedback` : les corrections que vous donnez à Claude et les approches que vous confirmez ;
- `project` : le travail en cours, les échéances et les décisions que Claude ne peut pas déduire du code ou de l'historique git ;
- `reference` : où trouver des informations extérieures au projet, comme un issue tracker ou un tableau de bord.

Claude **n'enregistre pas** ce qu'il peut déduire de la base de code, comme l'architecture, les chemins des fichiers et les corrections de bugs. Il n'enregistre pas non plus ce qui est déjà écrit dans vos `CLAUDE.md`.

Vous pouvez aussi lui demander de retenir quelque chose de précis : « souviens-toi que les tests des API exigent une instance Redis locale ». La note va dans Auto Memory. Pour l'ajouter à `CLAUDE.md`, vous devez le demander expressément ou modifier le fichier vous-même.

> **Exemple concret.** Vous travaillez sur une base de code PHP qui utilise `snake_case` pour les noms de fonction, mais Claude propose `camelCase`. Vous corrigez, et Auto Memory note la convention. À la session suivante, Claude peut proposer `snake_case` sans que vous le répétiez.

### 7.8 Prérequis et activation

- **Version minimale** : Claude Code 2.1.59. Vérifiez avec `claude --version` et mettez à jour si nécessaire.
- **État par défaut** : active, vous n'avez rien à faire.
- **Commande de gestion** : `/memory` liste `CLAUDE.md`, `CLAUDE.local.md` et les autres emplacements de mémoire, utilisateur et projet. Elle montre aussi les fichiers pas encore créés : si vous en sélectionnez un, elle le crée. De là, vous activez ou désactivez Auto Memory et vous ouvrez le dossier des mémoires. Pour savoir quels fichiers ont été chargés au démarrage, utilisez plutôt `/context all`.
- **Désactivation persistante** : l'interrupteur de `/memory` enregistre la clé `autoMemoryEnabled` dans les paramètres utilisateur (`~/.claude/settings.json`). Pour désactiver la fonction dans un seul projet, réglez la même clé dans les paramètres de ce projet :

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Désactivation par variable d'environnement** : `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` désactive la fonction pour une seule session, ce qui est utile en CI/CD. Attention à la valeur `0` : elle ne signifie pas « ne pas désactiver » mais « forcer l'activation », même quand `autoMemoryEnabled: false` la désactiverait.
- **Déplacer le dossier** : `autoMemoryDirectory` enregistre les mémoires dans un chemin de votre choix, par exemple un dossier synchronisé ou chiffré. Il accepte un chemin absolu ou commençant par `~/` et fonctionne dans n'importe quel scope (utilisateur, projet, local, policy ou `--settings`). S'il vient des paramètres d'un dépôt, la même règle de workspace trust que pour les hooks s'applique.

### 7.9 Où vivent les mémoires

Chemins standard :

- **Linux/macOS** : `~/.claude/projects/<project>/memory/`
- **Windows** : `C:\Users\<votre-utilisateur>\.claude\projects\<project>\memory\`

Le segment `<project>` vient du **dépôt Git** : tous les worktrees et les sous-répertoires du même dépôt partagent la même mémoire. Hors d'un dépôt Git, c'est la racine du répertoire de travail qui compte.

Attention : c'est le dépôt local qui compte, pas l'URL du remote. Deux clones du même projet à des chemins différents ont des mémoires distinctes. Pour les partager, faites-les pointer vers le même dossier avec `autoMemoryDirectory` dans `settings.json`. La mémoire reste de toute façon sur votre machine : elle n'est pas synchronisée entre ordinateurs ou environnements cloud.

Depuis la v2.1.234, vous pouvez aussi choisir vous-même le nom du dossier `<project>`, en réglant `CLAUDE_CODE_PROJECT_DIR_NAME` à côté de `CLAUDE_CONFIG_DIR`. Tous les projets lancés avec cette configuration partagent alors une seule mémoire. Rappelez-vous qu'avec `CLAUDE_CONFIG_DIR` les instructions de `~/.claude` ne se chargent plus (section 7.5).

Le nettoyage périodique des transcripts, réglé par `cleanupPeriodDays`, ne touche pas aux mémoires. Elles restent tant que ni vous ni Claude ne les modifiez ou ne les supprimez.

### 7.10 Anatomie du dossier de mémoire

Dans `memory/`, il y a un **index**, accompagné d'un fichier pour chaque mémoire (les fichiers thématiques).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← index (une ligne par mémoire)
├── user_role.md           ← une mémoire
├── feedback_testing.md    ← une mémoire
└── ...                    ← autres fichiers thématiques créés par Claude
```

- **`MEMORY.md`** est l'index et il est chargé à chaque session, mais seulement pour les **200 premières lignes** ou les **25 premiers Ko**, selon le seuil atteint en premier. Quand le fichier approche de la limite, Claude Code rappelle à Claude de le raccourcir : une ligne par entrée, les détails dans les fichiers thématiques, les entrées obsolètes fusionnées ou supprimées. S'il la dépasse, l'écriture réussit mais Claude reçoit une erreur qui lui demande de réécrire l'index. Depuis la v2.1.354, vous le voyez vous aussi, avec un avertissement au démarrage et une ligne dans `/status`.
- Les **fichiers thématiques** (`user_role.md`, `feedback_testing.md`, etc.) ne se chargent pas au démarrage. Claude les lit à la demande, quand il a besoin de l'information : ils peuvent donc être longs sans remplir le contexte.

Quand Claude écrit une mémoire avec un frontmatter YAML, Claude Code enregistre l'heure dans le champ `modified` (depuis la v2.1.214). Vous et Claude pouvez ainsi savoir à quel point une information est récente.

Le `CLAUDE.md`, lui, est lu en entier au démarrage (jusqu'à 4 Mio ; un fichier plus gros est ignoré). Pour les `CLAUDE.md` des sous-répertoires et les règles avec `paths:`, la limite est plus basse. Elle est de 150 000 caractères avec les modèles récents à 1M de tokens, de 40 000 avec une fenêtre de 200K. Au-delà de ce seuil, Claude ne reçoit que le début du fichier.

### 7.11 Auto Memory et subagents

Les subagents (voir chapitre 12) ne reçoivent pas l'Auto Memory de la session principale. Les forks font exception, car ils héritent de la conversation du parent. Un subagent peut toutefois avoir une mémoire **propre** : vous l'activez avec le champ `memory` dans le frontmatter de sa définition. La valeur décide du scope et du dossier :

- `user` : `~/.claude/agent-memory/<nom-agent>/`, pour ce que le subagent doit retenir sur tous les projets ;
- `project` : `.claude/agent-memory/<nom-agent>/`, pour une connaissance du projet partageable via git ;
- `local` : `.claude/agent-memory-local/<nom-agent>/`, pour une connaissance du projet à ne pas versionner.

Avec la mémoire active, le subagent reçoit les instructions pour la gérer et les 200 premières lignes (ou 25 Ko) de son `MEMORY.md`. Claude Code active aussi pour lui les outils Read, Write et Edit. C'est utile pour les tâches récurrentes : un agent de revue de code, par exemple, apprend au fil du temps le style que vous préférez. Si Auto Memory est désactivée, le champ `memory` n'a aucun effet.

Le champ `omitClaudeMd` (depuis la v2.1.271) fait l'inverse. Avec la valeur `true`, le subagent démarre sans les `CLAUDE.md` utilisateur, de projet et locaux ; ceux de managed policy restent. Il sert quand le prompt de délégation contient déjà tout.

### 7.12 Quand la désactiver

Les fichiers d'Auto Memory restent sur votre ordinateur (voir [section 7.9](#79-où-vivent-les-mémoires)). Mais quand une session les charge, leur contenu voyage vers l'API avec le reste de la conversation.

L'usage des données pour l'entraînement ne dépend pas d'Auto Memory mais de votre compte. Pour les forfaits Free, Pro, Max et Ultra, c'est le paramètre de confidentialité qui décide. Pour les offres commerciales (Team, Enterprise, API et plateformes tierces), Anthropic déclare ne pas entraîner ses modèles génératifs sur le code et les prompts envoyés à Claude Code. Ceux qui adhèrent à des programmes comme le Development Partner Program font exception (page *Data usage* de la documentation, au 22 décembre 2026).

La désactiver sert donc surtout au contrôle local, dans trois cas :

- **Base de code avec des données sensibles** : si des données réelles apparaissent dans le chat (PII, secrets, données cliniques), mieux vaut ne pas en laisser de trace dans un fichier. Il pourrait finir dans une sauvegarde ou être lu par quelqu'un qui a accès à la machine.
- **Projets réglementés** : dans la santé, la finance ou sous le RGPD, certaines politiques d'entreprise interdisent la mémoire persistante en dehors des systèmes contrôlés.
- **Sessions exploratoires** : vous essayez une approche que vous abandonnerez peut-être et vous ne voulez pas que Claude la repropose plus tard comme une règle.

Dans le doute, partez avec la fonction active et désactivez-la par session ou par projet quand il le faut.

### 7.13 CLAUDE.md ou Auto Memory : quoi utiliser et quand

| **Aspect** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Qui l'écrit | Vous | Claude |
| Ce qu'il contient | Instructions et règles | Apprentissages et patterns apparus en travaillant |
| Scope | Projet, utilisateur, organisation | Par dépôt (un seul dossier, partagé entre les worktrees) |
| Chargé en session | Toujours, en entier (ceux des sous-répertoires à la demande) | `MEMORY.md` toujours (200 premières lignes ou 25 Ko), fichiers thématiques à la demande |
| Contenu typique | Stack, conventions, commandes, règles intangibles | Commandes de build récurrentes, nuances de style, erreurs déjà corrigées |

Mettez dans `CLAUDE.md` les **règles intangibles** et laissez à Auto Memory les nuances qui apparaissent en travaillant. Si une mémoire est importante et stable, **promouvez-la** : transférez-la à la main dans `CLAUDE.md`. Il y a une raison technique. Depuis la v2.1.348, `MEMORY.md` n'est plus présenté à Claude comme des instructions à suivre à la lettre. Le CHANGELOG indique `CLAUDE.md` comme la place des règles strictes.

> Il existe aussi **`CLAUDE.local.md`**. Vous l'écrivez vous-même, comme `CLAUDE.md`, mais il ne vaut que pour votre copie locale, et Claude le lit en dernier dans son répertoire. Il sert aux préférences personnelles sur un projet partagé : URL de votre sandbox, données de test, chemins d'outils locaux. Trois précautions :
>
> - **git** : il n'est pas exclu automatiquement, ajoutez-le à la main au `.gitignore` (avec `CLAUDE_CODE_NEW_INIT=1`, l'option personnelle de `/init` le fait pour vous) ;
> - **worktree** : si git l'ignore, le fichier n'existe que dans le worktree où vous l'avez créé. Pour partager des instructions personnelles entre worktrees, importez un fichier depuis le répertoire personnel (`@~/.claude/instructions-projet.md`) ;
> - **`AGENTS.md`** : si le projet s'appuie sur `AGENTS.md`, la présence de `CLAUDE.local.md` fait que Claude cesse de le lire. Pour l'éviter, réglez **Project instructions** sur `claude-md-and-agents-md`.

**Alternative communautaire : `claude-mem`.** C'est un plugin (voir chap. 14) qui aborde le même problème d'une autre façon. Il enregistre automatiquement les appels aux outils et les fait résumer par un second agent. Il garde tout dans une base de données SQLite locale, avec des index sémantiques et par mot-clé. Il est utile si vous travaillez sur de nombreuses sessions et voulez pouvoir demander « a-t-on déjà résolu ça ? ».

La licence est Apache 2.0 (au 22 décembre 2026). Avant de l'installer, évaluez trois choses :

- un service HTTP local reste à l'écoute ;
- la télémétrie anonyme et les mises à jour automatiques sont actives par défaut (les deux peuvent se désactiver) ;
- le stockage est binaire et ne se versionne pas dans git.

Pour ma part, je partirais du système natif, et je n'envisagerais `claude-mem` que si vous avez vraiment besoin de chercher dans les sessions passées. Le lien vers le dépôt est dans l'Annexe B.

---

> ← [6. Prompt engineering : écrire des prompts efficaces](06-prompt-engineering.md) | [Sommaire](README.md) | [8. La gestion du contexte](08-contexte.md) →
