# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Postfazione](postfazione.md) | [Indice](README.md) | [Allegato B — Fonti](allegato-b-fonti.md) →

---

## Allegato A — Glossario

Termini ricorrenti nella guida e nell'ecosistema Claude Code. Ogni voce rimanda alla sezione che ne parla.


**Agente (agentic)**: Sistema AI che compie azioni (comandi, modifiche ai file, chiamate API) oltre a produrre testo. Claude Code è un agente, la chat classica no. In concreto è il modello più l'harness che lo circonda (vedi voce Harness).

**Agent SDK**: Libreria Python e TypeScript con lo stesso ciclo agentico di Claude Code: tool, permessi, sessioni, hook. Serve a mettere un agente dentro un'applicazione propria. Con un abbonamento Claude consuma i limiti del piano, come la CLI. Per i prodotti destinati ad altri, salvo approvazione, Anthropic richiede una API key. Dal 7 ottobre 2026 Max, Ultra e Team includono crediti API mensili, che valgono anche per l'SDK. Vedi sezioni 15.7 e 15.13.

**Agent Teams**: Funzione sperimentale, da attivare con la variabile `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Più istanze di Claude lavorano insieme, con una task list condivisa e una casella di messaggi in cui si scrivono direttamente. Ogni sessione ha un unico team implicito, a cui Claude aggiunge un teammate chiamando il tool `Agent` con un parametro `name`. I subagent invece riferiscono solo a chi li ha lanciati. Vedi sezione 12.7.

**Agent view**: Schermata aperta da `claude agents` con tutte le sessioni in background: quelle al lavoro, quelle in attesa di risposta, quelle concluse. Da lì avvii nuove sessioni ed entri in quelle esistenti. Vedi sezione 15.13.

**Agentic engineering**: Etichetta proposta da Andrej Karpathy a febbraio 2026 per il lavoro di chi guida e controlla agenti invece di scrivere il codice. Comprende harness, loop e graph engineering. Il vibe coding è un'altra cosa: è uno stile. Vedi sezione 1.7.

**AGENTS.md**: File di istruzioni persistenti per agenti di coding, letto da OpenAI Codex e da OpenCode. Claude Code lo legge dalla v2.1.277, di default solo se non trova un `CLAUDE.md`. Vedi sezione 16.7.

**AI app builder**: Servizio web che crea un'applicazione a partire da una descrizione, la mostra in anteprima e la pubblica sulla propria infrastruttura. Lovable, Bolt e v0 sono di questo tipo. Vedi sezione 1.2.

**Auto-allow**: Opzione della sandbox che approva senza chiedere la maggior parte dei comandi eseguiti al suo interno. Dalla v2.1.325 è spenta di default; dalla v2.1.345 in auto mode non ha effetto. Vedi sezione 9.8.

**Auto-compact**: Compattazione automatica, che parte quando la conversazione si avvicina alla soglia. La soglia dipende dalla *finestra di auto-compact*: 400.000 token di default sui modelli con 1M nativo. Si cambia con `/autocompact`, con il flag `--autocompact` o con `CLAUDE_CODE_AUTO_COMPACT_WINDOW`; il valore è salvato per ogni modello. `DISABLE_AUTO_COMPACT=1` la spegne e lascia `/compact`. Vedi sezione 8.5.

**Auto Memory**: Memoria persistente che Claude scrive da solo durante le sessioni: correzioni, preferenze, scoperte sul progetto. Il `CLAUDE.md` invece lo scrivi tu. Sta in `~/.claude/projects/<project>/memory/`, con un indice (`MEMORY.md`) e i topic file caricati quando servono. Si gestisce con `/memory`. Vedi sezione 7.7.

**Auto mode**: Modalità di permesso in cui un secondo modello, il classifier, rivede le azioni al posto tuo e blocca quelle rischiose. Letture e modifiche nella directory di lavoro di norma passano senza revisione. Dalla v2.1.284 le sessioni interattive partono così, se non hai impostato altro. Si spegne con `disableAutoMode`. Riduce le conferme, non garantisce la sicurezza. Vedi [sezione 9.5](09-sicurezza.md#95-modalità-pericolose).

**Chain of Thought (CoT)**: Tecnica di prompt engineering che chiede al modello di ragionare passo dopo passo prima di rispondere. Aiuta nei task a più fasi, come il debugging e le decisioni architetturali. Sui modelli con il thinking sempre attivo conviene prima alzare l'effort. Vedi capitolo 6.

**Checkpoint e rewind**: A ogni prompt che avvia un turno Claude Code salva i file modificati dai suoi tool di editing. Con `/rewind` (alias `/checkpoint` e `/undo`) o `Esc Esc` a input vuoto ripristini il codice, la conversazione o entrambi. I file toccati solo da comandi Bash non sono tracciati: Git resta necessario. Vedi sezioni 4.5 e 15.9.

**Ciclo agentico (agentic loop)**: La ripetizione di raccolta del contesto, azione tramite tool e verifica del risultato, finché il task non è concluso. È il motore di ogni harness. Vedi sezione 1.6.

**Classifier**: Modello separato che in auto mode rivede le azioni prima dell'esecuzione. Blocca quelle che vanno oltre la richiesta, toccano infrastruttura non riconosciuta o sembrano guidate da contenuto ostile. Dopo tre blocchi di fila, o venti nella sessione, l'auto mode si sospende e Claude Code torna a chiedere conferma. Vedi [sezione 9.5](09-sicurezza.md#95-modalità-pericolose).

**`.claude/rules/`**: Cartella di regole in Markdown, un argomento per file. Una regola senza frontmatter si carica all'avvio. Con il campo `paths:` entra nel contesto solo quando Claude lavora su file corrispondenti. Le regole valide per tutti i progetti vanno in `~/.claude/rules/`. Vedi sezione 7.5.

**CLAUDE.md**: File Markdown con il contesto persistente del progetto: stack, convenzioni, comandi, regole. Claude Code lo legge a ogni sessione. Vedi capitolo 7.

**CLI (Command Line Interface)**: Interfaccia a riga di comando. Lo strumento `claude` si usa da terminale anziché da browser.

**Cloud scheduled task (ex routine)**: Configurazione salvata con prompt, repository e connettori, che gira sull'infrastruttura cloud di Anthropic anche a computer spento. Parte a orario, via API o da eventi GitHub. Si crea con `/schedule` (alias `/routines`), dall'app Desktop o da claude.ai/code/routines. Lavora di norma in auto mode e agisce a tuo nome. È in research preview. Vedi sezione 15.13.

**Code Mode**: Modalità sperimentale, spenta di default, in cui Claude scrive del codice JavaScript che chiama più tool in un passo solo (dalla v2.1.323). Vedi sezione 16.2.

**Compattazione (compaction)**: Sostituzione della cronologia con un sommario che conserva decisioni e contesto chiave. Si lancia con `/compact`, anche indicando che cosa conservare. Altrimenti parte da sola (vedi voci Auto-compact e Idle compaction). Vedi [sezione 8.5](08-contesto.md#85-compressione-compact-e-clear).

**Context engineering**: Lavoro su *quali* informazioni mettere nella finestra a ogni turno: system prompt, tool, file letti, cronologia, memoria. Il prompt engineering si occupa invece di *come* formulare la richiesta. In Claude Code passa per `CLAUDE.md`, Auto Memory, compattazione e subagent. Vedi sezioni 1.7 e 6.4.4 e capitolo 8.

**Effort**: Livello di impegno del modello nel ragionamento e nell'uso dei tool: `low`, `medium`, `high`, `xhigh`, `max`, secondo il modello. Si imposta con `/effort`, con `--effort` o, per la sola sessione, con `Shift+↑` e `Shift+↓`. Il livello è salvato per ogni modello. Vedi sezione 4.5.

**Extended thinking**: Ragionamento che il modello svolge in un blocco separato prima di rispondere. È sempre attivo su Fable, Haiku 5.5 e, dalla 5.5 in poi, su Opus e Sonnet. Si regola con l'effort oppure, per un turno solo, con la parola `ultrathink`, che lo porta a `xhigh`. Per leggerne i riassunti imposta `showThinkingSummaries: true`. Vedi capitolo 6.

**Few-shot prompting**: Tecnica che insegna uno stile o un formato con due o più esempi prima della richiesta. È utile quando il risultato è difficile da descrivere a parole. Vedi capitolo 6.

**Goal (`/goal`)**: Comando che fissa una condizione di completamento. Claude lavora, turno dopo turno, finché un valutatore (di norma Haiku) la giudica raggiunta o impossibile. È la forma più semplice di loop engineering. Vedi sezione 15.12.

**Graph engineering**: Termine emerso a luglio 2026 e usato in più accezioni. Nel libro indica la progettazione di una rete di agenti e di loop che si controllano a vicenda: chi verifica chi, e dove interviene una persona. Vedi sezione 1.7.

**Guardrail**: Vincolo che vive *fuori* dal modello e ne limita le azioni, qualunque cosa il modello decida. In Claude Code gli strati sono cinque: sandbox, permessi, hook, modalità di permesso e revisione umana. Il principio comune è che il generatore non valida sé stesso. Vedi sezione 9.1.

**Handoff**: Passaggio di consegne fra sessioni, agenti o persone, con un documento che riassume il lavoro. È anche il nome della skill di Matt Pocock che lo scrive. Vedi [sezione 10.3.6](10-skill.md#1036-mattpocockskills).

**Harness (agentic harness)**: Il software attorno al modello che fornisce i tool, esegue le chiamate, applica i permessi e gestisce il contesto. Claude Code, OpenAI Codex e OpenCode sono harness. Vedi sezione 1.6 e capitolo 16.

**Harness engineering**: Lavoro sull'ambiente dell'agente (tool, permessi, verifiche, istruzioni) perché un errore commesso una volta non si ripeta. Il termine si diffonde a febbraio 2026. Vedi sezioni 1.6 e 1.7.

**Headless mode**: Esecuzione non interattiva con il flag `-p`: Claude riceve un prompt, produce l'output ed esce. Si usa in CI/CD e negli script. Vedi sezione 15.7.

**Hook**: Azione che scatta da sola a un evento di Claude Code, come `PreToolUse` o `SessionStart`. Può essere un comando, una richiesta HTTP, un prompt, un subagent o un tool MCP. Serve a validare, registrare, aggiungere contesto o bloccare. Se un hook si guasta, di norma l'azione passa: per bloccarla serve `"onFailure": "block"`. Gli hook di un Mod sono un'altra cosa (sezione 14.8). Vedi capitolo 13.

**Hope coding**: Lanciare richieste generiche all'AI sperando che indovini, senza dare contesto, vincoli o formato. Vedi capitolo 6.

**IDE con agente**: Editor di codice con un agente integrato, come Copilot in VS Code, Grok Build (l'ex Cursor) e Devin Desktop (l'ex Windsurf). Vedi sezione 1.2.

**Idle compaction (compattazione a riposo)**: Compattazione che scatta quando una conversazione sopra i 200.000 token resta ferma per quasi un'ora, prima che scada la cache. È attiva di default e si spegne da `/config`. Vedi sezione 8.5.

**JSON-RPC**: Protocollo testuale, basato su JSON, per chiamate a procedure remote. MCP lo usa per tutti i messaggi fra client e server.

**Loop engineering**: Progettazione di un ciclo che lavora senza di te a ogni turno: che cosa lo avvia, quale prompt segue, quale condizione verificabile lo ferma. In Claude Code i mattoni sono `/loop`, `/schedule`, i workflow dinamici e `/goal`. Vedi sezione 1.7.

**LSP (Language Server Protocol)**: Protocollo con cui gli editor ricevono diagnostica, definizioni e riferimenti del codice. In Claude Code `LSP` è anche il tool che dà a Claude le stesse informazioni. Un plugin può includere server LSP nel file `.lsp.json`. Vedi sezioni 1.6 e 14.1.

**Managed settings**: Impostazioni distribuite dall'organizzazione, con la precedenza più alta: utenti, progetti e flag non possono scavalcarle. Alcune chiavi, come `allowManagedPermissionRulesOnly`, hanno effetto solo da qui. Vedi sezione 9.8.

**Marketplace**: Indice di plugin installabili, di solito un repository Git, che si registra con `/plugin marketplace add`. Quello ufficiale di Anthropic è `claude-plugins-official`, già registrato; `claude-community` e `claude-code-plugins` sono deprecati. Esistono poi marketplace di terzi, che Anthropic non revisiona, e privati. Vedi [sezione 14.4](14-plugin.md#144-plugin-marketplace).

**MAX_THINKING_TOKENS**: Variabile d'ambiente che fissa un budget di token per il thinking. I modelli recenti usano il ragionamento adattivo e ignorano i valori diversi da zero: lì si regola l'effort. Vedi [sezione 8.10](08-contesto.md#810-prompt-cache-e-osservabilità-del-consumo).

**MCP (Model Context Protocol)**: Protocollo aperto, pubblicato da Anthropic a novembre 2024, che collega un'applicazione AI (host) a dati e strumenti esterni. È client-server e basato su JSON-RPC 2.0. I server locali comunicano via stdio, quelli remoti via Streamable HTTP. Le primitive sono tre: tools, resources e prompts. Vedi capitolo 11.

**MCP server**: Processo che espone tool, risorse o prompt a un host compatibile, scritto in un linguaggio per cui esiste un SDK. Di solito è locale per l'uso personale e remoto per i team. Vedi capitolo 11.

**MCP tool**: Funzione esposta da un server MCP, con un nome, una descrizione e uno schema JSON degli argomenti. È la primitiva più usata. Vedi sezione 11.2.

**MEMORY.md**: Indice della Auto Memory di un progetto. All'avvio Claude Code ne legge le prime 200 righe, o 25 KB. I topic file che elenca si caricano solo quando servono. Vedi sezione 7.10.

**Meta-prompting**: Chiedere all'AI di scrivere il prompt da usare in una sessione successiva. È utile per i task nuovi o complessi. Vedi capitolo 6.

**Mod**: Plugin con un modulo JavaScript o TypeScript eseguito dentro Claude Code (dalla v2.1.287). Può osservare, riscrivere o gestire gli eventi, e aggiungere pannelli, bande e comandi. Gira con i tuoi permessi, senza sandbox, e può approvare una chiamata prima che ti venga chiesto. Vedi sezione 14.8.

**Native installer**: Metodo di installazione ufficiale: un comando `curl` o PowerShell, senza Node.js, con aggiornamento automatico. Vedi capitolo 2.

**OAuth**: Protocollo di autenticazione usato al primo avvio di `claude`: si apre il browser, accedi con il tuo account e la sessione resta valida. Lo usano anche molti server MCP remoti.

**Panel of Experts (Tavola rotonda)**: Tecnica di prompt engineering che simula una discussione fra esperti con punti di vista diversi. Serve a far emergere i compromessi di una decisione, più che a ottenere una sintesi. Vedi sezione 6.4.3.

**Permission mode**: Modalità che stabilisce quante conferme chiede Claude Code. Sono sei: `default` (*Manual*), `acceptEdits`, `plan`, `auto`, `dontAsk` e `bypassPermissions`. Si cambia con `Shift+Tab`, con `--permission-mode` o con l'impostazione `defaultMode`. Vedi [sezione 9.1](09-sicurezza.md#91-i-guardrail-di-claude-code-difesa-in-profondità) e [sezione 9.5](09-sicurezza.md#95-modalità-pericolose).

**Plan Mode**: Modalità in cui Claude esplora il progetto e propone un piano. Le modifiche ai file restano bloccate finché non lo approvi, ma un comando di shell può ancora cambiarne. Si attiva con `/plan` o con `Shift+Tab`. Vedi capitolo 5.

**Plugin**: Pacchetto che raccoglie skill, subagent, comandi, hook, server MCP e LSP. Si installa da un marketplace con `/plugin install` o `claude plugin install`. Vedi capitolo 14 e la voce Mod.

**PostToolUse**: Evento hook che scatta **dopo** l'esecuzione di un tool. Non può annullare l'azione, ma può registrarla, accorciare l'output o avviare altre operazioni, come un lint. Vedi gli esempi B, C ed F nella [sezione 13.6](13-hook.md#136-esempi-pratici).

**PreCompact**: Evento hook che scatta **prima** della compattazione, manuale o automatica. Può salvare il transcript o bloccare l'operazione. Vedi l'Esempio E nella [sezione 13.6](13-hook.md#136-esempi-pratici).

**PreSkillShellCommand**: Evento hook che scatta prima dei comandi di shell incorporati in una skill (v2.1.332). `PreToolUse` non li vede: per fermare i comandi pericolosi servono entrambi. Vedi [sezione 13.3](13-hook.md#133-eventi-del-lifecycle).

**PreToolUse**: Evento hook che scatta **prima** dell'esecuzione di un tool. Può bloccarla (exit 2, con il motivo in stderr) o modificarne gli argomenti. È il più usato per le regole di sicurezza, ma non il solo che blocca: vedi la tabella nella [sezione 13.3](13-hook.md#133-eventi-del-lifecycle).

**Prompt cache**: Meccanismo che conserva la parte iniziale e invariata del prompt fra un turno e l'altro. Rileggerla costa di norma il 10% del prezzo di input, e ancora meno sui modelli più recenti. Dura 5 minuti o un'ora, secondo l'accesso e l'impostazione `promptCacheTtl`. Vedi [sezione 8.10](08-contesto.md#810-prompt-cache-e-osservabilità-del-consumo).

**Prompt engineering**: Lavoro sulla formulazione delle richieste a un modello. Gli ingredienti sono quattro (contesto, task, vincoli, formato dell'output), più il ruolo, facoltativo. Vedi capitolo 6.

**Prompt injection**: Attacco in cui istruzioni malevole, nascoste in file, commenti o risposte di servizi esterni, cercano di manipolare l'AI. Vedi [sezione 9.6](09-sicurezza.md#96-prompt-injection).

**Remote Control**: Funzione che collega claude.ai/code o l'app mobile a una sessione che continua a girare sulla tua macchina. Si avvia con `claude remote-control`, `claude --remote-control` o `/remote-control`. Servono un abbonamento e il computer acceso. Vedi sezione 15.13.

**REPL (Read-Eval-Print Loop)**: Ciclo interattivo in cui scrivi, il programma esegue e mostra il risultato. La sessione di Claude Code funziona così.

**REVIEW.md**: File con le regole di review del team, nella radice del repository. Lo legge `/code-review`, nella versione che sta sul branch di default di `origin`. Vedi sezione 4.5.

**Sandbox**: Restrizioni imposte dal sistema operativo ai comandi di shell e ai loro processi figli: quali file possono scrivere, quali domini possono raggiungere. È spenta finché non la attivi con `/sandbox`. Usa Seatbelt su macOS e bubblewrap su Linux e WSL2; su Windows nativo non c'è. Dalla v2.1.341 nasconde anche le credenziali più comuni. Limita i danni di un errore, ma non è un confine di sicurezza. Vedi sezione 9.8.

**Sessione**: Conversazione con Claude Code, con un contesto e una cronologia propri. Si riprende anche dopo un riavvio.

**Sessione cloud**: Sessione che gira su una macchina virtuale di Anthropic e prosegue a portatile chiuso. Lavora su un clone del repository GitHub; in alcuni casi `claude --cloud` carica una copia di quello locale. Con `claude --teleport` la riporti nel terminale. Vedi sezione 15.13.

**SessionStart**: Evento hook che scatta all'avvio o alla ripresa di una sessione, e dopo `/clear` o una compattazione. Serve ad aggiungere contesto, come il branch corrente. Vedi l'Esempio D nella [sezione 13.6](13-hook.md#136-esempi-pratici).

**`/ship` e `/steward`**: Skill incluse che portano avanti una pull request. `/ship` la apre, la rivede e corregge CI e commenti; `/steward` sorveglia una pull request già aperta. Il merge resta a te. Vedi sezione 15.13.

**Skill**: Cartella con un file `SKILL.md` e le eventuali risorse. Claude la carica quando la descrizione corrisponde al task, oppure la lanci tu con `/nome-skill`. Le *skill bundled*, come `/code-review` e `/loop`, sono incluse in Claude Code. Altre arrivano da plugin e server MCP. Vedi capitolo 10.

**Slash command**: Comando che inizia con `/` dentro una sessione, come `/init` o `/compact`. I flag di lancio iniziano invece con `--`. Vedi capitolo 4.

**Streamable HTTP**: Trasporto MCP per i server remoti. Ogni messaggio è una POST verso un unico endpoint; la risposta è un oggetto JSON o uno stream SSE. In Claude Code si registra con `--transport http`. Il vecchio HTTP+SSE è deprecato. Vedi sezione 11.2.

**Subagent**: Istanza di Claude con un contesto separato, lanciata con il tool `Agent` per una ricerca o un task preciso. Restituisce alla sessione principale solo un sommario. Di default lavora in background. Vedi capitolo 12.

**Token**: Unità di misura del testo per un modello: circa 2,5 caratteri in inglese con i modelli da Opus 4.7 in poi, qualcosa in più con i precedenti. I costi dell'API si calcolano sui token di input e di output.

**Tool search**: Meccanismo, attivo di default, che all'avvio carica solo i nomi dei tool MCP. Claude recupera lo schema completo con `ToolSearch` quando gli serve. Si regola con `ENABLE_TOOL_SEARCH` e con il campo `alwaysLoad`. Vedi sezione 11.7.

**Tool use**: Il meccanismo dell'API con cui il modello chiede di eseguire uno strumento (blocco `tool_use`) e riceve l'esito (blocco `tool_result`). Vedi sezione 1.6.

**Transcript**: Il log completo di una sessione: messaggi, risposte e output dei tool. La compattazione lo sostituisce, nel contesto, con un sommario; un hook `PreCompact` può salvarne prima una copia. Vedi l'Esempio E nella [sezione 13.6](13-hook.md#136-esempi-pratici).

**UserPromptSubmit**: Evento hook che scatta quando invii un messaggio. Può aggiungere contesto o bloccare il prompt prima che arrivi al modello. Vedi [sezione 13.3](13-hook.md#133-eventi-del-lifecycle).

**Vibe coding**: Stile di sviluppo in cui descrivi a parole che cosa deve fare il programma e l'AI scrive il codice. Vedi sezione 1.7.

**Workflow dinamico e Ultracode**: Script che Claude scrive ed esegue in background per far lavorare in parallelo decine di subagent. Si avvia con la parola `ultracode` in un prompt, con l'interruttore Ultracode di `/effort` o con comandi pronti come `/deep-research`. `/workflows` ne mostra l'avanzamento. Consuma molti più token di una conversazione normale. Vedi sezione 15.11.

**Workspace trust**: Richiesta con cui una sessione interattiva ti chiede se ti fidi di una cartella nuova. Se accetti, hook e impostazioni del repository possono eseguire comandi sul tuo computer. Con `-p` la richiesta non compare. Vedi [sezione 9.6](09-sicurezza.md#96-prompt-injection).

**Worktree**: Checkout separato di un repository Git, su un proprio branch. `claude -w <nome>` avvia una sessione in un worktree, così più sessioni parallele non si sovrascrivono i file. Vedi sezione 15.13.

**WSL2 (Windows Subsystem for Linux)**: Ambiente Linux integrato in Windows 10 e 11. Serve su Windows per usare la sandbox. Vedi capitolo 2.

---

> ← [Postfazione](postfazione.md) | [Indice](README.md) | [Allegato B — Fonti](allegato-b-fonti.md) →
