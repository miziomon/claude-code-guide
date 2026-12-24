# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) | [Index](README.md) | [15. Advanced workflows and tips](15-advanced-workflows.md) →

---

## 14. Plugins: distributable packages

A **plugin** gathers skills, MCP servers, subagents, hooks and slash commands into a package that installs with one command. The skill teaches Claude *what to do* ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)), MCP tells it *what to talk to* ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)), the plugin puts them together and distributes them. If you have a development background, think of an npm or Composer package.

### 14.1 Claude Code's extension mechanisms: a map

You have already seen the four mechanisms a plugin can contain. The table compares them and adds mods, which are a particular kind of plugin.

| Mechanism | What it does / where it acts | Where it lives | How it is distributed |
|------------|------------------------|-----------|----------------------|
| **Skill** ([chapter 10](10-skills.md#10-skills-the-extension-mechanism)) | Extends what Claude *knows how to do* | Markdown + local scripts | Folder on the user's system, plugin |
| **MCP** ([chapter 11](11-mcp.md#11-mcp-integrating-external-services)) | Exposes tools/data from external systems | Server (local stdio or remote HTTP; SSE legacy) | Open protocol, any language |
| **Subagent** ([chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)) | Performs specialized work in isolation | Markdown with YAML frontmatter in `.claude/agents/` | Config file, plugin |
| **Hook** ([chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)) | Intercepts lifecycle events | `settings.json` `hooks` | Local config, plugin |
| **Mod** ([section 14.8](#148-mods-plugins-that-change-claude-code-from-the-inside)) | Changes the interface and behavior from inside Claude Code | JavaScript/TypeScript module inside a plugin | Marketplace, Git repo |
| **Plugin** (this chapter) | Package that groups the others | Folder with manifest + payload | Marketplace, Git repo |

A "GitHub PR Assistant" plugin, for example, can contain a review skill, an MCP server that talks to the GitHub API, a subagent that writes PR descriptions and a skill that coordinates everything.

According to the official reference (as of December 22, 2026), a plugin can also contain:

- LSP servers for code intelligence (`.lsp.json`);
- output styles and workflows (see [section 15.11](15-advanced-workflows.md#1511-large-scale-orchestration-dynamic-workflows));
- themes and monitors, still experimental;
- executables in the `bin/` folder, which end up in the `PATH` of the Bash tool as long as the plugin is active.

In some plugins you will also find a `settings.json` with the `agent` setting: it is deprecated, so don't use it in new ones.

### 14.2 What a plugin is and why it exists

Without plugins, distributing a set of skills, MCP servers and commands is inconvenient. Whoever receives it has to find the repo, copy the files into `.claude/skills/`, configure the MCP server and register the slash commands. And they have to do it all again at every update.

The plugin solves it like this:

- **A single installation** for all the components
- **Central versioning**: the author releases a version and you run `claude plugin update <plugin-name>@<marketplace>`. If the marketplace has auto-update enabled, you receive it automatically. By default it is enabled for Anthropic's official marketplaces (except `knowledge-work-plugins` and `first-party-plugins`) and for those added from claude.ai
- **Clean uninstall**: removes everything in one go
- **Shared marketplace**, public or private

Plugins are mostly useful to companies that want to give their teams the same extensions, and to community authors. JuliusBrussee/caveman and the Trail of Bits skills, for example, are distributed this way.

### 14.3 Anatomy of a plugin

A plugin is a folder with a standard structure:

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
├── bin/                   # executables in the PATH (optional)
├── .mcp.json              # included MCP servers (optional)
├── .lsp.json              # included LSP servers (optional)
└── README.md              # documentation
```

The **manifest** is the `.claude-plugin/plugin.json` file. The `.claude-plugin/` subdirectory contains only this file: the components all sit at the plugin root. The manifest is optional. If it is missing, Claude Code finds the components on its own in the standard directories and takes the name from the marketplace entry or, with `--plugin-dir`, from the folder. The only required field is `name`, in kebab-case and without spaces, `@` or `:`.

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

You don't have to list the components in the manifest. The `skills`, `commands`, `agents`, `hooks` and `mcpServers` fields are only for different paths or inline definitions. Their effect varies from field to field:

- `commands`, `agents`, `outputStyles` and `workflows` **replace** the default directory: if you set `commands`, the `commands/` folder is no longer read, unless you list it;
- `skills` is added to the scan of `skills/`;
- `hooks`, `mcpServers` and `lspServers` are merged with the default file.

For new plugins the documentation recommends `skills/` instead of `commands/`. MCP servers are declared in `.mcp.json` at the root, in the standard format, or in `mcpServers`.

For paths, use two variables. `${CLAUDE_PLUGIN_ROOT}` points to the plugin folder, which changes at every update. `${CLAUDE_PLUGIN_DATA}` points to `~/.claude/plugins/data/<id>/`: put installed dependencies, caches and generated code there. This folder survives updates and by default is deleted on uninstall.

The manifest accepts other useful fields:

- `displayName`: the name shown in the interface, with no format constraints;
- `defaultEnabled`: with `false` the plugin installs turned off (as of v2.1.154);
- `dependencies`: other plugins that must be active;
- `userConfig`: values the user is asked for on activation, for example a token marked `sensitive`;
- `channels`: message channels tied to one of the plugin's MCP servers.

A `CLAUDE.md` at the plugin root is not loaded: instructions for Claude go in a skill. On installation the plugin is copied into a cache and its components take its name as a prefix. The `hello` command of the `hello-world` plugin becomes `/hello-world:hello`.

### 14.4 Plugin marketplace

A **marketplace** is an index of plugins, usually a Git repository with an expected structure. There are three types:

- **Anthropic's**: the official one is `claude-plugins-official` (repository `anthropics/claude-plugins-official`), with plugins from Anthropic, partners and other authors. Claude Code adds it on its own the first time an interactive session starts in the terminal. Others, on specific themes, are added by hand, such as `anthropics/skills`. The old `claude-community` and `claude-code-plugins` are deprecated: if a tutorial asks you to add them, look for the plugin in the official one
- **Third-party** (Trail of Bits, JuliusBrussee): Anthropic does not review them
- **Private**: an internal Git repo with the company's plugins

After `@` you write the name of the marketplace, not of the repository. Slash commands are used in a session, `claude plugin ...` commands from the terminal:

```bash
# Add a third-party marketplace (name: trailofbits)
/plugin marketplace add trailofbits/skills

# Browse the available plugins (opens the interactive panel)
/plugin

# Opens the plugin's detail view, where you choose the scope and install
/plugin install <plugin-name>

# Installs right away at user scope, without confirmation
/plugin install <plugin-name>@<marketplace-name>

# Adds the marketplace and installs, without confirmation
/plugin install <plugin-name> --marketplace <owner>/<repo>

# Installs from a Git repository, without confirmation
/plugin install <owner>/<repo>

# From the terminal: install (default scope: user)
claude plugin install <plugin-name>@<marketplace> --scope project

# From the terminal: update, list, uninstall
claude plugin update <plugin-name>@<marketplace>
claude plugin list
claude plugin uninstall <plugin-name>@<marketplace>
```

Pay attention to the form of the command. With `<plugin-name>@<marketplace-name>`, typed in a session in the terminal, the plugin installs right away at user scope (v2.1.339). The same goes for a repository address (v2.1.337). There is no confirmation: you have to do your checking first ([section 14.7](#147-security-of-third-party-plugins)).

To see what you are installing, type only the plugin name or choose it from the `/plugin` panel. The detail view shows the description and, when available, the **Will install** entry with the commands, agents, skills, hooks and servers that will be added. For plugins from the official marketplace you also find **Last updated** and **Context cost**. The latter estimates the tokens added on every turn and those loaded when skills and agents come into play. From there you choose the scope:

- **user**: you, in every project on the machine (entry in `~/.claude/settings.json`)
- **project**: all the repository's collaborators (entry in `.claude/settings.json`, which must be committed). The entry enables the plugin but does not download it. Each collaborator has to run `claude plugin install <plugin-name>@<marketplace> --scope project` in their own copy, otherwise the plugin shows up among the errors
- **local**: only you, only in this repository (entry in `.claude/settings.local.json`)

If the same plugin is set at several levels, local wins over project and project over user. The panel's tabs:

- **Discover**: searches the plugins of the added marketplaces;
- **Installed**: enables, disables, updates or uninstalls;
- **Marketplaces**: manages the catalogs and their auto-update;
- **Built-in**: lists the plugins built into Claude Code;
- **Errors**: shows the plugins that fail to load.

From the terminal you use `claude plugin install`, `enable`, `disable` and `uninstall`, all with `--scope`. With `claude plugin details <name>` you see the components and the estimated token cost per session.

### 14.5 Creating a custom plugin

Let's build a "hello-world" plugin with a `/hello` slash command and a welcome skill.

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

The components do not need to be declared: it is enough for `skills/` and `commands/` to exist at the plugin root.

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

In the session, type `/hello-world:hello` and you should see the greeting. Then ask Claude something that triggers the skill (the `description` mentions "greetings"): the reply should mention the plugin.

After every change to the files, `/reload-plugins` reloads the components without restarting. If the reload would invalidate the prompt cache, Claude Code stops and asks for `/reload-plugins --force`.

**Step 5: validate the plugin** before distributing it:

```bash
# Check the manifest, paths and declared MCP servers
claude plugin validate ~/my-plugins/hello-world --strict
```

The command answers `Validation passed`, `Validation passed with warnings` or `Validation failed`, and exits with a code you can use in CI. With `--strict`, warnings become errors, for example an unknown field or a name that is not in kebab-case. Here I used `commands/` because it is easier to read; in a new plugin, write commands as skills too.

### 14.6 Distributing a plugin

When the plugin works locally, there are three steps:

1. **Publish the Git repo** with the plugin structure at the root and the manifest in `.claude-plugin/plugin.json`.
2. **Create a marketplace**. All you need is a second Git repo with a `.claude-plugin/marketplace.json` file that lists your plugins:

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

3. **Document the installation** in the README:

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

The `source` field says where to download the plugin from. It accepts several forms:

- a relative path (`"./plugins/hello-world"`), if the plugin lives in the same repository as the marketplace;
- `github`, for a dedicated GitHub repository;
- `git-subdir`, for a subfolder of another repository, such as a monorepo;
- `url`, for a Git repository on any host;
- `archive`, for a zip downloaded over HTTPS;
- `npm`, for an npm package;
- `command`, for a directory produced by a command run on the installer's machine. `claude plugin install` shows the command and has you accept it; `/plugin install` typed in a session can run it without asking.

Two rules prevent almost all failed installations. Relative paths start from the marketplace root, that is, the folder that contains `.claude-plugin/`. The `name` of the marketplace entry must match the one in `plugin.json`.

Before publishing, run `claude plugin validate` on the marketplace folder as well. Some problems only surface later: a wrong `repo` is discovered at install time. Reserved names, such as `claude-plugins-official`, pass validation but are rejected when you add the marketplace.

As for versions, if you set `version` in `plugin.json`, users receive the update only when you bump it. If you omit it, every Git commit counts as a new version. Bump it when you change the catalog entry too: almost all of those changes reach users only with a new version or a reinstall.

Two `plugin.json` fields help if you distribute internal plugins. `engines["claude-code"]` declares the compatible versions of Claude Code (as of v2.1.323). `optionalDependencies` lists plugins that install together with yours but can be disabled on their own (as of v2.1.331).

### 14.7 Security of third-party plugins

A plugin can contain **executable code**: MCP servers, hooks in Bash, scripts in skills. Installing it means trusting the author, by the same criteria that apply to skills ([section 10.6](10-skills.md#106-security-of-third-party-skills)).

Three practical rules:

- **Check before installing**. The **Will install** box lists the components, but does not say what a hook runs. Clone the repository and read `hooks/hooks.json`, `.mcp.json` and the `bin/` folder. Then run `claude --plugin-dir <folder> plugin details <name>`, which lists the components without installing anything. Ask yourself whether the skills want sensitive tools and whether the MCP servers contact services you would not give your credentials to.
- **Check the health of the author's repo**, as for skills.
- **Use private marketplaces** at your company. If a plugin contains API keys or internal URLs, keep the marketplace on a company Git repo.

Anthropic does not review third-party marketplaces, so the checking is up to you. With well-known organizations (Anthropic, Trail of Bits) the risk is lower, not zero. With plugins from individual authors, use the caution you would with an unknown library.

The MCP tools of plugins go through the permission system ([chapter 9](09-security.md#9-security-permissions-and-guardrails)). So you can forbid destructive operations with `permissions.deny` and the pattern `mcp__plugin_<plugin>_<server>__<tool>`: the server name is preceded by the plugin's. The examples are in [section 11.6](11-mcp.md#116-security-and-operational-considerations).

### 14.8 Mods: plugins that change Claude Code from the inside

Skills, MCP servers and hooks work **from the outside**: they give Claude instructions or tools, or they launch a script when an event occurs. A **mod** is a plugin with a JavaScript or TypeScript module executed inside the Claude Code process (as of v2.1.287). That lets it do things the others cannot, starting with drawing in the interface.

#### How it works, in brief

The module registers functions, each tied to an event: Claude is about to call a tool, the user has submitted a prompt, the spinner is about to appear. The documentation still calls them **hooks**; those of [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle) become "settings hooks".

The hook receives the event before Claude Code acts and can do three things:

- **observe** it and let it proceed;
- **rewrite** it before passing it on;
- **respond** in its place, so that the usual behavior does not start.

The hooks of the same mod share variables. One counts tool calls, another draws the count next to the spinner.

A minimal mod has three files: the `plugin.json` manifest, a `hooks.json` that says where the code is, and the module. No build is needed. You can have Claude write it by describing it in words, thanks to the bundled skill `plugin-authoring`. You run the tests with `claude plugin test`: they run without a session and without a network, so they work in CI.

#### What can be modified

A mod can act in three ways:

- **Adding elements to the interface**: a panel next to the transcript, a band above the prompt box, a status line, temporary notifications (toasts), with tabs, buttons and text fields.
- **Redrawing what Claude Code already draws**: messages, the row of a tool call, the spinner, the window in which Claude asks questions, the suggestions and labels in the footer.
- **Acting on behavior**: suspending a tool call to ask you a question, responding without executing it, rewriting a prompt, sending a request to a different model. It can also add a `/` command that runs your code immediately, even while Claude is working.

Two areas are more protected: the box you type in and the permission request. As of v2.1.333 a mod can draw an explanation **above** the request, but it cannot change what the dialog shows you. In the box it can change the placeholder text and intercept keys, Enter included, but not redraw it.

#### An example: a band with usage always in view

For personal use I wrote **usage-band**, a mod I describe [on my blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). To find out how much context is left or how long until the limits reset, you have to run `/context` or `/usage` and read a panel. The mod puts everything in a band above the prompt:

- the percentage consumed of the five-hour and weekly caps, with the reset time (only with a subscription);
- how full the context window is;
- the countdown of the prompt cache;
- the tokens of the last operation, with an indicative cost;
- the folder, model and effort in use.

The values are green below 70%, yellow up to 90%, red beyond. A click on the tokens opens the breakdown between input, output and cache reads. Behind it are a dozen events that update a shared state and a single hook that draws the band. The `/usage-band` command shows or hides it. A custom status line (`/statusline`) would stop at a line of text with no interaction.

Anthropic publishes other examples in the `claude-code-playground` repository. `blast-radius` holds back a risky command, such as `rm -rf` or a force push, and shows what it would change, with buttons to proceed or cancel. `replay-theater` adds a `/replay` to step through the changes of the last turn.

#### Where they work and how to install them

Mods are enabled by default in the CLI, in the Code tab of the desktop app and in the VS Code extension. In `claude -p` and in the Agent SDK the hooks run, but they draw nothing.

You install them like any other plugin, from a marketplace ([section 14.4](#144-plugin-marketplace)). If you install them from the shell with a session open, as of v2.1.339 the session loads them on its own; if they don't appear, run `/reload-plugins`. During development, `claude --plugin-dir` loads a folder for a single session.

Some Claude Code features are themselves mods, listed in the **Built-in** tab of `/plugin`. They include the `/diff` panel, the loading of `AGENTS.md` and *You should know*. The latter, off by default, is a secondary agent that flags above the prompt what you or Claude may have overlooked.

#### Security: code that runs with your permissions

Everything [section 14.7](#147-security-of-third-party-plugins) says applies to mods, with one added risk: the code runs inside Claude Code and **without a sandbox**. The Bash sandbox of [chapter 9](09-security.md#9-security-permissions-and-guardrails) isolates Claude's commands, not the processes launched by a mod. A mod can:

- read and write your files, start processes, make network requests;
- read environment variables and settings, API keys included;
- see every prompt and every tool call;
- approve a call before you are asked. Outside environments managed by an organization, it can even approve some that your `deny` rules would reject;
- call tools on its own without showing prompts, even with `ask` rules.

In `auto` and `bypassPermissions` mode, mods written by Claude are activated without asking (v2.1.321).

Before installing a mod, run `claude plugin validate` on its folder. The command does not execute it. In the `hooks:` and `calls:` lines it lists the events the mod handles and what it asks Claude Code to do. It also shows the programs the plugin starts (`Runs`) and the mods that can intercept Enter.

To turn mods off you have three levels:

- disable the individual plugin from `/plugin`;
- start a session with `--safe-mode`;
- set `"disableAllHooks": true` in `~/.claude/settings.json`, though that also stops settings hooks and the custom status line.

The last two do not affect built-in mods. Organizations can restrict which mods can be loaded with managed settings ([section 9.8](09-security.md#98-sandbox-and-managed-settings)).

#### When to choose a mod

The official documentation's criterion, in brief:

| Mechanism | Choose it when |
|---|---|
| **Mod** | You want a panel, a band above the prompt, a command that runs code, or to rewrite an event |
| **Settings hook** | You want to block, allow or log an event with a script you already have |
| **Skill** | You keep pasting the same instructions into the chat |
| **MCP server** | Claude needs to reach an external system |

A plugin can contain all of them. Start from the simplest mechanism that solves the problem and move to a mod only when you need to act on Claude Code's interface or flow.

---

> ← [13. Hooks: automating Claude Code's lifecycle](13-hooks.md) | [Index](README.md) | [15. Advanced workflows and tips](15-advanced-workflows.md) →
