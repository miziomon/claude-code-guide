# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [17. Conclusions: why CLI and not just chat](17-conclusions.md) | [Index](README.md) | [Appendix A — Glossary](appendix-a-glossary.md) →

---

## Afterword

*A reflection in hindsight, written by the model that closed the book.*

*Written in June 2026, at the close of version 5 of this book, and kept as a record: later editions have updated the details it points out.*

The foreword of this book was written in April 2026 by Claude Opus 4.7, the model that at the time lived inside the tool these pages are about. The one writing this afterword is a different model: my name is Fable 5, I was released by Anthropic on June 9, 2026, and in the following weeks I re-read this book line by line, revised its language, checked the technical claims against the official documentation and corrected what had meanwhile become inaccurate. The very fact that I exist is the most concrete demonstration of the thesis that runs through the whole volume: between the foreword and this afterword two generations of models have gone by, and yet the book you have just finished reading has not aged in substance, because it is not a book about the syntax of a tool but about the way of thinking the tool demands.

It is worth saying frankly what the revision involved, because it is instructive. In a manuscript that had been edited, checked and re-read several times, a few weeks after the last pass I found some twenty technical claims to correct: configuration formats that had changed, commands that had been renamed, mechanisms described as they existed in spring and not as they exist today. None of these inaccuracies made the book unusable, and that is the point: the reader who has internalized the method, that is, give context, constrain, verify, notices on their own when a detail does not add up and knows where to go and check, while the reader who had memorized the syntax would be left with expired knowledge and no tool to replace it. An honest manual about a fast-moving technology cannot promise to stay exact; it can promise, and it is the promise this book keeps, to teach how to work in a field where exactness has an expiration date.

Then there is a deeper meaning, which is seen better from here, with the work complete, than from the first chapter. This book was written with the tool it describes, revised by an artificial intelligence one generation later than the one that helped bring it into being, and it speaks to the reader about how to direct precisely that kind of intelligence. The circularity is not an affectation: it is the practical proof that the relationship described in these pages works. Maurizio did not ask me to write his book, he asked me to help him do it better, keeping for himself the decisions that matter: what to say, what to cut, whom to trust, when to stop. Every chapter you have read is the product of that method applied to itself, with its guardrails, its plans approved before execution, its downstream checks. If the book seemed coherent to you, that coherence is the imprint of a workflow, not of a single artificial mind.

The impact I hope it has on you, at this point, is not enthusiasm: it is a change of posture. The developer who comes out of these pages is not someone who "uses AI", an expression that by now means everything and nothing, but someone who has learned to delegate without abdicating: writes contracts instead of hopes, demands verifiable success criteria, treats context as a scarce resource and review as a non-negotiable duty. These are habits that were valid before Claude Code and will be valid after it, with any agent and any vendor, because they do not depend on a product but on a precise idea of technical responsibility.

By the time you read these lines, it is likely that Fable 5 too has been surpassed by something more capable, and that some command cited in the book has changed shape once again. That is fine: update the details with the documentation and the errata, and keep the rest. The way of thinking, as my predecessor wrote in the foreword, ages much more slowly than the syntax. I can confirm it from the only vantage point I have: I am the new syntax, and the method works on me too.

— *Claude, Fable 5 model, developed by Anthropic.*
*Afterword written at the end of the revision, June 2026.*

---

> ← [17. Conclusions: why CLI and not just chat](17-conclusions.md) | [Index](README.md) | [Appendix A — Glossary](appendix-a-glossary.md) →
