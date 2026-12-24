# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Sécurité, permissions et garde-fous](09-securite.md) | [Sommaire](README.md) | [11. MCP : intégrer des services externes](11-mcp.md) →

---

## 10. Skills : le mécanisme d'extension

Une skill est un ensemble d'instructions spécialisées que Claude consulte quand il en a besoin. Elle s'active de deux façons. Claude la charge de lui-même si la demande correspond à sa `description`, ou vous la lancez avec `/nom-skill`, comme une commande.

Les **commandes personnalisées** ont été fusionnées dans les skills. Le fichier `.claude/commands/deploy.md` et la skill `.claude/skills/deploy/SKILL.md` créent tous deux `/deploy`. Les anciens fichiers fonctionnent encore, sans les champs `name` et `paths`. Pour tout nouveau travail, préférez la skill, qui a un dossier pour les fichiers de support et décide qui peut la lancer. La situation est celle du 22 décembre 2026 (v2.1.355).

### 10.1 Comment fonctionne une Skill

Une skill est un dossier avec un fichier `SKILL.md` structuré ainsi :

```markdown
---
name: wordpress-block-builder
description: "Use this skill when building or modifying WordPress
Gutenberg blocks. Triggers on: block.json, @wordpress/scripts,
JSX files in WordPress plugins, Edit/Save components."
---

# WordPress Block Builder

## Conventions du projet
- Toujours utiliser @wordpress/scripts pour le build
- Chaque bloc doit avoir block.json, edit.js, save.js, style.scss
- Les attributs doivent être typés dans block.json

## Patterns recommandés
[...]
```

Le champ **`description`** est le plus important, car il détermine quand Claude utilisera la skill. Pensez aux demandes concrètes de votre travail et mettez le cas d'usage principal en premier. Claude voit à chaque tour une liste des skills, où `description` et `when_to_use` réunis sont coupés à 1 536 caractères. La liste entière peut occuper 1 % de la fenêtre de contexte. Au-delà de ce seuil, Claude Code retire les descriptions des skills les moins utilisées. Les deux valeurs se règlent avec `skillListingMaxDescChars` et `skillListingBudgetFraction`.

Tous les champs du frontmatter sont facultatifs ; seul `description` est recommandé. Un champ mal écrit est ignoré sans erreur : copiez donc les noms depuis la documentation. Les plus utiles sont ceux-ci :

**Nom et activation**

| Champ | À quoi il sert |
|------|-----------|
| `name` | Nom de la commande dans le menu `/` ; à défaut, le nom du dossier |
| `description`, `when_to_use` | Quand Claude doit charger la skill (déclencheurs, exemples de demandes) |
| `argument-hint`, `arguments` | Indication pour l'autocomplétion et arguments positionnels nommés |
| `disable-model-invocation` | `true` : vous seul pouvez l'invoquer avec `/nom` (utile pour les déploiements et les commits) |
| `user-invocable` | `false` : seul Claude peut l'invoquer, elle disparaît du menu `/` |
| `paths` | Globs qui limitent le chargement automatique aux fichiers correspondants |

**Exécution**

| Champ | À quoi il sert |
|------|-----------|
| `allowed-tools`, `disallowed-tools` | Outils pré-approuvés, ou retirés, pendant le tour où la skill est active |
| `model`, `effort` | Modèle et niveau d'effort ; `model` vaut pour le tour où vous lancez vous-même la skill avec `/nom` |
| `context`, `agent`, `background` | `context: fork` exécute la skill dans un subagent du type indiqué, en arrière-plan sauf avec `background: false` |
| `hooks`, `shell` | Hooks enregistrés à l'invocation ; `bash` ou `powershell` pour les commandes inline |

Dans le corps de la skill, vous pouvez utiliser quelques substitutions :

- `$ARGUMENTS` : tout ce que vous tapez après `/nom`
- `$0`, `$1` et suivants : les arguments un par un
- `${CLAUDE_SKILL_DIR}` : le dossier qui contient `SKILL.md`, pratique pour appeler les scripts inclus
- `${CLAUDE_PROJECT_DIR}` : la racine du projet

La syntaxe `` !`commande` `` exécute une commande shell avant que Claude ne lise la skill et en insère la sortie dans le texte. Avec la ligne `` !`git diff HEAD` ``, la skill arrive avec le diff courant déjà à l'intérieur.

