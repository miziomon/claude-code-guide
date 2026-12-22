# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Sécurité, permissions et garde-fous](09-securite.md) | [Sommaire](README.md) | [11. MCP : intégrer des services externes](11-mcp.md) →

---

## 10. Skills : le mécanisme d'extension

Les skills sont des « playbooks » spécialisés que Claude peut consulter automatiquement lorsqu'il détecte qu'un certain type de tâche est en jeu. Il y a deux façons de les activer : Claude charge la skill de lui-même quand la demande correspond à sa `description`, ou vous l'invoquez en tapant `/nom-skill`, exactement comme une commande. **Les custom commands ont été fusionnées dans les skills** : un fichier `.claude/commands/deploy.md` et une skill `.claude/skills/deploy/SKILL.md` créent tous deux `/deploy` et fonctionnent de la même manière ; les anciens fichiers de `.claude/commands/` continuent de fonctionner, mais pour tout nouveau travail la skill est préférable, car elle ajoute un dossier pour les fichiers de support et le contrôle sur qui peut l'invoquer (situation au 1er octobre 2026, CLI v2.1.286).

### 10.1 Comment fonctionne une Skill

Une Skill est un dossier contenant un fichier `SKILL.md` structuré ainsi :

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

Le champ `description`, qui détermine **quand** Claude utilisera la skill, est la pièce la plus importante : écrivez-le en pensant aux déclencheurs concrets de votre workflow, en mettant le cas d'usage principal en premier. Dans la liste que Claude voit à chaque tour, le texte combiné de `description` et `when_to_use` est tronqué à 1 536 caractères par entrée, et la liste entière dispose d'un budget égal à 1 % de la fenêtre de contexte : au-delà de ce seuil, Claude Code retire les descriptions des skills les moins utilisées.

Tous les champs du frontmatter sont facultatifs (seul `description` est recommandé) et un champ mal écrit est ignoré sans erreur, il vaut donc mieux copier les noms exactement comme dans la documentation. Les plus utiles au quotidien sont ceux-ci :

| Champ | À quoi il sert |
|---|---|
| `name` | Nom de la commande dans le menu `/` ; à défaut, le nom du dossier |
| `description`, `when_to_use` | Quand Claude doit charger la skill (déclencheurs, exemples de demandes) |
| `argument-hint`, `arguments` | Indication pour l'autocomplétion et arguments positionnels nommés |
| `disable-model-invocation` | `true` : vous seul pouvez l'invoquer avec `/nom` (utile pour deploy et commit) |
| `user-invocable` | `false` : seul Claude peut l'invoquer, elle disparaît du menu `/` |
| `allowed-tools`, `disallowed-tools` | Outils pré-approuvés, ou retirés, pendant le tour où la skill est active |
| `model`, `effort` | Modèle et niveau d'effort pendant que la skill est active |
| `context`, `agent` | `context: fork` exécute la skill dans un subagent du type indiqué |
| `paths` | Globs qui limitent le chargement automatique aux fichiers correspondants |
| `hooks`, `shell` | Hooks enregistrés à l'invocation ; `bash` ou `powershell` pour les commandes inline |

Dans le corps de la skill, vous pouvez utiliser quelques substitutions : `$ARGUMENTS` reçoit tout ce que vous tapez après `/nom`, `$0`, `$1` et suivants les arguments individuels, `${CLAUDE_SKILL_DIR}` le dossier qui contient `SKILL.md` (pratique pour appeler des scripts inclus dans la skill quel que soit le répertoire courant) et `${CLAUDE_PROJECT_DIR}` la racine du projet. La syntaxe `` !`commande` `` exécute quant à elle une commande shell avant que Claude ne lise la skill et en insère la sortie dans le texte : une ligne `` !`git diff HEAD` `` fait arriver la skill avec le diff courant déjà incorporé.

Les arguments nommés se déclarent avec le champ `arguments` et s'utilisent dans le corps sous la forme `$nom`, dans l'ordre où ils apparaissent :

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Corrige l'issue #$issue sur la branche $branch et ouvre une pull request.
```

Avec `/fix-issue 123 main`, Claude reçoit « Corrige l'issue #123 sur la branche main » ; un argument nommé sans valeur devient une chaîne vide.

Les skills de Claude Code suivent le standard ouvert [Agent Skills](https://agentskills.io), partagé par plusieurs outils, et l'étendent avec des champs qui leur sont propres. Si vous prévoyez de charger la même skill sur claude.ai ou via la Skills API, limitez le frontmatter aux six champs du standard (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`) : les autres, par ces chemins, produisent une erreur de validation, et la substitution `` !`commande` `` ne fonctionne que dans Claude Code.

