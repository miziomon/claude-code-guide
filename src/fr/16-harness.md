# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Workflows avancés et astuces](15-workflows-avances.md) | [Sommaire](README.md) | [17. Conclusions : pourquoi la CLI et pas seulement le chat](17-conclusions.md) →

---

## 16. Les harness : Claude Code et les autres agents de code

Dans la [section 1.6](01-claude-code.md#16-modèle-et-harness-ce-qui-transforme-un-modèle-en-agent), nous avons séparé le **modèle**, qui raisonne et produit du texte, du **harness**. Le harness est le programme qui donne au modèle accès aux fichiers, au shell et au web, et qui gère la boucle agentique, le contexte et les permissions. Ici, nous plaçons Claude Code à côté d'autres harness de code et nous les mesurons avec les mêmes critères.

Pourquoi une comparaison dans un livre sur Claude Code ? Pour trois raisons pratiques :

- **Le même modèle ne donne pas les mêmes résultats d'un harness à l'autre.** Les outils, la compaction, les confirmations et les instructions système changent. Mieux vaut le savoir quand vous jugez « l'IA ».
- **Claude Code n'est pas le seul choix sensé.** Avec d'autres modèles, des exigences d'open source ou des contraintes sur les fournisseurs, un autre outil peut mieux convenir.
- **Beaucoup de concepts de ce livre valent aussi ailleurs.** Instructions persistantes, skills, MCP, hooks et subagents existent désormais aussi dans les autres harness, avec des noms et des détails différents.

C'est le chapitre qui vieillit le plus vite : produits, modèles, prix et fonctionnalités changent en quelques semaines. Avant un achat, consultez à nouveau les sources officielles, listées dans l'[Annexe B](annexe-b-sources.md#annexe-b--sources).

>
> **Faits vérifiés le 22 décembre 2026.** Nous avons relu la documentation de Claude Code, de Codex et d'OpenCode, leurs prix et les pages officielles des outils de la section 16.6. Là où le texte indique une autre date, c'est elle qui fait foi.
>

### 16.1 Les critères de comparaison : le schéma commun

Chaque harness est décrit avec le même schéma en dix entrées.

1. **Modèles pris en charge** : seulement ceux de l'éditeur ou aussi ceux de tiers, modèles locaux compris.
2. **Architecture** : code ouvert ou fermé, licence, langage, installation.
3. **Boucle agentique, permissions et sandbox** : ce qu'il peut faire sans demander, et si le système d'exploitation l'isole.
4. **Outils natifs** : les outils que le modèle trouve déjà prêts.
5. **Extensibilité** : instructions persistantes (`CLAUDE.md`, `AGENTS.md`), skills, plugins, hooks, MCP, subagents ou équivalents.
6. **UX** : terminal, extensions pour IDE, application desktop, web.
7. **Contexte et coûts** : compaction, modes d'accès (abonnement, clé API, crédits).
8. **Points forts**.
9. **Limites**.
10. **À qui il convient**.

Deux précisions. La première : le schéma compare les harness, pas les modèles. Une part importante du résultat dépend du modèle et du niveau de raisonnement.

La seconde : la sécurité a deux niveaux. Les règles de permission décident quand le harness demande confirmation. La sandbox est une barrière imposée par le système d'exploitation. Elle vaut aussi quand une commande fait quelque chose que les règles n'avaient pas prévu, par exemple un script Python qui ouvre des fichiers de son propre chef. La différence compte quand vous laissez l'agent travailler seul.

### 16.2 Claude Code (Anthropic)

Ce livre parle de Claude Code depuis quinze chapitres. Ici, nous fixons les points de comparaison et nous renvoyons aux chapitres pour le reste.

**Modèles pris en charge.** Seulement les modèles Claude. Vous pouvez y accéder de trois façons :

- avec un abonnement Pro, Max, Ultra, Team ou Enterprise ;
- avec un compte Console et une clé API ;
- par un fournisseur cloud : Amazon Bedrock, Claude Platform on AWS, Agent Platform de Google Cloud (ex-Vertex AI) ou Microsoft Foundry.

Le forfait gratuit de claude.ai n'inclut pas Claude Code. Anthropic ne prend pas en charge le routage vers des modèles non Claude à travers une passerelle. Le choix du modèle et de l'effort est traité dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude) et, pour `opusplan`, dans le [chapitre 5](05-plan-mode.md#5-plan-mode-réfléchir-avant-décrire).

**Architecture.** Logiciel propriétaire à code source fermé. Le dépôt public `anthropics/claude-code` contient README, changelog, exemples et plugins, pas le code du produit. La licence dit : « © Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service ». Il s'installe comme binaire natif, avec l'installeur officiel, Homebrew, WinGet, apt, dnf, apk ou npm. Les détails sont dans le [chapitre 2](02-installation.md#2-installation-et-configuration).

**Boucle agentique, permissions et sandbox.** Il y a six modes de permission : `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` et `bypassPermissions`. S'y ajoutent les règles `allow`, `ask` et `deny` par outil et par pattern. Les règles `deny` valent toujours, même en `bypassPermissions`. Depuis la v2.1.284, les sessions interactives dans le terminal et dans VS Code démarrent en auto mode, si vous n'avez rien réglé d'autre. Un classificateur évalue les actions à votre place.

La sandbox du système d'exploitation concerne les commandes shell et leurs processus enfants. Elle est désactivée tant que vous ne l'activez pas avec `/sandbox`. Elle utilise Seatbelt sous macOS et bubblewrap sous Linux et WSL2, et fait passer le réseau par un proxy sans domaine préautorisé. Windows natif et WSL1 ne sont pas pris en charge. La documentation avertit que ce n'est pas une frontière de sécurité : quelqu'un qui parvient à choisir les commandes, par exemple avec un dépôt malveillant, peut la contourner. Les détails sont dans le [chapitre 9](09-securite.md#9-sécurité-permissions-et-garde-fous).

**Outils natifs.** Les outils couvrent la lecture et la modification des fichiers, la recherche, le shell, le web, les subagents, la liste de tâches, le plan mode, les worktrees, la planification, les skills, MCP et les questions à l'utilisateur. Sous macOS, Linux et WSL, la recherche passe par `find` et `grep` via le shell, dans des versions intégrées de `bfs` et `ugrep`. Les outils Glob et Grep n'y sont pas actifs par défaut, mais ils reviennent si vous refusez l'outil Bash dans les permissions.

Depuis la v2.1.323, il y a aussi Code Mode, expérimental et désactivé par défaut. Claude écrit du code JavaScript qui appelle plusieurs outils en une seule étape, au lieu de les demander un par un. Les limites et l'activation sont dans la [documentation](https://code.claude.com/docs/en/code-mode).

**Extensibilité.** C'est le domaine où Claude Code est le plus riche :

- `CLAUDE.md` hiérarchiques et Auto Memory ([chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory)) ;
- skills ([chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) ;
- MCP ([chapitre 11](11-mcp.md#11-mcp-intégrer-des-services-externes)) ;
- subagents ([chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) ;
- hooks ([chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)) ;
- plugins avec marketplace ([chapitre 14](14-plugins.md#14-plugins-des-paquets-distribuables)) ;
- depuis la v2.1.287, les mods, des plugins en JavaScript ou TypeScript qui tournent à l'intérieur de Claude Code, en redessinent l'interface et interceptent les outils et les prompts ([section 14.8](14-plugins.md#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur)).

La carte d'ensemble est dans la [section 14.1](14-plugins.md#141-les-mécanismes-dextension-de-claude-code-une-carte). Claude Code lit aussi `AGENTS.md`, sous certaines conditions : vous les trouverez dans la section 16.7.

**UX.** La CLI est la surface complète. Autour d'elle, il y a l'extension pour VS Code, le plugin JetBrains (en bêta), l'application Desktop (macOS et Windows, Linux en bêta), le web et l'application mobile Claude. Il s'intègre à GitHub Actions et à GitLab CI/CD. Dans Slack, il y a Claude Tag, disponible avec les forfaits Team et Enterprise. Toutes les surfaces utilisent le même moteur. Pour construire vos propres agents, il y a l'Agent SDK, en Python et TypeScript, avec la même boucle et les mêmes outils.

**Contexte et coûts.** La compaction est manuelle ou automatique, `/context` montre où vont les tokens et les modèles qui le permettent ont une fenêtre de 1M. C'est le sujet du [chapitre 8](08-contexte.md#8-la-gestion-du-contexte). Au 22 décembre 2026, il y a trois forfaits individuels :

- Pro : 20 dollars par mois ;
- Max : 100 dollars par mois, avec 5x l'usage de Pro toutes les cinq heures et chaque semaine ;
- Ultra : 200 dollars par mois, avec 10x l'usage de Pro par semaine et sans la fenêtre de cinq heures pour les comptes vérifiés.

L'usage via l'API est facturé à la consommation. Le tableau complet est dans la [section 2.1](02-installation.md#21-abonnements-compatibles).

**Points forts.** Le système d'extension est le plus vaste des trois : hooks avec de nombreux événements, plugins et mods, subagents avec choix du modèle, Auto Memory. Les surfaces sont nombreuses et le moteur est unique. Vous pouvez aussi l'utiliser via les grands fournisseurs cloud, avec lesquels l'entreprise a peut-être déjà un contrat.

**Limites.** Il est lié aux modèles Claude. Le code est fermé : vous ne pouvez pas modifier la boucle agentique, et une mise à jour peut changer le comportement sans que vous en voyiez la raison. Les mécanismes sont nombreux et demandent à être étudiés. Enfin, la sandbox s'active à la main et ne couvre pas Windows natif.

**À qui il convient.** À qui a déjà choisi les modèles Claude et aux équipes qui veulent des règles communes pour les permissions, les hooks et les plugins. À qui passe du terminal à l'IDE et au web avec la même configuration.

### 16.3 OpenAI Codex

**Ce qu'on entend aujourd'hui par « Codex ».** Le nom désigne une famille de produits OpenAI :

- la Codex CLI, l'agent pour le terminal, open source ;
- l'extension pour IDE, pour VS Code, Grok Build (l'ex-Cursor) et Devin Desktop (l'ex-Windsurf) ; Xcode et JetBrains ont leurs propres intégrations ;
- Codex Cloud, qui exécute les tâches dans des environnements cloud, avec ou sans dépôt GitHub ou GitLab ;
- l'expérience Codex dans l'application desktop de ChatGPT, dans laquelle l'application Codex a été fusionnée en juillet 2026.

Il y a aussi la code review sur GitHub (`@codex review`), une GitHub Action et un SDK. La documentation est sur `learn.chatgpt.com`. Ici, nous nous concentrons sur la CLI, l'équivalent direct de Claude Code.

**Modèles pris en charge.** Avec l'accès ChatGPT, Codex utilise les modèles OpenAI. La documentation en recommande deux : **GPT-6.3 Astra** pour le travail complexe et **GPT-6.2 Sol** pour les tâches de tous les jours. Restent GPT-6.1 Terra, rapide et efficace, et GPT-6 Luna, pour les tâches circonscrites et à fort volume. Les anciens modèles disparaissent vite : GPT-5.5 a été retiré le 14 octobre 2026 pour les accès via ChatGPT. À partir du 23 décembre, les conversations sur GPT-5.6 Sol et Terra passent d'elles-mêmes aux successeurs.

À la différence de Claude Code, Codex accepte des fournisseurs tiers (`model_provider` dans `config.toml`). Parmi ceux qui sont intégrés, il y a Ollama, LM Studio et Amazon Bedrock. L'option `--oss` fait tourner l'agent sur un modèle local. Il y a une contrainte : un fournisseur personnalisé doit exposer un endpoint compatible avec la Responses API d'OpenAI. Ceux qui n'offrent que Chat Completions ne fonctionnent pas.

**Architecture.** La CLI est open source sous licence **Apache-2.0** dans le dépôt `openai/codex`, écrite presque entièrement en Rust. Vous y trouvez aussi le SDK et l'app server. L'extension IDE et Codex Cloud ne sont pas open source. Elle s'installe avec le script officiel, npm (`@openai/codex`), Homebrew ou les binaires des releases GitHub.

**Boucle agentique, permissions et sandbox.** La sécurité combine deux choix. Le mode de sandbox peut être `read-only`, `workspace-write` ou `danger-full-access`. La politique d'approbation peut être `on-request`, `never` ou une configuration granulaire. Dans les dossiers sous contrôle de version, Codex propose `workspace-write` avec `on-request` : il lit, modifie et lance des commandes dans le workspace, et demande confirmation pour en sortir. Dans les autres dossiers, il démarre en lecture seule.

La sandbox est **active par défaut**, avec le réseau fermé. Elle se situe au niveau du système d'exploitation sur les trois plateformes : Seatbelt sous macOS, bubblewrap sous Linux et WSL2, une sandbox native sous Windows. Les répertoires `.git`, `.agents`, `.codex` et `.aws` restent en lecture seule même dans le workspace. Dans Codex Cloud, l'accès à Internet se règle par environnement, y compris avec une liste de domaines.

L'option `--yolo`, alias de `--dangerously-bypass-approvals-and-sandbox`, retire la sandbox et les confirmations. Les avertissements sont les mêmes que pour `bypassPermissions`, dans la [section 9.5](09-securite.md#95-les-modes-dangereux). Un réviseur automatique (`auto_review`) peut évaluer les demandes d'approbation à votre place, un peu comme l'auto mode de Claude Code.

**Outils natifs.** La documentation n'a pas de liste unique : les différentes références font apparaître le shell, `apply_patch` pour modifier les fichiers, `view_image`, `update_plan` pour le plan et `spawn_agent` pour les subagents. Il y a aussi la recherche web et les outils des serveurs MCP. La recherche web utilise un index en cache ; avec `--search`, elle se fait en direct. Codex modifie les fichiers avec un patch, Claude Code en remplaçant des chaînes. Codex a lui aussi son Code Mode, encore en développement et désactivé par défaut.

**Extensibilité.** Les mécanismes sont très proches de ceux de Claude Code, parfois avec les mêmes noms.

- **`AGENTS.md`** est le fichier d'instructions persistantes : un fichier global dans `~/.codex/`, puis un à chaque niveau de la racine du dépôt jusqu'au répertoire courant. Codex les concatène, et les instructions les plus proches l'emportent. `AGENTS.override.md` a la priorité. Le total est limité à 32 Kio par défaut et `/init` génère le squelette.
- **Configuration** dans `~/.codex/config.toml` et, pour les projets de confiance, dans `.codex/config.toml`. Le même fichier vaut pour la CLI, l'IDE et l'application desktop.
- **MCP** en tant que client, avec des serveurs STDIO et Streamable HTTP (`codex mcp add`). La commande qui exposait Codex comme serveur MCP a été retirée : l'app server la remplace.
- **Skills** au format `SKILL.md`, fondées sur le standard ouvert Agent Skills. Codex les cherche dans `.agents/skills` et dans `$HOME/.agents/skills`, et elles s'invoquent avec le préfixe `$`.
- **Hooks** avec des événements que vous connaissez depuis le [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code) : `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` et d'autres.
- **Subagents** actifs par défaut, avec trois agents intégrés (`default`, `worker`, `explorer`) et vos propres agents dans des fichiers TOML (`~/.codex/agents/`, `.codex/agents/`).
- **Plugins** qui regroupent des skills, des serveurs MCP et des hooks, avec marketplace.

La commande `/import` importe dans Codex les instructions, les paramètres, les skills, les hooks, les subagents et les chats récents de Claude Code ou de Cursor. Le chemin inverse existe : dans Claude Code, `/import codex` ([section 3.2](03-premier-projet.md#32-étape-2-initialisez-le-projet)) importe les fichiers d'instructions, les serveurs MCP, les commandes, les subagents et les skills. Cela fonctionne aussi avec Gemini CLI et Cursor, et avec `--dry-run` vous voyez l'aperçu sans rien écrire.

**UX.** La CLI a de nombreuses commandes slash : `/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`. Pour les scripts et la CI, il y a le mode non interactif `codex exec`. Vous pouvez joindre des images et passer une session à l'application desktop avec `/app`. La commande `/review` contrôle les modifications sans toucher aux fichiers.

**Contexte et coûts.** `/compact` résume la conversation, et la compaction automatique se déclenche à un seuil configurable. Sur l'API, GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra et GPT-6 Luna ont une fenêtre de 1,05 million de tokens et une sortie maximale de 128K. Dans Codex, le contexte par défaut est plus petit : 272 000 tokens pour GPT-6.3 Astra et 500 000 pour GPT-6.2 Sol.

Codex est inclus dans tous les forfaits ChatGPT, avec des différences importantes (prix au 22 décembre 2026) :

- Free (0 dollar) et Go (8 dollars par mois) : seulement GPT-6 Luna, dans l'application desktop ;
- Plus (20 dollars par mois) : web, CLI, IDE, iOS et desktop, avec GPT-6.3 Astra et GPT-6.2 Sol ;
- Pro (à partir de 100 dollars par mois, avec des paliers à 200 et 500) : pour l'instant sans la fenêtre de cinq heures ;
- Business : 20 dollars par utilisateur et par mois avec facturation annuelle, 25 avec facturation mensuelle.

Les limites de Plus sont des estimations de messages toutes les cinq heures et varient beaucoup d'un modèle à l'autre. Certains forfaits ont aussi des limites hebdomadaires. Une fois le quota épuisé, vous pouvez acheter des crédits avec Plus et Pro. Les messages locaux et les chats cloud consomment le même quota. Avec une clé API, vous payez à la consommation, mais vous perdez les fonctions cloud, comme la code review sur GitHub et Slack.

**Points forts.** La CLI est open source et la sandbox est active par défaut, même sous Windows natif. Codex accepte des fournisseurs tiers et des modèles locaux. Les extensions sont désormais comparables à celles de Claude Code et suivent des standards partagés (`AGENTS.md`, Agent Skills, MCP). Il utilise l'abonnement ChatGPT, que beaucoup ont déjà.

**Limites.** La meilleure expérience reste liée aux modèles OpenAI et à la connexion ChatGPT, et les fournisseurs externes doivent parler la Responses API. Le rythme des changements est très élevé : entre GPT-6.2 Astra (17 novembre 2026) et GPT-6.3 Astra (11 décembre), il s'est écoulé moins de quatre semaines.

**À qui il convient.** À qui a un abonnement ChatGPT ou travaille avec les modèles OpenAI, et à qui veut un harness open source avec une sandbox active dès le départ. Aussi aux équipes sous Windows qui veulent un isolement sans passer par WSL.

### 16.4 OpenCode

**Qui le développe.** OpenCode est un agent de code open source d'**Anomaly** (dans les conditions d'utilisation, Anomaly Innovations, Inc.). Le dépôt officiel est `anomalyco/opencode`, et l'ancienne adresse `sst/opencode` y redirige. Attention à l'homonymie : `opencode-ai/opencode` est un autre projet, archivé, qui s'est poursuivi sous le nom de Crush. Partez toujours de `opencode.ai`.

Cette fiche décrit OpenCode 2, sorti en septembre 2026. Beaucoup de guides en ligne parlent encore de la version 1, dont les noms d'outils, le format des permissions et les plugins sont différents.

**Modèles pris en charge.** C'est là qu'OpenCode se distingue le plus, parce qu'il ne dépend pas d'un fournisseur. Il utilise le catalogue Models.dev, qui recense plus de 300 fournisseurs en décembre 2026, et reconnaît tout seul les modèles locaux d'Ollama, de LM Studio et de vLLM. Vous pouvez aussi y accéder avec un abonnement ChatGPT Plus ou Pro, ou avec GitHub Copilot.

Avec Claude, vous avez deux voies. La première est une clé API. La seconde est le fournisseur Claude Agent qui, d'après la documentation d'OpenCode, utilise votre forfait Claude à travers Claude Code, installé sur la même machine. Claude Code appelle le modèle, tandis que les outils, les permissions, la compaction et les subagents sont ceux d'OpenCode. Vos `CLAUDE.md`, les hooks et les serveurs MCP de Claude Code ne sont pas chargés. D'après le centre d'aide d'Anthropic, l'usage depuis des applications tierces consomme les limites du forfait.

L'équipe vend aussi deux services optionnels. OpenCode Console donne accès à des modèles sélectionnés, à la consommation. OpenCode Go est un abonnement à des modèles de code ouverts : 10 dollars par mois, 40 pour Go Plus, 20 par personne pour Go Teams. Les limites sont en dollars, pour chaque modèle.

**Architecture.** La licence est **MIT**, le code est en Rust et TypeScript. L'architecture est client/serveur : `opencode` démarre un serveur en arrière-plan, et la TUI n'est qu'un des clients possibles. `opencode serve` lance le serveur seul, avec une API HTTP décrite en OpenAPI 3.1. Il y a aussi un SDK. Il s'installe avec le script officiel, avec npm, Bun, pnpm ou Yarn, avec Homebrew ou avec Docker. Les gestionnaires de paquets de Windows ne sont pas pris en charge : là, utilisez npm ou téléchargez le binaire.

**Boucle agentique, permissions et sandbox.** Il y a deux agents primaires. Build est l'agent par défaut et peut utiliser tous les outils. Plan explore et planifie, et ne peut pas modifier les fichiers du projet. Les permissions sont une liste ordonnée de règles avec une action, une ressource et un effet (`allow`, `ask` ou `deny`). C'est la dernière règle correspondante qui s'applique. Par exemple, celle-ci demande confirmation avant chaque push :

```json
{ "action": "shell", "resource": "git push *", "effect": "ask" }
```

Le point à connaître, ce sont les valeurs par défaut : **presque tout est à `allow`**, y compris l'accès aux dossiers hors du projet. La lecture des fichiers `.env` fait exception et demande confirmation. Le shell tourne avec les mêmes pouvoirs que votre utilisateur, et nous n'avons pas trouvé dans la documentation de sandbox du système d'exploitation. Si vous voulez un isolement, c'est à vous de le mettre en place, avec un conteneur, une VM ou un utilisateur dédié.

**Outils natifs.** Les principaux sont `read`, `write`, `edit`, `patch` (pour les modèles GPT, à la place de `edit` et `write`), `glob`, `grep`, `shell`, `webfetch`, `websearch`, `skill`, `question` et `subagent`. Pour la recherche web, vous choisissez un service externe, comme Exa ou Tavily. L'outil `execute` est le Code Mode d'OpenCode : l'agent écrit du JavaScript pour combiner plusieurs outils, et par défaut les serveurs MCP passent aussi par là. Les subagents intégrés sont General, pour les travaux en plusieurs étapes, et Explore, qui cherche et lit sans modifier. Ils tournent toujours en arrière-plan.

**Extensibilité.**

- **`AGENTS.md`** est le fichier d'instructions, à la racine, dans les sous-dossiers et dans `~/.config/opencode/AGENTS.md`. Dans les dossiers où il manque, OpenCode lit `CLAUDE.md` ; pour les instructions globales, il se rabat sur `~/.claude/CLAUDE.md`. La variable `OPENCODE_DISABLE_CLAUDE_CODE` désactive cette compatibilité. Le champ `instructions` de `opencode.json` ajoute d'autres fichiers, y compris par glob ou URL.
- **Configuration** dans `opencode.json` (ou `.jsonc`), à plusieurs niveaux : système, global et projet. Les *policies* permettent à une organisation d'interdire des fournisseurs ou des commandes.
- **Skills** au format `SKILL.md`, cherchées dans `.opencode/skills`, `.claude/skills` et `.agents/skills`, et dans les répertoires globaux correspondants. Les skills écrites pour Claude Code se chargent sans conversion.
- **Agents personnalisés** sous forme de fichiers Markdown dans `.opencode/agents/` ou dans la configuration JSON.
- **MCP** locaux et distants, avec OAuth. Leurs outils consomment du contexte : n'ajoutez que les serveurs utiles.
- **Plugins** en JavaScript ou TypeScript, qui ajoutent des outils, des hooks, des commandes, des agents et des éléments d'interface. Ceux qui ont été écrits pour la version 1 doivent être adaptés.

**UX.** La surface principale est la TUI. Il y a aussi l'application desktop pour macOS, Windows et Linux, l'interface web et une application pour téléphone, qui se connectent avec `opencode pair`. Les éditeurs qui parlent l'Agent Client Protocol, comme Zed, l'utilisent avec `opencode acp`. Pour les scripts et la CI, il y a `opencode run`. Les commandes `/undo` et `/redo` agissent aussi sur les fichiers, mais seulement dans un dépôt Git.

**Contexte et coûts.** La compaction automatique est active par défaut. Elle résume la conversation à l'approche de la limite et conserve environ les 15 000 derniers tokens. OpenCode est gratuit : vous payez le modèle, avec une clé API, un abonnement compatible, la Console ou Go.

**Points forts.** Vous choisissez le modèle que vous voulez, y compris local ou ouvert. La licence MIT et l'architecture client/serveur aident ceux qui l'intègrent dans un produit. Il lit `CLAUDE.md` et `.claude/skills` : l'essayer sur un projet déjà prêt pour Claude Code coûte donc peu.

**Limites.** Les valeurs par défaut sont permissives. Avant de le laisser travailler seul sur du code important, configurez les permissions ou utilisez un environnement isolé. La qualité dépend du modèle que vous choisissez. La version 2 a perdu certaines choses : l'intégration avec les language servers n'existe plus et la liste des todos est désactivée par défaut. Le projet avance vite, avec plusieurs releases par semaine.

**À qui il convient.** À qui utilise des modèles ouverts ou locaux pour des raisons de coût, de confidentialité ou de souveraineté des données, et à qui veut comparer plusieurs modèles sur la même tâche. Aussi à qui doit intégrer un agent dans son propre produit via HTTP.

### 16.5 Tableau comparatif

Les deux tableaux résument les sections précédentes. Les exceptions sont dans le texte.

**Le produit**

| Critère | Claude Code (Anthropic) | Codex CLI (OpenAI) | OpenCode (Anomaly) |
|---|-----|-----|-----|
| **Code** | Fermé, propriétaire | Apache-2.0, Rust (IDE et cloud fermés) | MIT, Rust et TypeScript |
| **Modèles** | Claude seulement (aussi via Bedrock, Google Cloud, Foundry) | OpenAI ; tiers via Responses API ; locaux | Presque tous les fournisseurs ; locaux |
| **Accès** | Forfaits payants, API | Forfaits ChatGPT, clé API | Gratuit ; vous payez le fournisseur |
| **Surfaces** | CLI, VS Code, JetBrains, desktop, web, mobile | CLI, IDE, application ChatGPT, cloud | TUI, desktop, web, mobile, éditeurs via ACP, serveur HTTP |
| **Idéal pour** | Qui utilise les modèles Claude | Qui a ChatGPT ou veut la sandbox | Qui veut la liberté de modèle |

**L'agent**

| Critère | Claude Code | Codex CLI | OpenCode |
|---|-----|-----|-----|
| **Permissions** | 6 modes, règles allow/ask/deny, auto mode | Sandbox + politique d'approbation, auto review | Règles allow/ask/deny ; presque tout à allow |
| **Sandbox OS** | À activer ; pas Windows natif | Active par défaut, même sous Windows | Non documentée |
| **Outils natifs** | Fichiers, recherche, shell, web, subagents, liste de tâches, planification, skills, MCP | Shell, patch, plan, subagents, recherche web, MCP | Fichiers, recherche, shell, web, skills, subagents, `execute` |
| **Instructions** | `CLAUDE.md` ou `AGENTS.md` | `AGENTS.md` hiérarchique | `AGENTS.md` ou `CLAUDE.md` |
| **Extensions** | Skills, MCP, hooks, subagents, plugins, mods | Skills, MCP, hooks, subagents, plugins | Skills, MCP, plugins TS, agents personnalisés |
| **Compaction** | Manuelle et automatique, fenêtres de 1M | `/compact`, automatique à seuil configurable | Automatique par défaut, conserve les derniers échanges |

### 16.6 Le reste du paysage

Autour de ces trois-là, il y a un marché encombré, où chaque mois un acteur naît, change de nom, se fait racheter ou ferme. Voici une carte, pas un classement, des harness qui ont un poids réel en décembre 2026.

**Les grands fournisseurs cloud.**

- **Antigravity CLI et Gemini CLI (Google)** : Gemini CLI est open source, sous licence Apache 2.0. Le 19 mai 2026, Google en a annoncé le passage à Antigravity CLI (commande `agy`). La nouvelle CLI est écrite en Go, coordonne plusieurs agents et n'est pas open source. Depuis le 18 juin 2026, Gemini CLI ne sert plus les comptes gratuits, Google AI Pro et Ultra. Elle reste disponible pour les clients Gemini Code Assist Standard et Enterprise et pour ceux qui ont des clés API payantes. Le README avertit toutefois qu'elle n'est pas optimisée pour les modèles Gemini 4.

- **GitHub Copilot CLI** : incluse dans tous les forfaits Copilot, du gratuit à Max (100 dollars par mois), sous licence propriétaire. Elle a un plan mode, un autopilot, des subagents, MCP, des hooks, des plugins et des skills, et une sandbox locale à activer avec `/sandbox enable`. Vous pouvez choisir parmi les modèles de plusieurs éditeurs, dont Claude, GPT et Gemini. Avec `/delegate`, vous passez le travail à Copilot dans le cloud. Elle convient à qui travaille déjà dans GitHub.

- **Kiro CLI (AWS)** : héritière de l'Amazon Q Developer CLI, sortie le 17 novembre 2025 en même temps que l'IDE Kiro, qui mise sur le développement guidé par les spécifications. Depuis la version 3.0, elle utilise le même harness que l'IDE et la version web. Elle a des agents personnalisés, des hooks, des skills, MCP et le mode headless pour la CI/CD, y compris sous Windows. Par défaut, un sélecteur automatique (Auto) choisit le modèle, mais vous pouvez en indiquer un d'Anthropic, d'OpenAI, de xAI ou à poids ouverts. Il y a un forfait gratuit ; les forfaits payants commencent à 20 dollars par mois. C'est le choix naturel pour les équipes sur AWS.

**IDE-first.**

- **Grok Build (l'ex-Cursor)** : en août 2026, SpaceX a racheté Cursor, et à l'automne l'a fusionné avec son propre agent, Grok Build. Cursor est devenu l'application desktop. L'ancienne CLI de Cursor a été fusionnée dans la TUI `grok`, qui en utilise le harness. Elle a un plan mode, des hooks, MCP et des subagents qui s'échangent des messages, et avec le préfixe `&` elle passe la session à un agent cloud. Elle accepte aussi des modèles tiers, dont Claude, mais pas dans les forfaits les moins chers. Le dépôt public de l'ancienne CLI Grok (Apache 2.0) n'a pas bougé depuis le 29 septembre 2026.

- **Amp (Amp Inc.)** : né chez Sourcegraph, c'est une société indépendante depuis décembre 2025. Il utilise les modèles de plusieurs laboratoires et a une CLI, une interface web et des applications pour ordinateur et téléphone. Il mise sur les *orbs*, des machines cloud créées pour chaque conversation, dans lesquelles l'agent continue à travailler quand l'ordinateur est éteint. Le forfait de base est gratuit et accepte vos clés API.

- **Cline** : extension pour VS Code et JetBrains, CLI, application desktop et SDK réutilisable (`@cline/sdk`). Le code est sous Apache 2.0, sauf le plugin JetBrains. Le 16 décembre 2026, Replit a annoncé l'avoir racheté. Les inscriptions au service sont fermées et les crédits déjà achetés s'utilisent jusqu'au 15 janvier 2027. Le code reste sur GitHub, mais avant de l'adopter, attendez de savoir qui le maintiendra.

- **Kilo Code (Anaconda)** : extensions VS Code et JetBrains et CLI, sous licence MIT, avec accès à plus de 500 modèles au prix du fournisseur. Anaconda l'a racheté en juillet 2026.

**L'open source de la communauté.**

- **goose** : agent générique avec CLI et application desktop, open source (Apache 2.0) et multi-modèle. Il est né chez Block et appartient à l'Agentic AI Foundation de la Linux Foundation, la même qui héberge MCP et AGENTS.md. Il intéresse ceux qui cherchent une gouvernance neutre.

- **Pi (Earendil)** : agent pour le terminal créé par Mario Zechner, sous licence MIT, arrivé à la version 1.11 le 21 décembre 2026. Le noyau est minimal, sans subagents ni plan mode. Vous les ajoutez avec des extensions en TypeScript et des paquets, ou vous demandez à Pi de les écrire. Il fonctionne avec plus de 40 fournisseurs et avec les modèles locaux. Il n'a pas de système de permissions et ne demande pas confirmation avant chaque commande : pour l'isoler, il faut un conteneur ou une VM.

- **Crush (Charm)** : agent pour le terminal avec une TUI très soignée, des sessions multiples, LSP et MCP. Il fonctionne avec les principaux fournisseurs et avec les modèles locaux. Il est arrivé à la version 1.0 le 10 décembre 2026. La licence FSL-1.1-MIT n'est pas open source au sens strict : chaque version passe sous licence MIT au bout de deux ans.

- **Warp** : terminal devenu « environnement de développement agentique ». Le client est open source depuis avril 2026 (AGPL v3, avec le framework UI sous MIT). Il peut héberger des agents tiers comme Claude Code et Codex. Depuis août 2026, son agent existe aussi sous forme de CLI séparée, qui tourne dans n'importe quel terminal.

- **Aider** : le pionnier du pair programming dans le terminal, Apache 2.0, avec carte du dépôt et commits Git automatiques. La dernière version sur PyPI date de février 2026 (0.86.2) et le dernier commit de mai 2026 : le projet semble à l'arrêt.

**Laboratoires de recherche et éditeurs de modèles.**

- **Qwen Code (Alibaba)** : né comme fork de Gemini CLI puis développé de façon autonome, licence Apache 2.0. Il est pensé pour les modèles Qwen, mais accepte les API d'OpenAI, d'Anthropic et de Gemini ainsi que les modèles locaux. La version 1.0 est en test.

- **Mistral Vibe** : CLI open source (Apache 2.0) de l'entreprise française Mistral, sortie en décembre 2025 en même temps que le modèle Devstral 2.

- **DeepSeek Harness (`dsh`)** : le harness de DeepSeek, licence MIT, en TypeScript. Chaque partie, boucle agentique comprise, est un plugin remplaçable (nous l'avons utilisé comme exemple dans la [section 1.6](01-claude-code.md#16-modèle-et-harness-ce-qui-transforme-un-modèle-en-agent)). Il se lance avec `npx @deepseek-ai/dsh web`, qui ouvre une interface web locale. Il est en *developer preview*, avec des changements incompatibles annoncés. La note de sécurité dit qu'il n'a pas fait l'objet d'un audit et recommande une machine virtuelle jetable ou un conteneur. Il est plus à étudier qu'à utiliser tous les jours.

À côté des outils, il y a la recherche. **Harness²** de Google Research (Apache 2.0, Python) est un framework qui améliore automatiquement le harness d'un agent. Il travaille sur huit composants, comme le system prompt, les skills et les plugins, sans modifier les poids du modèle, et utilise OpenCode ou Codex comme exécuteurs. Le README précise que ce n'est pas un produit officiel de Google.

Certains ont aussi fermé. **Roo Code**, fork de Cline, a été arrêté le 15 mai 2026, et son dépôt archivé. Comme alternatives, l'équipe indiquait Cline, passé depuis à Replit, et Zoo Code, un fork de la communauté. C'est le risque que l'on court en se liant à un seul harness.

Avant d'adopter l'un de ces outils, vérifiez la licence, les modèles pris en charge et l'état du projet sur le site de l'éditeur.

### 16.7 Comment choisir

Il n'y a pas de vainqueur, notamment parce qu'une bonne partie du résultat vient du modèle ([section 1.6](01-claude-code.md#16-modèle-et-harness-ce-qui-transforme-un-modèle-en-agent)). Les trois harness se ressemblent de plus en plus : mêmes standards, mêmes noms d'événements, commandes pour importer la configuration l'un de l'autre. Les différences de fonctionnalités peuvent disparaître à la prochaine version : raisonnez sur les différences structurelles.

**Quand un autre harness convient mieux que Claude Code.**

- **Vous voulez ou devez utiliser des modèles non Anthropic.** Claude Code ne les prend pas en charge. Pour un modèle OpenAI, choisissez Codex. Si vous voulez changer de modèle librement, ou utiliser des modèles ouverts, choisissez OpenCode.
- **Il vous faut un harness open source.** Si vous devez l'inspecter, le modifier ou le distribuer dans un produit, Claude Code est exclu d'emblée. Codex CLI et OpenCode, non.
- **Contraintes de données ou de réseau.** Si le code ne doit pas sortir du réseau de l'entreprise, il vous faut un harness ouvert avec un modèle local : OpenCode, ou Codex avec `--oss`. Mais évaluez sur votre tâche ce qu'un modèle local perd par rapport à un modèle de pointe.
- **Contraintes de fournisseur.** Si l'entreprise utilise déjà ChatGPT, le coût supplémentaire de Codex peut être nul. L'inverse vaut aussi : avec un contrat AWS, Google Cloud ou Azure, Claude Code via Bedrock, Google Cloud ou Foundry évite un fournisseur de plus.
- **Sandbox déjà active, ou Windows natif.** Codex l'active tout seul, même sous Windows. Dans Claude Code, c'est à vous de l'activer, et sous Windows il vous faut WSL2.

**Quand Claude Code reste le choix le plus solide.** Quand vous utilisez déjà les modèles Claude et qu'il vous faut des hooks, des plugins et des subagents mûrs et bien documentés. Ou quand vous travaillez dans le terminal, l'IDE et le web avec la même configuration. Et c'est l'outil auquel ce livre vous a préparé.

**En utiliser plus d'un est normal.** Vous pouvez en garder un pour le travail quotidien et un second pour une code review avec un autre modèle. Le second aide aussi à comprendre si un problème vient du modèle ou du harness. Le vrai coût, c'est de maintenir deux configurations.

**Instructions portables : `AGENTS.md` et `CLAUDE.md`.** `AGENTS.md` est le fichier d'instructions de Codex et d'OpenCode. Depuis la v2.1.277, Claude Code le lit aussi, mais avec des règles différentes :

- Claude Code, par défaut, lit `AGENTS.md` **seulement quand il ne trouve aucun `CLAUDE.md`** dans le répertoire de travail ou au-dessus. Un paramètre permet de lire les deux. Il ne lit ni `AGENTS.override.md` ni le dossier `.agents/`. Si vous avez les deux fichiers, la documentation conseille d'importer `@AGENTS.md` dans `CLAUDE.md` ([section 7.5](07-memoire.md#importer-des-fichiers-avec-la-syntaxe-path)). Sous Windows, elle déconseille le lien symbolique entre les deux.
- Codex concatène les `AGENTS.md` de la racine du dépôt au répertoire courant, comme on l'a vu dans la section 16.3.
- OpenCode lit `AGENTS.md` et, dans les dossiers où il manque, se rabat sur `CLAUDE.md`.

Avec plusieurs harness sur le même dépôt, mettez dans `AGENTS.md` les instructions partagées : stack, commandes, conventions, règles intangibles. Écrivez ensuite un `CLAUDE.md` court, qui importe `@AGENTS.md`. N'y ajoutez que ce qui concerne Claude Code, par exemple les skills, les hooks ou les subagents du projet.

Il en va de même pour les skills. Codex suit le standard ouvert Agent Skills, OpenCode utilise le même format `SKILL.md` et lit aussi `.claude/skills`. Une skill bien écrite a donc de bonnes chances de fonctionner ailleurs. Ce n'est pas garanti : les champs du frontmatter et les façons de l'invoquer ne coïncident pas tout à fait. Et une skill qui fait appel à des outils propres à un harness ne fonctionne pas dans les autres.

**La leçon pratique.** Choisissez le harness comme vous choisiriez un système de build : en fonction des modèles, de la licence, des données, de la plateforme et des contrats. Essayez-le sur vos tâches réelles, avec le modèle que vous utiliserez vraiment. Méfiez-vous des comparaisons qui ne disent pas quel modèle et quel niveau de raisonnement elles ont utilisés. Et investissez dans ce qui survit au changement d'outil : des instructions versionnées, des tests qui servent de garde-fous ([section 9.7](09-securite.md#97-les-tests-comme-garde-fous-de-correction)), des serveurs MCP que n'importe quel harness peut utiliser.

---

> ← [15. Workflows avancés et astuces](15-workflows-avances.md) | [Sommaire](README.md) | [17. Conclusions : pourquoi la CLI et pas seulement le chat](17-conclusions.md) →
