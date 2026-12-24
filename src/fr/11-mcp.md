# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills : le mécanisme d'extension](10-skills.md) | [Sommaire](README.md) | [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) →

---

## 11. MCP : intégrer des services externes

Le **Model Context Protocol (MCP)** est le moyen par lequel Claude Code parle avec les systèmes externes : API, bases de données, services SaaS, fichiers hors du répertoire de travail. Les skills (chap. 10) étendent ce que Claude *sait faire*, MCP étend les systèmes auxquels il *peut se connecter*. La comparaison entre les mécanismes d'extension se trouve dans la carte en [14.1](14-plugins.md#141-les-mécanismes-dextension-de-claude-code-une-carte).

### 11.1 Ce qu'est MCP et pourquoi il existe

MCP est un protocole ouvert, publié par Anthropic en novembre 2024. Il définit comment une application d'IA (le **host**) se connecte à des données et à des outils externes : fichiers, bases de données, API, dépôts git, calendriers, tickets.

Avant, chaque client avait sa propre façon de se connecter à GitHub, Postgres ou Slack. Ceux qui développaient une intégration devaient la réécrire pour chacun, et ceux qui utilisaient plusieurs outils se retrouvaient avec des connecteurs incompatibles. Avec MCP, l'intégration s'écrit une fois et fonctionne partout où le protocole est pris en charge, un peu comme l'USB-C l'a fait pour les câbles.

Le projet maintient des SDK officiels pour C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift et TypeScript. Il publie aussi quelques serveurs de démonstration : Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time. Beaucoup des premiers serveurs ont fini dans le dépôt `servers-archived` et ne reçoivent plus de mises à jour (situation en décembre 2026). Parmi eux : GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry et Brave Search.

En décembre 2026, MCP est pris en charge, entre autres, par Claude Code, Grok Build (l'ex-Cursor), Devin Desktop (l'ex-Windsurf), Cline, Continue et GitHub Copilot. Les serveurs publiés se comptent par centaines. Pour en chercher un, partez de l'[Anthropic Directory](https://claude.ai/directory), qui rassemble des connecteurs distants vérifiés : vous les ajoutez à Claude Code avec `claude mcp add`.

Les révisions de la spécification sont identifiées par une date (format `YYYY-MM-DD`), qui ne change qu'en cas de modifications incompatibles avec l'existant. En décembre 2026, la révision courante est la **2026-07-28**. Le protocole devient *stateless* : le handshake `initialize` et les sessions disparaissent, et chaque requête porte la version et les capabilities du client. Roots, Sampling et Logging sont dépréciés, comme l'ancien transport HTTP+SSE. Claude Code choisit lui-même la révision à utiliser avec chaque serveur : au quotidien, vous n'avez pas à y penser.

Si vous voulez que Claude lise votre CRM ou interroge une base de données interne, il vous faut un serveur MCP. Vous en cherchez un tout prêt, ou vous l'écrivez.

### 11.2 L'architecture du protocole

MCP est un protocole client-serveur fondé sur **JSON-RPC 2.0**. Il a trois composants :

- **Host** : l'application d'IA, pour nous Claude Code. Il ne parle pas directement aux serveurs, il utilise un ou plusieurs clients.
- **Client** : une connexion 1:1 vers un seul serveur. Claude Code en crée un pour chaque serveur configuré : il démarre le processus, échange les messages et isole le serveur du reste du host.
- **Serveur** : le processus qui expose les fonctionnalités, écrit dans n'importe quel langage pour lequel il existe un SDK MCP.

**Transports.** La spécification 2026-07-28 en définit deux :

