# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) | [Index](README.md) | [9. Security, permissions, and guardrails](09-security.md) →

---

## 8. Context management

The context window is Claude Code's most precious resource, and the one most users handle worst. Understanding what fills it, how it degrades when it is too full, and how to intervene before it becomes a problem, is the difference between casual use and professional use of the CLI.

### 8.1 What context is and why it matters

The **context** is the total amount of information the model sees in a single turn: Claude Code's system prompt, the loaded `CLAUDE.md` files, the conversation history, the output of executed tools, the contents of the files read, the definitions of the active skills and MCP tools. All of this is measured in **tokens**, units of text: one token corresponds roughly to 4 characters in English, slightly fewer in Italian.

As of October 30, 2026, the window sizes you encounter in Claude Code are two:

- **1,000,000 tokens**: the native window of recent models, that is Fable, Sonnet 5 and later, Opus 4.7 and later, and Haiku 5.5, which on the Anthropic API always use it, with no suffixes or configuration (see 8.7).
- **200,000 tokens**: still the window of Opus 4.6 and Sonnet 4.6 when the `[1m]` variant is not chosen, of Haiku 4.5 and Sonnet 4.5, as well as of deployments that cap the window, such as some gateways or the `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` option.

Having a large window doesn't mean having constant performance over its entire length. Anthropic has explicitly documented a phenomenon called **context rot**: as the number of tokens grows, the model's accuracy and recall degrade. It's not a bug: it's an architectural consequence of the attention-based structure of transformers (peer relationships between tokens that explode quadratically with size). In practice, a model with its context at 90% occupancy **doesn't work like a fresh one at 10%**, even if the window is the same.

Concretely, this means context should be treated as a **scarce resource, not a dump**. Good practice isn't "load everything and see what happens": it's choosing carefully what goes in, what goes out, and when to reset and start over. It's the discipline that today is called *context engineering*: [section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering) traces its history, while [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choosing-what-goes-into-the-window) covers it from the point of view of writing prompts.

### 8.2 What weighs in the context

A Claude Code session, before you even write your first prompt, has already loaded a certain number of tokens. Knowing what the categories are helps you understand where to intervene.

| Category | Indicative weight | When it loads |
|---|---|---|
| **System prompt** | ~4,200 tokens | Always, at startup |
| **Environment info** (cwd, OS, shell, git status) | ~280 tokens | Always, at startup |
| **MCP tools (deferred)** | ~120 tokens (names only, schemas on demand) | Always, at startup |
| **MEMORY.md (Auto Memory index)** | up to ~6,500 tokens (max 200 lines / 25 KB) | Always, if Auto Memory is active |
| **CLAUDE.md (hierarchical)** | depends on length | Always, **in full**, every session |
| **Skill descriptions** | overall budget equal to 1% of the window; max 1,536 characters per skill | Always, for the skills the model can invoke |
| **Rules with `paths:`** | depends on length | Only when Claude reads a matching file |
| **Tool results** (files read, Bash output, etc.) | highly variable, often the biggest item | Dynamically, during work |
| **Conversation** (your prompts + responses) | variable | Dynamically |

