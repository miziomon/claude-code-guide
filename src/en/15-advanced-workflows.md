# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins: distributable packages](14-plugins.md) | [Index](README.md) | [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) →

---

## 15. Advanced workflows and tips

The previous chapters explained the individual tools: commands, Plan Mode, memory, context, security, skills, plugins, subagents, hooks. Here you put them together. The chapter has three parts:

- four **practical workflows** for everyday work (15.1-15.4);
- eight **tips** for working faster (15.5-15.12);
- an overview of the ways Claude Code works outside the single terminal session (15.13).

### 15.1 Onboarding to an existing repository

```
Prompt: "You've just been assigned to this project. Analyze the
structure, identify:
1. Main architectural patterns (MVC, hexagonal, etc.)
2. How authentication is handled
3. Where the integration points with external services are
4. Naming and style conventions
5. Any evident technical debt

Produce an onboarding document in docs/ONBOARDING.md.
Don't modify any other code."
```

**Why it works:**

- Clear objective with a numbered list
- Specific output (a file in a known location)
- Explicit constraint ("don't modify anything else")

### 15.2 Bug hunting with TDD

```
Prompt: "Bug report: when a user with the 'editor' role tries to
edit a 'private' post, they get a 500 error. Log attached:
[paste log].

Required workflow:
1. Activate Plan Mode and analyze the code involved
2. FIRST write a test that reproduces the bug (it must fail)
3. Fix the bug with the MINIMAL change needed
4. Verify that the test passes
5. Run the full suite to rule out regressions"
```

**Why it works:**

- Forces a disciplined TDD approach
- Avoids "quick fixes" that hide the symptom
- The test written first becomes documentation of the bug

### 15.3 Safe refactoring

```
Prompt: "The includes/class-order-processor.php module has become
unmanageable (800 lines, multiple responsibilities). I want
to refactor it.

Phase 1 — CHARACTERIZATION (Plan Mode):
- Identify all the responsibilities currently mixed together
- Propose a decomposition into smaller classes
- List the tests that MUST exist before touching the code

Stop here and wait for my approval of the plan."
```

After you approve:

```
"Proceed with Phase 2:
- Write the characterization tests that lock in the current
  behavior
- Run them and confirm they all pass
- Make a commit with the message 'test: pre-refactoring characterization'"
```

And then:

```
"Phase 3 — incremental refactoring:
- Extract one responsibility at a time
- After each extraction, run the tests
- If even ONE test fails, stop and ask"
```

### 15.4 Performance audit

```
Prompt: "Analyze the production build and identify the 5 highest-impact
performance problems. For each one:
- Files and lines involved
- Estimated impact (ms, KB, HTTP requests)
- Proposed fix
- Fix complexity (low/medium/high)

Sort by impact/complexity ratio. Don't modify anything."
```

You can read the tips that follow (15.5-15.12) in any order.

### 15.5 Vim mode

If you come from Vim, enable the mode in `/config` → Editor mode. You get `hjkl` navigation and commands such as `d`, `y` and `p`. It applies only to **editing the prompt** in the input box, not to the project files, which Claude edits on its own.

It is handy on the long, structured prompts this guide recommends. With `b`, `w` and `ciw` you fix a word in the middle of ten lines without reaching for the arrow keys. If you don't use Vim, the default readline shortcuts (section 4.7) are enough for everyday use.

### 15.6 Custom slash commands

You can create custom slash commands by saving Markdown files in `.claude/commands/`. The content of the file is the prompt Claude runs when you invoke the command.

Custom commands have been merged into **skills** (chapter 10): `.claude/commands/deploy.md` and `.claude/skills/deploy/SKILL.md` produce the same `/deploy`. The single file still works and is convenient for short recipes like the ones in this section. For new work the documentation recommends a skill, which can have a folder of supporting files.

#### Structure of a command file

```markdown
---
description: Short description shown in the picker
allowed-tools: Read, Bash, Glob
argument-hint: "[area-to-analyze]"
---

Here goes the command prompt. You can use $ARGUMENTS to reference the
optional argument passed (e.g. /security-audit src/auth).
```

