# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) | [Index](README.md) | [9. Security, permissions, and guardrails](09-security.md) →

---

## 8. Context management

The context window is Claude Code's most precious resource, and the one many people manage worst. This chapter shows what fills it, how the model's work gets worse when it is too full and how to step in before that happens.

### 8.1 What context is and why it matters

The **context** is everything the model sees in a single turn:

- Claude Code's system prompt
- the loaded `CLAUDE.md` files
- the conversation history
- tool output and the contents of the files read
- the definitions of the active skills and MCP tools

It is measured in **tokens**. With current models, from Opus 4.7 onward, a million tokens holds about 555,000 English words, or 2.5 million characters. With earlier models it was about 750,000 words.

As of December 22, 2026, there are two window sizes in Claude Code:

- **1,000,000 tokens**: the native window of Fable, Sonnet 5 and later, Opus 4.7 and later, and Haiku 5.5. They use it without suffixes or configuration, on Bedrock, Google Cloud and Foundry too (see 8.7).
- **200,000 tokens**: the window of Haiku 4.5, and of Opus 4.6 and Sonnet 4.6 without the `[1m]` variant. It also applies where the window is capped, as in some gateways or with `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

Don't confuse the model's window with the **auto-compact window**. That is the threshold beyond which Claude Code summarizes the conversation. On 1M models the default is 400,000 tokens (see 8.5).

A large window does not guarantee constant performance. Anthropic has documented **context rot**: as the tokens grow, the model becomes less accurate and worse at retrieving information. It's not a bug, it comes from the transformer architecture. Every token is related to all the others, and the relationships grow quadratically. In practice, a model with its context at 90% does not work like a fresh one at 10%.

So don't load everything to see what happens. Choose what goes in, what goes out and when to start over. Today this discipline is called *context engineering*. [Section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering) traces its history, [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choosing-what-goes-into-the-window) applies it to writing prompts.

### 8.2 What weighs in the context

Before your first prompt, a session has already loaded a certain number of tokens. Other items are added while you work.

**Always present, from startup**

| Category | Indicative weight |
|---------|----------|
| System prompt | ~4,200 tokens |
| Environment info (cwd, OS, shell, git status) | ~280 tokens |
| MCP tools (deferred) | ~120 tokens (names only, schemas on demand) |
| `MEMORY.md`, the Auto Memory index (if enabled) | up to ~10,000 tokens (max 200 lines / 25 KB) |
| Hierarchical `CLAUDE.md` files, in full | depends on length |
| Skill descriptions (only skills the model can invoke) | overall budget equal to 1% of the window; max 1,536 characters per skill |

**Added during work**

| Category | Indicative weight |
|---------|----------|
| Rules with `paths:`, only when Claude reads, writes or edits a matching file | depends on length |
| Tool results (files read, Bash output, etc.) | highly variable, often the biggest item |
| Conversation (your prompts + responses) | variable |

> The values are indicative and come from the [Explore the context window](https://code.claude.com/docs/en/context-window) page of the documentation. They change with the session, the model and the configuration. To measure yours, use `/context`.

Three categories deserve attention.

**1. `CLAUDE.md` files are loaded in full every session.** The prompt cache (see 8.10) cuts their cost in later turns, but not the space they take up. Anthropic recommends keeping each file under **200 lines**: beyond that, you use up tokens and the model gets worse at following the instructions. If yours has 400, move part of it into skills, project documentation or `CLAUDE.local.md`. Instructions that concern only one part of the code can become rules in `.claude/rules/` with `paths:` frontmatter. They load only when Claude works on the matching files (see [section 7.5](07-memory.md#75-hierarchical-claudemd)).

**2. Installed skills take up context even if you don't use them.** The full content comes in only when a skill is invoked, but the description is always there: the model needs it to decide whether to use the skill. The list has a budget equal to 1% of the context window, and each entry is truncated at 1,536 characters. If there are too many skills, Claude Code removes the descriptions of the ones you invoke least and leaves only the name. The keywords needed to pick the right skill go with them.

With 50 skills installed "just in case" the window doesn't run out, but automatic activation is less reliable than with 10 well-chosen ones. Install only the ones you use. For the others you have two options:

- `disable-model-invocation: true` in the frontmatter, which removes the description from the context too;
- the `skillOverrides` setting, which leaves the file alone. With `"name-only"` only the name remains. With `"user-invocable-only"` only you can invoke the skill, with `/name`.

**3. Tool results are the category that grows the most.** Reading 30 PHP files to look for a pattern can cost more than 50,000 tokens. A verbose `npm run build`, even more. This is where subagents (see 8.6) save the most space.

### 8.3 Signals of a saturated context

When the context gets close to the limit, the model's behavior changes:

- **It forgets things already said.** It ignores a decision made two turns earlier or repeats explanations it has already given.
- **It responds more slowly.** It has more tokens to process.
- **It makes mistakes it didn't make before.** It uses the wrong convention, mentions a file that doesn't exist, proposes code inconsistent with the project.

If you have set up a status line with a context indicator, you see it there too. The `used_percentage` field refers to the auto-compact window. For the full window, calculate `total_input_tokens * 100 / context_window_size`.

> **What not to do.** The instinctive reaction is to explain again, or to repeat the prompt with more detail. That adds more text to a context that is already full. Run `/context` instead, see what is taking up space and use `/compact` or `/clear`. See 8.4 and 8.5.

### 8.4 The `/context` command: reading and acting

`/context` tells you how much context you are using, before the problem shows in the responses. It displays:

- the **percentage of context used**, calculated on the auto-compact window and not on the model's
- the **breakdown by category**: system prompt, CLAUDE.md, skills, conversation, files read, tool output

In the terminal you see a colored grid, where each cell is a portion of the window. Alongside it are the legend, the list of loaded `CLAUDE.md` and memory files and some suggestions: heavy tools, bloated memory, remaining capacity. If the conversation exceeds the window, a warning says by how much and which command frees space.

In fullscreen mode the per-item detail is collapsed, and `/context all` expands it. The skills line shows the size of the list after the budget cut, which is what the model actually receives.

The example below is a simplified sketch, not the real output. It refers to a 1M model with the default auto-compact window of 400,000 tokens:

```
/context

