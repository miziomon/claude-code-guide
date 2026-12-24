# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills: the extension mechanism](10-skills.md) | [Index](README.md) | [12. Subagents: orchestrating specialized work](12-subagents.md) →

---

## 11. MCP: integrating external services

The **Model Context Protocol (MCP)** is how Claude Code talks to external systems: APIs, databases, SaaS services, files outside the working directory. Skills (chapter 10) extend what Claude *knows how to do*, MCP extends the systems it *can connect to*. For a comparison of the extension mechanisms, see the map in [14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map).

### 11.1 What MCP is and why it exists

MCP is an open protocol, published by Anthropic in November 2024. It defines how an AI application (the **host**) connects to external data and tools: files, databases, APIs, git repositories, calendars, tickets.

Before MCP, every client had its own way of connecting to GitHub, Postgres or Slack. If you developed an integration you had to rewrite it for each one, and if you used several tools you ended up with incompatible connectors. With MCP you write the integration once and it works wherever the protocol is supported, a bit like what happened to cables with USB-C.

The project maintains official SDKs for C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift and TypeScript. It also publishes a handful of demonstration servers: Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time. Many of the early servers have ended up in the `servers-archived` repository and no longer receive updates (as of December 2026). They include GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry and Brave Search.

As of December 2026, MCP is supported by Claude Code, Grok Build (formerly Cursor), Devin Desktop (formerly Windsurf), Cline, Continue and GitHub Copilot, among others. There are hundreds of published servers. To find one, start from the [Anthropic Directory](https://claude.ai/directory), which collects reviewed remote connectors: you add them to Claude Code with `claude mcp add`.

Revisions of the specification are identified by a date (format `YYYY-MM-DD`), which changes only with backward-incompatible changes. As of December 2026 the current revision is **2026-07-28**. The protocol becomes *stateless*: the `initialize` handshake and sessions disappear, and every request carries the client's version and capabilities with it. Roots, Sampling and Logging are deprecated, as is the old HTTP+SSE transport. Claude Code picks the revision to use with each server on its own, so in daily use you don't have to think about it.

If you want Claude to read your CRM or query an internal database, you need an MCP server. You either find one ready-made or write it.

### 11.2 Protocol architecture

MCP is a client-server protocol based on **JSON-RPC 2.0**. There are three components:

- **Host**: the AI application, for us Claude Code. It does not talk to servers directly, it uses one or more clients.
- **Client**: a 1:1 connection to a single server. Claude Code creates one for each configured server: it starts the process, exchanges messages and isolates the server from the rest of the host.
- **Server**: the process that exposes the functionality, written in any language that has an MCP SDK.

**Transports.** The 2026-07-28 specification defines two:

- **stdio** (standard input/output): the client launches the server as a subprocess and communicates via stdin/stdout, with JSON-RPC messages separated by a newline. It is the most common choice for local servers: simple, with no network to manage.
- **Streamable HTTP**: every message is a POST to a single MCP endpoint. The response is a JSON object or an SSE stream tied to that request. It is used by cloud or shared servers, which require authentication and add latency. In Claude Code you register it with `--transport http`; in configuration files the `type` field accepts `http` or the alias `streamable-http`.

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
│  WP server   │ │  Database  │ │  Remote server       │
│(local Python)│ │  server    │ │  (Linear / Notion)   │
└──────────────┘ └────────────┘ └──────────────────────┘
```

The old HTTP+SSE transport is deprecated, but some services still expose only that. Claude Code supports it (`--transport sse`) and, as of v2.1.265, switches to it on its own when a server does not accept HTTP.

Finally there is **WebSocket** (`"type": "ws"`), a transport specific to Claude Code that keeps a two-way connection open with a remote server. You configure it only via JSON, and it accepts only header-based authentication, without OAuth. Here we focus on local stdio servers; we come back to remote servers in section 11.6.

**Version and capabilities.** With revision 2026-07-28, every request carries the protocol version and the client's capabilities in the `_meta` field. The `server/discover` method tells the client in advance what the server supports. The server no longer initiates requests to the client: if it is missing a piece of information, for example a confirmation from the user, it returns an `input_required` result. The client then repeats the request with the missing data.

Claude Code asks every HTTP and stdio server whether it supports this revision. If the answer is no, it uses the previous handshake. If a server misbehaves, `MCP_PROTOCOL_NEGOTIATION=legacy` keeps them all on the old handshake.

The **three primitives** of an MCP server:

- **Tools**: functions Claude can invoke. Each has a name (`wp_create_post`), a description that Claude reads and a JSON schema for its arguments. Claude sends a `tools/call` request, the server executes it and returns the result. It is the most used primitive.
- **Resources**: data to read, addressed by a URI (`wp://posts/123`, `file:///etc/hosts`). Reading has no side effects.
- **Prompts**: templates the server offers the user, usually as a `/server-name:prompt-name` command.

**Skills, tasks and events.** A server that speaks revision 2026-07-28 can provide three more things:

- **Skills**: they appear in the `/` menu as `server:skill`, for example `/docs:pdf`, and Claude can load them on its own. In Manual mode it asks for your approval first. They are generally available as of v2.1.353 and do not work in `claude -p`.
- **Tasks**: long jobs, such as a build or an export, that the server runs on its own. As of v2.1.319 the call moves to the background right away: Claude keeps working and is notified at the end. You follow and stop them from `/tasks`; with `CLAUDE_CODE_DISABLE_MCP_TASKS=1` you turn them off.
- **Events**: Claude subscribes to an event, for example a finished build, and gets to work when it arrives. This is a beta (v2.1.349) for the Pro, Max and Ultra plans, enabled with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

Accept skills and events only from servers you trust. The server can change a skill at any time, and a skill can cause code to run. An event can contain text written by others to manipulate Claude ([section 9.6](09-security.md#96-prompt-injection)), which acts with your permissions even when you are away from the computer. You block a server's skills with the `deny` rule `Skill(mcp__docs__*)`.

On Team and Enterprise plans, server skills are off until the organization enables them. Anthropic has announced that they will turn on by themselves on January 21, 2027.

For our WordPress example we will use only tools.

### 11.3 Configuring an existing MCP server

Each server is an entry under the `mcpServers` key of a JSON file. Claude Code starts it or contacts it at the beginning of the session. Mind which file you use: MCP servers are **not** declared in `settings.json`. There are three scopes:

- **local** (default): the server applies only to the project where you added it and stays private. It lives in `~/.claude.json`, under the project's path. Use it for experimental servers or servers with personal credentials.
- **project**: the server lives in the `.mcp.json` file at the project root, which you commit so that the team has the same servers.
- **user**: the server applies to all your projects. It also lives in `~/.claude.json`.

Before using a server from `.mcp.json`, Claude Code asks for approval in the interactive session. To reset your choices, run `claude mcp reset-project-choices`. To reject or accept a server permanently, write its name in `disabledMcpjsonServers` or `enabledMcpjsonServers`, for example in your own `.claude/settings.local.json`.

If the same name appears in several scopes, local wins, then project, then user. The chosen entry is used as a whole, without merging fields.

A `.mcp.json` with three servers, a remote GitHub one and two local ones:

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

The main fields:

- **`type`**: required for remote servers (`http`, `sse` or `ws`). An entry without `type` is read as stdio, so `url` without `type` is an error.
- **`command` + `args`**: executable and arguments of stdio servers. `npx -y` downloads servers distributed on npm on the fly. For Python you usually use `uvx` or `python -m`.
- **`env`**: environment variables passed to the server.

`${VAR}` interpolations work in `command`, `args`, `env`, `url` and `headers`. Claude Code reads them from the environment you launched it in and accepts a fallback value with `${VAR:-default}`. If a variable is missing, it loads the server leaving the text `${VAR}` in place and flags it in `claude mcp list` and in `/mcp`. A "wrong" token is often just a variable that was not exported.

**No secrets in the repo.** A plaintext token in a committed `.mcp.json` is a security incident. Always use `${VAR}`, keep secrets in `.env`/`.envrc` and export them before launching Claude.

In `url` and `headers`, some credential variables are read as empty, so that a `.mcp.json` cannot send them to a third-party server. These are Claude Code's own, such as `ANTHROPIC_API_KEY`, those of cloud providers and others such as `NPM_TOKEN`. That is why the example uses a name of its own, `GITHUB_MCP_PAT`.

**Dedicated slash command and CLI.** Instead of writing the JSON by hand, use `claude mcp add`, which puts the right entry in the right file. The form is `claude mcp add [options] <name> <url>` for remote servers and `claude mcp add [options] <name> -- <command> [args...]` for stdio ones. Claude's options (`--transport`, `--scope`, `--env`, `--header`) all go before the double dash `--`. Whatever follows reaches the server intact, including flags such as `-y`.

```bash
# Remote server (local scope, the default)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# stdio server shared with the team (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=KEY --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Ready-made JSON entry
claude mcp add-json <name> '<json>'

# The same, with the JSON read from a file
cat server.json | claude mcp add-json <name> -

# Connector on your claude.ai account (paid plans)
claude mcp add --web notion https://mcp.notion.com/mcp

claude mcp list            # list and health status
claude mcp get <name>      # details of one server
claude mcp remove <name>   # removal
claude mcp login <name>    # OAuth flow from the terminal
claude mcp logout <name>   # clears the credentials

# In an interactive session
/mcp                       # status, tools, login, disabling
```

Four caveats:

- `--env` accepts several `KEY=value` pairs. If the server name comes right after it, the CLI reads it as another pair and rejects the command. That is why `--transport stdio` sits in between in the example.
- The `Added ...` line only confirms that the configuration was written. To find out whether the server connects, run `claude mcp get <name>`.
- If the JSON entry contains a token, use the form with `-` (as of v2.1.327): the secret does not stay in the shell history.
- `--transport` does not accept `ws`: you add WebSocket servers with `claude mcp add-json` or in `.mcp.json`.

**Debugging.** If a server does not start, `claude mcp list` shows it as `✘ Failed to connect` with the error details. `claude mcp get <name>` reports the same details on an `Issue:` line, and `/mcp` shows its status. For subtler problems, start Claude Code with `--debug-file <path>` and read the log, or run the server's command by hand.

### 11.4 Useful MCP servers: a curated selection

As of December 2026 many vendors publish **official remote servers**: you add them with a URL and authenticate via OAuth, without installing anything. They have taken the place of the old `@modelcontextprotocol/*` reference servers, most of them archived. Here are the ones to start from:

- **GitHub MCP Server** (`github/github-mcp-server`): repositories, issues, PRs and actions. It is official, and it is the first one to configure if you develop on GitHub. Use the remote server `https://api.githubcopilot.com/mcp/`, which authenticates with a Personal Access Token in the header, as in the example in [section 11.3](#113-configuring-an-existing-mcp-server). The old `@modelcontextprotocol/server-github` package is archived.
- **`@modelcontextprotocol/server-filesystem`**: controlled access to directories outside the project, for example the documentation in `~/Documents/specs`. You pass the authorized paths as arguments.
- **DBHub** (`@bytebase/dbhub`): connects Claude to a relational database (PostgreSQL and others) with the connection string passed in `--dsn`. This way it can also write: to explore a staging database without risk, use a read-only user.
- **Playwright MCP** (`@playwright/mcp`): browser automation, with navigation, screenshots and page interaction. It pairs with the `webapp-testing` skill (chapter 10).
- **Slack** (remote, `https://mcp.slack.com/mcp`): reads channels and sends messages, useful for end-of-task notifications or automated reports.
- **Sentry** (remote, `https://mcp.sentry.dev/mcp`): retrieves the stack trace of a recent exception and passes it to Claude for the bug fix (section 15.2, Bug hunting with TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`): ticket system and knowledge base, remote and official. Claude reads a task's context from Linear and produces the linked PR.

The rule for choosing is this. For a local problem, native tools or a skill are enough. For an external service, first look for an existing MCP server, preferably one published by the vendor. Write a custom one only if you don't find it.

### 11.5 Creating an MCP server from scratch: publishing to WordPress

We want Claude Code to be able to **publish content to a WordPress site** without opening wp-admin. You are discussing an article with Claude and want to finish with *"publish this article as a draft in the 'Tutorial' category"*. Without MCP, Claude can at most list the steps to take in the admin; with MCP, it does them itself. The server runs on your computer and uses the REST API that WordPress already has: there is no extra plugin on the site to keep updated.

#### Prerequisites

1. A WordPress site with the REST API enabled, version 5.6 or later (the first with Application Passwords in core).
2. An **Application Password** generated from the WordPress user profile (user → edit profile → "Application Passwords"). It is 24 characters long, separate from the main password, and stays valid until you revoke it.
3. **Python 3.11+** and the official SDK in the 1.x series: `pip install "mcp>=1.0,<2" httpx python-dotenv`.

#### Project structure

The complete code lives in the guide's repository, in `src/examples/wordpress-publisher-mcp/`:

```
src/examples/wordpress-publisher-mcp/
├── server.py        ← MCP server with the three tools
├── pyproject.toml   ← dependencies (mcp, httpx, python-dotenv)
├── .env.example     ← credentials template (copy to .env)
└── README.md        ← install and configuration instructions
```

`.env` (never commit it; use `.env.example` as the base):

```
WP_BASE_URL=https://miosito.example.com
WP_USERNAME=maurizio
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
```

#### Server code (`server.py`)

The server sets up authentication and declares the tools with the FastMCP decorator. Here is the structure with the main tool:

```python
import os, base64, httpx
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv

load_dotenv()
# Basic Auth with WP Application Password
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
    Creates a new post on WordPress.
    Args: title, content (HTML), status ("draft"/"publish"), categories (list of IDs)
    Returns: dict with id, status, link, modified of the created post.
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

The other two tools follow the same pattern:

- **`wp_publish_post(post_id)`**: moves a draft to the `"publish"` status via `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`**: retrieves the site's categories via `GET /wp-json/wp/v2/categories`.

> Complete code, `.env.example`, `pyproject.toml` and `README` in [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) in the guide's repo.

#### Registration in Claude Code

Let Claude Code write the entry. With the default scope (local) it saves it in `~/.claude.json` for the current project only:

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /absolute/path/to/server.py
```

To have it in all your projects, add `--scope user`. Alternatively, declare it in the `.mcp.json` file at the project root. Remember, though, that this file gets committed, and an absolute path is valid only on your machine:

```json
{
  "mcpServers": {
    "wordpress-publisher": {
      "command": "python",
      "args": ["/absolute/path/to/server.py"]
    }
  }
}
```

The credentials appear in neither case: `server.py` reads them from its own `.env` with `load_dotenv()`.

#### Interactive test

Launch Claude Code and run `/mcp`: the `wordpress-publisher` server should show as connected, with three tools. Then a typical conversation:

> **You**: I've just finished writing an article on Plan Mode, you'll find it in `articolo-plan-mode.md`. Publish it as a draft in the "Tutorial" category.
>
> **Claude**: I'll read the file first to extract its title and content.
> *[Read articolo-plan-mode.md]*
> I've read the article: 1,840 words, title *"Plan Mode: thinking before writing"*. I'll fetch the category IDs to find "Tutorial".
> *[wp_list_categories]*
> The "Tutorial" category has ID **7**. Proceeding with creating the draft.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Draft created. ID **142**, link [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). Do you want me to publish it now, or should it stay a draft for review?
>
> **You**: Leave it as a draft, I need to look over the images again.

#### What happens under the hood

Claude Code has:

1. Read `articolo-plan-mode.md` with its own native Read tool.
2. Called `wp_list_categories` (an MCP tool) to get the category IDs.
3. Found "Tutorial", with ID 7.
4. Called `wp_create_post` with title, content and categories.
5. Reported the outcome with the preview link.

Client and server talk via JSON-RPC on your machine. Only the HTTPS requests to WordPress travel over the network, as if you had made them from a REST client.

A note on the versions of the Python SDK. The example uses the 1.x series (`FastMCP` from `mcp.server.fastmcp`). With `mcp` 2.x the import fails, because `FastMCP` has become `MCPServer` in `mcp.server.mcpserver` (verified with 2.4, the current release as of December 2026). That is why the `pyproject.toml` pins `mcp>=1.0,<2`. The 1.x series is still published, and Claude Code uses the previous handshake with it. The move to 2.x, which supports revision 2026-07-28, is described in the SDK's official guide.

#### Natural extensions

From here you can add:

- `wp_upload_media` to upload images to the media library;
- `wp_list_drafts` to retrieve existing drafts;
- `wp_schedule_post` to schedule publication (`status: "future"` with `date`);
- categories and posts as **resources** (URIs `wp://categories`, `wp://posts/{id}`), so Claude sees the catalog without invoking a tool every time.

If you develop WordPress plugins, everything your plugin exposes via the REST API can become a tool.

### 11.6 Security and operational considerations

**No automatic sandbox.** An MCP server runs as *you*: it has access to your files, to the network and to the tokens you pass it via env. So:

- **Check the code** of third-party servers before installing them. A malicious server can read your `~/.ssh` or steal secrets from the env. Even an honest server that fetches web pages, tickets or email exposes you to prompt injection (see [section 9.6](09-security.md#96-prompt-injection)).
- **Keep your custom servers in repos you control**, not as anonymous npx dependencies.
- **Do not blindly approve the servers of a `.mcp.json`**: in a cloned repository, it is the file itself that proposes them. In `claude -p`, in Agent SDK sessions and in cloud sessions the approval prompt cannot appear, and project servers load without asking. To exclude one, use `disabledMcpjsonServers`; to use only the ones you specify, use `--strict-mcp-config` together with `--mcp-config`.
- **Use Application Passwords and API keys with minimal scope**, never the main password: you revoke them with one click.

**Permission deny for sensitive tools.** MCP tools go through the permission system (chapter 9). If a server can delete posts or modify a database, forbid the destructive tools in `permissions.deny`:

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

The `mcp__<server>__<tool>` pattern refers to a single tool. An asterisk in the tool name covers a group or the whole server: `mcp__github__get_*` for the read tools, `mcp__wordpress-publisher__*` for all of them. In `allow` rules the server name must be written in full, without asterisks. `deny` and `ask` rules also accept `mcp__*`, which covers every MCP tool.

As of v2.1.352 a `deny` or `ask` rule can also look at a parameter, for example `mcp__github__create_pull_request(repo:acme*)`. Use `claude doctor` to check that your version has not discarded it.

A `deny` rule blocks the tool without asking anything. An `ask` rule asks for confirmation at every invocation. The evaluation order is deny, ask, allow: put what you want to use under supervision in `permissions.ask`, and what you want to forbid in `permissions.deny`.

**Logging and audit.** To know what your MCP server is doing in production, use a PostToolUse hook (chapter 13) that logs every call in JSON Lines. Start from example B in [section 13.6](13-hooks.md#136-practical-examples) and adapt it to MCP tools. You will have a record of which tool was called, when and with which arguments.

**Remote MCP servers.** With servers over Streamable HTTP, latency and authentication come into play. Claude Code supports OAuth 2.0. When a server responds `401` or `403`, it flags it in `/mcp`, from which you complete the login in the browser. From the terminal there is `claude mcp login <name>`, with `--no-browser` in an SSH session. If the server asks for a login during a call, the sign-in request appears right away. Tokens renew themselves, and you revoke them with "Clear authentication" in `/mcp` or with `claude mcp logout <name>`.

Alternatively, you pass a static token with `--header`. In that case a `401` shows up as a failed connection, without falling back to OAuth. For a stable team integration, a remote server is the better choice. For experiments and personal use, local stdio is simpler and more secure.

**Centralized control.** Organizations can decide which MCP servers are used (*managed MCP*):

- the `managed-mcp.json` file imposes a fixed set of servers;
- the `managedMcpServers` key of the managed settings adds remote servers to the users' own;
- the `allowedMcpServers` and `deniedMcpServers` keys limit the servers that can be added.

If you write a server, you can mark a tool with `_meta["anthropic/requiresUserInteraction"]: true`. Claude Code will ask for approval on every call, even in `auto` or `bypassPermissions` mode and even with `allow` rules.

**When you do NOT need MCP.** To read a file or run a script you already have Read, Write and Bash. When in doubt, try a skill (chapter 10) or a slash command first. You need MCP when Claude has to talk to an external system via API.

### 11.7 Managing the cost of MCP servers on context

Every active MCP server adds its tool definitions to the context: name, description, argument schema. By default Claude Code reduces the weight with **tool search**, which at startup loads only the tool names and the servers' instructions. The full weight comes back when tool search is off (`ENABLE_TOOL_SEARCH=false`) or behind a gateway that rejects it. The same goes for servers marked `alwaysLoad`.

In those cases a server weighs from a few hundred tokens to thousands. With ten or so active servers you can exceed 10,000 tokens per session and compromise the cache prefix (see [section 8.10](08-context.md#810-prompt-cache-and-usage-monitoring)).

#### Audit with `/context`

The `/context` command shows the "MCP tools" entry in the breakdown by category. Proceed as follows:

1. Run `/mcp` to see the active servers and the tools they expose.
2. Run `/context` and read the weight of the MCP entry.
3. Identify the servers you don't use in this project.
4. Disable them from the `/mcp` panel: they stay configured, but Claude Code stops connecting to them.

Disabling applies to the current project and is stored in `~/.claude.json`, in the `disabledMcpServers` list. You don't need to edit the file by hand, but here is what it contains:

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Disabled servers remain visible in `/mcp`, and you re-enable them from there. The list is different from `disabledMcpjsonServers` and `enabledMcpjsonServers`, which govern the approval of the servers in `.mcp.json` (see [section 11.3](#113-configuring-an-existing-mcp-server)).

**Rule of thumb**: a server you don't use in this project should not be active in this project.

#### Tool search: on-demand loading of schemas

With tool search, Claude retrieves a tool's full schema with the `ToolSearch` tool, only when it needs it. It is the same *just-in-time* principle as in [chapter 8](08-context.md#8-context-management). It works with all models in use today. As of v2.1.304 it is also active when `ANTHROPIC_BASE_URL` points to a gateway: if the gateway rejects the request, Claude Code repeats it without tool search and loads all the definitions.

You control it with the `ENABLE_TOOL_SEARCH` environment variable:

- `false` loads all tools at startup;
- `auto` defers them only when the definitions reach 10% of the context window;
- `auto:N` sets a different threshold, for example `auto:5`.

If you want all of a server's tools always available, use the `alwaysLoad` field, valid for every type of server:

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

With `alwaysLoad: true` the tools enter the context at startup, whatever the value of `ENABLE_TOOL_SEARCH`, and in non-interactive sessions startup waits for them for up to 5 seconds. Use it for only a few servers, because every tool loaded in advance takes up context.

If you write a server, you can get the same effect on a single tool with `"anthropic/alwaysLoad": true` in its `_meta`. Take care with the server's instructions too: with tool search, Claude uses them to decide when to look for its tools. Put the essential information at the top, because Claude Code truncates the text:

- at 4,096 characters for the server's instructions and the descriptions of tools loaded in advance;
- at 16,384 characters for the descriptions of tools loaded through tool search.

---

> ← [10. Skills: the extension mechanism](10-skills.md) | [Index](README.md) | [12. Subagents: orchestrating specialized work](12-subagents.md) →
