# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Essential commands and shortcuts](04-commands.md) | [Index](README.md) | [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) →

---

## 5. Plan Mode: think before you write

In **Plan Mode** Claude reads the project, can run exploratory shell commands and proposes a plan. File edits stay blocked until you approve. It's probably the first feature to learn if you want to use Claude Code safely.

### 5.1 Why it matters

Without Plan Mode Claude executes right away: you ask for a "small fix" and find yourself with 12 files modified in 15 seconds. With Plan Mode you reason about the plan first, then touch the code.

### 5.2 How to activate it

There are three ways to enter it:

- **`/plan`** works from any permission mode. You can add the task right away: `/plan fix the authentication bug`.
- **`Shift+Tab`** moves to the next permission mode. Press it until the prompt bar reads `⏸ plan mode on`.
- **`claude --permission-mode plan`** starts the session already in planning.

The `Shift+Tab` cycle is `default → acceptEdits → plan`, then `bypassPermissions` and `auto` when they are available (see [section 4.7](04-commands.md#47-keyboard-shortcuts)). So from `default` it takes two presses. From `auto`, which as of v2.1.284 is the starting mode on all plans, it takes three, because the first one goes back to `default`.

> **Always check the indicator**: if the session started in fullscreen mode, with a terminal at least 110 columns wide, `/plan` may open the plan in a sidebar. In that case you stay in the permission mode you were in, `Shift+Tab` skips `plan` and edits are **not** blocked. If you don't see `plan mode on`, exit and restart with `claude --permission-mode plan`.

To start all of a project's terminal sessions in Plan Mode, set `"defaultMode": "plan"` inside `permissions` in `.claude/settings.json`.

> **Windows note**: if `Shift+Tab` doesn't change mode, use `Alt+M` or the `/plan` command. It happens when the runtime doesn't enable VT input mode.

### 5.3 Tools available in Plan Mode

Claude uses the reading and search tools:

- `Read` to read files
- `Glob` and `Grep` to search, but only on Windows: as of v2.1.117, on macOS, Linux and WSL Claude searches with `find` and `grep` through `Bash`
- `WebFetch` and `WebSearch` for online research
- `Agent` (the tool once called `Task`) to delegate research to subagents, when Claude finds it useful

**`Bash` is allowed too**, for exploratory commands. Who checks them depends on the session:

- If auto mode is available, its classifier examines them in your place: approved ones run, rejected ones are blocked. This is the default behavior, controlled by the `useAutoModeDuringPlan` setting.
- If auto mode isn't available, or you've set `useAutoModeDuringPlan` to `false`, Claude Code asks for your approval. Commands it recognizes as read-only are the exception.

**File edits** (`Edit`, `Write`, `NotebookEdit`) stay blocked until the plan is approved. The block covers only these tools: a shell command that runs during planning can still change files.

There is one case where the block doesn't apply: interactive terminal sessions started with the `bypassPermissions` mode available in the cycle. Claude still receives the instruction not to modify anything, but Claude Code doesn't enforce it.

### 5.4 Example workflow with Plan Mode

```
[/plan, or Shift+Tab until "plan mode on"]

Prompt: "I need to migrate the logging system from error_log() to Monolog.
Analyze all occurrences and propose an incremental migration plan."

Claude responds with:
- List of the 23 files involved
- Migration strategy in 4 phases
- Risks and things to watch out for
- Complexity estimate for each phase

[Review the plan]
[If ok: choose a "Yes" option in the approval menu]
[Claude executes the plan]
```

To find the occurrences of `error_log()` Claude runs `grep` through `Bash`. If auto mode is available, the classifier approves read-only commands on its own and asks you nothing.

#### Approving (or rejecting) the plan

When the plan is ready, Claude presents it and asks how to proceed with a three-item menu:

- **Yes, and use auto mode**: approves and continues in auto mode. If auto mode isn't available, the item becomes **Yes, auto-accept edits**. If you started the session with the `bypassPermissions` mode available, it offers to switch to that.
- **Yes, manually approve edits**: approves, but every edit will be submitted to you one by one.
- **No, keep planning**: stays in Plan Mode and you tell Claude what to change.

Before choosing you can press `Ctrl+G` to open the plan in your text editor and correct it.

> **Watch out for `Shift+Tab`**: at this menu it **approves the plan**. To leave without approving, press `Esc` first, then `Shift+Tab`. When the menu isn't open, on the other hand, `Shift+Tab` leaves Plan Mode and moves to the next mode in the cycle.

If the exploration has filled the context window, the `showClearContextOnPlanAccept` setting is useful. It adds a fourth item at the top of the menu, which approves the plan and also clears the context accumulated during planning.

After approval, to go back to planning, re-enter with `Shift+Tab` or put `/plan` in front of the next prompt.

### 5.5 opusplan: the right model for the right job

Analyzing a complex problem takes a model that reasons well. Executing a plan that's already approved is often more mechanical work: repetitive edits, code that follows a pattern already defined, commands to run.

**`opusplan`** is a model alias that follows this split: it uses **Opus during Plan Mode** and switches to Sonnet on its own when you approve the plan. You activate it like this:

```bash
# During a session
/model opusplan

# At launch
claude --model opusplan

# In settings.json (persistent)
{ "model": "opusplan" }
```

>
> **`opusplan` and the 1M window.** In Plan Mode `opusplan` uses the **same context window as the `opus` alias**. How big it is depends on the models the aliases point to:
>
> - With the current models of the Anthropic API (Opus 5.6 for planning, Sonnet 5.6 for execution, see [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline)) both phases have the 1M window, on all plans and with no configuration.
> - If you've pinned the aliases to Opus 4.6 and Sonnet 4.6, the window stays at 200K. To get 1M in both phases use the **`opusplan[1m]`** alias, also selectable from `/model` as of v2.1.265 ([official source](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Alternatively, `claude --model opus` (or `/model opus` in the session) puts everything on Opus. You pay for Opus during execution too, so keep it for the cases that justify it, such as a cross-module audit or a refactor that spans dozens of files.
>

#### Why it makes sense (token economy)

As of December 2026, on the Anthropic API, Opus 5.6 costs $4/$20 per million tokens (input/output) and Sonnet 5.6 costs $2/$10, which is half as much. Most of the tokens usually pile up during execution: reading files, writing code, tool output. If you hand that to Sonnet and keep Opus for the plan, the bill goes down.

By how much depends on how you split the session between the two phases: Anthropic doesn't publish estimates. If the conversation is compacted during planning, Opus writes the summary too, and it can cost more. To measure consumption in real time use [`/context`, in chapter 8](08-context.md#8-context-management).

#### The principle: Opus is not always needed

It's easy to think you should always use the best model. But Opus makes a difference on **complex reasoning**, not on every task. For renaming a variable, applying a pattern already decided or doing a regex-driven refactor, Sonnet is adequate and faster.

> Calling Opus for a repetitive edit is like running the full end-to-end test suite to check a change to a constant: you pay time and tokens for a guarantee you don't need.

#### When NOT to use it

- **Simple, well-defined tasks**: for an isolated bug or a change to a single file Sonnet is enough. With `opusplan` on, you would use Opus needlessly every time you enter Plan Mode out of habit.
- **Sessions without Plan Mode**: if you never plan, `opusplan` uses only Sonnet. You might as well set `sonnet`.
- **You're on a subscription**: Opus is included in the plan, so you save nothing on the bill. At most you use up your usage limits more slowly.

#### Availability

`opusplan` is listed in the [official table of model aliases](https://code.claude.com/docs/en/model-config#model-aliases) alongside `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` and `opus[1m]`. It works on the Opus and Sonnet pair: it doesn't involve Fable, which you choose with `fable`. If you can't find it, check the version with `claude --version` and update with `claude update`.

---

> ← [4. Essential commands and shortcuts](04-commands.md) | [Index](README.md) | [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) →
