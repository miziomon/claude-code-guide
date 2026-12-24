# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. What is Claude Code](01-what-is-claude-code.md) | [Index](README.md) | [3. The first end-to-end project](03-first-project.md) →

---

## 2. Installation and setup

### 2.1 Compatible plans

Claude Code is **not included in the free plan**. You need a Pro, Max, Ultra, Team or Enterprise subscription, or a Claude Console account with usage-based billing.

An organization can also use Claude Code through a cloud provider: Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry or Claude Platform on AWS. Instead of logging in from the browser you set the provider's environment variables, and you pay through the cloud contract.

Prices are in dollars, excluding taxes, as listed on claude.com/pricing on December 22, 2026. In parentheses is the monthly price with annual billing.

<!-- verified on December 22, 2026 on claude.com/pricing (plan and API prices) -->

| Plan | Cost (indicative) | Suited for |
|-------|-------------------|--------------|
| **Claude Pro** | $20/month ($17) | Moderate individual use, freelance developers |
| **Claude Max** | $100/month | Intensive use (5x Pro every 5 hours and every week), Fable included up to half of the weekly limit |
| **Claude Ultra** | $200/month | Near-autonomous workflows, multi-agent sessions (10x Pro per week, without the 5-hour limit for verified accounts) |
| **Team** | Standard seat $25 ($20), Premium $125 ($100) | Teams of 2 to 150 people, centralized administration |
| **Enterprise** | $20/seat (annual, minimum 20 seats) plus usage at API rates | Organizations with compliance needs |
| **API (Claude Console)** | Pay-per-token | CI/CD, automations, sporadic use |

> **Included API credits**: every month Max includes $100 of API credits, Ultra $200 and Team up to $500 shared across seats. You activate them from the claude.ai billing settings, by linking a Console organization. They apply to the API and the Agent SDK, with a key from that organization, not to interactive Claude Code sessions. Unused credits expire at the end of each billing cycle.

> **Note**: with usage-based billing the price depends on the model. You'll find the price list in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline) and the model cards in [Appendix D](appendix-d-models.md#appendix-d--model-timeline).

### 2.2 System requirements