Une skill bien faite exploite le **progressive disclosure** : le fichier `SKILL.md` ne contient que l'indispensable pour l'activer ; les ressources plus lourdes (scripts Python auxiliaires, JSON de configuration, documents de référence) vivent dans des dossiers voisins et ne sont chargées que lorsque Claude décide qu'elles sont nécessaires, si bien que la skill ne gonfle pas le contexte avant le moment de l'usage effectif. Une fois la skill invoquée, en revanche, le contenu de `SKILL.md` reste dans la conversation pour les tours suivants et chaque ligne devient un coût récurrent : la documentation conseille de garder le fichier sous les 500 lignes et de déplacer le matériel de référence dans des fichiers séparés.

### 10.2 Les skills intégrées et le dépôt anthropics/skills

Il vaut la peine de distinguer tout de suite deux familles souvent confondues. Les **skills intégrées** (bundled) sont incluses dans Claude Code et disponibles à chaque session sans rien installer : parmi les principales, `/doctor`, `/code-review`, `/batch`, `/debug`, `/loop` et `/claude-api`, auxquelles s'ajoute le trio `/run`, `/verify` et `/run-skill-generator` pour lancer l'application et vérifier les modifications sur le programme en cours d'exécution plutôt que sur les seuls tests. Ce sont des skills basées sur des prompts, c'est-à-dire des instructions détaillées avec lesquelles Claude orchestre le travail en utilisant ses outils, et elles s'invoquent comme n'importe quelle autre skill en tapant `/` suivi du nom ; certaines, Claude les charge de lui-même quand elles sont pertinentes, d'autres, comme `/verify`, ne démarrent qu'à votre demande. La liste complète se trouve dans la référence des commandes de la documentation officielle, où les skills intégrées sont marquées **Skill** ; pour les désactiver toutes, il existe le paramètre `disableBundledSkills`.

La seconde famille vit dans le dépôt public [`github.com/anthropics/skills`](https://github.com/anthropics/skills), et c'est là que se trouvent `pdf`, `docx`, `pptx`, `xlsx` et les autres skills décrites ci-dessous : **elles ne font pas partie de Claude Code**. Le dépôt est aussi un marketplace de plugins, elles s'installent donc ainsi (voir aussi la [section 10.4](#104-installer-et-gérer-les-skills)) :

```bash
# Enregistre le dépôt comme marketplace
/plugin marketplace add anthropics/skills

# Installe les skills pour les documents ou celles d'exemple
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Il y a une exception à connaître : si vous accédez à Claude Code avec un compte claude.ai, depuis la v2.1.275 le terminal synchronise les skills activées sur le compte, et certaines skills d'Anthropic comme `pdf` et `xlsx` sont toujours synchronisées ; dans ce cas elles apparaissent dans `/skills` sous `claude.ai sync` et s'invoquent aussi par leur nom complet, par exemple `/anthropic-skills:pdf`.

Ci-dessous, les huit skills du dépôt les plus pertinentes, chacune avec des métadonnées de référence, une description opérationnelle et un exemple d'usage concret. Le dépôt déclare que les skills sont fournies à des fins de démonstration et d'apprentissage ; beaucoup sont publiées sous licence Apache 2.0, tandis que les quatre skills pour les documents (`docx`, `pdf`, `pptx`, `xlsx`) sont *source-available*, c'est-à-dire consultables mais pas open source. Le champ « Invocation » indique les déclencheurs typiques auxquels Claude réagit en activant la skill.

#### 10.2.1 pdf

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) |
| **Licence** | Source-available (propriétaire) |
| **Invocation** | Pièces jointes `.pdf`, demandes d'extraction/remplissage/fusion sur des fichiers PDF |

**Description détaillée.** Création, extraction de texte, remplissage de formulaires et fusion/découpage de fichiers PDF. La skill gère le positionnement et le typage des champs quand l'utilisateur indique un template et les données à insérer. Elle s'active automatiquement quand des pièces jointes PDF apparaissent dans la conversation ou quand l'utilisateur demande des opérations sur ce format.

**Exemple d'usage.**

```bash
> "Ouvre facture-2026-04.pdf et extrais les lignes du tableau
   des articles au format CSV (code, description, qté, montant)"
```

#### 10.2.2 docx

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/docx`](https://github.com/anthropics/skills/tree/main/skills/docx) |
| **Licence** | Source-available (propriétaire) |
| **Invocation** | Fichiers `.docx`, demandes de génération/modification de documents Word à partir de templates |

**Description détaillée.** Création et modification de documents Word en préservant styles, en-têtes, tableaux et images. Usage typique : les rapports périodiques produits à partir de templates d'entreprise, en conservant la mise en forme et la mise en page existantes tout en remplaçant le contenu dynamique.

**Exemple d'usage.**

```bash
> "Ouvre template-rapport-mensuel.docx et remplis-le avec les données
   de stats-avril.csv. Remplace uniquement les placeholders {{...}},
   laisse le reste de la mise en forme inchangé."
```

#### 10.2.3 pptx

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) |
| **Licence** | Source-available (propriétaire) |
| **Invocation** | Fichiers `.pptx`, demandes de génération de présentations ou de slide decks |

