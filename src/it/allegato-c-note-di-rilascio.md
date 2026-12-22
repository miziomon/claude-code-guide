# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Allegato B — Fonti](allegato-b-fonti.md) | [Indice](README.md) | [Allegato D — Cronologia dei modelli](allegato-d-modelli.md) →

---

## Allegato C — Note di rilascio

Claude Code esce quasi ogni giorno in una nuova versione della serie 2.x. Questa scheda collega le funzioni citate nel libro alla versione in cui sono comparse. Per il resto c'è il [changelog ufficiale](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

I numeri di versione di questo libro vengono solo da lì. Se la documentazione ne indica uno diverso, vale il changelog. Se una funzione non vi compare, nel testo non c'è un numero. Il changelog non riporta le date dei rilasci: quelle delle tappe più vecchie vengono dagli annunci ufficiali.

**Le tappe fondative (2024-2025).** Claude Code nasce come progetto interno di Anthropic nel 2024.

- **24 febbraio 2025**: esce come *limited research preview*. Nel corso dell'anno arrivano Plan Mode, il supporto a MCP e gli hook.
- **22 maggio 2025**: *general availability*.
- **9 ottobre 2025**: il plugin marketplace entra in public beta. Nei mesi successivi si affermano le skill.

**I rilasci della serie 2.1 (2026).** Le versioni in tabella vanno da febbraio a dicembre 2026. La cronologia dei modelli, da Opus 4.5 a Sonnet 5.6, è nell'[Allegato D](allegato-d-modelli.md#allegato-d--cronologia-dei-modelli). Il libro è verificato sulla v2.1.355, che contiene solo correzioni.