Context usage: 21% (84,000 / 400,000 tokens)

  System prompt:           ~4,200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 levels):    ~2,800 tokens
  Skills (8 active):       ~3,100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18,000 tokens
  Tool results:           ~54,800 tokens
```

#### Strategic reading by category

Look at where the weight is, because the remedy changes:

- **Tool results above 50% of the total**: you have read many files or run verbose commands. Use `/compact`, which keeps decisions and key files and discards the rest.
- **Bloated conversation**: you have mixed too many tasks, or you are carrying old clarifications along. If you are changing task, use `/clear`.
- **High system prompt, CLAUDE.md and skills**: this is the session's fixed weight, and neither `/compact` nor `/clear` reduces it. Review how many skills you have active, how long your `CLAUDE.md` files are and how much `MEMORY.md` has grown.

#### Indicative thresholds

Current models have a 1-million-token window, but filling it is rarely a good idea. Accuracy drops as the number of tokens rises, and every turn resends the whole conversation. So think in tokens, not in percentages: `/context` shows both.

| Tokens in use | What to do |
|------|-------------|
| Up to 100,000 | Work normally |
| 100,000-200,000 | Finish the current task, then `/compact` before opening a related one |
| Over 200,000 | Step in: `/compact` to keep the thread, `/clear` if you change topic |
| About 367,000 | Claude Code compacts on its own, with the default window |

With the default window of 400,000 tokens, 100,000 and 200,000 correspond to 25% and 50% in `/context`. With `/autocompact 1M` they become 10% and 20%.

> **Where these numbers come from.** The 367,000 tokens come from the documentation. The other thresholds are the author's, from sessions on medium-sized PHP and JS code: Anthropic doesn't publish official ones. Use them as a starting point.

#### Choosing the window with `/autocompact`

`/autocompact` with no arguments shows the current value. With a value between 100K and 1M you decide when Claude Code compacts on its own:

| Command | When to use it |
|------|-------------|
| `/autocompact auto` | The default value, 400,000 tokens. Fine for almost all projects |
| `/autocompact 200k` | Short, separate tasks, or usage to keep down: requests stay smaller |
| `/autocompact 1M` | A single job that has to hold many files together (see 8.7). Compacts at around 967,000 tokens |
| `/autocompact 100k` | Haiku 5.5, which costs five times as much beyond 100,000 prompt tokens |

To decide, ask yourself three questions:

- **Do you need all the material together?** If so, raise the window. If you need one piece at a time, leave it on `auto`.
- **Do you need the content or only the answer?** If the conclusion of a search is enough, have a subagent do it (see 8.6): the files it reads stay in its context.
- **Has the task changed?** Then you don't need more space, you need `/clear`.

The choice applies to the model in use and stays saved. When the work that called for 1M is done, go back to the default with `/autocompact auto`.

#### When to launch `/context`

- **Before a heavy task**, such as Plan Mode on a large area or an audit of many files. If you are already starting from 200,000 tokens, it's better to know right away.
- **When the model slows down or makes mistakes.** Before concluding that "Claude is stupid today", check the context.
- **Every 30-40 minutes in long sessions**, even without signals.

### 8.5 Compression: `/compact` and `/clear`

- **`/compact`** summarizes the conversation and keeps decisions and key context. You keep working with the thread of the conversation, but with far fewer tokens. Use it mid-session, when you close one phase and open a related one.

  You can tell it what to focus on:

  ```
  /compact keeping the architectural decisions
           of the auth refactor and the pattern
           adopted for rate limiting
  ```

  Without instructions, Claude decides what is important. With Sonnet 5.6, also ask it to keep the file paths, which it can lose in the summary (see [Appendix D](appendix-d-models.md#appendix-d--model-timeline)).

- **`/clear`** opens a new session. `CLAUDE.md`, skills, system prompt and Auto Memory remain, because they are not part of the conversation. Use it when you change task and need nothing from the previous one. The aliases `/reset` and `/new` do the same thing. With `/clear name` you give the previous conversation a label, and you get it back with `/resume`.

A typical day:

```
[Morning start]
> Refactor the auth module to use JWT
[2 hours of work, /context says 230,000 tokens]