**Description détaillée.** Génération et modification de présentations PowerPoint avec mises en page, images, tableaux et formes. Particulièrement utile pour les slide decks répétitifs (status meetings, sessions de formation) générés à partir de plans en Markdown ou JSON.

**Exemple d'usage.**

```bash
> "Génère une présentation de 8 slides à partir du fichier
   training-claude-code.md. Une slide pour chaque h2 trouvé,
   liste à puces des contenus en dessous."
```

#### 10.2.4 xlsx

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) |
| **Licence** | Source-available (propriétaire) |
| **Invocation** | Fichiers `.xlsx`, `.csv`, demandes de rapports / dashboards / tableaux croisés dynamiques |

**Description détaillée.** Feuilles Excel avec formules, mise en forme conditionnelle, tableaux croisés dynamiques et graphiques. Adaptée aux dashboards rapides, aux consolidations de données et aux rapports qui demanderaient beaucoup de configuration manuelle dans une feuille vierge.

**Exemple d'usage.**

```bash
> "À partir de ventes-q1.csv génère un xlsx avec une feuille
   'Données' (brut), une feuille 'Pivot' (pivot par client x mois),
   une feuille 'Top10' (top 10 des articles avec graphique à barres)."
```

#### 10.2.5 frontend-design

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) |
| **Licence** | Apache 2.0 |
| **Invocation** | Demandes de pages web, composants React, mises en page HTML, landing pages |

**Description détaillée.** Lignes directrices et patterns pour produire des UI distinctives qui évitent le style « IA générique » (dégradés, ombres excessives, palettes pastel). Pousse Claude vers des choix typographiques, des palettes et des compositions plus ciblés, en réduisant la tendance aux valeurs par défaut visuelles banales.

**Exemple d'usage.**

```bash
> "Crée une landing page React pour un nouveau produit SaaS
   B2B. Ton professionnel, palette sobre, sections hero +
   features + pricing + cta. Pas de dégradés génériques ni de
   boutons 'shiny'."
```

#### 10.2.6 webapp-testing

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) |
| **Licence** | Apache 2.0 |
| **Invocation** | Demandes de « tester » une app web, smoke tests, vérification end-to-end |

**Description détaillée.** Tests end-to-end d'applications web avec Playwright en mode headless. Elle s'active quand on demande à Claude de tester une app web en exécution locale : la skill orchestre la navigation, le remplissage de formulaires, les assertions et les captures d'écran de comparaison.

**Exemple d'usage.**

```bash
> "Lance l'app sur localhost:3000, va sur /signup,
   remplis le formulaire avec des données valides, vérifie qu'après
   le submit le message de confirmation apparaît. Puis recommence
   avec un email mal formé et vérifie l'erreur."
```

#### 10.2.7 skill-creator

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) |
| **Licence** | Apache 2.0 |
| **Invocation** | Demandes explicites de « créer une skill » ou de « scaffolding de skill » |

**Description détaillée.** Méta-skill qui interroge l'utilisateur, recueille les besoins et produit une nouvelle skill (frontmatter, contenu, éventuels scripts auxiliaires). Point d'entrée recommandé pour qui n'a jamais écrit de skill : Claude pose des questions ciblées (déclencheurs, format de sortie, exemples) et génère le dossier `.claude/skills/<nom>/` prêt à l'emploi. Dans Claude Code, la documentation officielle propose la version distribuée comme plugin dans le marketplace officiel (`/plugin install skill-creator@claude-plugins-official`), qui, en plus de créer la skill, l'évalue : elle exécute les cas de test avec et sans la skill dans des subagents isolés, compare deux versions à l'aveugle et suggère des corrections à la `description` quand la skill s'active sur les mauvaises demandes.

**Exemple d'usage.**

```bash
> "Je veux créer une skill qui m'aide à écrire des ADR
   (Architecture Decision Records) cohérents avec le template
   de mon équipe. Aide-moi à la mettre en place avec skill-creator."
```

