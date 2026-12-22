# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skills: the extension mechanism](10-skills.md) | [Index](README.md) | [12. Subagents: orchestrating specialized work](12-subagents.md) →

---

## 11. MCP: integrating external services

The **Model Context Protocol (MCP)** is how Claude Code talks to external systems: APIs, databases, SaaS services, file systems outside the working directory. While skills (chapter 10) extend what Claude *knows how to do* with local instructions and code, MCP extends the set of systems it *can connect to*. For a quick comparison of the extension mechanisms see the map in [14.1](14-plugins.md#141-claude-codes-extension-mechanisms-a-map).

### 11.1 What MCP is and why it exists

**Model Context Protocol (MCP)** is an open protocol, released as open source by Anthropic in November 2024, that standardizes the way an AI application (the **host**) connects to external data sources and tools: files on a system, databases, service APIs, git repositories, calendars, ticket systems, anything that can be reached through code.

The idea is simple and comes from a concrete problem. Before MCP, every AI IDE (Claude Code, Cursor, Continue, ChatGPT desktop, Cline, dozens of others) had its own mechanism for connecting to GitHub, Postgres, Slack, and so on. For whoever developed an integration, this meant writing it N times, once per client. For whoever used several tools, each client had a matrix of connectors incompatible with one another: Cursor's GitHub integration did not work in Claude Code, and vice versa.

MCP solves this problem with the same logic with which USB-C replaced dozens of proprietary connectors: it defines **a standard protocol** between client (AI host) and server (the integration). Whoever writes an integration writes it once, and it works wherever MCP is supported. The project maintains official SDKs for C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift and TypeScript, along with a small set of reference servers for demonstration purposes (Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time). Many of the early reference servers, including GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry and Brave Search, have been archived in the `servers-archived` repository and no longer receive updates (as of October 2026).

As of October 2026 adoption is broad: **Claude Code, Cursor, Windsurf, Cline, Continue, GitHub Copilot and several other clients support MCP** natively. There are hundreds of servers published by the community and by service providers; the most reliable starting point is the [Anthropic Directory](https://claude.ai/directory), which collects reviewed remote connectors that can be added to Claude Code with `claude mcp add`.

The specification does not use semantic version numbers but dated revisions (format `YYYY-MM-DD`), bumped only when backward-incompatible changes are introduced. As of October 2026 the current revision is **2026-07-28**, which changes quite a lot compared to 2025-11-25: the protocol becomes *stateless*, the `initialize` handshake and protocol-level sessions disappear, and every request carries the client's version and capabilities with it; Roots, Sampling and Logging are deprecated, as is the old HTTP+SSE transport. Earlier revisions remain interoperable thanks to the compatibility mechanisms provided by the specification, and Claude Code picks on its own the revision to use with each server (section 11.2), so in daily practice you do not need to worry about it.

To put it with a metaphor: MCP is the **standard driver between Claude Code and the rest of the world**. If you want Claude to do something it cannot do natively, such as reading your CRM, posting to WordPress or querying an internal database, the modern answer is to write an MCP server (or find the one that already fits your case) and register it.

### 11.2 Protocol architecture

MCP is a **client-server** protocol based on **JSON-RPC 2.0**. There are three main components:

- **Host**: the user's AI application (for us, Claude Code), which does not talk directly to MCP servers but uses one or more *clients*.
- **Client**: a 1:1 connection to a single server. Claude Code creates one client for each configured MCP server. The client manages the connection (process startup, message exchange, lifecycle) and isolates the server from the rest of the host.
- **Server**: the process that exposes functionality. It can be written in any language for which an MCP SDK exists (the official SDKs are those listed in [section 11.1](#111-what-mcp-is-and-why-it-exists)). It communicates with the client through a transport standard.

**Transports.** The 2026-07-28 specification defines two:

- **stdio** (standard input/output): the client launches the server as a subprocess and communicates via stdin/stdout with newline-delimited JSON-RPC messages. It is the most common transport for local servers (filesystem, database, our own processes): simple, secure by default because it stays within the user's system, with no network to manage.
- **Streamable HTTP**: every message is a POST to a single MCP endpoint, and the response comes back as a JSON object or as an SSE stream tied to that one request. It is the mode for hosted (cloud) servers or servers shared between different clients, and it requires authentication management and latency considerations that do not arise for stdio. In Claude Code it is registered with `--transport http`; in configuration files the `type` field accepts `http` or the alias `streamable-http`.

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

The old **HTTP+SSE** transport, deprecated since revision 2025-03-26, remains in the specification only pending removal: Claude Code still supports it (`--transport sse`) and, since v2.1.265, falls back to SSE on its own when a server does not accept HTTP. Finally, Claude Code offers a transport of its own, **WebSocket** (`"type": "ws"`), intended for remote servers that need to push events to the session: it is configured only via JSON and accepts header-based authentication exclusively, without OAuth. This guide focuses on local stdio servers; we will return to remote servers in section 11.6.

**Version and capabilities.** Up to revision 2025-11-25, client and server opened the session with a handshake (`initialize`) in which they declared what they supported. Revision 2026-07-28 removes the handshake: every request carries the protocol version and the client's capabilities in the `_meta` field, and the server exposes the `server/discover` method with which the client can learn in advance the supported versions, capabilities and identity of the server. The direction of messages changes too: the server no longer initiates requests toward the client, and when it needs additional information (for example a confirmation from the user) it returns a result of type `input_required`, to which the client replies by repeating the original request with the missing data. With its most recent MCP runtime (known as v2, the default in all sessions since v2.1.274), Claude Code asks every HTTP server and, since v2.1.292, every stdio server as well whether it supports the new revision, and uses it with those that answer yes, keeping the previous handshake with the others; the `MCP_PROTOCOL_NEGOTIATION=legacy` variable keeps every server on the old handshake.

The **three primitives** of an MCP server:

- **Tools**: functions that the server exposes and that Claude can invoke. Each has a name (`wp_create_post`), a textual description readable by the AI and a JSON schema for its arguments. When Claude decides to call a tool it sends a `tools/call` request, the server executes it and returns the result. It is the most widely used primitive.
- **Resources**: data addressable via URI (`wp://posts/123`, `file:///etc/hosts`), which the server exposes as a "library" Claude can read from. Unlike tools, reading a resource is a pure GET, with no side effects.
- **Prompts**: reusable prompt templates that the server can offer the user as "presets", typically exposed as a `/server-name:prompt-name` command in the host.

For our WordPress example we will use only **tools** (creating/updating posts, listing categories): they are the most productive part of the protocol, while resources and prompts, however useful, are less common in custom servers.

### 11.3 Configuring an existing MCP server

Configuration is declarative: each server is an entry under the `mcpServers` key of a JSON file, and Claude Code starts it or contacts it automatically at the beginning of the session. Mind the right file: MCP servers are **not** declared in `settings.json`. There are three scopes:

- **local** (default): the server is available only in the project where you added it and stays private. Claude Code saves it in `~/.claude.json`, under that project's path; it is the right choice for experimental servers or servers with personal credentials.
- **project**: the server lives in the `.mcp.json` file at the project root, which is committed so that the whole team gets the same servers (a server to talk to the client's staging DB). For safety, before using a server from `.mcp.json` Claude Code asks for approval in the interactive session; the choices are reset with `claude mcp reset-project-choices`, and to permanently reject or accept a server proposed by the repository you write its name in the `disabledMcpjsonServers` or `enabledMcpjsonServers` settings keys, for example in your own `.claude/settings.local.json`.
- **user**: the server is available in all your projects, and it is also saved in `~/.claude.json`; suitable for cross-cutting integrations (your MCP server for the company CRM).

If the same name appears in several scopes, local wins, then project, then user, and the chosen entry is used in full, without merging fields.

Example of `.mcp.json` with three servers at once (a remote GitHub one via HTTP and two local ones):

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

Key points:

- **`type`**: for remote servers it is mandatory (`http`, `sse` or `ws`); an entry without `type` is read as a stdio server, so an entry with `url` but without `type` is a configuration error.
- **`command` + `args`**: executable and arguments for stdio servers. `npx -y` is the standard pattern for servers distributed on npm (it downloads them on the fly). For Python you typically use `uvx` or `python -m`.
- **`env`**: environment variables passed to the server. The `${VAR}` interpolations are resolved by Claude Code itself, drawing on the environment it was launched in; the fallback syntax `${VAR:-default}` is also supported, and expansion works in the `command`, `args`, `env`, `url` and `headers` fields. If a variable is not defined and has no default, Claude Code loads the server anyway, leaving the `${VAR}` text unexpanded, and flags the missing variable in `claude mcp list` and in `/mcp`: a server that fails because of a "wrong" token often just has a variable that was not exported. The correct way to pass secrets remains putting them in `.env`/`.envrc` and exporting them before launching Claude, without hardcoding them in the committed JSON.
- **Variable names**: in the `url` and `headers` of remote servers some credential variables (Claude Code's own such as `ANTHROPIC_API_KEY`, those of cloud providers and others such as `NPM_TOKEN`) are read as empty, so that a `.mcp.json` cannot send them to a third-party server. This is why the example uses its own name, `GITHUB_MCP_PAT`.
- **No secrets in the repo**: a committed `mcpServers` entry containing a plaintext token is a security incident waiting to happen; always use `${VAR}` with secrets loaded externally.

**Dedicated slash command and CLI.** Rather than writing the JSON by hand, it is better to let Claude Code write the right entry in the right file with `claude mcp add`, which is not a guided interview but a command with options. The form is `claude mcp add [options] <name> <url>` for remote servers and `claude mcp add [options] <name> -- <command> [args...]` for stdio ones. Claude's options (`--transport`, `--scope`, `--env`, `--header`) must all come before the double dash `--`, which separates them from the server's startup command: whatever follows `--` reaches the server intact, including flags such as `-y` that Claude Code would otherwise try to interpret as its own.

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

claude mcp list            # list and health status
claude mcp get <name>      # details of one server
claude mcp remove <name>   # removal
claude mcp login <name>    # OAuth flow from the terminal
claude mcp logout <name>   # clears the credentials

# In an interactive session
/mcp                       # status, tools, login, disabling
```

The `--env` option accepts several `KEY=value` pairs: if the server name follows it directly, the CLI reads it as one more pair and rejects the command, which is why in the example `--transport stdio` sits between `--env` and the name. Every successful `add` prints an `Added ...` line, which only confirms that the configuration was written: to know whether the server really connects you need `claude mcp get <name>`. A caveat for WebSocket servers: `--transport` does not accept `ws`, so they are added with `claude mcp add-json` or directly in `.mcp.json`.

**Debugging.** If a server does not start (startup error, missing dependency, variable not exported), `claude mcp list` shows it as `✘ Failed to connect` with the error details, `claude mcp get <name>` reports the same details on an `Issue:` line, and `/mcp` shows its status in the server view. To chase subtler problems you can start Claude Code with `--debug-file <path>` and read the log, or run the server command by hand from the terminal to see whether it starts without errors.

### 11.4 Useful MCP servers: a curated selection

As of October 2026 the MCP ecosystem is vast, and the most evident trend is that service providers now publish **official remote servers**, which are added with a URL and authenticate via OAuth without installing anything, while the old `@modelcontextprotocol/*` reference servers for GitHub, PostgreSQL, SQLite, Puppeteer, Slack and Sentry have been archived. A selection of servers worth getting familiar with:

- **GitHub MCP Server** (`github/github-mcp-server`): full management of repositories, issues, PRs, actions. It is the first MCP to configure for anyone developing on GitHub, official and maintained by GitHub itself. The old `@modelcontextprotocol/server-github` package has been archived and no longer receives updates: today the recommended route is the remote server, which is registered with `claude mcp add --transport http github https://api.githubcopilot.com/mcp/` and authenticates with a Personal Access Token or with the OAuth flow via `/mcp`.
- **`@modelcontextprotocol/server-filesystem`**: controlled access to specific filesystem directories. Useful for working on projects outside Claude Code's working directory (e.g. reading documentation in `~/Documents/specs`). The authorized paths are passed as arguments.
- **DBHub** (`@bytebase/dbhub`): a stdio server that connects Claude to a relational database (PostgreSQL and others) through the connection string passed with `--dsn`; queries and schema inspection. With a read-only user in the connection string it is great for exploring staging databases with no risk of writes. It takes the place of the archived PostgreSQL and SQLite servers.
- **Playwright MCP** (`@playwright/mcp`): browser automation (navigation, screenshots, page interaction), a maintained alternative to the archived Puppeteer server; it pairs very well with the `webapp-testing` skill (chapter 10).
- **Slack** (remote, `https://mcp.slack.com/mcp`): sending messages and reading channels with OAuth authentication, useful for completion notifications of long tasks or automated reports.
- **Sentry** (remote, `https://mcp.sentry.dev/mcp`): access to error tracking data; it can retrieve the stack trace of a recent exception and hand it to Claude for the bug fix, paired with chapter 15.2 (Bug hunting with TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`): ticket system and knowledge base, both remote and official. They let Claude read a task's context from Linear and produce the linked PR.

The [Anthropic Directory](https://claude.ai/directory) and community catalogs list hundreds more: before writing an MCP from scratch, it is worth checking whether a suitable server already exists, preferring those published by the service provider. The rule of preference, the same one you will find again in 11.6, is this: if the problem is local, native tools or a skill solve it; if you need to talk to an external service, first look for an **existing MCP** and only as a last resort write a **custom** one.

### 11.5 Creating an MCP server from scratch: publishing to WordPress

Use case: we want Claude Code to be able to **publish content to a WordPress site** without having to open the wp-admin dashboard. The typical scenario: you are discussing an article with Claude (you write it in Markdown, it suggests the editorial angle), and you want to close the session with *"publish this article as a draft in the 'Tutorial' category"*. Without MCP, Claude can at most tell you "here are the steps to take in admin"; with MCP, it does it itself.

#### Prerequisites

1. A WordPress site with the REST API enabled (in core since version 4.7).
2. An **Application Password** generated from the WordPress user profile (user → edit profile → "Application Passwords"). It is a password dedicated to a single application, 24 characters long and separate from the main password: it remains valid for all subsequent requests until you revoke it from the user profile, without having to change the real password.
3. **Python 3.11+** (the minimum version declared in the example's `pyproject.toml`) and the official SDK: `pip install mcp httpx python-dotenv`.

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

The heart of the server is the authentication setup and the FastMCP tool decorators. Here is its structure with the main tool:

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

- **`wp_publish_post(post_id)`**: changes a draft's status to `"publish"` via `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`**: retrieves all the site's categories via `GET /wp-json/wp/v2/categories`.

> Complete code, `.env.example`, `pyproject.toml` and `README` in [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) in the guide's repo.

#### Registration in Claude Code

The quickest way is to let Claude Code write the entry, which with the default scope (local) saves it in `~/.claude.json` for the current project only:

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /absolute/path/to/server.py
```

Adding `--scope user` makes the server available in all your projects. Alternatively you can declare it by hand in the `.mcp.json` file at the project root, remembering that this file gets committed and that an absolute path is valid only on your machine:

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

Launch Claude Code, run `/mcp` to check that the `wordpress-publisher` server is connected and shows three tools. Then a typical conversation:

> **You**: I've just finished writing an article on Plan Mode, you'll find it in `articolo-plan-mode.md`. Publish it as a draft in the "Tutorial" category.
>
> **Claude**: I'll read the file first to extract its title and content.
> *[Read articolo-plan-mode.md]*
> I've read the article: 1840 words, title *"Plan Mode: thinking before writing"*. I'll fetch the category IDs to find "Tutorial".
> *[wp_list_categories]*
> The "Tutorial" category has ID **7**. Proceeding with creating the draft.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Draft created. ID **142**, link [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). Do you want me to publish it now, or should it stay a draft for review?
>
> **You**: Leave it as a draft, I need to look over the images again.

#### What happens under the hood

Claude Code has:

1. Read `articolo-plan-mode.md` with its own native Read tool.
2. Understood that it needed the category ID, so it called `wp_list_categories` (an MCP tool).
3. Searched for "Tutorial" among the returned categories and extracted ID 7.
4. Called `wp_create_post` with title, content and categories.
5. Reported the outcome with the preview link.

Everything happens via JSON-RPC between the client (Claude Code) and our Python server running as a local subprocess: no network hop for sensitive data, only the HTTPS requests to the WordPress server, exactly as if the user had made them from a REST client.

A note on the protocol revision: since Claude Code keeps the handshake that predates revision 2026-07-28 with the stdio servers that do not support it ([section 11.2](#112-protocol-architecture)), the example works even with a version of the Python SDK that does not implement the new revision. The `mcp` package implements revision 2026-07-28 from version 2.0 (July 28, 2026, the same day as the specification) and keeps serving the earlier revisions from the same server; the current release as of October 2026 is 2.3 (October 2, 2026). The example uses the 1.x series API (`FastMCP` from `mcp.server.fastmcp`): with `mcp` 2.x the import fails, because `FastMCP` became `MCPServer` in `mcp.server.mcpserver` (verified with 2.3), which is why the example's `pyproject.toml` pins `mcp>=1.0,<2`; the 1.x series is still published and the migration to 2.x is described in the SDK's official guide.

#### Natural extensions

From this skeleton it is easy to grow:

- add `wp_upload_media` to upload images to the media library;
- add `wp_list_drafts` to retrieve existing drafts;
- add `wp_schedule_post` for scheduled publications (`status: "future"` with `date`);
- expose categories and posts as **resources** (URIs `wp://categories`, `wp://posts/{id}`) to give Claude visibility of the catalog without having to invoke a tool every time.

For those coming from the WordPress plugin world: this MCP server is in practice an **AI-side REST client**. Everything your plugin can do via the REST API, your MCP can expose as a tool.

### 11.6 Security and operational considerations

A few points of attention separate an experiment from an MCP server ready for professional use.

**No automatic sandbox.** An MCP server runs as *you*: it has your file system credentials, network access and the tokens you pass it via env, and nothing isolates it from the rest of the system. Practical consequences:

- **Audit the code** before installing third-party MCP servers, especially if obtained from less supervised marketplaces. A malicious server can read your `~/.ssh` or exfiltrate secrets from the env, and even an honest server that fetches external content (web pages, tickets, emails) exposes the session to the risk of prompt injection (see [section 9.6](09-security.md#96-prompt-injection)).
- **Keep your custom MCP servers in repos you control**, not as anonymous npx dependencies.
- **Do not blindly approve the servers of a `.mcp.json`**: in a cloned repository it is the file itself that proposes the servers, and that is why Claude Code asks for confirmation before using them. In `claude -p`, in Agent SDK sessions and in cloud sessions the prompt cannot appear and project servers are loaded without asking: to exclude one you use `disabledMcpjsonServers` in the settings (see [section 11.3](#113-configuring-an-existing-mcp-server)), or `--strict-mcp-config` together with `--mcp-config` to use only the specified servers.
- **Use Application Passwords / API keys with minimal scope**, never the main personal password: you revoke them with one click if needed.

**Permission deny for sensitive tools.** MCP tools flow into Claude Code's permission system (chapter 9). For servers with risky tools (deleting posts, running DELETE queries) it is worth denylisting the destructive tools in `permissions.deny`:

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

The `mcp__<server>__<tool>` pattern lets you target a single tool precisely, while an asterisk in the tool-name part covers a group or the whole server: `mcp__github__get_*` for all read tools, `mcp__wordpress-publisher__*` for all the server's tools. The asterisk is not allowed in the server name, except for the form `mcp__*`, which in a `deny` rule forbids every MCP tool. Mind the semantics: a rule in `deny` blocks the tool without asking anything, while it is the `ask` rule that forces explicit confirmation on every invocation. Rules are evaluated in the order deny, ask, allow: if you want a destructive tool to remain usable but always behind a confirmation, put it in `permissions.ask`; if you want to forbid it altogether, put it in `permissions.deny`.

**Logging and audit.** To understand what your MCP is really up to in production, pair it with a **PostToolUse hook** (chapter 13) that logs every MCP tool invocation in JSON Lines; concrete patterns in [section 13.6](13-hooks.md#136-practical-examples), adapting example B (audit log on Edit/Write) to MCP tools. The effect is full traceability of who (user, model), what (which MCP tool), when and with which arguments.

**Remote MCPs.** Servers reached via Streamable HTTP (hosted servers, shared between teams) add a dimension: latency and network auth. Claude Code supports OAuth 2.0: when a server responds `401` or `403` it flags it in `/mcp`, from which you complete the login in the browser, or you run `claude mcp login <name>` directly from the terminal (with `--no-browser` in an SSH session); tokens are saved and renewed automatically and are revoked with "Clear authentication" in `/mcp` or with `claude mcp logout <name>`. Alternatively you pass a static token with `--header`, in which case a `401` is reported as a failed connection, without falling back to OAuth. For stable team-level integrations a hosted server is preferable; for experimentation and personal integrations local stdio is simpler and more secure by default. The protocol is the same, only the transport changes.

**Centralized control.** Organizations that need to govern which MCP servers can be used have managed configuration (*managed MCP*) at their disposal: a `managed-mcp.json` file distributed by administrators imposes a fixed set of servers, the `managedMcpServers` key of the managed settings provides remote servers to all users alongside their own, and the `allowedMcpServers` and `deniedMcpServers` keys limit which servers can be added. Whoever writes a server can also mark a single tool with `_meta["anthropic/requiresUserInteraction"]: true`, and Claude Code will ask for approval on every call, even in `auto` or `bypassPermissions` mode and even in the presence of `allow` rules.

**When you do NOT need an MCP.** If the task is purely local (reading a file, running a script), Claude Code already has Read/Write/Bash as native tools: writing yourself an MCP to do what Bash already does is overkill. The rule is: **MCP for external services or network protocols; native tools for the local user system**. When in doubt, skills first (chapter 10) or custom slash commands; MCP only when it comes to an external system Claude has to talk to via API.

### 11.7 Managing the cost of MCP servers on context

Every active MCP server contributes to the session context with its tool definitions: name, description, JSON schema of the arguments. By default Claude Code mitigates the problem with *tool search* (described further on), which at startup loads only the tool names and the servers' instructions; the full weight of the definitions reappears, however, whenever tool search is off or unavailable (for example behind a proxy or a third-party gateway, or with `ENABLE_TOOL_SEARCH=false`) and for servers marked `alwaysLoad`. In those cases the weight ranges from a few hundred tokens for simple servers to thousands for servers with many tools or elaborate descriptions, and with ten or so active servers the "MCP tare" can exceed 10,000 tokens per session and compromise the cache prefix (see [§8.10](08-context.md#810-prompt-cache-and-consumption-observability)).

#### Audit with `/context`

The `/context` command shows the "MCP tools" entry in the per-category breakdown. Audit procedure:

1. Run `/mcp` to see the list of active servers and the tools they expose.
2. Run `/context` and read the weight of the MCP entry.
3. Identify the servers not used in this project.
4. Disable them for this project from the `/mcp` panel, which leaves them configured but stops connecting them.

Disabling from `/mcp` is recorded per project in `~/.claude.json`, in the `disabledMcpServers` list; you do not need to edit the file by hand, but it is useful to know what it contains:

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

Servers disabled this way remain visible in `/mcp` as disabled and are re-enabled from the same panel. Since the list is tied to the project path, you can have different sets of active servers from one project to another. Not to be confused with `disabledMcpjsonServers` and `enabledMcpjsonServers`, settings keys that instead govern the approval of servers declared in the project's `.mcp.json` (see [section 11.3](#113-configuring-an-existing-mcp-server)).

**Rule of thumb**: a server you do not use in this project should not be active in this project. Three well-chosen servers weigh less and cache better than ten "just in case" servers.

#### Tool search: on-demand loading of schemas

The mechanism that mitigates the problem at its source is tool search, enabled by default: all MCP tool definitions are deferred, at startup only the tool names and the servers' instructions enter the context, and Claude retrieves a tool's full schema through the `ToolSearch` tool only when it really needs it. It is the same *just-in-time* loading principle seen in [chapter 8](08-context.md#8-context-management): keep only high-signal tokens in the window, retrieving the rest on demand. Tool search requires a model that supports `tool_reference` blocks (from the Claude 4.5 generation onward) and disables itself when `ANTHROPIC_BASE_URL` points to a non-first-party host, because most proxies do not forward those blocks.

The behavior is governed by the `ENABLE_TOOL_SEARCH` environment variable: `false` loads all tools at startup, `auto` goes back to the old threshold mode (tools are deferred only when their definitions reach 10% of the context window) and `auto:N` sets a custom threshold, for example `auto:5`. For the few servers whose tools you always want immediately available there is the `alwaysLoad` field, valid for every server type:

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

A server with `alwaysLoad: true` loads all its tools into context at startup, regardless of `ENABLE_TOOL_SEARCH`, and makes the session startup wait until the tools are available (up to the 5-second connection timeout); whoever writes a server can get the same effect on a single tool with `"anthropic/alwaysLoad": true` in its `_meta`. It should be used sparingly, because every tool loaded in advance takes up context. For server authors there is one more piece of advice: with tool search the server's instructions become the text Claude uses to decide when to search for its tools, and Claude Code truncates server instructions and the descriptions of tools loaded upfront at 4,096 characters (16,384 for the descriptions of tools loaded through tool search; up to v2.1.295 the limit was 2,048 characters for all of them), so it is worth putting the essential information at the top.

---

> ← [10. Skills: the extension mechanism](10-skills.md) | [Index](README.md) | [12. Subagents: orchestrating specialized work](12-subagents.md) →