- **macOS**: 13.0 (Ventura) or higher
- **Linux**: Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows**: Windows 10 (1809+), Windows 11 or Windows Server 2019+, natively or via WSL2 (recommended); Git for Windows is optional
- **Hardware**: at least 4 GB of RAM, x64 or ARM64 processor
- **Shell**: Bash, Zsh, PowerShell or CMD
- **Internet connection**: always required (the model runs on Anthropic's servers)

The recommended method is the **native installer**, for three reasons:

1. It doesn't depend on Node.js
2. It updates itself in the background
3. It avoids the permission problems typical of `npm install -g`

If you prefer a package manager, you have these alternatives:

- **Homebrew**: `brew install --cask claude-code` follows the `stable` channel, about a week behind. To get new features right away, install `claude-code@latest`
- **WinGet**: `winget install Anthropic.ClaudeCode`
- **apt, dnf and apk**: signed repositories for Debian, Fedora, RHEL and Alpine
- **npm**: see section 2.6

Homebrew, WinGet and the Linux package managers don't update on their own. For Homebrew and WinGet you can turn on automatic updates with the variable `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1`.

### 2.3 Installation on macOS and Linux

Open the terminal and run:

```bash
# Download and execute the official installation script
curl -fsSL https://claude.ai/install.sh | bash
```

**What this command does, step by step:**

1. `curl` downloads the script from Anthropic's URL
2. `-fsSL` is four flags combined:
   - `-f` makes curl fail on an HTTP error (avoids executing error pages)
   - `-s` turns on silent mode (no progress bar)
   - `-S` still shows errors if something goes wrong
   - `-L` follows HTTP redirects
3. The pipe `|` passes the script to `bash`, which executes it
4. The script downloads the binary for your platform, puts it in `~/.local/bin` and configures auto-update

> **Security note**: before executing a script downloaded from the internet, it's a good idea to know what it contains. In an enterprise context, download it, read it and then execute it separately.

The installer follows the `latest` channel, which receives every release as soon as it is published. If you prefer more caution, choose `stable`: it distributes a version from about a week earlier and skips releases with major regressions.

```bash
# Install from the stable channel instead of latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

The channel you choose also applies to automatic updates. You change it from `/config` or with the `autoUpdatesChannel` setting (`"latest"` or `"stable"`) in `settings.json`. A newly released model may require a version that `stable` doesn't distribute yet: to use it right away you need `latest`.

### 2.4 Installation on Windows

Open **PowerShell** and run (administrator privileges are not required):

```powershell
# Download and execute the official PowerShell script
irm https://claude.ai/install.ps1 | iex
```

**How it works:**

- `irm` is the alias for `Invoke-RestMethod`: it downloads the content of the URL
- `iex` is the alias for `Invoke-Expression`: it executes the downloaded content as a PowerShell script

For the classic command prompt (CMD) there is a dedicated installer:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **If you see an error**, check which shell you're in: the PowerShell prompt shows `PS C:\>`, the CMD one only `C:\>`. With `'irm' is not recognized` you're in CMD and you used the PowerShell command. With `The token '&&' is not a valid statement separator` it's the other way around.

**Git for Windows is optional as of v2.1.120.** If it is installed, Claude Code uses Git Bash for the Bash tool and also has the PowerShell tool available. If it is missing, it runs commands with PowerShell only. I recommend installing it anyway: many examples in this guide and many project scripts assume a bash shell.

If Claude Code can't find Git Bash, give it the path in `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Installation via WSL2 (recommended for Windows)

WSL2 is a Linux environment inside Windows. I recommend it over the native installation of section 2.4 for three reasons:

- You get a real bash shell and the same tools (git, make, compilers) that run in CI. Guides written for Linux also work as they are.
- If you develop PHP, Node or Python for Linux servers, you avoid platform differences: path separators, line endings, permissions, bash scripts that don't exist in PowerShell.
- The Bash tool's built-in sandbox, which isolates the commands Claude runs ([section 9.8](09-security.md#98-sandbox-and-managed-settings)), works on WSL2 but not on native Windows or WSL1.

Open PowerShell and install WSL2:

```powershell
# Install WSL2 (requires reboot)
wsl --install
```

After the reboot, open Ubuntu (installed by default) and use the Linux command:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

From here on, always launch `claude` from the WSL terminal, not from PowerShell or CMD. On first login the browser may not open, or it may show a connection error to `localhost`. In that case:

1. Press `c` to copy the login URL
2. Open it in the browser and log in
3. Paste the code that appears at the `Paste code here if prompted` prompt

Two tips for working well in WSL2:

- **Repositories**: clone them inside the Linux filesystem (`~/projects/`), not under `/mnt/c/`. Access to Windows drives is much slower, and Claude Code reads and writes a lot of files.
- **Editor**: with the Remote-WSL extension for VS Code you open projects directly in the Linux environment. The integrated terminal is already the right shell to launch `claude`.

WSL2 is, however, a second environment to maintain, with its own updates, dotfiles and duplicated Git credentials. If you work only with Windows tools, the installation of section 2.4 is simpler.

### 2.6 Alternative installation via npm

Use npm only if you have a specific reason, for example an environment where it's the standard:

```bash
# The package requires Node.js 18 or higher
npm install -g @anthropic-ai/claude-code
```

The npm package installs the same native binary as the installer, and the `claude` command doesn't use Node.js at runtime. With an older Node version npm prints an `EBADENGINE` warning, but the installation completes.

To update, use `npm install -g @anthropic-ai/claude-code@latest`. Avoid `npm update -g`, which might not take you to the latest release. You don't need npm to pin a specific version: the native installer also accepts one as an argument (`bash -s 2.1.89`, for example).

> **Don't use `sudo`**. If you get permission errors, use `nvm` (Node Version Manager): it installs Node in your home directory and the problem doesn't come up.

### 2.7 Verifying the installation

After the installation, open a new terminal window and check that everything works:

```bash
# Check the installed version
claude --version

# Read-only diagnostics of the installation and settings
claude doctor
```

If the `claude` command isn't found, the installation folder is not in your `PATH` yet. The [troubleshooting guide](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) explains how to add it.

When something goes wrong, start with `claude doctor`. Without opening a session, it prints the state of the installation, the errors in the settings files, the warnings with the suggested fix and the outcome of the last automatic update.

Inside a session there is `/doctor` instead, a skill that runs a broader check: duplicate installations, `PATH`, unused skills, MCP servers and plugins, slow hooks. If you confirm, it also applies the fixes. As of v2.1.283 `/doctor prompt-audit` looks for outdated or conflicting guidance in your `CLAUDE.md` files, skills and other instructions; as of v2.1.354 it also checks saved memories.

To update right away, without waiting for the background check, use `claude update`. If you installed with Homebrew or WinGet, use the package manager's command: `brew upgrade --cask claude-code` or `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Authentication

Go into a project folder and start Claude Code. On first launch, `claude` opens the browser for the login:

```bash
cd ~/my-project
claude
```

Log in with your Anthropic account, the one with the Pro, Max, Ultra, Team or Enterprise plan. The session is saved and stays valid even if you restart the terminal. If the browser doesn't open, press `c` to copy the login URL. If the browser shows a code, paste it at the `Paste code here if prompted` prompt.

You can also manage the login from outside a session, with three subcommands:

- `claude auth login` to log in (with `--console` you use the Claude Console and usage-based billing instead of the subscription)
- `claude auth status` to check the status: it exits with code 0 if you are authenticated and 1 otherwise
- `claude auth logout` to log out

#### Environments without a browser

For CI/CD and servers you have two options. With a subscription, you generate an OAuth token valid for one year with `claude setup-token` and set it in the `CLAUDE_CODE_OAUTH_TOKEN` variable. The command prints the token to the terminal without saving it, and the token can only make requests to the model.

With usage-based billing you use an API key from the Claude Console instead:

```bash
# Add to ~/.zshrc, ~/.bashrc or ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Beware of the forgotten API key**: if `ANTHROPIC_API_KEY` is set, Claude Code asks once whether to use it. If you approve, it uses the key instead of the subscription, with usage-based charges. In non-interactive mode (`-p`) it always uses it, without asking. To go back to the subscription, remove the variable (`unset ANTHROPIC_API_KEY`) and check with `/status` which credential is active.

#### Two accounts on the same machine

If you use more than one account, for example a work one and a personal one, give each its own configuration directory with the `CLAUDE_CONFIG_DIR` variable. Each directory has separate settings, session history and login. On macOS, Linux and WSL it takes three steps.

1. Add an alias to `~/.zshrc` or `~/.bashrc` and open a new terminal:

```bash
# claude-work uses the work account, claude stays the personal one
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

2. Launch `claude-work` and log in with the work account. You're asked to log in only the first time.

3. If you want your personal instructions in that profile too, link them. As of v2.1.347, when `CLAUDE_CONFIG_DIR` is set, Claude Code no longer loads the `CLAUDE.md` and the rules in `~/.claude`:

```bash
# Import the personal CLAUDE.md into the work profile
echo '@~/.claude/CLAUDE.md' >> ~/.claude-work/CLAUDE.md

# Link the rules folder too, if you use it
ln -s ~/.claude/rules ~/.claude-work/rules
```

Skip the third step if you prefer to keep the instructions separate as well. In the alias the tilde works because the shell expands it. If you set the variable in the `env` block of your `settings.json` instead, write the absolute path: there `~` is not expanded.

---

> ← [1. What is Claude Code](01-what-is-claude-code.md) | [Index](README.md) | [3. The first end-to-end project](03-first-project.md) →