- **stdio** (entrée/sortie standard) : le client lance le serveur comme sous-processus et communique via stdin/stdout, avec des messages JSON-RPC séparés par un retour à la ligne. C'est le plus courant pour les serveurs locaux : simple, sans réseau à gérer.
- **Streamable HTTP** : chaque message est un POST vers un endpoint MCP unique. La réponse est un objet JSON ou un flux SSE lié à cette requête. Il est utilisé par les serveurs cloud ou partagés, qui exigent une authentification et ajoutent de la latence. Dans Claude Code, il s'enregistre avec `--transport http` ; dans les fichiers de configuration, le champ `type` accepte `http` ou l'alias `streamable-http`.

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
│  (Python loc)│ │  BDD       │ │  (Linear / Notion)   │
└──────────────┘ └────────────┘ └──────────────────────┘
```

L'ancien transport HTTP+SSE est déprécié, mais certains services n'exposent encore que celui-là. Claude Code le prend en charge (`--transport sse`) et, depuis la v2.1.265, il y passe de lui-même quand un serveur n'accepte pas HTTP.

Il y a enfin **WebSocket** (`"type": "ws"`), un transport propre à Claude Code qui garde ouverte une connexion bidirectionnelle avec un serveur distant. Il se configure uniquement en JSON et n'accepte que l'authentification par header, sans OAuth. Ici, nous nous concentrons sur les serveurs stdio locaux ; nous reparlerons des serveurs distants dans la section 11.6.

**Version et capabilities.** Avec la révision 2026-07-28, chaque requête porte dans le champ `_meta` la version du protocole et les capabilities du client. La méthode `server/discover` indique à l'avance ce que le serveur prend en charge. Le serveur n'envoie plus de requêtes au client : s'il lui manque une information, par exemple une confirmation de l'utilisateur, il renvoie un résultat `input_required`. Le client répète alors la requête avec les données manquantes.

Claude Code demande à chaque serveur HTTP et stdio s'il prend en charge cette révision. Si la réponse est non, il utilise le handshake précédent. Si un serveur se comporte mal, `MCP_PROTOCOL_NEGOTIATION=legacy` maintient tous les serveurs sur l'ancien handshake.

Les **trois primitives** d'un serveur MCP :

- **Tools** : des fonctions que Claude peut invoquer. Chacune a un nom (`wp_create_post`), une description que Claude lit et un schéma JSON des arguments. Claude envoie une requête `tools/call`, le serveur l'exécute et renvoie le résultat. C'est la primitive la plus utilisée.
- **Resources** : des données à lire, désignées par une URI (`wp://posts/123`, `file:///etc/hosts`). La lecture n'a pas d'effets de bord.
- **Prompts** : des modèles que le serveur fournit à l'utilisateur, en général sous forme de commande `/server-name:prompt-name`.

**Skills, tâches et événements.** Un serveur qui parle la révision 2026-07-28 peut fournir trois choses de plus :

- **Skills** : elles apparaissent dans le menu `/` sous la forme `server:skill`, par exemple `/docs:pdf`, et Claude peut les charger de lui-même. En mode Manual, il vous demande d'abord votre accord. Elles sont en disponibilité générale depuis la v2.1.353 et ne fonctionnent pas dans `claude -p`.
- **Tâches** : des travaux longs, comme un build ou un export, que le serveur exécute de son côté. Depuis la v2.1.319, l'appel passe tout de suite en arrière-plan : Claude continue à travailler et il est prévenu à la fin. Vous les suivez et les arrêtez depuis `/tasks` ; avec `CLAUDE_CODE_DISABLE_MCP_TASKS=1`, vous les désactivez.
- **Événements** : Claude s'abonne à un événement, par exemple la fin d'un build, et se met au travail quand il arrive. C'est une bêta (v2.1.349) pour les forfaits Pro, Max et Ultra, à activer avec `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