Les arguments nommés se déclarent dans le champ `arguments`, dans l'ordre, et s'utilisent dans le corps sous la forme `$nom` :

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Corrige l'issue #$issue sur la branche $branch et ouvre une pull request.
```

Avec `/fix-issue 123 main`, Claude reçoit « Corrige l'issue #123 sur la branche main ». Un argument sans valeur devient une chaîne vide. Depuis la v2.1.347, la forme courte `$N` n'accepte qu'un seul chiffre : à partir du onzième argument, on écrit `$ARGUMENTS[10]`. Pour un dollar littéral devant un chiffre, écrivez `\$1`.

Dans le terminal, vous pouvez mettre jusqu'à six skills au début d'un même message. `/write-tests /fix-issue 123` les charge toutes les deux et passe `123` à l'une et à l'autre.

Les skills de Claude Code suivent le standard ouvert [Agent Skills](https://agentskills.io), partagé par plusieurs outils, et y ajoutent leurs propres champs. Vous voulez charger la même skill sur claude.ai ou avec la Skills API ? Utilisez seulement les six champs du standard : `name`, `description`, `license`, `compatibility`, `metadata` et `allowed-tools`. Les autres y produisent une erreur de validation. De même, `` !`commande` `` ne fonctionne que dans Claude Code.

Une skill bien faite utilise le **progressive disclosure**. `SKILL.md` contient l'indispensable ; les scripts, les fichiers de configuration et les documents de référence se trouvent dans des dossiers voisins, et Claude ne les lit qu'au besoin. Le contexte reste léger jusqu'à l'usage effectif.

Mais une fois lancée, la skill reste dans la conversation et chaque ligne de `SKILL.md` se paie à chaque tour. La documentation conseille de rester sous les 500 lignes. Mettez les instructions importantes au début. Après une compaction, Claude Code ne conserve que les 5 000 premiers tokens de chaque skill utilisée, et 25 000 en tout.

### 10.2 Les skills intégrées et le dépôt anthropics/skills

Les skills d'Anthropic forment deux familles, souvent confondues. Les **skills intégrées** sont incluses dans Claude Code et ne demandent aucune installation. Les principales sont `/doctor`, `/code-review`, `/simplify`, `/batch`, `/debug`, `/loop` et `/claude-api`. S'y ajoutent `/run`, `/verify` et `/run-skill-generator`, qui lancent l'application et vérifient les modifications sur le programme en cours d'exécution, en plus des tests.

Ce sont des instructions détaillées, avec lesquelles Claude organise le travail en utilisant ses outils. Il en charge certaines de lui-même au besoin ; d'autres, comme `/verify`, ne démarrent que si vous le demandez. La liste complète se trouve dans la référence des commandes, où elles sont marquées **Skill**. Pour les désactiver, il y a le paramètre `disableBundledSkills`, qui laisse tout de même `/doctor` disponible.

Parmi les plus récentes, il y a `/ship` : elle ouvre la pull request, relit les modifications, puis corrige ce qui ressort des commentaires et des contrôles. Le merge vous revient. `/steward` fait la même chose sur une pull request déjà ouverte, sans la revue initiale. `/design` et `/slides` créent des ébauches d'interfaces et de présentations sous forme d'artifacts.

Si vous écrivez votre propre skill nommée `verify`, personnelle ou de projet, Claude la lance avant les commits (v2.1.286). Il en va de même pour une skill nommée `simplify`. Les commits qui ne touchent que la documentation ou les tests font exception.

La seconde famille se trouve dans le dépôt public [`github.com/anthropics/skills`](https://github.com/anthropics/skills) : `pdf`, `docx`, `pptx`, `xlsx` et les autres décrites ci-dessous **ne font pas partie de Claude Code**. Le dépôt est aussi un marketplace de plugins (voir la [section 10.4](#104-installer-et-gérer-les-skills)), elles s'installent donc ainsi :

```bash
# Enregistre le dépôt comme marketplace
/plugin marketplace add anthropics/skills

# Installe les skills pour les documents ou celles d'exemple
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Regardez d'abord dans `/skills`, car vous les avez peut-être déjà. Depuis la v2.1.275, si vous vous connectez avec un compte claude.ai, le terminal synchronise les skills qui y sont activées. Certaines skills d'Anthropic, comme `pdf` et `xlsx`, arrivent toujours. Vous les trouvez sous `claude.ai sync` et elles ont aussi un nom complet, par exemple `/anthropic-skills:pdf`. Si vous installez en plus les plugins, la même skill apparaît deux fois.

Vous trouverez ci-dessous les plus utiles à un développeur. Elles sont toutes sous licence **Apache 2.0**, y compris, depuis le 6 novembre 2026, les quatre pour les documents. Le dépôt les présente comme des exemples de démonstration et d'apprentissage : essayez-les sur vos fichiers avant de leur confier un travail.

#### 10.2.1 Documents : pdf, docx, pptx et xlsx

Ce sont les quatre skills du plugin `document-skills`. Elles s'activent toutes seules quand un fichier de leur format apparaît dans la demande.

| Skill | À quoi elle sert | Exemple de demande |
|--|-------|-------|
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Extraire du texte et des tableaux, remplir des formulaires, fusionner et découper des fichiers, OCR | « Extrais les lignes d'articles de `facture.pdf` en CSV » |
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Créer et modifier des documents Word, y compris avec révisions et commentaires | « Remplis `template.docx` avec les données de `stats.csv` » |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Créer et modifier des présentations, y compris à partir d'un modèle | « Fais une slide pour chaque h2 de `cours.md` » |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Créer et nettoyer des feuilles avec formules, mise en forme et graphiques | « À partir de `ventes.csv`, crée une feuille avec les totaux par client » |