| Versione | Novità principale |
|---|-----------------|
| v2.1.32 | Opus 4.6 (Allegato D); Agent Teams, in research preview (sezione 12.7); Auto Memory (capitolo 7) |
| v2.1.45 | Sonnet 4.6 (Allegato D) |
| v2.1.59 | Auto Memory si gestisce con `/memory` (sezione 7.8) |
| v2.1.63 | Hook di tipo `http` (sezione 13.2) |
| v2.1.105 | Un hook `PreCompact` può bloccare la compattazione (sezione 13.3) |
| v2.1.111 | Opus 4.7 con il livello di effort `xhigh`; auto mode per gli abbonati Max (Allegato D) |
| v2.1.117 | Nei build nativi per macOS e Linux i tool `Glob` e `Grep` lasciano il posto a `bfs` e `ugrep` via Bash (sezione 5.3) |
| v2.1.118 | Hook di tipo `mcp_tool` (sezione 13.2) |
| v2.1.120 | Su Windows Git for Windows non è più obbligatorio: in sua assenza la shell è PowerShell (sezione 2.4) |
| v2.1.139 | `/goal`: condizione di completamento verificata a ogni turno (sezione 15.12) |
| v2.1.147 | `/code-review`: revisione del diff per i bug di correttezza (sezione 4.5) |
| v2.1.154 | Opus 4.8; workflow dinamici (sezione 15.11); campo `defaultEnabled` nei plugin (sezione 14.3) |
| v2.1.170 | Claude Fable 5, la classe sopra Opus (Allegato D) |
| v2.1.178 | Agent Teams con un team implicito per sessione; regole di permesso sui parametri dei tool, come `Agent(model:opus)` (sezioni 12.7 e 12.8) |
| v2.1.197 | Claude Sonnet 5, allora modello di default (Allegato D) |
| v2.1.198 | I subagent girano in background di default; Explore eredita il modello della sessione, con tetto a Opus (sezioni 12.3 e 12.7) |
| v2.1.200 | La modalità `default` prende il nome *Manual*; accettato anche `manual` (sezione 9.1) |
| v2.1.212 | `/fork` copia la conversazione in una sessione in background; il vecchio comportamento passa a `/subtask` (sezione 15.10) |
| v2.1.214 | Campo `modified` nel frontmatter delle memorie (sezione 7.10) |
| v2.1.219 | Claude Opus 5 (Allegato D); subagent annidati fino a tre livelli di default (sezione 12.7) |
| v2.1.234 | `CLAUDE_CODE_PROJECT_DIR_NAME` per scegliere la cartella di progetto (sezione 7.9) |
| v2.1.243 | Impostazioni `promptCacheTtl` e `subagentPromptCacheTtl` per la durata della cache (sezione 8.10) |
| v2.1.248 | `experimental.cacheTtl` nel frontmatter dei subagent (sezione 12.4) |
| v2.1.251 | `/effort` salva un livello per ogni modello (sezione 4.5); `CLAUDE_CODE_SUBAGENT_MODEL` diventa un default (sezione 12.8); eventi hook `PreModelSwitch` e `PostModelSwitch` (sezione 13.3) |
| v2.1.257 | Claude Fable 5.1 (Allegato D); `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` impone un solo modello ai subagent (sezione 12.8); `permissions.blockReadsOutsideWorkingDirectories` (sezione 9.4) |
| v2.1.259 | Managed setting `managedMcpServers`: l'organizzazione distribuisce server MCP remoti (sezione 11.6) |
| v2.1.261 | `/skill-doctor`: quanto contesto costano le skill e quali restano inutilizzate (sezione 10.5) |
| v2.1.265 | I server MCP `http` che parlano solo il vecchio HTTP+SSE passano da soli a SSE (sezione 11.2) |
| v2.1.271 | Campo `omitClaudeMd` nel frontmatter dei subagent (sezione 12.4); la guideline `medium` dei workflow scende a 10 agenti e su Pro il default è `small` (sezione 15.11) |
| v2.1.275 | Le skill abilitate su claude.ai arrivano anche nel terminale (sezione 10.2); `/plugin install <plugin> --marketplace <sorgente>` (sezione 14.4) |
| v2.1.277 | Supporto ad `AGENTS.md`, letto quando manca un `CLAUDE.md` (sezione 16.7) |
| v2.1.280 | Claude Opus 5.5 (Allegato D) |
| v2.1.283 | `/doctor prompt-audit` rivede le istruzioni scritte per modelli più vecchi (sezione 7.2) |
| v2.1.284 | Claude Sonnet 5.5 (Allegato D); le sessioni interattive partono in auto mode, se non hai impostato altro (sezione 9.5); Ultracode diventa un interruttore a parte (sezione 15.11) |
| v2.1.285 | `/resume` apre anche una sessione che gira in background (sezione 3.6) |
| v2.1.286 | `--bare` collega solo i server MCP indicati sulla riga di comando (sezione 15.7); la skill `verify` parte prima dei commit (sezione 10.2) |
| v2.1.287 | I mod: plugin con codice eseguito dentro Claude Code (sezione 14.8) |
| v2.1.288 | Il limite di tempo dei comandi in background vale solo nelle sessioni non presidiate (sezione 1.6); `claude project purge` diventa `claude purge` |
| v2.1.293 | Claude Haiku 5.5 (sezione 1.5, Allegato D) |
| v2.1.295 | `"onFailure": "block"` negli hook `command` e `http`: se l'hook si guasta, l'azione è bloccata (sezione 13.2) |
| v2.1.296 | Campo `autoCompactWindow` nel frontmatter dei subagent (sezione 12.4); istruzioni dei server MCP fino a 4.096 caratteri (sezione 11.7) |
| v2.1.299 | Idle compaction: le conversazioni grandi e ferme vengono compattate prima che scada la cache (sezione 8.5) |
| v2.1.304 | Tool search attivo anche dietro un gateway (sezione 11.7); dopo una compattazione Claude riceve di nuovo l'elenco delle skill (sezione 8.5) |
| v2.1.311 | `ultrathink` porta il turno a effort `xhigh` nel terminale (sezione 6.4.1) |
| v2.1.314 | `permissions.blockWritesOutsideWorkingDirectories` (sezione 9.4); gli hook su `Bash` vedono anche i comandi di Monitor (sezione 13.4) |
| v2.1.316 | `CLAUDE_CODE_DISABLE_ULTRATHINK` e `ultrathink` anche in VS Code (sezioni 4.5 e 6.4.1); `CLAUDE_CODE_SUBAGENT_EFFORT` (sezione 12.8) |
| v2.1.317 | Un subagent su un modello diverso usa l'effort salvato per quel modello (sezione 12.8) |
| v2.1.319 | Task MCP in background (sezione 11.2); `permissions.denyInsteadOfPrompting` (sezione 9.5); subagent finiti riapribili da `/tasks` (sezione 12.4); con la sandbox le skill annidate non si caricano da sole (sezione 10.4) |
| v2.1.321 | Claude Fable 5.2 (Allegato D); in auto mode e con il bypass i mod scritti da Claude si attivano senza chiedere (sezione 14.8) |
| v2.1.323 | Code Mode, sperimentale (sezione 16.2); `engines["claude-code"]` nei plugin (sezione 14.6); `/security-review` chiede conferma quando lo lancia Claude (sezione 4.5) |
| v2.1.325 | I comandi in sandbox seguono i permessi normali: l'auto-allow va attivato (sezione 9.8); `/loop` chiede conferma per le skill con `allowed-tools` o hook (sezioni 10.6 e 15.13) |
| v2.1.326 | Con `opusplan` la compattazione in Plan Mode usa Opus (sezione 5.5) |
| v2.1.327 | `claude mcp add-json <name> -` legge il JSON da stdin (sezione 11.3); `/tui classic` (sezione 4.6) |
| v2.1.328 | Auto mode con Opus 4.6 e Sonnet 4.6 su Bedrock, Google Cloud e Foundry (sezione 9.5); `onFailure` anche negli hook `mcp_tool` (sezione 13.2) |
| v2.1.330 | I task di `/loop` durano fino a 30 giorni invece di 7 (sezione 15.13) |
| v2.1.331 | `optionalDependencies` nei plugin (sezione 14.6) |
| v2.1.332 | Evento hook `PreSkillShellCommand` (sezione 13.3); skill dai server MCP, in beta (sezione 11.2); le routine si chiamano cloud scheduled task (sezione 15.13) |
| v2.1.333 | `/code-review` segue il `REVIEW.md` del repository (sezione 4.5); un mod può disegnare sopra la richiesta di permesso (sezione 14.8) |
| v2.1.334 | Finestra di auto-compact predefinita a circa 400.000 token, in rilascio graduale (sezione 8.5); `REVIEW.md` anche nelle sottocartelle (sezione 4.5) |
| v2.1.335 | Evento hook `Interrupt` (sezione 13.3); `claude mcp add --web` (sezione 11.3) |
| v2.1.336 | `used_percentage` della status line si riferisce alla finestra di auto-compact (sezione 8.3) |
| v2.1.337 | `claude -p` esce con codice 1 se l'auto mode non ha potuto controllare un'azione (sezioni 9.5 e 15.7); `/plugin install` accetta un indirizzo Git (sezione 14.4) |
| v2.1.339 | `/plugin install <nome>@<marketplace>` installa subito a scope user; le sessioni aperte caricano da sole i plugin nuovi (sezioni 14.4 e 14.8) |
| v2.1.340 | In `acceptEdits` `mv` chiede sempre conferma (sezione 9.1) |
| v2.1.341 | La sandbox nasconde le credenziali più comuni (sezioni 9.4 e 9.8); `--allow-account-switch` per riprendere con `-p` la sessione di un altro account (sezione 15.7) |
| v2.1.345 | In auto mode gli hook di skill, comandi e subagent non possono approvare (sezioni 9.5 e 13.5) e l'auto-allow della sandbox non ha effetto (sezione 9.8); `p` in `/workflows` riprende un workflow fermo (sezione 15.11); Claude Tag esce dalla beta su Team ed Enterprise (sezione 16.2); `/release-notes` diventa `/changelog` (sezione 4.6) |
| v2.1.346 | L'auto mode controlla le modifiche di Claude agli script degli hook (sezione 13.7) |
| v2.1.347 | Con `CLAUDE_CONFIG_DIR` le istruzioni in `~/.claude` non si caricano più (sezioni 2.8 e 7.5); `rm` della home o del disco rifiutato (sezione 9.5); le regole `allow` non coprono i comandi lanciati da `xargs` (sezione 9.3); `$N` a una cifra nelle skill (sezione 10.1) |
| v2.1.348 | `MEMORY.md` non è più presentato a Claude come istruzioni da seguire alla lettera (sezione 7.13); allegati nell'input di `UserPromptSubmit` (sezione 13.5) |
| v2.1.349 | Limite predefinito di subagent in parallelo da 20 a 64, o 32 con poca memoria (sezione 12.7); eventi dai server MCP, in beta (sezione 11.2); ogni collaboratore installa i plugin di progetto (sezione 14.4) |
| v2.1.352 | Regole `deny` e `ask` su un parametro dei tool MCP (sezione 11.6); avviso se `CLAUDE_CONFIG_DIR` comincia con `~` (sezione 2.8) |
| v2.1.353 | Skill dei server MCP disponibili per tutti (sezione 10.4); `disableAllHooks` e `disableSkillShellExecution` dell'utente vincono sul `settings.json` del progetto (sezioni 10.6 e 13.7); gli hook `mcp_tool` in alcuni casi bloccano l'azione se cade il server (sezione 13.2); in un repository senza commit le sessioni in background modificano direttamente la cartella (sezione 15.13) |
| v2.1.354 | Opus 5.6 e Sonnet 5.6 (Allegato D); `Shift+↑` e `Shift+↓` per l'effort (sezione 4.7); condizioni di `/goal` fino a 8.000 caratteri (sezione 15.12); avviso se `MEMORY.md` supera il limite (sezione 7.10); `prompt-audit` controlla anche le memorie (sezione 7.2) |

---

> ← [Allegato B — Fonti](allegato-b-fonti.md) | [Indice](README.md) | [Allegato D — Cronologia dei modelli](allegato-d-modelli.md) →
