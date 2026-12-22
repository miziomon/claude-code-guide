# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Essential commands and shortcuts](04-commands.md) | [Index](README.md) | [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) →

---

## 5. Plan Mode: think before you write

**Plan Mode** is probably the most important feature to master for safe use of Claude Code. It is an analysis-only mode in which Claude reads the project, can run exploratory shell commands and proposes a plan, but **does not modify any file** until you explicitly approve.

### 5.1 Why it matters

Without Plan Mode, Claude tends to be extremely fast at executing: you ask for a "small fix" and find yourself with 12 files modified in 15 seconds. Plan Mode reverses this flow, because it gets you to think first and only then to execute.

### 5.2 How to activate it

`Shift+Tab` **cycles** through the permission modes (`default → acceptEdits → plan`, then `bypassPermissions` and `auto` when they are available, as explained in [section 4.7](04-commands.md#47-keyboard-shortcuts)). To activate Plan Mode starting from `default` mode you press it twice: the first press goes to `acceptEdits`, the second to `plan`. From `auto`, which since v2.1.284 is the starting mode of interactive sessions on all plans, the first press takes you back to `default`, so three presses are needed. The current state is shown in the prompt bar as `⏸ plan mode on`. Alternatively, regardless of the current mode, you can use the explicit **`/plan`** command to enter directly, optionally followed by the description of the task (`/plan fix the authentication bug`).

Plan Mode can also be chosen from the start: `claude --permission-mode plan` launches the single session already in planning, while `"defaultMode": "plan"` in `.claude/settings.json` makes it the initial mode of terminal sessions for that project.

> **Windows note**: if `Shift+Tab` does not change mode, because the runtime does not enable VT input mode, the cycle is bound to `Alt+M`; in any case the `/plan` command remains available.

### 5.3 Tools available in Plan Mode

Claude uses the reading and search tools:

- `Read` to read files; `Glob` and `Grep` to search, but only on Windows, because since v2.1.117 on macOS, Linux and WSL they are not part of the default set and Claude searches with `find` and `grep` through `Bash`
- `WebFetch`, `WebSearch`: online search
- `Agent` (the tool once called `Task`): delegating research to subagents

**`Bash` is also allowed**, for exploratory commands, and how it is handled depends on the session. If auto mode is available and the `useAutoModeDuringPlan` setting is on, as it is by default, the auto mode classifier examines the commands on your behalf: approved ones run, rejected ones are blocked. If auto mode is not available, or you have set `useAutoModeDuringPlan` to `false`, commands outside the built-in set of read-only commands ask for your approval.

**File modifications remain blocked** (`Edit`, `Write`, `NotebookEdit`) until the plan is approved. There is a single exception: in interactive terminal sessions started with the `bypassPermissions` mode available in the cycle, Claude still receives the instruction not to modify anything, but Claude Code no longer enforces the blocks.

### 5.4 Example workflow with Plan Mode

```
[/plan, or Shift+Tab until "plan mode on"]

Prompt: "I need to migrate the logging system from error_log() to Monolog.
Analyze all occurrences and propose an incremental migration plan."

Claude responds with:
- List of the 23 files involved
- Migration strategy in 4 phases
- Risks and points of attention
- Complexity estimate for each phase

[Review the plan]
[If ok: choose a "Yes" option in the approval menu]
[Claude executes the plan]
```

To survey the occurrences of `error_log()` Claude runs `grep` through `Bash`: in a session with auto mode available, as explained in [section 5.3](#53-tools-available-in-plan-mode), the classifier approves read-only commands on its own and asks you nothing.

#### Approving (or rejecting) the plan

When the plan is ready, Claude presents it and asks how to proceed with a three-item menu:

- **Yes, and use auto mode**: approves and continues in auto mode. If auto mode is not available for the session, the item becomes **Yes, auto-accept edits**; if you started the session with the `bypassPermissions` mode available, it offers to switch to that.
- **Yes, manually approve edits**: approves, but every edit will be submitted to you one by one.
- **No, keep planning**: stays in Plan Mode and you tell Claude what to change.

Before choosing you can press `Ctrl+G` to open the plan in your text editor and correct it directly. If you enable the `showClearContextOnPlanAccept` setting, a fourth item appears at the top of the menu that approves the plan and at the same time clears the context accumulated during planning, useful when the exploration has filled the window. Beware of `Shift+Tab`: pressed in Plan Mode it **exits without approving** the plan, because it merely moves to the next mode in the cycle. Once approved, to go back to planning just re-enter with `Shift+Tab` or prepend `/plan` to the next prompt.

### 5.5 opusplan: the right model for the right job

Plan Mode is at its best when the model has high reasoning capabilities for analyzing a complex problem. Once the plan is approved, however, execution is often more mechanical work: applying repetitive edits, writing code following a pattern already defined, running commands. The same power is not needed for the two phases, and that is exactly where the idea behind **`opusplan`** comes from.

`opusplan` is a model alias that uses **Opus during Plan Mode** and **automatically switches to Sonnet for execution**. You activate it like this:

```bash
# During a session
/model opusplan

# At launch
claude --model opusplan

# In settings.json (persistent)
{ "model": "opusplan" }
```

From that moment Claude uses Opus when you enter `/plan`, then returns to Sonnet as soon as you approve the plan and move on to action.

>
> **`opusplan` and the 1M window.** In plan mode, `opusplan` uses the **same context window as the `opus` alias**, not a fixed reduced value. What this means depends on the model the aliases point to:
>
> - With the current models of the Anthropic API (Opus 5.5 for planning, Sonnet 5.5 for execution, see [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline)) both phases have the native 1M window, on all plans and with no extra configuration.
> - If you have pinned the aliases to models that require the million explicitly (Opus 4.6 and Sonnet 4.6), or if you work through a cloud provider that exposes a smaller window, planning stays at 200K. To force 1M on **both** phases use the **`opusplan[1m]`** alias, also selectable from `/model` since v2.1.265 ([official source](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> Alternatively, `claude --model opus[1m]` (or `/model opus[1m]` in session) puts everything on Opus at 1M: you pay for Opus during execution too, so keep it for the cases that justify it (cross-module audits, refactors that span dozens of files). For everyday work, `opusplan` remains the right choice.
>

#### Why it makes sense (token economy)

Opus costs **more than Sonnet** per token, both in input and in output: as of October 2026, on the Anthropic API, Opus 5.5 costs 4/20 dollars per million tokens and Sonnet 5.5 2/10, that is, twice as much. How much planning weighs on the total depends on the planning/execution mix of your session, and Anthropic publishes neither estimates nor official percentages; it is in execution (file reading, code writing, tool output), however, that the bulk of the mechanical work usually accumulates. Letting Opus do the heavy thinking only where it is really needed, that is, in planning, and delegating execution to Sonnet noticeably reduces the overall bill without losing quality where it counts, with appreciable savings when sessions are balanced between the two phases. To measure actual consumption in real time, see the [`/context` command in chapter 8](08-context.md#8-context-management).

#### The principle: Opus is not always needed

There is a widespread tendency to "always use the best model", presuming that Opus produces better output in every scenario. It is not so: Opus is the best model **for complex reasoning**, not for every task. For a variable rename, the application of an already-decided pattern, a regex-driven mechanical refactor, Sonnet is perfectly adequate and much faster at generating the output.

> Calling Opus for a repetitive edit is like running the full end-to-end test suite to verify the change of a constant: you pay time and tokens for a guarantee you do not need.

The "right model for the right job" principle is an asset, not a limitation: it helps you build economically sustainable sessions without sacrificing quality in the phases that require it.

#### When NOT to use it

`opusplan` is not always the right choice:

- **Simple, well-defined tasks**: an isolated bug fix, a change to a single file. Sonnet alone is more than sufficient, and activating opusplan would make you use Opus needlessly if you enter Plan Mode by reflex.
- **Sessions in which you never enter Plan Mode**: opusplan only makes sense if you use `/plan`. If you always work in direct mode, you would only use Sonnet even with opusplan active, and at that point you might as well set `sonnet` directly.
- **Plans with Opus already included (e.g. Max)**: if you are on a plan where Opus is included with no extra marginal cost, the "savings" do not materialize on the bill. It remains useful for discipline (Opus only where needed), but the economic driver fades.

#### Availability

`opusplan` is today a stable built-in alias, listed in the [official table of model aliases](https://code.claude.com/docs/en/model-config#model-aliases) alongside `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` and `opus[1m]`. Note that `opusplan` works on the Opus and Sonnet pair: it does not involve Fable, which `fable` and, where available, `best` point to. If you do not find it, update Claude Code: `claude --version` and then `claude update`.

---

> ← [4. Essential commands and shortcuts](04-commands.md) | [Index](README.md) | [6. Prompt engineering: writing effective prompts](06-prompt-engineering.md) →