/compact keeping the decision to use JWT with refresh token rotation

[Opening a new phase]
> Now add unit tests for the new auth module

[Afternoon, completely different task]
/clear

> Update the API documentation to reflect the endpoint change
```

#### Auto-compact: when compaction starts on its own

If you don't step in, Claude Code compacts on its own near the threshold, with the same mechanism as `/compact`. So a full window doesn't end the session. The timing depends on the model:

- **Models with native 1M**: the default value, `auto`, is 400,000 tokens and compaction kicks in at around 367,000. The source is the [model configuration](https://code.claude.com/docs/en/model-config) page.
- **Opus 4.6 and Sonnet 4.6 without `[1m]`**: they compact at the 200,000 boundary.

The 400,000 value arrived with v2.1.334, in a gradual rollout. Before that, compaction kicked in at around 967,000 tokens. The exception is a conversation already beyond 400,000 tokens: if you resume it, it uses the whole 1M window until the first compaction.

Automatic compaction often arrives in the middle of a task and decides on its own what to keep. Get ahead of it with a targeted `/compact` at the end of a phase.

You can move the threshold in three ways:

- **`/autocompact`** with a value, as seen in section 8.4. It applies immediately and to later sessions with the same model.
- **`--autocompact`** at startup, for a single session, without changing the saved setting.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, meant for scripts and cloud environments. It accepts a number of tokens such as `500000`, also in the form `500k`, and takes precedence over command, flag and setting.

Claude Code saves the choice in the user settings, under `modelSettings`, separately for each model. So if you move from Opus 5.5 to Opus 5.6 you have to set it again. It's also in `/config`, on the "Auto-compact window" line. For a single threshold across all models, write the `autoCompactWindow` key in the settings file.

Three other variables control compaction:

- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` sets the percentage of the auto-compact window at which to compact. For the same window it can only make it happen earlier. Careful, though: on models with native 1M it also brings the default window back to 1M. With 50 you compact at about 500,000 tokens, not at 200,000.
- `DISABLE_AUTO_COMPACT=1` turns off automatic compaction, including idle compaction, and leaves `/compact` available.
- `DISABLE_COMPACT=1` turns them all off.