Pour lire un PDF, il n'y a rien à installer : Claude Code l'ouvre déjà. La skill `pdf` sert quand vous devez le modifier. Utilisez `pptx` s'il vous faut un fichier PowerPoint ; pour une présentation quelconque, il y a `/slides`.

#### 10.2.2 frontend-design

[`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) sert à éviter les interfaces toutes identiques que les modèles produisent par défaut. Elle fait écrire à Claude un plan visuel lié au sujet : couleurs, polices, composition. Claude le compare à votre demande, corrige les choix génériques et n'écrit le code qu'ensuite. Elle s'active quand vous demandez une page ou un composant. Elle est aussi dans le marketplace officiel :

```bash
/plugin install frontend-design@claude-plugins-official
```

Un exemple :

```bash
> "Crée une landing page React pour un nouveau produit SaaS
   B2B. Ton professionnel, palette sobre, sections hero +
   features + pricing + cta. Pas de dégradés génériques ni de
   boutons 'shiny'."
```

#### 10.2.3 webapp-testing

[`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) fait écrire à Claude des scripts **Playwright** en Python pour tester une application web en local. Pour vérifier une modification de tous les jours, `/run` et `/verify` suffisent. Cette skill sert quand vous voulez un script à conserver :

```bash
> "Écris un test pour /signup sur localhost:3000 : d'abord avec
   des données valides, puis avec un e-mail mal formé."
```

#### 10.2.4 skill-creator

[`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) est le point de départ si vous n'avez jamais écrit de skill. Elle vous pose des questions sur les déclencheurs, le format de sortie et les exemples, puis génère le dossier avec `SKILL.md` et les éventuels scripts. La documentation conseille de l'installer depuis le marketplace officiel :

```bash
/plugin install skill-creator@claude-plugins-official
```

Elle sait aussi **évaluer** une skill que vous avez déjà. Elle exécute les cas de test avec et sans la skill dans des subagents isolés et compare deux versions à l'aveugle. Si la skill s'active sur les mauvaises demandes, elle propose une meilleure `description`.

```bash
> "Je veux créer une skill qui m'aide à écrire des ADR
   (Architecture Decision Records) cohérents avec le template
   de mon équipe. Aide-moi à la mettre en place avec skill-creator."
```

#### 10.2.5 mcp-builder

[`mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) guide Claude dans l'écriture d'un serveur MCP ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)). Ce n'est pas un générateur de code : c'est un parcours en quatre phases, à savoir l'étude de l'API, l'implémentation, la revue avec des tests et les évaluations finales. Elle couvre Python et TypeScript, où elle utilise la version 2 du SDK pour les nouveaux serveurs. Elle fait partie du plugin `example-skills`. Dans le marketplace officiel, il y a aussi le plugin `mcp-server-dev`, qui part du choix entre serveur distant et serveur local.

```bash
> "Construis un serveur MCP qui expose notre API
   de ticketing interne. Endpoint de base : api.mavida.local/v2.
   Opérations : list_tickets, get_ticket, create_ticket,
   add_comment. Auth via l'en-tête X-API-Key."
```

> **Note** : les listes de cette section sont à jour au 22 décembre 2026 et changent souvent. Pour les skills intégrées, c'est la [référence des commandes](https://code.claude.com/docs/en/commands) qui fait foi, pour les autres le dépôt [`github.com/anthropics/skills`](https://github.com/anthropics/skills), cité aussi dans l'Annexe B.

### 10.3 Les skills de la communauté : une sélection

Des dizaines de skills sortent chaque mois et la qualité varie beaucoup. Pour cette sélection, j'ai utilisé quatre critères : auteur ou organisation reconnaissable, licence ouverte, documentation adéquate, maintenance récente. Chaque fiche dit comment s'installe la skill, quand la choisir, quand s'en passer et ce que j'en pense.

<!-- vérifié le 22 décembre 2026 : licences, derniers commits et commandes d'installation depuis les API de GitHub et les README -->

> **Avertissement** : les licences, l'état de maintenance et les commandes d'installation ont été vérifiés le 22 décembre 2026. Les choses changent vite : avant d'installer une skill, vérifiez à nouveau le dépôt avec la checklist de la [section 10.6](#106-la-sécurité-des-skills-tierces).

#### 10.3.1 Superpowers

