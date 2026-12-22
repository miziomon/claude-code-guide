# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) | [Sommaire](README.md) | [15. Workflows avancés et astuces](15-workflows-avances.md) →

---

## 14. Plugins : des paquets distribuables

Les plugins sont le mécanisme que Claude Code utilise pour **distribuer et installer des extensions** : skills, serveurs MCP, subagents personnalisés et commandes slash, tous regroupés dans un seul paquet installable avec une commande. Si la skill enseigne à Claude *quoi faire* ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) et si MCP lui dit *avec quoi parler* ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)), le plugin est le **conteneur** qui les rassemble et les distribue. Pour qui vient du monde du développement : pensez au plugin comme au paquet npm/Composer de l'écosystème Claude Code.

### 14.1 Les mécanismes d'extension de Claude Code : une carte

À ce stade du livre, vous avez vu **les quatre** mécanismes d'extension de Claude Code que le plugin vient empaqueter : les **Skills** ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)), les **MCP** ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)), les **Subagents** ([chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) et les **Hooks** ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)). Avant d'entrer dans les plugins, il vaut mieux les replacer sur une carte unique, pour comprendre où chacun opère et quelle relation il entretient avec le conteneur que nous allons examiner.

| Mécanisme | Ce qu'il fait / où il agit | Où il vit | Comment il se distribue |
|------------|------------------------|-----------|----------------------|
| **Skill** ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) | Étend ce que Claude *sait faire* | Markdown + scripts locaux | Dossier dans le système de l'utilisateur, plugin |
| **MCP** ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)) | Expose les outils/données de systèmes externes | Serveur (local stdio ou distant HTTP ; SSE legacy) | Protocole ouvert, n'importe quel langage |
| **Subagent** ([chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) | Exécute un travail spécialisé en isolation | Markdown avec frontmatter YAML dans `.claude/agents/` | Fichier de config, plugin |
| **Hook** ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) | Intercepte les événements du cycle de vie | `settings.json` `hooks` | Config locale, plugin |
| **Mod** ([section 14.8](#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur)) | Modifie l'interface et le comportement de l'intérieur de Claude Code | Module JavaScript/TypeScript dans un plugin | Marketplace, dépôt Git |
| **Plugin** (ce chapitre) | Paquet qui regroupe les quatre autres | Dossier avec manifeste + contenu | Marketplace, dépôt Git |

Vue d'ensemble : le **Plugin** est le conteneur, et les quatre autres sont les **contenus** qui peuvent être regroupés dans un plugin. Un plugin « GitHub PR Assistant » peut contenir une skill de revue, un serveur MCP qui parle à l'API GitHub, un subagent spécialisé dans la rédaction de descriptions de PR et une commande slash `/review` qui orchestre le tout, distribués comme un seul paquet. La ligne des **mods** est un cas particulier : il ne s'agit pas d'un cinquième contenu à côté des autres, mais des plugins qui embarquent du code exécuté dans Claude Code, capable d'en changer l'interface et le comportement ; nous les verrons dans la [section 14.8](#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur).

Les quatre mécanismes du tableau sont les contenus les plus courants, mais pas les seuls. Selon la référence officielle des plugins (consultée le 30 octobre 2026), un plugin peut aussi embarquer des serveurs LSP pour la code intelligence (`.lsp.json`), des output styles, des workflows (voir [section 15.11](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques)), des thèmes et des monitors (ces deux derniers encore déclarés expérimentaux), des exécutables dans le dossier `bin/`, qui entrent dans le `PATH` de l'outil Bash tant que le plugin est actif, et un `settings.json` avec quelques valeurs par défaut, limitées pour l'instant aux réglages `agent` et `subagentStatusLine`.

### 14.2 Ce qu'est un plugin et pourquoi il existe

Un plugin naît pour résoudre un problème pratique : quand une personne ou une organisation maintient un ensemble de skills, de serveurs MCP et de workflows personnalisés, les distribuer un par un est peu commode. Le consommateur doit trouver le dépôt de la skill, copier les fichiers dans `.claude/skills/`, configurer le serveur MCP dans le `settings.json`, enregistrer les commandes slash : autant d'étapes séparées qui ne passent pas à l'échelle si l'auteur met souvent à jour les composants.

Le plugin standardise tout cela :

- **Une seule installation** rassemble tous les composants
- **Versionnement centralisé** : l'auteur publie une nouvelle version et vous faites `claude plugin update <nom-plugin>@<marketplace>`, ou vous la recevez automatiquement si le marketplace a l'auto-update actif, ce qui vaut par défaut seulement pour les marketplaces officiels d'Anthropic (sauf `knowledge-work-plugins` et `first-party-plugins`) et pour ceux ajoutés depuis claude.ai
- **Désinstallation propre** : tout est retiré d'un seul coup
- **Marketplace partagé** : les auteurs publient le plugin sur un marketplace public ou privé

Les plugins sont particulièrement précieux pour les **organisations** qui veulent distribuer à leurs équipes un ensemble cohérent d'extensions (skills d'entreprise + MCP pour les API internes + subagents spécialisés), et pour les **auteurs de la communauté** qui produisent des paquets thématiques (Vercel Labs, WordPress Agent Skills, JuliusBrussee/caveman sont tous distribués comme plugins).

### 14.3 Anatomie d'un plugin

Un plugin est un dossier à la structure standardisée. Exemple minimal :

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # manifeste du plugin (optionnel)
├── skills/                # skills incluses (optionnel)
│   └── my-skill/
│       └── SKILL.md
├── agents/                # subagents personnalisés (optionnel)
│   └── my-agent.md
├── commands/              # commandes slash personnalisées (optionnel)
│   └── my-command.md
├── hooks/
│   └── hooks.json         # hooks (optionnel)
├── bin/                   # exécutables dans le PATH (optionnel)
├── .mcp.json              # serveurs MCP inclus (optionnel)
├── .lsp.json              # serveurs LSP inclus (optionnel)
├── settings.json          # valeurs par défaut du plugin (optionnel)
└── README.md              # documentation
```

Le fichier **`.claude-plugin/plugin.json`** est le manifeste qui déclare les métadonnées du plugin. Il est au format JSON et vit dans le sous-répertoire `.claude-plugin/`, qui ne contient que ce fichier : tous les répertoires des composants restent à la racine du plugin. Le manifeste est même optionnel : s'il manque, Claude Code découvre lui-même les composants dans les répertoires conventionnels (`skills/`, `agents/`, `commands/`, `hooks/hooks.json`, `.mcp.json` et les autres de la structure standard) et prend le nom du plugin dans l'entrée du marketplace ou, si vous chargez le plugin avec `--plugin-dir`, dans le nom du dossier. Dans le manifeste, le seul champ obligatoire est `name`, en kebab-case et sans espaces, `@` ni `:` :

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Plugin d'exemple",
  "author": {
    "name": "Maurizio Pelizzone",
    "email": "maurizio@mavida.com"
  },
  "homepage": "https://github.com/mavida/my-plugin",
  "license": "MIT"
}
```

Il n'existe pas d'inventaire obligatoire des composants dans le manifeste : ils sont découverts automatiquement dans les répertoires conventionnels, et les champs optionnels comme `skills`, `commands`, `agents`, `hooks` et `mcpServers` servent à déclarer des chemins alternatifs ou des définitions inline. Attention toutefois à la sémantique, qui n'est pas uniforme : `commands`, `agents`, `outputStyles` et `workflows` **remplacent** le répertoire par défaut (si vous définissez `commands`, le dossier `commands/` n'est plus lu, sauf à le lister explicitement), `skills` **s'ajoute** au parcours de `skills/`, tandis que `hooks`, `mcpServers` et `lspServers` **fusionnent** avec le fichier par défaut. Pour les nouveaux plugins, la documentation recommande `skills/` à la place de `commands/`. Les serveurs MCP se déclarent dans un fichier `.mcp.json` à la racine du plugin (même format que la configuration MCP standard) ou inline dans `mcpServers`, en utilisant la variable `${CLAUDE_PLUGIN_ROOT}` pour référencer les scripts et binaires internes au plugin ; comme ce dossier change à chaque mise à jour, l'état persistant (dépendances installées, cache, code généré) va plutôt dans `${CLAUDE_PLUGIN_DATA}`, c'est-à-dire `~/.claude/plugins/data/<id>/`, qui survit aux mises à jour et qui, par défaut, est supprimé à la désinstallation.

Parmi les champs du manifeste ajoutés dans les versions récentes, on trouve `displayName` (le nom affiché dans l'interface, sans contrainte de format), `defaultEnabled` (depuis la v2.1.154, `false` installe le plugin désactivé), `dependencies` (d'autres plugins qui doivent être actifs), `userConfig` (des valeurs que Claude Code demande à l'utilisateur à l'activation, par exemple un token marqué `sensitive`) et `channels` (des canaux de messages liés à un serveur MCP du plugin). Un détail qui surprend : un `CLAUDE.md` à la racine du plugin n'est pas chargé comme contexte ; les instructions qui doivent parvenir à Claude vont dans une skill. À l'installation, le plugin est copié dans le cache des plugins et ses composants deviennent disponibles dans toutes les sessions, préfixés par le nom du plugin (la commande slash `hello` du plugin `hello-world` devient `/hello-world:hello`).

### 14.4 Les marketplaces de plugins

Un **marketplace** est un index publié de plugins disponibles, typiquement un dépôt Git avec une structure attendue. Claude Code prend en charge :

- **Les marketplaces d'Anthropic**, au nombre de trois : l'officiel `claude-plugins-official` (dépôt `anthropics/claude-plugins-official`, avec des plugins d'Anthropic, de partenaires et d'autres auteurs), que Claude Code ajoute de lui-même au premier lancement d'une session interactive dans le terminal ; le marketplace communautaire `claude-community` (dépôt `anthropics/claude-plugins-community`, avec des plugins tiers soumis à Anthropic) ; le marketplace de démonstration `claude-code-plugins` (dépôt `anthropics/claude-code`, quelques plugins d'exemple, presque tous présents aussi dans l'officiel). Les deux derniers doivent être ajoutés à la main, et le nom à utiliser après `@` est celui du marketplace, pas celui du dépôt
- **Les marketplaces tiers** (Vercel Labs, Trail of Bits, JuliusBrussee), qu'Anthropic ne vérifie pas
- **Les marketplaces privés** de l'organisation (un dépôt Git interne avec les plugins de l'entreprise)

