# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. What is Claude Code](01-what-is-claude-code.md) | [Index](README.md) | [3. The first end-to-end project](03-first-project.md) →

---

## 2. Installation and setup

### 2.1 Compatible plans

Claude Code is **not included in the free plan**: you need a Pro, Max, Ultra, Team or Enterprise subscription, or a Claude Console account with usage-based billing. As an alternative to an Anthropic account, an organization can route Claude Code through a cloud provider: Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry or Claude Platform on AWS. In that case no browser login is needed: you set the provider's environment variables and billing follows the cloud contract.

The table summarizes the plans, with prices in dollars as listed on claude.com/pricing on October 30, 2026 (taxes excluded; in parentheses the monthly price with annual billing):

| Plan | Cost (indicative) | Suited for |
|-------|-------------------|--------------|
| **Claude Pro** | $20/month ($17) | Moderate individual use, freelance developers |
| **Claude Max** | $100/month | Intensive use (5x Pro usage every 5 hours and every week), extended access to Opus |
| **Claude Ultra** | $200/month | Near-autonomous workflows, multi-agent sessions (10x Pro usage every week, no 5-hour limit) |
| **Team** | Standard seat $25 ($20), Premium $125 ($100) | Teams of 2 to 150 people, centralized administration |
| **Enterprise** | $20/seat (annual) plus usage at API rates | Organizations with compliance needs |
| **API (Claude Console)** | Pay-per-token | CI/CD, automations, sporadic use |

> **Included API credits**: since October 7, 2026 Max includes $100 per month of API credits, Ultra $200 and Team up to $500 pooled across seats; they are spent on the API and the Agent SDK with a Console key linked to the plan, while usage with the subscription login keeps drawing on the plan limits.

> **Note**: API pay-per-token pricing depends on the model. As of October 30, 2026 it ranges from $0.10/$0.50 per million tokens (input/output) for Haiku 5.5 (up to 100K prompt tokens) to $2/$10 for Sonnet 5.5, $4/$20 for Opus 5.5, up to $10/$50 for Fable 5.1; the timeline with each model's prices is in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline) and the detailed model sheets are in [Appendix D](appendix-d-models.md#appendix-d--model-timeline) (indicative figures, always verify on the Anthropic website).

### 2.2 System requirements