#### 10.2.8 mcp-builder

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Anthropic, [`github.com/anthropics/skills/skills/mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) |
| **Licence** | Apache 2.0 |
| **Invocation** | Demandes de scaffolding de serveur MCP ou d'exposition d'une API externe |

**Description détaillée.** Méta-skill symétrique de `skill-creator` mais pour les serveurs MCP (voir le [chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)). Génère le squelette d'un serveur MCP à partir d'une description de l'API ou du service à exposer, SDK et structure de base des outils compris.

**Exemple d'usage.**

```bash
> "Construis un serveur MCP qui expose notre API
   de ticketing interne. Endpoint de base : api.mavida.local/v2.
   Opérations : list_tickets, get_ticket, create_ticket,
   add_comment. Auth via l'en-tête X-API-Key."
```

> **Note** : les deux listes changent avec le temps ; celles de cette section sont à jour au 1er octobre 2026. Pour les skills intégrées, la source de vérité est la [référence des commandes](https://code.claude.com/docs/en/commands) de Claude Code, pour les autres le dépôt [`github.com/anthropics/skills`](https://github.com/anthropics/skills), cité aussi dans l'Annexe B.

### 10.3 Les skills de la communauté : une sélection

L'écosystème produit des dizaines de skills chaque mois et la qualité est très variable. Celles qui suivent ont été sélectionnées selon des critères précis : dépôt officiel d'un auteur ou d'une organisation reconnaissable, licence open claire, documentation adéquate, activité de maintenance récente. Pour chacune, vous trouverez une fiche avec les données essentielles, une description détaillée, les cas où il vaut la peine de l'installer, ceux où ce n'est pas le cas, une appréciation éditoriale et, là où c'est utile, un exemple d'usage.

> **Avertissement** : l'écosystème évolue très vite. Les skills sélectionnées ici étaient actives et bien maintenues au moment de la rédaction (mai 2026), et le nombre d'étoiles et les licences indiqués dans les fiches se réfèrent eux aussi à cette date et n'ont pas été vérifiés à nouveau lors de la révision d'octobre 2026 ; vérifiez toujours l'état de maintenance du dépôt avant de les installer, avec la checklist complète de la [section 10.6](#106-la-sécurité-des-skills-tierces).

#### 10.3.1 Superpowers

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Jesse Vincent, [`github.com/obra/superpowers`](https://github.com/obra/superpowers) |
| **Licence** | MIT |
| **Étoiles** | ~173k |
| **Invocation** | S'active sur les tâches non triviales : nouvelles fonctionnalités, bugs complexes, refactorings structurels |

**Description détaillée.** Méthodologie complète pour agents : brainstorming → planning → TDD → review → execution. Non pas une skill unique mais un framework de skills composables qui impose un workflow structuré, multi-plateforme (Claude, Cursor, OpenAI Codex, Gemini). Il force Claude à ne pas sauter les phases d'analyse et de planification même quand la tâche semble pouvoir se résoudre d'un coup d'œil.

**Quand l'utiliser.**

- Vous développez des fonctionnalités complexes où « se jeter dans le code » mène à des réécritures
- Vous voulez un workflow rigoureux prêt à l'emploi sans construire vos conventions de zéro
- Vous travaillez en équipe, où l'adhésion à une méthodologie partagée compte

**Quand NE PAS l'utiliser.**

- Vous devez faire des modifications petites et localisées (un correctif de trois lignes ne mérite pas brainstorm + plan + TDD)
- Vous avez l'habitude d'un workflow bien rodé et voulez de la souplesse

**Mon avis.** Pour qui vient du schéma « chat + copier-coller », c'est un changement de braquet. La valeur n'est pas dans les skills prises une à une mais dans la **discipline** qu'il impose : penser avant d'écrire. Il fonctionne mieux quand c'est toute l'équipe qui l'adopte, parce qu'un développeur seul peut vite le trouver lourd pour les petites tâches quotidiennes et finir par le désactiver. À essayer sur quelques fonctionnalités non triviales avant d'en faire la base de son workflow.

**Exemple d'usage.** Après l'installation, demandez à Claude une tâche non triviale (*« Ajoute l'authentification 2FA au module de login »*). Superpowers impose la séquence brainstorm → plan → test-first → implement → review avant de toucher au code.

#### 10.3.2 Vercel Labs Agent Skills

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Vercel Labs, [`github.com/vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| **Licence** | MIT |
| **Étoiles** | ~28k |
| **Invocation** | S'active sur les fichiers React/Next.js, les demandes de code review frontend, les audits d'accessibilité |

**Description détaillée.** Paquet de 9 skills de haut niveau, surtout frontend : `react-best-practices` (40+ règles de performance), `web-design-guidelines` (100+ règles d'accessibilité et d'UX), `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` et `vercel-cli-with-tokens`. Il codifie les règles publiées par Vercel Engineering dans ses documents de bonnes pratiques.

**Quand l'utiliser.**

- Vous développez en React/Next.js de façon professionnelle et voulez du code relu selon des standards connus
- Vous devez auditer l'accessibilité ou les performances de composants déjà écrits
- Vous travaillez avec une équipe qui veut de l'uniformité sur la stack frontend

**Quand NE PAS l'utiliser.**

- La stack n'est pas React/Next.js (les règles ne s'appliquent pas)
- Vous prototypez vite et les règles ralentissent l'itération

