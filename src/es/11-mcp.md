# Guía práctica de Claude Code CLI

> **Versión 6.2.2 — octubre de 2026** — verificada con Claude Code v2.1.311
> Licencia [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills: el mecanismo de extensión](10-skills.md) | [Índice](README.md) | [12. Subagents: orquestar trabajo especializado](12-subagents.md) →

---

## 11. MCP: integrar servicios externos

El **Model Context Protocol (MCP)** es la forma en que Claude Code habla con sistemas externos: API, bases de datos, servicios SaaS, sistemas de archivos fuera del directorio de trabajo. Mientras las skills (cap. 10) amplían lo que Claude *sabe hacer* con instrucciones y código locales, MCP amplía el conjunto de sistemas a los que *puede conectarse*. Para una comparación rápida entre los mecanismos de extensión, consulta el mapa en [14.1](14-plugins.md#141-mecanismos-de-extensión-de-claude-code-un-mapa).

### 11.1 Qué es MCP y por qué existe

**Model Context Protocol (MCP)** es un protocolo abierto, publicado como open source por Anthropic en noviembre de 2024, que estandariza la forma en que una aplicación de IA (el **host**) se conecta a fuentes de datos y herramientas externas: archivos de un sistema, bases de datos, API de servicios, repositorios git, calendarios, sistemas de tickets, cualquier cosa alcanzable mediante código.

La idea es sencilla y nace de un problema concreto. Antes de MCP, cada IDE de IA (Claude Code, Cursor, Continue, ChatGPT desktop, Cline, decenas más) tenía su propio mecanismo para conectarse a GitHub, Postgres, Slack, etc. Para quien desarrollaba una integración, eso significaba escribirla N veces, una por cada cliente. Para quien usaba varias herramientas, cada cliente tenía una matriz de conectores incompatibles entre sí: la integración de GitHub de Cursor no funcionaba en Claude Code, y viceversa.

MCP resuelve este problema con la misma lógica con la que USB-C sustituyó a las decenas de conectores propietarios: define **un protocolo estándar** entre cliente (host de IA) y servidor (la integración). Quien escribe una integración la escribe una sola vez, y funciona allí donde MCP esté soportado. El proyecto mantiene SDK oficiales para C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift y TypeScript, además de un pequeño conjunto de servidores de referencia con fines demostrativos (Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time). Muchos de los primeros servidores de referencia, entre ellos GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry y Brave Search, se han archivado en el repositorio `servers-archived` y ya no reciben actualizaciones (situación a octubre de 2026).

A octubre de 2026 la adopción es amplia: **Claude Code, Cursor, Windsurf, Cline, Continue, GitHub Copilot y varios clientes más soportan MCP** de forma nativa. Existen cientos de servidores publicados por la comunidad y por los proveedores de servicios; el punto de partida más fiable es el [Anthropic Directory](https://claude.ai/directory), que reúne conectores remotos revisados que se pueden añadir a Claude Code con `claude mcp add`.

La especificación no usa números de versión semánticos sino revisiones fechadas (formato `YYYY-MM-DD`), que se incrementan solo cuando se introducen cambios incompatibles hacia atrás. A octubre de 2026 la revisión vigente es la **2026-07-28**, que cambia bastante respecto a la 2025-11-25: el protocolo pasa a ser *stateless*, desaparecen el handshake `initialize` y las sesiones a nivel de protocolo, y cada petición lleva consigo la versión y las capabilities del cliente; Roots, Sampling y Logging quedan obsoletos, igual que el viejo transporte HTTP+SSE. Las revisiones anteriores siguen siendo interoperables gracias a los mecanismos de compatibilidad previstos por la especificación, y Claude Code elige por sí solo la revisión que usar con cada servidor (sección 11.2), así que en la práctica diaria no hace falta preocuparse de ello.

Por decirlo con una metáfora: MCP es el **driver estándar entre Claude Code y el resto del mundo**. Si quieres que Claude haga algo que no sabe hacer de forma nativa, como leer tu CRM, publicar en WordPress o consultar una base de datos interna, la respuesta moderna es escribir un servidor MCP (o encontrar el que ya resuelve tu caso) y registrarlo.

### 11.2 Arquitectura del protocolo

MCP es un protocolo **cliente-servidor** basado en **JSON-RPC 2.0**. Los componentes principales son tres:

- **Host**: la aplicación de IA del usuario (para nosotros, Claude Code), que no habla directamente con los servidores MCP sino que usa uno o varios *clientes*.
- **Cliente**: una conexión 1:1 hacia un único servidor. Claude Code crea un cliente por cada servidor MCP configurado. El cliente gestiona la conexión (arranque del proceso, intercambio de mensajes, ciclo de vida) y aísla el servidor del resto del host.
- **Servidor**: el proceso que expone funcionalidades. Puede escribirse en cualquier lenguaje para el que exista un SDK de MCP (los SDK oficiales son los enumerados en la [sección 11.1](#111-qué-es-mcp-y-por-qué-existe)). Se comunica con el cliente mediante un estándar de transporte.

**Transportes.** La especificación 2026-07-28 define dos:

- **stdio** (entrada/salida estándar): el cliente lanza el servidor como subproceso y se comunica por stdin/stdout con mensajes JSON-RPC separados por un salto de línea. Es el transporte más común para los servidores locales (sistema de archivos, base de datos, procesos propios): sencillo, seguro por defecto porque se queda dentro del sistema del usuario, sin red que gestionar.
- **Streamable HTTP**: cada mensaje es un POST a un único endpoint MCP, y la respuesta llega como objeto JSON o como stream SSE ligado a esa sola petición. Es la modalidad de los servidores alojados (en la nube) o compartidos entre clientes distintos, y exige gestionar la autenticación y tener en cuenta la latencia, cuestiones que no se plantean con stdio. En Claude Code se registra con `--transport http`; en los archivos de configuración el campo `type` acepta `http` o el alias `streamable-http`.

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

El viejo transporte **HTTP+SSE**, obsoleto desde la revisión 2025-03-26, sigue en la especificación solo a la espera de su eliminación: Claude Code todavía lo soporta (`--transport sse`) y, desde la v2.1.265, recurre por sí solo a SSE cuando un servidor no acepta HTTP. Por último, Claude Code ofrece un transporte propio, **WebSocket** (`"type": "ws"`), pensado para servidores remotos que necesitan enviar eventos hacia la sesión: se configura solo por JSON y acepta exclusivamente autenticación mediante cabeceras, sin OAuth. La guía se centra en los servidores stdio locales; a los servidores remotos volveremos en la sección 11.6.

**Versión y capabilities.** Hasta la revisión 2025-11-25, cliente y servidor abrían la sesión con un handshake (`initialize`) en el que declaraban qué soportaban. La revisión 2026-07-28 elimina el handshake: cada petición lleva en el campo `_meta` la versión del protocolo y las capabilities del cliente, y el servidor expone el método `server/discover`, con el que el cliente puede conocer de antemano las versiones soportadas, las capabilities y la identidad del servidor. Cambia también la dirección de los mensajes: el servidor ya no inicia peticiones hacia el cliente y, cuando necesita una información adicional (por ejemplo una confirmación del usuario), devuelve un resultado de tipo `input_required`, al que el cliente responde repitiendo la petición original con los datos que faltaban. Con su runtime MCP más reciente (llamado v2, predeterminado en todas las sesiones desde la v2.1.274), Claude Code pregunta a cada servidor HTTP y, desde la v2.1.292, también a cada servidor stdio si soporta la nueva revisión, y la usa con los que responden que sí, manteniendo el handshake anterior con los demás; la variable `MCP_PROTOCOL_NEGOTIATION=legacy` deja todos los servidores en el viejo handshake.

Las **tres primitivas** de un servidor MCP:

- **Tools**: funciones que el servidor expone y que Claude puede invocar. Cada una tiene un nombre (`wp_create_post`), una descripción textual legible por la IA y un esquema JSON de los argumentos. Cuando Claude decide llamar a una herramienta, envía una petición `tools/call`, el servidor la ejecuta y devuelve el resultado. Es la primitiva más usada.
- **Resources**: datos direccionables por URI (`wp://posts/123`, `file:///etc/hosts`), que el servidor expone como una «biblioteca» de la que Claude puede leer. A diferencia de las herramientas, leer una resource es un GET puro, sin efectos secundarios.
- **Prompts**: plantillas de prompt reutilizables que el servidor puede ofrecer al usuario como «presets», normalmente expuestas como comando `/server-name:prompt-name` en el host.

Para nuestro ejemplo de WordPress usaremos solo los **tools** (creación/actualización de posts, lista de categorías): son la parte más productiva del protocolo, mientras que resources y prompts, por útiles que sean, son menos comunes en los servidores custom.

### 11.3 Configurar un servidor MCP existente

La configuración es declarativa: cada servidor es una entrada bajo la clave `mcpServers` de un archivo JSON, y Claude Code lo arranca o lo contacta automáticamente al inicio de la sesión. Atención al archivo correcto: los servidores MCP **no** se declaran en `settings.json`. Los scopes son tres:

- **local** (predeterminado): el servidor solo está disponible en el proyecto en el que lo has añadido y se mantiene privado. Claude Code lo guarda en `~/.claude.json`, bajo la ruta de ese proyecto; es la opción adecuada para servidores experimentales o con credenciales personales.
- **project**: el servidor vive en el archivo `.mcp.json` en la raíz del proyecto, que se sube al repositorio para que todo el equipo obtenga los mismos servidores (un servidor para hablar con la BD de staging del cliente). Por seguridad, antes de usar un servidor de `.mcp.json` Claude Code pide aprobación en la sesión interactiva; las decisiones se restablecen con `claude mcp reset-project-choices`, y para rechazar o aceptar de forma permanente un servidor propuesto por el repositorio se escribe su nombre en las claves de settings `disabledMcpjsonServers` o `enabledMcpjsonServers`, por ejemplo en tu `.claude/settings.local.json`.
- **user**: el servidor está disponible en todos tus proyectos, y se guarda también en `~/.claude.json`; adecuado para integraciones transversales (tu servidor MCP para el CRM de la empresa).

Si el mismo nombre aparece en varios scopes gana, por este orden, local, luego project y luego user, y la entrada elegida se usa entera, sin fusionar los campos.

Ejemplo de `.mcp.json` con tres servidores a la vez (un GitHub remoto por HTTP y dos locales):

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

Puntos clave:

- **`type`**: para los servidores remotos es obligatorio (`http`, `sse` o `ws`); una entrada sin `type` se lee como servidor stdio, así que una entrada con `url` pero sin `type` es un error de configuración.
- **`command` + `args`**: ejecutable y argumentos de los servidores stdio. `npx -y` es el patrón estándar para servidores distribuidos en npm (los descarga al vuelo). Para Python se usa normalmente `uvx` o `python -m`.
- **`env`**: variables de entorno que se pasan al servidor. Las interpolaciones `${VAR}` las resuelve el propio Claude Code, tomándolas del entorno en el que se ha lanzado; también se soporta la sintaxis con valor por defecto `${VAR:-default}`, y la expansión funciona en los campos `command`, `args`, `env`, `url` y `headers`. Si una variable no está definida y no tiene valor por defecto, Claude Code carga igualmente el servidor dejando el texto `${VAR}` sin expandir y señala la variable que falta en `claude mcp list` y en `/mcp`: un servidor que falla por un token «incorrecto» a menudo solo tiene una variable sin exportar. La forma correcta de pasar secretos sigue siendo ponerlos en `.env`/`.envrc` y exportarlos antes de lanzar Claude, sin escribirlos directamente en el JSON que se sube al repositorio.
- **Nombres de las variables**: en los `url` y los `headers` de los servidores remotos, algunas variables de credenciales (las de Claude Code como `ANTHROPIC_API_KEY`, las de los proveedores cloud y otras como `NPM_TOKEN`) se leen como vacías, para que un `.mcp.json` no pueda enviarlas a un servidor de terceros. Por eso el ejemplo usa un nombre propio, `GITHUB_MCP_PAT`.
- **Nada de secretos en el repositorio**: una entrada `mcpServers` subida al repositorio con un token en claro es un incidente de seguridad anunciado; usa siempre `${VAR}` con secretos cargados desde fuera.

**Slash command y CLI dedicados.** En lugar de escribir el JSON a mano, conviene dejar que Claude Code escriba la entrada correcta en el archivo correcto con `claude mcp add`, que no es un asistente guiado sino un comando con opciones. La forma es `claude mcp add [opciones] <name> <url>` para los servidores remotos y `claude mcp add [opciones] <name> -- <comando> [args...]` para los stdio. Las opciones de Claude (`--transport`, `--scope`, `--env`, `--header`) deben ir todas antes del doble guion `--`, que las separa del comando de arranque del servidor: lo que sigue a `--` llega al servidor intacto, incluidos flags como `-y` que, de otro modo, Claude Code intentaría interpretar como propios.

```bash
# Servidor remoto (scope local, el predeterminado)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# Servidor stdio compartido con el equipo (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=CLAVE --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Entrada JSON ya preparada
claude mcp add-json <name> '<json>'

claude mcp list            # lista y estado de salud
claude mcp get <name>      # detalle de un servidor
claude mcp remove <name>   # eliminación
claude mcp login <name>    # flujo OAuth desde el terminal
claude mcp logout <name>   # borra las credenciales

# En sesión interactiva
/mcp                       # estado, herramientas, login, desactivación
```

La opción `--env` acepta varios pares `CLAVE=valor`: si el nombre del servidor la sigue directamente, la CLI lo lee como un par más y rechaza el comando, y por eso en el ejemplo `--transport stdio` está entre `--env` y el nombre. Cada `add` que termina bien imprime una línea `Added ...`, que confirma solo la escritura de la configuración: para saber si el servidor se conecta de verdad hace falta `claude mcp get <name>`. Una advertencia para los servidores WebSocket: `--transport` no acepta `ws`, así que se añaden con `claude mcp add-json` o directamente en `.mcp.json`.

**Depuración.** Si un servidor no arranca (error de arranque, dependencia que falta, variable sin exportar), `claude mcp list` lo muestra como `✘ Failed to connect` con el detalle del error, `claude mcp get <name>` presenta el mismo detalle en una línea `Issue:` y `/mcp` muestra su estado en la vista del servidor. Para investigar problemas más sutiles se puede arrancar Claude Code con `--debug-file <ruta>` y leer el log, o lanzar el comando del servidor a mano desde el terminal para ver si arranca sin errores.

### 11.4 Servidores MCP útiles: una selección comentada

A octubre de 2026 el ecosistema MCP es vasto, y la tendencia más evidente es que los proveedores de servicios publican ya **servidores remotos oficiales**, que se añaden con una URL y se autentican por OAuth sin instalar nada, mientras que los viejos servidores de referencia `@modelcontextprotocol/*` para GitHub, PostgreSQL, SQLite, Puppeteer, Slack y Sentry se han archivado. Una selección de servidores con los que vale la pena familiarizarse:

- **GitHub MCP Server** (`github/github-mcp-server`): gestión completa de repositorios, issues, PR, actions. Es el primer MCP que configurar para quien desarrolla en GitHub, oficial y mantenido por la propia GitHub. El viejo paquete `@modelcontextprotocol/server-github` se ha archivado y ya no recibe actualizaciones: hoy la vía recomendada es el servidor remoto, que se registra con `claude mcp add --transport http github https://api.githubcopilot.com/mcp/` y se autentica con un Personal Access Token o con el flujo OAuth a través de `/mcp`.
- **`@modelcontextprotocol/server-filesystem`**: acceso controlado a directorios concretos del sistema de archivos. Útil para trabajar en proyectos fuera del directorio de trabajo de Claude Code (p. ej. leer documentación en `~/Documents/specs`). Las rutas autorizadas se pasan como argumentos.
- **DBHub** (`@bytebase/dbhub`): servidor stdio que conecta Claude a una base de datos relacional (PostgreSQL y otras) mediante la cadena de conexión pasada con `--dsn`; consultas e inspección del esquema. Con un usuario de solo lectura en la cadena de conexión es ideal para explorar bases de datos de staging sin riesgo de escritura. Ocupa el lugar de los servidores PostgreSQL y SQLite archivados.
- **Playwright MCP** (`@playwright/mcp`): automatización del navegador (navegación, capturas de pantalla, interacción con las páginas), alternativa mantenida al servidor Puppeteer archivado; combina muy bien con la skill `webapp-testing` (cap. 10).
- **Slack** (remoto, `https://mcp.slack.com/mcp`): envío de mensajes y lectura de canales con autenticación OAuth, útil para notificaciones de finalización de tareas largas o informes automáticos.
- **Sentry** (remoto, `https://mcp.sentry.dev/mcp`): acceso a los datos de error tracking; puede recuperar el stack trace de una excepción reciente y dárselo a Claude para el bug fix, junto con el cap. 15.2 (Caza de bugs con TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`): sistema de tickets y base de conocimiento, ambos remotos y oficiales. Permiten a Claude leer el contexto de una tarea desde Linear y producir el PR correspondiente.

El [Anthropic Directory](https://claude.ai/directory) y los catálogos de la comunidad enumeran cientos más: antes de escribir un MCP desde cero, conviene comprobar si ya existe un servidor adecuado, dando preferencia a los publicados por el proveedor del servicio. La regla de preferencia, la misma que volverás a encontrar en 11.6, es esta: si el problema es local lo resuelven las herramientas nativas o una skill; si hace falta dialogar con un servicio externo, primero se busca un **MCP existente** y solo en última instancia se escribe uno **custom**.

### 11.5 Crear un servidor MCP desde cero: publicar en WordPress

Caso de uso: queremos que Claude Code pueda **publicar contenidos en un sitio WordPress** sin tener que abrir el panel de wp-admin. El escenario típico: estás discutiendo con Claude un artículo (tú lo escribes en Markdown, él te sugiere el enfoque editorial) y quieres cerrar la sesión con *«publica este artículo como borrador en la categoría 'Tutorial'»*. Sin MCP, Claude como mucho puede decirte «estos son los pasos que hay que dar en el admin»; con MCP lo hace él.

#### Requisitos previos

1. Un sitio WordPress con la REST API activa (en el core desde la versión 4.7).
2. Una **Application Password** generada desde el perfil de usuario de WordPress (usuario → editar perfil → «Application Passwords»). Es una contraseña dedicada a una sola aplicación, de 24 caracteres y separada de la contraseña principal: sigue siendo válida para todas las peticiones posteriores hasta que la revoques desde el perfil de usuario, sin tener que cambiar la contraseña real.
3. **Python 3.11+** (la versión mínima declarada en el `pyproject.toml` del ejemplo) y el SDK oficial: `pip install mcp httpx python-dotenv`.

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

El corazón del servidor es la configuración de la autenticación y los decoradores de herramienta de FastMCP. Esta es su estructura con la herramienta principal:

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

- **`wp_publish_post(post_id)`**: cambia el estado de un borrador a `"publish"` vía `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`**: recupera todas las categorías del sitio vía `GET /wp-json/wp/v2/categories`.

> Código completo, `.env.example`, `pyproject.toml` y `README` en [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) en el repositorio de la guía.

#### Registro en Claude Code

La forma más rápida es dejar que Claude Code escriba la entrada, que con el scope predeterminado (local) la guarda en `~/.claude.json` solo para el proyecto actual:

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /ruta/absoluta/a/server.py
```

Añadiendo `--scope user` el servidor pasa a estar disponible en todos tus proyectos. Como alternativa se puede declarar a mano en el archivo `.mcp.json` de la raíz del proyecto, recordando que ese archivo se sube al repositorio y que una ruta absoluta solo vale en tu máquina:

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

Lanza Claude Code, ejecuta `/mcp` para comprobar que el servidor `wordpress-publisher` está conectado y muestra tres herramientas. Después, una conversación típica:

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
2. Entendido que necesitaba el ID de la categoría, así que ha llamado a `wp_list_categories` (una herramienta MCP).
3. Buscado «Tutorial» entre las categorías devueltas y extraído el ID 7.
4. Llamado a `wp_create_post` con título, contenido y categorías.
5. Comunicado el resultado con el enlace de vista previa.

Todo ocurre vía JSON-RPC entre el cliente (Claude Code) y nuestro servidor Python, que corre como subproceso local: ningún salto de red para los datos sensibles, solo las peticiones HTTPS al servidor WordPress, exactamente como si el usuario las hubiera hecho desde un cliente REST.

Una nota sobre la revisión del protocolo: como Claude Code mantiene el handshake anterior a la revisión 2026-07-28 con los servidores stdio que no la soportan ([sección 11.2](#112-arquitectura-del-protocolo)), el ejemplo funciona también con una versión del SDK de Python que no implemente la nueva revisión. El paquete `mcp` implementa la revisión 2026-07-28 desde la versión 2.0 (28 de julio de 2026, el mismo día que la especificación) y sigue sirviendo las revisiones anteriores desde el mismo servidor; la release vigente a octubre de 2026 es la 2.3 (2 de octubre de 2026). El ejemplo usa la API de la serie 1.x (`FastMCP` de `mcp.server.fastmcp`): con `mcp` 2.x el import falla, porque `FastMCP` ha pasado a ser `MCPServer` en `mcp.server.mcpserver` (verificado con la 2.3), y por eso el `pyproject.toml` del ejemplo fija `mcp>=1.0,<2`; la serie 1.x sigue publicada y la migración a la 2.x se describe en la guía oficial del SDK.

#### Extensiones naturales

A partir de este esqueleto es fácil ampliarlo:

- añadir `wp_upload_media` para subir imágenes a la biblioteca de medios;
- añadir `wp_list_drafts` para recuperar borradores existentes;
- añadir `wp_schedule_post` para publicaciones programadas (`status: "future"` con `date`);
- exponer las categorías y los posts como **resources** (URI `wp://categories`, `wp://posts/{id}`) para dar a Claude visibilidad del catálogo sin tener que invocar una herramienta cada vez.

Para quien viene del mundo de los plugins de WordPress: este servidor MCP es en la práctica un **cliente REST del lado de la IA**. Todo lo que tu plugin puede hacer por la API REST, tu MCP puede exponerlo como herramienta.

### 11.6 Seguridad y consideraciones operativas

Algunos puntos de atención separan un experimento de un servidor MCP listo para el trabajo profesional.

**Sin sandbox automática.** Un servidor MCP corre como *tú*: tiene tus credenciales de acceso al sistema de archivos, el acceso a la red y los tokens que le pasas por env, y nada lo aísla del resto del sistema. Consecuencias prácticas:

- **Audita el código** antes de instalar servidores MCP de terceros, sobre todo si vienen de marketplaces poco vigilados. Un servidor malicioso puede leerte el `~/.ssh` o exfiltrar secretos de las variables de entorno, y hasta un servidor honesto que recupera contenidos externos (páginas web, tickets, emails) expone la sesión al riesgo de prompt injection (ver [sección 9.6](09-seguridad.md#96-prompt-injection)).
- **Mantén tus servidores MCP custom en repositorios que controlas**, no como dependencias npx anónimas.
- **No apruebes a ciegas los servidores de un `.mcp.json`**: en un repositorio clonado es el propio archivo el que propone los servidores, y por eso Claude Code pide confirmación antes de usarlos. En `claude -p`, en las sesiones del Agent SDK y en las de la nube la petición no puede aparecer y los servidores de proyecto se cargan sin preguntar: para excluir uno se usa `disabledMcpjsonServers` en los settings (ver [sección 11.3](#113-configurar-un-servidor-mcp-existente)), o bien `--strict-mcp-config` junto con `--mcp-config` para usar solo los servidores indicados.
- **Usa Application Password / API key con el scope mínimo**, nunca la contraseña personal principal: las revocas con un clic si hace falta.

**Permission deny para las herramientas sensibles.** Las herramientas MCP confluyen en el sistema de permisos de Claude Code (cap. 9). Para servidores con herramientas arriesgadas (borrar posts, ejecutar consultas DELETE) vale la pena poner las herramientas destructivas en la denylist de `permissions.deny`:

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

El patrón `mcp__<server>__<tool>` permite apuntar con precisión a una sola herramienta, mientras que un asterisco en la parte del nombre de la herramienta cubre un grupo o el servidor entero: `mcp__github__get_*` para todas las herramientas de lectura, `mcp__wordpress-publisher__*` para todas las herramientas del servidor. El asterisco no se admite en el nombre del servidor, salvo en la forma `mcp__*`, que en una regla `deny` prohíbe todas las herramientas MCP. Atención a la semántica: una regla en `deny` bloquea la herramienta sin preguntar nada, mientras que es la regla `ask` la que fuerza la confirmación explícita en cada invocación. Las reglas se evalúan en el orden deny, ask, allow: si quieres que una herramienta destructiva siga siendo utilizable pero siempre tras una confirmación, ponla en `permissions.ask`; si quieres prohibirla del todo, ponla en `permissions.deny`.

**Logging y auditoría.** Para entender qué está haciendo de verdad tu MCP en producción, acóplale un **hook PostToolUse** (cap. 13) que registre cada invocación de herramienta MCP en JSON Lines; patrones concretos en la [sección 13.6](13-hooks.md#136-ejemplos-prácticos), adaptando el ejemplo B (log de auditoría sobre Edit/Write) a las herramientas MCP. El efecto es una trazabilidad total de quién (usuario, modelo), qué (qué herramienta MCP), cuándo y con qué argumentos.

**MCP remotos.** Los servidores alcanzados por Streamable HTTP (servidores alojados, compartidos entre equipos) añaden una dimensión: latencia y autenticación de red. Claude Code soporta OAuth 2.0: cuando un servidor responde `401` o `403` lo señala en `/mcp`, desde donde se completa el login en el navegador, o bien se lanza `claude mcp login <name>` directamente desde el terminal (con `--no-browser` en una sesión SSH); los tokens se guardan y se renuevan automáticamente y se revocan con «Clear authentication» en `/mcp` o con `claude mcp logout <name>`. Como alternativa se pasa un token estático con `--header`, en cuyo caso un `401` se comunica como conexión fallida, sin recurrir a OAuth. Para integraciones estables a nivel de equipo conviene un servidor alojado; para experimentar y para integraciones personales, stdio local es más sencillo y más seguro por defecto. El protocolo es el mismo, solo cambia el transporte.

**Control centralizado.** Las organizaciones que necesitan gobernar qué servidores MCP se pueden usar disponen de la configuración gestionada (*managed MCP*): un archivo `managed-mcp.json` distribuido por los administradores impone un conjunto fijo de servidores, la clave `managedMcpServers` de los managed settings proporciona servidores remotos a todos los usuarios junto a los suyos, y las claves `allowedMcpServers` y `deniedMcpServers` limitan qué servidores se pueden añadir. Quien escribe un servidor puede además marcar una herramienta concreta con `_meta["anthropic/requiresUserInteraction"]: true`, y Claude Code pedirá aprobación en cada llamada, incluso en modo `auto` o `bypassPermissions` e incluso con reglas `allow` presentes.

**Cuándo NO hace falta un MCP.** Si la tarea es puramente local (leer un archivo, ejecutar un script), Claude Code ya tiene Read/Write/Bash como herramientas nativas: escribirse un MCP para hacer lo que ya hace Bash es excesivo. La regla es: **MCP para servicios externos o protocolos de red; herramientas nativas para el sistema local del usuario**. En caso de duda, primero skills (cap. 10) o slash commands custom; MCP solo cuando se trata de un sistema externo con el que Claude debe dialogar por API.

### 11.7 Gestionar el coste de los servidores MCP en el contexto

Cada servidor MCP activo contribuye al contexto de la sesión con las definiciones de sus herramientas: nombre, descripción, esquema JSON de los argumentos. Por defecto Claude Code atenúa el problema con el *tool search* (descrito más adelante), que al arrancar carga solo los nombres de las herramientas y las instrucciones de los servidores; el peso completo de las definiciones reaparece, sin embargo, cada vez que el tool search está apagado o no disponible (por ejemplo detrás de un proxy o de un gateway de terceros, o con `ENABLE_TOOL_SEARCH=false`) y para los servidores marcados `alwaysLoad`. En esos casos el peso va de unos pocos cientos de tokens para servidores sencillos a miles para servidores con muchas herramientas o descripciones elaboradas, y con una decena de servidores activos la «tara MCP» puede superar los 10.000 tokens por sesión y comprometer el prefijo de la caché (ver [§8.10](08-contexto.md#810-prompt-cache-y-observabilidad-del-consumo)).

#### Auditoría con `/context`

El comando `/context` muestra la entrada «MCP tools» en el desglose por categoría. Procedimiento de auditoría:

1. Lanza `/mcp` para ver la lista de servidores activos y las herramientas que exponen.
2. Lanza `/context` y lee el peso de la entrada MCP.
3. Identifica los servidores que no se usan en este proyecto.
4. Desactívalos para este proyecto desde el panel `/mcp`, que los deja configurados pero deja de conectarlos.

La desactivación desde `/mcp` se registra por proyecto en `~/.claude.json`, en la lista `disabledMcpServers`; no hace falta modificar el archivo a mano, pero es útil saber qué contiene:

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Los servidores así desactivados siguen visibles en `/mcp` como deshabilitados y se reactivan desde el mismo panel. Como la lista está ligada a la ruta del proyecto, puedes tener conjuntos distintos de servidores activos de un proyecto a otro. No confundir con `disabledMcpjsonServers` y `enabledMcpjsonServers`, claves de los settings que regulan en cambio la aprobación de los servidores declarados en el `.mcp.json` del proyecto (ver [sección 11.3](#113-configurar-un-servidor-mcp-existente)).

**Regla práctica**: un servidor que no usas en este proyecto no debe estar activo en este proyecto. Tres servidores bien elegidos pesan menos y se cachean mejor que diez servidores «por si acaso».

#### Tool search: carga bajo demanda de los esquemas

El mecanismo que atenúa el problema en su origen es el tool search, activo por defecto: todas las definiciones de las herramientas MCP se difieren, al arrancar entran en el contexto solo los nombres de las herramientas y las instrucciones de los servidores, y Claude recupera el esquema completo de una herramienta mediante la herramienta `ToolSearch` solo cuando la necesita de verdad. Es el mismo principio de carga *just-in-time* visto en el [capítulo 8](08-contexto.md#8-gestión-del-contexto): mantener en la ventana solo los tokens de alta señal, recuperando el resto bajo demanda. El tool search requiere un modelo que soporte los bloques `tool_reference` (de la generación Claude 4.5 en adelante) y se desactiva por sí solo cuando `ANTHROPIC_BASE_URL` apunta a un host que no es de primera parte, porque la mayoría de los proxies no reenvían esos bloques.

El comportamiento se regula con la variable de entorno `ENABLE_TOOL_SEARCH`: `false` carga todas las herramientas al arrancar, `auto` vuelve a la antigua modalidad por umbral (las herramientas se difieren solo cuando sus definiciones alcanzan el 10% de la ventana de contexto) y `auto:N` fija un umbral personalizado, por ejemplo `auto:5`. Para los pocos servidores de los que quieres tener siempre todas las herramientas disponibles de inmediato existe el campo `alwaysLoad`, válido para cualquier tipo de servidor:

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

Un servidor con `alwaysLoad: true` carga todas sus herramientas en el contexto al arrancar, con independencia de `ENABLE_TOOL_SEARCH`, y hace esperar el arranque de la sesión hasta que las herramientas estén disponibles (hasta el timeout de conexión de 5 segundos); quien escribe un servidor puede obtener el mismo efecto sobre una sola herramienta con `"anthropic/alwaysLoad": true` en su `_meta`. Hay que usarlo con moderación, porque cada herramienta cargada de antemano ocupa contexto. Para los autores de servidores hay un consejo más: con el tool search las instrucciones del servidor se convierten en el texto con el que Claude decide cuándo buscar sus herramientas, y Claude Code trunca las instrucciones del servidor y las descripciones de las herramientas cargadas de antemano a 4.096 caracteres (16.384 para las descripciones de las herramientas cargadas mediante tool search; hasta la v2.1.295 el límite era de 2.048 caracteres para todas), así que conviene poner al principio la información esencial.

---

> ← [10. Skills: el mecanismo de extensión](10-skills.md) | [Índice](README.md) | [12. Subagents: orquestar trabajo especializado](12-subagents.md) →
