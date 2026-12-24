# Practical Guide to Claude Code CLI

> **Version 6.3.0 — December 2026** — verified on Claude Code v2.1.355
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Appendix B — Sources](appendix-b-sources.md) | [Index](README.md) | [Appendix D — Model timeline](appendix-d-models.md) →

---

## Appendix C — Release notes

A new version of Claude Code in the 2.x series comes out almost every day. This appendix links the features mentioned in the book to the version in which they appeared. For everything else there's the [official changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

The version numbers in this book come only from there. If the documentation gives a different one, the changelog prevails. If a feature doesn't appear in it, there is no number in the text. The changelog doesn't give release dates: those of the older milestones come from the official announcements.

**The founding milestones (2024-2025).** Claude Code began as an internal Anthropic project in 2024.

- **February 24, 2025**: it came out as a *limited research preview*. Over the course of the year Plan Mode, MCP support and hooks arrived.
- **May 22, 2025**: *general availability*.
- **October 9, 2025**: the plugin marketplace entered public beta. In the following months skills took hold.

**The releases of the 2.1 series (2026).** The versions in the table run from February to December 2026. The timeline of the models, from Opus 4.5 to Sonnet 5.6, is in [Appendix D](appendix-d-models.md#appendix-d--model-timeline). The book has been checked against v2.1.355, which contains only fixes.


| Version | Main change |
|---|-----------------|
| v2.1.32 | Opus 4.6 (Appendix D); Agent Teams, in research preview (section 12.7); Auto Memory (chapter 7) |
| v2.1.45 | Sonnet 4.6 (Appendix D) |
| v2.1.59 | Auto Memory is managed with `/memory` (section 7.8) |
| v2.1.63 | Hooks of type `http` (section 13.2) |
| v2.1.105 | A `PreCompact` hook can block compaction (section 13.3) |
| v2.1.111 | Opus 4.7 with the `xhigh` effort level; auto mode for Max subscribers |
| v2.1.117 | In the native builds for macOS and Linux the `Glob` and `Grep` tools give way to `bfs` and `ugrep` via Bash (section 1.6) |
| v2.1.118 | Hooks of type `mcp_tool` (section 13.2) |
| v2.1.120 | On Windows, Git for Windows is no longer mandatory: without it, the shell is PowerShell (section 2.4) |
| v2.1.139 | `/goal`: completion condition checked at every turn (section 15.12) |
| v2.1.147 | `/code-review`: review of the diff for correctness bugs (section 4.5) |
| v2.1.154 | Opus 4.8; dynamic workflows (section 15.11); `defaultEnabled` field in plugins (section 14.3) |
| v2.1.170 | Claude Fable 5, the class above Opus (Appendix D) |
| v2.1.178 | Agent Teams with one implicit team per session; permission rules on tool parameters, such as `Agent(model:opus)` (sections 12.7 and 12.8) |
| v2.1.197 | Claude Sonnet 5, the default model at the time (Appendix D) |
| v2.1.198 | Subagents run in the background by default; Explore inherits the session's model, capped at Opus (sections 12.3 and 12.7) |
| v2.1.200 | The `default` mode is renamed *Manual*; `manual` is also accepted (section 9.1) |
| v2.1.212 | `/fork` copies the conversation into a background session; the old behavior moves to `/subtask` (section 15.10) |
| v2.1.214 | `modified` field in the frontmatter of memories (section 7.10) |
| v2.1.219 | Claude Opus 5 (Appendix D); subagents nested up to three levels by default (section 12.7) |
| v2.1.234 | `CLAUDE_CODE_PROJECT_DIR_NAME` to choose the project folder (section 7.9) |
| v2.1.243 | `promptCacheTtl` and `subagentPromptCacheTtl` settings for the cache lifetime (section 8.10) |
| v2.1.248 | `experimental.cacheTtl` in the subagent frontmatter (section 12.4) |
| v2.1.251 | `/effort` saves one level for each model (section 4.5); `CLAUDE_CODE_SUBAGENT_MODEL` becomes a default (section 12.8); `PreModelSwitch` and `PostModelSwitch` hook events (section 13.3) |
| v2.1.257 | Claude Fable 5.1 (Appendix D); `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` imposes a single model on subagents (section 12.8); `permissions.blockReadsOutsideWorkingDirectories` (section 9.4) |
| v2.1.259 | Managed setting `managedMcpServers`: the organization distributes remote MCP servers (section 11.6) |
| v2.1.261 | `/skill-doctor`: how much context skills cost and which ones go unused (section 10.5) |
| v2.1.265 | `http` MCP servers that speak only the old HTTP+SSE switch to SSE on their own (section 11.2) |
| v2.1.271 | `omitClaudeMd` field in the subagent frontmatter (section 12.4); the `medium` guideline for workflows drops to 10 agents and on Pro the default is `small` (section 15.11) |
| v2.1.275 | Skills enabled on claude.ai also reach the terminal (section 10.2); `/plugin install <plugin> --marketplace <source>` (section 14.4) |
| v2.1.277 | Support for `AGENTS.md`, read when there is no `CLAUDE.md` (section 16.7) |
| v2.1.280 | Claude Opus 5.5 (Appendix D) |
| v2.1.283 | `/doctor prompt-audit` reviews instructions written for older models (section 7.2) |
| v2.1.284 | Claude Sonnet 5.5 (Appendix D); interactive sessions start in auto mode, unless you have set something else (section 9.5); Ultracode becomes a separate switch (section 15.11) |
| v2.1.285 | `/resume` also opens a session running in the background (section 3.6) |
| v2.1.286 | `--bare` connects only the MCP servers given on the command line (section 15.7); the `verify` skill starts before commits (section 10.2) |
| v2.1.287 | Mods: plugins with code that runs inside Claude Code (section 14.8) |
| v2.1.288 | The time limit on background commands applies only in unattended sessions (section 1.6); `claude project purge` becomes `claude purge` |
| v2.1.293 | Claude Haiku 5.5 (section 1.5, Appendix D) |
| v2.1.295 | `"onFailure": "block"` in `command` and `http` hooks: if the hook breaks, the action is blocked (section 13.2) |
| v2.1.296 | `autoCompactWindow` field in the subagent frontmatter (section 12.4); MCP server instructions up to 4,096 characters (section 11.7) |
| v2.1.299 | Idle compaction: large, idle conversations are compacted before the cache expires (section 8.5) |
| v2.1.304 | Tool search is on even behind a gateway (section 11.7); after a compaction Claude receives the list of skills again (section 8.5) |
| v2.1.311 | `ultrathink` raises the turn to `xhigh` effort in the terminal (section 6.4.1) |
| v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories` (section 9.4); hooks on `Bash` also see Monitor's commands (section 13.4) |
| v2.1.316 | `CLAUDE_CODE_DISABLE_ULTRATHINK`, and `ultrathink` in VS Code too (sections 4.5 and 6.4.1); `CLAUDE_CODE_SUBAGENT_EFFORT` (section 12.8) |
| v2.1.317 | A subagent on a different model uses the effort saved for that model (section 12.8) |
| v2.1.319 | MCP tasks in the background (section 11.2); `permissions.denyInsteadOfPrompting` (section 9.5); finished subagents can be reopened from `/tasks` (section 12.4); with the sandbox, nested skills don't load on their own (section 10.4) |
| v2.1.321 | Claude Fable 5.2 (Appendix D); in auto mode and with bypass, mods written by Claude are activated without asking (section 14.8) |
| v2.1.323 | Code Mode, experimental (section 16.2); `engines["claude-code"]` in plugins (section 14.6); `/security-review` asks for confirmation when Claude launches it (section 4.5) |
| v2.1.325 | Sandboxed commands follow the normal permissions: auto-allow has to be turned on (section 9.8); `/loop` asks for confirmation for skills with `allowed-tools` or hooks (sections 10.6 and 15.13) |
| v2.1.326 | With `opusplan`, compaction in Plan Mode uses Opus (section 5.5) |
| v2.1.327 | `claude mcp add-json <name> -` reads the JSON from stdin (section 11.3); `/tui classic` (section 4.6) |
| v2.1.328 | Auto mode with Opus 4.6 and Sonnet 4.6 on Bedrock, Google Cloud and Foundry (section 9.5); `onFailure` in `mcp_tool` hooks too (section 13.2) |
| v2.1.330 | `/loop` tasks last up to 30 days instead of 7 (section 15.13) |
| v2.1.331 | `optionalDependencies` in plugins (section 14.6) |
| v2.1.332 | `PreSkillShellCommand` hook event (section 13.3); skills from MCP servers, in beta (section 11.2); routines are now called cloud scheduled tasks (section 15.13) |
| v2.1.333 | `/code-review` follows the repository's `REVIEW.md` (section 4.5); a Mod can draw over the permission prompt (section 14.8) |
| v2.1.334 | Default auto-compact window of about 400,000 tokens, in gradual rollout (section 8.5); `REVIEW.md` in subfolders too (section 4.5) |
| v2.1.335 | `Interrupt` hook event (section 13.3); `claude mcp add --web` (section 11.3) |
| v2.1.336 | `used_percentage` in the status line refers to the auto-compact window (section 8.3) |
| v2.1.337 | `claude -p` exits with code 1 if auto mode could not check an action (sections 9.5 and 15.7); `/plugin install` accepts a Git URL (section 14.4) |
| v2.1.339 | `/plugin install <name>@<marketplace>` installs right away at user scope; open sessions load new plugins on their own (sections 14.4 and 14.8) |
| v2.1.340 | In `acceptEdits`, `mv` always asks for confirmation (section 9.1) |
| v2.1.341 | The sandbox hides the most common credentials (sections 9.4 and 9.8); `--allow-account-switch` to resume another account's session with `-p` (section 15.7) |
| v2.1.345 | In auto mode, hooks from skills, commands and subagents cannot approve (sections 9.5 and 13.5) and the sandbox's auto-allow has no effect (section 9.8); `p` in `/workflows` resumes a stopped workflow (section 15.11); Claude Tag leaves beta on Team and Enterprise (section 16.2); `/release-notes` becomes `/changelog` (section 4.6) |
| v2.1.346 | Auto mode checks Claude's edits to hook scripts (section 13.7) |
| v2.1.347 | With `CLAUDE_CONFIG_DIR` the instructions in `~/.claude` are no longer loaded (sections 2.8 and 7.5); `rm` of the home directory or the disk is refused (section 9.5); `allow` rules don't cover commands launched by `xargs` (section 9.3); single-digit `$N` in skills (section 10.1) |
| v2.1.348 | `MEMORY.md` is no longer presented to Claude as instructions to follow to the letter (section 7.13); attachments in the `UserPromptSubmit` input (section 13.5) |
| v2.1.349 | Default limit on parallel subagents from 20 to 64, or 32 on low-memory machines (section 12.7); events from MCP servers, in beta (section 11.2); each collaborator installs project plugins (section 14.4) |
| v2.1.352 | `deny` and `ask` rules on a parameter of MCP tools (section 11.6); warning if `CLAUDE_CONFIG_DIR` starts with `~` (section 2.8) |
| v2.1.353 | Skills from MCP servers available to everyone (section 10.4); the user's `disableAllHooks` and `disableSkillShellExecution` win over the project's `settings.json` (sections 10.6 and 13.7); in some cases `mcp_tool` hooks block the action if the server goes down (section 13.2); in a repository with no commits, background sessions edit the folder directly (section 15.13) |
| v2.1.354 | Opus 5.6 and Sonnet 5.6 (Appendix D); `Shift+↑` and `Shift+↓` for the effort (section 4.7); `/goal` conditions up to 8,000 characters (section 15.12); warning if `MEMORY.md` exceeds the limit (section 7.10); `prompt-audit` also checks memories (section 7.2) |

---

> ← [Appendix B — Sources](appendix-b-sources.md) | [Index](README.md) | [Appendix D — Model timeline](appendix-d-models.md) →