The **YAML frontmatter** is optional but recommended:

- `description`: appears in the `/` picker and in the list of available commands.
- `allowed-tools`: the tools Claude can use **without asking for permission** in the turn in which you invoke the command. The permission expires at the next message. The other tools remain available under the normal permission rules. To remove some of them while the command is active, use `disallowed-tools`.
- `argument-hint`: the hint for the argument shown in the picker.

To read individual arguments use `$ARGUMENTS[0]`, `$ARGUMENTS[1]` and so on. The short forms `$0` and `$1` accept a single digit.

#### Basic example: security audit

The file is `.claude/commands/security-audit.md`:

```markdown
---
description: OWASP top-10 audit for the plugin's PHP code
allowed-tools: Read, Grep, Glob
---
Run a security audit focused on:
1. SQL injection in direct queries
2. XSS in unescaped output
3. CSRF without nonce verification
4. Path traversal in filesystem operations
5. Hardcoded credentials

For each issue found: file, line, severity (low/medium/high/critical),
suggested fix.
```

#### Recipe: `/audit-context` — usage snapshot before a heavy task

The file is `.claude/commands/audit-context.md`:

```markdown
---
description: "Context snapshot: config sizes, active MCP servers"
allowed-tools: Bash, Read
---
The user has just run /context and /usage: their output is visible in
the conversation above.

1. Run wc -l CLAUDE.md .claude/settings.json 2>/dev/null to measure
   the size of the project's configuration files.
2. If it exists, read the mcpServers section of .mcp.json and list the
   servers configured at project level.

Then summarize in three lines: percentage of context used (from the
/context data), heaviest entries, and whether there is anything to do
before continuing (compact, disable an unused MCP server, etc.).
```