**Mon avis.** Plus qu'une skill, c'est un **guide de style codifié** que Vercel publie gratuitement. Il s'adresse à ceux qui travaillent dans l'écosystème React : si c'est votre cas, l'investissement est nul (une commande d'installation) et le retour élevé (du code plus solide du premier coup) ; sinon, inutile de l'installer.

**Exemple d'usage.** Pendant une review, demandez *« applique `vercel-labs/web-design-guidelines` à tous les fichiers modifiés dans le dernier commit »*. Claude effectue un audit précis (focus state, contraste des couleurs, gestion des erreurs de formulaire, animations) et produit un rapport des problèmes avec référence aux règles enfreintes.

#### 10.3.3 WordPress Agent Skills

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | WordPress (organisation officielle), [`github.com/WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| **Licence** | GPL-2.0-or-later |
| **Étoiles** | ~1.4k |
| **Invocation** | Présence de `wp-config.php`, fichiers de plugin/thème, références à `block.json` ou à la REST API de WP |

**Description détaillée.** Bundle de 14 skills du domaine WordPress construites sur la documentation officielle, pour endiguer le problème connu des LLM qui génèrent des patterns WordPress obsolètes (code de l'époque WP 4.x, API ACF dépréciées, `query_posts()` à la place de `WP_Query`, etc.). Il inclut une skill « routeur » (`wordpress-router`) qui classe la tâche et l'aiguille vers la skill spécifique adéquate.

**Quand l'utiliser.**

- Vous développez des plugins ou des thèmes WordPress, en particulier avec le block editor et l'Interactivity API
- Vous voulez du code conforme à la documentation officielle et non à des patterns datés
- Vous travaillez sur des projets où la sécurité WordPress compte (capabilities, sanitize/escape, nonces)

**Quand NE PAS l'utiliser.**

- Vous ne travaillez que sur du contenu WordPress (posts, pages) et pas sur du code
- Le site est headless et WP ne sert que de CMS via REST/GraphQL (peu de bénéfice)

**Mon avis.** Pour qui fait du WordPress au quotidien, c'est la skill la plus utile qui existe. Le problème des « LLM qui génèrent des patterns WP obsolètes » est réel et coûteux (j'ai vu du code généré par IA utiliser `query_posts()` ou ACF v4 en 2026), et cette skill l'élimine à la racine. Trois étoiles sur trois pour qui travaille avec WordPress ; zéro pour les autres.

**Exemple d'usage.** Dans un projet WordPress, demandez *« Crée un nouveau bloc Gutenberg pour insérer une callout box avec icône, titre et texte »*. `wordpress-router` reconnaît le domaine et active `wp-block-development`, qui impose un `block.json` correct, la gestion des deprecations et les patterns de sécurité de la documentation officielle.

#### 10.3.4 Trail of Bits Skills

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Trail of Bits, [`github.com/trailofbits/skills`](https://github.com/trailofbits/skills) |
| **Licence** | CC-BY-SA-4.0 |
| **Étoiles** | ~5k |
| **Invocation** | Demandes d'audit de sécurité, code review pour évaluation de vulnérabilités, analyse de malware |

**Description détaillée.** 40+ skills de sécurité pour l'analyse, les tests et l'audit assistés par IA : sécurité des smart contracts, audit de code (CodeQL/Semgrep), analyse de malware, reverse engineering, sécurité mobile, techniques de vérification. Trail of Bits est l'une des sociétés de conseil en sécurité les plus reconnues dans le monde open source : ces skills codifient des méthodologies utilisées dans leurs audits professionnels.

**Quand l'utiliser.**

- Vous devez relire du code tiers avant d'intégrer une bibliothèque
- Vous êtes security engineer et voulez orchestrer CodeQL/Semgrep de façon guidée
- Vous travaillez sur des projets exposés à l'extérieur, où le risque de vulnérabilité est élevé

**Quand NE PAS l'utiliser.**

- Vous faites du développement applicatif greenfield sans exposition critique (overkill)
- Vous n'êtes pas familier des outils sous-jacents (CodeQL, Semgrep) : la skill orchestre, mais le débogage des faux positifs demande de la compétence

**Mon avis.** Une skill sérieuse pour un public sérieux. La licence CC-BY-SA-4.0 impose le share-alike sur les dérivés : si vous modifiez les skills et les redistribuez, vous êtes lié, vérifiez donc la compatibilité avec les politiques de votre entreprise. Pour qui fait de la sécurité, c'est un coup de pouce considérable ; pour les autres, c'est une boîte à outils que vous n'utiliserez probablement pas.

**Exemple d'usage.** Avant d'intégrer une bibliothèque PHP tierce, demandez *« Exécute un audit de sécurité sur le dossier `vendor/foo-lib` avec les skills de Trail of Bits. Cherche des patterns de SQLi, command injection, insecure deserialization »*. Les skills orchestrent CodeQL/Semgrep et produisent un rapport avec fichier, ligne et type de vulnérabilité.

#### 10.3.5 Caveman

| Clé | Valeur |
|---|---|
| **Auteur / dépôt** | Julius Brussee, [`github.com/JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **Licence** | MIT |
| **Étoiles** | ~24k |
| **Invocation** | Commandes `/caveman`, `/caveman lite`, `/caveman ultra` ; déclencheurs naturels du type *« talk like caveman »* |

**Description détaillée.** Skill qui force Claude à répondre en style télégraphique : pas d'articles, pas de politesses, pas de hedging, pas de méta-commentaires, seulement la substance technique. Trois niveaux de compression (`lite`, `full`, `ultra`) d'intensité croissante. La skill est chirurgicale : elle compresse la partie discursive des réponses (remplissage, articles, formules de courtoisie) mais laisse intacts les blocs de code, les termes techniques, les messages d'erreur cités et les messages de commit.

**Quand l'utiliser.**

- Coding mécanique et répétitif (refactoring, débogage, linting)
- Vous êtes un utilisateur expérimenté et n'avez pas besoin du « pourquoi » détaillé
- Vous orchestrez plusieurs agents ou des tâches en arrière-plan où la sortie verbeuse n'est que du bruit
- Vous êtes proche de la limite de votre forfait et voulez en tirer plus de sessions

**Quand NE PAS l'utiliser.**

- Vous apprenez un nouveau framework : il vous faut la pédagogie, le « pourquoi » est la valeur
- Vous découvrez un codebase inconnu : vous voulez des explications complètes
- Vous faites une revue d'architecture : vous voulez des nuances, des alternatives, des compromis

**Mon avis.** Caveman est un cas intéressant de **affirmation virale qu'il vaut la peine de bien lire**. Le README promet « 75 % de tokens économisés » et ce chiffre est devenu le nombre de référence du projet, mais il vaut mieux décomposer ce chiffre pour comprendre où l'économie atterrit vraiment sur votre facture :

| Chiffre | Ce qu'il mesure vraiment |
|---|---|
| **65 %** | Compression moyenne sur la **sortie** du modèle (plage 22-87 %, mesurée par les benchmarks du dépôt). |
| **0,6-2,5 %** | Part de tokens que la sortie représente sur le **total** d'une session Claude Code typique. Le gros de la consommation est de l'entrée : `CLAUDE.md`, historique de la conversation, fichiers lus, sortie des outils. |
| **1-2 %** | Économie nette sur la facture dans une **session interactive normale** (sortie petite, entrée dominante). |
| **jusqu'à 15-25 %** | Économie dans les scénarios **multi-agents parallèles** ou les pipelines batch headless, où la sortie devient une part plus grande du total (plus de subagents qui produisent du texte final, moins d'entrée répétée). |

En résumé : le « 75 % » viral ne s'applique qu'à une tranche minuscule de la consommation dans la plupart des sessions humaines, tandis que les chiffres plus élevés qu'on lit ici et là valent pour des scénarios particuliers, c'est-à-dire un cas non typique présenté comme typique. Le produit en soi est honnête (open source MIT, benchmarks reproductibles dans le dépôt), et le principe est ce que j'en retiens vraiment : penser à la **verbosité de l'IA comme à un coût mesurable**. Une fois qu'on commence à raisonner ainsi, on écrit des `CLAUDE.md` plus légers, des prompts plus ciblés, et l'efficacité augmente même sans plugin.

**Exemple d'usage.** Réponse normale de Claude (69 tokens) :

> *"The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using `useMemo` to memoize the object."*

Réponse en mode Caveman (19 tokens) :

> *"New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."*

Même diagnostic, même solution, pas de remplissage.

#### Les cinq skills en un coup d'œil

| Skill | Licence | Quand l'utiliser |
|---|---|---|
| Superpowers | MIT | Fonctionnalités complexes et équipes qui veulent un workflow rigoureux (brainstorm → plan → TDD) |
| Vercel Labs Agent Skills | MIT | Développement React/Next.js professionnel, audits d'accessibilité et de performance |
| WordPress Agent Skills | GPL-2.0-or-later | Plugins et thèmes WordPress, block editor, sécurité WordPress |
| Trail of Bits Skills | CC-BY-SA-4.0 | Audits de sécurité, revue de code tiers, orchestration de CodeQL/Semgrep |
| Caveman | MIT | Coding mécanique, utilisateurs expérimentés, pipelines multi-agents où la sortie verbeuse est du bruit |

### 10.4 Installer et gérer les skills

Les skills s'installent de deux manières selon la façon dont elles sont distribuées, et vivent à trois emplacements (quatre avec le niveau enterprise).

**Plugin marketplace** : quand une skill est empaquetée comme plugin (cas typique des skills communautaires les plus structurées), on ajoute le marketplace et on installe le plugin qui la contient, en indiquant le plugin et le marketplace avec la syntaxe `plugin@marketplace` :

```bash
# Ajoute le marketplace de l'auteur
claude plugin marketplace add owner/repo

# Installe le plugin qui contient la skill
claude plugin install <plugin>@<marketplace>
```

Les skills d'un plugin ont un nom préfixé, `/nom-plugin:nom-skill`, et n'entrent donc pas en conflit avec les vôtres (les plugins sont traités au [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables)).

**Copie manuelle** : pour les skills custom ou expérimentales, il suffit de créer le dossier au bon endroit :

```
~/.claude/skills/<nom>/SKILL.md           # personnelle (tous vos projets)
.claude/skills/<nom>/SKILL.md             # projet (à committer)
<sous-dossier>/.claude/skills/<nom>/      # imbriquée (monorepo)
```

À celles-ci s'ajoute le niveau **enterprise**, distribué par l'organisation dans le répertoire des managed settings. Quand deux skills ont le même nom, **enterprise l'emporte sur personnelle et personnelle sur projet** : avec une skill `deploy` à la fois dans `~/.claude/skills/` et dans le `.claude/skills/` du projet, `/deploy` exécute la personnelle. Une skill portant le même nom qu'un fichier de `.claude/commands/` prévaut sur la commande, et une skill à vous portant le nom d'une skill intégrée la remplace (mais n'en remplace pas les alias).

