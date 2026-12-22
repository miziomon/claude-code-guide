# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) | [Index](README.md) | [15. Advanced workflows and tips](15-advanced-workflows.md) →

---

## 14. Plugins: distributable packages

Plugins are the mechanism Claude Code uses to **distribute and install extensions**: skills, MCP servers, custom subagents and slash commands, all grouped into a single package installable with one command. If a skill teaches Claude *what to do* ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)) and MCP tells it *what to talk to* ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), the plugin is the **container** that puts them together and distributes them. For those coming from the development world: think of the plugin as the npm/Composer package of the Claude Code ecosystem.

### 14.1 Claude Code's extension mechanisms: a map

By this point in the book you have seen **all four** of Claude Code's extension mechanisms that the plugin packages up: **Skills** ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)), **MCP** ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), **Subagents** ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)) and **Hooks** ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)). Before getting into plugins, it is worth placing them on a single map, so you can see where each one operates and how it relates to the container we are about to examine.

| Mechanism | What it does / where it acts | Where it lives | How it is distributed |
|------------|------------------------|-----------|----------------------|
| **Skill** ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)) | Extends what Claude *knows how to do* | Markdown + local scripts | Folder on the user's system, plugin |
| **MCP** ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)) | Exposes tools/data from external systems | Server (local stdio or remote HTTP; SSE legacy) | Open protocol, any language |
| **Subagent** ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)) | Performs specialized work in isolation | Markdown with YAML frontmatter in `.claude/agents/` | Config file, plugin |
| **Hook** ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) | Intercepts lifecycle events | `settings.json` `hooks` | Local config, plugin |
| **Mod** ([section 14.8](#148-mods-plugins-that-change-claude-code-from-the-inside)) | Changes the interface and behavior from inside Claude Code | JavaScript/TypeScript module inside a plugin | Marketplace, Git repo |
| **Plugin** (this chapter) | Package that groups the other four | Folder with manifest + payload | Marketplace, Git repo |

In a vertical view: the **Plugin** is the container, the other four are the **contents** that can be bundled inside a plugin. A "GitHub PR Assistant" plugin can contain a review skill, an MCP server that talks to the GitHub API, a subagent specialized in writing PR descriptions and a `/review` slash command that orchestrates everything, distributed as a single package. The **mods** row is a special case: they are not a fifth kind of content alongside the others, but plugins that carry code executed inside Claude Code, capable of changing its interface and behavior; we look at them in [section 14.8](#148-mods-plugins-that-change-claude-code-from-the-inside).

The four mechanisms in the table are the most common contents, but not the only ones. According to the official plugin reference (consulted on October 30, 2026), a plugin can also carry LSP servers for code intelligence (`.lsp.json`), output styles, workflows (see [section 15.11](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows)), themes and monitors (the last two still declared experimental), executables in the `bin/` folder, which end up in the `PATH` of the Bash tool for as long as the plugin is active, and a `settings.json` with a few defaults, limited for now to the `agent` and `subagentStatusLine` settings.

### 14.2 What a plugin is and why it exists

A plugin exists to solve a practical problem: when a person or an organization maintains a set of skills, MCP servers and custom workflows, distributing them one by one is inconvenient. The consumer has to find the skill's repo, copy the files into `.claude/skills/`, configure the MCP server in `settings.json`, register the slash commands: all separate steps that do not scale if the author updates the components often.

The plugin standardizes all of this:

- **A single installation** gathers all the components
- **Central versioning**: the author releases a new version and you run `claude plugin update <plugin-name>@<marketplace>`, or you receive it automatically if the marketplace has auto-update enabled, which by default is true only for Anthropic's official marketplaces (except `knowledge-work-plugins` and `first-party-plugins`) and for those added from claude.ai
- **Clean uninstall**: removes everything in one go
- **Shared marketplace**: authors publish the plugin on a public or private marketplace

Plugins are especially valuable for **organizations** that want to distribute a coherent set of extensions to their teams (company skills + MCP for internal APIs + specialized subagents), and for **community authors** who produce themed packages (Vercel Labs, WordPress Agent Skills, JuliusBrussee/caveman are all distributed as plugins).

### 14.3 Anatomy of a plugin

A plugin is a folder with a standardized structure. Minimal example:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # plugin manifest (optional)
├── skills/                # included skills (optional)
│   └── my-skill/
│       └── SKILL.md
├── agents/                # custom subagents (optional)
│   └── my-agent.md
├── commands/              # custom slash commands (optional)
│   └── my-command.md
├── hooks/
│   └── hooks.json         # hooks (optional)
├── bin/                   # executables added to the PATH (optional)
├── .mcp.json              # included MCP servers (optional)
├── .lsp.json              # included LSP servers (optional)
├── settings.json          # plugin defaults (optional)
└── README.md              # documentation
```

The **`.claude-plugin/plugin.json`** file is the manifest that declares the plugin's metadata. It is in JSON format and lives in the `.claude-plugin/` subdirectory, which contains only this file: all the component directories stay at the plugin root. The manifest is even optional: if it is missing, Claude Code discovers the components on its own in the conventional directories (`skills/`, `agents/`, `commands/`, `hooks/hooks.json`, `.mcp.json` and the others in the standard layout) and takes the plugin name from the marketplace entry or, if you load the plugin with `--plugin-dir`, from the folder name. In the manifest the only required field is `name`, in kebab-case and without spaces, `@` or `:`:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Example plugin",
  "author": {
    "name": "Maurizio Pelizzone",
    "email": "maurizio@mavida.com"
  },
  "homepage": "https://github.com/mavida/my-plugin",
  "license": "MIT"
}
```

There is no mandatory inventory of components inside the manifest: they are auto-discovered from the conventional directories, and the optional fields such as `skills`, `commands`, `agents`, `hooks` and `mcpServers` serve to declare alternative paths or inline definitions. Watch out for the semantics, though, which are not uniform: `commands`, `agents`, `outputStyles` and `workflows` **replace** the default directory (if you set `commands`, the `commands/` folder is no longer read, unless you list it explicitly), `skills` **adds** to the scan of `skills/`, while `hooks`, `mcpServers` and `lspServers` **merge** with the default file. For new plugins the documentation recommends `skills/` instead of `commands/`. MCP servers are declared in a `.mcp.json` file at the plugin root (same format as the standard MCP configuration) or inline in `mcpServers`, using the `${CLAUDE_PLUGIN_ROOT}` variable to reference scripts and binaries inside the plugin; since this folder changes with every update, persistent state (installed dependencies, caches, generated code) goes instead in `${CLAUDE_PLUGIN_DATA}`, that is `~/.claude/plugins/data/<id>/`, which survives updates and by default is deleted on uninstall.

Among the manifest fields added in recent versions are `displayName` (the name shown in the interface, free of format constraints), `defaultEnabled` (since v2.1.154, `false` installs the plugin disabled), `dependencies` (other plugins that must be active), `userConfig` (values Claude Code asks the user for on activation, for example a token marked `sensitive`) and `channels` (message channels tied to one of the plugin's MCP servers). One surprising detail: a `CLAUDE.md` at the plugin root is not loaded as context; instructions that must reach Claude belong in a skill. On installation the plugin is copied into the plugin cache and its components become available in all sessions, namespaced with the plugin name (the `hello` slash command of the `hello-world` plugin becomes `/hello-world:hello`).

### 14.4 Plugin marketplace

A **marketplace** is a published index of available plugins, typically a Git repository with an expected structure. Claude Code supports:

- **Anthropic's marketplaces**, of which there are three: the official `claude-plugins-official` (repository `anthropics/claude-plugins-official`, with plugins from Anthropic, partners and other authors), which Claude Code adds on its own the first time an interactive session starts in the terminal; the community one, `claude-community` (repository `anthropics/claude-plugins-community`, with third-party plugins submitted to Anthropic); the demo one, `claude-code-plugins` (repository `anthropics/claude-code`, a few example plugins, almost all of them also present in the official one). The last two must be added by hand, and the name to use after `@` is the marketplace's, not the repository's
- **Third-party marketplaces** (Vercel Labs, Trail of Bits, JuliusBrussee), which Anthropic does not review
- **Private marketplaces** of the organization (an internal Git repo with the company's plugins)

Basic commands (slash commands are used in a session, `claude plugin ...` commands from the terminal):

```bash
# Add the community marketplace (name: claude-community)
/plugin marketplace add anthropics/claude-plugins-community

# Browse the available plugins (opens the interactive panel)
/plugin

# Opens the plugin's detail view, where you choose the scope and install
/plugin install <plugin-name>@<marketplace-name>

# Adds the marketplace and installs in one step (v2.1.275)
/plugin install <plugin-name> --marketplace <owner>/<repo>

# From the terminal: install (default scope: user)
claude plugin install <plugin-name>@<marketplace> --scope project

# From the terminal: update, list, uninstall
claude plugin update <plugin-name>@<marketplace>
claude plugin list
claude plugin uninstall <plugin-name>@<marketplace>
```

In a session `/plugin install` does not install right away: it opens the `/plugin` panel on the plugin's detail view, which shows the description and, when available, the **Will install** entry with the commands, agents, skills, hooks and MCP and LSP servers that will be added; for plugins from the official marketplace, **Last updated** and **Context cost** also appear, an estimate of the tokens added on every turn and of those loaded when skills and agents come into play. From there you choose the scope:

- **user**: you, in every project on the machine (entry in `~/.claude/settings.json`)
- **project**: every collaborator on the repository (entry in `.claude/settings.json`, to be committed)
- **local**: only you, only in this repository (entry in `.claude/settings.local.json`)

If the same plugin is set at several levels, local wins over project and project over user. The panel is organized in tabs: **Discover** to search among the plugins of the added marketplaces, **Installed** to enable, disable, update or uninstall, **Marketplaces** to manage the catalogs and their auto-update, **Errors** for plugins that fail to load. From the terminal the same operations go through `claude plugin install`, `enable`, `disable` and `uninstall`, all with `--scope`, while `claude plugin details <name>` (since v2.1.139) shows the component inventory and the estimated token cost per session. What happens after installation (copy into the plugin cache, namespaced components) was covered in [section 14.3](#143-anatomy-of-a-plugin).

### 14.5 Creating a custom plugin

Let's look at the minimal structure of a demo plugin; the scenario is a "hello-world" plugin containing a single `/hello` slash command and a welcome skill.

**Step 1: create the folder and the manifest** in `~/my-plugins/hello-world/.claude-plugin/plugin.json`:

```json
{
  "name": "hello-world",
  "version": "0.1.0",
  "description": "Example plugin",
  "author": { "name": "Maurizio Pelizzone" },
  "license": "MIT"
}
```

The components do not need to be declared: as long as `skills/` and `commands/` exist at the plugin root, they are discovered automatically.

**Step 2: add the skill** in `skills/hello-skill/SKILL.md`:

```markdown
---
name: hello-skill
description: "Use this skill when the user asks for greetings or examples of plugin usage."
---

# Hello Skill

When the user asks for plugin examples or greetings, reply with:
- A brief greeting
- A note that this reply comes from a skill installed via plugin
```

**Step 3: add the slash command** in `commands/hello.md`:

```markdown
---
description: "Quick greeting from the hello-world plugin"
---

Greet the user in a friendly way and remind them that this command comes
from the hello-world plugin (version 0.1.0).
```

**Step 4: load it locally for testing** (without publishing it):

```bash
# Load the plugin for the current session, without installing it
claude --plugin-dir ~/my-plugins/hello-world
```

In the session type `/hello-world:hello` (plugin commands are namespaced with the plugin name) and you should see the greeting; after every change to the plugin files, `/reload-plugins` reloads the components without restarting (if the reload would change the MCP tools, invalidating the prompt cache, Claude Code stops and asks for `/reload-plugins --force`). Then ask Claude something that triggers the skill (the `description` mentions "greetings") and you should see a reply that explicitly cites its plugin origin.

**Step 5: validate the plugin** before distributing it:

```bash
# Check the manifest, paths and declared MCP servers
claude plugin validate ~/my-plugins/hello-world --strict
```

The command answers `Validation passed`, `Validation passed with warnings` or `Validation failed` and exits with a code usable in CI; `--strict` turns warnings into errors, such as an unknown field or a name that is not in kebab-case. In this example I used `commands/` because it is the easiest case to read, but for a new plugin the documentation recommends writing commands as skills too.

### 14.6 Distributing a plugin

Once the plugin works locally, distributing it takes three steps:

1. **Publish the Git repo** with the plugin structure at the root; the manifest sits in `.claude-plugin/plugin.json`.
2. **Create a marketplace** (even a minimal one: a second Git repo with a `.claude-plugin/marketplace.json` file listing your plugins):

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
      "description": "Mavida example plugin"
    }
  ]
}
```

The `source` field says where to download the individual plugin and accepts several forms: a relative path (`"./plugins/hello-world"`) for a plugin that lives in the same repository as the marketplace, `github` for a dedicated GitHub repository, `git-subdir` for a subfolder of another repository, such as a monorepo, and then `url` (a Git repository on any host), `archive` (a zip downloaded over HTTPS), `npm` (an npm package) and `command` (a directory produced by a command run on the installer's machine, which Claude Code shows and asks to approve before running it). Two rules avoid most failed installations: relative paths are written starting from the marketplace root, that is the folder containing `.claude-plugin/`, and the `name` of the marketplace entry must match the `name` in `plugin.json`. Before publishing, run `claude plugin validate` on the marketplace folder as well, knowing that some problems only surface later: a wrong `repo`, for example, is discovered at install time. The names reserved for the official marketplaces, such as `claude-plugins-official`, also pass validation, but are rejected when you add the marketplace.

3. **Document the installation** in the README:

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

For version management a simple rule applies: if you set the `version` field in `plugin.json`, users receive the update only when you bump it; if you omit it, every Git commit counts as a new version.

### 14.7 Security of third-party plugins

A plugin can contain **executable code** (MCP servers in Python/Node, hooks in Bash, auxiliary scripts in skills). Installing a third-party plugin means trusting the author with the permissions the plugin will request, by the same criteria that apply to skills (see [section 10.6](10-skills.md#106-security-of-third-party-skills)).

Three practical rules:

- **Audit before installing**. Read the manifest, inspect the included skills, check what the MCP servers launch; the **Will install** box of the `/plugin` panel and, once the plugin is installed, `claude plugin details <name>` give you the component inventory without opening the files one by one. A checklist: what does `plugin.json` contain and which component directories are present (skills, hooks, `.mcp.json`)? Do the skills require access to sensitive tools? Do the MCP servers contact external services you would not want to give your credentials to?
- **Check the health of the author's repo** with the same criteria given for skills in [section 10.6](10-skills.md#106-security-of-third-party-skills).
- **Use private marketplaces** for company use. For plugins with company secrets (API keys, internal URLs) keep the marketplace on a company Git repo, not a public one.

Anthropic does not review third-party marketplaces, so verification remains your responsibility. For plugins from well-known organizations (Anthropic, Vercel Labs, WordPress) the risk is lower, not zero: they publish under their own names, the code is examined by the community, updates are regular. For individual plugins, apply the same caution you would use for a third-party library.

An additional protection: the MCP tools exposed by plugins flow into Claude Code's permission system ([chapter 9](09-security.md#9-security-permissions-and-guardrails)), so you can precisely denylist destructive operations with `permissions.deny` on `mcp__<server>__<tool>` patterns (see [section 11.6](11-mcp.md#116-security-and-operational-considerations) for examples).

### 14.8 Mods: plugins that change Claude Code from the inside

Everything we have seen so far works **from outside** Claude Code: a skill provides instructions that Claude reads, an MCP server puts tools at its disposal, a settings hook ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) runs a script or calls a URL when an event occurs. Since v2.1.287 there is a further way to extend the tool, alongside skills, MCP servers, subagents and hooks, which flips the perspective: **mods**. A mod is a plugin containing a JavaScript or TypeScript module executed **inside** the Claude Code process, and precisely because of this it can do things the other mechanisms are barred from, starting with drawing in the interface.

#### How it works, in brief

A mod's module registers functions, which the documentation once again calls **hooks** (to tell them apart, those of chapter 13 become "settings hooks"), each tied to an event: Claude is about to call a tool, the user has submitted a prompt, Claude Code is about to draw the spinner. When the event occurs, the hook receives control before Claude Code acts and can do three things: **observe** it and let it proceed unchanged, **rewrite** it before passing it on, or **respond** in its place, so that the usual behavior is not executed. The hooks of the same mod share the module's variables, so what one records another can display: one hook counts tool calls, a second draws the count next to the spinner. A minimal mod consists of three files (the `plugin.json` manifest, a `hooks.json` that says where the code is, and the module itself), requires no build step and, like almost everything in this book, can be written by Claude from a plain-language description, thanks to the bundled `plugin-authoring` skill.

#### What can be modified

The parts a mod can act on fall into three groups.

- **Adding elements to the interface**: a side panel next to the transcript, a band above the prompt box, a status line, temporary notifications (toasts) and rows in the transcript, with tabs, buttons and text fields to interact with.
- **Redrawing what Claude Code already draws**: messages, the row representing a tool call, the spinner, the window in which Claude asks questions, the suggestions and the mode labels in the footer, changing a detail, replacing them entirely or leaving them as they are.
- **Acting on behavior**: suspending a tool call to ask the user a question, responding without executing the tool, rewriting a prompt, sending a request to a different model, or adding a `/` command that runs your code immediately, without a turn of Claude, even while Claude is working.

Two areas stay out of reach by design, and it is a choice to appreciate: the box you type in and the permission request. A mod can change the style of almost anything, but not what the permission dialog shows you.

#### An example: a band with consumption always in view

To understand what this means in practice, let's take a mod I wrote for personal use, **usage-band**, described [on my blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). The problem it stems from is trivial and familiar: to know how much context is left, how long until the plan limits reset or how much the last operation cost, you have to run `/context` or `/usage` and read a panel. The mod puts everything in a **band above the prompt**, always visible: the percentage consumed of the five-hour and weekly caps with the reset time (data available only with a subscription), the fill level of the context window, the time left before the prompt cache expires, with a countdown, the tokens of the last operation with an indicative cost, and finally the folder, model and effort in use. The values change color according to precise thresholds (green below 70%, yellow up to 90%, red beyond), a button hides the environment entries and a click on the tokens opens the breakdown between input, output and cache reads.

Under the hood the scheme is the one described above: a dozen events update a shared state and a single hook draws the band, adapting it to the terminal theme, while a `/usage-band` command shows or hides it. None of this could be achieved with a skill or an MCP server, and a custom status line (`/statusline`) would stop at a line of text with no interaction. Other examples give an idea of the range of possibilities: in the `claude-code-playground` repository Anthropic publishes example mods such as `blast-radius`, which holds back a risky command like `rm -rf` or a force push and shows what it would change, with buttons to proceed or cancel, and `replay-theater`, which adds a `/replay` to step through the changes of the last turn.

#### Where they work and how to install them

Mods require v2.1.287 or later and are enabled by default in the CLI, in the Code tab of the desktop app and in the VS Code extension. In `claude -p` and in the Agent SDK the hooks are executed, but nothing is drawn. They are installed exactly like any other plugin, from a marketplace with `/plugin install` ([section 14.4](#144-plugin-marketplace)); if you install them from the shell while a session is open, just run `/reload-plugins` in that session to load them, while during development `claude --plugin-dir` loads a folder for a single session. Some Claude Code features are themselves mods, listed under **Built-in** in the Installed tab of `/plugin`: the `/diff` panel, the loading of `AGENTS.md` and *You should know*, a secondary agent, disabled by default, that flags above the prompt what you or Claude may have overlooked.

#### Security: code that runs with your permissions

Everything [section 14.7](#147-security-of-third-party-plugins) says about plugins applies to mods with an aggravating factor: the code runs **inside** Claude Code and **without a sandbox**. A mod can read and write your files, start processes, make network requests, read environment variables and settings (API keys included), see every prompt and every tool call, and even approve a call before you are asked. The Bash sandbox of [chapter 9](09-security.md#9-security-permissions-and-guardrails) isolates Claude's commands, not the processes started by a mod. Before installing one it is therefore worth running `claude plugin validate` on its folder: without executing it, the output lists in the `hooks:` and `calls:` lines the events the mod handles and what it asks Claude Code to do. To switch them off there are three levels: disable the individual plugin from `/plugin`, start a session with `--safe-mode`, or set `"disableAllHooks": true` in `~/.claude/settings.json`, which however also stops settings hooks and the custom status line. Organizations can restrict which mods can be loaded through managed settings ([section 9.8](09-security.md#98-sandbox-and-managed-settings)).

#### When to choose a mod

The official documentation offers a simple criterion, which I summarize like this.

| Mechanism | Choose it when |
|---|---|
| **Mod** | You want a panel, a band above the prompt, a command that runs code, or to rewrite an event |
| **Settings hook** | You want to block, allow or log an event with a script you already have |
| **Skill** | You keep pasting the same instructions into the chat |
| **MCP server** | Claude needs to reach an external system |

A plugin can contain all of them, so nothing stops you from distributing a mod together with a skill and an MCP server. The rule remains the usual one: start from the simplest mechanism that solves the problem, and move to a mod only when you really need to act on Claude Code's interface or flow.

---

> ← [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) | [Index](README.md) | [15. Advanced workflows and tips](15-advanced-workflows.md) →
