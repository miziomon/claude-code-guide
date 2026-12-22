# Practical Guide to Claude Code CLI

> **Version 6.2.2 — October 2026** — verified on Claude Code v2.1.311
> License [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Appendix B — Sources](appendix-b-sources.md) | [Index](README.md) | [Appendix D — Model timeline](appendix-d-models.md) →

---

## Appendix C — Release notes

Claude Code evolves at a brisk pace, with near-daily releases in the 2.x series. This sheet does not replace the [official changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), which remains the authoritative and always up-to-date source: its purpose is to pin down the main milestones and to connect the features mentioned in the book to the version in which they appeared. As an editorial choice, the only source for the version numbers cited in this book is the official CHANGELOG: when the documentation indicates a different version, the CHANGELOG prevails, and features that do not appear there with an entry of their own are described without a number. The version numbers of recent releases are therefore reliable; the precise dates of individual minor releases should be checked in the changelog, while for the older milestones I give the dates of the official announcements rather than version numbers, which for that period are not documented in a stable way.

**The founding milestones (2024-2025).** Claude Code was born as an internal Anthropic project in 2024 and arrived as a *limited research preview* on February 24, 2025. Over the course of 2025 the pillars we now take for granted were added: Plan Mode, the MCP protocol, Hooks. *General availability* arrived on May 22, 2025, the plugin marketplace entered public beta on October 9, 2025, and in the following months skills established themselves as the main extension mechanism, along with Auto Memory. The detailed timeline of the models running inside the CLI, from Opus 4.5 to Haiku 5.5, is in [Appendix D](appendix-d-models.md#appendix-d--model-timeline).

**The recent releases of the 2.1 series (2026).** The table collects the versions in which the features mentioned in the book appeared. The dates of the model-related releases coincide with those of the sheets in [Appendix D](appendix-d-models.md#appendix-d--model-timeline), from Opus 4.6 (February 5, 2026) to Haiku 5.5 (October 7, 2026); the rest falls between February and October 2026.

| Version | Main change |
|-----|--------------------|
| v2.1.32 | Opus 4.6 (Appendix D); Agent Teams in research preview (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, section 12.7); Auto Memory: Claude records and recalls memories on its own (chapter 7); "Summarize from here" in the message selector |
| v2.1.45 | Support for Sonnet 4.6 (Appendix D) |
| v2.1.59 | Auto Memory takes the auto-memory name and is managed with `/memory` (chapter 7) |
| v2.1.63 | Hooks of type `http`, which send the event JSON to a URL (chapter 13) |
| v2.1.86 | First mention in the changelog of auto mode, the classifier-based permission mode (section 9.5); the debut version is not documented |
| v2.1.92 | `/vim` removed: Vim mode is enabled from `/config` (section 4.7) |
| v2.1.108 | `/recap` for the session summary; `/undo` becomes an alias of `/rewind` (sections 4.5 and 8.5) |
| v2.1.111 | Opus 4.7 with the `xhigh` effort level; auto mode for Max subscribers, no longer requiring the `--enable-auto-mode` flag; `/ultrareview`; PowerShell tool rolling out on Windows (section 9.5, Appendix D) |
| v2.1.117 | In the native builds for macOS and Linux the `Glob` and `Grep` tools give way to `bfs` and `ugrep` via Bash (section 5.3) |
| v2.1.120 | On Windows Git for Windows is no longer mandatory: without it, the shell is PowerShell (section 2.4) |
| v2.1.139 | `/goal`: a completion condition checked at every turn (section 15.12) |
| v2.1.143 | A Stop hook that keeps blocking ends the turn after 8 consecutive blocks (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`, section 13.8) |
| v2.1.147 | `/code-review`: review of the diff for correctness bugs (section 4.5) |
| v2.1.152 | `/reload-skills`: reloads skills without restarting the session (section 4.6); `MessageDisplay` hook event (section 13.3) |
| v2.1.153 | `/model` saves the choice as the default for subsequent sessions (section 4.5) |
| v2.1.154 | Opus 4.8, dynamic workflows, fast mode on Opus 4.8, background sessions, lean system prompt |
| v2.1.160 | The workflow keyword becomes `ultracode` (it was `workflow`; section 15.11) |
| v2.1.169 | `/cd` (directory change without invalidating the cache) and `--safe-mode` (section 13.7) |
| v2.1.170 | Support for Claude Fable 5, the class above Opus (Appendix D) |
| v2.1.172 | Subagents can launch subagents of their own, up to five levels deep (later revised, see v2.1.217 and v2.1.219) |
| v2.1.178 | Agent Teams with one implicit team per session (`TeamCreate` and `TeamDelete` removed); permission rules on tool parameters, such as `Agent(model:opus)` (sections 12.7 and 12.8) |
| v2.1.181 | The five-level limit also applies to foreground subagents |
| v2.1.186 | Background subagents bring permission prompts to the main session instead of denying them on their own (section 12.7); Claude responds on its own to the output of `!` commands (section 4.8) |
| v2.1.197 | Support for Claude Sonnet 5, which becomes the default model |
| v2.1.198 | Subagents run in the background by default; the `/agents` wizard removed; the Explore subagent inherits the main session's model (capped at Opus) instead of running on Haiku |
| v2.1.200 | The `default` permission mode is renamed *Manual* (`manual` is also accepted) |
| v2.1.202 | Dynamic workflow size entry in `/config`, a guideline on the size of dynamic workflows (section 15.11) |
| v2.1.205 | `/doctor` becomes a full checkup that diagnoses and fixes problems (alias `/checkup`) |
| v2.1.210 | The auto mode classifier defaults to Sonnet 5 in external sessions; on Bedrock, Vertex and Foundry auto mode no longer needs an opt-in (section 9.5, Appendix D) |
| v2.1.212 | `/fork` copies the conversation into a new background session; the old behavior moves to `/subtask` (section 4.5) |
| v2.1.217 | Cap on concurrently running subagents (20 by default, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) and nesting disabled by default (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`) |
| v2.1.218 | Hooks in an agent's frontmatter run only if its folder has accepted workspace trust |
| v2.1.219 | Support for Claude Opus 5, the new default `opus` model; fast mode on Opus 5; nested subagents re-enabled with a default depth of 3 |
| v2.1.222 | `/ultraplan` removed |
| v2.1.223 | `/review` becomes an alias of `/code-review`; the cloud review is `/code-review ultra`, of which `/ultrareview` (introduced in v2.1.111, with `claude ultrareview` from v2.1.120) remains an alias (sections 4.5 and 4.6) |
| v2.1.224 | The cap of 200 subagents per session removed (the concurrency and depth limits remain) |
| v2.1.243 | `promptCacheTtl` and `subagentPromptCacheTtl` settings to choose the cache TTL (section 8.10) |
| v2.1.251 | `/effort` saves a separate level for each model; `CLAUDE_CODE_SUBAGENT_MODEL` becomes a default that the frontmatter `model` and the per-invocation choice can override; `PreModelSwitch` and `PostModelSwitch` hook events |
| v2.1.257 | Support for Claude Fable 5.1, the new model behind the `fable` alias; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` imposes a single model on all subagents; in auto mode, a prompt before the first read outside the working directories (`permissions.blockReadsOutsideWorkingDirectories`) |
| v2.1.259 | Managed setting `managedMcpServers`: the organization distributes HTTP or SSE MCP servers to all users (section 9.8) |
| v2.1.260 | On Fable 5.1 changing `/effort` mid-session no longer invalidates the prompt cache; `/cost` shows the likely cause of cache misses; full-screen `/diff` panel (section 8.10, Appendix D) |
| v2.1.261 | `/skill-doctor`: which loaded skills go unused and how much context they cost (section 10.5) |
| v2.1.265 | MCP servers configured as `http` that only speak the old HTTP+SSE fall back to SSE, as the specification requires (chapter 11) |
| v2.1.271 | Dynamic workflows: the `medium` guideline drops from 15 to 10 agents and on Pro plans the default becomes `small` (section 15.11); `omitClaudeMd` field in the subagent frontmatter |
| v2.1.274 | MCP client v2 and negotiation of the 2026-07-28 specification by default also on Bedrock, Vertex, Foundry and in installations without telemetry (chapter 11) |
| v2.1.275 | `/plugin install <plugin> --marketplace <source>` adds the marketplace before installing (chapter 14) |
| v2.1.277 | Support for `AGENTS.md`, read in place of `CLAUDE.md` when the latter is missing (chapter 16) |
| v2.1.280 | Support for Claude Opus 5.5; Opus becomes the default also on Pro and Team Standard plans |
| v2.1.283 | `/doctor prompt-audit` to review `CLAUDE.md`, skills and agents written for older models; on third-party providers or with telemetry disabled, interactive sessions start in auto mode when no mode is configured |
| v2.1.284 | Support for Claude Sonnet 5.5, the new default `sonnet` model; Ultracode becomes a standalone switch in the `/effort` slider (section 15.11); interactive sessions in the terminal and in VS Code start in auto mode on every plan and provider when no mode is configured (section 9.2) |
| v2.1.285 | `/resume` and `claude --resume` also open a session running in the background instead of refusing it (section 3.6); background Bash commands stop after a time limit (30 minutes by default, 2 hours at most) (section 1.6) |
| v2.1.286 | `--bare` connects only the MCP servers given on the command line and does not start background tasks (section 15.7) |
| v2.1.288 | The background command time limit applies only in unattended sessions (`-p`, Agent SDK, CI, cloud); terminal, desktop app and VS Code have no limit (section 1.6) |
| v2.1.287 | Mods: plugins with code executed inside Claude Code that change its interface and behavior; built-in *You should know* mod (section 14.8) |
| v2.1.292 | Local (stdio) MCP servers negotiate revision 2026-07-28 by default on every install, Bedrock, Vertex and Foundry included; `MCP_PROTOCOL_NEGOTIATION=legacy` restores the old handshake (section 11.3) |
| v2.1.293 | Support for Claude Haiku 5.5, the new model behind the `haiku` alias on the Anthropic API (section 1.5, Appendix D) |
| v2.1.296 | The default limit on MCP tool descriptions sent up front and on server instructions goes from 2,048 to 4,096 characters (section 11.7) |

For the live and complete list, with every single fix and addition, the source to follow remains the official changelog linked above.

---

> ← [Appendix B — Sources](appendix-b-sources.md) | [Index](README.md) | [Appendix D — Model timeline](appendix-d-models.md) →