**Idle compaction** is on by default. If you leave a conversation above 200,000 tokens idle for almost an hour, Claude Code summarizes it before the cache expires. When you come back you'll find a summary in place of the conversation. It happens only with the one-hour cache, so normally with a subscription within the included usage (see 8.10). To turn it off, use the "Idle compaction" line in `/config` or `"idleCompaction": false` in the settings.

#### What survives compaction

Compaction replaces the history with a summary, but not everything ends up in the summary. The two tables condense the [Explore the context window](https://code.claude.com/docs/en/context-window) page as of December 2026.

**Stays or comes back on its own**

| Element | After compaction |
|--------|---------|
| System prompt and output style | Remain unchanged |
| Root `CLAUDE.md` and rules without `paths:` | Reloaded from disk |
| Auto Memory | Reloaded from disk |
| Plan written in Plan Mode | Reloaded from disk |
| List of skill descriptions | Reloaded |

**Shrinks or comes back in part**

| Element | After compaction |
|--------|---------|
| Rules with `paths:` and subfolder `CLAUDE.md` files | Summarized; they come back when Claude rereads a matching file |
| Files read or modified | The paths of at most five files remain, the most recent among the modified ones; Claude rereads them if needed |
| Invoked skills | Re-injected, up to 5,000 tokens per skill and 25,000 in total |
| Context added by hooks | Summarized with the rest |

If a rule has to survive compaction, move it to the root `CLAUDE.md` or remove its `paths:` frontmatter. In a long skill, put the most important instructions at the beginning, because truncation keeps the first part of the file. For finer control there is the `SessionStart` hook with the `compact` matcher, which re-injects context after every compaction (see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)).

#### Compacting only a part and picking up the thread

To summarize only part of the conversation, use `/rewind`. Select a message and choose **Summarize from here** for the part that follows, or **Summarize up to here** for the part before it. The rest stays intact.

`/recap` generates a session recap of at most 400 characters, to read in the terminal. It doesn't replace the history, so it doesn't free context. It helps you pick up the thread after a break. Claude Code also shows it on its own, when you come back to the terminal after a few minutes.

If the work has to move to another folder, another tool or a colleague, there is Matt Pocock's `handoff` skill. It summarizes the conversation in a document, saved in the system's temporary folder, from which another agent can pick up. It's in [section 10.3.6](10-skills.md#1036-mattpocockskills).

### 8.6 Subagents: the structural strategy

You use `/compact` and `/clear` when the context is already full. Subagents keep it from filling up. According to Anthropic's documentation, they let you *"preserve context by keeping exploration and implementation out of your main conversation"*. [Chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work) explains them in detail. In short:

1. The main agent delegates a task to a subagent, either built-in like `Explore` or custom.
2. The subagent works in a **separate window**, with its own tools and instructions.
3. At the end it returns only a summary: not the 30 files read, not the 80 KB of build output.

It pays off most in three cases:

- **Pattern search across many files.** Take the request *"Find all the PHP functions that lack nonce verification in the plugin"*. The main agent would read ~50 files and keep them in context. With a subagent you get a summary of 7 vulnerable functions, with file and line.
- **Large-scale audits.** For the code review of a plugin, three parallel subagents (security, performance, style) produce three summaries. The main agent aggregates them without seeing the individual files.
- **Exploring an unknown area.** Before a refactor, ask `Explore` to *"understand how the notifications module is structured"*. You get a summary of about 1,500 tokens in place of 60,000 tokens of code.

If you realize you have read 30 files to produce 200 tokens of output, it was a job for a subagent.

### 8.7 Models with 1M token window: when to switch

On current models the 1M window is already there, on the API and in Claude Code. The `[1m]` suffix is needed only for Opus 4.6 and Sonnet 4.6. Claude Code, however, compacts at around 367,000 tokens: to use the whole window you need `/autocompact 1M`.