- **macOS**: 13.0 (Ventura) or higher
- **Linux**: Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows**: Windows 10 (1809+), Windows 11 or Windows Server 2019+, natively or via WSL2 (recommended); Git for Windows is optional
- **Hardware**: at least 4 GB of RAM, x64 or ARM64 processor
- **Shell**: Bash, Zsh, PowerShell or CMD
- **Internet connection**: always required (the model runs on Anthropic's servers)

The recommended method is the **native installer**, which has three advantages:

1. No Node.js dependency
2. Automatic background auto-update
3. None of the permission issues typical of `npm install -g`

It is not the only way: Claude Code can also be installed with Homebrew (`brew install --cask claude-code`), with WinGet (`winget install Anthropic.ClaudeCode`), with the signed apt, dnf and apk repositories for Debian, Fedora, RHEL and Alpine, or via npm (section 2.6). With these methods, however, updating stays manual: Homebrew, WinGet and the Linux package managers do not use the native installer's auto-update.

The sections below cover installation on each platform.

### 2.3 Installation on macOS and Linux

Open the terminal and run:

```bash
# Download and execute the official installation script
curl -fsSL https://claude.ai/install.sh | bash
```

**What this command does, step by step:**

1. `curl` downloads the script from Anthropic's URL
2. `-fsSL` is four flags combined:
   - `-f` makes curl fail on HTTP errors (avoids executing error pages)
   - `-s` silent mode (no progress bar)
   - `-S` still shows errors if something goes wrong
   - `-L` follows HTTP redirects
3. The pipe `|` passes the downloaded script directly to `bash` for execution
4. The script downloads the right binary for your platform, places it in `~/.local/bin` and configures auto-update

> **Security note**: executing scripts downloaded from the internet via pipe is a practice that should be evaluated. If you work in enterprise contexts, download the script first, inspect it, and then execute it separately.

By default the installer follows the `latest` channel, which receives every release as soon as it is published. If you prefer more caution you can choose the `stable` channel, which distributes a version from about a week earlier and skips releases with major regressions:

```bash
# Install from the stable channel instead of latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

The channel chosen at installation becomes the one used for automatic updates; you can change it later from `/config` or with the `autoUpdatesChannel` setting (`"latest"` or `"stable"`) in `settings.json`.

### 2.4 Installation on Windows

Open **PowerShell** and run (administrator privileges are not required):

```powershell
# Download and execute the official PowerShell script
irm https://claude.ai/install.ps1 | iex
```

**How it works:**

- `irm` is the alias for `Invoke-RestMethod`: it downloads the URL content
- `iex` is the alias for `Invoke-Expression`: it executes the downloaded content as a PowerShell script

If you work in the classic command prompt (CMD) there is a dedicated installer:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **If you see the error** `'irm' is not recognized`, you are in CMD instead of PowerShell; if instead you get `The token '&&' is not a valid statement separator`, you ran the CMD command inside PowerShell. The PowerShell prompt shows `PS C:\>`, while CMD shows only `C:\>`.

**Git for Windows is optional since v2.1.120.** If it is installed, Claude Code uses Git Bash for the Bash tool and also has the PowerShell tool available; if it is missing, it runs shell commands with the PowerShell tool. Installing it is still advisable, because many examples in this guide and many project scripts assume a bash shell. If Claude Code cannot find Git Bash, point to its path in `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Installation via WSL2 (recommended for Windows)

For Unix-like projects, WSL2 offers a cleaner and more compatible environment, and that is why I recommend it over the native installation of section 2.4: you get a real bash shell, the same tooling (git, make, compilers, version managers) that will later run in CI, and all the documentation written for Linux works without translation. If you develop PHP, Node or Python destined for Linux servers, working in WSL2 eliminates at the root an entire class of platform-difference surprises (path separators, line endings, permissions, bash scripts that do not exist on PowerShell). There is also a security argument: the built-in sandbox of the Bash tool, which isolates the commands Claude runs ([section 9.8](09-security.md#98-sandbox-and-managed-settings)), works on WSL2 but not on native Windows nor on WSL1.

```powershell
# Install WSL2 (requires reboot)
wsl --install
```

After the reboot, open Ubuntu (installed by default) and use the Linux command:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Installing and launching `claude` happens inside the WSL terminal, not from PowerShell or CMD. On first login the Windows browser may fail to reach Claude Code's local callback server: in that case the page shows a code, which you paste into the terminal at the `Paste code here if prompted` prompt.

Two practical precautions so you don't throw away the advantage. The first concerns **where the repositories live**: clone them inside the Linux filesystem (`~/projects/`), not under `/mnt/c/`, because I/O across the bridge between the two worlds is much slower and Claude Code sessions, which read and write quite a few files, would suffer noticeably. The second concerns the **editor**: with the Remote-WSL extension for VS Code you open projects directly in the Linux environment and the integrated terminal is already the right shell to launch `claude`. The honest downside of WSL2 is the upfront cost of a second environment to maintain (updates, dotfiles, duplicated Git credentials): if your work is entirely Windows-native, the PowerShell installation of section 2.4 remains the simplest choice.

### 2.6 Alternative installation via npm

If you have specific reasons to use npm (example: environments where npm is the standard):

```bash
# The package requires Node.js 22 or higher
npm install -g @anthropic-ai/claude-code
```

The npm package installs the same native binary as the installer, and the `claude` command does not use Node.js at runtime: with an older Node version npm prints an `EBADENGINE` warning, but the installation completes. To update use `npm install -g @anthropic-ai/claude-code@latest` and avoid `npm update -g`, which respects the version range of the original installation and might not take you to the latest release. To pin a precise version you don't need npm: the native installer also accepts it as an argument (`bash -s 2.1.89`, for example).

> **Don't use `sudo`**. If you get permission errors, the correct solution is to use `nvm` (Node Version Manager), which installs Node in your home directory, avoiding the problem at the root.

### 2.7 Verifying the installation

After installation, verify that everything works:

```bash
# Check the installed version
claude --version

# Read-only diagnostics of the installation and settings
claude doctor
```

The `claude doctor` command is your best friend when something goes wrong: without opening a session it prints the state of the installation, the validation errors of the settings files and the warnings with the suggested fix, plus the outcome of the last automatic update. Don't confuse it with `/doctor`, which you run inside a session: it is a skill that performs a broader check (duplicate installations, `PATH`, skills, unused MCP servers and plugins, slow hooks) and, after asking for confirmation, can also apply the fixes. Since v2.1.283 `/doctor prompt-audit` instead examines your `CLAUDE.md` files, skills and other instructions looking for outdated or conflicting guidance.

To update right away, without waiting for the background check, use `claude update`. If you installed with Homebrew or WinGet (section 2.2), use the package manager's update command instead: `brew upgrade --cask claude-code` or `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Authentication

On first launch, `claude` opens the browser for OAuth:

```bash
cd ~/my-project
claude
```

Log in with your Anthropic account (the one with the Pro, Max, Ultra, Team or Enterprise plan): the session is saved and persists across terminal restarts. If the browser does not open, press `c` to copy the login URL; if after signing in the browser shows a code instead of returning to the terminal, paste it at the `Paste code here if prompted` prompt. The same login is also available outside the session, with three subcommands:

- `claude auth login` to sign in (with `--console` you use the Claude Console and usage-based billing instead of the subscription)
- `claude auth status` to check the status, which exits with code 0 if you are authenticated and 1 otherwise
- `claude auth logout` to sign out

**For headless environments** (CI/CD, servers) you have two options. With a subscription you can generate an OAuth token valid for one year with `claude setup-token` and set it in the `CLAUDE_CODE_OAUTH_TOKEN` variable: the command prints it to the terminal without saving it, and the token can only make requests to the model. With usage-based billing you use an API key from the Claude Console instead:

```bash
# Add to ~/.zshrc, ~/.bashrc or ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Beware of the forgotten API key**: if `ANTHROPIC_API_KEY` is set, in interactive mode Claude Code asks once whether to use it and, once approved, uses it instead of the subscription, with usage-based charges; in non-interactive mode (`-p`) it always uses it. If you want to go back to the subscription, remove the variable (`unset ANTHROPIC_API_KEY`) and check with `/status` which credential is active.

If you use several accounts, for example a work one and a personal one, give each its own configuration directory with the `CLAUDE_CONFIG_DIR` variable: each directory has separate settings, session history and login. An alias makes switching immediate, for example:

```bash
# claude-work uses the work account, claude stays the personal one
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

---

> ← [1. What is Claude Code](01-what-is-claude-code.md) | [Index](README.md) | [3. The first end-to-end project](03-first-project.md) →
