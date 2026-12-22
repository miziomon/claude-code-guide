# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode: think before you write](05-plan-mode.md) | [Index](README.md) | [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) →

---

## 6. Prompt engineering: writing effective prompts

You've learned the commands, the shortcuts and Plan Mode, so you know *what* you can ask Claude Code; one piece is still missing, though, which is learning *how* to ask. This is prompt engineering, the discipline that separates those who get what they want on the first try from those who retry three times and complain about the results. It's also the technical heart of the *vibe coding* mentioned in the [Preface](00-preface.md#preface): writing precise instructions so that the model generates code aligned with your intentions, instead of writing the code by hand line by line.

There's a word that circulates among developers to describe the "naïve" way of working with AI: **Hope Coding**. You launch a generic request and *hope* the model guesses what you wanted. It works occasionally, fails often, and in the worst cases produces code that looks right but isn't. The opposite path is to treat the AI as an **extremely literal senior collaborator**: you tell it exactly what you need, in what context, with what constraints, in what format you want the answer. There's no magic, no "secret prompt": there's only a method.

A note of honesty before getting into the matter: prompt engineering in 2026 isn't what it was in 2023. The most "magical" techniques (act-as-an-expert, incantatory formulas, dramatic spellings) have deflated as models have improved. The discussion has shifted to two axes that still hold today: the **structure** of the prompt (context, task, constraints, output) and the **context** you load before asking. The real frontier of 2026 is *context engineering*: not *how* you ask, but *what information you make available to the model* before asking, a topic that in the CLI takes shape in `CLAUDE.md`, Auto Memory, files read by subagents, and which we explore in chapters 7 and 8.

> **Evolution disclaimer.** The techniques that follow reflect the state of the art at October 2026 (Claude 4.x and generation 5, that is, Claude 5.x). Prompt engineering changes fast: for the up-to-date reference always consult the [official Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), which link to the specific guides for each model, and the [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 What prompt engineering is and why it matters in CLI

Prompt engineering is the art (and partly the discipline) of formulating requests that produce predictable and useful output from an LLM. Three practical observations to frame it in the context of Claude Code:

- **It's not writing long descriptions.** The more verbose a prompt is, the more the model risks losing the point. Information density matters more than length.
- **It's not "making the prompt look intelligent".** A prompt that is brilliant to read but vague in its instructions produces mediocre output; a prompt that looks like a public servant's checklist, but is specific, produces excellent output.
- **In the CLI the prompt is an action, not just text.** In the web chat the prompt only produces text as a response; in Claude Code the prompt orchestrates **tools**: it reads files, runs commands, modifies code. An ambiguous formulation doesn't just translate into a wrong answer, but into **wrong actions** on your filesystem, so the margin for error is higher.

### 6.2 Anatomy of a well-made prompt

A well-made prompt contains four fundamental ingredients, plus an optional one we discuss right after:

1. **Context**: the background of the request, that is, what the project is, who the audience is (if relevant), what the technology stack is and which domain constraints apply.
2. **Task**: the requested action. The golden rule is **one task at a time**, because mixing different requests in a single prompt produces hybrid and confused output.
3. **Constraints**: what the model must do and what it must not do, so length, tone, code standards, prohibitions ("don't use jQuery", "no external libraries", "max 100 lines").
4. **Output format**: how you want to receive the answer, be it a Markdown table, a JSON with a specific schema, "code only without explanations", a bullet list, etc.
5. **(Optional) Role**: *"act as a senior backend engineer"*. It's the fifth ingredient, deliberately listed last because in well-specified technical tasks its weight has shrunk, as I explain right away.

Before/after example, to fix the idea. **Vague** version:

```
Write me a function to validate an email
```

**Structured** version:

```
Context: Node.js + TypeScript project, server-side validation
of a user registration form. Compatibility constraint with
Node 22 LTS, no external dependencies.

Task: implement a function that validates an email string.

Constraints:
- Pure TypeScript, no libraries
- Returns a discriminated Result type { ok: true, email: string } |
  { ok: false, reason: 'invalid_format' | 'invalid_domain' | 'too_long' }
- Maximum accepted length: 254 characters (RFC 5321)
- Basic format validation + TLD presence check
- Vitest unit tests in a second code block

Output format: two distinct TypeScript code blocks
(implementation + tests), no explanation between them.
```

The two requests are the same task, but they produce output of completely different quality: not because the model is more "intelligent" in the second case, but because it has fewer degrees of freedom to get wrong.

### 6.3 From roles to structural constraints (the 2026 revolution)

For years the first piece of advice on prompts was: **start with the role**. *"Act as a senior security engineer"*, *"You are a cloud architecture expert"*, and so on. It worked: older models were sensitive to the role "frame" and modulated the style and depth of the response.

On the flagship models of 2026 this lever has shrunk, without disappearing. The [Anthropic prompting best practices guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), the common reference for all current models (consulted in October 2026), opens its general principles with **clear and direct instructions**, **context and motivation** for the instructions and **curated examples**, followed by structure with XML tags and, last, the role, which the guide places in the system prompt to steer behavior and tone. In daily practice with the CLI the role therefore weighs less than the other levers, and the technical reason is that modern models autonomously deduce the "competence" to call upon when context, task and constraints are specific. Saying *"act as a senior PHP engineer"* adds little if in the context you're already saying *"WordPress plugin on PHP 8.1, PSR-4 namespace, production code"*.

That said, **the role isn't dead**. It remains useful in specific scenarios. Here's when it's still worth using:

| Situation | Does the role help? |
|---|---|
| Well-specified technical task on a frontier model (Claude 5.x, equivalent GPTs) | No: redundant with context+task |
| Strong narrative voice (storytelling, copy with a distinctive tone) | Yes: guides the style |
| Domains with ambiguous regulatory references (legal, tax, healthcare) | Yes: orients the interpretive frame |
| Smaller or free models | Yes: they're more sensitive to the role |
| Persistent system prompt (e.g. Claude Projects, custom subagents) | Yes: defines a stable identity for the session |

For daily technical tasks on frontier models: focus on **structural constraints**, not on the role.

#### XML-like delimiters: the modern pattern

On 2026 models (Claude in particular) the use of **XML-like delimiters** to visually separate the sections of the prompt emerges as the preferred pattern. It reduces ambiguity, especially in long conversations where the model has to recognize which part of the message is an instruction and which is, for example, code to analyze.

```
<context>
WordPress project, custom plugin, PHP 8.1.
Base theme: Astra. Block editor: Gutenberg.
</context>

<task>
Generate custom CSS for the theme's primary buttons (class
.wp-block-button__link) with a modern hover effect: slight scale,
smooth transition, subtle shadow.
</task>

<constraints>
- No !important
- Responsive (mobile-first)
- Use CSS variables for colors
- Comments in English
</constraints>

<output_format>
CSS code only, ready for Appearance → Customize → Additional CSS.
No textual explanation.
</output_format>
```

The tags have no semantic meaning for the model (it's not real XML), but they act as **clear separators**. The model recognizes them as delimiters and treats each section as a coherent block, which makes this one of the most reliable patterns for complex prompts. The Anthropic guide recommends descriptive tag names that stay consistent from one prompt to the next, and nesting when the content has a natural hierarchy.

A more recent use concerns pasted text. The Opus 5.5 prompting guide suggests, to those building applications on the API, wrapping every block the user has copied from elsewhere (an email, a web page) between two `<pasted_content>` tags carrying the same random identifier, generated by the application, and explaining in the system prompt that the instructions contained in there are to be followed only if the user's message asks for it. It's one more defense against indirect prompt injection, not a guarantee: the tags are plain text and can be imitated.

### 6.4 The fundamental techniques

There's no universal technique: each one responds to a certain type of problem, and the five that follow cover the bulk of practical use cases for those who work with code.

#### 6.4.1 Chain of Thought (CoT) — step-by-step reasoning

The idea: explicitly ask the model to **reason in phases before answering**, instead of producing the conclusion directly. The magic formulas are simple: *"think step by step"*, *"reason in steps before proposing the solution"*, *"first analyze, then propose"*.

It works because it forces the logical steps to be spelled out: the model doesn't "jump to the answer" on intuition, but breaks the problem down into sub-problems and tackles them one at a time.

**Commented example**: diagnosing a slow site.

```
A WordPress + WooCommerce site has become slow in recent
weeks (TTFB > 3s on product pages).

Before proposing solutions, reason in phases:

1. List the most probable causes of a TTFB regression
   on WP/WooCommerce in production.
2. For each cause, indicate how to verify it (free tool,
   SQL query, log to check).
3. Sort the causes by probability + ease of verification.
4. ONLY AFTER completing the three steps above, propose
   an intervention plan in 5 ordered steps.

Don't jump to generic advice like "use a caching plugin".
I want the diagnostic analysis first.
```

What makes this prompt work: the last line (*"don't jump to generic advice"*) blocks the most common response pattern, while the numbering in 4 phases prevents the model from taking shortcuts.

> **Extended thinking** is the "native" version of CoT: the model reasons in a separate block before answering. On Opus 5.5, Sonnet 5.5, Haiku 5.5 and the Fable models it's always on and can't be switched off, so `Alt+T` (`Option+T` on macOS, even without configuring Option as Meta) has no effect and since v2.1.281 the CLI, in place of the toggle, shows a line explaining that thinking can't be turned off. In Claude Code there are two levers: the **effort**, set with `/effort` (section 4.5), which decides how much the model reasons, and the **`ultrathink`** keyword, which, inserted anywhere in the prompt, asks for deeper reasoning for the current turn only, without changing the session's effort. Other formulas such as *"think hard"* reach the model as ordinary text. The reasoning stays collapsed in the interface and expands in the transcript viewer (`Ctrl+O`, [section 4.7](04-commands.md#47-keyboard-shortcuts)).

Hand-written CoT, as in the example above, remains the fallback when thinking is off, which is still possible on the models that allow it: in that case the [Anthropic guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) suggests asking Claude to reason about the problem and to separate reasoning and answer with tags such as `<thinking>` and `<answer>`. When thinking is on, the same guide observes that a general instruction like *"reason thoroughly"* often produces better reasoning than a hand-written step-by-step plan; the numbered outline keeps its value when it serves to impose the order of the analysis you want to read in the answer.

Then there's a new limit. On Opus 5.5 a request that pushes the model to **transcribe its own internal reasoning into the answer** can be refused by the safety classifiers under the `reasoning_extraction` category (a response with `stop_reason: "refusal"`). The [Opus 5.5 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) recommends removing from prompts the instructions that ask to write out the reasoning in place of thinking, and reading it instead from the summarized thinking blocks.

>
> **Worth it when**: diagnosis, debugging, architectural decisions, any multi-phase task where the risk is the "pre-packaged answer" that skips the intermediate steps. On models with thinking always on, if you need more reasoning it's better to raise the effort or use `ultrathink` instead of rebuilding CoT in words; manual CoT is for when thinking is off.
>
> **It's filler when**: well-defined linear tasks ("rename this function", "write a test for X"). On 2026 models step-by-step reasoning is already implicit: adding *"think step by step"* to a simple request doubles the tokens without improving the output. On Opus 5.5 thinking is always on and the official guide suggests removing from chat system prompts instructions like *"think carefully before answering"*, because how much to reason is decided by the model and the lever to adjust it is the effort (see section 6.6).
>

#### 6.4.2 Few-Shot Prompting — teaching by examples

The idea: instead of describing how you want the output, **show it with a few examples**. The model recognizes the pattern and applies it to the new input.

It's the most effective technique for **voice consistency** (maintaining a uniform style across recurring content) and for **reproducing structured formats** that are hard to describe in words.

**Commented example**: generating FAQs in a colloquial style.

```
I have to write FAQs for a site selling early-childhood products.
Tone: friendly, never patronizing, a few emojis but used
sparingly. Concise answer, max 3 lines.

Here are two examples of the tone I want:

❓ When can I start weaning?
   Italian pediatric guidelines talk about 6 completed months,
   but every baby has their own timing 🌱. Always talk to your
   pediatrician before starting.

❓ Can I wash baby bottles in the dishwasher?
   Yes, if the temperature exceeds 60 °C. But remember to
   sterilize them separately once a week — the dishwasher
   isn't enough to eliminate everything.

Now write me 5 FAQs in the same tone on these topics:
1. Pacifier sterilization
2. Food allergies in the first 12 months
3. When to switch from breast milk to follow-on milk
4. Safe sleeping position
5. Mandatory vaccinations 2026
```

What makes this prompt work: the two examples are **complete and canonical**. They show format (emoji + question + 2-3 lines), tone (friendly but responsible), and a specific implicit rule (always defer to the pediatrician when in doubt).

Here two examples are enough because the format is simple. For more elaborate patterns the [Anthropic guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) indicates three to five examples as the ideal number, relevant to the real case and different enough from one another to cover the edge cases without suggesting unintended regularities, and recommends wrapping them in `<example>` tags (several examples inside `<examples>`) so that the model tells them apart from the instructions.

>
> **Worth it when**: voice consistency, microcopy, product cards, FAQs, classifications with your own labels, structured formats hard to describe in words. As a rule two to five well-chosen examples, different from one another, are enough.
>
> **It's filler when**: technical tasks where the spec is crystal clear in words. Inserting 2 examples of "how to write a JUnit test" wastes context: a sentence in the tech stack is enough. **Anti-pattern**: 8-10 examples "to be safe", which lead the model to over-specialize and lose generality.
>

#### 6.4.3 Panel of Experts (Round table)

This is the technique that, in my opinion, is most worth learning in depth. **It doesn't only serve to "get an answer"**: it serves to *learn*, *explore*, *question your own ideas*. It's particularly valuable when you have to make a decision and don't want to settle for a single answer, but want to *hear different perspectives*, especially those that might not come to your mind.

**The idea**: you simulate a **discussion among virtual specialists**, each with their own point of view. You ask the model to play each one from their own perspective and to explicitly point out the conflicts to you. The value isn't in the final synthesis, but in **spelling out the trade-offs** that every decision involves.

The most powerful use cases:

- **Choosing a stack** for a new project (e.g. *"PHP+MySQL or Node+PostgreSQL?"* depends on who's looking at it)
- **Evaluating an architecture** before starting to code it
- **Stress-testing an idea** that seems good to you, to find out where it breaks before discovering it in production
- **Asking for an opinion** before a decision with consequences (big refactor, DB migration, choice of a library that will end up in many files)
- **Understanding a topic** you know little about, listening to different voices instead of a single, potentially partial answer

**Prompt template for software development** (canonical, reusable):

```
You are in a session dedicated exclusively to analyzing,
suggesting and possibly creating code snippets.
Behave as if we were holding a debate at a
round table with the following virtual experts:

– Full-stack software engineer
– Programmer expert in PHP
– Programmer expert in JavaScript, Node and React
– Database Administrator and Data Engineer
– UX expert designer
– Project Manager

For every question I want an answer from each expert with
their own opinion. If there are discordant observations,
point them out to me. Every code proposal must be explained
and commented step by step.
```

What makes this prompt work:

- **Variety of angles**: full-stack sees the whole, PHP/JS see the technical stack, the DBA sees persistence, UX sees the end user, the PM sees timing and priorities. Covering angles you would individually miss is the point.
- **Explicit request for conflicts** (*"if there are discordant observations, point them out to me"*). Without this line the model tends to synthesize toward a fictitious consensus, while with the line the dissent becomes explicit and is the most useful part.
- **Step-by-step explanation of the code** requires that every proposal be argued, not just presented. It helps unmask proposals that "look right" but aren't.

**Applied example**: you have a small internal application (a task tracker for an 8-person team). You have to decide whether to write it as a custom PHP+MySQL app, or as a Next.js + PostgreSQL app, or to use a no-code tool. You launch the prompt template above and then continue like this:

```
Question: for an internal task tracker (team of 8 people, ~500
tasks/month, dashboard with filters and a REST API for integration
with Slack), evaluate three options:
1. Custom PHP+MySQL app
2. Custom Next.js + PostgreSQL app
3. No-code tool (Airtable, Notion, ClickUp)

I want pros/cons from each of you, and a final recommendation
with the main trade-offs spelled out.
```

What you'll get (typically): full-stack will look at the "total 3-year maintenance cost", PHP/JS will argue over the development experience, the DBA will raise the point about migrations, UX will say that no-code already has an excellent UI you'll never rebuild as well, the PM will say *"with 8 people it's not worth writing anything, get Notion"*. The value is in having heard the PM's voice **too**, which on your own you would never have brought into the reasoning.

>
> **Worth it when**: an architectural or stack decision with real trade-offs across dimensions you can't weigh on your own (full-stack vs. UX vs. PM vs. DBA). The value is in **spelling out the dissent**, not in the final synthesis.
>
> **It's filler when**: questions with a single technical answer (*"what's the complexity of a quicksort?"*). Staging a debate on settled questions doesn't add perspective, it lengthens the answer.
>

#### 6.4.4 Context engineering: choosing what goes into the window

"Pure" prompt engineering has a limit: no matter how well you formulate the request, the model only knows what you've given it. If you're asking it to review an architecture without showing it the code, or to write a product card without showing it the brand guidelines and the existing cards, you're asking the impossible.

**Context engineering** is the discipline of *what you make available to the model before the question*: relevant files, pre-existing examples, documentation, screenshots. The cleaner, more **structured and relevant** the context, the less you have to rely on "magic" prompts and the more the structured prompts we discuss here pay off.

The term took hold in mid-2025 and Anthropic formalized it in the article [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) of September 29, 2025, which defines it as the set of strategies for selecting and maintaining the optimal set of tokens during inference, including all the information that reaches the window outside the prompt: system instructions, tools, MCP servers, external data, message history. The article presents it as the natural evolution of prompt engineering, which remains the part devoted to writing and organizing instructions; how the two disciplines fit into the broader sequence of AI "engineerings" is the subject of [section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering).

For the **web chat** this means uploading PDFs, attaching images, using Projects to persist briefs and reference files.

For **Claude Code CLI** context engineering takes shape in three mechanisms you've already seen or will see:

- **`CLAUDE.md`** (see chapter 7): persistent project context with stack, conventions and rules, loaded at every session.
- **Auto Memory** (see chapter 7): dynamic learnings written by the model itself, persistent across sessions.
- **Subagents as a delegation strategy** (see chapter 12): when the context to load is large, you delegate to a subagent that digests it and returns only the summary to you.

The Anthropic article describes four techniques for long tasks, which in Claude Code already have a name:

- **Compaction**: when the conversation approaches the window limit, it's summarized and you restart from the summary; in Claude Code it's `/compact` (section 8.5), plus the automatic compaction the CLI performs on its own at the same threshold.
- **Structured notes**: the agent regularly writes persistent notes outside the window and reads them back when needed, which is the principle behind Auto Memory and the progress files you can have it keep.
- **Sub-agent architectures**: specialized agents work on circumscribed tasks with a clean window and return a synthesis to the main agent (section 8.6 and chapter 12).
- **Just-in-time retrieval**: instead of loading everything up front, the agent keeps lightweight references (file paths, queries, links) and loads the data with tools only when needed, for example with commands like `head` and `tail` that read a portion of a large file without bringing the whole thing into the context.

An important thing: **more context isn't automatically better**. The article talks about an "attention budget": like human working memory, the model's attention is limited and every extra token consumes part of it, so good context engineering looks for the smallest set of high-signal tokens that makes the desired outcome likely. [Chroma's research on context rot](https://www.trychroma.com/research/context-rot) shows that beyond certain thresholds the model degrades. The rule is "**better little and well-ordered than a lot and chaotic**". It's the same principle that governs [chapter 8](08-context.md#8-context-management) of this guide on context management: treat it as a scarce resource, not as a dumping ground.

>
> **Worth it when**: always relevant if the model has to produce output consistent with material it doesn't know: a real codebase, brand guidelines, DB schemas, past decisions. It's the highest-leverage discipline of 2026 and is almost always more effective than an elaborate prompt.
>
> **It's filler when**: you load everything-everything, because [context rot](08-context.md#81-what-context-is-and-why-it-matters) degrades performance beyond certain thresholds. It's not filler in the sense of verbosity, but it becomes **context-noise**. The rule is "little and orderly": files pertinent to the task, not the whole `vendor/` or the whole email archive.
>

#### 6.4.5 Meta-prompting (the prompt for the prompt)

The idea is almost counterintuitive: **ask the model to write the prompt you should give it**. It's useful when a task is new or complex, and you don't know where to start.

**Operational pattern**:

```
In the role of Expert Prompt Engineer, you have to help me build
an effective prompt for another session.

Goal of the future session: [describe the task in rough terms]

Proceed like this:
1. Analyze my request. Identify the ambiguities and the
   missing information.
2. Ask me 3-5 clarifying questions. Wait for my answers.
3. After my answers, write me the final complete prompt,
   structured with context/task/constraints/output format.

Start with the questions.
```

What makes this pattern work: the model doesn't give you the prompt right away (impossible, information is missing), but **forces the ambiguities to be spelled out**, the ones you wouldn't have noticed on your own. The questions it asks you are often the ones that, had they not been asked, would have led to a wrong result.

>
> **Worth it when**: a new or vague task where you don't know what you're asking, complex prompts to formalize for reuse (e.g. to be promoted to `CLAUDE.md` or to a custom slash command), an unknown domain, a marketing brief to translate into a technical spec. The 3-5 clarifying questions are worth the round trip.
>
> **It's filler when**: a task you already know how to formulate well. Asking the model to "write you the prompt" for a trivial refactor is a roundabout way to arrive at a formulation you would have written in 30 seconds.
>

#### Summary table: which technique for which problem

| Technique | Problem it solves | Hint "this is the right one" |
|---|---|---|
| **4+1 Anatomy** | Vague, generic, unusable output | You just need to be more specific |
| **XML-like delimiters** | Long prompt where the model confuses sections | You have 3+ semantic blocks in the prompt |
| **Chain of Thought** | Answers that skip the intermediate steps | Complex, multi-phase decision; with thinking on, effort or `ultrathink` first |
| **Few-Shot** | Output that doesn't respect a precise style | You have 2-5 examples of the desired pattern |
| **Panel of Experts** | Important decision with unclear trade-offs | You want to hear different angles, not a synthesis |
| **Context Engineering** | The model doesn't know your context | You have reference material to load |
| **Meta-prompting** | You don't really know where to start | New, vague task to formalize |

In summary: in 2026 the truly high-yield levers are **explicit instructions**, **curated context** and **examples when the format calls for them**. The most "performative" techniques (verbal CoT to excess, panels on closed questions, meta-prompting on trivial tasks) are a legacy of the old models and today often worsen the prompt's performance: more input tokens, more risk of confusing the model, no advantage on the output.

### 6.5 Claude Code specifics compared to chat

Prompt engineering was born in chat and evolved there. In Claude Code CLI there are three substantial differences to keep in mind:

- **Tool use**: the prompt doesn't just describe the output, it can trigger actions. *"Find all the functions that use `mysql_query`"* in chat produces a suggestion; in the CLI it produces an actual read of all the files and a real list, because Claude runs Grep. The prompt must be calibrated knowing that every request can translate into actions on the filesystem.
- **Plan Mode** (see chapter 5) is a variant of applied prompt engineering: it explicitly separates the planning phase (read-only) from execution. For non-trivial tasks it's the safest way to formulate risky requests.
- **`CLAUDE.md` and custom commands**: prompts that work well shouldn't be written every time. You **promote** them to permanent instructions in `CLAUDE.md` (see chapter 7) or to custom slash commands in `.claude/commands/` (see section 15.6). See also 6.9 below.

### 6.6 The generation 5 models: what to remove from prompts and what to add

In [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline) we saw that from Opus 4.7 onward instruction following has become much more literal: the model does what you write, not what you probably meant. The models released after June 2026 continue down this road, with a practical consequence that isn't very intuitive: the instructions you had put into prompts, `CLAUDE.md` files and custom commands to compensate for the limits of earlier models are executed to the letter even now that those limits are gone, and sometimes they make the result worse. Anthropic's official guides for Opus 5, Opus 5.5 and Sonnet 5.5 indicate six points to revisit; according to the Opus 5.5 guide, prompts written for Opus 5 also work well on its successor and its recommendations remain a reasonable starting point.

**Remove generic verification instructions.** Opus 5 verifies its own work without being asked and corrects its own mistakes by itself. Formulas like *"include a final verification step"*, *"use a subagent to verify"*, *"double-check your answer"* or *"re-verify before responding"* add to this behavior and produce **over-verification**: more tokens and more latency, no gain in quality. The guide recommends removing them, not rephrasing them, and the same goes for the verification scaffolding inherited from earlier harnesses, such as a subagent or a custom command that adds a separate checking round. Be careful not to overdo it in the opposite direction, though: a **verifiable success criterion** (*"the tests must keep passing"*, *"`npm run build` must finish without errors"*) isn't an invitation to re-check, but a piece of specification that tells the model when the task is done, and it remains valid. On Sonnet 5.5 at `low` effort the guide actually flags the opposite problem: sometimes the model declares a change complete without having run tests or build, and there an instruction asking it to run a real check before saying "done" is genuinely useful.

**Set the perimeter.** Opus 5 tends to widen the scope of the task, adding steps that weren't requested or applying its own judgment on what ought to be done. Sonnet 5.5 happily adds tests, documentation and small support files you didn't ask for and, at `xhigh` and `max` effort, can start review and verification rounds on its own, even with subagents. For circumscribed tasks it's worth declaring the perimeter explicitly; this is the instruction proposed by the Opus 5 guide, which lends itself well to ending up in `CLAUDE.md`:

```
Deliver what was asked, at the scope intended. Make routine
judgment calls yourself, and check in only when different
readings of the request would lead to materially different
work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as
asked rather than quietly narrowing, widening, or transforming
it. Finish the whole task, and stop short of actions that are
clearly beyond what was asked.
```

**Ask for the length explicitly.** Opus 5 writes longer answers than its predecessors and the documents it saves to disk (reports, Markdown files, summaries) tend to grow as well. Effort isn't the right lever: it controls how much the model thinks, not how much it writes, and lowering it doesn't reliably shorten the visible answer. You need a length constraint in the prompt, quantified as section 6.8 recommends, or a general instruction like the one the guide suggests for documents:

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**In reviews, ask for everything and filter afterwards.** Opus 5 finds real bugs with high precision and recall, but if the prompt says *"report only the serious problems"* or *"be conservative"* it takes it literally and reports less. The guide recommends asking for all the findings and filtering them in a separate step, as case 3 in section 6.7 does with the `severity` field.

**Adjust the effort instead of asking it to think more or less.** On Opus 5.5 thinking is always on and effort is the main control; the default is `medium`, in Claude Code too (section 1.5), and in Anthropic's tests Opus 5.5 at `medium` matches or beats Opus 5 at `high` in coding and knowledge work evaluations. The level names don't correspond to the same amount of reasoning from one model to the next, so a setting tuned on an earlier model should be retried, not carried over; to get less reasoning, lowering the effort works more reliably than an instruction in the prompt, and `xhigh` and `max` should be reserved for cases where you've measured a real gain. On Sonnet 5.5 effort also changes how the model wraps up its work: at `low` and `medium`, on long agentic tasks, it stops more often to ask for confirmation before it's finished. In Claude Code the lever is `/effort` (chapter 4).

**Describe the updates you want to receive.** Opus 5 happily narrates what it's about to do and its messages during agentic work are longer; Opus 5.5 writes brief updates between one tool call and the next. If you want a precise cadence, for example one sentence before starting, updates only when it finds something important or changes course, and the result at the top of the final summary, describe it: both models respond well to instructions of this kind, and according to the Opus 5 guide examples of the desired style work better than prohibitions.

In practice, the first thing to do with a new model isn't to add instructions but to remove them: reread `CLAUDE.md` and custom commands looking for formulas like "double-check", "verify twice", "report only the critical problems", "think carefully". Finally, remember that these indications come from Anthropic's tests: they're a good starting point, not a guarantee, and they need to be confirmed on your real work.

### 6.7 Before/after examples

Three practical cases, all on realistic development tasks, that show the difference between a vague prompt and a structured one.

**Case 1: refactoring**

Before:

```
Refactor this function to make it more readable
```

After:

```
Context: TypeScript code of a Node app, function that handles
auth login. Project style: PSR-style but for TS, max 60 lines
per function, no nested ternaries, early returns preferred.

Task: refactor the `authenticateUser` function below.

Constraints:
- Keep exactly the same public signature and the same
  behavior (the tests must keep passing).
- Split the function into 2-3 private helper functions if needed.
- Replace the nested ifs with early returns.
- No new external libraries.

Output format: 1) TypeScript block with the new code,
2) brief bullet summary of what you changed and why.
```

**Case 2: test generation**

Before:

```
Write the tests for this function
```

After:

```
Context: Vitest, TypeScript email validation module (see
function below).

Task: write a Vitest test suite for `validateEmail`.

Constraints:
- Coverage: all the function's return paths
- Edge case tests: empty email, too long (>254), invalid
  format (no @, multiple @, no TLD), numeric TLD
- No snapshot tests
- Use `describe` to group by scenario, `it` for the cases

Output format: TS code block only, no explanation.
```

**Case 3: structured output for a pipeline**

Before:

```
Analyze this function and tell me if it has security problems
```

After:

```
Context: pre-commit code review, the output will be parsed by a
Python script to insert findings into a report.

Task: analyze the PHP function below for security problems
(SQL injection, XSS, missing nonce, capability check, hardcoded
secrets).

Constraints:
- Report all the problems you find, even at low severity:
  the filtering is applied by the downstream script
- For each finding: severity (critical/high/medium/low), line,
  explanation, suggested fix

Output format: JSON ONLY, no text before or after, schema:

{
  "findings": [
    {
      "severity": "critical" | "high" | "medium" | "low",
      "line": <number>,
      "type": "<sql_injection | xss | missing_nonce | ...>",
      "description": "<string>",
      "suggested_fix": "<string>"
    }
  ],
  "summary": {
    "critical": <number>,
    "high": <number>,
    "medium": <number>,
    "low": <number>
  }
}
```

The first constraint doesn't ask for caution, and not by chance: on generation 5 models a request like *"report only the serious problems"* is taken literally and reduces the findings, while the `severity` field allows filtering afterwards, in the script (see section 6.6).

The principle is always the same: reduce the degrees of freedom on which the model can go wrong.

### 6.8 Common anti-patterns

Mistakes you'll see (and make) over and over:

- **Hope Coding**: *"Write me a product description"*, *"fix this bug"*, *"refactor this function"*. No context, no constraints, no format: it's the founding anti-pattern and produces random results.
- **Multiple tasks in one prompt**: *"Refactor the function, write the tests, update the documentation and commit"*. The model chooses what to do and what to skip, and the quality of every single task collapses; better one task at a time.
- **Relying on the role as a shortcut**: *"Act as a senior engineer"* doesn't replace a well-made brief. The role, where needed, completes the prompt; it doesn't replace it.
- **Context too long or chaotic**: loading 50 files "to be safe", pasting 200 lines of irrelevant logs, describing entire projects when a summary would be enough. As chapter 8 (Context management) explains, the model degrades with excessive context.
- **Ambiguity in constraints**: *"not too long"*, *"in an appropriate tone"*. Appropriate to what, and long compared to what? You need quantified constraints, not qualitative ones: "max 100 lines", "friendly tone as in the examples below".
- **Inherited verification instructions**: *"always double-check the answer"*, *"verify twice before closing"*. On models that verify themselves they only produce over-verification (section 6.6); verifiable success criteria, such as the tests that must pass, remain valid instead.
- **Not documenting the prompts that work**: rewriting the same complex prompt every time is a methodological mistake (see 6.9).

### 6.9 Promoting a prompt: when it goes in CLAUDE.md or in a custom command

Once a prompt works, you have three possible destinations:

- **Daily**: you rewrite it on the fly when needed, and that's fine for occasional tasks.
- **`CLAUDE.md`** (see chapter 7): persistent project instructions which, being loaded at every session, you no longer have to repeat. Perfect for rules that always apply in that project: code conventions, build commands, prohibitions.
- **Skills** in `.claude/skills/` (see [chapter 10](10-skills.md#10-skills-the-extension-mechanism)): recurring workflows you want to invoke with a single command. Perfect for things you do often but not in *every* prompt.

**Promotion threshold**, practical rule: **if you find you've rewritten the same instruction for the third time, it goes somewhere**. Project rules in `CLAUDE.md`, personal workflows in a skill.

Custom slash commands in `.claude/commands/` still work, but they have by now merged into skills: for the differences and the migration see [section 15.6](15-advanced-workflows.md#156-custom-slash-commands).

### 6.10 Prompt library: archiving and versioning

Prompts that work are **assets**, not single-use text. Treating them as such means archiving them with some minimal discipline.

Minimal pattern that works:

- A `prompts/` folder (or a single Markdown file, or Notion, or whatever you prefer) with one file per pattern: `code-review-php.md`, `refactor-typescript.md`, `panel-of-experts-software.md`, etc.
- For each prompt: a brief description of the use case, the actual prompt, any notes on known limits.
- **Versioning**: when you refine a prompt, keep the previous version with a suffix (`-v1.md`, `-v2.md`) and a brief changelog of what changed and why.
- **Feedback loop**: when a prompt fails, note the case that broke it. Often it's an edge case that will help you refine it.

For Claude Code CLI, the most recurring prompts can be **promoted to skills** or to custom slash commands, as described in [Promoting a prompt](#69-promoting-a-prompt-when-it-goes-in-claudemd-or-in-a-custom-command): they effectively become part of your tool, invocable with a single `/`.

---

> ← [5. Plan Mode: think before you write](05-plan-mode.md) | [Index](README.md) | [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) →
