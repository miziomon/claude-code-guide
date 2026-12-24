# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) | [Index](README.md) | [Afterword](afterword.md) →

---

## 17. Conclusions: why CLI and not just chat

A legitimate question remains: *why use Claude Code CLI when I can paste the code into a browser chat?*

Chat works very well, and in some cases it's the better choice. There are three differences that matter.

### 17.1 Persistent context: stop introducing yourself every time

In a new chat, with no other preparation, Claude knows nothing about your project: naming conventions, stack, hard rules, build commands. You have to explain everything again, or hope it guesses from the code you paste.

With the CLI you write these things once in **`CLAUDE.md`**, and Claude Code reads it at every session. When the project changes, `/init` suggests how to update it. With `--continue` and `--resume` you pick up a conversation you left days ago. Auto Memory keeps what Claude learns about the project ([section 7.7](07-memory.md#77-auto-memory-what-it-is-and-what-changes)). Cloud sessions keep going even with your laptop closed ([section 15.13](15-advanced-workflows.md#1513-beyond-the-terminal-parallel-scheduled-and-remote-sessions)).

It's the same logic as `.editorconfig`, `.eslintrc` and `.gitignore`: the rules live in a project file, not in your head.

### 17.2 Agentic autonomy: it executes, not just suggests

In the chat Claude produces text and you act as the bridge. You copy the code into the editor, save, run the test, read the error, paste it into the chat, wait for the fix and start over.

In the CLI Claude works **inside the terminal**: it reads files, runs commands, sees errors, makes commits, opens PRs, queries databases via MCP. The "write, test, fix" cycle fits entirely in one conversation:

```
You:     "The auth/login.test.js test fails. Figure out why and fix it."

Claude:  [reads the test]
         [reads the code under test]
         [runs npm test -- auth/login.test.js]
         [analyzes the output]
         [identifies the bug]
         [modifies the code]
         [re-runs the test]
         [all green]
         "Fixed. The problem was in token expiry handling.
          I modified validateToken() at lines 34-38."
```

This autonomy has its risks: that's why the book devotes whole chapters to security and to Plan Mode. If you manage it well, though, you also take on jobs you wouldn't even start in a chat, because coordinating them by hand costs too much.

### 17.3 Integration into the real workflow

Professional development also includes git, tests, linting, CI/CD, code review, dependencies and environments. The chat stays outside all this; the CLI works inside it.

**Native git.** Claude Code makes commits, creates branches, resolves merge conflicts, writes Conventional Commits messages and manages stashes. You don't have to explain the diff to it: it reads it from `git diff`.

**Test and lint in a loop.** It runs the test suite, reads the linter errors and tries again until it passes. You don't copy anything from one window to another.

**Headless CI/CD.** With the `-p` flag Claude becomes a pipeline command, which you can combine with others through pipes:

```bash
gh pr diff 142 | claude -p "Do a security review of this diff: \
  list the issues in order of severity" > review-pr-142.md
```

Put a step like this in a GitHub Actions workflow and you have an automatic code review on every push. The variant with `--output-format json`, which later steps can read, is in [section 15.7](15-advanced-workflows.md#157-headless-mode-for-cicd).

If the repository is on GitHub there's also the official action `anthropics/claude-code-action@v1`, which you configure with `/install-github-app`. It brings Claude into issues and pull requests: just mention `@claude` in a comment.

### 17.4 When chat remains the right choice

In these cases it's better to open claude.ai:

- **Conceptual brainstorming** without specific code: "What patterns can I use to implement a feature flag system?"
- **Learning a new framework**: you need an explanation, not execution
- **Abstract architectural questions**: "Is it worth introducing CQRS in this context?"
- **Review of single snippets** from code you don't have locally: you paste the function and discuss it
- **Topics other than code**: writing, document analysis, planning

As of December 2026 the boundary no longer runs between terminal and browser. Claude Code also runs in the browser (Claude Code on the web, with cloud sessions), in the mobile app and in the Desktop app. With Remote Control you follow and steer a local session from your phone ([section 15.13](15-advanced-workflows.md#1513-beyond-the-terminal-parallel-scheduled-and-remote-sessions)). The real distinction is between an assistant that converses and an agent that works on your code with your tools.

The rule of thumb: if the answer you're looking for is code to integrate into the project, use the CLI. If it's an idea, a principle or an explanation, the chat is enough.

### 17.5 Where to start

If you're just starting out, install Claude Code and try it on a small, non-critical project. Write a decent `CLAUDE.md` and use Plan Mode for non-trivial tasks. The first two days are the hardest, then it gets easier. After a week, decide whether it's for you.

---

> ← [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) | [Index](README.md) | [Afterword](afterword.md) →