Commandes de base (les commandes slash s'utilisent en session, les commandes `claude plugin ...` depuis le terminal) :

```bash
# Ajoute le marketplace communautaire (nom : claude-community)
/plugin marketplace add anthropics/claude-plugins-community

# Explore les plugins disponibles (ouvre le panneau interactif)
/plugin

# Ouvre le détail du plugin, où vous choisissez la portée et installez
/plugin install <nom-plugin>@<nom-marketplace>

# Ajoute le marketplace et installe en une étape (v2.1.275)
/plugin install <nom-plugin> --marketplace <owner>/<repo>

# Depuis le terminal : installe (portée par défaut : user)
claude plugin install <nom-plugin>@<marketplace> --scope project

# Depuis le terminal : met à jour, liste, désinstalle
claude plugin update <nom-plugin>@<marketplace>
claude plugin list
claude plugin uninstall <nom-plugin>@<marketplace>
```

En session, `/plugin install` n'installe pas tout de suite : la commande ouvre le panneau `/plugin` sur le détail du plugin, qui affiche la description et, quand elle est disponible, la rubrique **Will install** avec les commandes, agents, skills, hooks et serveurs MCP et LSP qui seront ajoutés ; pour les plugins du marketplace officiel apparaissent aussi **Last updated** et **Context cost**, une estimation des tokens ajoutés à chaque tour et de ceux chargés quand skills et agents entrent en jeu. De là, vous choisissez la portée :

- **user** : vous, dans tous les projets de la machine (entrée dans `~/.claude/settings.json`)
- **project** : tous les collaborateurs du dépôt (entrée dans `.claude/settings.json`, à commiter)
- **local** : vous seul, dans ce dépôt seulement (entrée dans `.claude/settings.local.json`)

Si le même plugin est défini à plusieurs niveaux, local l'emporte sur project et project sur user. Le panneau est organisé en onglets : **Discover** pour chercher parmi les plugins des marketplaces ajoutés, **Installed** pour activer, désactiver, mettre à jour ou désinstaller, **Marketplaces** pour gérer les catalogues et leur auto-update, **Errors** pour les plugins qui ne se chargent pas. Depuis le terminal, les mêmes opérations passent par `claude plugin install`, `enable`, `disable` et `uninstall`, tous avec `--scope`, tandis que `claude plugin details <nom>` (depuis la v2.1.139) affiche l'inventaire des composants et le coût estimé en tokens par session. Ce qui se passe après l'installation (copie dans le cache des plugins, composants préfixés) a été vu dans la [section 14.3](#143-anatomie-dun-plugin).

### 14.5 Créer un plugin personnalisé

Prenons la structure minimale d'un plugin de démonstration ; le scénario est un plugin « hello-world » qui contient une seule commande slash `/hello` et une skill de bienvenue.

**Étape 1 : créez le dossier et le manifeste** dans `~/my-plugins/hello-world/.claude-plugin/plugin.json` :

```json
{
  "name": "hello-world",
  "version": "0.1.0",
  "description": "Plugin d'exemple",
  "author": { "name": "Maurizio Pelizzone" },
  "license": "MIT"
}
```

Les composants n'ont pas à être déclarés : il suffit que `skills/` et `commands/` existent à la racine du plugin pour qu'ils soient découverts automatiquement.

**Étape 2 : ajoutez la skill** dans `skills/hello-skill/SKILL.md` :

```markdown
---
name: hello-skill
description: "Use this skill when the user asks for greetings or examples of plugin usage."
---

# Hello Skill

Quand l'utilisateur demande des exemples de plugin ou des salutations, répondez avec :
- Une brève salutation
- Une note indiquant que cette réponse vient d'une skill installée via un plugin
```

**Étape 3 : ajoutez la commande slash** dans `commands/hello.md` :

```markdown
---
description: "Salutation rapide du plugin hello-world"
---

Saluez l'utilisateur de façon amicale et rappelez que cette commande vient
du plugin hello-world (version 0.1.0).
```

**Étape 4 : chargez-le localement pour le tester** (sans le publier) :

```bash
# Charge le plugin pour la session courante, sans l'installer
claude --plugin-dir ~/my-plugins/hello-world
```

En session, tapez `/hello-world:hello` (les commandes des plugins sont préfixées par le nom du plugin) et vous devriez voir la salutation ; après chaque modification des fichiers du plugin, `/reload-plugins` recharge les composants sans redémarrer (si le rechargement devait changer les outils MCP et invalider le cache des prompts, Claude Code s'arrête et demande `/reload-plugins --force`). Demandez ensuite à Claude quelque chose qui active la skill (la `description` parle de « greetings ») et vous devriez voir la réponse mentionner explicitement qu'elle vient du plugin.

**Étape 5 : validez le plugin** avant de le distribuer :

```bash
# Contrôle le manifeste, les chemins et les serveurs MCP déclarés
claude plugin validate ~/my-plugins/hello-world --strict
```

La commande répond `Validation passed`, `Validation passed with warnings` ou `Validation failed` et se termine avec un code de sortie utilisable en CI ; `--strict` transforme en erreurs les avertissements, comme un champ inconnu ou un nom qui n'est pas en kebab-case. Dans cet exemple, j'ai utilisé `commands/` parce que c'est le cas le plus simple à lire, mais pour un nouveau plugin la documentation recommande d'écrire les commandes aussi sous forme de skills.

### 14.6 Distribuer un plugin

Une fois que le plugin fonctionne localement, le distribuer demande trois étapes :

1. **Publiez le dépôt Git** avec la structure du plugin à la racine ; le manifeste se trouve dans `.claude-plugin/plugin.json`.
2. **Créez un marketplace** (même minimal : un second dépôt Git avec un fichier `.claude-plugin/marketplace.json` qui liste vos plugins) :

```json
{
  "name": "mavida",
  "owner": {
    "name": "Mavida snc"
  },
  "plugins": [
    {
      "name": "hello-world",
      "source": {
        "source": "github",
        "repo": "mavida/hello-world"
      },
      "description": "Plugin d'exemple Mavida"
    }
  ]
}
```

Le champ `source` indique où télécharger chaque plugin et accepte plusieurs formes : un chemin relatif (`"./plugins/hello-world"`) pour un plugin qui se trouve dans le même dépôt que le marketplace, `github` pour un dépôt GitHub dédié, `git-subdir` pour un sous-dossier d'un autre dépôt, comme un monorepo, puis `url` (un dépôt Git sur n'importe quel hébergeur), `archive` (un zip téléchargé via HTTPS), `npm` (un paquet npm) et `command` (un répertoire produit par une commande exécutée sur la machine de celui qui installe, que Claude Code affiche et fait accepter avant de l'exécuter). Deux règles évitent la plupart des installations ratées : les chemins relatifs s'écrivent à partir de la racine du marketplace, c'est-à-dire le dossier qui contient `.claude-plugin/`, et le `name` de l'entrée dans le marketplace doit coïncider avec le `name` du `plugin.json`. Avant de publier, lancez `claude plugin validate` aussi sur le dossier du marketplace, en sachant que certains problèmes n'apparaissent qu'après : un `repo` erroné, par exemple, se découvre à l'installation. Les noms réservés aux marketplaces officiels, comme `claude-plugins-official`, passent eux aussi la validation, mais sont refusés quand vous ajoutez le marketplace.

3. **Documentez l'installation** dans le README :

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

Pour la gestion des versions, une règle simple : si vous définissez le champ `version` dans `plugin.json`, les utilisateurs ne reçoivent la mise à jour que lorsque vous l'incrémentez ; si vous l'omettez, chaque commit Git compte comme une nouvelle version.

### 14.7 La sécurité des plugins tiers

Un plugin peut contenir du **code exécutable** (serveurs MCP en Python/Node, hooks en Bash, scripts auxiliaires dans les skills). Installer un plugin tiers, c'est faire confiance à son auteur avec les permissions que le plugin demandera, selon les mêmes critères que pour les skills (voir [section 10.6](10-skills.md#106-la-sécurité-des-skills-tierces)).

Trois règles pratiques :

- **Auditez avant d'installer**. Lisez le manifeste, inspectez les skills incluses, vérifiez ce que lancent les serveurs MCP ; l'encadré **Will install** du panneau `/plugin` et, une fois le plugin installé, `claude plugin details <nom>` vous donnent l'inventaire des composants sans ouvrir les fichiers un par un. Une check-list : que contient le `plugin.json` et quels répertoires de composants sont présents (skills, hooks, `.mcp.json`) ? Les skills demandent-elles l'accès à des outils sensibles ? Les serveurs MCP contactent-ils des services externes auxquels vous ne voudriez pas confier vos identifiants ?
- **Vérifiez la santé du dépôt** de l'auteur selon les mêmes critères indiqués pour les skills dans la [section 10.6](10-skills.md#106-la-sécurité-des-skills-tierces).
- **Utilisez des marketplaces privés** pour l'usage en entreprise. Pour des plugins contenant des secrets d'entreprise (clés API, URL internes), gardez le marketplace sur un dépôt Git d'entreprise, non public.

Anthropic ne vérifie pas les marketplaces tiers, la vérification reste donc à votre charge. Pour les plugins d'organisations connues (Anthropic, Vercel Labs, WordPress), le risque est plus faible, pas nul : elles publient sous leur nom, le code est examiné par la communauté, les mises à jour sont régulières. Pour les plugins individuels, appliquez la même prudence que pour une bibliothèque tierce.

Une protection supplémentaire : les outils MCP exposés par les plugins entrent dans le système de permissions de Claude Code ([chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous)), vous pouvez donc interdire précisément les opérations destructives avec `permissions.deny` sur des patterns `mcp__<server>__<tool>` (voir la [section 11.6](11-mcp.md#116-considérations-de-sécurité-et-dexploitation) pour des exemples).

### 14.8 Les mods : des plugins qui modifient Claude Code de l'intérieur

Tout ce que nous avons vu jusqu'ici travaille **de l'extérieur** de Claude Code : une skill fournit des instructions que Claude lit, un serveur MCP met des outils à sa disposition, un hook des paramètres ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) lance un script ou appelle une URL quand un événement survient. Depuis la v2.1.287, il existe une façon supplémentaire d'étendre l'outil, à côté des skills, des serveurs MCP, des subagents et des hooks, qui renverse la perspective : les **mods**. Un mod est un plugin qui contient un module JavaScript ou TypeScript exécuté **dans** le processus de Claude Code, et c'est précisément pour cela qu'il peut faire des choses interdites aux autres mécanismes, à commencer par dessiner dans l'interface.

#### Le fonctionnement, en bref

Le module d'un mod enregistre des fonctions, que la documentation appelle une fois encore **hooks** (pour les distinguer, ceux du chapitre 13 deviennent les « hooks des paramètres »), chacune liée à un événement : Claude s'apprête à appeler un outil, l'utilisateur a envoyé un prompt, Claude Code s'apprête à dessiner le spinner. Quand l'événement se produit, le hook reçoit le contrôle avant que Claude Code n'agisse et peut faire trois choses : **l'observer** et le laisser se poursuivre tel quel, **le réécrire** avant de le transmettre, ou **y répondre** à sa place, de sorte que le comportement habituel ne soit pas exécuté. Les hooks d'un même mod partagent les variables du module, si bien que ce que l'un enregistre, un autre peut l'afficher : un hook compte les appels aux outils, un second dessine le compteur à côté du spinner. Un mod minimal tient en trois fichiers (le manifeste `plugin.json`, un `hooks.json` qui indique où se trouve le code, et le module proprement dit), n'exige pas de phase de build et, comme presque tout dans ce livre, peut être écrit par Claude en le lui décrivant avec des mots, grâce à la skill incluse `plugin-authoring`.

#### Ce que l'on peut modifier

Les parties sur lesquelles un mod peut intervenir se répartissent en trois groupes.

- **Ajouter des éléments à l'interface** : un panneau latéral à côté du transcript, un bandeau au-dessus de la zone de saisie du prompt, une ligne d'état, des notifications temporaires (toasts) et des lignes dans le transcript, avec des onglets, des boutons et des champs de texte pour interagir.
- **Redessiner ce que Claude Code dessine déjà** : les messages, la ligne qui représente un appel à un outil, le spinner, la fenêtre dans laquelle Claude pose des questions, les suggestions et les étiquettes des modes dans le footer, en en changeant un détail, en les remplaçant entièrement ou en les laissant tels quels.
- **Intervenir sur le comportement** : suspendre un appel à un outil pour poser une question à l'utilisateur, répondre sans exécuter l'outil, réécrire un prompt, envoyer une requête à un autre modèle, ou ajouter une commande `/` qui exécute immédiatement votre code, sans tour de Claude, même pendant que Claude travaille.

Deux zones restent hors de portée par choix de conception, et c'est un choix à saluer : la zone où vous écrivez et la demande de permission. Un mod peut changer le style de presque tout, mais pas ce que le dialogue des permissions vous montre.

#### Un exemple : un bandeau avec la consommation toujours visible

Pour comprendre ce que cela signifie en pratique, prenons un mod que j'ai écrit pour mon usage personnel, **usage-band**, décrit [sur mon blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). Le problème dont il naît est banal et familier : pour savoir combien de contexte il reste, combien de temps avant la réinitialisation des limites de l'abonnement ou combien a coûté la dernière opération, il faut lancer `/context` ou `/usage` et lire un panneau. Le mod met tout cela dans un **bandeau au-dessus du prompt**, toujours visible : le pourcentage consommé des plafonds de cinq heures et hebdomadaire avec l'heure de réinitialisation (données disponibles seulement avec un abonnement), le remplissage de la fenêtre de contexte, le temps restant avant l'expiration du cache du prompt, avec un compte à rebours, les tokens de la dernière opération avec un coût indicatif, et enfin le dossier, le modèle et l'effort en cours. Les valeurs changent de couleur selon des seuils précis (vert sous 70 %, jaune jusqu'à 90 %, rouge au-delà), un bouton masque les éléments d'environnement et un clic sur les tokens ouvre le détail entre entrée, sortie et lectures depuis le cache.

Sous le capot, le schéma est celui décrit plus haut : une douzaine d'événements met à jour un état partagé et un seul hook dessine le bandeau, en l'adaptant au thème du terminal, tandis qu'une commande `/usage-band` l'affiche ou le masque. Rien de tout cela ne pourrait s'obtenir avec une skill ou un serveur MCP, et une status line personnalisée (`/statusline`) s'arrêterait à une ligne de texte sans interaction. D'autres exemples donnent une idée de l'éventail des possibilités : Anthropic publie dans le dépôt `claude-code-playground` des mods d'exemple comme `blast-radius`, qui intercepte une commande risquée comme `rm -rf` ou un force push et montre ce qu'elle modifierait, avec les boutons pour continuer ou annuler, et `replay-theater`, qui ajoute un `/replay` pour rejouer pas à pas les modifications du dernier tour.

#### Où ils fonctionnent et comment les installer

Les mods exigent la v2.1.287 ou ultérieure et sont actifs par défaut dans la CLI, dans l'onglet Code de l'application de bureau et dans l'extension pour VS Code. Dans `claude -p` et dans l'Agent SDK, les hooks sont exécutés, mais rien n'est dessiné. Ils s'installent exactement comme n'importe quel autre plugin, depuis un marketplace avec `/plugin install` ([section 14.4](#144-les-marketplaces-de-plugins)) ; si vous les installez depuis le shell pendant qu'une session est ouverte, il suffit de lancer `/reload-plugins` dans cette session pour les charger, tandis qu'en cours de développement `claude --plugin-dir` charge un dossier pour une seule session. Certaines fonctions de Claude Code sont elles-mêmes des mods, listés sous **Built-in** dans l'onglet Installed de `/plugin` : le panneau de `/diff`, le chargement d'`AGENTS.md` et *You should know*, un agent secondaire, désactivé par défaut, qui signale au-dessus du prompt ce que vous ou Claude pourriez avoir négligé.

#### Sécurité : du code qui s'exécute avec vos permissions

Tout ce que la [section 14.7](#147-la-sécurité-des-plugins-tiers) dit des plugins vaut pour les mods, avec une circonstance aggravante : le code tourne **dans** Claude Code et **sans sandbox**. Un mod peut lire et écrire vos fichiers, lancer des processus, faire des requêtes réseau, lire les variables d'environnement et les paramètres (clés API comprises), voir chaque prompt et chaque appel à un outil, et même approuver un appel avant qu'on vous le demande. La sandbox Bash du [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous) isole les commandes de Claude, pas les processus lancés par un mod. Avant d'en installer un, mieux vaut donc lancer `claude plugin validate` sur son dossier : sans l'exécuter, la sortie liste dans les lignes `hooks:` et `calls:` les événements que le mod gère et ce qu'il demande à Claude Code de faire. Pour les désactiver, il y a trois niveaux : désactiver le plugin concerné depuis `/plugin`, démarrer une session avec `--safe-mode`, ou définir `"disableAllHooks": true` dans `~/.claude/settings.json`, ce qui arrête toutefois aussi les hooks des paramètres et la status line personnalisée. Les organisations peuvent limiter les mods chargeables via les managed settings ([section 9.8](09-securite.md#98-sandbox-et-managed-settings)).

#### Quand choisir un mod

La documentation officielle propose un critère simple, que je résume ainsi.

| Mécanisme | Choisissez-le quand |
|---|---|
| **Mod** | Vous voulez un panneau, un bandeau au-dessus du prompt, une commande qui exécute du code, ou réécrire un événement |
| **Hook des paramètres** | Vous voulez bloquer, autoriser ou journaliser un événement avec un script que vous avez déjà |
| **Skill** | Vous continuez à coller les mêmes instructions dans le chat |
| **Serveur MCP** | Claude doit atteindre un système externe |

Un plugin peut tous les contenir, rien n'interdit donc de distribuer un mod avec une skill et un serveur MCP. La règle reste la même que toujours : partez du mécanisme le plus simple qui résout le problème, et passez à un mod seulement quand vous avez vraiment besoin d'intervenir sur l'interface ou sur le flux de Claude Code.

---

> ← [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) | [Sommaire](README.md) | [15. Workflows avancés et astuces](15-workflows-avances.md) →