On the API, from the 4.6 generation onward, the price per token is the same at 200K and at 1M. The only exception is Haiku 5.5, whose rates go up fivefold beyond 100K prompt tokens. You still pay for all the tokens you use, though, and a large context costs you in the model's attention (see context rot in [section 8.1](#81-what-context-is-and-why-it-matters)).

#### Models with native 1M (December 2026)

| Model | Window in Claude Code | Notes |
|---|---|---|
| Fable 5.2, Fable 5.1, Fable 5 | Native 1M | `fable` points to Fable 5.2 |
| Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | Native 1M | `opus` points to Opus 5.6 |
| Sonnet 5.6, Sonnet 5.5, Sonnet 5 | Native 1M | `sonnet` points to Sonnet 5.6 |
| Haiku 5.5 | Native 1M | `haiku` points to Haiku 5.5; prompts over 100K tokens cost more |
| Opus 4.6, Sonnet 4.6 | 200K, 1M with `[1m]` | On some plans it requires usage credits |
| Haiku 4.5 | 200K | No 1M variant |

#### Activation syntax for the models that require it

For Opus 4.6 and Sonnet 4.6, add the suffix to the model name:

```bash
# During a session
/model claude-opus-4-6[1m]

# At startup from the terminal
claude --model "claude-sonnet-4-6[1m]"

# Environment variable (default for every new session)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **Current status (verified December 22, 2026 against the [official documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows) and the [Claude Code model configuration](https://code.claude.com/docs/en/model-config)).** With `[1m]`, Opus 4.6 is included in the Max, Ultra, Team and Enterprise plans and requires usage credits on Pro. Sonnet 4.6 requires them on all subscription plans. On the pay-as-you-go API both are accessible.
>
> Behind an LLM gateway the effective window depends on how the gateway is configured. If it stops at 200K, set `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`: that way Claude Code compacts before going over the limit. For the latest status see the [official models table](https://platform.claude.com/docs/en/models/overview).

#### When it makes sense to use the whole 1M window

Today's choice is between the default 400,000 tokens and `/autocompact 1M`. It's worth raising the threshold in cases like these:

- **Audit of a plugin with over 80 PHP files**, when you have to reason about cross-cutting patterns. One example: all the points where the database is accessed, in a single pass.
- **Comparison between two large branches** before a complex merge.
- **Cross-module migration**, when decisions in one area depend on how 5-6 others work.
- **Extensive legacy documentation**, to keep complete in the context while you write a new guide consistent with all of it.

#### When it's NOT needed

- **Tasks on a few files** (3-10): the default 400,000 tokens are more than enough.
- **Targeted debugging** or fixing an isolated bug.
- **Incremental refactoring**, one function at a time.
- **Exploratory sessions** where you change direction often: better a `/clear` every now and then.

### 8.8 Practical rule and mindset

> If you realize you've done three different things in the same session, you probably should have used `/clear` twice.

Focused sessions give better results and use fewer tokens. Context is **a scarce resource, not a dump**.

#### Context management tools: where they are in the guide

- The right model for the task: [section 5.5](05-plan-mode.md#55-opusplan-the-right-model-for-the-right-job) (`opusplan`, model selection)
- `CLAUDE.md` under 200 lines and `MEMORY.md` as an index, with topic files on demand: [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory)
- Only the skills you need: [chapter 10](10-skills.md#10-skills-the-extension-mechanism)
- Subagents: [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)
- Hooks to filter tool output: [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)

### 8.9 The right architecture: how to choose

Claude Code is extended through five mechanisms: `CLAUDE.md`, Auto Memory, skills, subagents and hooks. Their use cases overlap. Does a coding convention go in `CLAUDE.md` or in a skill? Does an automation go in a hook or in a custom slash command? Who explores an unknown area, the main agent or a subagent?

#### 8.9.1 CLAUDE.md

- **Use case**: conventions, stack, hard rules that apply to every session of a project (language, framework, folder structure, build commands, anti-patterns to avoid).
- **Context cost**: high, loaded in full every session. Keep the file < 200 lines.
- **When to use it**: you have stable rules the model must always know before starting to work.
- **Limitation**: the project file doesn't cover cross-project preferences (for those, `~/.claude/CLAUDE.md` and `~/.claude/rules/`) or dynamic learnings (for those, Auto Memory).

`CLAUDE.md` is the first thing Claude reads when you open a session in a project. Every line is a rule to follow in any task.

To decide, ask yourself one question: should this rule still apply the next time I open Claude Code here? If so, it goes in `CLAUDE.md`. If it applies only to the session or to a single task, write it in chat.

The file contains terse operational rules, not discursive documentation or tutorials. It is static: it doesn't adapt to what Claude learns over time.

#### 8.9.2 Auto Memory

- **Use case**: learnings that span sessions of the same repository: build commands, corrections to remember, decisions Claude can't derive from the code.
- **Context cost**: low, because only `MEMORY.md` is loaded (index, max ~10,000 tokens); topic files are on demand.
- **When to use it**: you want Claude to learn over time from how you work, without repeating the same instructions at every new session.
- **Limitation**: it's not a documentation repository: only concise rules/preferences. If the `MEMORY.md` index grows beyond 200 lines it must be pruned.

Claude writes to Auto Memory on its own when it learns something worth remembering: a way you work, a style preference, a repeated correction. The `MEMORY.md` index is always loaded, topic files only when needed (see [section 7.10](07-memory.md#710-anatomy-of-the-memory-folder)).

If you are correcting Claude on the same thing for the second time, that correction should be saved to memory. The memory stays tied to the project and to the local machine (see [section 7.9](07-memory.md#79-where-memories-live)). Preferences that apply to every project go in `~/.claude/CLAUDE.md` or in `~/.claude/rules/`.

At startup Claude Code reads only the first 200 lines (or 25 KB) of the index. Anything beyond the threshold isn't read, so remove obsolete entries periodically.

#### 8.9.3 Skills

- **Use case**: a codified, reusable playbook (procedure, analysis framework, writing pattern) that any session can invoke.
- **Context cost**: low, the description (max 1,536 characters) enters a list with an overall budget of 1% of the window; full content only if invoked.
- **When to use it**: a recurring procedure you want to standardize or distribute (`/security-review`, `/simplify`, company skills).
- **Limitation**: with many skills the budget runs out and the least-used descriptions are removed: better 10 targeted skills than 50 "just in case".

A skill is a Markdown file that enters the context when you invoke it with `/skill-name` or when Claude chooses it. It contains instructions, checklists and references to patterns or frameworks. It can also orchestrate subagents, use tools and produce structured output.

Write one for a procedure you repeat often, or that you want to share with the team. Typical cases are security reviews, performance analysis and refactoring in an agreed style. You write it once and get the same procedure at every invocation.

The risk, with too many skills, is losing the descriptions of the ones you invoke least (see [section 8.2](#82-what-weighs-in-the-context)). Practical rule: install only the skills you use at least once a week.

#### 8.9.4 Subagents

- **Use case**: read-heavy tasks that would bloat the main context: audits, codebase exploration, pattern search across many files, comparative analyses.
- **Context cost**: almost zero on main, because it runs in a separate window and returns only the summary.
- **When to use it**: you're about to read 20+ files to produce a concise output, or you want to parallelize 3 independent audits.
- **Limitation**: higher latency (it's another call), no shared state between subagent and main (except forks, which inherit the conversation), the summary may lose details.

The subagent is a separate instance of Claude. It receives a precise task, reads the files, builds the analysis and returns only the result. The files it read don't enter the main context.

Use it when you're about to read more than 20 files for a few lines of output. It works well in parallel. Three subagents on three areas of the codebase finish sooner than a single main agent exploring them in sequence, and the main context stays light.

The subagent doesn't see the analysis and reasoning the main agent has already done. Forks are the exception, as they inherit the conversation (see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)). If a decision requires the details of the original files, don't delegate.

#### 8.9.5 Hooks

- **Use case**: deterministic automation on lifecycle events (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.): formatting, validation, logging, security blocks.
- **Context cost**: zero or negative, because a hook often *reduces* the context by filtering noisy output before it reaches the model.
- **When to use it**: you want something to happen always in response to an event, regardless of the model's decision.
- **Limitation**: it's deterministic, not semantic: it doesn't "understand", it executes. It doesn't replace subagents or skills when the model's judgment is needed.

A hook is a shell command, or a script, that starts on its own at a Claude Code event. For example before or after a tool is used, when a message is sent, at the end of a session. Claude decides whether to use a skill or a subagent, whereas a hook always fires.

Use it when something must happen always, or never. Some examples: `prettier` after every `Edit`, a lint check before every `Bash`, blocking dangerous commands.

The hook doesn't know why Claude is using that tool. A rule like "format only if it's a production file" needs Claude's judgment, so a skill or an instruction in `CLAUDE.md`.

**How to choose.** Start from the symptom:

- You're correcting Claude on the same thing for the second time: put the rule in `CLAUDE.md` or in Auto Memory. Only what applies to every session of the project goes in `CLAUDE.md`.
- You're reading dozens of files to produce a summary: use a subagent.
- You're repeating the same procedure for the third time: write a skill. It can delegate in turn: `/security-review`, for example, hands the heavy reading to an `Explore` subagent and then composes the report.
- You want something to happen no matter what: use a hook. It works alongside the other four, it doesn't replace them.

### 8.10 Prompt cache and usage monitoring

At every turn Claude Code resends the entire context. To avoid paying for all of it each time, it applies Anthropic's prompt cache on its own.

#### How the prompt cache works

The **prompt cache** stores the prefix of a request, that is, its initial part. In the next request the part that has stayed identical is read back from the cache, and only the new part is processed from scratch.

Reading normally costs **10% of the regular input token price**, a 90% saving. On the most recent models it costs even less: 5% on Opus 5.6, Opus 5.5, Sonnet 5.6 and Sonnet 5.5, 2.5% on Fable 5.2 and Fable 5.1. Responses arrive sooner too. In a long session, with many active MCP servers, you feel the difference.

Matching is exact: a change at any point recomputes everything that comes after it. There is no cache for individual files. That is why Claude Code orders every request in **three layers**, from the most stable to the most variable:

| Layer | Content | Changes when |
|---|---|---|
| System prompt | Base instructions, tool definitions | The set of loaded tools changes |
| Project context | `CLAUDE.md`, Auto Memory, rules without `paths:` | At startup, after `/clear` or `/compact` |
| Conversation | Messages, responses, tool results | Every turn |

A change in the conversation leaves the two upper layers in the cache. One in the system prompt invalidates everything. Model and effort matter too. Every model has its own cache, and on most models so does every effort level. The exceptions, as of December 2026, are Opus 5.5 and later, Sonnet 5.5 and later, Fable 5.1 and later, and Haiku 5.5.

To enter the cache, a block must exceed a minimum token threshold:

| Model | Minimum tokens |
|---|---|
| Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1,024 tokens |
| Opus 4.7 | 2,048 tokens |
| Opus 4.6, Opus 4.5 | 4,096 tokens |
| Haiku 4.5 | 4,096 tokens |

Claude Code's system prompt (~4,200 tokens) exceeds the threshold on all models. The figure is approximate, because the most recent models use a shorter version. The full one remains on Haiku 4.5, Sonnet 5, Opus 4.7 and earlier models. With `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` or `0`) you choose which one to use.

**Cache TTL.** The cache expires after a period of inactivity, and every request that reads it resets the timer. The API has two durations, 5 minutes and one hour. The second costs more on writes.

As of December 2026 Claude Code requests the one-hour TTL only for the main conversation, with a Claude subscription within the usage included in the plan. With an API key, cloud provider or usage credits the default is 5 minutes. The same normally goes for subagents, workflows and compaction. You can choose for yourself, with the values `5m` and `1h`:

- for the main conversation, the `promptCacheTtl` setting or the `CLAUDE_CODE_PROMPT_CACHE_TTL` variable;
- for the rest, the `subagentPromptCacheTtl` setting.

**What invalidates the cache.** After one of these actions the next turn is slower and more expensive, then the new prefix goes back into the cache:

- you change model, including with `opusplan`, which switches between Opus and Sonnet every time you enter or leave Plan Mode
- you change effort on the models where each level has its own cache
- you enable fast mode
- you connect or remove an MCP server whose tools are loaded immediately rather than deferred, or enable a plugin that provides one
- you deny an entire tool with a deny rule, without tool search
- you compact the conversation
- you accumulate many images
- you update Claude Code

**What doesn't invalidate it.** You can modify the repository files, change permission mode or output style, invoke skills and commands, use `/recap` and `/rewind` or launch a subagent. A change to `CLAUDE.md` during the session also leaves the cache intact, but it **doesn't take effect right away**. Claude Code reads the root file and the user file at startup. The new version comes in at the next `/clear`, `/compact` or restart.

**Files read.** The contents read with `Read` and the other tool results enter the conversation layer. From the next turn on they are read back from the cache, but the first write is paid in full. They stay in the window until you compact.

#### Monitoring with `/cost` and `/usage`

`/usage` shows the session's consumption, the plan limits and the activity statistics. `/cost` and `/stats` are aliases, and `/stats` opens the statistics tab directly.

The Session block reports the tokens per model and an estimate in dollars, computed locally at list price. It is meant for those who use the API. With a Pro, Max or Ultra subscription the figure is not what you pay: look at the plan usage bars on the same screen. This is the example from the [documentation on costs](https://code.claude.com/docs/en/costs):

```
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
```

After the first API response the block has one more line, `Prompt cache (main)`. The documentation shows it in a separate example, with numbers unrelated to the ones above:

```
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

