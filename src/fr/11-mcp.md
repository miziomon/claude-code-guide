# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills : le mécanisme d'extension](10-skills.md) | [Sommaire](README.md) | [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) →

---

## 11. MCP : intégrer des services externes

Le **Model Context Protocol (MCP)** est le moyen par lequel Claude Code dialogue avec des systèmes externes : API, bases de données, services SaaS, systèmes de fichiers hors du répertoire de travail. Là où les skills (chap. 10) étendent ce que Claude *sait faire* avec des instructions et du code locaux, MCP étend l'ensemble des systèmes auxquels il *peut se connecter*. Pour une comparaison rapide des mécanismes d'extension, voir la carte en [14.1](14-plugins.md#141-les-mécanismes-dextension-de-claude-code-une-carte).

### 11.1 Ce qu'est MCP et pourquoi il existe

Le **Model Context Protocol (MCP)** est un protocole ouvert, publié en open source par Anthropic en novembre 2024, qui standardise la façon dont une application d'IA (l'**host**) se connecte à des sources de données et à des outils externes : fichiers d'un système, bases de données, API de services, dépôts git, calendriers, systèmes de tickets, tout ce qui est accessible par du code.

L'idée est simple et naît d'un problème concret. Avant MCP, chaque IDE d'IA (Claude Code, Cursor, Continue, ChatGPT desktop, Cline, des dizaines d'autres) avait son propre mécanisme pour se connecter à GitHub, Postgres, Slack, etc. Pour qui développait une intégration, cela voulait dire l'écrire N fois, une par client. Pour qui utilisait plusieurs outils, chaque client avait une matrice de connecteurs incompatibles entre eux : l'intégration GitHub de Cursor ne fonctionnait pas dans Claude Code, et inversement.

