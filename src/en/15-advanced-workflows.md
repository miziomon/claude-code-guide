# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugins: distributable packages](14-plugins.md) | [Index](README.md) | [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) →

---

## 15. Advanced workflows and tips

The previous chapters built the conceptual foundations: commands, Plan Mode, memory, context, security, skills, plugins, subagents, hooks. This chapter is the toolbox: first four **practical workflows** (15.1-15.4) that combine the foundations into concrete everyday scenarios, then eight **tips** (15.5-15.12) for those who want to push the tool's efficiency further, and finally an overview (15.13) of the ways Claude Code works outside the single terminal session.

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
- Avoids "quick fixes" that suppress symptoms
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

After approval:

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

The tips that follow (15.5-15.12) are individual tricks, to pick from at will when the use case arises.

### 15.5 Vim mode

If you come from Vim, enable the mode in `/config` → Editor mode (the old `/vim` command was removed in v2.1.92): you get `hjkl` navigation and the `d`, `y`, `p` commands, and so on. It is worth clarifying the scope: the mode applies to **editing the prompt** you are composing in the input box, not to the project files, which Claude edits on its own. It becomes valuable precisely on the long, structured prompts this guide encourages, where fixing a word in the middle of ten lines with the arrow keys is torture and with `b`, `w`, `ciw` it takes an instant. If Vim is not part of your life, skip this tip without guilt: the default readline shortcuts (section 4.7) already cover everyday editing well.

### 15.6 Custom slash commands

You can create custom slash commands by saving Markdown files in `.claude/commands/`: the file becomes the prompt Claude executes when you invoke the command. Since custom commands were merged into skills (chapter 10), `.claude/commands/deploy.md` and `.claude/skills/deploy/SKILL.md` produce the same `/deploy` and work the same way: the single-file format keeps working and is convenient for the short recipes in this section, while for new work the documentation recommends the skill, which adds a folder for supporting files and control over who can invoke it.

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

- `description`: appears in the `/` picker and in the listing of available commands.
- `allowed-tools`: list of tools Claude can use **without asking for permission** in the turn in which you invoke the command; the permission expires at the next message. The field pre-approves but does not restrict: all other tools remain available and follow the normal permission rules. To actually remove tools while the command is active, use `disallowed-tools`.
- `argument-hint`: string shown in the picker as a hint for the argument.

#### Basic example: security audit

```markdown
<!-- .claude/commands/security-audit.md -->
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

#### Recipe: `/audit-context` — consumption snapshot before a heavy task

```markdown
<!-- .claude/commands/audit-context.md -->
---
description: Context snapshot: config sizes, active MCP servers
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