> Values are indicative and derived from the [Explore the context window](https://code.claude.com/docs/en/context-window) page of the Claude Code documentation. They vary by session, model and configuration. To measure your real values, use `/context`.

Three points worth fixing in mind:

**1. `CLAUDE.md` files are loaded in full every session.** There are no indexes: all the content enters the context. The prompt cache (see 8.10) cuts their cost in subsequent turns, but not the space they occupy in the window. Instructions that concern only one part of the codebase can become rules in `.claude/rules/` with a `paths:` frontmatter (see [section 7.5](07-memory.md#75-hierarchical-claudemd)), which load only when Claude works on the matching files. Anthropic recommends keeping each `CLAUDE.md` under **200 lines**: beyond that, both because the model has more difficulty following all of its instructions, and because you consume tokens needlessly. If you find yourself with a 400-line `CLAUDE.md`, you're probably putting things in it that should live in skills, project documentation, or `CLAUDE.local.md`.

**2. Installed skills occupy context even when not triggered.** It's the most underestimated point. Every active skill contributes its own **description** to the context (necessary to let the model decide whether to invoke it). The full content of the skill is loaded only when triggered, but the description is always there. The list of descriptions has an overall budget equal to 1% of the context window, and each entry is truncated at 1,536 characters: when there are too many skills, Claude Code removes descriptions starting from the ones you invoke least, leaving only the name, and with the description go the keywords the model needs to pick the right skill. A user with 50 skills installed "just in case" doesn't exhaust the window, but makes automatic activation less reliable than someone with 10 well-chosen ones. **Install only the skills you actually use**: for the others, consider `disable-model-invocation: true` in the frontmatter (which also removes the description from the context) or, without touching the file, the `skillOverrides` setting with the value `"name-only"` (name only) or `"user-invocable-only"` (invocable only by you with `/name`).

**3. Tool results are the category that explodes.** Reading 30 PHP files to look for a pattern can easily mean 50,000+ tokens of tool results. An `npm run build` with verbose output, even more. This is where most of the saturation plays out, and this is where subagents (see 8.6) make the biggest difference.

### 8.3 Signals of a saturated context

When the context approaches the limit, the model starts behaving in recognizable ways:

- **It "forgets" things said earlier**: responses that ignore a decision made two turns ago or repeat explanations already given
- **Slower responses**: more tokens to process means more response time
- **"Stupid" errors** it didn't make before: it uses the wrong convention, refers to a non-existent file name, proposes code inconsistent with the rest of the project
- **Warnings in the status line** if you've configured it with a context indicator

> **What NOT to do when you see these signals.** Continuing to "explain again" is the instinctive reaction, and it's exactly the wrong one: every new explanation inflates the context further. Likewise, repeating the prompt in a more detailed form doesn't help, it actually makes things worse. The remedy is structural, not linguistic: use `/context`, read what weighs, act with `/compact` or `/clear`. See 8.4 and 8.5.

### 8.4 The `/context` command: reading and acting

`/context` is the most direct way to **see how much context you're consuming** before the problem becomes visible in the model's behavior. Launched at any time, it shows:

- the **percentage of context used** out of the total available
- the **breakdown by category**: system prompt, CLAUDE.md, skills, conversation, files read, tool output

In the terminal the real output is a **colored grid** in which each cell represents a portion of the window, accompanied by the legend of categories, the list of loaded `CLAUDE.md` and memory files, and optimization suggestions about heavy tools, bloated memory and remaining capacity; if the conversation exceeds the window, a warning appears stating how far over the limit you are and which command frees space. In fullscreen mode the per-item detail is compressed to keep the grid visible, and `/context all` expands it. The skills line reports the size of the list after the budget has been applied, that is, what the model actually receives.

The example that follows is a **simplified schema**, not a reproduction of the output, and serves only to reason about the categories (1M window, the default on current models):

```
/context

Context usage: 8% (84,000 / 1,000,000 tokens)

  System prompt:           ~4,200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 levels):    ~2,800 tokens
  Skills (8 active):       ~3,100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18,000 tokens
  Tool results:           ~54,800 tokens
```

#### Strategic reading by category

The useful part is understanding **where the weight lies**, because that determines the right cure:

- **Tool results bloated (>50% of the total)** → you've read many files or run verbose commands. Solution: `/compact` summarizes while keeping decisions and key files, and throws away the noise.
- **Conversation bloated** → you've mixed too many tasks in the same session, or dragged along old clarifications that are no longer relevant. Solution: consider `/clear` if you're at a task change.
- **System + CLAUDE.md + Skills high** → the session's "tare" is too heavy and isn't solved with `/compact` or `/clear`, because it's structural: you need to review how many skills you have active, how long your `CLAUDE.md` files are, and whether Auto Memory has accumulated too much in `MEMORY.md`.

#### Indicative thresholds

> **Note on the numbers that follow.** The percentages in this table are empirical: they reflect common practice and the author's experience in real sessions with medium-sized PHP/JS codebases. Anthropic doesn't publish official thresholds beyond the generic notion of "context rot": take these values as a starting point, not as a prescriptive guideline. If you work on 1M+ token monorepos, on synthetic tasks or with a very particular pipeline, your useful thresholds will be different.

- **Below 50%**: relaxed, work normally.
- **50-75%**: start considering closing the current task and launching `/compact` before opening a new one.
- **Above 75%**: it's time to intervene, with `/compact` if you want to keep the thread or with `/clear` if you're completely changing topic. Above 85% also consider switching to a model with a 1M window (see 8.7), if the task justifies it.

#### When to launch it

`/context` is particularly useful at three moments:

- **Before a heavy task**: if you're about to ask for Plan Mode on a large area or an audit of many files, knowing you're starting at 70% saves you from discovering halfway through that the model is starting to forget.
- **When you feel the model "slowing down"**: before concluding that "Claude is stupid today", check the context, because often it's just saturated.
- **In a long session, as a routine**: even without signals, launching it every 30-40 minutes gives you proactive rather than reactive control.

### 8.5 Compression: `/compact` and `/clear`

These are the two main compression tools. Important difference:

- **`/compact`** compresses the conversation into a summary, keeping decisions and key context. **You keep working with the thread of the conversation**, but with far fewer tokens. Ideal mid-session when you've closed one phase and are opening another related one.

  Optional syntax to give the summary a focus:

  ```
  /compact keeping the architectural decisions
           of the auth refactor and the pattern
           adopted for rate limiting
  ```

  Without instructions, Claude decides what's important; with instructions, you tell it what to focus on and what it can throw away without regret.

- **`/clear`** completely resets the context. **Fresh session**, but `CLAUDE.md`, skills, system prompt and Auto Memory remain (they're system-level, not part of the conversation). Use it when you change task completely and need nothing from the previous one. The aliases `/reset` and `/new` do the same thing; with `/clear name` you give the previous conversation a label, and it remains recoverable with `/resume`.

Example of a typical flow:

```
[Morning start]
> Refactor the auth module to use JWT
[2 hours of work, /context says 78%]

/compact keeping the decision of JWT with refresh token rotation

[Opening a new phase]
> Now add unit tests on the new auth module

[Afternoon, completely different task]
/clear

> Update the API documentation to reflect the endpoint change
```

#### Auto-compact: when compaction starts on its own

If you don't intervene, Claude Code compacts automatically when the conversation approaches the limit, with the same mechanism as `/compact`, so a full window doesn't end the session. The point at which it kicks in depends on model and configuration: as of October 2026, models with a native 1M window compact by default at around 967,000 tokens, the value given on the [Explore the context window](https://code.claude.com/docs/en/context-window) page of the documentation, while Opus 4.6 and Sonnet 4.6 without `[1m]` compact at the 200,000 boundary. The practical problem is that automatic compaction arrives when it pleases, often in the middle of a task, and decides on its own what to keep: that's why it's worth anticipating it with a targeted `/compact` at the end of a phase.

The threshold can be moved in three ways:

- **`/autocompact`** with a value between 100K and 1M, for example `/autocompact 500k`: it applies to the current session and to subsequent ones, because it's saved in the user settings as `autoCompactWindow`; `/autocompact auto` goes back to the default threshold for the model.
- **`--autocompact`** at startup, for a single session, without changing the saved setting.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, meant for scripts and cloud environments: it accepts only an integer such as `500000` and takes precedence over command, flag and setting.

To compact earlier without changing the window there is `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, a percentage that can only lower the threshold; `DISABLE_AUTO_COMPACT=1` disables automatic compaction while leaving `/compact` available, whereas `DISABLE_COMPACT=1` disables both.

#### What survives compaction

Compaction replaces the history with a summary, but not everything ends up in the summary. The table condenses the [Explore the context window](https://code.claude.com/docs/en/context-window) page as of October 2026:

| Element | After compaction |
|---|---|
| System prompt and output style | Remain unchanged |
| Root `CLAUDE.md` and rules without `paths:` | Reloaded from disk |
| Auto Memory | Reloaded from disk |
| Plan written in Plan Mode | Reloaded from disk |
| Rules with `paths:` and subfolder `CLAUDE.md` files | Summarized; they come back when Claude re-reads a matching file |
| Files read or modified | The five most recently modified are re-read; beyond 5,000 tokens only the path remains |
| Invoked skills | Re-injected, up to 5,000 tokens per skill and 25,000 in total |
| List of skill descriptions | Not re-injected |
| Context added by hooks | Summarized with the rest |

Two practical consequences: a rule that must survive compaction should be moved to the root `CLAUDE.md` or stripped of its `paths:` frontmatter, and in a long skill the most important instructions should go at the beginning, because truncation keeps the initial part of the file. Those who want finer control can use a `SessionStart` hook with the `compact` matcher to re-inject context after every compaction (see [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle)).

#### Compacting only a part and picking up the thread

Between `/compact` and `/clear` there are two intermediate tools. The first is `/rewind`: once a message is selected, the **Summarize from here** and **Summarize up to here** entries summarize respectively the following or the preceding part of the conversation, leaving the rest intact. The second is `/recap` (since v2.1.108), which generates a session recap of at most 400 characters to read in the terminal: it doesn't replace the history and therefore doesn't free context, but it's useful for picking up the thread after a break, and it's the same function Claude Code runs on its own when you come back to the terminal after being away for a few minutes.

### 8.6 Subagents: the structural strategy

`/compact` and `/clear` are **reactive remedies**: you act when the context is already full. Subagents are the **preventive** tool: they work so that the main agent never bloats with things it doesn't need.

Anthropic's documentation states it explicitly: subagents let you *"preserve context by keeping exploration and implementation out of the main conversation"*. The mechanism, already covered in detail in [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work), is simple:

- The main agent **delegates** a specific task to a subagent (built-in like `Explore`, or custom).
- The subagent runs in its own **separate context window**, with dedicated tools and instructions.
- When it's done, it returns to the main agent **only a summary** of the result: not the 30 files read, not the 80 KB build output, only the distillate.

Three cases where the pattern pays off the most:

- **Pattern search across many files**. A request like *"Find all the PHP functions that lack nonce verification in the plugin"*, if handled by the main agent, means reading ~50 files and keeping them in context forever; delegated to a subagent, it means receiving a summary of 7 vulnerable functions with line and file, and nothing more.
- **Massive audits**. Automatic code review on an entire plugin: three parallel subagents (security, performance, style) produce three independent summaries, and the main agent aggregates them without seeing the detail of the individual files read.
- **Exploring an unknown area**. Before starting a refactor, handing an `Explore` subagent the request *"understand how the notifications module is structured"* returns an architectural summary of about 1,500 tokens, instead of 60,000 tokens of code files in the main context.

A good heuristic: **if you realize you've read 30 files just to produce 200 tokens of output, it was a job for a subagent**.

### 8.7 Models with 1M token window: when to switch

On current models the question "when to switch to 1M" no longer arises: the 1M window is the default on the API and in Claude Code, and the `[1m]` suffix remains necessary only for Opus 4.6 and Sonnet 4.6. It is still useful to know when a million tokens really changes what can be done, because a large context is not free in terms of the model's attention (see context rot in [section 8.1](#81-what-context-is-and-why-it-matters)). The important thing is that on the API, from the 4.6 generation onward, **it doesn't cost more per token**: pricing is identical between 200K and 1M and you pay only for the tokens you use (the one exception is Haiku 5.5, where prompts over 100K tokens double or quintuple the rates).

#### Models with native 1M (October 2026)

From Opus 4.7 onward the question has almost solved itself: on the Anthropic API all recent models **always** run with the 1M window, with no suffixes or configuration.

| Model | Window in Claude Code | Notes |
|---|---|---|
| Fable 5.1, Fable 5 | Native 1M | Top tier |
| Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | Native 1M | `opus` points to Opus 5.5 |
| Sonnet 5.5, Sonnet 5 | Native 1M | `sonnet` points to Sonnet 5.5 |
| Haiku 5.5 | Native 1M | `haiku` points to Haiku 5.5; prompts over 100K tokens cost more |
| Opus 4.6, Sonnet 4.6 | 200K, 1M with `[1m]` | On some plans it requires usage credits |
| Haiku 4.5, Sonnet 4.5 | 200K | Sonnet 4.5 is deprecated, retirement on November 30, 2026 |

#### Activation syntax for the models that require it

The `[1m]` suffix remains the official syntax, but it's only needed for Opus 4.6 and Sonnet 4.6 (on models with native 1M it has no effect):

```bash
# During a session
/model claude-opus-4-6[1m]

# At startup from the terminal
claude --model "claude-sonnet-4-6[1m]"

# Environment variable (default for every new session)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **Current state (verified October 30, 2026 on the [official documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows) and on the [Claude Code model configuration](https://code.claude.com/docs/en/model-config))**: with `[1m]`, Opus 4.6 is included in the Max, Team and Enterprise plans, while Sonnet 4.6 requires usage credits on all subscription plans; on the pay-as-you-go API both are fully accessible. Behind an LLM gateway, or on Bedrock, Google Cloud and Foundry, the effective window depends on the deployment: if the gateway stops at 200K, `/autocompact 200k` prevents Claude Code from trying to fill a million tokens the gateway won't accept. For the always up-to-date state, refer to the [official models table](https://platform.claude.com/docs/en/models/overview).

#### When it makes sense to switch to 1M

Concrete scenarios:

- **Audit of a plugin with over 80 PHP files** where you need to hold much of the code together to reason about cross-cutting patterns (e.g. all the points where the database is accessed, mapped in a single pass).
- **Structured comparison between two large branches** before a complex merge.
- **Cross-module migration** where decisions in one area depend on how 5-6 other areas of the codebase work.
- **Extensive legacy documentation** you want to keep complete in context to generate a new guide coherent with all of it.

#### When it's NOT needed

- **Tasks focused on a few files** (3-10): 200K is plenty.
- **Targeted debugging** or fixing an isolated bug.
- **Incremental refactoring** where you work on one function at a time.
- **Exploratory sessions** where you change direction often: better a `/clear` every now and then than a monstrous window to manage.

Even with 1M, [context rot](#81-what-context-is-and-why-it-matters) remains: the wide window is not an excuse to "throw everything in", but a tool for scenarios where breadth is truly needed, to be used with the same discipline as 200K.

### 8.8 Practical rule and mindset

> If you realize you've done three different things in the same session, you probably should have used `/clear` twice.

Focused sessions produce better output and consume fewer tokens. The principle underlying everything: context is **a scarce resource, not a dump**. Everything that enters must earn its place.

#### Context management tools: where they are in the guide

Context management runs through the whole guide, it doesn't live only here. Here's where to dig deeper:

- **The right model for the task**: [section 5.5](05-plan-mode.md#55-opusplan-the-right-model-for-the-right-job) (`opusplan`, model selection)
- **A well-sized `CLAUDE.md`**: [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) (under 200 lines)
- **Auto Memory that doesn't bloat**: [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory) (`MEMORY.md` as an index, topic files on demand)
- **Only the skills you need**: [chapter 10](10-skills.md#10-skills-the-extension-mechanism)
- **Subagents as a structural strategy**: [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)
- **Hooks to reduce noise in the session**: [chapter 13](13-hooks.md#13-hooks-automating-claude-codes-lifecycle) (e.g. filters on tool output)

### 8.9 Choosing the right architecture: decision table

Claude Code's five extension mechanisms (`CLAUDE.md`, Auto Memory, Skills, Subagents, Hooks) overlap in their use cases and easily raise the question *"which one do I use for what?"*. Design decisions intertwine: does a coding convention go in `CLAUDE.md` or in a skill? Does an automation go in a hook or in a custom slash command? Should the exploration of an unknown area be done by the main agent or delegated to a subagent? The following sections are the unified map.

#### 8.9.1 CLAUDE.md

| Key | Value |
|---|---|
| **Use case** | Conventions, stack, hard rules that apply to every session of a project (language, framework, folder structure, build commands, anti-patterns to avoid). |
| **Context cost** | High: loaded in full every session. Keep the file < 200 lines. |
| **When to use it** | You have stable rules the model must always know before starting to work. |
| **Limit** | The project file doesn't cover cross-project preferences (for those, `~/.claude/CLAUDE.md` and `~/.claude/rules/`) nor dynamic learnings (for those, Auto Memory). |

**Extended description.** The `CLAUDE.md` file is the first thing Claude reads when opening a session in a project. It contains the rules that apply *always*: programming language and version, framework in use, expected folder structure, build and test commands, anti-patterns that must never enter the code. Every line is an operational constraint that Claude must respect on any task, at any time.

**When to use it.** The practical test is simple: should this rule still apply the next time I open Claude Code on this project? If the answer is yes, it goes in `CLAUDE.md`; if it's valid only for the current session or for a single task, it goes in chat or in Auto Memory.

**Limit.** The project `CLAUDE.md` doesn't scale to preferences that span different projects: for those there are the user file `~/.claude/CLAUDE.md` and the personal rules in `~/.claude/rules/`, which apply to every project on the machine. It isn't suited to discursive documentation: it's for terse operational rules, not tutorials. And it doesn't adapt dynamically to what Claude learns over time: it's static by definition.

#### 8.9.2 Auto Memory

| Key | Value |
|---|---|
| **Use case** | Learnings that span sessions of the same repository: build commands, corrections to remember, decisions Claude can't derive from the code. |
| **Context cost** | Low: only `MEMORY.md` (index, max ~6.5K tokens) is loaded; topic files are on demand. |
| **When to use it** | You want Claude to learn over time from how you work, without repeating the same instructions at every new session. |
| **Limit** | It's not a documentation repository: only concise rules/preferences. If the `MEMORY.md` index grows beyond 200 lines it must be pruned. |

**Extended description.** Auto memory is organized into a `MEMORY.md` index (~6.5K tokens, always loaded) and topic files loaded on demand (see [section 7.10](07-memory.md#710-anatomy-of-the-memory-folder)). Claude writes to it autonomously when it learns something worth remembering: a way of working of yours, a stylistic preference, a correction you've had to give more than once.

**When to use it.** When you notice you have to correct Claude on the same thing every three sessions, that's the signal that the learning should be persisted. Unlike `CLAUDE.md`, which you write, Auto Memory collects what Claude learns on its own, but it remains tied to the project and to the local machine (see [section 7.9](07-memory.md#79-where-memories-live)). Preferences you want valid in every project go instead in `~/.claude/CLAUDE.md` or in `~/.claude/rules/`.

**Limit.** It's neither a wiki nor a knowledge base: if the `MEMORY.md` index approaches the ceiling of 200 lines (or 25 KB) loaded at startup, the benefit reverses, because the context gets heavier and whatever exceeds the threshold isn't even read. Periodically pruning obsolete entries is part of the maintenance.

#### 8.9.3 Skills

| Key | Value |
|---|---|
| **Use case** | A codified, reusable playbook (procedure, analysis framework, writing pattern) invocable from any session. |
| **Context cost** | Low: the description (max 1,536 characters) enters a list with an overall budget of 1% of the window; full content only if invoked. |
| **When to use it** | A recurring procedure you want to standardize or distribute (`/security-review`, `/simplify`, company skills). |
| **Limit** | With many skills the budget runs out and the least-used descriptions are removed: 10 targeted skills > 50 "just in case". |

**Extended description.** A skill is a Markdown file that the system injects into the context when invoked via slash command (`/skill-name`). It can contain detailed instructions, checklists, references to patterns or frameworks: in practice a specialized "operating manual" that Claude executes on request. Skills can orchestrate subagents, use tools and produce structured output.

**When to use it.** You have a procedure you repeat often and want to execute consistently, or that you want to share with the team. The writing cost is one-off; the consistency benefit accumulates with every invocation. The typical case: security reviews, performance analyses, refactoring according to an agreed style.

**Limit.** The description of every skill the model can invoke is loaded into the context *always*, with the 1% budget and the 1,536-character truncation described in [section 8.2](#82-what-weighs-in-the-context): the risk isn't saturating the context but losing the descriptions of the skills you invoke least, and with them the keywords to activate them at the right moment. Practical rule: install only the skills you use at least once a week.

#### 8.9.4 Subagents

| Key | Value |
|---|---|
| **Use case** | Read-heavy tasks that would bloat the main context: audits, codebase exploration, pattern search across many files, comparative analyses. |
| **Context cost** | Almost zero on main: it runs in a separate window and returns only the summary. The real structural saving of tokens. |
| **When to use it** | You're about to read 20+ files to produce a concise output, or you want to parallelize 3 independent audits. |
| **Limit** | Higher latency (it's another call), no shared state between subagent and main (except forks, which inherit the conversation), the summary may lose details. |

**Extended description.** A subagent is a separate instance of Claude operating in an independent context window. The main agent spawns it with a precise task, the subagent executes (reads files, navigates the codebase, builds an analysis), then returns *only the concise result*. The main agent sees none of the files the subagent read, and that is exactly the point: the cost of massive reading doesn't pollute the main context.

**When to use it.** Every time you're about to stuff more than 10-20 files into the main context in order to produce a few lines of output. Particularly effective in parallel: three subagents exploring three areas of the codebase simultaneously finish in less time and with fewer total tokens than a single main agent exploring them in sequence.

**Limit.** The subagent shares no state with main (forks are the exception, as they inherit the conversation: see [chapter 12](12-subagents.md#12-subagents-orchestrating-specialized-work)): if the main agent has already analyzed something or has reasoning in progress, the subagent doesn't see it. And the returned summary may lose nuances that were in the original files: if the decision requires the details, don't delegate.

#### 8.9.5 Hooks

| Key | Value |
|---|---|
| **Use case** | Deterministic automation on lifecycle events (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.): formatting, validation, logging, security blocks. |
| **Context cost** | Zero or negative: often a hook *reduces* the context by filtering noisy output before it reaches the model. |
| **When to use it** | You want something to happen **always** in response to an event, regardless of the model's decision. |
| **Limit** | It's deterministic, not semantic: it doesn't "understand", it executes. It doesn't replace subagents or skills when the model's judgment is needed. |

**Extended description.** A hook is a shell command (or script) that the system runs automatically when a Claude Code lifecycle event occurs: before Claude uses a tool, after it has used it, when the user sends a message, when the session ends. Unlike a skill (which Claude *chooses* to invoke) or a subagent (which Claude *decides* to spawn), the hook fires *always*: Claude has no say in it.

**When to use it.** When the rule is absolute: it must happen always, or never. `prettier` after every `Edit`, a lint check before every `Bash`, blocking dangerous command patterns: these are all hooks. Certainty of execution is the key property: no model "forgets" a hook.

**Limit.** A hook doesn't understand the context: it runs its script without knowing *why* Claude is using that tool. It's not suited to semantic decisions ("format only if it's a production file"): those require Claude's judgment, hence a skill or an instruction in `CLAUDE.md`.

**How to choose the right mechanism.** The point isn't choosing "the best in absolute terms" but the one that sits in the right place in the chain. Three practical principles:

- **`CLAUDE.md` is the base**, not an ambition: if the rule doesn't apply to every session of the project, it doesn't go there.
- **Skills and subagents** work together: often a skill orchestrates a subagent (e.g. `/security-review` delegates to an `Explore` subagent for the massive reading, then composes the report).
- **Hooks are lateral**: they don't replace any of the other four, they *complement* them at zero cost when automatic, predictable action is needed.

When you catch yourself repeating the same instruction three sessions in a row, you have a candidate for `CLAUDE.md` or Auto Memory. When you catch yourself reading dozens of files to produce a summary, you have a candidate for a subagent. When you catch yourself wanting to guarantee that something *happens regardless*, you have a candidate for a hook.

### 8.10 Prompt cache and consumption observability

Claude Code automatically applies Anthropic's **prompt cache** to every request: since it resends the entire context at every turn, the part that has stayed identical to the previous request is read back from the cache at reduced cost and only the new part is processed from scratch. Understanding how it works and how to monitor it lets you work in an informed way instead of paying for tokens behind your back.

#### How the prompt cache works

The **prompt cache** is an Anthropic mechanism that stores the prefix of a request, that is its initial part, to reuse it in subsequent requests without reprocessing it. In practice, the first time Claude processes a long, stable block of text it writes it to the cache; in subsequent turns that block is read back from the cache instead of being retransmitted and computed from scratch.

**Why it matters economically:** reading from the cache normally costs **10% of the regular input token price**, a 90% saving on the fixed prefix; on the most recent models the discount is even larger (5% on Opus 5.5 and Sonnet 5.5, 2.5% on Fable 5.1). It also reduces latency: already-processed tokens skip the model's forward pass. In a long session with a sizeable system prompt and many active MCP servers, the difference is felt both in cost and in response speed.

Matching is exact and by prefix: there is no cache per individual file or segment, and a change at any point recomputes everything that comes after it. To exploit it best, Claude Code orders every request in **three layers**, from the most stable to the most volatile:

| Layer | Content | Changes when |
|---|---|---|
| System prompt | Base instructions, tool definitions | The set of loaded tools changes |
| Project context | `CLAUDE.md`, Auto Memory, rules without `paths:` | At startup, after `/clear` or `/compact` |
| Conversation | Messages, responses, tool results | Every turn |

A change in the conversation leaves the two upper layers in the cache; a change in the system prompt invalidates everything. Model and effort don't appear in the table but they matter: every model has its own cache, and on most models so does every effort level, with the exception, as of October 2026, of Opus 5.5, Sonnet 5.5 and Fable 5.1 with an API key or subscription. For a block to enter the cache it must also exceed a **minimum token threshold**:

| Model | Minimum tokens |
|---|---|
| Fable 5.1, Fable 5, Opus 5.5, Opus 5, Sonnet 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1,024 tokens |
| Opus 4.7 | 2,048 tokens |
| Opus 4.6, Opus 4.5 | 4,096 tokens |
| Haiku 4.5 | 4,096 tokens |

Claude Code's system prompt (~4,200 tokens) exceeds the threshold on all models and is always a cache candidate. Since v2.1.154 Claude Code adopts by default a slimmer *system prompt* (*lean system prompt*) on all models except Haiku, Sonnet and the Opus models up to 4.7 (at the time, therefore, only Opus 4.8); today the exclusion covers only Haiku 4.5, Sonnet 5, Opus 4.7 and earlier models, while Sonnet 5.5, Opus 4.8 and later and the Fable models use the lean prompt, and the `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` variable (`1` or `0`) forces one of the two choices on any model. The lean prompt further lightens the fixed prefix, so the value given here should be taken as an order of magnitude.

**Cache TTL.** The cache expires after a period of inactivity, and every request that reads it resets the timer. The API offers two durations, 5 minutes and one hour, and the second costs more on writes. As of October 2026 Claude Code requests the hour for the main conversation only with a Claude subscription within the usage included in the plan; with an API key, cloud provider or usage credits the default is 5 minutes, and it always is for subagents, workflows and compaction. The TTL is chosen with the `promptCacheTtl` setting (or `CLAUDE_CODE_PROMPT_CACHE_TTL`) for the main conversation and with `subagentPromptCacheTtl` for the rest, both accepting only the values `5m` and `1h`.

**What invalidates the cache.** The next turn is slower and more expensive, then the new prefix goes back into the cache: it happens when you change model (including with `opusplan`, which switches between Opus and Sonnet every time you enter or leave Plan Mode), when you change effort on the models where each level has its own cache, when you enable fast mode, when you connect or remove an MCP server whose tools are loaded immediately rather than deferred, when you enable a plugin that provides MCP servers, when you deny an entire tool with a deny rule without tool search, when you compact the conversation, when many images accumulate, and after a Claude Code update.

**What doesn't invalidate it.** Modifying the repository files, changing permission mode or output style, invoking skills and commands, using `/recap` and `/rewind` or launching a subagent don't touch the prefix. The same goes for a change to `CLAUDE.md` during the session, which however **doesn't take effect**: the root file and the user file are read once at startup, and the new version only comes in at the next `/clear`, `/compact` or restart.

**Files read.** The contents read with `Read` and the other tool results enter the conversation layer: from the next turn on they're part of the prefix and are read back from the cache, but the first write is paid in full and they stay in the window until you compact. That's why they remain the live cost that's hardest to amortize.

#### Monitoring with `/cost` and `/usage`

`/usage` (of which `/cost` and `/stats` are aliases; `/stats` opens the statistics tab directly) shows the current session's consumption, the plan limits and the activity statistics. The Session block reports the session's tokens per model, with a dollar estimate computed locally at list price: it's meant for those using the API, while with a Pro or Max subscription the figure has no billing value and what matters instead are the plan usage bars shown on the same screen. This is the example published in the [documentation on costs](https://code.claude.com/docs/en/costs):

```
Total cost:            $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

The `Prompt cache (main)` line (since v2.1.251; shortened here) is the most useful one for understanding whether the cache is working: it reports the number of requests, the share of input tokens served from the cache, the *misses* with the time of the last one and the tokens rewritten, the expected rebuilds due to a compaction, and the state of the cache, warm or cold, with the TTL in force. Since v2.1.260 it also indicates the probable cause of the last miss, such as a change in the tool definitions. It covers only the main conversation, not the subagents, and `/clear` resets it along with the rest of the block. The useful reading remains the ratio between reads and writes:

- **High share of tokens from the cache, few misses** → great: the fixed "tare" is amortized over many turns.
- **Frequent misses** → the prefix keeps getting invalidated: look for a change of model or effort, an MCP server connecting mid-session with its tools loaded immediately, a compaction that just happened.
- **No cache data** → the line ends with `no prompt caching reported by the API`: check gateway and provider, which might strip the cache markers.

Launch it every 15-20 turns in long sessions. With a subscription the same screen also shows how much of the recent consumption is due to skills, subagents, plugins and individual MCP servers, and flags the behaviors, such as long context or cache misses, that weigh at least 10%. If you see a particularly heavy turn, you've found where something very voluminous was read: a candidate for delegation to a subagent (see [§8.6](#86-subagents-the-structural-strategy)).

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

The `--exclude-dynamic-system-prompt-sections` flag instead serves automated workloads with multiple users:

```bash
# With -p it moves per-user context (for example the
# Auto Memory path) out of the system prompt:
# the cache becomes reusable across users and machines
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` is no longer the main lever for containing output tokens: Fable, Sonnet 5 and later, and Opus 4.7 and later always use adaptive reasoning and ignore values other than zero, and on Opus 5.5, Sonnet 5.5 and Fable not even `0` turns thinking off. On these models the knob is the effort level, adjusted with `/effort` or from the `/model` picker. For debugging purposes, `DISABLE_PROMPT_CACHING=1` disables the cache on all models.

> For disabling Auto Memory (another item that enters the prefix) see [chapter 7](07-memory.md#7-persistent-memory-claudemd-and-auto-memory). For monitoring the weight of MCP servers and how to disable unused ones, see [section 11.7](11-mcp.md#117-managing-the-cost-of-mcp-servers-on-context).

---

> ← [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) | [Index](README.md) | [9. Security, permissions, and guardrails](09-security.md) →
