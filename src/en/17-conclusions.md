# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) | [Index](README.md) | [Afterword](afterword.md) →

---

## 17. Conclusions: why CLI and not just chat

After tackling installation, commands, Plan Mode, CLAUDE.md, Skills and everything else, a legitimate question remains that is worth making explicit: *why use Claude Code CLI when I can simply paste the code into a browser chat?*

Chat remains a perfectly valid tool, and indeed in some scenarios it is the most effective choice, but three differences make the CLI a qualitatively different tool, not a mere variant of the channel.

### 17.1 Persistent context: stop introducing yourself every time

In traditional chat every new session starts from zero and the model knows nothing about your project: the naming conventions, the stack, the hard rules, the build commands. Every time you have to re-explain everything, or hope that Claude guesses from the code you paste.

With the CLI, **`CLAUDE.md` is a permanent contract**: it is read automatically at every session, it is hierarchical (user global, monorepo, project) and you can regenerate it with `/init` every time the project evolves, while the `--continue` and `--resume` commands let you resume conversations interrupted days before in the same context state; added to these are Auto Memory, which keeps what Claude learns about the project from one session to the next ([section 7.7](07-memory.md#77-auto-memory-what-it-is-and-what-changes)), and cloud sessions, which keep going even with the laptop closed ([section 15.13](15-advanced-workflows.md#1513-beyond-the-terminal-parallel-scheduled-and-remote-sessions)).

This changes the way you think about your development environment: instead of mentally reconfiguring the AI at every opening, you configure once and work, with the same logic as the `.editorconfig`, `.eslintrc` and `.gitignore` files that consolidate the project rules once and for all.

### 17.2 Agentic autonomy: it executes, not just suggests

In chat Claude produces text and you are the human bridge: you copy the code into the editor, save, open the terminal, run the test, read the error, go back to the chat, paste the error, wait for the fix, copy the fix, paste it into the editor, and so on; every step is an interruption of the flow.

In the CLI, Claude **is** the terminal: it reads files, runs commands, sees errors, makes commits, opens PRs, queries databases via MCP, navigates folders, runs tests. The "write → test → fix" cycle thus becomes a continuous conversation that never requires leaving the tool:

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

This autonomy has a flip side, and it is the reason there are entire chapters on security and on Plan Mode, but when it is well managed it multiplies productivity in a non-linear way: you do not do one thing faster, you do things that in chat you simply would not do because the cost of manual orchestration is too high.

### 17.3 Integration into the real workflow

Professional development is not just writing code: it is git, test suites, linting, CI/CD, code review, dependencies, environments. Chat lives **alongside** this workflow; the CLI lives **inside** it.

**Native git.** Claude Code makes commits, opens branches, resolves merge conflicts, writes Conventional Commits commit messages and manages stashes; you are not the one explaining the diff to it, because it reads it directly from `git diff`.

**Test and lint in a loop.** The CLI runs the test suite, reads the linter errors and retries until it passes, with no copy-paste between windows and no "wait while I send you the output".

**Headless CI/CD.** The `-p` flag turns Claude into a pipeline tool, composable with any other command via pipe:

```bash
gh pr diff 142 | claude -p "Do a security review of this diff: \
  list the issues in order of severity" > review-pr-142.md
```

Put a step like this in a GitHub Actions workflow (the variant with `--output-format json`, parsable by the following steps, is in [section 15.7](15-advanced-workflows.md#157-headless-mode-for-cicd)) and you have automatic AI code review on every push; try getting the same thing with a chat in a browser. If the repository is on GitHub, the official `anthropics/claude-code-action@v1` action, configurable with `/install-github-app`, brings the same mechanism directly into issues and pull requests: just mention `@claude` in a comment.

### 17.4 When chat remains the right choice

In fairness it must be said that there are cases in which opening claude.ai is the best move:

- **Conceptual brainstorming** without specific code: "What patterns can I use to implement a feature flag system?"
- **Learning a new framework**: you need pedagogy, not execution
- **Abstract architectural questions**: "Is it worth introducing CQRS in this context?"
- **Review of single snippets** from code you do not have locally: you paste the function into the chat and discuss its details, with no need for an agent to see the whole repository
- **Discussions with Claude on non-coding topics**: writing, document analysis, planning

It should be added that in the autumn of 2026 the boundary no longer runs between terminal and browser: Claude Code also runs in the browser (Claude Code on the web, with sessions in the cloud), in the mobile app, in the Desktop app, and with Remote Control a local session can be followed and steered from your phone ([section 15.13](15-advanced-workflows.md#1513-beyond-the-terminal-parallel-scheduled-and-remote-sessions)). The distinction that matters is between an assistant that converses and an agent that works on your code with your tools, whatever the window you watch it from.

The practical rule: if the answer is **"code to integrate into my project"**, use the CLI. If the answer is **"an idea, a principle, an explanation"**, chat is enough.

### 17.5 In summary

Claude Code CLI is not "Claude-in-chat with a different interface", but an agentic tool that turns a linguistic assistant into an **operational junior colleague**: it can do things, not just recommend them. For those who develop professionally, the difference is the same as between having a consultant who sends emails and having an intern at the next desk: both useful, but in different contexts.

My advice, if you are starting out: install Claude Code, try a small, non-critical project, write a decent `CLAUDE.md`, always use Plan Mode for non-trivial tasks and after a week evaluate: the curve is steep for the first two days, then it flattens out.

---

> ← [16. Harnesses: Claude Code and the other coding agents](16-harnesses.md) | [Index](README.md) | [Afterword](afterword.md) →