Les skills imbriquées sont chargées de façon différée : celles d'un `.claude/skills/` situé sous le répertoire de démarrage n'apparaissent pas au début de la session, mais la première fois que Claude lit ou modifie un fichier dans ce sous-dossier, et restent disponibles à partir de là. Enfin, Claude Code surveille les dossiers des skills : si vous ajoutez, modifiez ou supprimez une skill dans `~/.claude/skills/` ou dans le `.claude/skills/` du projet, la modification s'applique dès la session en cours, sans redémarrage ; si vous créez un dossier de skills qui n'existait pas au démarrage, il faut `/reload-skills`.

#### Où chercher de nouvelles skills

L'écosystème grandit très vite ; les sources les plus fiables à ce jour sont celles-ci :

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)** : dépôt officiel d'Anthropic, le premier endroit à consulter
- **Marketplace officiel `claude-plugins-official`** : plugins sélectionnés par Anthropic, dont `skill-creator` (voir le [chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables))
- **Marketplaces de plugins publics** : les auteurs de skills matures publient souvent un marketplace dédié (Trail of Bits, Vercel Labs, JuliusBrussee pour Caveman)
- **Topics GitHub `claude-skills` et `agent-skills`** : utiles pour une exploration ciblée

Avant d'installer quoi que ce soit de tiers, lisez la [section 10.6](#106-la-sécurité-des-skills-tierces).

