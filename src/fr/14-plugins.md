# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) | [Sommaire](README.md) | [15. Workflows avancés et astuces](15-workflows-avances.md) →

---

## 14. Plugins : des paquets distribuables

Un **plugin** réunit des skills, des serveurs MCP, des subagents, des hooks et des commandes slash dans un paquet qui s'installe avec une commande. La skill enseigne à Claude *quoi faire* ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)), MCP lui dit *avec quoi parler* ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)), le plugin les rassemble et les distribue. Si vous venez du développement, pensez à un paquet npm ou Composer.

### 14.1 Les mécanismes d'extension de Claude Code : une carte

Vous avez déjà vu les quatre mécanismes qu'un plugin peut contenir. Le tableau les compare et ajoute les mods, qui sont des plugins d'un type particulier.

| Mécanisme | Ce qu'il fait / où il agit | Où il se trouve | Comment il se distribue |
|------------|------------------------|-----------|----------------------|
| **Skill** ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) | Étend ce que Claude *sait faire* | Markdown + scripts locaux | Dossier dans le système de l'utilisateur, plugin |
| **MCP** ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)) | Expose les outils/données de systèmes externes | Serveur (local stdio ou distant HTTP ; SSE legacy) | Protocole ouvert, n'importe quel langage |
| **Subagent** ([chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) | Exécute un travail spécialisé en isolation | Markdown avec frontmatter YAML dans `.claude/agents/` | Fichier de config, plugin |
| **Hook** ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) | Intercepte les événements du cycle de vie | `settings.json` `hooks` | Config locale, plugin |
| **Mod** ([section 14.8](#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur)) | Change l'interface et le comportement de l'intérieur de Claude Code | Module JavaScript/TypeScript dans un plugin | Marketplace, dépôt Git |
| **Plugin** (ce chapitre) | Paquet qui regroupe les autres | Dossier avec manifeste + contenu | Marketplace, dépôt Git |

Un plugin « GitHub PR Assistant », par exemple, peut contenir une skill de review, un serveur MCP qui parle avec l'API GitHub, un subagent qui écrit les descriptions des PR et une skill qui coordonne le tout.

Selon la référence officielle (consultée le 22 décembre 2026), un plugin peut aussi contenir :

- des serveurs LSP pour la code intelligence (`.lsp.json`) ;
- des output styles et des workflows (voir [section 15.11](15-workflows-avances.md#1511-lorchestration-à-grande-échelle-les-workflows-dynamiques)) ;
- des thèmes et des monitors, encore expérimentaux ;
- des exécutables dans le dossier `bin/`, qui entrent dans le `PATH` de l'outil Bash tant que le plugin est actif.

Dans certains plugins, vous trouverez aussi un `settings.json` avec le paramètre `agent` : il est déprécié, ne l'utilisez donc pas dans les nouveaux.

### 14.2 Ce qu'est un plugin et pourquoi il existe

Sans plugin, distribuer un ensemble de skills, de serveurs MCP et de commandes est peu pratique. Celui qui le reçoit doit trouver le dépôt, copier les fichiers dans `.claude/skills/`, configurer le serveur MCP et enregistrer les commandes slash. Et il doit tout refaire à chaque mise à jour.

Le plugin résout le problème ainsi :

- **Une seule installation** pour tous les composants
- **Gestion centralisée des versions** : l'auteur publie une version et vous lancez `claude plugin update <nom-plugin>@<marketplace>`. Si l'auto-update est actif pour le marketplace, vous la recevez automatiquement. Il est actif par défaut pour les marketplaces officiels d'Anthropic (sauf `knowledge-work-plugins` et `first-party-plugins`) et pour ceux ajoutés depuis claude.ai
- **Désinstallation propre** : elle retire tout d'un seul coup
- **Marketplace partagé**, public ou privé

Les plugins servent surtout aux entreprises qui veulent donner les mêmes extensions à leurs équipes et aux auteurs de la communauté. JuliusBrussee/caveman et les skills de Trail of Bits, par exemple, sont distribués ainsi.

### 14.3 Anatomie d'un plugin

Un plugin est un dossier avec une structure standard :

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # manifeste du plugin (facultatif)
├── skills/                # skills incluses (facultatif)
│   └── my-skill/
│       └── SKILL.md
├── agents/                # subagents personnalisés (facultatif)
│   └── my-agent.md
├── commands/              # commandes slash personnalisées (facultatif)
│   └── my-command.md
├── hooks/
│   └── hooks.json         # hooks (facultatif)
├── bin/                   # exécutables dans le PATH (facultatif)
├── .mcp.json              # serveurs MCP inclus (facultatif)
├── .lsp.json              # serveurs LSP inclus (facultatif)
└── README.md              # documentation
```

Le **manifeste** est le fichier `.claude-plugin/plugin.json`. Le sous-répertoire `.claude-plugin/` ne contient que ce fichier : les composants sont tous à la racine du plugin. Le manifeste est facultatif. S'il manque, Claude Code trouve lui-même les composants dans les répertoires standard et prend le nom dans l'entrée du marketplace ou, avec `--plugin-dir`, dans le nom du dossier. Le seul champ obligatoire est `name`, en kebab-case et sans espaces, `@` ni `:`.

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

Vous n'avez pas à lister les composants dans le manifeste. Les champs `skills`, `commands`, `agents`, `hooks` et `mcpServers` ne servent que pour des chemins différents ou des définitions inline. Leur effet change d'un champ à l'autre :

- `commands`, `agents`, `outputStyles` et `workflows` **remplacent** le répertoire par défaut : si vous définissez `commands`, le dossier `commands/` n'est plus lu, sauf si vous le listez ;
- `skills` s'ajoute au parcours de `skills/` ;
- `hooks`, `mcpServers` et `lspServers` fusionnent avec le fichier par défaut.

Pour les nouveaux plugins, la documentation conseille `skills/` à la place de `commands/`. Les serveurs MCP se déclarent dans `.mcp.json` à la racine, au format standard, ou dans `mcpServers`.

Pour les chemins, utilisez deux variables. `${CLAUDE_PLUGIN_ROOT}` indique le dossier du plugin, qui change à chaque mise à jour. `${CLAUDE_PLUGIN_DATA}` indique `~/.claude/plugins/data/<id>/` : mettez-y les dépendances installées, le cache et le code généré. Ce dossier survit aux mises à jour et, par défaut, il est supprimé à la désinstallation.

Le manifeste accepte d'autres champs utiles :

- `displayName` : le nom affiché dans l'interface, sans contrainte de format ;
- `defaultEnabled` : avec `false`, le plugin s'installe désactivé (depuis la v2.1.154) ;
- `dependencies` : d'autres plugins qui doivent être actifs ;
- `userConfig` : des valeurs demandées à l'utilisateur à l'activation, par exemple un token marqué `sensitive` ;
- `channels` : des canaux de messages liés à un serveur MCP du plugin.

Un `CLAUDE.md` à la racine du plugin n'est pas chargé : les instructions pour Claude vont dans une skill. À l'installation, le plugin est copié dans un cache et les composants prennent son nom comme préfixe. La commande `hello` du plugin `hello-world` devient `/hello-world:hello`.

### 14.4 Les marketplaces de plugins

Un **marketplace** est un index de plugins, en général un dépôt Git avec une structure attendue. Il en existe trois types :

- **D'Anthropic** : l'officiel est `claude-plugins-official` (dépôt `anthropics/claude-plugins-official`), avec des plugins d'Anthropic, de partenaires et d'autres auteurs. Claude Code l'ajoute de lui-même au premier démarrage d'une session interactive dans le terminal. D'autres, thématiques, s'ajoutent à la main, comme `anthropics/skills`. Les anciens `claude-community` et `claude-code-plugins` sont dépréciés : si un tutoriel vous demande de les ajouter, cherchez le plugin dans l'officiel
- **Tiers** (Trail of Bits, JuliusBrussee) : Anthropic ne les vérifie pas
- **Privés** : un dépôt Git interne avec les plugins de l'entreprise

Après `@` vient le nom du marketplace, pas celui du dépôt. Les commandes slash s'utilisent en session, les commandes `claude plugin ...` depuis le terminal :

```bash
# Ajoute un marketplace tiers (nom : trailofbits)
/plugin marketplace add trailofbits/skills

# Explore les plugins disponibles (ouvre le panneau interactif)
/plugin

# Ouvre le détail du plugin, où vous choisissez le scope et installez
/plugin install <nom-plugin>

# Installe tout de suite au scope user, sans confirmation
/plugin install <nom-plugin>@<nom-marketplace>

# Ajoute le marketplace et installe, sans confirmation
/plugin install <nom-plugin> --marketplace <owner>/<repo>

# Installe depuis un dépôt Git, sans confirmation
/plugin install <owner>/<repo>

# Depuis le terminal : installe (scope par défaut : user)
claude plugin install <nom-plugin>@<marketplace> --scope project

# Depuis le terminal : met à jour, liste, désinstalle
claude plugin update <nom-plugin>@<marketplace>
claude plugin list
claude plugin uninstall <nom-plugin>@<marketplace>
```

Attention à la forme de la commande. Avec `<nom-plugin>@<nom-marketplace>`, tapé dans une session du terminal, le plugin s'installe tout de suite au scope user (v2.1.339). C'est aussi le cas avec l'adresse d'un dépôt (v2.1.337). Aucune confirmation : le contrôle doit être fait avant ([section 14.7](#147-la-sécurité-des-plugins-tiers)).

Pour lire ce que vous installez, écrivez seulement le nom du plugin ou choisissez-le dans le panneau `/plugin`. Le détail affiche la description et, quand elle est disponible, la rubrique **Will install** avec les commandes, agents, skills, hooks et serveurs qui seront ajoutés. Pour les plugins du marketplace officiel, vous trouvez aussi **Last updated** et **Context cost**. Ce dernier estime les tokens ajoutés à chaque tour et ceux qui sont chargés quand les skills et les agents entrent en jeu. De là, vous choisissez le scope :

- **user** : vous, dans tous les projets de la machine (entrée dans `~/.claude/settings.json`)
- **project** : tous les collaborateurs du dépôt (entrée dans `.claude/settings.json`, à commiter). L'entrée active le plugin mais ne le télécharge pas. Chaque collaborateur doit lancer `claude plugin install <nom-plugin>@<marketplace> --scope project` dans sa propre copie, sinon le plugin apparaît parmi les erreurs
- **local** : vous seul, dans ce dépôt seulement (entrée dans `.claude/settings.local.json`)

Si le même plugin est défini à plusieurs niveaux, local l'emporte sur project et project sur user. Les onglets du panneau :

- **Discover** : cherche parmi les plugins des marketplaces ajoutés ;
- **Installed** : active, désactive, met à jour ou désinstalle ;
- **Marketplaces** : gère les catalogues et leur auto-update ;
- **Built-in** : liste les plugins intégrés à Claude Code ;
- **Errors** : montre les plugins qui ne se chargent pas.

Depuis le terminal, vous utilisez `claude plugin install`, `enable`, `disable` et `uninstall`, tous avec `--scope`. Avec `claude plugin details <nom>`, vous voyez les composants et le coût estimé en tokens par session.

### 14.5 Créer un plugin personnalisé

Construisons un plugin « hello-world » avec une commande slash `/hello` et une skill de bienvenue.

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

Les composants n'ont pas à être déclarés : il suffit que `skills/` et `commands/` existent à la racine du plugin.

**Étape 2 : ajoutez la skill** dans `skills/hello-skill/SKILL.md` :

```markdown
---
name: hello-skill
description: "Use this skill when the user asks for greetings or examples of plugin usage."
---

# Hello Skill

Quand l'utilisateur demande des exemples de plugin ou des salutations, réponds avec :
- Une brève salutation
- Une note indiquant que cette réponse vient d'une skill installée via un plugin
```

**Étape 3 : ajoutez la commande slash** dans `commands/hello.md` :

```markdown
---
description: "Salutation rapide du plugin hello-world"
---

Salue l'utilisateur de façon amicale et rappelle que cette commande vient
du plugin hello-world (version 0.1.0).
```

**Étape 4 : chargez-le localement pour le tester** (sans le publier) :

```bash
# Charge le plugin pour la session courante, sans l'installer
claude --plugin-dir ~/my-plugins/hello-world
```

En session, tapez `/hello-world:hello` et vous devriez voir la salutation. Demandez ensuite à Claude quelque chose qui active la skill (la `description` parle de « greetings ») : la réponse doit mentionner le plugin.

Après chaque modification des fichiers, `/reload-plugins` recharge les composants sans redémarrer. Si le rechargement devait invalider le cache de prompt, Claude Code s'arrête et demande `/reload-plugins --force`.

**Étape 5 : validez le plugin** avant de le distribuer :

```bash
# Contrôle le manifeste, les chemins et les serveurs MCP déclarés
claude plugin validate ~/my-plugins/hello-world --strict
```

La commande répond `Validation passed`, `Validation passed with warnings` ou `Validation failed`, et sort avec un code que vous pouvez utiliser en CI. Avec `--strict`, les avertissements deviennent des erreurs, par exemple un champ inconnu ou un nom qui n'est pas en kebab-case. Ici, j'ai utilisé `commands/` parce que c'est plus facile à lire ; dans un nouveau plugin, écrivez aussi les commandes sous forme de skills.

### 14.6 Distribuer un plugin

Quand le plugin fonctionne en local, il faut trois étapes :

1. **Publiez le dépôt Git** avec la structure du plugin à la racine et le manifeste dans `.claude-plugin/plugin.json`.
2. **Créez un marketplace**. Il suffit d'un second dépôt Git avec un fichier `.claude-plugin/marketplace.json` qui liste vos plugins :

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

3. **Documentez l'installation** dans le README :

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

Le champ `source` dit d'où télécharger le plugin. Il accepte plusieurs formes :

- un chemin relatif (`"./plugins/hello-world"`), si le plugin se trouve dans le même dépôt que le marketplace ;
- `github`, pour un dépôt GitHub dédié ;
- `git-subdir`, pour un sous-dossier d'un autre dépôt, comme un monorepo ;
- `url`, pour un dépôt Git sur n'importe quel hébergeur ;
- `archive`, pour un zip téléchargé via HTTPS ;
- `npm`, pour un paquet npm ;
- `command`, pour un répertoire produit par une commande exécutée sur la machine de celui qui installe. `claude plugin install` affiche la commande et la fait accepter ; `/plugin install`, tapé en session, peut l'exécuter sans rien demander.

Deux règles évitent presque toutes les installations ratées. Les chemins relatifs partent de la racine du marketplace, c'est-à-dire du dossier qui contient `.claude-plugin/`. Le `name` de l'entrée dans le marketplace doit coïncider avec celui du `plugin.json`.

Avant de publier, lancez `claude plugin validate` aussi sur le dossier du marketplace. Certains problèmes n'apparaissent qu'après : un `repo` erroné se découvre à l'installation. Les noms réservés, comme `claude-plugins-official`, passent la validation mais sont refusés quand vous ajoutez le marketplace.

Pour les versions, si vous définissez `version` dans `plugin.json`, les utilisateurs ne reçoivent la mise à jour que lorsque vous l'incrémentez. Si vous l'omettez, chaque commit Git compte comme une nouvelle version. Incrémentez-la aussi quand vous changez l'entrée dans le catalogue : presque toutes ces modifications n'arrivent aux utilisateurs qu'avec une nouvelle version ou une réinstallation.

Deux champs de `plugin.json` aident ceux qui distribuent des plugins internes. `engines["claude-code"]` déclare les versions de Claude Code compatibles (depuis la v2.1.323). `optionalDependencies` liste des plugins qui s'installent avec le vôtre mais peuvent être désactivés séparément (depuis la v2.1.331).

### 14.7 La sécurité des plugins tiers

Un plugin peut contenir du **code exécutable** : serveurs MCP, hooks en Bash, scripts dans les skills. L'installer, c'est faire confiance à son auteur, selon les mêmes critères que pour les skills ([section 10.6](10-skills.md#106-la-sécurité-des-skills-tierces)).

Trois règles pratiques :

- **Contrôlez avant d'installer**. L'encadré **Will install** liste les composants, mais il ne dit pas ce qu'exécute un hook. Clonez le dépôt et lisez `hooks/hooks.json`, `.mcp.json` et le dossier `bin/`. Lancez ensuite `claude --plugin-dir <dossier> plugin details <nom>`, qui liste les composants sans rien installer. Demandez-vous si les skills veulent des outils sensibles et si les serveurs MCP contactent des services auxquels vous ne donneriez pas vos identifiants.
- **Vérifiez la santé du dépôt** de l'auteur, comme pour les skills.
- **Utilisez des marketplaces privés** en entreprise. Si un plugin contient des clés API ou des URL internes, gardez le marketplace sur un dépôt Git de l'entreprise.

Anthropic ne vérifie pas les marketplaces tiers, c'est donc à vous de le faire. Avec les organisations connues (Anthropic, Trail of Bits), le risque est plus faible, pas nul. Avec les plugins publiés par des particuliers, ayez la même prudence qu'avec une bibliothèque inconnue.

Les outils MCP des plugins passent par le système de permissions ([chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous)). Vous pouvez donc interdire les opérations destructrices avec `permissions.deny` et le pattern `mcp__plugin_<plugin>_<server>__<tool>` : le nom du serveur est précédé de celui du plugin. Les exemples sont dans la [section 11.6](11-mcp.md#116-considérations-de-sécurité-et-dexploitation).

### 14.8 Les mods : des plugins qui modifient Claude Code de l'intérieur

Les skills, les serveurs MCP et les hooks travaillent **de l'extérieur** : ils donnent à Claude des instructions ou des outils, ou lancent un script quand un événement se produit. Un **mod** est un plugin avec un module JavaScript ou TypeScript exécuté dans le processus de Claude Code (depuis la v2.1.287). C'est pourquoi il peut faire des choses impossibles pour les autres, à commencer par dessiner dans l'interface.

#### Le fonctionnement, en bref

Le module enregistre des fonctions, chacune liée à un événement : Claude est sur le point d'appeler un outil, l'utilisateur a envoyé un prompt, le spinner va apparaître. La documentation les appelle encore **hooks** ; ceux du [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code) deviennent les « hooks des paramètres ».

Le hook reçoit l'événement avant que Claude Code n'agisse et peut faire trois choses :

- **l'observer** et le laisser se poursuivre ;
- **le réécrire** avant de le transmettre ;
- **y répondre** à sa place, pour que le comportement habituel ne démarre pas.

Les hooks d'un même mod partagent les variables. L'un compte les appels aux outils, un autre dessine le compteur à côté du spinner.

Un mod minimal a trois fichiers : le manifeste `plugin.json`, un `hooks.json` qui indique où se trouve le code et le module. Aucun build n'est nécessaire. Vous pouvez le faire écrire à Claude en le décrivant avec des mots, grâce à la skill intégrée `plugin-authoring`. Les tests se lancent avec `claude plugin test` : ils tournent sans session et sans réseau, donc ils conviennent en CI.

#### Ce que l'on peut modifier

Un mod peut intervenir de trois façons :

- **Ajouter des éléments à l'interface** : un panneau à côté du transcript, un bandeau au-dessus de la zone de saisie du prompt, une ligne d'état, des notifications temporaires (toasts), avec des onglets, des boutons et des champs de texte.
- **Redessiner ce que Claude Code dessine déjà** : les messages, la ligne d'un appel à un outil, le spinner, la fenêtre dans laquelle Claude pose des questions, les suggestions et les étiquettes dans le footer.
- **Intervenir sur le comportement** : suspendre un appel à un outil pour vous poser une question, répondre sans l'exécuter, réécrire un prompt, envoyer une requête à un autre modèle. Il peut aussi ajouter une commande `/` qui exécute tout de suite votre code, même pendant que Claude travaille.

Deux zones sont mieux protégées : la zone où vous écrivez et la demande de permission. Depuis la v2.1.333, un mod peut dessiner une explication **au-dessus** de la demande, mais pas changer ce que la boîte de dialogue vous montre. Dans la zone de saisie, il peut changer le texte d'exemple et intercepter les touches, Entrée comprise, mais pas la redessiner.

#### Un exemple : un bandeau avec la consommation toujours visible

Pour mon usage personnel, j'ai écrit **usage-band**, un mod que je présente [sur mon blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). Pour savoir combien de contexte il reste ou dans combien de temps les limites se réinitialisent, vous devez lancer `/context` ou `/usage` et lire un panneau. Le mod met tout dans un bandeau au-dessus du prompt :

- le pourcentage consommé des plafonds de cinq heures et hebdomadaire, avec l'heure de réinitialisation (seulement avec un abonnement) ;
- le remplissage de la fenêtre de contexte ;
- le compte à rebours du cache de prompt ;
- les tokens de la dernière opération, avec un coût indicatif ;
- le dossier, le modèle et l'effort en cours.

Les valeurs sont vertes sous 70 %, jaunes jusqu'à 90 %, rouges au-delà. Un clic sur les tokens ouvre le détail entre entrée, sortie et lectures depuis le cache. Derrière, il y a une douzaine d'événements qui mettent à jour un état partagé et un seul hook qui dessine le bandeau. La commande `/usage-band` l'affiche ou le masque. Une status line personnalisée (`/statusline`) s'arrêterait à une ligne de texte sans interaction.

Anthropic publie d'autres exemples dans le dépôt `claude-code-playground`. `blast-radius` retient une commande risquée, comme `rm -rf` ou un force push, et montre ce qu'elle modifierait, avec les boutons pour continuer ou annuler. `replay-theater` ajoute un `/replay` pour revoir pas à pas les modifications du dernier tour.

#### Où ils fonctionnent et comment les installer

Les mods sont actifs par défaut dans la CLI, dans l'onglet Code de l'application Desktop et dans l'extension pour VS Code. Dans `claude -p` et dans l'Agent SDK, les hooks sont exécutés, mais ils ne dessinent rien.

Ils s'installent comme n'importe quel autre plugin, depuis un marketplace ([section 14.4](#144-les-marketplaces-de-plugins)). Si vous les installez depuis le shell avec une session ouverte, depuis la v2.1.339 la session les charge d'elle-même ; s'ils n'apparaissent pas, lancez `/reload-plugins`. Pendant le développement, `claude --plugin-dir` charge un dossier pour une seule session.

Certaines fonctions de Claude Code sont elles-mêmes des mods, listés dans l'onglet **Built-in** de `/plugin`. Parmi eux, il y a le panneau de `/diff`, le chargement d'`AGENTS.md` et *You should know*. Ce dernier, désactivé par défaut, est un agent secondaire qui signale au-dessus du prompt ce que vous ou Claude pourriez avoir négligé.

#### Sécurité : du code qui s'exécute avec vos permissions

Tout ce que dit la [section 14.7](#147-la-sécurité-des-plugins-tiers) s'applique aux mods, avec une circonstance aggravante : le code tourne dans Claude Code et **sans sandbox**. La sandbox de Bash du [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous) isole les commandes de Claude, pas les processus lancés par un mod. Un mod peut :

- lire et écrire vos fichiers, lancer des processus, faire des requêtes réseau ;
- lire les variables d'environnement et les paramètres, clés API comprises ;
- voir chaque prompt et chaque appel à un outil ;
- approuver un appel avant qu'on ne vous le demande. Hors des environnements gérés par une organisation, il peut même en approuver certains que vos règles `deny` refuseraient ;
- appeler des outils de son propre chef sans afficher de demande, même avec des règles `ask`.

En mode `auto` et `bypassPermissions`, les mods écrits par Claude s'activent sans rien demander (v2.1.321).

Avant d'installer un mod, lancez `claude plugin validate` sur son dossier. La commande ne l'exécute pas. Dans les lignes `hooks:` et `calls:`, elle liste les événements que le mod gère et ce qu'il demande à Claude Code de faire. Elle indique aussi les programmes que le plugin démarre (`Runs`) et les mods qui peuvent intercepter la touche Entrée.

Pour désactiver les mods, vous avez trois niveaux :

- désactiver le plugin concerné depuis `/plugin` ;
- démarrer une session avec `--safe-mode` ;
- définir `"disableAllHooks": true` dans `~/.claude/settings.json`, ce qui arrête toutefois aussi les hooks des paramètres et la status line personnalisée.

Les deux derniers ne touchent pas aux mods intégrés. Les organisations peuvent limiter les mods chargeables avec les managed settings ([section 9.8](09-securite.md#98-sandbox-et-managed-settings)).

#### Quand choisir un mod

Le critère de la documentation officielle, en bref :

| Mécanisme | Choisissez-le quand |
|---|---|
| **Mod** | Vous voulez un panneau, un bandeau au-dessus du prompt, une commande qui exécute du code, ou réécrire un événement |
| **Hook des paramètres** | Vous voulez bloquer, autoriser ou enregistrer un événement avec un script que vous avez déjà |
| **Skill** | Vous collez sans cesse les mêmes instructions dans le chat |
| **Serveur MCP** | Claude doit atteindre un système externe |

Un plugin peut tous les contenir. Partez du mécanisme le plus simple qui résout le problème et passez à un mod seulement quand vous devez intervenir sur l'interface ou sur le flux de Claude Code.

---

> ← [13. Hooks : automatiser le cycle de vie de Claude Code](13-hooks.md) | [Sommaire](README.md) | [15. Workflows avancés et astuces](15-workflows-avances.md) →
