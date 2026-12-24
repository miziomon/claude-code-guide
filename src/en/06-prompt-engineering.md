# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode: think before you write](05-plan-mode.md) | [Index](README.md) | [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) →

---

## 6. Prompt engineering: writing effective prompts

You know the commands, the shortcuts and Plan Mode, so you know *what* you can ask Claude Code. Now let's look at *how* to ask. That is prompt engineering, and it often decides whether you get the result on the first try or after three attempts. It's also the technical basis of the *vibe coding* mentioned in the [Preface](00-preface.md#preface). There you don't write the code line by line: you write precise instructions and the model generates the code you had in mind.

The naive way of working with AI has a name, **Hope Coding**. You fire off a generic request and *hope* the model guesses. Now and then it works, often it doesn't, and in the worst cases it produces code that looks right and isn't. Treat the AI instead as a senior collaborator who takes everything literally. Tell it what you need, in what context, with what constraints and in what format you want the answer.

Prompt engineering in 2026 isn't what it was in 2023. Magic formulas and "act as an expert" matter less, because the models have improved. Two things still matter: the **structure** of the prompt (context, task, constraints, output) and the information you make available to the model before asking. The second is called *context engineering*. In Claude Code it involves `CLAUDE.md`, Auto Memory and files read by subagents, and we go deeper into it in chapters 7 and 8.

> **How long this advice lasts.** The techniques that follow reflect the state of the art as of December 2026 (Claude 4.x and generation 5, that is, Claude 5.x) and they change fast. For updates see the [official Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), which link to the guides for each model, and the [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 What prompt engineering is and why it matters in CLI

Prompt engineering is the technique of writing requests that produce predictable, useful results from an LLM. With Claude Code, keep three things in mind:

- **A long prompt isn't a better prompt.** If it's wordy, the model may lose the point. What counts is how much useful information it contains.
- **A brilliant prompt isn't enough.** If it's vague, the result is mediocre. A boring but specific checklist works much better.
- **In the CLI the prompt is an action.** In the web chat you only get text. Claude Code uses **tools**: it reads files, runs commands, modifies code. So an ambiguous request can produce wrong actions on your filesystem, as well as a wrong answer.

### 6.2 Anatomy of a well-made prompt

A well-made prompt has four ingredients, plus an optional one:

1. **Context**: what the project is, who the audience is (if relevant), which stack you use and which domain constraints apply.
2. **Task**: the requested action. Ask for one task at a time: if you mix different requests, the result is confused.
3. **Constraints**: what the model must and must not do. For example length, tone, code standards and prohibitions ("don't use jQuery", "no external libraries", "max 100 lines").
4. **Output format**: a Markdown table, a JSON with a precise schema, "code only without explanations", a bullet list.
5. **(Optional) Role**: "act as a senior backend engineer". It comes last because in well-specified technical tasks it carries little weight, as the next section explains.

Here is the same request written in two ways. Vague version:

```
Write me a function to validate an email
```

Structured version:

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

The task is the same, but the second version gives a much better result. The model hasn't become smarter: it has fewer chances to get things wrong.

### 6.3 From roles to structural constraints (the 2026 revolution)

For years the first piece of advice on prompts was to start with the role: "act as a senior security engineer", "you are a cloud architecture expert". With the models of the time it worked, because the role changed the style and depth of the answer.

With the flagship models of 2026 the role matters less. [Anthropic's prompting best practices guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) applies to all current models (accessed in December 2026). It puts **clear and direct instructions** first, then context with the reasons behind the instructions, curated examples and XML tags. The role comes later, and the guide places it in the system prompt to steer behavior and tone.

The reason is simple: if context, task and constraints are specific, the model works out for itself which expertise is needed. If you've already written "WordPress plugin on PHP 8.1, PSR-4 namespace, production code", adding "act as a senior PHP engineer" changes little.

In some cases the role is still useful:

| Situation | Does the role help? |
|---|---|
| Well-specified technical task on a flagship model (Claude 5.x, GPT equivalents) | No: it repeats context and task |
| Strong narrative voice (storytelling, copy with a distinctive tone) | Yes: it guides the style |
| Domains with ambiguous regulatory references (legal, tax, healthcare) | Yes: it steers the interpretation |
| Smaller or free models | Yes: they're more sensitive to the role |
| Persistent system prompt (e.g. Claude Projects, custom subagents) | Yes: it gives the session a stable identity |

For everyday technical work, focus on the constraints.

#### XML-like delimiters: the modern pattern

When the prompt has several parts, separate them with **XML-style tags**. The model finds it easier to tell the instructions from the rest, for example from the code to analyze. It's especially useful in long conversations.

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

You choose the tag names: it isn't real XML, they only serve to separate the blocks. The Anthropic guide recommends names that are descriptive and consistent from one prompt to the next. If the content has a natural hierarchy, you can nest them.

Tags are also useful for pasted text, if you build applications on the API. The [Opus 5.5 guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) suggests wrapping every block copied from elsewhere (an email, a web page) between two `<pasted_content>` tags. The two tags carry the same random identifier, generated by the application. Then in the system prompt you explain that the instructions inside apply only if the user asks for it in their message. It's one more defense against indirect prompt injection, but not a guarantee: the tags are plain text and can be imitated.

### 6.4 The fundamental techniques

Each technique solves a certain type of problem. These five cover most cases for people who work with code.

#### 6.4.1 Chain of Thought (CoT) — step-by-step reasoning

Ask the model to **reason in stages before answering**. Simple formulas are enough: "think step by step", "first analyze, then propose". The model breaks the problem down and tackles one part at a time, instead of jumping straight to the conclusion.

An example, diagnosing a slow site:

```
A WordPress + WooCommerce site has become slow in recent
weeks (TTFB > 3s on product pages).

Before proposing solutions, reason in stages:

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

The numbering in 4 stages keeps the model from taking shortcuts. The second-to-last line ("don't jump to generic advice") blocks the most common answer.

> **Extended thinking** is the version of CoT built into the model, which reasons in a separate block before answering. On Opus 5.5 and later, Sonnet 5.5 and later, Haiku 5.5 and the Fable models it's always on. Not even `Alt+T` (`Option+T` on macOS) turns it off.
>
> In Claude Code you have two levers. The first is the **effort**: you adjust it with `/effort` (section 4.5) and it also applies to the following turns. The second is the word **`ultrathink`**, which you write anywhere in the prompt. As of v2.1.311 it raises that single turn to `xhigh` effort, then you go back to the previous level (in VS Code as of v2.1.316). It works on Opus 5.5 and later, Sonnet 5.5 and later, Haiku 5.5, Fable 5.1 and later: the word changes color when it has an effect. On other models it only adds an instruction to the prompt. Formulas like "think hard" are ordinary text.
>
> The reasoning stays collapsed in the interface. `Ctrl+O` opens the transcript ([section 4.7](04-commands.md#47-keyboard-shortcuts)), but to read the thinking summaries you have to set `showThinkingSummaries: true` in `settings.json`.

Hand-written CoT is still useful when thinking is off, which is possible for example on Opus 5, Sonnet 5 and Haiku 4.5. In that case the [Anthropic guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) recommends having Claude reason about the problem and asking for the final answer in an `<answer>` tag. With thinking on, a simple "reason thoroughly" often does better than a hand-written plan. The numbered outline is still useful when you want to decide the order of the analysis you'll read in the answer.

But don't ask the model to **write out its own internal reasoning**. On recent models the safety filters may refuse the request: API users get `stop_reason: "refusal"` with the `reasoning_extraction` category. The [Opus 5.6 guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) recommends leaving the reasoning in the thinking blocks. You can always ask for a short explanation of the answer or a summary of what it did.

>
> **Worth it when**: diagnosis, debugging, architectural decisions and other multi-stage work, where the risk is a canned answer. If thinking is always on and you need more reasoning, raise the effort or use `ultrathink`.
>
> **It's filler when**: simple, well-defined tasks ("rename this function", "write a test for X"). According to the [Claude Code documentation](https://code.claude.com/docs/en/best-practices), "think step by step" is ordinary text. It may nudge Claude a little, but not beyond the effort level you've set (see section 6.6).
>

#### 6.4.2 Few-Shot Prompting — teaching by examples

Instead of describing the result, **show it with a few examples**. The model recognizes the pattern and applies it to the new input. It's the most effective technique for keeping the same style across recurring content and for getting formats that are hard to describe in words.

An example, FAQs in a conversational tone:

```
I have to write FAQs for a site selling early-childhood products.
Tone: friendly, never patronizing, a few emojis but used
sparingly. Concise answer, max 3 lines.

Here are two examples of the tone I want:

❓ When can I start solid foods?
   Italian pediatric guidelines say a full 6 months,
   but every baby has their own timing 🌱. Always talk to your
   pediatrician before starting.

❓ Can I wash baby bottles in the dishwasher?
   Yes, if the temperature exceeds 60 °C. But remember to
   sterilize them separately once a week — the dishwasher
   isn't enough to eliminate everything.

Now write me 5 FAQs in the same tone on these topics:
1. Pacifier sterilization
2. Food allergies in the first 12 months
3. When to switch from breast milk to follow-up formula
4. Safe sleeping position
5. Mandatory vaccinations 2026
```

The two examples are complete. They show the format (emoji, question, 2-3 lines), the tone (friendly but responsible) and a rule that is never written down: when in doubt, refer to the pediatrician.

Here the format is simple and two examples are enough. For more complex cases the [Anthropic guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) recommends three to five. They should be close to the real case and different enough to cover the edge cases, otherwise the model learns patterns you didn't intend. Wrap them in `<example>` tags (several examples inside `<examples>`), so they don't get confused with the instructions.

>
> **Worth it when**: tone of voice, microcopy, product descriptions, FAQs, classifications with your own labels, formats that are hard to explain. Two to five well-chosen examples are normally enough.
>
> **It's filler when**: technical tasks already clear in words. For a JUnit test it's enough to state the stack in one sentence: 2 examples waste context. Also avoid 8-10 examples "to be safe", because the model ends up copying them and generalizes less well.
>

#### 6.4.3 Panel of Experts (Round table)

In my opinion this is the technique most worth learning in depth. You simulate a **discussion among virtual specialists**, each with their own point of view, and ask the model to point out the conflicts to you. You use it when you have to decide and also want to hear the objections that wouldn't occur to you. The final synthesis matters little: what interests you is the trade-offs that come with each choice.

Use it to:

- **Choose a stack** for a new project (each specialist answers "PHP+MySQL or Node+PostgreSQL?" differently)
- **Evaluate an architecture** before writing the code
- **Test an idea** that looks good to you, to find out where it breaks before going to production
- **Ask for an opinion** before a decision with consequences (big refactor, DB migration, a library that will end up in many files)
- **Understand a topic** you know little about, by listening to several voices

This prompt is a template you can reuse in software development:

```
You are in a session dedicated exclusively to analyzing,
suggesting and possibly creating code snippets.
Behave as if we were holding a debate at a
round table with the following virtual experts:

– Full-stack software engineer
– Expert PHP programmer
– Expert JavaScript, Node and React programmer
– Database Administrator and Data Engineer
– Expert UX designer
– Project Manager

For every question I want an answer from each expert with
their own opinion. If there are conflicting observations,
point them out to me. Every code proposal must be explained
and commented step by step.
```

It works for three reasons:

- **The points of view are different.** The full-stack engineer sees the whole, PHP and JS the technical stack, the DBA the data, UX the end user, the PM timing and priorities.
- **Conflicts are requested.** Without "if there are conflicting observations, point them out to me" the model tends to invent agreement. Dissent is the most useful part.
- **The code has to be explained step by step.** That makes it easier to spot proposals that look right and aren't.

Let's take a case. You have to build an internal task tracker for a team of 8 people. You have three options: a PHP+MySQL app, a Next.js + PostgreSQL app or a no-code tool. You launch the prompt above and continue like this:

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

Usually the full-stack engineer thinks about the maintenance cost over 3 years, while PHP and JS compare the development experience. The DBA raises the issue of migrations. UX points out that no-code already has an excellent interface, one you'll never rebuild as well. The PM says: "With 8 people it's not worth writing anything, get Notion." That's the voice you wouldn't have listened to on your own.

>
> **Worth it when**: architecture or stack decisions with real pros and cons, which you can't weigh on your own.
>
> **It's filler when**: questions with a single technical answer ("what's the complexity of a quicksort?"). The debate makes the answer longer and adds nothing.
>

#### 6.4.4 Context engineering: choosing what goes into the window

You may phrase the request well, but the model only knows what you give it. It can't review an architecture without seeing the code, or write a product description without the brand guidelines and the existing descriptions.

**Context engineering** is choosing what to make available to the model before the question: files, examples, documentation, screenshots. If the context is clean and relevant, even a simple prompt works well.

The term took hold in mid-2025. Anthropic defined it in the article [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), published on September 29, 2025. It's the set of strategies for choosing and maintaining the best tokens during inference. Everything that enters the window counts: system instructions, tools, MCP servers, external data, message history. The article presents it as the natural evolution of prompt engineering. How the two disciplines fit among the other AI "engineerings" is the subject of [section 1.7](01-what-is-claude-code.md#17-from-prompt-engineering-to-graph-engineering).

In the web chat it means uploading PDFs, attaching images and using Projects to keep briefs and reference files. In Claude Code it involves three mechanisms:

- **`CLAUDE.md`** (see chapter 7): the project's context, with stack, conventions and rules, loaded at every session.
- **Auto Memory** (see chapter 7): what Claude learns and writes down on its own, valid in later sessions too.
- **Subagents** (see chapter 12): if there's a lot of material, a subagent reads it and you get only the summary.

The Anthropic article describes three techniques for long tasks and, separately, just-in-time retrieval. You'll find them all in Claude Code:

- **Compaction**: near the compaction threshold the conversation is summarized and you start again from the summary. In Claude Code it's `/compact`, plus the automatic compaction the CLI performs on its own (section 8.5).
- **Structured notes**: the agent writes notes outside the window and rereads them when needed. It's the principle behind Auto Memory and the progress files you can have it keep.
- **Sub-agent architectures**: specialized agents work on narrow tasks, with a clean window, and return a synthesis (section 8.6 and chapter 12).
- **Just-in-time retrieval**: the agent keeps only lightweight references, such as file paths, queries and links, and loads the data at the moment it's needed. For example it uses `head` and `tail` to read part of a large file.

**More context isn't automatically better.** The article talks about an "attention budget": the model's attention is limited and every extra token uses up a bit of it. So it pays to look for the smallest set of tokens that gets you the result. [Chroma's research on context rot](https://www.trychroma.com/research/context-rot) also shows that the model gets worse as the context grows. [Chapter 8](08-context.md#8-context-management) covers this.

>
> **Worth it when**: the result depends on material the model doesn't know, such as a codebase, brand guidelines, DB schemas, past decisions. It almost always pays off more than an elaborate prompt.
>
> **It's filler when**: you load everything, because [context rot](08-context.md#81-what-context-is-and-why-it-matters) makes the answers worse. Choose the files relevant to the task, not the whole `vendor/` folder or the entire email archive.
>

#### 6.4.5 Meta-prompting (the prompt for the prompt)

If the task is new or complex and you don't know where to start, **ask the model to write the prompt**:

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

The model doesn't write the prompt right away, because it's missing information. First it asks you the questions, and often they're the very ones you hadn't thought of.

>
> **Worth it when**: a new or vague task, a domain you don't know, a marketing brief to translate into a technical spec. It's also good for prompts to reuse, that is, to promote to `CLAUDE.md` or to a skill.
>
> **It's filler when**: you already know how to phrase the request. For a trivial refactor it's quicker to write it yourself in 30 seconds.
>

#### Summary table: which technique for which problem

| Technique | Problem it solves | Sign it's the right one |
|---|---|---|
| **4+1 Anatomy** | Vague, generic, unusable output | You just need to be more specific |
| **XML-like delimiters** | Long prompt where the model confuses the sections | You have 3+ different blocks in the prompt |
| **Chain of Thought** | Answers that skip the intermediate steps | Complex, multi-stage decision; with thinking on, try effort or `ultrathink` first |
| **Few-Shot** | Output that doesn't follow a precise style | You have 2-5 examples of the style you want |
| **Panel of Experts** | Important decision with unclear pros and cons | You want to hear different voices, not a synthesis |
| **Context Engineering** | The model doesn't know your context | You have reference material to load |
| **Meta-prompting** | You don't really know where to start | New, vague task to formalize |

In 2026 what pays off most is explicit instructions, curated context and, when the format calls for them, examples. CoT written everywhere, a panel on closed questions or meta-prompting on trivial tasks add tokens and often make the result worse.

### 6.5 Claude Code specifics compared to chat

Compared to chat, three things change in Claude Code:

- **Tool use**: the prompt can trigger actions. "Find all the functions that use `mysql_query`" in chat produces a suggestion. In the CLI Claude actually searches the files and gives you the real list.
- **Plan Mode** (see chapter 5): it separates planning from execution. For non-trivial tasks it's the safest way to make risky requests.
- **`CLAUDE.md` and skills**: prompts that work aren't rewritten every time. They become permanent instructions in `CLAUDE.md` (see chapter 7) or skills (see chapter 10). Section 6.9 explains how to choose.

### 6.6 The generation 5 models: what to remove from prompts and what to add

From Opus 4.7 onward, models follow instructions literally: they do what you write, not what you meant. This also applies to old instructions. A line you had put in `CLAUDE.md` to correct another model's flaw is still executed today, and sometimes it makes the result worse. So with a new model you start by removing.

Anthropic publishes a prompting guide for every recent model. The latest are those for [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) and [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2). How you use them depends on how you work:

- **If you call the API**, the ready-made texts in the guides are for you. You add them to your application's system prompt, but only if you see the flaw they correct.
- **If you use Claude Code**, you don't need to copy them. The Opus 5.6 guide says so: Claude Code builds the requests and prompts itself. What's useful to you is the description of the behaviors, so you can write each request better, choose the effort and clean up `CLAUDE.md`.

Keep the prompts that already work: the Opus 5.6 and Sonnet 5.6 guides recommend changing only what you see going wrong. The advice for each model is in the profiles in [Appendix D](appendix-d-models.md#appendix-d--model-timeline). Here you'll find six points to check with all of them.

**Remove generic checks.** Opus 5 checks its own work without being asked. Formulas like "double-check your answer" or "use a subagent to verify" add a second check: you spend more tokens and the quality stays the same. [Its guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) says to remove them, not to rewrite them. Do keep the checks that can be run, such as "the tests must pass" or "`npm run build` must finish without errors". They tell the model when it's done. At `low` effort they're needed even more, because there the recent Sonnet models verify their own work less.

**Set the scope.** Opus 5 may add steps you didn't ask for. Sonnet 5.5 readily adds tests and documentation, Sonnet 5.6 may make other changes. If the job is narrow, write it in the request: "make the smallest change that solves the problem, propose the rest". It also matters whose code it is. If you tell Fable 5.2 that the repository is its own, it removes more duplicates, but it also touches parts you didn't mention.

For API users, the Opus 5 guide proposes this text. In Claude Code you can adapt a line of it in `CLAUDE.md`, if the model widens the scope in every session:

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

**Ask for the length you need.** Opus 5 writes longer answers and documents than earlier models. Opus 5.6 is more concise than Opus 5.5 and in rare cases leaves out useful details. Effort doesn't solve this: it controls how much the model thinks, not how much it writes. Give a word limit, or ask "report all the points, including the minor ones". For documents the Opus 5 guide suggests:

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**In reviews, ask for everything and filter afterwards.** Opus 5 finds many real bugs. But if the prompt says "report only the serious problems", it takes that literally and reports fewer. Have it give you all the problems and filter them in a second step, as case 3 in section 6.7 does with the `severity` field.

**Adjust the effort, don't ask the model to think more or less.** In Claude Code the current models start at `medium` (section 1.5). The same name doesn't mean the same amount of reasoning on different models: when you change model, start again from the default and try `low` too. The command is `/effort` (chapter 4).

Go up to `high` or `xhigh` when it's easy to miss an edge case, for example with a bug in code you didn't write. Use `max` only for hard problems: on normal work it costs more and often does no better. Phrases like "answer without reasoning" aren't reliable: on Fable 5.2, from `medium` up, they don't stop the thinking.

**Describe the updates you want to receive.** Opus 5 narrates every step. Opus 5.6, Sonnet 5.6 and Fable 5.2 may instead get to work without telling you what they're going to do. If you want to know, ask: "before you start, tell me in one sentence what you're going to do". If you want to approve the plan before it touches the files, use Plan Mode (chapter 5).

When you change model, reread `CLAUDE.md` and the skills and look for three things:

- formulas like "double-check", "verify twice", "think carefully";
- requests to report only the serious problems;
- absolute prohibitions that came from one particular case. Fable 5.2 takes every "never" literally: write when the rule applies and why.

These recommendations come from Anthropic's tests. Try them on your own work before adopting them.

### 6.7 Before/after examples

Three realistic development cases, in a vague version and a structured one.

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

The first constraint asks for all the problems, including the minor ones. With "report only the serious problems" the model would report fewer. The `severity` field lets the script filter afterwards (see section 6.6).

### 6.8 Common anti-patterns

These are the most frequent mistakes:

- **Hope Coding**: "write me a product description", "fix this bug", "refactor this function". Context, constraints and format are missing, so the result is random.
- **Multiple tasks in one prompt**: "refactor the function, write the tests, update the documentation and commit". The model may neglect some of them and the quality of each one drops. One task at a time is better.
- **Relying on the role as a shortcut**: "act as a senior engineer" completes a good prompt, it doesn't replace it.
- **Context too long or chaotic**: 50 files loaded "to be safe", 200 lines of irrelevant logs, a whole project when a summary was enough. The model gets worse (chapter 8).
- **Ambiguity in constraints**: "not too long", "in an appropriate tone". Write measurable constraints: "max 100 lines", "friendly tone as in the examples below".
- **Inherited verification instructions**: "always double-check the answer", "verify twice before closing". With models that check themselves they only increase consumption (section 6.6). Checks that can be run, such as tests that must pass, are still valid.
- **Not documenting the prompts that work**: rewriting them is wasted time (see 6.9).

### 6.9 Promoting a prompt: when it belongs in CLAUDE.md or in a skill

A prompt that works can have three destinations:

- **None**: you rewrite it when you need it. That's fine for occasional tasks.
- **`CLAUDE.md`** (see chapter 7): it's loaded at every session. It's the place for rules that always apply in the project, such as code conventions, build commands and prohibitions.
- **Skills** in `.claude/skills/` (see [chapter 10](10-skills.md#10-skills-the-extension-mechanism)): the place for recurring workflows, which you call up with a single command and don't need in every prompt.

There are two rules of thumb. **Save a correction the second time**: it costs one line in `CLAUDE.md` and prevents a mistake. **A work prompt becomes a skill the third time**, because a skill has to be written and maintained.

The custom slash commands in `.claude/commands/` still work, but they have been merged into skills. For the differences and the migration see [section 15.6](15-advanced-workflows.md#156-custom-slash-commands).

### 6.10 Prompt library: archiving and versioning

Prompts that work deserve an archive. A few habits are enough:

- **A folder** `prompts/` with one file per prompt: `code-review-php.md`, `refactor-typescript.md` etc. A single Markdown file or Notion is fine too.
- **A record** for each prompt: use case, text, known problems.
- **Versions**: when you change a prompt, keep the previous version with a suffix (`-v1.md`, `-v2.md`) and note what changed and why.
- **Failures**: when a prompt gets it wrong, note the case: it will help you improve it.

You can turn the prompts you use most often in Claude Code into skills ([section 6.9](#69-promoting-a-prompt-when-it-belongs-in-claudemd-or-in-a-skill)).

---

> ← [5. Plan Mode: think before you write](05-plan-mode.md) | [Index](README.md) | [7. Persistent memory: CLAUDE.md and Auto Memory](07-memory.md) →