The recipe works in two steps, because Claude **cannot run** `/context` and `/usage` (of which `/cost` is an alias) on its own. They are interface commands, reserved for you. First you run them, then you invoke `/audit-context`. Claude cross-references the data just shown with the size of the configuration files. It is the preventive check from [section 8.4](08-context.md#84-the-context-command-reading-and-acting), with the summary written by the model.

With the Skill tool, on the other hand, Claude can invoke skills, custom commands and bundled skills such as `/code-review`. It can also run a few built-in commands, for example `/init` and `/security-review` (for the latter it may ask you to confirm).

#### Recipe: `/snapshot` — preserve state before compacting

The file is `.claude/commands/snapshot.md`:

```markdown
---
description: Save a session brief to docs/snapshots/ before /compact
allowed-tools: Bash, Write
---
Before proceeding with /compact or /clear, create a textual snapshot of
the current session state.

1. List the modified files: git diff --name-only HEAD (or git status --short).
2. Summarize in at most 10 bullets the architectural decisions made, the
   problems solved, and the tasks still open.
3. Write the summary to docs/snapshots/ with the name snapshot-YYYYMMDD-HHMM.md.

The snapshot file serves as a brief for the next session that resumes
this work with --resume. Keep it concise: 200-300 words, bullet points,
no introductions.
```

Run `/snapshot` and then `/compact`: the important details stay in a file and the context is freed up. When you resume with `--resume`, the brief is already in `docs/snapshots/`. If the work moves to another agent or another folder, there is the `handoff` skill ([section 10.3.6](10-skills.md#1036-mattpocockskills)).

> **Slash commands vs hooks.** You invoke custom slash commands yourself, when you need them. Hooks (chapter 13) fire on their own, at every event they are attached to. The two complement each other: the hook in [Example E](13-hooks.md#example-e--transcript-backup-before-compact) always saves the transcript, while `/snapshot` writes a readable summary.

### 15.7 Headless mode for CI/CD

The `-p` (print) flag runs Claude in non-interactive mode, suited to pipelines:

```bash
# GitHub Actions example
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

With `--output-format json` the output is structured and the next step can read it. If you need specific fields, add `--json-schema`: the result follows the schema and arrives in the `structured_output` field.

In CI the same command has to start under the same conditions on every machine. That is what **`--bare`** is for: it does not load hooks, skills, plugins, MCP servers, auto memory or `CLAUDE.md`. Claude is left with the essential tools. The documentation recommends this mode for scripts and pipelines, and in the future it will become the default for `-p`.

Before adopting it, check two things:

- **Authentication**: `--bare` does not read OAuth credentials or the system keychain, so the subscription login does not apply. You need `ANTHROPIC_API_KEY`, or an `apiKeyHelper` passed with `--settings`. Amazon Bedrock, Google Cloud Agent Platform and Microsoft Foundry use their own credentials as always.
- **Restrictions**: as of v2.1.286 only the MCP servers given on the command line are connected. The model receives no system reminders and no background tasks are started. A shell command that hits the timeout is stopped.

In CI also specify the model by its full ID, not by an alias (see the [essential CLI flags](04-commands.md#42-essential-cli-flags)). That way the pipeline does not change behavior when the alias moves to a new model.

In a pipeline nobody can answer permission requests. With `--permission-prompts none` anything that would ask for confirmation is denied and the run continues. The permission rules and the mode you chose still decide first.

```bash
claude -p "Update the dependencies and run the tests" \
       --permission-mode auto --permission-prompts none
```

The **exit code** tells the next step how it went: `0` if the run succeeds, another value if it fails. As of v2.1.337 `claude -p` also exits with `1` when auto mode was unable to check an action, so a pipeline that used to be green can fail. To go back to the previous behavior, set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.

Watch out for sessions resumed with `-p --continue` or `-p --resume` too. If the session was created with another account or another API key, the run may stop: this happens, for example, when you move from your computer to CI. If the switch is intentional, add `--allow-account-switch`.

On GitHub you don't need to write the `claude -p` step by hand: there is the **official action** `anthropics/claude-code-action@v1`. It runs Claude Code in the repository's workflows and responds to `@claude` mentions in issues and pull requests. If you pass it a `prompt`, it starts on its own on any event, cron included.

To set it up, run `/install-github-app` from a session in the repository (it only works with github.com). The command installs the GitHub App and prepares the pull request with the workflow files. It also saves an API key (`ANTHROPIC_API_KEY`) or a subscription token (`CLAUDE_CODE_OAUTH_TOKEN`) as a secret. For a secret shared across several repositories use the API key, because the token stays tied to the subscription of whoever generated it.

>
> **Headless costs.** With the subscription login, `claude -p`, the Agent SDK and third-party apps draw on the plan's normal limits. Anthropic had announced a separate monthly credit starting June 15, 2026, but on that day it **suspended** the change. With an API key you pay as you go.
>
> As of October 7, 2026, the Max, Ultra and Team plans include monthly API credits. They also cover `claude -p` and the Agent SDK, if you use a Console API key linked to the plan (chapter 2). This information was verified on December 22, 2026. Before estimating the costs of a pipeline, recheck the official support page (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Session recap

If you leave the terminal and come back after a few minutes, Claude Code shows a one-line summary of what happened in the session. You can ask for it at any time with `/recap`.

The automatic recap is prepared in the background. It appears if at least three minutes have passed since the last turn, the terminal does not have focus and the session has at least three turns. It never appears twice in a row, or in non-interactive mode. To turn it off, open `/config` and find **Session recap**. Automatic or requested, it is limited to 400 characters.

It does not replace the transcript, but it is enough to pick up the thread in two cases:

- **You come back from a meeting** and don't remember where you and Claude had left off.
- **You hand the work to a colleague**, or to yourself the next day, and have to explain the session without rereading all of it. If the details are needed, export the conversation with `/export`.

### 15.9 Strategic Git checkpoints

Before risky tasks, ask explicitly:

> *"Before proceeding, make a commit with the message 'pre-refactoring checkpoint' so we have a safe return point."*

If something goes wrong, `git reset --hard` followed by that commit's hash takes you back to the starting point. Be careful: it deletes everything that came after, including uncommitted changes.

Claude Code also saves **checkpoints** of its own: one at every prompt that starts a turn, with the files changed by its editing tools. To go back, use `/rewind` (aliases `/checkpoint` and `/undo`), or press `Esc` twice with the input box empty. From the menu you restore the code, the conversation or both.

Checkpoints, however, do not track files touched only by Bash commands, such as an `rm` or an `mv`. For risky tasks the commit remains the most reliable return point.

### 15.10 Conversation forks

A prompt didn't give the result you hoped for and you want to rephrase it? Open the rewind menu from [section 15.9](#159-strategic-git-checkpoints) and pick an earlier message. The conversation goes back to that point (and, if you want, so does the code) and you find the prompt in the input box, ready to edit. What came after leaves the conversation. If the box contains text, the double `Esc` only clears it and saves the draft to the history.

To try a different path **without losing** the current conversation there are three commands:

- `/branch` creates a branch of the conversation and moves you there. The original stays, and you find it again with `/resume`. From the command line the equivalent is `claude --continue --fork-session`.
- `/fork` copies the conversation into a new background session, which you see in the agent view (section 15.13). You keep working here.
- `/subtask` hands a side task to a subagent that inherits the whole conversation. The result comes back into this session.

### 15.11 Large-scale orchestration: dynamic workflows

Agent Teams (chapter 12) coordinate a few agents that talk to each other. If the work is broad and splits into many independent parts, Claude Code has **dynamic workflows**. These are orchestration scripts that the model writes and runs: they launch dozens of subagents in parallel, collect the results and synthesize them.

The script runs in the background and the session stays responsive. The intermediate results live in the script, so they don't fill the conversation's context.

You can start them in three ways:

- **The `ultracode` keyword** in a prompt starts a workflow for that single task. Asking in plain words also works, for example "use a workflow". The keyword counts only if you type it yourself: in a webhook or in a pull request comment forwarded to the session it starts nothing. You can turn it off in `/config` (Ultracode keyword trigger).
- **The Ultracode setting** leaves the decision to Claude, which plans a workflow for every substantial request. It is a switch in the `/effort` slider: you toggle it with `Tab`, or with `/effort ultracode on` and `off`. It does not change the effort and stays on at any level. Only starting with `claude --effort ultracode` also sets `xhigh`.
- **`/deep-research <question>`** is a ready-made workflow. It searches the web from several angles, cross-checks the sources, votes on the claims and returns a report with citations.

On the Pro plan you first have to enable dynamic workflows from the Dynamic workflows entry in `/config`. While they run, **`/workflows`** shows phases, active agents and tokens spent, and lets you pause or stop them. As of v2.1.345 the `p` key also resumes a workflow that failed or was stopped. Agents that had already finished do not start over.

For size there is a **guideline**, a suggestion to Claude about how many agents to use:

- `small`: fewer than 5 agents, the default on the Pro plan;
- `medium`: fewer than 10, the default on the other plans;
- `large`: fewer than 50;
- `unrestricted`: no guidance.

You change it from the Dynamic workflow size entry in `/config`, with `/config workflowSizeGuideline=small` or with the `workflowSizeGuideline` key in a settings file.

There are also two **hard limits**. At most sixteen agents work in parallel, fewer if the machine has few CPUs. The `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` variable changes this number, from 1 to 256. A single run never exceeds a thousand agents in total.

If a workflow plans more than 25 agents, or goes over an estimate of 1.5 million tokens, the `Large workflow` warning appears. With Ultracode on there is no warning, because by enabling it you have already accepted large runs.

A workflow **uses far more tokens** than the same request in a normal conversation, because it puts many agents to work at the same time. It pays off when the problem is really big: the audit of an entire monorepo, a migration across hundreds of files, research that does not fit in a single context window. For a targeted change the main agent is enough, with a subagent if needed.

Turn Ultracode on for a large-scale work session and turn it off right afterwards. On a subscription every request draws on the session and weekly limits, which then run out sooner. Before launching a workflow on the whole repository, try it on a single folder. Then check in `/workflows` how many tokens each agent spends.

### 15.12 Giving a verifiable goal: `/goal`

With **`/goal`** you don't tell Claude *what to do*, but *when it is done*. You set a completion condition and Claude keeps working, turn after turn, until it is met.

After each turn an **evaluator**, a small and fast model (normally Haiku), gives one of three verdicts:

- *not yet*: Claude continues and uses the explanation as a guide for the next turn;
- *reached*: the goal closes;
- *impossible*: the condition can never be met. The goal closes and the explanation stays in the transcript.

You can cancel it at any time with `/goal clear`. An example:

```
/goal all tests in test/auth pass and the lint is clean
```

It works well with test-based work: write a failing test, then set making it pass as the goal. Keep four rules in mind:

- **Length**: the condition can be up to 8,000 characters (4,000 before v2.1.354).
- **Turn limit**: for open-ended tasks add a clause such as "stop after N turns".
- **Visible evidence**: the evaluator judges only what Claude shows in the conversation. It does not run commands of its own.
- **Permissions**: `/goal` does not change the mode in use. For the turns to continue without you, you need auto mode, otherwise Claude stops to ask.

If a turn ends in an **error**, what happens depends on the type. The goal closes with a warning if you have to step in: authentication, exhausted credit, model unavailable, context that compaction cannot free up. With other errors it stays active. In interactive sessions Claude Code retries on its own up to three times after an overload or a dropped connection. When it hits a usage limit, it pauses the goal instead.

If a subagent or a background command is still running, the evaluation is postponed. After 30 minutes of waiting a *check-in* kicks in: Claude checks the running tasks and stops the stuck ones. You adjust the interval with `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`. The value `0` turns off both the check-ins and the automatic retries.

`/goal` combines well with models suited to long autonomous work, such as Fable 5.2. It is the simplest form of what [section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering) calls *loop engineering*. You don't steer every turn: you design the finish condition, the check that proves it and the limit that stops the loop. Dynamic workflows add parallel work. The scheduled loops and background sessions of the next section take the loop outside the open session. If the condition is vague, the loop runs for a long time and uses a lot without reaching a result.

### 15.13 Beyond the terminal: parallel, scheduled and remote sessions

So far the book has assumed a session open in a terminal, with you in front of it. But Claude Code also works in other ways: several sessions in parallel, prompts repeated at intervals, scheduled runs in the cloud, local sessions driven from your phone.

Every extra session draws on the subscription limits like an interactive session. And the more autonomy you grant, the more what you decided beforehand matters: prompt, permissions, finish condition. The details that follow are those of the documentation as of December 22, 2026. Several of these features are still in research preview.

#### Parallel sessions: worktrees and agent view

*In short: several sessions on the same machine, each in an isolated worktree, with the agent view to watch them from a single terminal.*

Two sessions on the same repository can overwrite each other's changes. To avoid this there is `claude -w <name>` (long form `--worktree`), which starts Claude in an isolated **git worktree** under `.claude/worktrees/<name>`. It is a separate checkout, on its own branch; the repository needs at least one commit. Two terminals with two different names give you two sessions that don't touch each other.

To avoid keeping ten terminals open there is the **agent view** (in research preview), which you open with `claude agents`. It shows all the background sessions, divided into those that are working, those waiting for an answer and those that have finished. Every prompt you type there starts a new session. With the space bar you see the latest output and reply without entering; with `Enter` you open the full conversation.

A session can go to the background in three ways:

- from the shell, `claude --bg "<prompt>"` starts it there directly;
- inside a session, `/background` (alias `/bg`) moves it and frees the terminal;
- `/fork` sends a copy of it to the background.

Before changing files, a session started in the background (from the agent view, with `--bg` or with `/fork`) moves itself into its own worktree. A session moved with `/background`, however, keeps changing files where it was already working. And in a repository without commits, they all change the folder directly. Sessions survive closing the terminal and putting the computer to sleep, but they stop when you shut it down.

**Commit before deleting a session**: its worktree is deleted with it, including uncommitted changes. And keep an eye on your quota: ten sessions in parallel use it up about ten times faster than one. Beyond three or four sessions, you usually can no longer review everything they produce.

#### Repeating a prompt: `/loop`

*In short: the same prompt repeated at intervals for as long as the session stays open.*

`/loop` is a bundled skill that repeats a prompt for as long as the session stays open. For example, `/loop 5m check whether the deploy has finished` runs it every five minutes.

- **Without an interval**, Claude picks a wait between one minute and one hour each time. The loop ends when a turn finishes without scheduling the next one.
- **Without a prompt**, it runs a predefined maintenance routine: it continues pending work, tends to the branch's pull request, cleans up. You can replace it with a `.claude/loop.md` file.

It is suited to watching a build or a review for a few hours. It stops with the session, and recurring tasks expire after 30 days anyway (7 before v2.1.330). If the prompt launches a skill that declares `allowed-tools` or hooks, Claude asks for permission. To avoid that, add `Skill(name)` to `permissions.allow`.

The difference from `/goal` is what starts the next turn. `/goal` starts again as soon as the previous turn finishes and stops when the condition is met, while `/loop` starts again when an interval expires.

#### Seeing a pull request through: `/ship` and `/steward`

*In short: Claude opens the pull request, reviews it and fixes CI and comments; the merge is up to you.*

`/ship` is a bundled skill to run when the change is finished. It commits, pushes, opens the pull request if there isn't one and reviews it with `/code-review`. Then it **watches** it for as long as the session stays open: it fixes failed checks, resolves conflicts and answers reviewers' comments. `/steward` skips the initial review and watches a pull request that is already open.

They work on GitHub, GitLab, Bitbucket and Azure DevOps. On GitHub you need the `gh` CLI, already logged in. For them to proceed without you, you need auto mode and the computer on. They watch for 7 days at most, until you close the session or run `/ship stop`.

Before running `/ship`, check four things:

- **Local files**: it can commit all uncommitted changes, including new files. Look at `git status` and set aside whatever doesn't belong with `git stash push -u -- <file>`.
- **Secrets**: it recognizes them only by file name, such as `.env`. A key written inside another file ends up in the commit.
- **Merge**: Claude is instructed not to do it, but it works with your credentials. With auto-merge on, the pull request can be merged as soon as the checks pass. Turn it off and protect the target branch.
- **Trust**: while they are watching, code from anyone who writes to your branch or to the target branch can run on your computer. Use the two commands only if you trust all of these people.

#### Scheduled work: cloud scheduled tasks and Desktop tasks

*In short: scheduled runs without an open session, in the cloud with cloud scheduled tasks or locally with Desktop tasks.*

For a run that does not depend on an open session there are two routes.

**Cloud scheduled tasks**, formerly called routines, are saved configurations with a prompt, repositories and connectors. They run on Anthropic's cloud infrastructure, even with your laptop closed. They are in research preview on the Pro, Max, Ultra, Team and Enterprise plans. You create them on claude.ai/code/routines, from the Desktop app or from the CLI with `/schedule` (alias `/routines`), for example `/schedule daily PR review at 9am`. They start on a schedule, with a minimum interval of one hour, or via API and from GitHub events.

They work autonomously, normally in auto mode, on a fresh clone of the repository and not on your local files. If an action still requires a permission, the run waits for you to answer from its page. **Everything they do appears under your name**: commits, pull requests, messages on connectors. Give them only the repositories and connectors they need.

**Desktop scheduled tasks** are the local alternative. They have access to your files and your tools, but they start only with the app open and the computer awake. On waking, Desktop catches up on a single missed run from the last seven days. So a nine o'clock task may start at eleven at night, and the prompt has to account for that.

#### Driving remotely: Remote Control

*In short: a session that runs on your machine, followed and steered from your phone or browser.*

Remote Control connects claude.ai/code or the Claude mobile app to a session that **keeps running on your machine**. File system, MCP servers and configuration stay local. The phone or browser shows the session and sends it your messages.

You start it in three ways:

- `claude remote-control`, in server mode;
- `claude --remote-control`, for an interactive session that you also use from the terminal;
- `/remote-control`, inside an existing session. `/remote-control off` disconnects it and `/rename` gives it a name.

The local process only makes outbound HTTPS requests and opens no inbound ports. The computer has to stay on, with the `claude` process running. You need a **subscription**: API keys are not supported. It does not work with Amazon Bedrock, Google Cloud Agent Platform or Microsoft Foundry, or behind a gateway.

#### Cloud sessions

*In short: a session on an Anthropic virtual machine, working on a clone of the repository even with the laptop closed.*

A cloud session runs on a virtual machine managed by Anthropic. You start it from claude.ai/code (Claude Code on the web), from the Code tab of the mobile app or from Desktop, choosing **Cloud** instead of Local. From the terminal the command is `claude --cloud "<task>"`; the old `--remote` is a deprecated alias.

The machine clones the **GitHub remote** at the current branch, not your checkout: push your local commits first. In some cases, for example if the repository has no remote, `claude --cloud` uploads a copy of the local repository instead. To clone from a remote and open pull requests you need GitHub.

To bring the conversation and branch of a cloud session into the terminal, use `claude --teleport`, or `/teleport` inside a session. From the terminal the opposite is not possible: you cannot send a local session that has already started to the cloud. Cloud sessions share usage limits with the rest of the account.

#### Desktop app and Agent SDK

*In short: a graphical interface for the same mechanisms and a library to bring the agentic loop inside an application of your own.*

The **Desktop app** (macOS and Windows, Linux in beta) has a Code tab with isolated parallel sessions and visual diff review. It also shows a preview of the running application and the status of pull requests. Choose it if you prefer a graphical interface: the mechanisms are the ones described above.

The **Agent SDK** is a Python and TypeScript library with the same agentic loop as Claude Code: tools, permissions, sessions and hooks. You need it when the agent has to live inside an application of your own. For products aimed at other people, unless it has approved otherwise, Anthropic requires authentication with an API key and not with the claude.ai login.

Start from the interactive session. Move to a more autonomous mode only when the task is repetitive, verifiable and has a clear finish condition. If you couldn't write the `/goal` for a piece of work, that work is not ready to run overnight in the cloud. The table compares the modes.

| Mode | Where it runs | When to use it | Main limits |
|-----|-----|------|--------|
| `claude -w` | Your machine, worktree | Two or three parallel tasks you follow yourself | One terminal per session |
| Agent view (`claude agents`, `--bg`) | Your machine, in the background | Several independent tasks to keep an eye on | Research preview; stops on shutdown; multiplies quota use |
| `/loop` | Open session | Polling builds, deploys, PRs | Stops with the session; expires after 30 days |
| `/ship`, `/steward` | Open session | Seeing a pull request through to the merge | Commits local changes; uses your credentials; 7 days at most |
| Desktop tasks | Your machine, app open | Recurring work on local files | Computer awake; catches up on a single run |
| Cloud scheduled task (`/schedule`) | Anthropic cloud | Recurring or event-driven work, without you | Research preview; fresh clone; acts on your behalf |
| Remote Control | Your machine | Following a local session from your phone | Subscription only; computer on |
| Cloud session (`--cloud`) | Anthropic cloud | Long tasks to launch and resume elsewhere | GitHub to clone and open pull requests; draws on the account limits |
| Agent SDK | Your process | Agents inside an application of your own | Code to write and maintain; with a subscription it draws on the plan's limits (see Appendix A, Agent SDK entry) |

---

> ← [14. Plugins: distributable packages](14-plugins.md) | [Index](README.md) | [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) →