An important caveat about how this works: the model **cannot run** built-in UI commands such as `/context` and `/usage` (of which `/cost` is now an alias) from inside a custom command, because they are interface commands reserved for the user (the Skill tool lets Claude invoke skills, custom commands, bundled skills such as `/code-review`, of which `/review` became an alias in v2.1.223, and a handful of explicit built-ins such as `/init` and `/security-review`, but not the session inspection commands). The recipe therefore works in two steps: you run `/context` and `/usage`, then you invoke `/audit-context` and Claude cross-references the data just shown on screen with the size of the configuration files. It is the equivalent of the preventive check described in [section 8.4](08-context.md#84-the-context-command-reading-and-acting), with the final synthesis produced by the model.

#### Recipe: `/snapshot` — preserve state before compacting

```markdown
<!-- .claude/commands/snapshot.md -->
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

From a session: `/snapshot` followed by `/compact` is the sequence that preserves the key details without keeping the whole transcript in context, so the next `--resume` session finds the brief ready in `docs/snapshots/`.

> **Slash commands vs hooks.** Custom slash commands are **on-demand**: you invoke them when you need them. Hooks (chapter 13) are **automatic**: they fire on lifecycle events regardless of your decision. For example, the transcript backup of [Example E](13-hooks.md#example-e--transcript-backup-before-compact) in chapter 13 is complementary to `/snapshot`: the hook saves automatically, the slash command produces a readable summary.

### 15.7 Headless mode for CI/CD

The `-p` (print) flag runs Claude in non-interactive mode, perfect for pipelines:

```bash
# GitHub Actions example
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

`--output-format json` produces structured output that later steps can parse; pairing it with `--json-schema` gives you a result conforming to a precise schema, returned in the `structured_output` field, which is handy when a downstream step has to read known fields.

For CI what matters is **reproducibility**: the same command must give the same result on every machine. The `--bare` flag serves exactly this purpose, because it skips the auto-discovery of hooks, skills, plugins, MCP servers, auto memory and `CLAUDE.md`, leaving Claude only the essential tools and no local configuration that varies from one workstation to another. The documentation describes it as the recommended mode for scripts and pipelines, destined to become the default for `-p` in a future release. Two details matter before adopting it. The first is authentication: in bare mode Claude Code never reads OAuth credentials or the system keychain, so the subscription login does not apply and you need `ANTHROPIC_API_KEY` (or an `apiKeyHelper` passed with `--settings`), while Amazon Bedrock, Google Cloud Agent Platform and Microsoft Foundry keep using their own credentials. The second is that since v2.1.286 the mode is even more restrictive: only the MCP servers given on the command line are connected, the model receives no system reminders, no background tasks are started, and a shell command that hits the timeout is stopped instead of moving to the background. Still in the name of reproducibility, in CI it is best to pin the model with its full ID rather than an alias (as the [essential CLI flags](04-commands.md#42-essential-cli-flags) remind you), so the pipeline does not change behavior when an alias starts pointing to a new model.

On GitHub you do not need to write the `claude -p` step by hand: the official `anthropics/claude-code-action@v1` action runs Claude Code inside the repository's workflows, responds to `@claude` mentions in issues and pull requests or, if you pass it a `prompt`, runs automatically on any event, cron included. The quickest way to set it up is to run `/install-github-app` from a session in the repository (it only works with repositories on github.com): the command installs the GitHub App, saves an API key (`ANTHROPIC_API_KEY`) or a subscription token (`CLAUDE_CODE_OAUTH_TOKEN`) as a secret, and prepares the pull request with the workflow files. For a secret shared across several repositories the documentation recommends the API key, because the OAuth token remains tied to the subscription of whoever generated it.

>
> **Headless costs.** Anthropic had announced that from June 15, 2026 the use of `claude -p`, the Agent SDK and the GitHub Action on subscription plans would leave the subscription limits and draw on a separate monthly Agent SDK credit. On June 15 the change was **suspended**: as of early October 2026 (the date of the last check on the support page cited at the end of this box) `claude -p`, the Agent SDK and third-party apps keep drawing on the normal subscription limits and the announced credit is not available; Anthropic has stated it will communicate any news before it takes effect. With an API key, on the other hand, you pay as you go as always, and that is the route Anthropic itself pointed to for shared automation in production. Before estimating the costs of a pipeline, it is worth rechecking the official support page (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Session recap

If you leave the terminal and come back after a few minutes of inactivity, Claude Code automatically shows a one-line summary of what happened in the session; you can force it at any time with `/recap`. According to the October 2026 documentation, the automatic recap is prepared in the background when at least three minutes have passed since the last completed turn and the terminal does not have focus, appears only in sessions with at least three turns and never twice in a row, and is disabled in `/config` under **Session recap**; both the automatic recap and the one from `/recap` are limited to 400 characters and never appear in non-interactive mode. Precisely because it is a single line, the recap does not replace the transcript, but it is enough to pick up the thread, and it is valuable in two recurring scenarios: **personal context-switching**, when you come back from a meeting and no longer remember where you and the agent had left off, and **handoff**, when you have to tell a colleague (or your next-day self, perhaps via `/export`) what happened in the session without rereading the whole transcript.

### 15.9 Strategic Git checkpoints

Before risky tasks, ask explicitly:

> *"Before proceeding, make a commit with the message 'pre-refactoring checkpoint' so we have a safe return point."*

If something goes wrong, `git reset --hard` followed by that commit's hash takes you back to the starting point, discarding everything done afterwards (including uncommitted changes, so use it deliberately).

Claude Code also has a safety net of its own: at every prompt that starts a turn it saves a checkpoint of the files modified by its editing tools, and `/rewind` (aliases `/checkpoint` and `/undo`) or `Esc` pressed twice with the input box empty opens the menu to restore the code, the conversation or both. Checkpoints, however, do not track changes made through Bash commands, such as an `rm` or a `mv`, and they do not replace version control: for risky tasks the explicit commit remains the most reliable return point.

### 15.10 Conversation forks

From the rewind menu of [section 15.9](#159-strategic-git-checkpoints), pick an earlier message: you restore the conversation (and optionally the code) to that point and find the original prompt back in the input box, ready to be re-edited. This is useful when a prompt did not give the hoped-for result and you want to rephrase, but the later part of the conversation is rewound; if the box contains text, the double `Esc` merely clears it, saving the draft to the history.

When instead you want to try a different path **without losing** the conversation as it stands, the commands to know as of October 2026 are three, and since v2.1.212 they should no longer be confused with one another:

- `/branch` creates a branch of the conversation at this point and moves you there, preserving the original, which you find again with `/resume` (from the command line the equivalent is `claude --continue --fork-session`).
- `/fork` copies the conversation into a new background session, which you see in the agent view (section 15.13), while you keep working here; the command has behaved this way since v2.1.212.
- `/subtask` hands a side task to a subagent that inherits the whole conversation and reports the result back into this session: it is the behavior `/fork` had before v2.1.212.

### 15.11 Large-scale orchestration: dynamic workflows

Agent Teams (chapter 12) coordinate a few agents that talk to each other; when instead the work is broad and parallelizable on many fronts, Claude Code can climb one more step with **dynamic workflows**. These are orchestration scripts that the model itself generates and runs: instead of delegating one task to one subagent at a time, it writes a small program that launches dozens of subagents in parallel, collects their results and synthesizes them. The script runs in the background and the session stays responsive; above all, the intermediate results live in the script and not in the conversation context, which therefore does not swell.

There are three ways to set them in motion:

- The **`ultracode`** keyword inside a prompt starts a workflow for that single task, without changing the session settings (before v2.1.160 the word was `workflow`); asking in words also counts as an explicit request, for example "use a workflow". The keyword only counts in a prompt you type yourself: since v2.1.210 it starts nothing if it arrives from a webhook or from a pull request comment relayed into the session, and those who find it intrusive can disable it in `/config` (the Ultracode keyword trigger entry).
- **Ultracode** as a session setting lets Claude decide when a task deserves a workflow, and it plans one for every substantial request. Since v2.1.284 it is a separate switch in the `/effort` slider (toggled with `Tab`, or with `/effort ultracode on` and `off`): it no longer forces `xhigh` effort and stays on at any level, while starting with `claude --effort ultracode` also sets `xhigh`.
- **`/deep-research <question>`** is a ready-made workflow: it distributes web research across several sources, cross-checks them, votes on the claims and returns a report with citations.

On Pro plans dynamic workflows must first be enabled from the Dynamic workflows entry in `/config`. While they run, **`/workflows`** shows the progress (phases, active agents, tokens spent) and lets you pause or stop.

Size is governed on two levels. The first is a **guideline** that tells Claude how many agents to aim for, and it is advice, not a ceiling: `small` (fewer than 5 agents), `medium` (fewer than 10), `large` (fewer than 50) or `unrestricted`. The default is `medium`, whose threshold v2.1.271 lowered from 15 to 10 agents; since the same version, those on a Pro plan start from `small` instead. You change it from the Dynamic workflow size entry in `/config`, with `/config workflowSizeGuideline=small` or with the `workflowSizeGuideline` key in a settings file. The second level is the runtime's hard limits: by default at most sixteen agents work in parallel (fewer if the machine has few CPUs, and since v2.1.269 the `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` variable accepts values from 1 to 256) and a single run does not exceed a thousand agents in total. When a workflow plans more than 25 agents, or an estimate of over 1.5 million tokens, the progress line shows a `Large workflow` warning, which does not appear with Ultracode on because enabling it amounts to accepting large runs.

The flip side is cost: a task tackled as a workflow consumes far more tokens than the same request in a normal conversation, because it puts many models to work together. It is worthwhile when the scale of the problem truly justifies it, for example an audit that spans an entire monorepo, a migration across hundreds of files, or research that requires reading more than fits in a single context window. For the single targeted change, the main agent, with an optional subagent, remains the right choice. For the same reason Ultracode should be switched on for a large-scale work session and off right afterwards: on a subscription every request draws on the session and weekly limits, which run out sooner with the switch on. Before launching a workflow on the whole repository, the documentation suggests trying it on a small portion, a folder instead of the entire codebase, and checking in `/workflows` how many tokens each agent spends.

### 15.12 Giving a verifiable goal: `/goal`

There is a way to tell Claude not *what to do* but *when it is done*: the **`/goal`** command sets a completion condition and lets the model keep working, turn after turn, until that condition is met. After each turn an evaluator, a small and fast model (normally Haiku), checks whether the goal has been reached, so the loop does not go on forever. The evaluator returns one of three verdicts: *not yet* (Claude continues, using the rationale as a guide for the next turn), *reached* (the goal closes) or *impossible*, when it judges that the condition can never be met, and in that case too the goal closes on its own with the rationale in the transcript. You can still reset it at any time with `/goal clear`.

```
/goal all tests in test/auth pass and the lint is clean
```

It is the natural complement of verification-based workflows (write a failing test, then ask to make it pass): instead of checking at every step yourself, you delegate the check to an explicit condition. A few limits to keep in mind: the condition cannot exceed 4,000 characters, it is wise to add a safety clause such as "stop after N turns" for open-ended tasks, and the evaluator judges only what Claude exposes in the conversation, it does not run commands on its own. `/goal` does not change the permission mode: for the turns to proceed without you, auto mode is needed, otherwise Claude stops to ask as usual.

The loop is more robust than it seems, and it is worth knowing how it behaves when something goes wrong. An error that requires your intervention (authentication, exhausted credit, context that compaction cannot free, model unavailable) closes the goal with a warning; other errors leave it active, and in interactive sessions since v2.1.269 Claude Code retries on its own after an overload or a dropped connection, up to three times, or pauses the goal when facing a usage limit. If a subagent or a background command is still running, the evaluation slips to the next turn, and after 30 minutes of waiting a *check-in* kicks in, in which Claude checks the running tasks and stops the stuck ones (the interval is adjusted with `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`, and `0` disables both check-ins and automatic retries). It combines well with long-autonomy models such as Fable 5.1, to which it makes sense to assign a goal and let them work through to the result.

`/goal` is the simplest form of what [section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering) calls *loop engineering*: instead of steering every turn, you design the loop that works without you, that is, the finish condition, the verification that proves it and the limit that stops it. The dynamic workflows of the previous section add the parallel dimension, and the scheduled loops and background sessions of the next section move it outside the open session; in every case the design work remains yours, and a loop with a vague condition runs for a long time and consumes a lot without getting anywhere.

### 15.13 Beyond the terminal: parallel, scheduled and remote sessions

The whole book, so far, assumes a session open in a terminal with you in front of it. Over the course of 2026, however, Claude Code has multiplied the places where it can work: several sessions in parallel on the same machine, prompts repeated at intervals, scheduled runs in the cloud, local sessions driven from your phone. They are useful tools, but none is free: every extra session consumes the subscription limits like an interactive session, and every extra level of autonomy shifts control from the moment of execution to the moment of design. The details that follow are those of the documentation as of early October 2026, and several of these features are still in research preview.

#### Parallel sessions: worktrees and agent view

*In short: several sessions on the same machine, each in an isolated worktree, with the agent view to watch them from a single terminal.*

The problem with two sessions on the same repository is trivial and concrete: the changes step on each other's toes. The solution is `claude -w <name>` (long form `--worktree`), which starts Claude in an isolated git worktree under `.claude/worktrees/<name>`, that is, a separate checkout on its own branch; the repository needs at least one commit. Two terminals with two different names give two sessions that do not touch each other.

To avoid keeping ten terminals open there is the **agent view** (in research preview), which opens with `claude agents`: a screen with all the background sessions, divided into those that are working, those waiting for a reply from you and those that have finished. Every prompt typed there starts a new session; with the space bar you peek at the latest output and reply without entering, with `Enter` you attach to the full conversation. From the shell `claude --bg "<prompt>"` starts a background session directly, while inside a session `/background` (alias `/bg`) moves it to the background freeing the terminal, and `/fork` sends a copy of it to the background. Before modifying files, every background session moves itself into its own worktree. Sessions survive closing the terminal and suspending the computer, but they stop on shutdown, and the worktrees created by Claude are deleted together with the session: commit before removing it. The real limit is another one: ten sessions in parallel consume the quota about ten times faster than one, and your attention does not multiply the same way. Beyond three or four sessions, usually, the bottleneck becomes review.

#### Repeating a prompt: `/loop`

*In short: the same prompt repeated at intervals for as long as the session stays open.*

`/loop` is a bundled skill that repeats a prompt for as long as the session stays open: `/loop 5m check whether the deploy has finished` runs it every five minutes; without an interval Claude picks a wait between one minute and one hour each time, and without a prompt it runs a predefined maintenance prompt (continue pending work, tend to the branch's pull request, clean up), which can be replaced with a `.claude/loop.md` file. It is the right tool for watching a build or a review for a few hours. It is not a scheduler: it dies with the session and recurring tasks expire after seven days anyway. It also differs from `/goal`, which restarts the turn when the previous one finishes and stops when a condition is met, whereas `/loop` restarts when an interval expires.

#### Scheduled work: routines and Desktop tasks

*In short: scheduled runs without an open session, in the cloud with routines or locally with Desktop tasks.*

For a run that does not depend on an open session there are two routes. **Routines** (in research preview, on Pro, Max, Team and Enterprise plans) are saved configurations, with prompt, repository and connectors, that run on Anthropic's cloud infrastructure even with the laptop closed; they are created on claude.ai/code/routines, from the Desktop app or from the CLI with `/schedule`, for example `/schedule daily PR review at 9am`. Besides scheduling, with a minimum interval of one hour, they accept triggers via API and from GitHub events. The downside is that they run autonomously, with no permission requests, on a fresh clone of the repository and not on your local files, and that everything they do appears under your name: commits, pull requests, messages on connectors. They should therefore be limited to the repositories and connectors strictly necessary.

**Desktop scheduled tasks** are the local alternative: they have access to your files and your tools, but they only start while the app is open and the computer is awake. On waking, Desktop catches up on a single missed run from the last seven days, so a nine o'clock task may start at eleven at night, and the prompt must account for that.

#### Driving remotely: Remote Control

*In short: a session that runs on your machine, followed and steered from your phone or browser.*

Remote Control connects claude.ai/code or the Claude mobile app to a session that **keeps running on your machine**: file system, MCP servers and configuration stay local, and the phone or browser is only a window. It starts with `claude remote-control` (server mode), with `claude --remote-control` for an interactive session also usable from the terminal, or with `/remote-control` inside an existing session. The local process only makes outbound HTTPS requests and opens no inbound ports. It requires a subscription (API keys are not supported), does not work with Amazon Bedrock, Google Cloud Agent Platform or Microsoft Foundry nor behind a gateway, and assumes the computer stays on with the `claude` process running.

#### Cloud sessions

*In short: a session on an Anthropic virtual machine, working on a clone of the repository even with the laptop closed.*

A cloud session, on the other hand, runs on a virtual machine managed by Anthropic and continues even with the laptop closed. It starts from claude.ai/code (Claude Code on the web), from the Code tab of the mobile app, from Desktop by choosing **Cloud** instead of **Local**, or from the terminal with `claude --cloud "<task>"`, which replaces the old `--remote`, still accepted as a deprecated alias. The machine clones the GitHub remote at the current branch, not your checkout, so local commits must be pushed first. The reverse step is `claude --teleport` (or `/teleport` inside a session), which brings the conversation and branch of a cloud session into the terminal; the opposite, sending an already started local session to the cloud, is not possible. Cloud sessions share usage limits with the rest of the account and, to clone and open pull requests, require GitHub.

#### Desktop app and Agent SDK

*In short: a graphical interface for the same mechanisms and a library to bring the agentic loop inside an application of your own.*

The **Desktop app** (macOS and Windows, Linux in beta) has a Code tab with isolated parallel sessions, visual diff review, preview of the running application and pull request monitoring: it is the natural choice for those who prefer a graphical interface, and it gives access to the same mechanisms described above. The **Agent SDK**, finally, exposes the same agentic loop as Claude Code as a Python and TypeScript library, with tools, permissions, sessions and hooks, and is what you need when the agent has to live inside an application of your own. For products intended for others, unless approved, Anthropic requires authentication with an API key and not with the claude.ai login.

| Mode | Where it runs | When to use it | Main limits |
|---|---|---|---|
| `claude -w` | Your machine, worktree | Two or three parallel tasks followed by you | One terminal per session |
| Agent view (`claude agents`, `--bg`) | Your machine, in the background | Several independent tasks to keep an eye on | Research preview; stops on shutdown; multiplied quota |
| `/loop` | Open session | Polling builds, deploys, PRs | Dies with the session; expires after 7 days |
| Desktop tasks | Your machine, app open | Recurring work on local files | Computer awake; catches up on a single run |
| Routines (`/schedule`) | Anthropic cloud | Recurring or event-driven work, without you | Research preview; fresh clone; no permission requests |
| Remote Control | Your machine | Following a local session from your phone | Subscription only; computer on |
| Cloud session (`--cloud`) | Anthropic cloud | Long tasks to launch and resume elsewhere | Requires GitHub; consumes the account limits |
| Agent SDK | Your process | Agents inside an application of your own | Code to write and maintain; with a subscription it draws on the plan limits (see Appendix A, Agent SDK entry) |

The practical rule is conservative: start from the interactive session and move to a more autonomous mode only when the task is repetitive, verifiable and has a clear finish condition. If you could not write the `/goal` for a piece of work, that work is not ready to run overnight in the cloud.

---

> ← [14. Plugins: distributable packages](14-plugins.md) | [Index](README.md) | [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) →