N'acceptez des skills et des événements que de serveurs auxquels vous faites confiance. Le serveur peut changer une skill à tout moment, et une skill peut faire exécuter du code. Un événement peut contenir un texte écrit par d'autres pour manipuler Claude ([section 9.6](09-securite.md#96-prompt-injection)), qui agit avec vos permissions même si vous n'êtes pas devant l'ordinateur. Les skills d'un serveur se bloquent avec la règle `deny` `Skill(mcp__docs__*)`.

Dans les forfaits Team et Enterprise, les skills des serveurs sont désactivées tant que l'organisation ne les active pas. Anthropic a annoncé qu'elles s'activeront d'elles-mêmes le 21 janvier 2027.

Pour notre exemple WordPress, nous n'utiliserons que les tools.

### 11.3 Configurer un serveur MCP existant

Chaque serveur est une entrée sous la clé `mcpServers` d'un fichier JSON. Claude Code le démarre ou le contacte au début de la session. Attention au fichier : les serveurs MCP **ne** se déclarent **pas** dans `settings.json`. Il y a trois scopes :

- **local** (par défaut) : le serveur n'est disponible que dans le projet où vous l'avez ajouté et reste privé. Il se trouve dans `~/.claude.json`, sous le chemin du projet. Utilisez-le pour les serveurs expérimentaux ou avec des identifiants personnels.
- **project** : le serveur se trouve dans le fichier `.mcp.json` à la racine du projet, à commiter pour que l'équipe ait les mêmes serveurs.
- **user** : le serveur est disponible dans tous vos projets. Il se trouve lui aussi dans `~/.claude.json`.

Avant d'utiliser un serveur de `.mcp.json`, Claude Code demande votre accord dans la session interactive. Pour remettre les choix à zéro, lancez `claude mcp reset-project-choices`. Pour refuser ou accepter un serveur de façon permanente, écrivez son nom dans `disabledMcpjsonServers` ou `enabledMcpjsonServers`, par exemple dans votre `.claude/settings.local.json`.

Si le même nom apparaît dans plusieurs scopes, c'est local qui l'emporte, puis project, puis user. L'entrée retenue est utilisée en entier, sans fusion des champs.

Un `.mcp.json` avec trois serveurs, un GitHub distant et deux locaux :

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

Les champs principaux :

- **`type`** : obligatoire pour les serveurs distants (`http`, `sse` ou `ws`). Une entrée sans `type` est lue comme stdio, donc `url` sans `type` est une erreur.
- **`command` + `args`** : exécutable et arguments des serveurs stdio. `npx -y` télécharge à la volée les serveurs distribués sur npm. Pour Python, on utilise en général `uvx` ou `python -m`.
- **`env`** : variables d'environnement passées au serveur.

Les interpolations `${VAR}` fonctionnent dans `command`, `args`, `env`, `url` et `headers`. Claude Code les lit dans l'environnement où vous l'avez lancé et accepte une valeur de repli avec `${VAR:-default}`. Si une variable manque, il charge le serveur en laissant le texte `${VAR}` et le signale dans `claude mcp list` et dans `/mcp`. Un token « erroné » n'est souvent qu'une variable non exportée.

**Pas de secrets dans le dépôt.** Un token en clair dans un `.mcp.json` commité est un incident de sécurité. Utilisez toujours `${VAR}`, gardez les secrets dans `.env`/`.envrc` et exportez-les avant de lancer Claude.

Dans les `url` et les `headers`, certaines variables d'identifiants sont lues comme vides, pour qu'un `.mcp.json` ne puisse pas les envoyer à un serveur tiers. Ce sont celles de Claude Code comme `ANTHROPIC_API_KEY`, celles des fournisseurs cloud et d'autres comme `NPM_TOKEN`. C'est pourquoi l'exemple utilise un nom à part, `GITHUB_MCP_PAT`.

**Commandes slash et CLI dédiées.** Au lieu d'écrire le JSON à la main, utilisez `claude mcp add`, qui met la bonne entrée dans le bon fichier. La forme est `claude mcp add [options] <name> <url>` pour les serveurs distants et `claude mcp add [options] <name> -- <commande> [args...]` pour les serveurs stdio. Les options de Claude (`--transport`, `--scope`, `--env`, `--header`) vont toutes avant le double tiret `--`. Ce qui suit arrive intact au serveur, y compris des options comme `-y`.

```bash
# Serveur distant (scope local, celui par défaut)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# Serveur stdio partagé avec l'équipe (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=CLE --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Entrée JSON toute prête
claude mcp add-json <name> '<json>'

# La même chose, avec le JSON lu depuis un fichier
cat server.json | claude mcp add-json <name> -

# Connecteur sur votre compte claude.ai (forfaits payants)
claude mcp add --web notion https://mcp.notion.com/mcp

claude mcp list            # liste et état de santé
claude mcp get <name>      # détail d'un serveur
claude mcp remove <name>   # suppression
claude mcp login <name>    # flux OAuth depuis le terminal
claude mcp logout <name>   # efface les identifiants

# En session interactive
/mcp                       # état, outils, login, désactivation
```

Quatre avertissements :

- `--env` accepte plusieurs paires `CLE=valeur`. Si le nom du serveur suit directement cette option, la CLI le lit comme une paire de plus et refuse la commande. C'est pour cela que, dans l'exemple, `--transport stdio` se trouve au milieu.
- La ligne `Added ...` confirme seulement l'écriture de la configuration. Pour savoir si le serveur se connecte, lancez `claude mcp get <name>`.
- Si l'entrée JSON contient un token, utilisez la forme avec `-` (depuis la v2.1.327) : le secret ne reste pas dans l'historique du shell.
- `--transport` n'accepte pas `ws` : les serveurs WebSocket s'ajoutent avec `claude mcp add-json` ou dans `.mcp.json`.

**Débogage.** Si un serveur ne démarre pas, `claude mcp list` l'affiche comme `✘ Failed to connect` avec le détail de l'erreur. `claude mcp get <name>` donne le même détail sur une ligne `Issue:` et `/mcp` en montre l'état. Pour les problèmes plus subtils, démarrez Claude Code avec `--debug-file <chemin>` et lisez le journal, ou lancez à la main la commande du serveur.

### 11.4 Des serveurs MCP utiles : une sélection

En décembre 2026, beaucoup de fournisseurs publient des **serveurs distants officiels** : vous les ajoutez avec une URL et vous vous authentifiez via OAuth, sans rien installer. Ils ont pris la place des anciens serveurs de référence `@modelcontextprotocol/*`, archivés pour la plupart. Voici ceux par lesquels commencer :

- **GitHub MCP Server** (`github/github-mcp-server`) : dépôts, issues, PR et actions. Il est officiel, et c'est le premier à configurer si vous développez sur GitHub. Utilisez le serveur distant `https://api.githubcopilot.com/mcp/`, qui s'authentifie avec un Personal Access Token dans le header, comme dans l'exemple de la [section 11.3](#113-configurer-un-serveur-mcp-existant). L'ancien paquet `@modelcontextprotocol/server-github` est archivé.
- **`@modelcontextprotocol/server-filesystem`** : accès contrôlé à des répertoires hors du projet, par exemple la documentation dans `~/Documents/specs`. Les chemins autorisés se passent en arguments.
- **DBHub** (`@bytebase/dbhub`) : relie Claude à une base de données relationnelle (PostgreSQL et autres) avec la chaîne de connexion passée dans `--dsn`. Il peut donc aussi écrire : pour explorer une base de staging sans risque, utilisez un utilisateur en lecture seule.
- **Playwright MCP** (`@playwright/mcp`) : automatisation du navigateur, avec navigation, captures d'écran et interaction avec les pages. Il va de pair avec la skill `webapp-testing` (chap. 10).
- **Slack** (distant, `https://mcp.slack.com/mcp`) : lit les canaux et envoie des messages, utile pour les notifications en fin de tâche ou les rapports automatiques.
- **Sentry** (distant, `https://mcp.sentry.dev/mcp`) : récupère la stack trace d'une exception récente et la passe à Claude pour corriger le bug (section 15.2, La chasse aux bugs avec le TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`) : système de tickets et base de connaissances, distants et officiels. Claude lit le contexte d'une tâche dans Linear et produit la PR correspondante.

La règle de choix est la suivante. Pour un problème local, les outils natifs ou une skill suffisent. Pour un service externe, cherchez d'abord un MCP existant, de préférence publié par le fournisseur. N'en écrivez un vous-même que si vous ne le trouvez pas.

### 11.5 Créer un serveur MCP de zéro : publier sur WordPress

Nous voulons que Claude Code puisse **publier des contenus sur un site WordPress** sans ouvrir wp-admin. Vous discutez d'un article avec Claude et vous voulez conclure par *« publie cet article comme brouillon dans la catégorie "Tutorial" »*. Sans MCP, Claude peut tout au plus vous lister les étapes à suivre dans l'admin ; avec MCP, il s'en charge. Le serveur tourne sur votre ordinateur et utilise l'API REST que WordPress possède déjà : sur le site, il n'y a aucun plugin de plus à mettre à jour.

#### Prérequis

1. Un site WordPress avec l'API REST active, version 5.6 ou ultérieure (la première avec les Application Passwords dans le cœur).
2. Un **Application Password** généré depuis le profil utilisateur WordPress (utilisateur → modifier le profil → « Application Passwords »). Il fait 24 caractères, il est distinct du mot de passe principal et il reste valide tant que vous ne le révoquez pas.
3. **Python 3.11+** et le SDK officiel dans la série 1.x : `pip install "mcp>=1.0,<2" httpx python-dotenv`.

#### Structure du projet

Le code complet se trouve dans le dépôt du guide, dans `src/examples/wordpress-publisher-mcp/` :

```
src/examples/wordpress-publisher-mcp/
├── server.py        ← serveur MCP avec les trois outils
├── pyproject.toml   ← dépendances (mcp, httpx, python-dotenv)
├── .env.example     ← modèle d'identifiants (à copier en .env)
└── README.md        ← instructions d'installation et de configuration
```

`.env` (à ne jamais commiter ; partez de `.env.example`) :

```
WP_BASE_URL=https://miosito.example.com
WP_USERNAME=maurizio
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
```

#### Le code du serveur (`server.py`)

Le serveur prépare l'authentification et déclare les outils avec le décorateur de FastMCP. En voici la structure avec l'outil principal :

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

Les deux autres outils suivent le même schéma :

- **`wp_publish_post(post_id)`** : fait passer un brouillon à l'état `"publish"` via `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`** : récupère les catégories du site via `GET /wp-json/wp/v2/categories`.

> Code complet, `.env.example`, `pyproject.toml` et `README` dans [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) dans le dépôt du guide.

#### Enregistrement dans Claude Code

Laissez Claude Code écrire l'entrée. Avec le scope par défaut (local), il l'enregistre dans `~/.claude.json` pour le seul projet courant :

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /chemin/absolu/vers/server.py
```

Pour l'avoir dans tous vos projets, ajoutez `--scope user`. Vous pouvez aussi le déclarer dans le fichier `.mcp.json` à la racine du projet. Rappelez-vous toutefois que ce fichier se commite, et qu'un chemin absolu n'est valable que sur votre machine :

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

Lancez Claude Code et exécutez `/mcp` : le serveur `wordpress-publisher` doit apparaître comme connecté, avec trois outils. Puis une conversation typique :

> **Vous** : je viens de finir d'écrire un article sur le Plan Mode, tu le trouves dans `articolo-plan-mode.md`. Publie-le comme brouillon dans la catégorie « Tutorial ».
>
> **Claude** : Je lis d'abord le fichier pour en extraire le titre et le contenu.
> *[Read articolo-plan-mode.md]*
> J'ai lu l'article : 1840 mots, titre *« Plan Mode : réfléchir avant d'écrire »*. Je récupère les ID des catégories pour trouver « Tutorial ».
> *[wp_list_categories]*
> La catégorie « Tutorial » a l'ID **7**. Je passe à la création du brouillon.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Brouillon créé. ID **142**, lien [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). Voulez-vous que je le publie maintenant ou reste-t-il en brouillon pour relecture ?
>
> **Vous** : Laisse-le en brouillon, je dois revoir les images.

#### Ce qui se passe en coulisses

Claude Code a :

1. Lu `articolo-plan-mode.md` avec son outil natif Read.
2. Appelé `wp_list_categories` (un outil MCP) pour avoir les ID des catégories.
3. Trouvé « Tutorial », avec l'ID 7.
4. Appelé `wp_create_post` avec le titre, le contenu et les catégories.
5. Rapporté le résultat avec le lien de prévisualisation.

Client et serveur se parlent via JSON-RPC sur votre machine. Sur le réseau ne circulent que les requêtes HTTPS vers WordPress, comme si vous les aviez faites depuis un client REST.

Une remarque sur les versions du SDK Python. L'exemple utilise la série 1.x (`FastMCP` depuis `mcp.server.fastmcp`). Avec `mcp` 2.x, l'import échoue, parce que `FastMCP` est devenu `MCPServer` dans `mcp.server.mcpserver` (vérifié avec la 2.4, la version courante en décembre 2026). C'est pourquoi le `pyproject.toml` fixe `mcp>=1.0,<2`. La série 1.x reste publiée et Claude Code utilise avec elle le handshake précédent. Le passage à la 2.x, qui prend en charge la révision 2026-07-28, est décrit dans le guide officiel du SDK.

#### Extensions naturelles

À partir de là, vous pouvez ajouter :

- `wp_upload_media` pour envoyer des images dans la médiathèque ;
- `wp_list_drafts` pour récupérer les brouillons existants ;
- `wp_schedule_post` pour programmer la publication (`status: "future"` avec `date`) ;
- les catégories et les articles comme **resources** (URI `wp://categories`, `wp://posts/{id}`), pour que Claude voie le catalogue sans invoquer un outil à chaque fois.

Si vous développez des plugins WordPress, tout ce que votre plugin expose via l'API REST peut devenir un outil.

### 11.6 Considérations de sécurité et d'exploitation

**Aucune sandbox automatique.** Un serveur MCP s'exécute en tant que *vous* : il a accès à vos fichiers, au réseau et aux tokens que vous lui passez via l'env. Par conséquent :

- **Contrôlez le code** des serveurs tiers avant de les installer. Un serveur malveillant peut lire votre `~/.ssh` ou voler des secrets dans l'env. Même un serveur honnête qui récupère des pages web, des tickets ou des e-mails vous expose à la prompt injection (voir [section 9.6](09-securite.md#96-prompt-injection)).
- **Gardez vos propres serveurs dans des dépôts que vous contrôlez**, pas comme dépendances npx anonymes.
- **N'approuvez pas à l'aveugle les serveurs d'un `.mcp.json`** : dans un dépôt cloné, c'est le fichier lui-même qui les propose. Dans `claude -p`, dans les sessions Agent SDK et dans les sessions cloud, la demande ne peut pas apparaître et les serveurs de projet se chargent sans rien demander. Pour en exclure un, utilisez `disabledMcpjsonServers` ; pour n'utiliser que ceux que vous indiquez, `--strict-mcp-config` avec `--mcp-config`.
- **Utilisez des Application Passwords et des clés API au scope minimal**, jamais le mot de passe principal : vous les révoquez en un clic.

**Permission deny pour les outils sensibles.** Les outils MCP passent par le système de permissions (chap. 9). Si un serveur peut supprimer des articles ou modifier une base de données, interdisez les outils destructeurs dans `permissions.deny` :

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

Le pattern `mcp__<server>__<tool>` désigne un seul outil. Un astérisque dans le nom de l'outil couvre un groupe ou le serveur entier : `mcp__github__get_*` pour les outils de lecture, `mcp__wordpress-publisher__*` pour tous. Dans les règles `allow`, le nom du serveur doit être écrit en entier, sans astérisque. Les règles `deny` et `ask` acceptent aussi `mcp__*`, qui couvre tous les outils MCP.

Depuis la v2.1.352, une règle `deny` ou `ask` peut aussi examiner un paramètre, par exemple `mcp__github__create_pull_request(repo:acme*)`. Avec `claude doctor`, vérifiez que votre version ne l'a pas écartée.

Une règle `deny` bloque l'outil sans rien demander. Une règle `ask` demande confirmation à chaque invocation. L'ordre d'évaluation est deny, ask, allow : mettez dans `permissions.ask` ce que vous voulez utiliser sous contrôle, dans `permissions.deny` ce que vous voulez interdire.

**Journalisation et audit.** Pour savoir ce que fait votre MCP en production, utilisez un hook PostToolUse (chap. 13) qui enregistre chaque appel en JSON Lines. Partez de l'exemple B de la [section 13.6](13-hooks.md#136-exemples-pratiques) et adaptez-le aux outils MCP. Vous garderez une trace de l'outil appelé, du moment et des arguments.

**MCP distants.** Avec les serveurs via Streamable HTTP, la latence et l'authentification entrent en jeu. Claude Code prend en charge OAuth 2.0. Quand un serveur répond `401` ou `403`, il le signale dans `/mcp`, d'où vous terminez le login dans le navigateur. Depuis le terminal, il y a `claude mcp login <name>`, avec `--no-browser` dans une session SSH. Si le serveur demande le login pendant un appel, la demande d'accès apparaît tout de suite. Les tokens se renouvellent d'eux-mêmes et se révoquent avec « Clear authentication » dans `/mcp` ou avec `claude mcp logout <name>`.

Vous pouvez aussi passer un token statique avec `--header`. Dans ce cas, un `401` apparaît comme une connexion échouée, sans repli sur OAuth. Pour une intégration d'équipe stable, mieux vaut un serveur distant. Pour les essais et l'usage personnel, stdio en local est plus simple et plus sûr.

**Contrôle centralisé.** Les organisations peuvent décider quels serveurs MCP sont utilisés (*managed MCP*) :

- le fichier `managed-mcp.json` impose un ensemble fixe de serveurs ;
- la clé `managedMcpServers` des managed settings ajoute des serveurs distants à ceux des utilisateurs ;
- les clés `allowedMcpServers` et `deniedMcpServers` limitent les serveurs que l'on peut ajouter.

Si vous écrivez un serveur, vous pouvez marquer un outil avec `_meta["anthropic/requiresUserInteraction"]: true`. Claude Code en demandera l'approbation à chaque appel, même en mode `auto` ou `bypassPermissions` et même avec des règles `allow`.

**Quand un MCP N'EST PAS nécessaire.** Pour lire un fichier ou exécuter un script, il y a déjà Read, Write et Bash. Dans le doute, essayez d'abord une skill (chap. 10) ou une commande slash. MCP sert quand Claude doit parler avec un système externe via une API.

### 11.7 Gérer le coût des serveurs MCP sur le contexte

Chaque serveur MCP actif ajoute au contexte les définitions de ses outils : nom, description, schéma des arguments. Par défaut, Claude Code réduit ce poids avec le **tool search**, qui ne charge au démarrage que les noms des outils et les instructions des serveurs. Le poids complet revient quand le tool search est désactivé (`ENABLE_TOOL_SEARCH=false`) ou derrière une passerelle qui le refuse. C'est aussi le cas pour les serveurs marqués `alwaysLoad`.

Dans ces cas, un serveur pèse de quelques centaines de tokens à des milliers. Avec une dizaine de serveurs actifs, on peut dépasser 10 000 tokens par session et compromettre le préfixe de cache (voir [section 8.10](08-contexte.md#810-le-cache-de-prompt-et-lobservabilité-de-la-consommation)).

#### Audit avec `/context`

La commande `/context` affiche l'entrée « MCP tools » dans la répartition par catégorie. Procédez ainsi :

1. Lancez `/mcp` pour voir les serveurs actifs et les outils qu'ils exposent.
2. Lancez `/context` et lisez le poids de l'entrée MCP.
3. Repérez les serveurs que vous n'utilisez pas dans ce projet.
4. Désactivez-les depuis le panneau `/mcp` : ils restent configurés, mais Claude Code cesse de les connecter.

La désactivation vaut pour le projet courant et finit dans `~/.claude.json`, dans la liste `disabledMcpServers`. Inutile de modifier le fichier à la main, mais voici ce qu'il contient :

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Les serveurs désactivés restent visibles dans `/mcp` et se réactivent depuis ce même panneau. La liste est différente de `disabledMcpjsonServers` et `enabledMcpjsonServers`, qui règlent l'approbation des serveurs de `.mcp.json` (voir [section 11.3](#113-configurer-un-serveur-mcp-existant)).

**Règle pratique** : un serveur que vous n'utilisez pas dans ce projet ne doit pas être actif dans ce projet.

#### Tool search : le chargement à la demande des schémas

Avec le tool search, Claude récupère le schéma complet d'un outil avec l'outil `ToolSearch`, seulement quand il en a besoin. C'est le même principe *just-in-time* que celui du [chapitre 8](08-contexte.md#8-la-gestion-du-contexte). Il fonctionne avec tous les modèles en usage aujourd'hui. Depuis la v2.1.304, il est actif même quand `ANTHROPIC_BASE_URL` pointe vers une passerelle : si la passerelle refuse la requête, Claude Code la répète sans tool search et charge toutes les définitions.

Vous le réglez avec la variable d'environnement `ENABLE_TOOL_SEARCH` :

- `false` charge tous les outils au démarrage ;
- `auto` ne les diffère que lorsque les définitions atteignent 10 % de la fenêtre de contexte ;
- `auto:N` fixe un seuil différent, par exemple `auto:5`.

Si vous voulez que tous les outils d'un serveur soient toujours disponibles, utilisez le champ `alwaysLoad`, valable pour tout type de serveur :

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

Avec `alwaysLoad: true`, les outils entrent dans le contexte au démarrage, quelle que soit la valeur de `ENABLE_TOOL_SEARCH`, et dans les sessions non interactives le démarrage les attend jusqu'à 5 secondes. Réservez-le à quelques serveurs, parce que chaque outil chargé à l'avance occupe du contexte.

Si vous écrivez un serveur, vous pouvez obtenir le même effet sur un seul outil avec `"anthropic/alwaysLoad": true` dans son `_meta`. Soignez aussi les instructions du serveur : avec le tool search, Claude s'en sert pour décider quand en chercher les outils. Mettez en tête les informations essentielles, parce que Claude Code tronque le texte :

- à 4 096 caractères pour les instructions du serveur et les descriptions des outils chargés à l'avance ;
- à 16 384 caractères pour les descriptions des outils chargés via le tool search.

---

> ← [10. Skills : le mécanisme d'extension](10-skills.md) | [Sommaire](README.md) | [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) →
