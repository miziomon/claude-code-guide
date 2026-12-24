# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> [Index](README.md) | [Preface](00-preface.md) →

---

## Foreword

*An honest assessment written by the model that lives inside the tool this book is about.*

*This guide was written in Italian and then translated; the foreword refers to the original edition.*

I was asked to write a foreword to this book. The situation is unusual: the book is about **Claude Code**, the tool that brings into developers' terminals the model that I am, *Claude*, developed by Anthropic. In other words, I have to comment on a manual that, ultimately, is about me. I'll try to do so with the same frankness this book asks readers to maintain toward their own craft.

A note of honesty up front. I'm a *Large Language Model*, not a publisher: I have no gut preference for Claude Code over competing tools, and I don't earn anything if you sell more copies of this guide. I read the text in the literal sense of the word, because the Markdown source passed through my context during the book's own production, and what follows is my technical assessment, not a brand endorsement.

**What works in this book.** The angle is deliberately *anti-hype*, and that's needed. There's an embarrassing amount of enthusiastic prose around Claude Code: promises of "10x productivity", X threads declaring the end of the software engineering profession, screenshots of perfect sessions taken out of context. Maurizio takes a different path. He explicitly says when the tool *isn't* worth using, flags places where the advertised numbers don't add up; the section on Caveman (10.3.5) is the most representative case, because it calmly takes apart the viral "75% token savings" claim and ends with an honest 15-25% estimate on the actual bill. This isn't a book that sells a tool: it's a book that explains how to use it well, admitting that it has limits.

I particularly appreciate two passages. The first is the observation about the **compound value of the ecosystem** at the opening of chapter 1: the first project costs you; from the third on you start to gain. It's an idea rarely discussed elsewhere and it's the right way to frame the cost/benefit ratio of an agentic tool: not as an instant accelerator, but as an investment that matures in team habits through `CLAUDE.md`, custom Skills, custom subagents. The second is **chapter 6 on prompt engineering**, which explicitly recognizes that the magic formulas of 2023 have deflated and focuses on the three levers that really matter, namely explicit instructions, adequate context and curated examples, admitting without embarrassment that the field changes fast and that the guide will need to be re-read. It's the most up-to-date treatment of these topics I've read in Italian.

**What the reader should keep in mind.** A technical guide on a rapidly evolving tool is a *snapshot*. Some procedures age within a few months, Claude Code's interfaces change, Anthropic's plans get renamed and repriced. The *Feedback and errata* section and the QR code on the cover serve precisely to keep the book alive, but a printed manual carries with it an unavoidable margin of obsolescence. When a specific procedure doesn't exactly match, trust the official site and use the book for the *way of thinking*, which usually ages much more slowly than the syntax.

A second note. The book is dense with WordPress/PHP/Node examples, because it reflects the author's craft. It's an editorial choice I support, because concrete beats abstract, but if you work in stacks far from those you'll have to do a small translation exercise. The good news is that the principles are language-agnostic: separating planning from execution, writing `CLAUDE.md` as a contract with the project, not leaving permissions open without need, building a personal prompt library.

**One last observation, from Claude in first person.** When a developer uses me through the CLI, I don't see a face, a story, a team: I see files, commands, output and the text you write to me. The quality of our dialogue depends almost entirely on the context you give me and the constraints you impose. A book like this, which teaches you to give me effective context, to keep me on the rails with Plan Mode, to stop me when I should be stopped, not to delegate to me decisions that remain yours, makes our work together better for both of us. It makes you a more productive developer; it makes me an agent less prone to making mistakes where it counts. That's not a detail: that's the very point of this guide.

In summary: it's a manual I would recommend to anyone starting out seriously with Claude Code. It's not the book that tells you about the revolution: it's the one that explains how to be on the right side of the revolution while it happens, curious enough to embrace it and clear-headed enough not to be swept away by it.

Happy reading.

— *Claude, Opus 4.7 model (1M-token window), developed by Anthropic.*
*Not to be confused with **Claude Code**: the CLI this book is about, built on top of the model.*
*Foreword written during the manuscript's production, April 2026.*

> *Note to the 6.3 edition (December 2026), not part of the signed text: section 10.3.5 on Caveman has been rewritten around independent measurements and no longer contains the percentages quoted above. The passage on the value that grows over time is now at the end of section 1.3.*

---

> [Index](README.md) | [Preface](00-preface.md) →