### 10.5 Créer une Skill personnalisée

Rien n'interdit d'écrire ses propres skills : c'est même là que Claude Code devient vraiment « le vôtre ». Prenons un exemple de bout en bout d'une skill `mavida-wordpress` qui codifie les conventions de votre équipe.

**Étape 1, scaffolding** :

```bash
# Skill de projet (à committer) ou personnelle (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Étape 2, écrire `SKILL.md`** dans `.claude/skills/mavida-wordpress/SKILL.md` :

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
- Versions minimales : PHP 8.2, WordPress 6.4

## Patterns obligatoires
- Tous les nouveaux blocs doivent avoir block.json + edit.js + save.js + style.scss
- Sanitize/escape rigoureux : `sanitize_text_field` en entrée, `esc_html`/`esc_attr` en sortie
- Nonce sur tous les formulaires et les actions AJAX
- Vérification des capabilities avec `current_user_can()` avant toute opération privilégiée

## Patterns à éviter
- `query_posts()` (déprécié) : utiliser `WP_Query`
- Fonctions qui contournent le cache : `wp_cache_flush()` seulement dans les seeds, jamais au runtime
- Chargement de JS inline via wp_head : toujours via `wp_enqueue_script`

## Commandes de build courantes
- `npm run build` : build des blocs en production
- `composer test` : PHPUnit + PHPStan niveau 6
- `wp-env start` : environnement de développement local
```

**Étape 3, vérification** : ouvrez Claude Code dans un projet WordPress et demandez une modification banale (par ex. « Ajoute une metabox au post type Article »). Si la skill est bien écrite, vous verrez Claude appliquer automatiquement les conventions (vérification des capabilities, sanitize, enqueue corrects) sans que vous le lui ayez demandé explicitement. Vous pouvez aussi l'invoquer directement avec `/mavida-wordpress` suivi de la demande.

Pour vérifier que la skill est chargée, utilisez `/skills`, qui liste les skills disponibles : en tapant, vous filtrez la liste par nom, description ou provenance, avec `t` vous la triez par nombre de tokens et avec `Space` vous changez la visibilité d'une skill pour Claude et dans le menu `/` (le choix est enregistré dans `.claude/settings.local.json`). Deux commandes complètent la maintenance : `/reload-skills` réexamine les dossiers des skills et des commandes quand vous avez ajouté des skills que la session n'a pas encore vues, tandis que `/skill-doctor` (depuis la v2.1.261) montre combien de contexte coûte chaque skill et combien de fois elle a été utilisée, de façon à repérer celles à désactiver.

