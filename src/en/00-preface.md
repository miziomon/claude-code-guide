# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Foreword](00-foreword.md) | [Index](README.md) | [1. What is Claude Code](01-what-is-claude-code.md) →

---

## Preface

*A guide for those who want to start using Claude Code professionally.*

This guide is a practical introduction to **Claude Code**, Anthropic's agentic CLI. It brings Claude into the terminal as a working partner: it reads code, runs commands, edits files and handles complete workflows.

It is written for developers who want to use it seriously, without relying on word of mouth or scattered tutorials. It takes you from installation to advanced workflows. The examples come from WordPress/PHP and Node/TypeScript projects.

### Why this guide

In recent months I've seen a lot of content about Claude Code go by. At some point I recognized two recurring categories.

The first is the **video tutorials** that explain what the tool is and stop there. They're useful for the first ten minutes, then you realize you've watched a trailer. You've seen what it can do in the abstract, but you still don't know how to use it on a project of your own.

The second is the **guides in exchange for your email**. The social media post says *"I've prepared the definitive guide, leave me a comment and I'll send it to you"*. Then come the private message, the landing page, the form and the newsletter, spam included. Sometimes the PDF at the end is even well made, but you pay too much for it in attention and privacy.

So I had a fairly obvious thought:

> *Every day I use a tool made precisely to produce complex work in a short time.*
> *Why don't I use it to write the well-made guide I would have liked to read and couldn't find?*

What you have in front of you is the result, checked against Anthropic's official documentation and the Claude Code changelog. There are no made-up flags and no skills fished out of unchecked Reddit threads. You don't have to write messages, leave an email or subscribe to a newsletter. It's a PDF under a **Creative Commons BY-SA 4.0** license: download it, read it, print it, pass it on to colleagues if you find it useful.

Reader reports are part of the work. You'll find the contact details in the [Feedback and errata](#feedback-and-errata) section. The QR code on the cover takes you to the guide's official page.

### Who it's for

- Web developers (PHP, JavaScript, Python) familiar with the terminal and Git
- Professionals who want to bring AI into their daily work with their eyes open
- Technical teams evaluating agentic AI tools for development
- Participants in Mavida workshops on *vibe coding* (development guided by structured prompts instead of by hand) and AI-assisted development

### What you'll find

- **Chapters 1-6, the basics**: what Claude Code does, installation, first project, essential commands, Plan Mode and prompt engineering. Chapter 1 also tells how we got from the prompt to the context, the harness and the loop.
- **Chapters 7-14, the mechanisms**: persistent memory with `CLAUDE.md`, context management, security, skills, MCP, subagents, hooks and plugins.
- **Chapter 15**: practical workflows, surfaces other than the terminal and scheduled tasks.
- **Chapter 16**: Claude Code compared with the other coding harnesses.
- **Chapter 17**: when the CLI is worth it and when it's better to stay in the chat.

### What you won't find

This is not a complete reference: for that there's the official documentation, linked in Appendix B. The goal is to get you working productively in a day or two, knowing where to dig deeper when you need to. You won't find promises about what AI can do either. The real risks are explained one by one: security, prompt injection, hidden token costs.

### How to read it

If you're a beginner, read in order at least up to chapter 7. If you've already installed Claude Code and are looking for specific best practices, start from the table of contents. At the end you'll find four appendices:

- **Appendix A**: glossary of recurring terms;
- **Appendix B**: sources for checking facts and going deeper;
- **Appendix C**: CLI release notes, with the changes that affect the topics of this guide;
- **Appendix D**: timeline of the Claude models, with a card for each one.

### How this guide was written

This guide to Claude Code was written with Claude Code. It was first written in Italian. The English, French and Spanish editions are translations of the original, aligned section by section.

The source is in Markdown, split into smaller files collected in `src/capitoli/`, one per section. When the work is done, the files are put back together into `claude-code-guide-it.md`. A Python pipeline, based on **Pandoc** and **WeasyPrint**, generates everything with the command `python scripts/build_pdf.py`. Out come sixteen PDFs, four per language: the A4 format for office printing, the 17×24 cm format for the book, and the cover, light and dark.

Every chapter was discussed, written and refined in Claude Code sessions. The model reread the whole document to keep the chapters consistent, checked the cross-references and updated `CHANGELOG.md` at every release. For editorial choices that needed discussion, such as a title or the position of a section, I used Plan Mode before touching the file. Versions follow a scheme similar to SemVer: minor for new chapters or sections, patch for corrections.

The human part is all still there: the initial idea, the cuts, the voice, the final review, the decisions about tone. Claude Code took away the mechanical effort of keeping content, structure, cross-references and build aligned. I was left with more time to write well.

### Feedback and errata

Claude Code changes fast, and a few errors may have slipped past the checks. **If you find a typo, an example that doesn't work, an outdated procedure or a topic that deserves more depth, report it.** Reports go into the following versions, with credit in the release notes to whoever sent them.

Write to **[maurizio@mavida.com](mailto:maurizio@mavida.com)** and, if you can, include the chapter and section. Updates, errata and new versions are at **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)**, which you can also reach with the QR code on the cover. Every report is welcome, even the smallest.

---

> ← [Foreword](00-foreword.md) | [Index](README.md) | [1. What is Claude Code](01-what-is-claude-code.md) →
