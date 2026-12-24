# Guía práctica de Claude Code CLI

> **Versión 6.3.0 — diciembre de 2026** — verificada con Claude Code v2.1.355
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills: el mecanismo de extensión](10-skills.md) | [Índice](README.md) | [12. Subagents: orquestar trabajo especializado](12-subagents.md) →

---

## 11. MCP: integrar servicios externos

El **Model Context Protocol (MCP)** es la forma en que Claude Code habla con los sistemas externos: API, bases de datos, servicios SaaS, archivos fuera del directorio de trabajo. Las skills (cap. 10) amplían lo que Claude *sabe hacer*; MCP amplía los sistemas a los que *puede conectarse*. La comparación entre los mecanismos de extensión está en el mapa de la [sección 14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa).

### 11.1 Qué es MCP y por qué existe

MCP es un protocolo abierto, publicado por Anthropic en noviembre de 2024. Establece cómo se conecta una aplicación de IA (el **host**) a datos y herramientas externas: archivos, bases de datos, API, repositorios git, calendarios, tickets.

Antes cada cliente tenía su propia forma de conectarse a GitHub, Postgres o Slack. Quien desarrollaba una integración tenía que reescribirla para cada uno, y quien usaba varias herramientas se encontraba con conectores incompatibles. Con MCP la integración se escribe una vez y funciona allí donde se admita el protocolo, un poco como ha pasado con los cables y el USB-C.

El proyecto mantiene SDK oficiales para C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift y TypeScript. También publica unos pocos servidores de demostración: Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time. Muchos de los primeros servidores han acabado en el repositorio `servers-archived` y ya no reciben actualizaciones (situación a diciembre de 2026). Entre ellos están GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry y Brave Search.