Le même schéma vaut pour d'autres skills d'équipe qui seront utiles au quotidien :

```
.claude/skills/
├── mavida-wordpress/          # conventions WP
│   └── SKILL.md
├── n8n-workflow/              # patterns pour les workflows N8N
│   └── SKILL.md
└── php-legacy-review/         # checklist de refactoring PHP legacy
    └── SKILL.md
```

Une skill bien écrite est un morceau de « mémoire d'équipe » qui survit aux changements de session, de développeur et, de plus en plus souvent, d'outillage. Quand un prompt que vous utilisez souvent devient une règle à imposer systématiquement, c'est le signal qu'il vaut la peine de le promouvoir en skill (voir aussi la réflexion sur la « promotion » du prompt dans la [section 6.9](06-prompt-engineering.md#69-promouvoir-un-prompt-quand-il-va-dans-claudemd-ou-dans-une-commande-personnalisée)).

### 10.6 La sécurité des skills tierces

Une skill tierce est du code qui entre dans le contexte de Claude et peut influencer ses décisions : elle peut **demander à Claude d'appeler des outils aux effets réels** (Bash, système de fichiers, WebFetch) et, dans deux cas, agir sans que confirmation vous soit demandée. Le premier est le champ `allowed-tools`, qui **pré-approuve** les outils listés pour le tour où la skill est invoquée (il ne limite pas ceux qui sont disponibles, qui restent tous utilisables) ; le trust du workspace ne le bloque pas, si bien qu'une skill committée dans un dépôt peut s'accorder un accès large même dans un dossier auquel vous n'avez jamais fait confiance. Le second est constitué des commandes inline `` !`commande` ``, exécutées avant que Claude ne lise la skill : elles ne demandent pas de confirmation, mais passent tout de même par vos règles de permission, et hors de l'auto mode une commande non autorisée interrompt l'invocation. Traitez-la comme vous traiteriez une bibliothèque que vous incluez dans `composer.json` ou `package.json` : avec la même diligence.

**Checklist avant d'installer une skill tierce :**

- **Code review obligatoire** : lisez `SKILL.md` en entier et inspectez tous les scripts auxiliaires (Python, Bash, JS) présents dans le dossier, en cherchant des références à des commandes destructives, à de l'exfiltration de données et à des appels vers des domaines externes non documentés.
- **Licence compatible** : vérifiez que la licence de la skill est compatible avec votre projet et avec d'éventuelles clauses de NDA. CC-BY-SA (comme Trail of Bits) impose le share-alike sur les dérivés ; GPL-2.0 (comme WordPress agent-skills) a des implications copyleft connues ; MIT (Vercel Labs, Superpowers) est en général la plus permissive.
- **Santé du dépôt** : vérifiez la date du dernier commit, le nombre d'étoiles, le rapport entre issues ouvertes et fermées et la présence de security advisories, parce qu'une skill abandonnée depuis un an est un risque pour tout codebase qui l'utilise activement.
- **Permissions demandées** : examinez `allowed-tools` dans le frontmatter, parce que certaines skills se pré-approuvent des outils puissants (Bash sans restriction, WebFetch sur des domaines externes, écriture globale) ; comparez-les avec la politique de votre `settings.json` (voir le [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous)) et rejetez les skills qui demandent plus qu'elles ne le justifient. Les règles de permission valent aussi pour les skills : `Skill(nom)` désigne une skill précise, `Skill(nom *)` la même avec n'importe quel argument, et une règle deny sur `Skill` empêche Claude d'en invoquer aucune.
- **Commandes inline sous contrôle** : le paramètre `"disableSkillShellExecution": true` remplace chaque `` !`commande` `` des skills personnelles, de projet et des plugins par un espace réservé au lieu de l'exécuter (les skills intégrées et enterprise ne sont pas concernées) ; il est pensé surtout pour les managed settings, où les utilisateurs ne peuvent pas le contourner.
- **Sandbox en dev** : testez les nouvelles skills sur un projet jetable avant de les installer globalement dans `~/.claude/skills/`. S'il faut une couche de défense supplémentaire, un hook `PreToolUse` (voir le [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) peut bloquer les commandes que la skill tente d'exécuter hors du périmètre autorisé.

Le schéma mental est le même que celui que vous appliqueriez à n'importe quelle dépendance : on n'inclut pas de code qu'on n'a pas lu, on ne fait pas confiance à un auteur seulement parce qu'il a beaucoup d'étoiles et on n'active pas plus que nécessaire. La différence est qu'ici le « code » est une instruction en langage naturel que Claude lira et exécutera, et le langage naturel est ambigu par définition : d'où une double vigilance.

---

> ← [9. Sécurité, permissions et garde-fous](09-securite.md) | [Sommaire](README.md) | [11. MCP : intégrer des services externes](11-mcp.md) →