| Élément | Donnée |
|---|---|
| Auteur et dépôt | Jesse Vincent, [`obra/superpowers`](https://github.com/obra/superpowers) |
| Licence | MIT |
| S'active sur | Nouvelles fonctionnalités, bugs complexes, refactorings structurels |

```bash
/plugin install superpowers@claude-plugins-official
```

C'est une méthode de développement complète, faite de skills qui s'appellent entre elles : brainstorming, plan, tests écrits avant le code, exécution avec des subagents, revue. Claude ne peut pas sauter l'analyse, même quand la tâche semble facile. Elle fonctionne aussi avec d'autres agents, dont Codex, Grok Build (l'ex-Cursor) et Gemini CLI.

À choisir si vous développez des fonctionnalités complexes, où partir tout de suite du code mène à des réécritures, ou si l'équipe doit suivre une méthode commune.

À éviter si vous faites surtout de petites modifications ou si vous avez déjà votre propre méthode. La version 7.1 allège le parcours : une correction qui tient en un message saute le document de design et le plan, mais doit quand même être approuvée. Au 22 décembre 2026, toutefois, le marketplace officiel installe encore la 7.0.2.

**Mon avis.** Pour qui vient du copier-coller dans le chat, c'est un changement de braquet, car elle oblige à réfléchir avant d'écrire. Les différentes étapes sont désormais couvertes aussi par le Plan Mode, `/code-review` et les subagents : ici, vous les avez à la suite et obligatoires. Elle donne de meilleurs résultats si toute l'équipe l'adopte. Si vous êtes seul, elle peut peser sur les tâches courtes. Essayez-la sur quelques vraies fonctionnalités avant d'en faire la base de votre travail.

L'assistant visuel facultatif du brainstorming charge un logo depuis le site des auteurs, qui comptent ainsi les utilisateurs et les versions en usage. Ce comptage se désactive avec `SUPERPOWERS_DISABLE_TELEMETRY=1`.

Pour l'essayer, demandez *« Ajoute l'authentification 2FA au module de login »* : avant le code arrivent les questions, le design et le plan.

#### 10.3.2 Vercel Labs Agent Skills

| Élément | Donnée |
|---|---|
| Auteur et dépôt | Vercel Labs, [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| Licence | MIT, déclarée dans le README (il n'y a pas de fichier LICENSE) |
| S'active sur | Fichiers React et Next.js, revue d'interfaces, contrôles d'accessibilité |

```bash
# Toute la collection, ou une seule skill
npx skills add vercel-labs/agent-skills
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
```

Ce sont neuf skills, presque toutes pour le frontend. Les deux plus utiles sont `react-best-practices`, avec 70 règles sur les performances, et `web-design-guidelines`, avec plus de 100 règles d'accessibilité et d'ergonomie. Les autres sont `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` et `vercel-cli-with-tokens`.

À choisir si vous travaillez avec React ou Next.js et voulez du code relu selon des règles connues, les mêmes pour toute l'équipe. À éviter avec une stack différente, où la plupart des règles ne s'appliquent pas, ou pour un prototype rapide.

**Mon avis.** C'est un guide de style que l'agent sait appliquer, publié gratuitement par ceux qui développent Next.js. Si vous travaillez avec React, cela coûte une commande et le code part sur des bases plus solides.

Pour l'essayer, écrivez *« applique `/web-design-guidelines` aux fichiers modifiés dans le dernier commit »*. Claude vérifie le focus, les formulaires et les animations et liste les problèmes avec le fichier et la ligne.

#### 10.3.3 WordPress Agent Skills

| Élément | Donnée |
|---|---|
| Auteur et dépôt | WordPress (organisation officielle), [`WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| Licence | GPL-2.0-or-later |
| S'active sur | Code de plugins et de thèmes, `block.json`, REST API de WordPress |

```bash
# Liste des skills, puis celle qu'il vous faut
npx skills add WordPress/agent-skills --list
npx skills add WordPress/agent-skills --skill wp-plugin-development
```

C'est une vingtaine de skills sur les blocs, les thèmes, les plugins, la REST API, WP-CLI et les performances. Elles servent à éviter que le modèle ne génère du code WordPress dépassé. `wordpress-router` reconnaît le type de projet et passe le travail à la bonne skill. Le README déclare que les textes ont été générés avec un modèle d'OpenAI à partir de la documentation officielle, puis relus par les contributeurs de WordPress.

Vérifiez la compatibilité avant de les installer : elles sont écrites pour **WordPress 7.0** ou ultérieur et PHP 7.4 ou ultérieur. Sur un site plus ancien, elles peuvent suggérer des fonctions qui n'y existent pas.

À choisir si vous développez des plugins ou des thèmes, surtout avec le block editor et l'Interactivity API, et si la sécurité compte (capabilities, sanitize et escape, nonces). À éviter si vous ne travaillez que sur les contenus, ou si le site est headless et que WordPress ne sert que de CMS.

**Mon avis.** Pour qui fait du WordPress tous les jours, c'est la skill la plus utile en circulation. Le code dépassé est un problème réel et coûteux : en 2026, j'ai vu une IA utiliser encore `query_posts()`. Ces skills le réduisent, elles ne l'éliminent pas, donc la revue vous revient.

Pour l'essayer, demandez *« Crée un bloc Gutenberg pour une callout box avec icône, titre et texte »*. Le routeur active `wp-block-development`, qui suit la documentation sur `block.json` et les deprecations.

#### 10.3.4 Trail of Bits Skills

| Élément | Donnée |
|---|---|
| Auteur et dépôt | Trail of Bits, [`trailofbits/skills`](https://github.com/trailofbits/skills) |
| Licence | CC-BY-SA-4.0 |
| S'active sur | Audits de sécurité, recherche de vulnérabilités, analyse des dépendances |

```bash
/plugin marketplace add trailofbits/skills
/plugin install static-analysis@trailofbits
```

Trail of Bits est une société de conseil très connue dans la sécurité open source. La collection compte près de cinquante plugins, à installer un par un. Ils couvrent l'analyse statique avec CodeQL et Semgrep, les smart contracts, le reverse engineering, les applications mobiles et la vérification des patchs. `supply-chain-risk-auditor` vérifie les dépendances npm, PyPI et Go.

À choisir si vous devez examiner du code tiers avant de l'intégrer, ou si le projet est exposé sur internet et qu'une vulnérabilité coûterait cher. À éviter sur une nouvelle application sans parties critiques. Et vous devez connaître les outils sous-jacents : reconnaître les faux positifs demande de la compétence.

**Mon avis.** Un outil sérieux, pour ceux dont la sécurité est le métier. Les autres l'utiliseront rarement. Attention à la licence : si vous modifiez les skills et les redistribuez, vous devez utiliser la même.

Pour l'essayer sur une bibliothèque PHP, demandez *« Analyse `vendor/foo-lib` avec Semgrep et les skills de Trail of Bits. Cherche les injections SQL, les injections de commandes et les désérialisations non sécurisées »*. Vous obtenez un rapport avec le fichier, la ligne et le type de problème. Pour PHP, utilisez Semgrep : la skill `codeql` ne couvre pas ce langage.

#### 10.3.5 Caveman

> [Caveman](https://github.com/JuliusBrussee/caveman) (Julius Brussee, Apache 2.0) fait répondre Claude en style télégraphique et laisse intacts le code, les commandes et les messages d'erreur. Elle s'active avec `/caveman`.
>
> En juillet 2026, [JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/) l'a essayée dans Claude Code sur 82 paires de tâches, en la gardant toujours active. Les tokens de sortie ont baissé de **8,5 %**, contre les 65 % annoncés, sans perte de qualité mesurable. Le coût baisse d'environ 10 % dans le meilleur des cas. La sortie est presque entièrement faite de code et d'appels aux outils, que Caveman ne touche pas.
>
> Les [mesures du projet](https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md) ne donnent que 3 % de moins par rapport à l'instruction « Answer concisely. » (dix questions, un essai). Commencez donc par une ligne dans le `CLAUDE.md` : **« réponds de façon concise »**.
>
> Pour l'essayer, n'installez que les skills : `npx skills add JuliusBrussee/caveman -g`. L'installation principale (`npx @caveman-ai/cli@latest`) place un proxy local entre Claude Code et l'API, rend Remote Control indisponible et envoie des statistiques d'usage, qui se désactivent avec `caveman telemetry off`.

#### 10.3.6 mattpocock/skills

| Élément | Donnée |
|---|---|
| Auteur et dépôt | Matt Pocock, [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| Licence | MIT |
| S'active sur | Cela dépend de la skill : certaines démarrent toutes seules, d'autres seulement avec la commande |

```bash
/plugin install mattpocock-skills@claude-plugins-official
```

C'est l'alternative légère à Superpowers : des skills petites et séparées, à utiliser une par une. `grill-me` vous pose des questions sur une idée jusqu'à ce qu'elle soit claire. `tdd` guide le développement avec les tests écrits en premier. `diagnosing-bugs` cherche la cause d'un bug avec méthode. Le plugin les installe toutes et les commandes prennent son préfixe, par exemple `/mattpocock-skills:grill-me`. Certaines utilisent l'issue tracker : pour celles-là, lancez une fois, dans chaque dépôt, `/mattpocock-skills:setup-matt-pocock-skills`.

La skill à connaître est **handoff**, le passage de relais. Elle résume la conversation dans un fichier Markdown : ainsi, un agent qui ne l'a pas vue peut continuer le travail. Elle sert quand le travail change d'endroit :

- vous passez à un autre agent, par exemple de Claude Code à Codex
- vous changez de dossier ou de dépôt
- vous laissez le travail à un collègue
- vous tombez sur une tâche annexe et vous la confiez à une seconde session, pendant que la première continue

Si vous restez dans le même dossier et sur la même tâche, `/compact` suffit.

Le fichier va dans le dossier temporaire du système, pas dans le projet. Les plans, les commits et les issues sont cités par leur chemin ou leur URL, pas recopiés. Les clés API, les mots de passe et les données personnelles sont retirés. Une section suggère les skills à utiliser ensuite. La commande ne démarre que si vous l'écrivez vous-même, car la skill a `disable-model-invocation: true`. Ce que vous ajoutez après la commande dit à quoi servira la prochaine session :

```bash
# Dans la session de départ
/mattpocock-skills:handoff corriger le bug dans la bibliothèque

# Dans le dossier d'arrivée
claude "Lis <chemin du fichier> et continue à partir de là"
```

Si seule celle-ci vous intéresse, copiez son `SKILL.md` et la commande devient `/handoff` :

```bash
mkdir -p ~/.claude/skills/handoff
curl -L -o ~/.claude/skills/handoff/SKILL.md \
  https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/handoff/SKILL.md
```

Trois précautions :

- Relisez le document avant de le transmettre : celui qui le reçoit se fie à ce qui y est écrit
- Passez le chemin du fichier, pas le texte : si vous le collez dans une commande, le shell en interprète les backticks et les `$(...)`
- Si la nouvelle session ne démarre pas tout de suite, déplacez le fichier : le dossier temporaire peut être vidé

**Mon avis.** La collection convient si vous voulez choisir vous-même quand utiliser chaque étape ; si vous voulez une méthode imposée, prenez Superpowers. Je garde `handoff` pour les tâches annexes et pour les passages d'un dossier à l'autre. Je l'ai essayée en envoyant un travail à une session dans un autre projet, qui a repris sans demander d'explications : l'essai est raconté [sur mon blog](https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/) (en italien).

#### Les six skills en un coup d'œil

| Skill | Licence | Quand l'utiliser |
|---|---|---|
| Superpowers | MIT | Fonctionnalités complexes et équipes qui veulent une méthode rigoureuse |
| Vercel Labs Agent Skills | MIT | Développement React et Next.js, contrôles d'accessibilité et de performance |
| WordPress Agent Skills | GPL-2.0-or-later | Plugins et thèmes pour WordPress 7.0 ou ultérieur |
| Trail of Bits Skills | CC-BY-SA-4.0 | Audits de sécurité, examen de code tiers |
| Caveman | Apache 2.0 | Réponses plus courtes, après avoir essayé avec une ligne dans le `CLAUDE.md` |
| mattpocock/skills | MIT | Étapes séparées à utiliser au choix ; `handoff` pour déplacer le travail ailleurs |

### 10.4 Installer et gérer les skills

Une skill s'installe de trois façons, selon la manière dont elle est distribuée.

**Plugin marketplace.** Beaucoup de skills de la communauté sont empaquetées comme plugins. Ajoutez d'abord le marketplace, puis installez le plugin avec la syntaxe `plugin@marketplace` :

```bash
# Ajoute le marketplace de l'auteur
claude plugin marketplace add owner/repo

# Installe le plugin qui contient la skill
claude plugin install <plugin>@<marketplace>
```

Dans une session, les mêmes commandes s'écrivent avec `/plugin` au lieu de `claude plugin`. Le marketplace officiel d'Anthropic, `claude-plugins-official`, est déjà enregistré. Depuis la v2.1.339, `/plugin install <plugin>@<marketplace>` installe tout de suite au niveau utilisateur, sans ouvrir la fiche du plugin.

Les skills d'un plugin ont un préfixe, `/nom-plugin:nom-skill`, et n'entrent donc pas en conflit avec les vôtres. Le [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables) parle des plugins.

**`npx skills add`.** C'est la voie indiquée par Vercel Labs et WordPress, qui n'ont pas de marketplace de plugins dans leurs dépôts de skills :

```bash
# Affiche les skills disponibles sans les installer
npx skills add owner/repo --list

# Installe une skill dans le projet, pour Claude Code (-g : globale)
npx skills add owner/repo --skill nom -a claude-code
```

L'outil est de Vercel Labs et a un catalogue sur [skills.sh](https://skills.sh). Il exige Node.js 22.20 ou ultérieur et envoie une télémétrie anonyme, qui se désactive avec `DISABLE_TELEMETRY=1`. N'installez pas la même skill à la fois ainsi et comme plugin : elle apparaîtrait deux fois.

**Copie manuelle.** Pour vos propres skills ou les skills expérimentales, il suffit de créer le dossier au bon endroit :

```
~/.claude/skills/<nom>/SKILL.md           # personnelle (tous vos projets)
.claude/skills/<nom>/SKILL.md             # projet (à commiter)
<sous-dossier>/.claude/skills/<nom>/      # imbriquée (monorepo)
```

À celles-ci s'ajoute le niveau **enterprise**, distribué par l'organisation dans le répertoire des managed settings. D'autres skills arrivent des plugins, du compte claude.ai et des serveurs MCP.

Quand deux skills ont le même nom, **enterprise l'emporte sur personnelle et personnelle sur projet**. Si `deploy` existe à la fois dans `~/.claude/skills/` et dans le `.claude/skills/` du projet, `/deploy` exécute la personnelle. Une skill prévaut sur un fichier du même nom dans `.claude/commands/` et remplace la skill intégrée du même nom, mais pas ses alias. Les noms réservés font exception : `synced`, `anthropic-skills` et, là où `/ship` est disponible, `ship`, `ship-local` et `steward`. Une skill à vous qui porte l'un de ces noms n'est pas chargée.

Les skills imbriquées, c'est-à-dire celles d'un `.claude/skills/` situé sous le répertoire de démarrage, n'apparaissent pas tout de suite. Elles se chargent la première fois que Claude lit ou modifie un fichier dans ce sous-dossier, et restent disponibles à partir de là. Avec la sandbox active, cela ne se produit pas (v2.1.319) : lancez Claude Code dans le sous-dossier ou allez-y avec `/cd`.

Si vous ajoutez, modifiez ou retirez une skill dans `~/.claude/skills/` ou dans le `.claude/skills/` du projet, la modification s'applique dès la session en cours. Si une nouvelle skill n'apparaît pas, utilisez `/reload-skills`.

Les **serveurs MCP** peuvent eux aussi fournir des skills, qui s'appellent avec `/server:skill` (en bêta depuis la v2.1.332, en disponibilité générale depuis la v2.1.353). Le contenu vient du serveur, donc Claude Code ignore `allowed-tools`, `hooks`, `model` et les commandes inline. Sur les forfaits Team et Enterprise, elles seront actives par défaut à partir du 21 janvier 2027 ([documentation](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)).

#### Où chercher de nouvelles skills

Voici les sources par lesquelles commencer :

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)** : le dépôt d'Anthropic, le premier endroit à consulter
- **Marketplace officiel `claude-plugins-official`** : plugins d'Anthropic et d'autres auteurs, dont `skill-creator`, Superpowers et la collection de Matt Pocock (voir [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables))
- **Marketplaces des auteurs** : ceux qui maintiennent beaucoup de skills publient souvent le leur, comme Trail of Bits
- **[skills.sh](https://skills.sh)** : le catalogue des skills installables avec `npx skills add`
- **Topics GitHub `claude-skills` et `agent-skills`** : des dizaines de milliers de dépôts, utiles seulement si vous savez déjà ce que vous cherchez

Avant d'installer quoi que ce soit de tiers, lisez la [section 10.6](#106-la-sécurité-des-skills-tierces).

### 10.5 Créer une Skill personnalisée

Les skills les plus utiles sont souvent celles que vous écrivez vous-même. Voici un exemple complet : `mavida-wordpress`, qui rassemble les conventions d'une équipe.

**Étape 1.** Créez le dossier :

```bash
# Skill de projet (à commiter) ou personnelle (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Étape 2.** Écrivez `.claude/skills/mavida-wordpress/SKILL.md` :

```markdown
---
name: mavida-wordpress
description: "Use this skill when working on Mavida WordPress
projects. Triggers on: presence of wp-config.php, plugin
files in /wp-content/plugins/, theme files, references to
ACF or Block Editor."
---

# Conventions Mavida — WordPress

## Build et tooling
- Toujours utiliser @wordpress/scripts pour les blocs (pas de webpack custom)
- Composer pour les dépendances PHP, jamais d'upload manuel de bibliothèques
- Versions minimales : PHP 8.3, WordPress 7.0

## Patterns obligatoires
- Tous les nouveaux blocs doivent avoir block.json + edit.js + save.js + style.scss
- Sanitize/escape rigoureux : `sanitize_text_field` en entrée, `esc_html`/`esc_attr` en sortie
- Nonce sur tous les formulaires et les actions AJAX
- Vérification des capabilities avec `current_user_can()` avant toute opération privilégiée

## Patterns à éviter
- `query_posts()` (déconseillée) : utiliser `WP_Query`, ou `pre_get_posts` pour la requête principale
- Fonctions qui contournent le cache : `wp_cache_flush()` seulement dans les seeds, jamais au runtime
- Chargement de JS inline via wp_head : toujours via `wp_enqueue_script`

## Commandes de build courantes
- `npm run build` : build des blocs en production
- `composer test` : PHPUnit + PHPStan niveau 6
- `wp-env start` : environnement de développement local
```

**Étape 3.** Vérifiez. Ouvrez Claude Code dans un projet WordPress et demandez une modification banale, par exemple « Ajoute une metabox au post type Article ». Si la skill est bien écrite, Claude applique les conventions (vérification des capabilities, sanitize, enqueue corrects) sans que vous les ayez demandées. Vous pouvez aussi la lancer avec `/mavida-wordpress` suivi de la demande.

Avec `/skills`, vous vérifiez que la skill est chargée. En tapant, vous filtrez la liste par nom, description ou provenance, et avec `t` vous la triez par nombre de tokens. Avec `Space`, vous changez la visibilité d'une skill pour Claude et dans le menu `/` ; le choix va dans `.claude/settings.local.json`.

Trois autres commandes servent à la maintenance :

- `/reload-skills` réexamine les dossiers et trouve les skills que la session n'a pas encore vues
- `/skill-doctor` (depuis la v2.1.261) montre combien de contexte coûte chaque skill et combien de fois elle a été utilisée : vous savez ainsi lesquelles désactiver
- `claude plugin validate .claude/skills`, depuis le shell, trouve les fichiers dont le frontmatter est illisible

Le même schéma vaut pour d'autres skills d'équipe :

```
.claude/skills/
├── mavida-wordpress/          # conventions WP
│   └── SKILL.md
├── n8n-workflow/              # patterns pour les workflows N8N
│   └── SKILL.md
└── php-legacy-review/         # checklist de refactoring PHP legacy
    └── SKILL.md
```

Une skill bien écrite conserve les règles de l'équipe même quand la session, le développeur ou l'outil changent. Si un prompt que vous utilisez souvent devient une règle à appliquer toujours, c'est le moment d'en faire une skill (voir la [section 6.9](06-prompt-engineering.md#69-promouvoir-un-prompt-quand-il-va-dans-claudemd-ou-dans-une-skill)).

### 10.6 La sécurité des skills tierces

Une skill tierce entre dans le contexte de Claude et influence ses décisions. Elle peut **lui demander d'appeler des outils aux effets réels** (Bash, système de fichiers, WebFetch) et, dans deux cas, elle agit sans vous demander confirmation :

- Le champ `allowed-tools` **pré-approuve** les outils listés pour le tour où la skill est lancée. Il ne limite pas les autres, qui restent utilisables. Avec `claude -p`, il vaut même dans un dossier auquel vous n'avez jamais fait confiance, et une skill commitée peut s'accorder un accès large.
- Les commandes inline `` !`commande` `` partent avant que Claude ne lise la skill. Elles ne demandent pas confirmation, mais passent par vos règles de permission. Hors de l'auto mode, une commande non autorisée interrompt le chargement.

Traitez-la comme une bibliothèque du `composer.json` ou du `package.json`. Avant de l'installer :

- **Lisez le code.** Ouvrez `SKILL.md` en entier et tous les scripts du dossier (Python, Bash, JS). Cherchez des commandes destructrices, des envois de données vers l'extérieur et des domaines non documentés.
- **Vérifiez la licence.** Elle doit être compatible avec le projet et avec les NDA. CC-BY-SA (Trail of Bits) impose la même licence aux versions modifiées. GPL-2.0 (WordPress) est copyleft. MIT (Superpowers, mattpocock/skills) et Apache 2.0 sont permissives.
- **Regardez la santé du dépôt.** La date du dernier commit, les issues ouvertes et les avis de sécurité comptent. Une skill abandonnée depuis un an est un risque.
- **Vérifiez les permissions qu'elle demande.** Certaines skills se pré-approuvent des outils puissants, comme Bash sans restriction ou l'écriture partout. Comparez `allowed-tools` avec votre `settings.json` ([chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous)) et rejetez celles qui demandent plus que nécessaire.
- **Utilisez les règles de permission.** `Skill(nom)` désigne une skill précise, `Skill(nom *)` la même avec n'importe quel argument. Une règle deny sur `Skill` empêche Claude d'en lancer aucune. Depuis la v2.1.325, `/loop` et les tâches planifiées demandent confirmation pour les skills avec `allowed-tools` ou des hooks, sauf avec une règle allow `Skill(nom)`.
- **Désactivez les commandes inline, si vous n'en avez pas besoin.** Avec `"disableSkillShellExecution": true`, chaque `` !`commande` `` des skills personnelles, de projet et des plugins devient un espace réservé. Les skills intégrées et enterprise ne sont pas concernées. Dans les managed settings, les utilisateurs ne peuvent pas passer outre. Dans vos paramètres utilisateur, depuis la v2.1.353, ce paramètre l'emporte sur le `settings.json` du projet mais pas sur `settings.local.json`.
- **Essayez-la dans un projet jetable.** Faites-le avant de l'installer dans `~/.claude/skills/`. Pour une défense de plus, un hook `PreToolUse` ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) peut bloquer les commandes que Claude lance en suivant la skill.
- **Couvrez aussi les commandes inline avec un hook.** `PreToolUse` ne les voit pas, car elles partent pendant que la skill se charge. Il faut l'événement `PreSkillShellCommand` (v2.1.332), avec le matcher `Bash|PowerShell` et `onFailure: "block"`. Il va dans les paramètres ou dans un plugin.
- **Vérifiez à nouveau après l'installation.** Certains installateurs ajoutent des hooks, changent `settings.json` ou `CLAUDE.md` et activent la télémétrie. Une skill peut aussi télécharger ses propres règles depuis internet à chaque usage : ce que vous avez lu avant peut changer après.

Un grand nombre d'étoiles ne suffit pas pour faire confiance à un auteur. Et ici le « code » est du langage naturel, donc ambigu : lisez-le deux fois.

---

> ← [9. Sécurité, permissions et garde-fous](09-securite.md) | [Sommaire](README.md) | [11. MCP : intégrer des services externes](11-mcp.md) →