The line, shortened here, tells you whether the cache is working. It reports:

- the number of requests and the share of input tokens served from the cache
- the *misses*, with the time of the last one, the tokens rewritten and the probable cause, such as a change in the tool definitions
- the rebuilds expected after a compaction
- the state of the cache, warm or cold, with the TTL in force

It covers only the main conversation, not the subagents, and `/clear` resets it along with the rest of the block. Read it like this:

- **High share from the cache, few misses**: all is well, the fixed weight is spread over many turns.
- **Frequent misses**: the prefix keeps changing. Look for a change of model or effort, an MCP server connected mid-session with its tools loaded immediately, a compaction that just happened.
- **No cache data**: the line ends with `no prompt caching reported by the API`. Check the gateway and the provider, which might be stripping the cache markers.

In long sessions, run `/usage` every 15-20 turns. With a subscription you also see how much skills, subagents, plugins and individual MCP servers weigh. The screen flags the behaviors that account for at least 10%, such as long context or cache misses. If one turn is very heavy, Claude read something bulky there: next time, delegate it to a subagent (see [section 8.6](#86-subagents-the-structural-strategy)).

#### Relevant env vars

```bash
# One-hour TTL for the main conversation
# even with an API key or cloud provider
# (cache writes cost more)
CLAUDE_CODE_PROMPT_CACHE_TTL=1h

# Fixed thinking budget: only for fixed-budget
# models, such as Opus 4.6 and Sonnet 4.6 without
# adaptive reasoning
MAX_THINKING_TOKENS=8000
```

The `--exclude-dynamic-system-prompt-sections` flag, by contrast, is for automated workloads with multiple users:

```bash
# With -p it moves per-user context (for example the
# Auto Memory path) out of the system prompt:
# the cache becomes reusable across users and machines
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` hardly matters anymore. Fable, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later always use adaptive reasoning and ignore non-zero values. On Opus 5.5 and later, Sonnet 5.5 and later, Haiku 5.5 and Fable, not even `0` turns thinking off. To contain output tokens, adjust the effort, with `/effort` or from the `/model` picker.

For debugging, `DISABLE_PROMPT_CACHING=1` disables the cache on all models.

> To disable Auto Memory, another item that enters the prefix, see [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory). To measure the weight of MCP servers and disable unused ones, see [section 11.7](11-mcp.md#117-managing-the-cost-of-mcp-servers-on-context).

---

> ← [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) | [Index](README.md) | [9. Security, permissions, and guardrails](09-security.md) →
