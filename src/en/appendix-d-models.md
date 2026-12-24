# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Appendix C — Release notes](appendix-c-release-notes.md) | [Index](README.md) | [Note on the Author](about-the-author.md) →

---

## Appendix D — Model timeline

From November 2025 to December 2026 Anthropic released a new model almost every month. Here you'll find what changed with each release and what effect it had on Claude Code. Superseded models get a few lines; the ones in use today get a full card.

The data is up to date as of December 22, 2026 and comes from the official sources listed in [Appendix B](appendix-b-sources.md#appendix-b--sources). Prices are in dollars per million tokens, input and output. The table with all the prices and aliases is in [section 1.5](01-what-is-claude-code.md#15-the-claude-model-timeline).

<figure class="timeline">
<img src="../assets/timeline-modelli-en.svg" alt="Timeline of the Claude models from November 2025 to December 2026, divided into four rows: Fable, Opus, Sonnet and Haiku">
<figcaption>The releases from Opus 4.5 to Sonnet 5.6. The filled circles are the models that answer to the aliases <code>fable</code>, <code>opus</code>, <code>sonnet</code> and <code>haiku</code> today.</figcaption>
</figure>

### Generation 4 (November 2025 - May 2026)

**Opus 4.5** (November 24, 2025, 5/25). The price of Opus dropped to a third and the effort parameter was introduced. It is deprecated: it will be retired on January 22, 2027.

**Opus 4.6** (February 5, 2026, 5/25). It was the first Opus with the one-million-token window. In Claude Code it debuted with Agent Teams (v2.1.32).

**Sonnet 4.6** (February 17, 2026, 3/15). It brought the one-million window to the mid tier (v2.1.45). In Claude Code this model and Opus 4.6 use it only with the `[1m]` suffix.

**Opus 4.7** (April 16, 2026, 5/25). It follows instructions to the letter, and prompts have to be written accordingly (chapter 6). It introduced the `xhigh` effort (v2.1.111) and a new tokenizer. The same text produces about 30% more tokens.

**Opus 4.8** (May 28, 2026, 5/25). When it isn't sure it says so, instead of making things up. It arrived with dynamic workflows (v2.1.154). Today it receives the cybersecurity requests blocked on Fable and Opus.

### Generation 5 (June - July 2026)

**Fable 5 and Mythos 5** (June 9, 2026, 10/50). They opened a class above Opus, designed for very long autonomous work (v2.1.170). They are the same model. Fable adds safety filters and is open to everyone, while Mythos is reserved for approved organizations.

**Sonnet 5** (June 30, 2026, 2/10). It costs less than Sonnet 4.6 and checks its own work without being told (v2.1.197). It is still the default classifier for auto mode.

**Opus 5** (July 24, 2026, 5/25). It verifies without being asked and readily delegates to subagents (v2.1.219). That's why the "double-check everything" instructions in old `CLAUDE.md` files only burn tokens.

### Autumn 2026: lower costs

**Fable 5.1 and Mythos 5.1** (September 1, 2026, 10/50). The list price didn't change, but rereading the cache costs 75% less. According to Anthropic a typical session costs about a quarter less (v2.1.257).

**Opus 5.5** (September 22, 2026, 4/20). It was the first Opus of generation 5 to come down in price and became the default on all paid plans (v2.1.280). Thinking is always on and the effort starts at `medium`. It is still the default on the Enterprise plan.

**Sonnet 5.5** (September 28, 2026, 2/10). It has the same list price as Sonnet 5, but uses fewer tokens and responds faster (v2.1.284). Rereading the cache costs half as much.

**Haiku 5.5** (October 7, 2026, 0.10/0.50). It is still the model behind the `haiku` alias on the Anthropic API (v2.1.293). It brought the one-million-token window and adaptive thinking to the budget tier. Watch the price: above 100,000 prompt tokens it rises to 0.50/2.50. Use it for repetitive jobs and for exploration subagents.

### Fable 5.2 and Mythos 5.2 (November 9, 2026)

Fable 5.2 costs **8/40**, 20% less than Fable 5.1, and writes up to 30% faster. Rereading the cache costs $0.20. For the first time the Fable class has a fast mode, which costs twice as much and, on a subscription, draws only on usage credits. Mythos 5.2 is the same model, reserved for verified organizations.

In the announcement's figures the sharpest jump is on long technical work. On FrontierCode 2.0 it goes from 32.4% to 49.1%.

In Claude Code it has been the model behind the `fable` alias since v2.1.321. It starts at `medium` effort, while on the API the default is `high`. No plan uses it as the starting model, so you have to choose it yourself with `/model fable`.

The official prompting guide gives three pieces of advice that are useful in the CLI too:

- **Prune `CLAUDE.md`.** Fable 5.2 follows every old precaution to the letter. Instead of "never", write when the rule applies and why.
- **Say what is left to do.** At low effort it may stop before the end, and "continue" is too vague.
- **Keep an eye on delegation.** It readily uses subagents, which can weigh heavily on the bill.

Use it for huge migrations and open-ended problems, after trying Opus 5.6.

### Opus 5.6 (December 21, 2026)

Opus 5.6 costs **4/20**, like Opus 5.5, and replaces it as the starting point. As of v2.1.354 it is the default on the Pro, Max, Ultra and Team plans and on the API. On the Enterprise plan the default is still Opus 5.5, and the 5.6 models can be selected only after an administrator has enabled them.

The gain shows mostly at `medium` effort, which is the default. On FrontierCode 2.0, at that level, it goes from Opus 5.5's 31% to 56%, with a lower cost per run. In the announcement table it is also ahead of Fable 5.2 in almost all the tests, at half the price. These are Anthropic's numbers: before changing your habits, run a test on your own code.

When you move from Opus 5.5, check four things:

- **Effort.** The level you had saved is not carried over. Start again from `medium` and try `low` too.
- **Prompts.** The ones written for Opus 5.5 are fine as they are. Fix only what you see going wrong.
- **Fast mode.** For now it works only on Google Cloud. Elsewhere, if you want speed, stay on Opus 5.5.
- **Data retention.** Anthropic keeps the data for 30 days, unless there are specific agreements. Opus 5.5 didn't have this constraint: if you work for clients with strict rules, check first.

To go back, just use `/model claude-opus-5-5`.

### Sonnet 5.6 (December 21, 2026)

Sonnet 5.6 costs **2/10**, like Sonnet 5.5. It has been the model behind the `sonnet` alias since v2.1.354 and is the one that executes the plans of `opusplan`. On FrontierCode 2.0, at the highest effort, it climbs from 42.2% to 52.1%. On Terminal-Bench 4.1, on the other hand, it slips slightly, from 68.8% to 67.9%.

The list price is the same, but the bill isn't. With Claude Code's settings it costs about 10% more than Sonnet 5.5, because it loads more tools into the context. If cost matters, try the `low` effort: according to Anthropic it costs less than at `medium` and often gives better results than Sonnet 5.5.

Here too, three pieces of advice from the prompting guide:

- **Set the limits of the work.** It may make changes you didn't ask for. Write "make the smallest change that solves the problem".
- **Ask for a complete report.** At the end it may leave out a few details. Have it list the changes, the errors and anything it didn't verify.
- **Protect file paths.** When it compacts the conversation it may lose them. Tell `/compact` to keep them.

Use it to carry out a plan that's already written and for subagents of medium difficulty.

### When a filter blocks the request

Recent models have safety filters in four areas. If a filter triggers, Claude Code repeats the request on another model. It can happen even with harmless code, for example in a security test on your own site.

| Model | Cybersecurity | Biology | Cryptanalysis | LLM research |
|----------|----------|----------|----------|----------|
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |

Haiku 5.5 has no fallback: the request ends with a refusal. The switch for cryptanalysis requires v2.1.345. To turn off the automatic switch, open `/config` and, under "Switch models when a message is flagged", choose "Ask each time".

---

<section class="interior-blank"></section>

---

> ← [Appendix C — Release notes](appendix-c-release-notes.md) | [Index](README.md) | [Note on the Author](about-the-author.md) →