MCP résout ce problème avec la même logique que celle par laquelle l'USB-C a remplacé les dizaines de connecteurs propriétaires : il définit **un protocole standard** entre client (host d'IA) et serveur (l'intégration). Une intégration s'écrit une seule fois et fonctionne partout où MCP est pris en charge. Le projet maintient des SDK officiels pour C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift et TypeScript, ainsi qu'un petit ensemble de serveurs de référence à vocation de démonstration (Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time). Beaucoup des premiers serveurs de référence, dont GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry et Brave Search, ont été archivés dans le dépôt `servers-archived` et ne reçoivent plus de mises à jour (situation en octobre 2026).

En octobre 2026 l'adoption est large : **Claude Code, Cursor, Windsurf, Cline, Continue, GitHub Copilot et plusieurs autres clients prennent en charge MCP** nativement. Il existe des centaines de serveurs publiés par la communauté et par les fournisseurs de services ; le point de départ le plus fiable est l'[Anthropic Directory](https://claude.ai/directory), qui rassemble des connecteurs distants relus et ajoutables à Claude Code avec `claude mcp add`.

La spécification n'utilise pas de numéros de version sémantiques mais des révisions datées (format `YYYY-MM-DD`), incrémentées seulement quand des changements rétro-incompatibles sont introduits. En octobre 2026 la révision courante est la **2026-07-28**, qui change beaucoup de choses par rapport à la 2025-11-25 : le protocole devient *stateless*, le handshake `initialize` et les sessions au niveau du protocole disparaissent, et chaque requête transporte la version et les capabilities du client ; Roots, Sampling et Logging sont dépréciés, tout comme l'ancien transport HTTP+SSE. Les révisions précédentes restent interopérables grâce aux mécanismes de compatibilité prévus par la spécification, et Claude Code choisit de lui-même la révision à utiliser avec chaque serveur (section 11.2), donc en pratique quotidienne il n'y a pas à s'en soucier.

Pour le dire avec une métaphore : MCP est le **pilote standard entre Claude Code et le reste du monde**. Si vous voulez que Claude fasse quelque chose qu'il ne sait pas faire nativement, comme lire votre CRM, publier sur WordPress ou interroger une base de données interne, la réponse moderne est d'écrire un serveur MCP (ou de trouver celui qui fait déjà l'affaire) et de l'enregistrer.

### 11.2 L'architecture du protocole

MCP est un protocole **client-serveur** basé sur **JSON-RPC 2.0**. Trois composants principaux :

- **Host** : l'application d'IA de l'utilisateur (pour nous Claude Code), qui ne parle pas directement aux serveurs MCP mais utilise un ou plusieurs *clients*.
- **Client** : une connexion 1:1 vers un seul serveur. Claude Code crée un client pour chaque serveur MCP configuré. Le client gère la connexion (démarrage du processus, échange de messages, cycle de vie) et isole le serveur du reste de l'host.
- **Serveur** : le processus qui expose des fonctionnalités. Il peut être écrit dans n'importe quel langage pour lequel il existe un SDK MCP (les SDK officiels sont ceux listés dans la [section 11.1](#111-ce-quest-mcp-et-pourquoi-il-existe)). Il communique avec le client via un transport standard.

**Transports.** La spécification 2026-07-28 en définit deux :

- **stdio** (entrée/sortie standard) : le client lance le serveur comme sous-processus et communique via stdin/stdout avec des messages JSON-RPC séparés par un retour à la ligne. C'est le transport le plus courant pour les serveurs locaux (système de fichiers, base de données, nos propres processus) : simple, sûr par défaut parce qu'il reste dans le système de l'utilisateur, sans réseau à gérer.
- **Streamable HTTP** : chaque message est un POST vers un unique endpoint MCP, et la réponse arrive comme objet JSON ou comme flux SSE lié à cette seule requête. C'est le mode des serveurs hébergés (cloud) ou partagés entre clients différents, et il demande une gestion de l'authentification et des considérations de latence qui ne se posent pas pour stdio. Dans Claude Code il s'enregistre avec `--transport http` ; dans les fichiers de configuration le champ `type` accepte `http` ou l'alias `streamable-http`.

```
┌──────────────────────────────────────────────────────────┐
│                    HOST (Claude Code)                    │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│  │ Client A │   │ Client B │   │ Client C │              │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘              │
└───────┼──────────────┼──────────────┼────────────────────┘
        │ stdio        │ stdio        │ Streamable HTTP
        │              │              │
┌───────▼──────┐ ┌─────▼──────┐ ┌────▼─────────────────┐
│  Serveur WP  │ │  Serveur   │ │  Serveur distant     │
│  (Python loc)│ │  base de   │ │  (Linear / Notion)   │
└──────────────┘ └────────────┘ └──────────────────────┘
```

L'ancien transport **HTTP+SSE**, déprécié depuis la révision 2025-03-26, ne reste dans la spécification qu'en attendant sa suppression : Claude Code le prend encore en charge (`--transport sse`) et, depuis la v2.1.265, se rabat de lui-même sur SSE quand un serveur n'accepte pas HTTP. Claude Code offre enfin un transport qui lui est propre, **WebSocket** (`"type": "ws"`), pensé pour les serveurs distants qui doivent pousser des événements vers la session : il se configure uniquement via JSON et n'accepte que l'authentification par header, sans OAuth. Le guide se concentre sur les serveurs stdio locaux ; nous reviendrons sur les serveurs distants dans la section 11.6.

**Version et capabilities.** Jusqu'à la révision 2025-11-25, client et serveur ouvraient la session par un handshake (`initialize`) dans lequel ils déclaraient ce qu'ils prenaient en charge. La révision 2026-07-28 supprime le handshake : chaque requête transporte dans le champ `_meta` la version du protocole et les capabilities du client, et le serveur expose la méthode `server/discover` par laquelle le client peut connaître à l'avance les versions prises en charge, les capabilities et l'identité du serveur. La direction des messages change aussi : le serveur n'initie plus de requêtes vers le client, et quand il lui faut une information supplémentaire (par exemple une confirmation de l'utilisateur) il renvoie un résultat de type `input_required`, auquel le client répond en répétant la requête d'origine avec les données manquantes. Avec son runtime MCP le plus récent (dit v2, par défaut dans toutes les sessions depuis la v2.1.274), Claude Code demande à chaque serveur HTTP et, depuis la v2.1.292, à chaque serveur stdio aussi s'il prend en charge la nouvelle révision et l'utilise avec ceux qui répondent oui, en conservant le handshake précédent avec les autres ; la variable `MCP_PROTOCOL_NEGOTIATION=legacy` maintient tous les serveurs sur l'ancien handshake.

Les **trois primitives** d'un serveur MCP :

- **Tools** : des fonctions que le serveur expose et que Claude peut invoquer. Chacune a un nom (`wp_create_post`), une description textuelle lisible par l'IA et un schéma JSON des arguments. Quand Claude décide d'appeler un tool, il envoie une requête `tools/call`, le serveur l'exécute et renvoie le résultat. C'est la primitive la plus utilisée.
- **Resources** : des données adressables par URI (`wp://posts/123`, `file:///etc/hosts`), que le serveur expose comme une « bibliothèque » dans laquelle Claude peut lire. À la différence des tools, lire une resource est un pur GET, sans effets de bord.
- **Prompts** : des templates de prompt réutilisables que le serveur peut fournir à l'utilisateur comme « presets », typiquement exposés comme commande `/server-name:prompt-name` dans l'host.

Pour notre exemple WordPress nous n'utiliserons que les **tools** (création/mise à jour d'articles, liste des catégories) : c'est la partie la plus productive du protocole, tandis que resources et prompts, bien qu'utiles, sont moins courants dans les serveurs personnalisés.

### 11.3 Configurer un serveur MCP existant

La configuration est déclarative : chaque serveur est une entrée sous la clé `mcpServers` d'un fichier JSON, et Claude Code le démarre ou le contacte automatiquement au début de la session. Attention au bon fichier : les serveurs MCP **ne** se déclarent **pas** dans `settings.json`. Il y a trois scopes :

- **local** (par défaut) : le serveur n'est disponible que dans le projet où vous l'avez ajouté et reste privé. Claude Code l'enregistre dans `~/.claude.json`, sous le chemin de ce projet ; c'est le choix adapté aux serveurs expérimentaux ou avec des identifiants personnels.
- **project** : le serveur vit dans le fichier `.mcp.json` à la racine du projet, que l'on commite pour que toute l'équipe obtienne les mêmes serveurs (un serveur pour parler à la base de staging du client). Par sécurité, avant d'utiliser un serveur de `.mcp.json` Claude Code demande l'approbation dans la session interactive ; les choix se remettent à zéro avec `claude mcp reset-project-choices`, et pour refuser ou accepter de façon permanente un serveur proposé par le dépôt on écrit son nom dans les clés des settings `disabledMcpjsonServers` ou `enabledMcpjsonServers`, par exemple dans son propre `.claude/settings.local.json`.
- **user** : le serveur est disponible dans tous vos projets, et il est lui aussi enregistré dans `~/.claude.json` ; adapté aux intégrations transversales (votre serveur MCP pour le CRM de l'entreprise).

Si le même nom apparaît dans plusieurs scopes, c'est, dans l'ordre, local qui l'emporte, puis project, puis user, et l'entrée retenue est utilisée en entier, sans fusion des champs.

Exemple de `.mcp.json` avec trois serveurs en même temps (un GitHub distant via HTTP et deux locaux) :

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_MCP_PAT}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/maurizio/progetti"
      ]
    },
    "db": {
      "command": "npx",
      "args": [
        "-y",
        "@bytebase/dbhub",
        "--dsn",
        "${STAGING_DSN}"
      ]
    }
  }
}
```

Points clés :

- **`type`** : pour les serveurs distants il est obligatoire (`http`, `sse` ou `ws`) ; une entrée sans `type` est lue comme un serveur stdio, donc une entrée avec `url` mais sans `type` est une erreur de configuration.
- **`command` + `args`** : exécutable et arguments des serveurs stdio. `npx -y` est le pattern standard pour les serveurs distribués sur npm (il les télécharge à la volée). Pour Python on utilise typiquement `uvx` ou `python -m`.
- **`env`** : variables d'environnement passées au serveur. Les interpolations `${VAR}` sont résolues par Claude Code lui-même, à partir de l'environnement dans lequel il a été lancé ; la syntaxe avec valeur de repli `${VAR:-default}` est aussi prise en charge, et l'expansion fonctionne dans les champs `command`, `args`, `env`, `url` et `headers`. Si une variable n'est pas définie et n'a pas de valeur par défaut, Claude Code charge quand même le serveur en laissant le texte `${VAR}` non expansé et signale la variable manquante dans `claude mcp list` et dans `/mcp` : un serveur qui échoue pour un token « erroné » n'a souvent qu'une variable non exportée. La façon correcte de passer des secrets reste de les mettre dans `.env`/`.envrc` et de les exporter avant de lancer Claude, sans les coder en dur dans le JSON commité.
- **Noms des variables** : dans les `url` et les `headers` des serveurs distants, certaines variables d'identifiants (celles de Claude Code comme `ANTHROPIC_API_KEY`, celles des fournisseurs cloud et d'autres comme `NPM_TOKEN`) sont lues comme vides, pour qu'un `.mcp.json` ne puisse pas les envoyer à un serveur tiers. C'est pourquoi l'exemple utilise un nom qui lui est propre, `GITHUB_MCP_PAT`.
- **Pas de secrets dans le dépôt** : une entrée `mcpServers` commitée qui contient un token en clair est un incident de sécurité en attente ; utilisez toujours `${VAR}` avec des secrets chargés depuis l'extérieur.

**Commandes slash et CLI dédiées.** Plutôt que d'écrire le JSON à la main, mieux vaut laisser Claude Code écrire la bonne entrée dans le bon fichier avec `claude mcp add`, qui n'est pas un assistant guidé mais une commande avec des options. La forme est `claude mcp add [options] <name> <url>` pour les serveurs distants et `claude mcp add [options] <name> -- <commande> [args...]` pour les serveurs stdio. Les options de Claude (`--transport`, `--scope`, `--env`, `--header`) doivent toutes se trouver avant le double tiret `--`, qui les sépare de la commande de démarrage du serveur : ce qui suit `--` arrive intact au serveur, y compris des options comme `-y` que Claude Code essaierait sinon d'interpréter comme les siennes.

```bash
# Serveur distant (scope local, le défaut)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# Serveur stdio partagé avec l'équipe (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=CLE --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Entrée JSON toute prête
claude mcp add-json <name> '<json>'