A diciembre de 2026 admiten MCP, entre otros, Claude Code, Grok Build (antes Cursor), Devin Desktop (antes Windsurf), Cline, Continue y GitHub Copilot. Hay cientos de servidores publicados. Para buscar uno, empieza por el [Anthropic Directory](https://claude.ai/directory), que reúne conectores remotos revisados: los añades a Claude Code con `claude mcp add`.

Las revisiones de la especificación se identifican con una fecha (formato `YYYY-MM-DD`), que cambia solo con modificaciones incompatibles con las versiones anteriores. A diciembre de 2026 la revisión vigente es la **2026-07-28**. El protocolo pasa a ser *stateless*: desaparecen el handshake `initialize` y las sesiones, y cada petición lleva consigo la versión y las capabilities del cliente. Roots, Sampling y Logging quedan obsoletos, igual que el antiguo transporte HTTP+SSE. Claude Code elige por su cuenta la revisión que usa con cada servidor, así que en el día a día no tienes que pensar en ello.

Si quieres que Claude lea tu CRM o consulte una base de datos interna, necesitas un servidor MCP. O lo buscas ya hecho o lo escribes.

### 11.2 Arquitectura del protocolo

MCP es un protocolo cliente-servidor basado en **JSON-RPC 2.0**. Los componentes son tres:

- **Host**: la aplicación de IA, para nosotros Claude Code. No habla directamente con los servidores, usa uno o varios clientes.
- **Cliente**: una conexión 1:1 con un único servidor. Claude Code crea uno por cada servidor configurado: arranca el proceso, intercambia los mensajes y aísla el servidor del resto del host.
- **Servidor**: el proceso que expone las funciones, escrito en cualquier lenguaje para el que exista un SDK de MCP.

**Transportes.** La especificación 2026-07-28 define dos:

- **stdio** (entrada/salida estándar): el cliente lanza el servidor como subproceso y se comunica por stdin/stdout, con mensajes JSON-RPC separados por un salto de línea. Es el más común para los servidores locales: sencillo y sin red que gestionar.
- **Streamable HTTP**: cada mensaje es un POST a un único endpoint MCP. La respuesta es un objeto JSON o un stream SSE ligado a esa petición. Lo usan los servidores en la nube o compartidos, que exigen autenticación y añaden latencia. En Claude Code se registra con `--transport http`; en los archivos de configuración el campo `type` acepta `http` o el alias `streamable-http`.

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
│ Servidor WP  │ │  Servidor  │ │  Servidor remoto     │
│ (Python loc) │ │  de la BD  │ │  (Linear / Notion)   │
└──────────────┘ └────────────┘ └──────────────────────┘
```

El antiguo transporte HTTP+SSE está obsoleto, pero algunos servicios todavía exponen solo ese. Claude Code lo admite (`--transport sse`) y desde la v2.1.265 recurre a él por su cuenta cuando un servidor no acepta HTTP.

Por último está **WebSocket** (`"type": "ws"`), un transporte propio de Claude Code que mantiene abierta una conexión bidireccional con un servidor remoto. Se configura solo por JSON y solo acepta autenticación mediante cabeceras, sin OAuth. Aquí nos centramos en los servidores stdio locales; de los remotos volvemos a hablar en la sección 11.6.

**Versión y capabilities.** Con la revisión 2026-07-28 cada petición lleva en el campo `_meta` la versión del protocolo y las capabilities del cliente. El método `server/discover` indica de antemano qué admite el servidor. El servidor ya no inicia peticiones hacia el cliente: si le falta un dato, por ejemplo una confirmación del usuario, devuelve un resultado `input_required`. El cliente repite entonces la petición con los datos que faltaban.

Claude Code pregunta a cada servidor HTTP y stdio si admite esta revisión. Si la respuesta es no, usa el handshake anterior. Si algún servidor da problemas, `MCP_PROTOCOL_NEGOTIATION=legacy` deja a todos en el handshake antiguo.

Las **tres primitivas** de un servidor MCP:

- **Tools**: funciones que Claude puede invocar. Cada una tiene un nombre (`wp_create_post`), una descripción que Claude lee y un esquema JSON de los argumentos. Claude envía una petición `tools/call`, el servidor la ejecuta y devuelve el resultado. Es la primitiva más usada.
- **Resources**: datos de lectura, identificados por un URI (`wp://posts/123`, `file:///etc/hosts`). Leerlos no tiene efectos secundarios.
- **Prompts**: plantillas que el servidor ofrece al usuario, normalmente como comando `/server-name:prompt-name`.

**Skills, tareas y eventos.** Un servidor que habla la revisión 2026-07-28 puede ofrecer tres cosas más:

- **Skills**: aparecen en el menú `/` como `server:skill`, por ejemplo `/docs:pdf`, y Claude puede cargarlas por su cuenta. En modo Manual te pide antes la aprobación. Están en disponibilidad general desde la v2.1.353 y no funcionan en `claude -p`.
- **Tareas**: trabajos largos, como una build o una exportación, que el servidor ejecuta por su lado. Desde la v2.1.319 la llamada pasa enseguida a segundo plano: Claude sigue trabajando y recibe un aviso al final. Las sigues y las detienes desde `/tasks`; con `CLAUDE_CODE_DISABLE_MCP_TASKS=1` las desactivas.
- **Eventos**: Claude se suscribe a un evento, por ejemplo una build terminada, y se pone a trabajar cuando llega. Es una beta (v2.1.349) para los planes Pro, Max y Ultra, que se activa con `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

Acepta skills y eventos solo de servidores en los que confíes. El servidor puede cambiar una skill en cualquier momento, y una skill puede hacer que se ejecute código. Un evento puede contener texto escrito por otros para manipular a Claude ([sección 9.6](09-seguridad.md#96-prompt-injection)), que actúa con tus permisos aunque no estés delante del equipo. Las skills de un servidor se bloquean con la regla `deny` `Skill(mcp__docs__*)`.

En los planes Team y Enterprise las skills de los servidores están desactivadas hasta que la organización las activa. Anthropic ha anunciado que se activarán solas el 21 de enero de 2027.

Para nuestro ejemplo de WordPress usaremos solo los tools.

### 11.3 Configurar un servidor MCP existente

Cada servidor es una entrada bajo la clave `mcpServers` de un archivo JSON. Claude Code lo arranca o se conecta a él al inicio de la sesión. Cuidado con el archivo: los servidores MCP **no** se declaran en `settings.json`. Los scopes son tres:

- **local** (por defecto): el servidor solo vale en el proyecto en el que lo has añadido y es privado. Está en `~/.claude.json`, bajo la ruta del proyecto. Úsalo para servidores experimentales o con credenciales personales.
- **project**: el servidor está en el archivo `.mcp.json` en la raíz del proyecto, que se sube al repositorio para que todos los compañeros tengan los mismos servidores.
- **user**: el servidor vale en todos tus proyectos. También está en `~/.claude.json`.

Antes de usar un servidor de `.mcp.json`, Claude Code pide la aprobación en la sesión interactiva. Para borrar las decisiones tomadas, lanza `claude mcp reset-project-choices`. Para rechazar o aceptar un servidor de forma permanente, escribe su nombre en `disabledMcpjsonServers` o `enabledMcpjsonServers`, por ejemplo en tu `.claude/settings.local.json`.

Si el mismo nombre aparece en varios scopes gana local, luego project y luego user. La entrada elegida se usa entera, sin fusionar los campos.

Un `.mcp.json` con tres servidores, un GitHub remoto y dos locales:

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

Los campos principales:

- **`type`**: obligatorio para los servidores remotos (`http`, `sse` o `ws`). Una entrada sin `type` se lee como stdio, así que `url` sin `type` es un error.
- **`command` + `args`**: ejecutable y argumentos de los servidores stdio. `npx -y` descarga al vuelo los servidores distribuidos en npm. Para Python se usa normalmente `uvx` o `python -m`.
- **`env`**: variables de entorno que se pasan al servidor.

Las interpolaciones `${VAR}` funcionan en `command`, `args`, `env`, `url` y `headers`. Claude Code las lee del entorno en el que lo has lanzado y acepta un valor de reserva con `${VAR:-default}`. Si falta una variable, carga el servidor dejando el texto `${VAR}` y lo señala en `claude mcp list` y en `/mcp`. Un token «incorrecto» a menudo es solo una variable sin exportar.

**Nada de secretos en el repositorio.** Un token en claro en un `.mcp.json` subido al repositorio es un incidente de seguridad. Usa siempre `${VAR}`, guarda los secretos en `.env`/`.envrc` y expórtalos antes de lanzar Claude.

En los campos `url` y `headers` algunas variables de credenciales se leen como vacías, para que un `.mcp.json` no pueda enviarlas a un servidor de terceros. Son las de Claude Code, como `ANTHROPIC_API_KEY`, las de los proveedores cloud y otras como `NPM_TOKEN`. Por eso el ejemplo usa un nombre distinto, `GITHUB_MCP_PAT`.

**Slash command y CLI dedicados.** En lugar de escribir el JSON a mano, usa `claude mcp add`, que pone la entrada correcta en el archivo correcto. La forma es `claude mcp add [opciones] <name> <url>` para los servidores remotos y `claude mcp add [opciones] <name> -- <comando> [args...]` para los stdio. Las opciones de Claude (`--transport`, `--scope`, `--env`, `--header`) van todas antes del doble guion `--`. Lo que sigue llega al servidor intacto, incluidos flags como `-y`.

```bash
# Servidor remoto (scope local, el valor por defecto)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# Servidor stdio compartido con el equipo (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=CLAVE --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Entrada JSON ya preparada
claude mcp add-json <name> '<json>'

# Lo mismo, con el JSON leído de un archivo
cat server.json | claude mcp add-json <name> -

# Conector en tu cuenta de claude.ai (planes de pago)
claude mcp add --web notion https://mcp.notion.com/mcp

claude mcp list            # lista y estado de salud
claude mcp get <name>      # detalle de un servidor
claude mcp remove <name>   # eliminación
claude mcp login <name>    # flujo OAuth desde el terminal
claude mcp logout <name>   # borra las credenciales

# En sesión interactiva
/mcp                       # estado, herramientas, login, desactivación
```

Cuatro advertencias:

- `--env` acepta varios pares `CLAVE=valor`. Si el nombre del servidor va justo detrás, la CLI lo lee como otro par y rechaza el comando. Por eso en el ejemplo `--transport stdio` está en medio.
- La línea `Added ...` solo confirma que se ha escrito la configuración. Para saber si el servidor se conecta, lanza `claude mcp get <name>`.
- Si la entrada JSON contiene un token, usa la forma con `-` (desde la v2.1.327): el secreto no se queda en el historial de la shell.
- `--transport` no acepta `ws`: los servidores WebSocket se añaden con `claude mcp add-json` o en `.mcp.json`.

**Depuración.** Si un servidor no arranca, `claude mcp list` lo muestra como `✘ Failed to connect` con el detalle del error. `claude mcp get <name>` da el mismo detalle en una línea `Issue:` y `/mcp` muestra su estado. Para los problemas más sutiles, arranca Claude Code con `--debug-file <ruta>` y lee el log, o lanza a mano el comando del servidor.

### 11.4 Servidores MCP útiles: una selección comentada

A diciembre de 2026 muchos proveedores publican **servidores remotos oficiales**: los añades con una URL y te autenticas por OAuth, sin instalar nada. Han ocupado el lugar de los antiguos servidores de referencia `@modelcontextprotocol/*`, archivados en su mayor parte. Empieza por estos:

- **GitHub MCP Server** (`github/github-mcp-server`): repositorios, issues, PR y actions. Es oficial, y es el primero que conviene configurar si desarrollas en GitHub. Usa el servidor remoto `https://api.githubcopilot.com/mcp/`, que se autentica con un Personal Access Token en la cabecera, como en el ejemplo de la [sección 11.3](#113-configurar-un-servidor-mcp-existente). El antiguo paquete `@modelcontextprotocol/server-github` está archivado.
- **`@modelcontextprotocol/server-filesystem`**: acceso controlado a directorios fuera del proyecto, por ejemplo la documentación en `~/Documents/specs`. Las rutas autorizadas se pasan como argumentos.
- **DBHub** (`@bytebase/dbhub`): conecta a Claude con una base de datos relacional (PostgreSQL y otras) mediante la cadena de conexión pasada en `--dsn`. Así también puede escribir: para explorar un staging sin riesgos, usa un usuario de solo lectura.
- **Playwright MCP** (`@playwright/mcp`): automatización del navegador, con navegación, capturas de pantalla e interacción con las páginas. Combina bien con la skill `webapp-testing` (cap. 10).
- **Slack** (remoto, `https://mcp.slack.com/mcp`): lee los canales y envía mensajes, útil para avisos al terminar una tarea o informes automáticos.
- **Sentry** (remoto, `https://mcp.sentry.dev/mcp`): recupera el stack trace de una excepción reciente y se lo pasa a Claude para que corrija el bug (sección 15.2, Caza de bugs con TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`): sistema de tickets y base de conocimiento, remotos y oficiales. Claude lee el contexto de una tarea en Linear y produce la PR asociada.

La regla para elegir es esta. Para un problema local bastan las herramientas nativas o una skill. Para un servicio externo busca primero un MCP existente, mejor si lo publica el proveedor. Escribe uno propio solo si no lo encuentras.

### 11.5 Crear un servidor MCP desde cero: publicar en WordPress

Queremos que Claude Code pueda **publicar contenidos en un sitio WordPress** sin abrir wp-admin. Estás hablando de un artículo con Claude y quieres terminar con *«publica este artículo como borrador en la categoría "Tutorial"»*. Sin MCP, Claude como mucho puede enumerarte los pasos que hay que dar en el admin; con MCP lo hace él. El servidor se ejecuta en tu equipo y usa la REST API que WordPress ya tiene: en el sitio no hay ningún plugin más que actualizar.

#### Requisitos previos

1. Un sitio WordPress con la REST API activa, versión 5.6 o posterior (la primera con las Application Passwords en el core).
2. Una **Application Password** generada desde el perfil de usuario de WordPress (usuario → editar perfil → «Application Passwords»). Tiene 24 caracteres, es distinta de la contraseña principal y sigue siendo válida hasta que la revoques.
3. **Python 3.11+** y el SDK oficial en la serie 1.x: `pip install "mcp>=1.0,<2" httpx python-dotenv`.

#### Estructura del proyecto

El código completo vive en el repositorio de la guía, en `src/examples/wordpress-publisher-mcp/`:

```
src/examples/wordpress-publisher-mcp/
├── server.py        ← servidor MCP con las tres herramientas
├── pyproject.toml   ← dependencias (mcp, httpx, python-dotenv)
├── .env.example     ← plantilla de credenciales (copiar en .env)
└── README.md        ← instrucciones de instalación y configuración
```

`.env` (nunca subirlo al repositorio; usar `.env.example` como base):

```
WP_BASE_URL=https://miosito.example.com
WP_USERNAME=maurizio
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
```

#### Código del servidor (`server.py`)

El servidor prepara la autenticación y declara las herramientas con el decorador de FastMCP. Esta es la estructura con la herramienta principal:

```python
import os, base64, httpx
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv

load_dotenv()
# Auth Basic con WP Application Password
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
    Crea un nuevo artículo en WordPress.
    Args: title, content (HTML), status ("draft"/"publish"), categories (lista de ID)
    Returns: dict con id, status, link, modified del post creado.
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

Las otras dos herramientas siguen el mismo esquema:

- **`wp_publish_post(post_id)`**: pasa un borrador al estado `"publish"` vía `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`**: recupera las categorías del sitio vía `GET /wp-json/wp/v2/categories`.

> Código completo, `.env.example`, `pyproject.toml` y `README` en [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) en el repositorio de la guía.

#### Registro en Claude Code

Deja que Claude Code escriba la entrada. Con el scope por defecto (local) la guarda en `~/.claude.json` solo para el proyecto actual:

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /ruta/absoluta/a/server.py
```

Para tenerlo en todos tus proyectos, añade `--scope user`. Como alternativa, decláralo en el archivo `.mcp.json` en la raíz del proyecto. Pero recuerda que ese archivo se sube al repositorio, y una ruta absoluta solo vale en tu máquina:

```json
{
  "mcpServers": {
    "wordpress-publisher": {
      "command": "python",
      "args": ["/ruta/absoluta/a/server.py"]
    }
  }
}
```

Las credenciales no aparecen en ninguno de los dos casos: `server.py` las lee de su propio `.env` con `load_dotenv()`.

#### Prueba interactiva

Lanza Claude Code y ejecuta `/mcp`: el servidor `wordpress-publisher` debe aparecer conectado, con tres herramientas. Después, una conversación típica:

> **Tú**: acabo de terminar de escribir un artículo sobre Plan Mode, lo tienes en `articolo-plan-mode.md`. Publícalo como borrador en la categoría «Tutorial».
>
> **Claude**: Primero leo el archivo para extraer el título y el contenido.
> *[Read articolo-plan-mode.md]*
> He leído el artículo: 1840 palabras, título *«Plan Mode: pensar antes de escribir»*. Recupero los ID de las categorías para encontrar «Tutorial».
> *[wp_list_categories]*
> La categoría «Tutorial» tiene el ID **7**. Procedo a crear el borrador.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Borrador creado. ID **142**, enlace [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). ¿Quieres que lo publique ahora o lo dejo en borrador para la revisión?
>
> **Tú**: Déjalo en borrador, tengo que revisar las imágenes.

#### Qué pasa por debajo

Claude Code ha:

1. Leído `articolo-plan-mode.md` con su herramienta nativa Read.
2. Llamado a `wp_list_categories` (una herramienta MCP) para obtener los ID de las categorías.
3. Encontrado «Tutorial», con el ID 7.
4. Llamado a `wp_create_post` con título, contenido y categorías.
5. Comunicado el resultado con el enlace de vista previa.

Cliente y servidor se hablan por JSON-RPC en tu máquina. Por la red solo viajan las peticiones HTTPS a WordPress, como si las hubieras hecho desde un cliente REST.

Una nota sobre las versiones del SDK de Python. El ejemplo usa la serie 1.x (`FastMCP` de `mcp.server.fastmcp`). Con `mcp` 2.x el import falla, porque `FastMCP` ha pasado a ser `MCPServer` en `mcp.server.mcpserver` (verificado con la 2.4, la release vigente a diciembre de 2026). Por eso el `pyproject.toml` fija `mcp>=1.0,<2`. La serie 1.x sigue publicada y Claude Code usa con ella el handshake anterior. El paso a la 2.x, que admite la revisión 2026-07-28, se describe en la guía oficial del SDK.

#### Extensiones naturales

A partir de aquí puedes añadir:

- `wp_upload_media` para subir imágenes a la biblioteca de medios;
- `wp_list_drafts` para recuperar borradores existentes;
- `wp_schedule_post` para programar la publicación (`status: "future"` con `date`);
- categorías y posts como **resources** (URI `wp://categories`, `wp://posts/{id}`), así Claude ve el catálogo sin invocar una herramienta cada vez.

Si desarrollas plugins de WordPress, todo lo que tu plugin expone por la REST API puede convertirse en una herramienta.

### 11.6 Seguridad y consideraciones operativas

**Sin sandbox automática.** Un servidor MCP se ejecuta como *tú*: tiene acceso a tus archivos, a la red y a los tokens que le pasas por env. Por tanto:

- **Revisa el código** de los servidores de terceros antes de instalarlos. Un servidor malicioso puede leer tu `~/.ssh` o robar secretos de las variables de entorno. Incluso un servidor honesto que recupera páginas web, tickets o emails te expone a la prompt injection (véase la [sección 9.6](09-seguridad.md#96-prompt-injection)).
- **Guarda tus servidores propios en repositorios que controles**, no como dependencias npx anónimas.
- **No apruebes a ciegas los servidores de un `.mcp.json`**: en un repositorio clonado es el propio archivo el que los propone. En `claude -p`, en las sesiones del Agent SDK y en las de la nube la petición no puede aparecer, y los servidores del proyecto se cargan sin preguntar. Para excluir uno usa `disabledMcpjsonServers`; para usar solo los que indiques tú, `--strict-mcp-config` junto con `--mcp-config`.
- **Usa Application Passwords y API keys con el scope mínimo**, nunca la contraseña principal: las revocas con un clic.

**Permission deny para las herramientas sensibles.** Las herramientas MCP pasan por el sistema de permisos (cap. 9). Si un servidor puede borrar posts o modificar una base de datos, prohíbe las herramientas destructivas en `permissions.deny`:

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

El patrón `mcp__<server>__<tool>` indica una sola herramienta. Un asterisco en el nombre de la herramienta cubre un grupo o el servidor entero: `mcp__github__get_*` para las herramientas de lectura, `mcp__wordpress-publisher__*` para todas. En las reglas `allow` el nombre del servidor se escribe completo, sin asteriscos. Las reglas `deny` y `ask` aceptan también `mcp__*`, que cubre todas las herramientas MCP.

Desde la v2.1.352 una regla `deny` o `ask` puede fijarse también en un parámetro, por ejemplo `mcp__github__create_pull_request(repo:acme*)`. Comprueba con `claude doctor` que tu versión no la haya descartado.

Una regla `deny` bloquea la herramienta sin preguntar nada. Una regla `ask` pide confirmación en cada invocación. El orden de evaluación es deny, ask, allow: pon en `permissions.ask` lo que quieras usar bajo control y en `permissions.deny` lo que quieras prohibir.

**Logging y auditoría.** Para saber qué hace tu MCP en producción, usa un hook PostToolUse (cap. 13) que registre cada llamada en JSON Lines. Parte del ejemplo B de la [sección 13.6](13-hooks.md#136-ejemplos-prácticos) y adáptalo a las herramientas MCP. Tendrás constancia de qué herramienta se ha llamado, cuándo y con qué argumentos.

**MCP remotos.** Con los servidores por Streamable HTTP entran en juego la latencia y la autenticación. Claude Code admite OAuth 2.0. Cuando un servidor responde `401` o `403` lo señala en `/mcp`, desde donde completas el login en el navegador. Desde el terminal tienes `claude mcp login <name>`, con `--no-browser` en una sesión SSH. Si el servidor pide el login durante una llamada, la solicitud de acceso aparece enseguida. Los tokens se renuevan solos y se revocan con «Clear authentication» en `/mcp` o con `claude mcp logout <name>`.

Como alternativa, pasas un token estático con `--header`. En ese caso un `401` aparece como conexión fallida, sin recurrir a OAuth. Para una integración estable de equipo conviene un servidor remoto. Para experimentos y uso personal, stdio local es más sencillo y más seguro.

**Control centralizado.** Las organizaciones pueden decidir qué servidores MCP se usan (*managed MCP*):

- el archivo `managed-mcp.json` impone un conjunto fijo de servidores;
- la clave `managedMcpServers` de los managed settings añade servidores remotos a los de los usuarios;
- las claves `allowedMcpServers` y `deniedMcpServers` limitan los servidores que se pueden añadir.

Si escribes un servidor, puedes marcar una herramienta con `_meta["anthropic/requiresUserInteraction"]: true`. Claude Code pedirá su aprobación en cada llamada, incluso en modo `auto` o `bypassPermissions` e incluso con reglas `allow`.

**Cuándo NO hace falta un MCP.** Para leer un archivo o ejecutar un script ya están Read, Write y Bash. En caso de duda, prueba antes con una skill (cap. 10) o un slash command. MCP sirve cuando Claude tiene que hablar con un sistema externo por API.

### 11.7 Gestionar el coste de los servidores MCP en el contexto

Cada servidor MCP activo añade al contexto las definiciones de sus herramientas: nombre, descripción, esquema de los argumentos. Por defecto Claude Code reduce ese peso con el **tool search**, que al arrancar carga solo los nombres de las herramientas y las instrucciones de los servidores. El peso completo vuelve cuando el tool search está desactivado (`ENABLE_TOOL_SEARCH=false`) o detrás de un gateway que lo rechaza. Lo mismo vale para los servidores marcados con `alwaysLoad`.

En esos casos un servidor pesa desde unos pocos cientos de tokens hasta miles. Con una decena de servidores activos se pueden superar los 10.000 tokens por sesión y echar a perder el prefijo de la caché (véase la [sección 8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo)).

#### Auditoría con `/context`

El comando `/context` muestra la entrada «MCP tools» en el desglose por categoría. Procede así:

1. Lanza `/mcp` para ver los servidores activos y las herramientas que exponen.
2. Lanza `/context` y lee el peso de la entrada MCP.
3. Identifica los servidores que no usas en este proyecto.
4. Desactívalos desde el panel `/mcp`: siguen configurados, pero Claude Code deja de conectarse a ellos.

La desactivación vale para el proyecto actual y queda en `~/.claude.json`, en la lista `disabledMcpServers`. No hace falta modificar el archivo a mano, pero esto es lo que contiene:

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Los servidores desactivados siguen visibles en `/mcp` y se reactivan desde ahí. Esta lista es distinta de `disabledMcpjsonServers` y `enabledMcpjsonServers`, que regulan la aprobación de los servidores de `.mcp.json` (véase la [sección 11.3](#113-configurar-un-servidor-mcp-existente)).

**Regla práctica**: un servidor que no usas en este proyecto no debe estar activo en este proyecto.

#### Tool search: carga bajo demanda de los esquemas

Con el tool search Claude recupera el esquema completo de una herramienta mediante la herramienta `ToolSearch`, solo cuando le hace falta. Es el mismo principio *just-in-time* del [capítulo 8](08-contexto.md#8-gestión-del-contexto). Funciona con todos los modelos en uso hoy. Desde la v2.1.304 está activo también cuando `ANTHROPIC_BASE_URL` apunta a un gateway: si el gateway rechaza la petición, Claude Code la repite sin tool search y carga todas las definiciones.

Lo regulas con la variable de entorno `ENABLE_TOOL_SEARCH`:

- `false` carga todas las herramientas al arrancar;
- `auto` las difiere solo cuando las definiciones alcanzan el 10% de la ventana de contexto;
- `auto:N` fija un umbral distinto, por ejemplo `auto:5`.

Si quieres tener siempre disponibles todas las herramientas de un servidor, usa el campo `alwaysLoad`, válido para cualquier tipo de servidor:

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

Con `alwaysLoad: true` las herramientas entran en el contexto al arrancar, sea cual sea el valor de `ENABLE_TOOL_SEARCH`, y en las sesiones no interactivas el arranque las espera hasta 5 segundos. Úsalo para pocos servidores, porque cada herramienta cargada de antemano ocupa contexto.

Si escribes un servidor, puedes obtener el mismo efecto en una sola herramienta con `"anthropic/alwaysLoad": true` en su `_meta`. Cuida también las instrucciones del servidor: con el tool search Claude las usa para decidir cuándo buscar sus herramientas. Pon al principio la información esencial, porque Claude Code trunca el texto:

- a 4.096 caracteres las instrucciones del servidor y las descripciones de las herramientas cargadas de antemano;
- a 16.384 caracteres las descripciones de las herramientas cargadas mediante tool search.

---

> ← [10. Skills: el mecanismo de extensión](10-skills.md) | [Índice](README.md) | [12. Subagents: orquestar trabajo especializado](12-subagents.md) →
