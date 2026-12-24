# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [15. Workflow avanzati e tips](15-workflow-avanzati.md) | [Indice](README.md) | [17. Conclusioni: perché la CLI e non solo la chat](17-conclusioni.md) →

---

## 16. Gli harness: Claude Code e gli altri agenti di coding

Nella [sezione 1.6](01-cosè-claude-code.md#16-modello-e-harness-cosa-trasforma-un-modello-in-un-agente) abbiamo separato il **modello**, che ragiona e produce testo, dall'**harness**. L'harness è il programma che dà al modello accesso a file, shell e web, e gestisce ciclo agentico, contesto e permessi. Qui mettiamo Claude Code accanto ad altri harness di coding e li misuriamo con lo stesso metro.

Perché un confronto in un libro su Claude Code? Per tre ragioni pratiche:

- **Lo stesso modello rende in modo diverso in harness diversi.** Cambiano gli strumenti, la compattazione, le conferme e le istruzioni di sistema. Conviene saperlo quando giudichi «l'AI».
- **Claude Code non è l'unica scelta sensata.** Con altri modelli, requisiti di open source o vincoli sui fornitori può convenire altro.
- **Molti concetti di questo libro valgono anche altrove.** Istruzioni persistenti, skill, MCP, hook e subagent esistono ormai anche negli altri harness, con nomi e dettagli diversi.

Questo è il capitolo che invecchia più in fretta: prodotti, modelli, prezzi e funzioni cambiano nel giro di settimane. Prima di un acquisto ricontrolla le fonti ufficiali, elencate nell'[Allegato B](allegato-b-fonti.md#allegato-b--fonti).

>
> **Fatti verificati il 22 dicembre 2026.** Abbiamo riletto la documentazione di Claude Code, Codex e OpenCode, i loro prezzi e le pagine ufficiali degli strumenti della sezione 16.6. Dove il testo riporta un'altra data, vale quella.
>

### 16.1 Criteri di confronto: lo schema comune

Ogni harness è descritto con lo stesso schema in dieci voci.

1. **Modelli supportati**: solo quelli del produttore o anche di terzi, compresi i modelli locali.
2. **Architettura**: codice aperto o chiuso, licenza, linguaggio, installazione.
3. **Ciclo agentico, permessi e sandbox**: che cosa può fare senza chiedere, e se il sistema operativo lo isola.
4. **Tool nativi**: gli strumenti che il modello trova già pronti.
5. **Estensibilità**: istruzioni persistenti (`CLAUDE.md`, `AGENTS.md`), skill, plugin, hook, MCP, subagent o equivalenti.
6. **UX**: terminale, estensioni per IDE, app desktop, web.
7. **Contesto e costi**: compattazione, modalità di accesso (abbonamento, API key, crediti).
8. **Punti di forza**.
9. **Limiti**.
10. **Per chi è adatto**.

Due precisazioni. La prima: lo schema confronta gli harness, non i modelli. Una parte consistente del risultato dipende dal modello e dal livello di ragionamento.

La seconda: la sicurezza ha due livelli. Le regole di permesso decidono quando l'harness chiede conferma. La sandbox è un recinto imposto dal sistema operativo. Vale anche quando un comando fa qualcosa che le regole non avevano previsto, per esempio uno script Python che apre file per conto suo. La differenza conta quando lasci l'agente lavorare da solo.

### 16.2 Claude Code (Anthropic)

Di Claude Code questo libro parla da quindici capitoli. Qui fissiamo i punti di confronto e rimandiamo ai capitoli per il resto.

**Modelli supportati.** Solo modelli Claude. Puoi accedere in tre modi:

- con un abbonamento Pro, Max, Ultra, Team o Enterprise;
- con un account Console e una API key;
- da un provider cloud: Amazon Bedrock, Claude Platform on AWS, Agent Platform di Google Cloud (già Vertex AI) o Microsoft Foundry.

Il piano gratuito di claude.ai non include Claude Code. Anthropic non supporta l'instradamento verso modelli non Claude attraverso un gateway. La scelta del modello e dell'effort è nella [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude) e, per `opusplan`, nel [capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere).

**Architettura.** Software proprietario a sorgente chiuso. Il repository pubblico `anthropics/claude-code` contiene README, changelog, esempi e plugin, non il codice del prodotto. La licenza dice: «© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service». Si installa come binario nativo, con l'installer ufficiale, Homebrew, WinGet, apt, dnf, apk o npm. I dettagli sono nel [capitolo 2](02-installazione.md#2-installazione-e-setup).

**Ciclo agentico, permessi e sandbox.** Le modalità di permesso sono sei: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` e `bypassPermissions`. A queste si aggiungono le regole `allow`, `ask` e `deny` per tool e pattern. Le regole `deny` valgono sempre, anche in `bypassPermissions`. Dalla v2.1.284 le sessioni interattive nel terminale e in VS Code partono in auto mode, se non hai impostato altro. Un classifier valuta le azioni al posto tuo.

La sandbox del sistema operativo riguarda i comandi di shell e i loro processi figli. È spenta finché non la attivi con `/sandbox`. Usa Seatbelt su macOS e bubblewrap su Linux e WSL2, e fa passare la rete da un proxy senza domini preautorizzati. Windows nativo e WSL1 non sono supportati. La documentazione avverte che non è un confine di sicurezza: chi riesce a scegliere i comandi, per esempio con un repository malevolo, può aggirarla. I dettagli sono nel [capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail).

**Tool nativi.** I tool coprono lettura e modifica dei file, ricerca, shell, web, subagent, task list, plan mode, worktree, pianificazione, skill, MCP e domande all'utente. Su macOS, Linux e WSL la ricerca passa da `find` e `grep` via shell, in versioni integrate di `bfs` e `ugrep`. I tool Glob e Grep lì non sono attivi di default, ma tornano se neghi il tool Bash nei permessi.

Dalla v2.1.323 c'è anche Code Mode, sperimentale e spenta di default. Claude scrive del codice JavaScript che chiama più tool in un passo solo, invece di chiederli uno alla volta. Limiti e attivazione sono nella [documentazione](https://code.claude.com/docs/en/code-mode).

**Estensibilità.** È l'area in cui Claude Code è più articolato:

- `CLAUDE.md` gerarchici e Auto Memory ([capitolo 7](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory));
- skill ([capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione));
- MCP ([capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni));
- subagent ([capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato));
- hook ([capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code));
- plugin con marketplace ([capitolo 14](14-plugin.md#14-plugin-pacchetti-distribuibili));
- dalla v2.1.287 i mod, plugin in JavaScript o TypeScript che girano dentro Claude Code, ne ridisegnano l'interfaccia e intercettano tool e prompt ([sezione 14.8](14-plugin.md#148-mod-plugin-che-cambiano-claude-code-dallinterno)).

La mappa d'insieme è nella [sezione 14.1](14-plugin.md#141-meccanismi-di-estensione-di-claude-code-una-mappa). Claude Code legge anche `AGENTS.md`, a certe condizioni: le trovi nella sezione 16.7.

**UX.** La CLI è la superficie completa. Attorno ci sono l'estensione per VS Code, il plugin JetBrains (in beta), l'app desktop (macOS e Windows, Linux in beta), il web e l'app mobile Claude. Si integra con GitHub Actions e GitLab CI/CD. In Slack c'è Claude Tag, disponibile per i piani Team ed Enterprise. Tutte le superfici usano lo stesso motore. Per costruire agenti tuoi c'è l'Agent SDK, in Python e TypeScript, con lo stesso ciclo e gli stessi tool.

**Contesto e costi.** La compattazione è manuale o automatica, `/context` mostra dove vanno i token e i modelli che la supportano hanno una finestra da 1M. Ne parla il [capitolo 8](08-contesto.md#8-gestione-del-contesto). Al 22 dicembre 2026 i piani individuali sono tre:

- Pro: 20 dollari al mese;
- Max: 100 dollari al mese, con 5x l'uso di Pro ogni cinque ore e ogni settimana;
- Ultra: 200 dollari al mese, con 10x l'uso di Pro a settimana e senza la finestra di cinque ore per gli account verificati.

L'uso via API è a consumo. La tabella completa è nella [sezione 2.1](02-installazione.md#21-piani-compatibili).

**Punti di forza.** Il sistema di estensione è il più ampio dei tre: hook con molti eventi, plugin e mod, subagent con scelta del modello, Auto Memory. Le superfici sono molte e il motore è uno solo. Puoi usarlo anche tramite i grandi cloud provider, dove l'azienda ha forse già un contratto.

**Limiti.** È legato ai modelli Claude. Il codice è chiuso: non puoi modificare il ciclo agentico, e un aggiornamento può cambiare il comportamento senza che tu veda il perché. I meccanismi sono tanti e vanno studiati. Infine la sandbox va attivata a mano e non copre Windows nativo.

**Per chi è adatto.** A chi ha già scelto i modelli Claude e ai team che vogliono regole comuni per permessi, hook e plugin. A chi passa dal terminale all'IDE al web con la stessa configurazione.

### 16.3 OpenAI Codex

**Che cosa si intende oggi con «Codex».** Il nome indica una famiglia di prodotti OpenAI:

- la Codex CLI, l'agente da terminale, open source;
- l'estensione per IDE, per VS Code, Grok Build (l'ex Cursor) e Devin Desktop (l'ex Windsurf); Xcode e JetBrains hanno integrazioni proprie;
- Codex Cloud, che esegue i task in ambienti cloud, con o senza un repository GitHub o GitLab;
- l'esperienza Codex dentro l'app desktop di ChatGPT, in cui l'app Codex è confluita a luglio 2026.

Ci sono poi la code review su GitHub (`@codex review`), una GitHub Action e un SDK. La documentazione è su `learn.chatgpt.com`. Qui ci concentriamo sulla CLI, l'equivalente diretto di Claude Code.

**Modelli supportati.** Con l'accesso ChatGPT, Codex usa i modelli OpenAI. La documentazione ne consiglia due: **GPT-6.3 Astra** per il lavoro complesso e **GPT-6.2 Sol** per i compiti di tutti i giorni. Restano GPT-6.1 Terra, veloce ed efficiente, e GPT-6 Luna, per task circoscritti e ad alto volume. I modelli vecchi escono in fretta: GPT-5.5 è stato ritirato il 14 ottobre 2026 per chi accede con ChatGPT. Dal 23 dicembre le conversazioni su GPT-5.6 Sol e Terra passano da sole ai successori.

A differenza di Claude Code, Codex ammette provider di terze parti (`model_provider` in `config.toml`). Fra quelli integrati ci sono Ollama, LM Studio e Amazon Bedrock. Il flag `--oss` fa girare l'agente su un modello locale. C'è un vincolo: un provider personalizzato deve esporre un endpoint compatibile con la Responses API di OpenAI. Quelli solo Chat Completions non funzionano.

**Architettura.** La CLI è open source con licenza **Apache-2.0** nel repository `openai/codex`, scritta quasi tutta in Rust. Lì trovi anche l'SDK e l'app server. L'estensione IDE e Codex Cloud non sono open source. Si installa con lo script ufficiale, npm (`@openai/codex`), Homebrew o i binari delle release GitHub.

**Ciclo agentico, permessi e sandbox.** La sicurezza combina due scelte. La modalità di sandbox può essere `read-only`, `workspace-write` o `danger-full-access`. La politica di approvazione può essere `on-request`, `never` o una configurazione granulare. Nelle cartelle sotto controllo di versione Codex propone `workspace-write` con `on-request`: legge, modifica e lancia comandi nel workspace, e chiede conferma per uscirne. Nelle altre cartelle parte in sola lettura.

La sandbox è **attiva di default**, con la rete chiusa. È a livello di sistema operativo su tutte e tre le piattaforme: Seatbelt su macOS, bubblewrap su Linux e WSL2, una sandbox nativa su Windows. Le directory `.git`, `.agents`, `.codex` e `.aws` restano in sola lettura anche nel workspace. In Codex Cloud l'accesso a Internet si regola per ambiente, anche con un elenco di domini.

Il flag `--yolo`, alias di `--dangerously-bypass-approvals-and-sandbox`, toglie sandbox e conferme. Valgono gli stessi avvertimenti di `bypassPermissions`, nella [sezione 9.5](09-sicurezza.md#95-modalità-pericolose). Un revisore automatico (`auto_review`) può valutare le richieste di approvazione al posto tuo, un po' come l'auto mode di Claude Code.

**Tool nativi.** La documentazione non ha un elenco unico: dai vari riferimenti risultano la shell, `apply_patch` per modificare i file, `view_image`, `update_plan` per il piano e `spawn_agent` per i subagent. Ci sono poi la ricerca web e i tool dei server MCP. La ricerca web usa un indice in cache; con `--search` diventa live. Codex modifica i file con una patch, Claude Code sostituendo stringhe. Anche Codex ha una sua Code Mode, ancora in sviluppo e spenta di default.

**Estensibilità.** I meccanismi sono molto simili a quelli di Claude Code, a volte con gli stessi nomi.

- **`AGENTS.md`** è il file di istruzioni persistenti: uno globale in `~/.codex/`, poi uno per ogni livello dalla root del repository alla directory corrente. Codex li concatena, e le istruzioni più vicine prevalgono. `AGENTS.override.md` ha la precedenza. Il totale è limitato a 32 KiB di default e `/init` genera lo scheletro.
- **Configurazione** in `~/.codex/config.toml` e, per i progetti fidati, in `.codex/config.toml`. Lo stesso file vale per CLI, IDE e app desktop.
- **MCP** come client, con server STDIO e Streamable HTTP (`codex mcp add`). Il comando che esponeva Codex come server MCP è stato rimosso: al suo posto c'è l'app server.
- **Skill** nel formato `SKILL.md`, basate sullo standard aperto Agent Skills. Codex le cerca in `.agents/skills` e in `$HOME/.agents/skills`, e si invocano con il prefisso `$`.
- **Hook** con eventi che conosci dal [capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code): `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PreCompact`, `SessionStart` e altri.
- **Subagent** attivi di default, con tre agenti integrati (`default`, `worker`, `explorer`) e agenti tuoi in file TOML (`~/.codex/agents/`, `.codex/agents/`).
- **Plugin** che raggruppano skill, server MCP e hook, con marketplace.

Il comando `/import` porta in Codex istruzioni, impostazioni, skill, hook, subagent e chat recenti di Claude Code o Cursor. Il percorso inverso esiste: in Claude Code `/import codex` ([sezione 3.2](03-primo-progetto.md#32-step-2-inizializza-il-progetto)) porta file di istruzioni, server MCP, comandi, subagent e skill. Funziona anche con Gemini CLI e Cursor, e con `--dry-run` vedi l'anteprima senza scrivere nulla.

**UX.** La CLI ha molti slash command: `/model`, `/permissions`, `/plan`, `/goal`, `/review`, `/compact`, `/resume`, `/fork`, `/mcp`, `/skills`, `/hooks`. Per script e CI c'è la modalità non interattiva `codex exec`. Puoi allegare immagini e passare una sessione all'app desktop con `/app`. Il comando `/review` controlla le modifiche senza toccare i file.

**Contesto e costi.** `/compact` riassume la conversazione, e la compattazione automatica scatta a una soglia configurabile. Sull'API GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra e GPT-6 Luna hanno una finestra di 1,05 milioni di token e un output massimo di 128K. In Codex il contesto predefinito è più piccolo: 272.000 token per GPT-6.3 Astra e 500.000 per GPT-6.2 Sol.

Codex è incluso in tutti i piani ChatGPT, con differenze sostanziali (prezzi al 22 dicembre 2026):

- Free (0 dollari) e Go (8 dollari al mese): solo GPT-6 Luna, nell'app desktop;
- Plus (20 dollari al mese): web, CLI, IDE, iOS e desktop, con GPT-6.3 Astra e GPT-6.2 Sol;
- Pro (da 100 dollari al mese, con livelli da 200 e 500): per ora senza la finestra di cinque ore;
- Business: 20 dollari per utente al mese con fatturazione annuale, 25 con quella mensile.

I limiti di Plus sono stime di messaggi ogni cinque ore e cambiano molto da un modello all'altro. Alcuni piani hanno anche limiti settimanali. Finita la quota, su Plus e Pro puoi comprare crediti. I messaggi locali e le chat cloud consumano la stessa quota. Con una API key paghi a consumo, ma perdi le funzioni cloud, come la code review su GitHub e Slack.

**Punti di forza.** La CLI è open source e la sandbox è attiva di default, anche su Windows nativo. Codex accetta provider di terze parti e modelli locali. Le estensioni sono ormai paragonabili a quelle di Claude Code e seguono standard condivisi (`AGENTS.md`, Agent Skills, MCP). Usa l'abbonamento ChatGPT, che molti hanno già.

**Limiti.** L'esperienza migliore resta legata ai modelli OpenAI e al login ChatGPT, e i provider esterni devono parlare la Responses API. Il ritmo dei cambi è altissimo: fra GPT-6.2 Astra (17 novembre 2026) e GPT-6.3 Astra (11 dicembre) sono passate meno di quattro settimane.

**Per chi è adatto.** A chi ha un abbonamento ChatGPT o lavora con i modelli OpenAI, e a chi vuole un harness open source con una sandbox attiva da subito. Anche ai team su Windows che vogliono isolamento senza passare da WSL.

### 16.4 OpenCode

**Chi lo sviluppa.** OpenCode è un agente di coding open source di **Anomaly** (nei termini di servizio, Anomaly Innovations, Inc.). Il repository ufficiale è `anomalyco/opencode`, e il vecchio indirizzo `sst/opencode` reindirizza lì. Attenzione all'omonimia: `opencode-ai/opencode` è un altro progetto, archiviato e proseguito con il nome Crush. Parti sempre da `opencode.ai`.

Questa scheda descrive OpenCode 2, uscito a settembre 2026. Molte guide in rete parlano ancora della versione 1, che ha nomi di tool, formato dei permessi e plugin diversi.

**Modelli supportati.** Qui OpenCode si distingue di più, perché non dipende da un fornitore. Usa il catalogo Models.dev, che a dicembre 2026 elenca oltre 300 provider, e riconosce da solo i modelli locali di Ollama, LM Studio e vLLM. Puoi accedere anche con un abbonamento ChatGPT Plus o Pro, o con GitHub Copilot.

Con Claude hai due strade. La prima è una API key. La seconda è il provider Claude Agent, che secondo la documentazione di OpenCode usa il tuo piano Claude attraverso Claude Code, installato sulla stessa macchina. Claude Code chiama il modello, mentre tool, permessi, compattazione e subagent sono quelli di OpenCode. I tuoi `CLAUDE.md`, gli hook e i server MCP di Claude Code non vengono caricati. Secondo il centro assistenza di Anthropic, l'uso da app di terze parti consuma i limiti del piano.

Il team vende anche due servizi opzionali. OpenCode Console dà accesso a modelli selezionati, a consumo. OpenCode Go è un abbonamento a modelli di coding aperti: 10 dollari al mese, 40 per Go Plus, 20 a persona per Go Teams. I limiti sono in dollari, per ogni modello.

**Architettura.** La licenza è **MIT**, il codice è in Rust e TypeScript. L'architettura è client/server: `opencode` avvia un server in background, e la TUI è solo uno dei client possibili. `opencode serve` lancia il server da solo, con un'API HTTP descritta in OpenAPI 3.1. C'è anche un SDK. Si installa con lo script ufficiale, con npm, Bun, pnpm o Yarn, con Homebrew o con Docker. I gestori di pacchetti di Windows non sono supportati: lì usa npm o scarica il binario.

**Ciclo agentico, permessi e sandbox.** Gli agenti primari sono due. Build è il default e può usare tutti i tool. Plan esplora e pianifica, e non può modificare i file del progetto. I permessi sono un elenco ordinato di regole con azione, risorsa ed effetto (`allow`, `ask` o `deny`). Vale l'ultima regola che corrisponde. Per esempio, questa chiede conferma prima di ogni push:

```json
{ "action": "shell", "resource": "git push *", "effect": "ask" }
```

Il punto da conoscere è il default: **quasi tutto è `allow`**, compreso l'accesso alle cartelle fuori dal progetto. Fa eccezione la lettura dei file `.env`, che chiede conferma. La shell gira con gli stessi poteri del tuo utente, e nella documentazione non abbiamo trovato una sandbox del sistema operativo. Se vuoi isolamento devi procurartelo tu, con un container, una VM o un utente dedicato.

**Tool nativi.** I principali sono `read`, `write`, `edit`, `patch` (per i modelli GPT, al posto di `edit` e `write`), `glob`, `grep`, `shell`, `webfetch`, `websearch`, `skill`, `question` e `subagent`. Per la ricerca web scegli un servizio esterno, come Exa o Tavily. Il tool `execute` è la Code Mode di OpenCode: l'agente scrive JavaScript per combinare più tool, e di default anche i server MCP passano da lì. I subagent integrati sono General, per i lavori in più passi, ed Explore, che cerca e legge senza modificare. Girano sempre in background.

**Estensibilità.**

- **`AGENTS.md`** è il file di istruzioni, nella root, nelle sottocartelle e in `~/.config/opencode/AGENTS.md`. Nelle cartelle in cui manca, OpenCode legge `CLAUDE.md`; per le istruzioni globali ricade su `~/.claude/CLAUDE.md`. La variabile `OPENCODE_DISABLE_CLAUDE_CODE` spegne questa compatibilità. Il campo `instructions` di `opencode.json` aggiunge altri file, anche con glob o URL.
- **Configurazione** in `opencode.json` (o `.jsonc`), su più livelli: di sistema, globale e di progetto. Le *policy* permettono a un'organizzazione di vietare provider o comandi.
- **Skill** in formato `SKILL.md`, cercate in `.opencode/skills`, `.claude/skills` e `.agents/skills`, e nelle directory globali corrispondenti. Le skill scritte per Claude Code si caricano senza conversioni.
- **Agenti personalizzati** come file Markdown in `.opencode/agents/` o nella configurazione JSON.
- **MCP** locali e remoti, con OAuth. I loro tool consumano contesto: aggiungi solo i server che servono.
- **Plugin** in JavaScript o TypeScript, che aggiungono tool, hook, comandi, agenti e parti di interfaccia. Quelli scritti per la versione 1 vanno adattati.

**UX.** La superficie principale è la TUI. Ci sono poi l'app desktop per macOS, Windows e Linux, l'interfaccia web e un'app per telefono, che si collegano con `opencode pair`. Gli editor che parlano l'Agent Client Protocol, come Zed, lo usano con `opencode acp`. Per script e CI c'è `opencode run`. I comandi `/undo` e `/redo` agiscono anche sui file, ma solo dentro un repository Git.

**Contesto e costi.** La compattazione automatica è attiva di default. Riassume la conversazione vicino al limite e conserva gli ultimi 15.000 token circa. OpenCode è gratuito: paghi il modello, con una API key, un abbonamento compatibile, la Console o Go.

**Punti di forza.** Scegli il modello che vuoi, anche locale o aperto. La licenza MIT e l'architettura client/server aiutano chi lo integra in un prodotto. Legge `CLAUDE.md` e `.claude/skills`, quindi provarlo su un progetto già pronto per Claude Code costa poco.

**Limiti.** I default sono permissivi. Prima di lasciarlo lavorare da solo su codice importante, configura i permessi o usa un ambiente isolato. La qualità dipende dal modello che scegli. La versione 2 ha perso qualcosa: l'integrazione con i language server non c'è più e la lista dei todo è spenta di default. Il progetto si muove in fretta, con più release alla settimana.

**Per chi è adatto.** A chi usa modelli aperti o locali per costo, privacy o sovranità dei dati, e a chi vuole confrontare più modelli sullo stesso task. Anche a chi deve integrare un agente in un proprio prodotto via HTTP.

### 16.5 Tabella comparativa

Le due tabelle riassumono le sezioni precedenti. Le eccezioni sono nel testo.

**Il prodotto**

| Criterio | Claude Code (Anthropic) | Codex CLI (OpenAI) | OpenCode (Anomaly) |
|---|-----|-----|-----|
| **Codice** | Chiuso, proprietario | Apache-2.0, Rust (IDE e cloud chiusi) | MIT, Rust e TypeScript |
| **Modelli** | Solo Claude (anche via Bedrock, Google Cloud, Foundry) | OpenAI; terzi via Responses API; locali | Quasi tutti i provider; locali |
| **Accesso** | Piani a pagamento, API | Piani ChatGPT, API key | Gratuito; paghi il provider |
| **Superfici** | CLI, VS Code, JetBrains, desktop, web, mobile | CLI, IDE, app ChatGPT, cloud | TUI, desktop, web, mobile, editor via ACP, server HTTP |
| **Ideale per** | Chi usa i modelli Claude | Chi ha ChatGPT o vuole la sandbox | Chi vuole libertà di modello |

**L'agente**

| Criterio | Claude Code | Codex CLI | OpenCode |
|---|-----|-----|-----|
| **Permessi** | 6 modalità, regole allow/ask/deny, auto mode | Sandbox + politica di approvazione, auto review | Regole allow/ask/deny; quasi tutto allow |
| **Sandbox OS** | Da attivare; non Windows nativo | Attiva di default, anche su Windows | Non documentata |
| **Tool nativi** | File, ricerca, shell, web, subagent, task list, scheduling, skill, MCP | Shell, patch, piano, subagent, ricerca web, MCP | File, ricerca, shell, web, skill, subagent, `execute` |
| **Istruzioni** | `CLAUDE.md` o `AGENTS.md` | `AGENTS.md` gerarchico | `AGENTS.md` o `CLAUDE.md` |
| **Estensioni** | Skill, MCP, hook, subagent, plugin, mod | Skill, MCP, hook, subagent, plugin | Skill, MCP, plugin TS, agenti custom |
| **Compattazione** | Manuale e automatica, finestre da 1M | `/compact`, automatica a soglia configurabile | Automatica di default, conserva gli ultimi scambi |

### 16.6 Il resto del panorama

Attorno a questi tre c'è un mercato affollato, in cui ogni mese qualcuno nasce, cambia nome, viene acquisito o chiude. Questa è una mappa, non una classifica, degli harness con un peso reale a dicembre 2026.

**I grandi vendor cloud.**

- **Antigravity CLI e Gemini CLI (Google)**: Gemini CLI è open source, con licenza Apache 2.0. Il 19 maggio 2026 Google ne ha annunciato il passaggio ad Antigravity CLI (comando `agy`). La nuova CLI è scritta in Go, coordina più agenti e non è open source. Dal 18 giugno 2026 Gemini CLI non serve più gli account gratuiti, Google AI Pro e Ultra. Resta per i clienti Gemini Code Assist Standard ed Enterprise e per chi ha chiavi API a pagamento. Il README avverte però che non è ottimizzata per i modelli Gemini 4.

- **GitHub Copilot CLI**: inclusa in tutti i piani Copilot, dal gratuito a Max (100 dollari al mese), con licenza proprietaria. Ha plan mode, autopilot, subagent, MCP, hook, plugin e skill, e una sandbox locale da attivare con `/sandbox enable`. Puoi scegliere fra modelli di più produttori, compresi Claude, GPT e Gemini. Con `/delegate` passi il lavoro a Copilot nel cloud. Conviene a chi lavora già dentro GitHub.

- **Kiro CLI (AWS)**: erede della Amazon Q Developer CLI, uscita il 17 novembre 2025 insieme all'IDE Kiro, che punta sullo sviluppo guidato da specifiche. Dalla versione 3.0 usa lo stesso harness dell'IDE e della versione web. Ha agenti personalizzati, hook, skill, MCP e la modalità headless per la CI/CD, anche su Windows. Di default un selettore automatico (Auto) sceglie il modello, ma puoi indicarne uno di Anthropic, OpenAI, xAI o a pesi aperti. C'è un piano gratuito; quelli a pagamento partono da 20 dollari al mese. È la scelta naturale per i team su AWS.

**IDE-first.**

- **Grok Build (l'ex Cursor)**: ad agosto 2026 SpaceX ha comprato Cursor, e in autunno lo ha unito al proprio agente Grok Build. Cursor è diventato l'app desktop. La vecchia CLI di Cursor è confluita nella TUI `grok`, che ne usa l'harness. Ha plan mode, hook, MCP e subagent che si scambiano messaggi, e con il prefisso `&` passa la sessione a un agente cloud. Accetta anche modelli di terzi, fra cui Claude, ma non nei piani più bassi. Il repository pubblico della vecchia CLI Grok (Apache 2.0) è fermo al 29 settembre 2026.

- **Amp (Amp Inc.)**: nato dentro Sourcegraph, è una società indipendente da dicembre 2025. Usa modelli di più laboratori e ha una CLI, un'interfaccia web e app per desktop e telefono. Punta sugli *orb*, macchine cloud create per ogni conversazione, in cui l'agente continua a lavorare a computer spento. Il piano base è gratuito e accetta le tue chiavi API.

- **Cline**: estensione per VS Code e JetBrains, CLI, app desktop e un SDK riutilizzabile (`@cline/sdk`). Il codice è Apache 2.0, tranne il plugin JetBrains. Il 16 dicembre 2026 Replit ha annunciato di averlo acquisito. Le iscrizioni al servizio sono chiuse e i crediti già comprati si usano fino al 15 gennaio 2027. Il codice resta su GitHub, ma prima di adottarlo aspetta di capire chi lo manterrà.

- **Kilo Code (Anaconda)**: estensioni VS Code e JetBrains e CLI, con licenza MIT e accesso a più di 500 modelli al prezzo del fornitore. Anaconda lo ha acquisito a luglio 2026.

**Open source dalla community.**

- **goose**: agente generico con CLI e app desktop, open source (Apache 2.0) e multi modello. È nato in Block e appartiene alla Agentic AI Foundation della Linux Foundation, la stessa che custodisce MCP e AGENTS.md. Interessa a chi cerca una governance neutrale.

- **Pi (Earendil)**: agente da terminale creato da Mario Zechner, con licenza MIT, arrivato alla versione 1.11 il 21 dicembre 2026. Il nucleo è minimo, senza subagent né plan mode. Li aggiungi con estensioni in TypeScript e pacchetti, oppure chiedi a Pi di scriverli. Funziona con più di 40 provider e con i modelli locali. Non ha un sistema di permessi e non chiede conferma prima di ogni comando: per isolarlo serve un container o una VM.

- **Crush (Charm)**: agente da terminale con una TUI molto curata, sessioni multiple, LSP e MCP. Funziona con i principali provider e con i modelli locali. È arrivato alla versione 1.0 il 10 dicembre 2026. La licenza FSL-1.1-MIT non è open source in senso stretto: ogni versione diventa MIT dopo due anni.

- **Warp**: terminale diventato «ambiente di sviluppo agentico». Il client è open source da aprile 2026 (AGPL v3, con il framework UI sotto MIT). Può ospitare agenti di terzi come Claude Code e Codex. Da agosto 2026 il suo agente esiste anche come CLI separata, che gira in qualunque terminale.

- **Aider**: il pioniere del pair programming da terminale, Apache 2.0, con mappa del repository e commit Git automatici. L'ultima versione su PyPI è di febbraio 2026 (0.86.2) e l'ultimo commit di maggio 2026: il progetto sembra fermo.

**Laboratori di ricerca e produttori di modelli.**

- **Qwen Code (Alibaba)**: nato come fork di Gemini CLI e poi sviluppato in autonomia, licenza Apache 2.0. È pensato per i modelli Qwen, ma accetta le API di OpenAI, Anthropic e Gemini e i modelli locali. È in prova la versione 1.0.

- **Mistral Vibe**: CLI open source (Apache 2.0) della francese Mistral, uscita a dicembre 2025 insieme al modello Devstral 2.

- **DeepSeek Harness (`dsh`)**: l'harness di DeepSeek, licenza MIT, in TypeScript. Ogni parte, ciclo agentico compreso, è un plugin sostituibile (lo abbiamo usato come esempio nella [sezione 1.6](01-cosè-claude-code.md#16-modello-e-harness-cosa-trasforma-un-modello-in-un-agente)). Si avvia con `npx @deepseek-ai/dsh web`, che apre un'interfaccia web locale. È in *developer preview*, con modifiche incompatibili annunciate. La nota di sicurezza dice che non ha avuto audit e consiglia una macchina virtuale usa e getta o un container. È più da studiare che da usare ogni giorno.

Accanto agli strumenti c'è la ricerca. **Harness²** di Google Research (Apache 2.0, Python) è un framework che migliora in automatico l'harness di un agente. Lavora su otto componenti, come system prompt, skill e plugin, senza modificare i pesi del modello, e usa OpenCode o Codex come esecutori. Il README precisa che non è un prodotto ufficiale Google.

C'è anche chi ha chiuso. **Roo Code**, fork di Cline, è stato spento il 15 maggio 2026, con il repository archiviato. Come alternative il team indicava Cline, oggi passato a Replit, e Zoo Code, un fork della community. È il rischio di legarsi a un solo harness.

Prima di adottare uno di questi strumenti, controlla licenza, modelli supportati e stato del progetto sul sito del produttore.

### 16.7 Come scegliere

Un vincitore non c'è, anche perché una buona parte del risultato la fa il modello ([sezione 1.6](01-cosè-claude-code.md#16-modello-e-harness-cosa-trasforma-un-modello-in-un-agente)). I tre harness si somigliano sempre di più: stessi standard, stessi nomi di eventi, comandi per importarsi a vicenda. Le differenze di funzioni possono sparire alla prossima release: ragiona su quelle strutturali.

**Quando un altro harness conviene più di Claude Code.**

- **Vuoi o devi usare modelli non Anthropic.** Claude Code non li supporta. Per un modello OpenAI scegli Codex. Se vuoi cambiare modello liberamente, o usare modelli aperti, scegli OpenCode.
- **Ti serve un harness open source.** Se devi ispezionarlo, modificarlo o distribuirlo dentro un prodotto, Claude Code è escluso in partenza. Codex CLI e OpenCode no.
- **Vincoli di dati o di rete.** Se il codice non deve uscire dalla rete aziendale, ti serve un harness aperto con un modello locale: OpenCode, oppure Codex con `--oss`. Valuta però sul tuo task quanto un modello locale perde rispetto a uno di frontiera.
- **Vincoli di fornitore.** Se l'azienda usa già ChatGPT, il costo in più di Codex può essere zero. Vale anche il contrario: con un contratto AWS, Google Cloud o Azure, Claude Code via Bedrock, Google Cloud o Foundry evita un fornitore in più.
- **Sandbox già attiva, o Windows nativo.** Codex la accende da solo, anche su Windows. In Claude Code la attivi tu, e su Windows ti serve WSL2.

**Quando Claude Code resta la scelta più solida.** Quando usi già i modelli Claude e ti servono hook, plugin e subagent maturi e ben documentati. O quando lavori su terminale, IDE e web con la stessa configurazione. Ed è lo strumento su cui questo libro ti ha preparato.

**Usarne più d'uno è normale.** Puoi tenerne uno per il lavoro quotidiano e un secondo per una code review con un altro modello. Il secondo aiuta anche a capire se un problema dipende dal modello o dall'harness. Il costo vero è mantenere due configurazioni.

**Istruzioni portabili: `AGENTS.md` e `CLAUDE.md`.** `AGENTS.md` è il file di istruzioni di Codex e di OpenCode. Dalla v2.1.277 lo legge anche Claude Code, ma con regole diverse:

- Claude Code, di default, legge `AGENTS.md` **solo quando non trova alcun `CLAUDE.md`** nella directory di lavoro o sopra. Un'impostazione permette di leggerli entrambi. Non legge `AGENTS.override.md` né la cartella `.agents/`. Se hai entrambi i file, la documentazione consiglia di importare `@AGENTS.md` dentro `CLAUDE.md` ([sezione 7.5](07-memoria.md#importare-file-con-la-sintassi-path)). Su Windows sconsiglia il collegamento simbolico fra i due.
- Codex concatena gli `AGENTS.md` dalla root del repository alla directory corrente, come visto nella 16.3.
- OpenCode legge `AGENTS.md` e, nelle cartelle in cui manca, ricade su `CLAUDE.md`.

Con più harness sullo stesso repository, metti in `AGENTS.md` le istruzioni condivise: stack, comandi, convenzioni, regole invalicabili. Poi scrivi un `CLAUDE.md` breve, che importa `@AGENTS.md`. Aggiungi solo ciò che riguarda Claude Code, per esempio le skill, gli hook o i subagent del progetto.

Lo stesso vale per le skill. Codex segue lo standard aperto Agent Skills, OpenCode usa lo stesso formato `SKILL.md` e legge anche `.claude/skills`. Una skill scritta bene ha quindi buone probabilità di funzionare altrove. Non è garantito: i campi del frontmatter e i modi di invocarla non coincidono del tutto. E una skill che richiama tool specifici di un harness non funziona negli altri.

**La lezione operativa.** Scegli l'harness come sceglieresti un sistema di build: in base a modelli, licenza, dati, piattaforma e contratti. Provalo sui tuoi task reali, con il modello che userai davvero. Diffida dei confronti che non dicono quale modello e quale livello di ragionamento hanno usato. E investi in ciò che sopravvive al cambio di strumento: istruzioni versionate, test che fanno da guardrail ([sezione 9.7](09-sicurezza.md#97-i-test-come-guardrail-di-correttezza)), server MCP che qualunque harness può usare.

---

> ← [15. Workflow avanzati e tips](15-workflow-avanzati.md) | [Indice](README.md) | [17. Conclusioni: perché la CLI e non solo la chat](17-conclusioni.md) →