claude mcp list            # liste et état de santé
claude mcp get <name>      # détail d'un serveur
claude mcp remove <name>   # suppression
claude mcp login <name>    # flux OAuth depuis le terminal
claude mcp logout <name>   # efface les identifiants

# En session interactive
/mcp                       # état, tools, login, désactivation
```

L'option `--env` accepte plusieurs paires `CLE=valeur` : si le nom du serveur la suit directement, la CLI le lit comme une paire supplémentaire et rejette la commande, et c'est pour cela que dans l'exemple `--transport stdio` se trouve entre `--env` et le nom. Chaque `add` réussi affiche une ligne `Added ...`, qui confirme seulement l'écriture de la configuration : pour savoir si le serveur se connecte vraiment il faut `claude mcp get <name>`. Un avertissement pour les serveurs WebSocket : `--transport` n'accepte pas `ws`, ils s'ajoutent donc avec `claude mcp add-json` ou directement dans `.mcp.json`.

**Débogage.** Si un serveur ne démarre pas (erreur au lancement, dépendance manquante, variable non exportée), `claude mcp list` l'affiche comme `✘ Failed to connect` avec le détail de l'erreur, `claude mcp get <name>` reprend le même détail sur une ligne `Issue:` et `/mcp` en montre l'état dans la vue du serveur. Pour traquer des problèmes plus subtils, on peut démarrer Claude Code avec `--debug-file <chemin>` et lire le journal, ou lancer la commande du serveur à la main depuis le terminal pour voir s'il démarre sans erreur.

### 11.4 Des serveurs MCP utiles : une sélection

En octobre 2026 l'écosystème MCP est vaste, et la tendance la plus nette est que les fournisseurs de services publient désormais des **serveurs distants officiels**, qui s'ajoutent avec une URL et s'authentifient via OAuth sans rien installer, tandis que les anciens serveurs de référence `@modelcontextprotocol/*` pour GitHub, PostgreSQL, SQLite, Puppeteer, Slack et Sentry ont été archivés. Une sélection de serveurs avec lesquels il vaut la peine de se familiariser :

- **GitHub MCP Server** (`github/github-mcp-server`) : gestion complète des dépôts, issues, PR, actions. C'est le premier MCP à configurer pour qui développe sur GitHub, officiel et maintenu par GitHub lui-même. L'ancien paquet `@modelcontextprotocol/server-github` a été archivé et ne reçoit plus de mises à jour : aujourd'hui la voie recommandée est le serveur distant, qui s'enregistre avec `claude mcp add --transport http github https://api.githubcopilot.com/mcp/` et s'authentifie avec un Personal Access Token ou avec le flux OAuth via `/mcp`.
- **`@modelcontextprotocol/server-filesystem`** : accès contrôlé à des répertoires précis du système de fichiers. Utile pour travailler sur des projets hors du répertoire de travail de Claude Code (par ex. lire de la documentation dans `~/Documents/specs`). Les chemins autorisés sont passés en arguments.
- **DBHub** (`@bytebase/dbhub`) : serveur stdio qui relie Claude à une base de données relationnelle (PostgreSQL et autres) via la chaîne de connexion passée avec `--dsn` ; requêtes et inspection du schéma. Avec un utilisateur en lecture seule dans la chaîne de connexion, il est excellent pour explorer des bases de staging sans risque d'écriture. Il prend la place des serveurs PostgreSQL et SQLite archivés.
- **Playwright MCP** (`@playwright/mcp`) : automatisation du navigateur (navigation, captures d'écran, interaction avec les pages), alternative maintenue au serveur Puppeteer archivé ; il se marie très bien avec la skill `webapp-testing` (chap. 10).
- **Slack** (distant, `https://mcp.slack.com/mcp`) : envoi de messages et lecture de canaux avec authentification OAuth, utile pour les notifications de fin de tâches longues ou les rapports automatiques.
- **Sentry** (distant, `https://mcp.sentry.dev/mcp`) : accès aux données d'error tracking ; il peut récupérer la stack trace d'une exception récente et la donner à Claude pour la correction du bug, en tandem avec le chap. 15.2 (La chasse aux bugs avec le TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`) : système de tickets et base de connaissances, tous deux distants et officiels. Ils permettent à Claude de lire le contexte d'une tâche dans Linear et de produire la PR correspondante.

L'[Anthropic Directory](https://claude.ai/directory) et les catalogues de la communauté en recensent des centaines d'autres : avant d'écrire un MCP de zéro, mieux vaut chercher s'il existe déjà un serveur adapté, en préférant ceux publiés par le fournisseur du service. La règle de préférence, la même que vous retrouverez en 11.6, est celle-ci : si le problème est local, les outils natifs ou une skill le résolvent ; s'il faut dialoguer avec un service externe, on cherche d'abord un **MCP existant** et on n'en écrit un **sur mesure** qu'en dernier recours.

### 11.5 Créer un serveur MCP de zéro : publier sur WordPress

Cas d'usage : nous voulons que Claude Code puisse **publier des contenus sur un site WordPress** sans devoir ouvrir le tableau de bord wp-admin. Le scénario typique : vous discutez avec Claude d'un article (vous l'écrivez en Markdown, il vous suggère l'angle éditorial), et vous voulez clore la session avec *« publie cet article comme brouillon dans la catégorie 'Tutorial' »*. Sans MCP, Claude peut tout au plus vous dire « voici les étapes à faire dans l'admin » ; avec MCP, il le fait lui-même.

#### Prérequis

1. Un site WordPress avec l'API REST active (dans le cœur depuis la version 4.7).
2. Un **Application Password** généré depuis le profil utilisateur WordPress (utilisateur → modifier le profil → « Application Passwords »). C'est un mot de passe dédié à une seule application, long de 24 caractères et distinct du mot de passe principal : il reste valide pour toutes les requêtes suivantes tant que vous ne le révoquez pas depuis le profil utilisateur, sans avoir à changer le vrai mot de passe.
3. **Python 3.11+** (la version minimale déclarée dans le `pyproject.toml` de l'exemple) et le SDK officiel : `pip install mcp httpx python-dotenv`.

#### Structure du projet

Le code complet vit dans le dépôt du guide, dans `src/examples/wordpress-publisher-mcp/` :

```
src/examples/wordpress-publisher-mcp/
├── server.py        ← serveur MCP avec les trois tools
├── pyproject.toml   ← dépendances (mcp, httpx, python-dotenv)
├── .env.example     ← modèle d'identifiants (à copier en .env)
└── README.md        ← instructions d'installation et de configuration
```

`.env` (à ne jamais commiter ; partir de `.env.example`) :

```
WP_BASE_URL=https://miosito.example.com
WP_USERNAME=maurizio
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
```

#### Le code du serveur (`server.py`)

Le cœur du serveur est la mise en place de l'authentification et les décorateurs de tool FastMCP. En voici la structure avec le tool principal :

```python
import os, base64, httpx
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv

load_dotenv()
# Auth Basic avec le WP Application Password
auth_token = base64.b64encode(
    f"{os.environ['WP_USERNAME']}:{os.environ['WP_APP_PASSWORD']}".encode()
).decode("ascii")
HEADERS = {"Authorization": f"Basic {auth_token}", "Content-Type": "application/json"}
BASE_URL = os.environ["WP_BASE_URL"].rstrip("/")

mcp = FastMCP("wordpress-publisher")

@mcp.tool()
def wp_create_post(
    title: str,
    content: str,
    status: str = "draft",
    categories: list[int] | None = None,
) -> dict:
    """
    Crée un nouvel article sur WordPress.
    Args: title, content (HTML), status ("draft"/"publish"), categories (liste d'ID)
    Returns: dict avec id, status, link, modified de l'article créé.
    """
    payload = {"title": title, "content": content, "status": status}
    if categories:
        payload["categories"] = categories
    response = httpx.post(f"{BASE_URL}/wp-json/wp/v2/posts",
                          headers=HEADERS, json=payload, timeout=30.0)
    response.raise_for_status()
    data = response.json()
    return {"id": data["id"], "status": data["status"],
            "link": data["link"], "modified": data["modified"]}

if __name__ == "__main__":
    mcp.run()
```

Les deux autres tools suivent le même schéma :

- **`wp_publish_post(post_id)`** : fait passer l'état d'un brouillon à `"publish"` via `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`** : récupère toutes les catégories du site via `GET /wp-json/wp/v2/categories`.

> Code complet, `.env.example`, `pyproject.toml` et `README` dans [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) dans le dépôt du guide.

#### Enregistrement dans Claude Code

Le plus rapide est de laisser Claude Code écrire l'entrée, qui avec le scope par défaut (local) l'enregistre dans `~/.claude.json` pour le seul projet courant :

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /chemin/absolu/vers/server.py
```

En ajoutant `--scope user`, le serveur devient disponible dans tous vos projets. On peut aussi le déclarer à la main dans le fichier `.mcp.json` à la racine du projet, en se rappelant que ce fichier se commite et qu'un chemin absolu n'est valable que sur votre machine :

```json
{
  "mcpServers": {
    "wordpress-publisher": {
      "command": "python",
      "args": ["/chemin/absolu/vers/server.py"]
    }
  }
}
```

Les identifiants n'apparaissent dans aucun des deux cas : `server.py` les lit dans son propre `.env` avec `load_dotenv()`.

#### Test interactif

Lancez Claude Code, exécutez `/mcp` pour vérifier que le serveur `wordpress-publisher` est connecté et qu'il montre trois tools. Puis une conversation typique :

> **Vous** : je viens de finir d'écrire un article sur le Plan Mode, tu le trouves dans `articolo-plan-mode.md`. Publie-le comme brouillon dans la catégorie « Tutorial ».
>
> **Claude** : Je lis d'abord le fichier pour en extraire le titre et le contenu.
> *[Read articolo-plan-mode.md]*
> J'ai lu l'article : 1840 mots, titre *« Plan Mode : réfléchir avant d'écrire »*. Je récupère les ID des catégories pour trouver « Tutorial ».
> *[wp_list_categories]*
> La catégorie « Tutorial » a l'ID **7**. Je procède à la création du brouillon.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Brouillon créé. ID **142**, lien [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). Voulez-vous que je le publie maintenant ou reste-t-il en brouillon pour relecture ?
>
> **Vous** : Laisse-le en brouillon, je dois revoir les images.

#### Ce qui se passe en coulisses

Claude Code a :

1. Lu `articolo-plan-mode.md` avec son outil natif Read.
2. Compris qu'il fallait l'ID de la catégorie, donc appelé `wp_list_categories` (un tool MCP).
3. Cherché « Tutorial » parmi les catégories renvoyées et extrait l'ID 7.
4. Appelé `wp_create_post` avec le titre, le contenu et les catégories.
5. Rapporté le résultat avec le lien de prévisualisation.

Tout se passe en JSON-RPC entre le client (Claude Code) et notre serveur Python qui tourne comme sous-processus local : aucun saut réseau sur les données sensibles, seulement les requêtes HTTPS vers le serveur WordPress, exactement comme si l'utilisateur les avait faites depuis un client REST.

Une remarque sur la révision du protocole : comme Claude Code conserve le handshake antérieur à la révision 2026-07-28 avec les serveurs stdio qui ne la prennent pas en charge ([section 11.2](#112-larchitecture-du-protocole)), l'exemple fonctionne aussi avec une version du SDK Python qui n'implémente pas la nouvelle révision. Le paquet `mcp` implémente la révision 2026-07-28 depuis la version 2.0 (28 juillet 2026, le jour même de la spécification) et continue de servir les révisions précédentes depuis le même serveur ; la release courante en octobre 2026 est la 2.3 (2 octobre 2026). L'exemple utilise l'API de la série 1.x (`FastMCP` depuis `mcp.server.fastmcp`) : avec `mcp` 2.x l'import échoue, parce que `FastMCP` est devenu `MCPServer` dans `mcp.server.mcpserver` (vérifié avec la 2.3), et c'est pourquoi le `pyproject.toml` de l'exemple fixe `mcp>=1.0,<2` ; la série 1.x reste publiée et la migration vers la 2.x est décrite dans le guide officiel du SDK.

#### Extensions naturelles

À partir de ce squelette, il est facile d'aller plus loin :

- ajouter `wp_upload_media` pour envoyer des images dans la médiathèque ;
- ajouter `wp_list_drafts` pour récupérer les brouillons existants ;
- ajouter `wp_schedule_post` pour les publications planifiées (`status: "future"` avec `date`) ;
- exposer les catégories et les articles comme **resources** (URI `wp://categories`, `wp://posts/{id}`) pour donner à Claude une visibilité sur le catalogue sans devoir invoquer un tool à chaque fois.

Pour qui vient du monde des plugins WordPress : ce serveur MCP est en pratique un **client REST côté IA**. Tout ce que votre plugin peut faire via l'API REST, votre MCP peut l'exposer comme tool.

### 11.6 Considérations de sécurité et d'exploitation

Quelques points d'attention séparent une expérimentation d'un serveur MCP prêt pour un usage professionnel.

**Aucune sandbox automatique.** Un serveur MCP s'exécute en tant que *vous* : il a vos droits sur le système de fichiers, l'accès au réseau et les tokens que vous lui passez via l'env, et rien ne l'isole du reste du système. Conséquences pratiques :

- **Auditez le code** avant d'installer des serveurs MCP tiers, surtout s'ils viennent de marketplaces peu surveillées. Un serveur malveillant peut lire votre `~/.ssh` ou exfiltrer des secrets depuis l'env, et même un serveur honnête qui récupère des contenus externes (pages web, tickets, e-mails) expose la session au risque de prompt injection (voir [section 9.6](09-securite.md#96-prompt-injection)).
- **Gardez vos serveurs MCP personnalisés dans des dépôts que vous contrôlez**, pas comme dépendances npx anonymes.
- **N'approuvez pas à l'aveugle les serveurs d'un `.mcp.json`** : dans un dépôt cloné, c'est le fichier lui-même qui propose les serveurs, et c'est pour cela que Claude Code demande confirmation avant de les utiliser. Dans `claude -p`, dans les sessions Agent SDK et dans les sessions cloud, la demande ne peut pas apparaître et les serveurs de projet sont chargés sans rien demander : pour en exclure un, on utilise `disabledMcpjsonServers` dans les settings (voir [section 11.3](#113-configurer-un-serveur-mcp-existant)), ou `--strict-mcp-config` avec `--mcp-config` pour n'utiliser que les serveurs indiqués.
- **Utilisez des Application Passwords / clés API au scope minimal**, jamais le mot de passe personnel principal : vous les révoquez en un clic si besoin.

**Permission deny pour les tools sensibles.** Les tools MCP entrent dans le système de permissions de Claude Code (chap. 9). Pour les serveurs aux tools risqués (supprimer des articles, exécuter des requêtes DELETE), il vaut la peine de mettre les tools destructifs sur liste noire dans `permissions.deny` :

```json
{
  "permissions": {
    "deny": [
      "mcp__wordpress-publisher__wp_delete_post",
      "mcp__postgres__query_write"
    ]
  }
}
```

Le pattern `mcp__<server>__<tool>` permet de viser précisément un seul tool, tandis qu'un astérisque dans la partie du nom du tool couvre un groupe ou le serveur entier : `mcp__github__get_*` pour tous les tools de lecture, `mcp__wordpress-publisher__*` pour tous les tools du serveur. L'astérisque n'est pas accepté dans le nom du serveur, sauf la forme `mcp__*`, qui dans une règle `deny` interdit tout tool MCP. Attention à la sémantique : une règle dans `deny` bloque le tool sans rien demander, tandis que c'est la règle `ask` qui force la confirmation explicite à chaque invocation. Les règles sont évaluées dans l'ordre deny, ask, allow : si vous voulez qu'un tool destructif reste utilisable mais toujours derrière une confirmation, mettez-le dans `permissions.ask` ; si vous voulez l'interdire complètement, mettez-le dans `permissions.deny`.

**Journalisation et audit.** Pour comprendre ce que votre MCP fait vraiment en production, associez-lui un **hook PostToolUse** (chap. 13) qui journalise chaque invocation de tool MCP en JSON Lines ; patterns concrets dans la [section 13.6](13-hooks.md#136-exemples-pratiques), en adaptant l'exemple B (journal d'audit sur Edit/Write) aux tools MCP. Le résultat est une traçabilité totale de qui (utilisateur, modèle), quoi (quel tool MCP), quand et avec quels arguments.

**MCP distants.** Les serveurs accessibles via Streamable HTTP (serveurs hébergés, partagés entre équipes) ajoutent une dimension : latence et authentification réseau. Claude Code prend en charge OAuth 2.0 : quand un serveur répond `401` ou `403`, il le signale dans `/mcp`, d'où l'on termine le login dans le navigateur, ou bien on lance `claude mcp login <name>` directement depuis le terminal (avec `--no-browser` dans une session SSH) ; les tokens sont enregistrés et renouvelés automatiquement et se révoquent avec « Clear authentication » dans `/mcp` ou avec `claude mcp logout <name>`. Sinon, on passe un token statique avec `--header`, auquel cas un `401` est rapporté comme connexion échouée, sans repli sur OAuth. Pour des intégrations stables au niveau de l'équipe, un serveur hébergé est préférable ; pour l'expérimentation et les intégrations personnelles, stdio local est plus simple et plus sûr par défaut. Le protocole est le même, seul le transport change.

**Contrôle centralisé.** Les organisations qui doivent gouverner quels serveurs MCP peuvent être utilisés disposent de la configuration gérée (*managed MCP*) : un fichier `managed-mcp.json` distribué par les administrateurs impose un ensemble fixe de serveurs, la clé `managedMcpServers` des managed settings fournit des serveurs distants à tous les utilisateurs à côté des leurs, et les clés `allowedMcpServers` et `deniedMcpServers` limitent quels serveurs peuvent être ajoutés. L'auteur d'un serveur peut en outre marquer un tool précis avec `_meta["anthropic/requiresUserInteraction"]: true`, et Claude Code en demandera l'approbation à chaque appel, même en mode `auto` ou `bypassPermissions` et même en présence de règles `allow`.

**Quand un MCP N'EST PAS nécessaire.** Si la tâche est purement locale (lecture d'un fichier, exécution d'un script), Claude Code a déjà Read/Write/Bash comme outils natifs : s'écrire un MCP pour faire ce que Bash fait déjà est de l'overkill. La règle est : **MCP pour les services externes ou les protocoles réseau ; outils natifs pour le système local de l'utilisateur**. Dans le doute, d'abord une skill (chap. 10) ou une commande slash personnalisée ; MCP seulement quand il s'agit d'un système externe avec lequel Claude doit dialoguer via une API.

### 11.7 Gérer le coût des serveurs MCP sur le contexte

Chaque serveur MCP actif contribue au contexte de la session avec les définitions de ses tools : nom, description, schéma JSON des arguments. Par défaut, Claude Code atténue le problème avec le *tool search* (décrit plus loin), qui au démarrage ne charge que les noms des tools et les instructions des serveurs ; le poids complet des définitions réapparaît toutefois chaque fois que le tool search est éteint ou indisponible (par exemple derrière un proxy ou une passerelle tierce, ou avec `ENABLE_TOOL_SEARCH=false`) et pour les serveurs marqués `alwaysLoad`. Dans ces cas, le poids va de quelques centaines de tokens pour les serveurs simples à des milliers pour les serveurs avec beaucoup de tools ou des descriptions élaborées, et avec une dizaine de serveurs actifs la « tare MCP » peut dépasser 10 000 tokens par session et compromettre le préfixe de cache (voir [§8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation)).

#### Audit avec `/context`

La commande `/context` affiche l'entrée « MCP tools » dans la répartition par catégorie. Procédure d'audit :

1. Lancez `/mcp` pour voir la liste des serveurs actifs et les tools qu'ils exposent.
2. Lancez `/context` et lisez le poids de l'entrée MCP.
3. Identifiez les serveurs non utilisés dans ce projet.
4. Désactivez-les pour ce projet depuis le panneau `/mcp`, qui les laisse configurés mais cesse de les connecter.

La désactivation depuis `/mcp` est enregistrée par projet dans `~/.claude.json`, dans la liste `disabledMcpServers` ; il n'est pas nécessaire de modifier le fichier à la main, mais il est utile de savoir ce qu'il contient :

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Les serveurs ainsi désactivés restent visibles dans `/mcp` comme désactivés et se réactivent depuis le même panneau. Comme la liste est liée au chemin du projet, vous pouvez avoir des ensembles différents de serveurs actifs d'un projet à l'autre. À ne pas confondre avec `disabledMcpjsonServers` et `enabledMcpjsonServers`, clés des settings qui régissent, elles, l'approbation des serveurs déclarés dans le `.mcp.json` du projet (voir [section 11.3](#113-configurer-un-serveur-mcp-existant)).

**Règle pratique** : un serveur que vous n'utilisez pas dans ce projet ne doit pas être actif dans ce projet. Trois serveurs bien choisis pèsent moins et se mettent mieux en cache que dix serveurs « au cas où ».

#### Tool search : le chargement à la demande des schémas

Le mécanisme qui atténue le problème à la source est le tool search, actif par défaut : toutes les définitions des tools MCP sont différées, au démarrage seuls les noms des tools et les instructions des serveurs entrent dans le contexte, et Claude récupère le schéma complet d'un tool via l'outil `ToolSearch` seulement quand il en a vraiment besoin. C'est le même principe que le chargement *just-in-time* vu au [chapitre 8](08-contexte.md#8-la-gestion-du-contexte) : ne garder dans la fenêtre que les tokens à fort signal, en récupérant le reste à la demande. Le tool search exige un modèle qui prenne en charge les blocs `tool_reference` (à partir de la génération Claude 4.5) et se désactive de lui-même quand `ANTHROPIC_BASE_URL` pointe vers un hôte tiers, parce que la plupart des proxys ne transmettent pas ces blocs.

Le comportement se règle avec la variable d'environnement `ENABLE_TOOL_SEARCH` : `false` charge tous les tools au démarrage, `auto` revient à l'ancien mode à seuil (les tools ne sont différés que lorsque leurs définitions atteignent 10 % de la fenêtre de contexte) et `auto:N` fixe un seuil personnalisé, par exemple `auto:5`. Pour les rares serveurs dont vous voulez toujours tous les tools immédiatement disponibles, il y a le champ `alwaysLoad`, valable pour tout type de serveur :

```json
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

Un serveur avec `alwaysLoad: true` charge tous ses tools dans le contexte au démarrage, indépendamment de `ENABLE_TOOL_SEARCH`, et fait attendre le démarrage de la session jusqu'à ce que les tools soient disponibles (jusqu'au timeout de connexion de 5 secondes) ; l'auteur d'un serveur peut obtenir le même effet sur un seul tool avec `"anthropic/alwaysLoad": true` dans son `_meta`. À utiliser avec parcimonie, parce que chaque tool chargé à l'avance occupe du contexte. Pour les auteurs de serveurs, un conseil de plus : avec le tool search, les instructions du serveur deviennent le texte à partir duquel Claude décide quand en chercher les tools, et Claude Code tronque les instructions du serveur et les descriptions des tools chargés à l'avance à 4 096 caractères (16 384 pour les descriptions des tools chargés via le tool search ; jusqu'à la v2.1.295 la limite était de 2 048 caractères pour tous), il convient donc d'y mettre en tête les informations essentielles.

---

> ← [10. Skills : le mécanisme d'extension](10-skills.md) | [Sommaire](README.md) | [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) →
