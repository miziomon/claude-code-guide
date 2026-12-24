# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Premessa](00-premessa.md) | [Indice](README.md) | [2. Installazione e setup](02-installazione.md) →

---

## 1. Cos'è Claude Code

Claude Code è la CLI (Command Line Interface) di Anthropic che porta il modello Claude nel terminale. Non è una chat testuale. È un **agente autonomo**: legge il codice del progetto, esegue comandi shell, modifica file e gestisce Git. Con il protocollo MCP (Model Context Protocol) dialoga anche con servizi esterni.

Un autocomplete nell'editor suggerisce la riga successiva del file aperto. Claude Code lavora sull'intero **progetto**: vede l'albero delle directory, apre i file che gli servono, esegue i test, lancia la build e ne legge l'output. Per questo puoi affidargli richieste come queste:

- «Analizza l'architettura di questo progetto e spiegami come è organizzata l'autenticazione»
- «Rifattorizza il modulo dei pagamenti mantenendo tutti i test verdi»
- «Trova la root cause di questo bug e correggilo»

Il lavoro procede per **cicli**. Claude riceve un obiettivo, esplora il codice, formula un piano, esegue modifiche o comandi, osserva i risultati e prosegue. Prende iniziative concrete, ma quanta autonomia concedere lo stabilisci tu.

Le sessioni interattive partono in **auto mode**, su tutti i piani e i provider (dalla v2.1.284). Un secondo modello, il classifier, controlla le azioni al posto tuo e blocca quelle rischiose. Preferisci approvare di persona ogni modifica e ogni comando? Passa alla modalità **Manual** con `Shift+Tab`, oppure avvia con `claude --permission-mode manual`. Le modalità e le regole di permesso sono nel [capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail).

### 1.1 Una breve storia

Claude Code nasce nel 2024 come progetto interno di Anthropic. I ricercatori dell'azienda programmavano con Claude soprattutto tramite script lanciati dal terminale, in mezzo agli altri strumenti di sviluppo, e molto meno dalla chat web. Da qui l'idea di farne un eseguibile ufficiale.

La prima versione pubblica esce il 24 febbraio 2025, insieme a Claude 3.7 Sonnet, come *limited research preview*. Sa dialogare, leggere e scrivere file, eseguire comandi shell e gestire Git. Nel corso del 2025 arrivano le funzioni che oggi diamo per scontate:

- **Plan Mode** separa la pianificazione dall'azione: controlli il piano prima che Claude tocchi i file.
- **MCP** collega servizi esterni (GitHub, Slack, database, browser) con un protocollo standard che chiunque può implementare.
- Gli **hook** eseguono automazioni su eventi precisi, per esempio prima o dopo l'uso di un tool, all'avvio della sessione o all'invio di un prompt.

La *general availability* arriva il 22 maggio 2025 con i modelli Claude 4 e le integrazioni per VS Code, JetBrains e GitHub Actions. Il 9 ottobre 2025 entrano in public beta i **plugin** con i loro marketplace, dove la community pubblica skill, subagent e integrazioni MCP. Le **skill**, istruzioni che si attivano da sole quando servono, diventano il meccanismo principale di estensione. L'**Auto Memory** aggiunge una memoria persistente che scrive Claude stesso, accanto al `CLAUDE.md` che scrivi tu.

Nel 2026 la finestra di contesto da 1 milione di token diventa la norma. Comincia con Opus 4.6 e Sonnet 4.6 e si estende a tutta la generazione 5: su una codebase grande cambia parecchio.

Dietro questa storia c'è una scelta precisa: portare il modello **dove sta il codice**, accanto a `git`, `npm`, `pytest` e `docker`. Non devi copiare il codice in una chat. Resti nel tuo ambiente, con i tool, gli alias e gli script che già funzionano.

### 1.2 Claude Code rispetto a Lovable, Replit e altri ambienti AI

Molti prodotti promettono di scrivere codice con l'AI, ma partono da idee diverse. Prima di sceglierne uno guarda tre cose: chi decide lo stack, dove gira l'applicazione e se puoi partire da un repository che esiste già.

I primi sei strumenti della tabella sono *AI app builder*. Descrivi l'applicazione, vedi l'anteprima nel browser, la correggi a colpi di prompt e la pubblichi sulla loro infrastruttura. Vanno benissimo per prototipi, MVP e landing page interattive. Funzionano meno bene con codice legacy, vincoli di stack e convenzioni di team.

<!-- verificato il 22 dicembre 2026 sulla documentazione ufficiale di Lovable, Bolt, v0, Base44, Emergent, Google AI Studio, Replit e Figma Make -->

| Strumento | Stack | GitHub | Repository esistente |
|-------------|------------------|----------------|----------------|
| **Lovable** | TanStack Start e PostgreSQL, senza scelta | Sync nei due sensi | Solo da ZIP, e l'app viene ricostruita |
| **Bolt.new** (StackBlitz) | Framework JavaScript; niente PHP o Python | Sync nei due sensi | Sì |
| **v0** (Vercel) | Next.js, React, Tailwind CSS | Branch e pull request | Sì |
| **Base44** (Wix) | React e Vite, con il backend di Base44 | Sync nei due sensi, a pagamento | No, serve il prodotto Base Code |
| **Emergent** | React o Next.js, FastAPI, MongoDB | Salvataggio a mano, a pagamento | Sì, solo alla creazione |
| **Google AI Studio** (Build) | React e Node.js, con Firebase | Sync nei due sensi | Sì |
| **Replit** | Libero: Python, Go, Rust, Vue e altri | Branch e pull request | Sì |
| **Claude Code** | Quello del tuo progetto | Il tuo Git | Sì, è il caso tipico |

Fuori dalla tabella c'è anche **Figma Make**, che genera codice React da un prompt o da un design e lo [sincronizza con GitHub](https://help.figma.com/hc/en-us/articles/35463818346647-Push-from-Figma-Make-to-GitHub). Se gli fai creare il backend, app e dati stanno da Figma e il collegamento a GitHub non è ancora disponibile. In alternativa colleghi un tuo progetto Supabase.

Quasi tutti gli app builder ti lasciano portare via il codice, ma controlla che cosa resta indietro. Il codice esportato da Base44, per esempio, continua a usare il [backend di Base44](https://docs.base44.com/documentation/building-your-app/developer-tools). Il rischio è concreto: Anything, l'ex Create.xyz, [ha chiuso l'editor](https://www.anything.com/docs/closure) l'11 dicembre 2026 e ha fissato lo spegnimento dell'hosting al 4 gennaio 2027.

**Replit** sta in mezzo: è un ambiente di sviluppo completo nel browser, con un agente che modifica il codice e lancia comandi. Accetta quasi ogni linguaggio e i repository esistenti. Gira però nel suo cloud. Non vede il Postgres installato sul tuo laptop, né i tuoi alias e i tuoi script di build.

Un'altra famiglia è quella degli **IDE con agente**: Copilot in VS Code, Antigravity di Google, Grok Build (l'ex Cursor) e Devin Desktop (l'ex Windsurf). Lavorano sul tuo codice locale come Claude Code, ma il loro centro è l'editor, anche se alcuni hanno pure una versione da terminale. Claude Code si affianca all'editor che usi già.

**Claude Code** parte dal *tuo* ambiente. Legge il codice vero, anche con vent'anni di stratificazioni, esegue i tuoi comandi e segue le convenzioni che scrivi in `CLAUDE.md`. Può anche creare un'applicazione da zero, ma hosting e database li scegli tu. In cambio ti chiede un po' di studio all'inizio e una guida più attenta di quella che basta a un app builder.

Come scegliere:

- Devi mostrare a un cliente una bozza interattiva entro stasera: un AI app builder.
- Vuoi sviluppare nel browser, senza configurare un ambiente locale: Replit.
- Vuoi vedere e ritoccare ogni modifica dentro l'editor: un IDE con agente.
- Hai un repository serio, un team con le sue convenzioni e una pipeline che gira: Claude Code.

Puoi anche combinarli: un prototipo nato in un app builder arriva su GitHub e da lì prosegue con Claude Code. Gli altri agenti da terminale, come Codex e OpenCode, sono a confronto nel [capitolo 16](16-harness.md#16-gli-harness-claude-code-e-gli-altri-agenti-di-coding).

### 1.3 Quando conviene usarlo

Cinque situazioni in cui Claude Code fa risparmiare tempo.

La prima è l'**onboarding su un repository ereditato**. Ti arriva il progetto di un cliente che ha cambiato fornitore, o un legacy interno senza documentazione. Ricostruire l'architettura di quindicimila file a mano richiede giornate. Con Claude Code fai domande: una panoramica delle dipendenze, gli entry point principali, dove vive l'autenticazione, com'è strutturato lo strato dati. In una mattinata hai la mappa che da solo avresti costruito in una settimana. Poi la salvi in un `CLAUDE.md`, pronta per la prossima sessione.

La seconda è il **refactoring guidato dai test**. Hai un modulo legacy che funziona ma fa paura toccare, con vent'anni di patch e test incompleti. Chiedi a Claude di leggere modulo e test, e di proporre quelli mancanti per i casi al margine. Li approvi o li correggi. Solo dopo chiedi il refactor. La suite gira a ogni iterazione e mostra subito che cosa si è rotto: i passaggi restano piccoli e reversibili.

La terza è il **bug difficile da riprodurre**. Un test fallisce ogni tanto in CI, e in locale è sempre verde. Claude consulta i log, isola la chiamata, formula ipotesi e le prova una per una. Tu dirigi l'indagine. Spesso la causa emerge in venti minuti, contro le ore o i giorni di una caccia in solitaria.

La quarta sono i **lavori ripetitivi che non valgono uno script**: il boilerplate di un nuovo endpoint, una dozzina di file da migrare a un pattern nuovo, le stringhe da aggiornare in più lingue. Presi uno alla volta sono poca cosa. Sommati costano ore ogni settimana.

La quinta è l'**audit**. Claude legge la PR di un collega e cerca bug, problemi di sicurezza o violazioni delle convenzioni. Può anche controllare la compliance di un repo prima del rilascio, o una libreria di terze parti che stai per integrare. Applica la checklist per intero, ogni volta.

In altri casi **non ha senso**:

- il task si risolve a mano in trenta secondi;
- il codice è riservato e l'azienda non ha una policy su che cosa può uscire dal perimetro;
- non vuoi dedicare tempo a scrivere prompt chiari e verificabili.

La responsabilità tecnica resta comunque tua. All'agente passa la parte meccanica.

C'è poi un vantaggio che si vede solo dopo un po'. Le prime sessioni sembrano un esperimento: un `CLAUDE.md` minimale, qualche prompt. Al terzo o quarto progetto ti accorgi che riusi gli stessi pattern, le stesse convenzioni, gli stessi pezzi di prompt. È il momento di trasformarli in skill, slash command e subagent. Da lì ogni progetto nuovo parte con un *kit* pronto. Conosce già il tuo stack, le regole di review, il linguaggio dei commit e la checklist di sicurezza. Il primo progetto ti costa, dal terzo cominci a guadagnare.

### 1.4 La curva di apprendimento

*Quanto è ripida la curva, e quanto cambierà il mio modo di lavorare?* Meno di quanto temi, se oggi chiedi il codice in chat, lo incolli nell'editor e lo adatti al progetto. Sei già a metà strada. Con Claude Code sparisce il copia-incolla: il modello scrive nel tuo repository, sotto i tuoi occhi, e legge il contesto reale invece della tua descrizione. Continui a pensare al problema, a dare istruzioni chiare e a valutare il risultato.

Il salto è passare dal **fare** il codice al **dirigere e verificare** chi lo fa. Leggi ciò che l'agente propone, lo capisci, lo accetti o lo correggi. Passi meno minuti a digitare ciò che già sai. Ne passi di più a decidere *cosa* fare, *come* testarlo e *quali* edge case contano. Chi programma con cura si trova bene. Chi cerca una scorciatoia per non pensare resta deluso.

Con questa guida diventi operativo in una giornata di lettura attiva e qualche sessione su un progetto reale. Nella prima settimana andrai un po' più lento del solito. Dalla seconda recuperi, e con un `CLAUDE.md` ben fatto e una skill personalizzata la differenza si nota senza bisogno di benchmark.

### 1.5 La linea temporale dei modelli Claude

Claude Code è il programma, ma il lavoro lo fa il modello che ci gira dentro. Sapere quale stai usando ti serve per tre cose: scegliere con `/model`, regolare lo sforzo con `/effort` (capitolo 4) e capire quanto spendi.

In poco più di un anno Anthropic ha pubblicato oltre una dozzina di modelli. Le due tabelle partono da Opus 4.5 e arrivano al 22 dicembre 2026. Prezzi e default cambiano spesso: prima di fare i conti, controllali sul sito di Anthropic.

<!-- verificato il 22 dicembre 2026 sulla documentazione Anthropic (models overview, pricing, model-deprecations) e sul CHANGELOG di Claude Code -->

**Da Opus 4.5 a Sonnet 5**

| Data | Modello | $/MTok | In una frase |
|-----|------|---|-------|
| 24 nov. 2025 | Opus 4.5 | 5 / 25 | Opus a un terzo del prezzo, arriva l'effort |
| 5 feb. 2026 | Opus 4.6 | 5 / 25 | Il primo Opus da 1M token |
| 17 feb. 2026 | Sonnet 4.6 | 3 / 15 | Anche Sonnet arriva a 1M |
| 16 apr. 2026 | Opus 4.7 | 5 / 25 | Segue le istruzioni alla lettera |
| 28 mag. 2026 | Opus 4.8 | 5 / 25 | Ha imparato a dire «non lo so» |
| 9 giu. 2026 | Fable 5, Mythos 5 | 10 / 50 | La classe sopra Opus |
| 30 giu. 2026 | Sonnet 5 | 2 / 10 | Migliore di Sonnet 4.6, e costa meno |

**Dall'estate 2026 a oggi**

| Data | Modello | $/MTok | In una frase |
|-----|------|---|-------|
| 24 lug. 2026 | Opus 5 | 5 / 25 | Vicino a Fable 5, a metà prezzo |
| 1° set. 2026 | Fable 5.1, Mythos 5.1 | 10 / 50 | Rileggere la cache costa un quarto |
| 22 set. 2026 | Opus 5.5 | 4 / 20 | Scende il prezzo di Opus |
| 28 set. 2026 | Sonnet 5.5 | 2 / 10 | Più veloce, con meno token |
| 7 ott. 2026 | Haiku 5.5 | 0,10 / 0,50 | Il piccolo da 1M token |
| 9 nov. 2026 | Fable 5.2, Mythos 5.2 | 8 / 40 | Fable costa il 20% in meno |
| 21 dic. 2026 | Opus 5.6 | 4 / 20 | Il nuovo punto di partenza |
| 21 dic. 2026 | Sonnet 5.6 | 2 / 10 | Il nuovo Sonnet per eseguire |

$/MTok indica i dollari per milione di token, in input e in output. Il prezzo di Haiku 5.5 vale fino a 100.000 token di prompt, poi sale. Le schede dei singoli modelli e la timeline sono nell'[Allegato D](allegato-d-modelli.md#allegato-d--cronologia-dei-modelli).

#### I default di oggi in Claude Code

Un alias è un nome breve che punta sempre al modello più recente della famiglia. Sull'API Anthropic oggi la situazione è questa:

| Alias | Modello | Effort di default |
|---|---|---|
| `opus` | Opus 5.6 | `medium` |
| `sonnet` | Sonnet 5.6 | `medium` |
| `haiku` | Haiku 5.5 | `medium` |
| `fable` | Fable 5.2 | `medium` |
| `opusplan` | Opus 5.6 in Plan Mode, Sonnet 5.6 in esecuzione | `medium` |

Tutti hanno la finestra da 1M token, senza suffisso `[1m]`. Il default dei piani Pro, Max, Ultra e Team è Opus 5.6. Sul piano Enterprise il default resta Opus 5.5: Opus 5.6 e Sonnet 5.6 si possono scegliere solo dopo che un amministratore li ha abilitati. Su Bedrock, Google Cloud e Microsoft Foundry gli alias possono puntare ad altro: l'elenco è nella [configurazione dei modelli](https://code.claude.com/docs/en/model-config).

<!-- verificato il 22 dicembre 2026 sulla pagina model-deprecations (tabella "Model status") -->

Due modelli vecchi richiedono attenzione se li hai scritti in uno script. Sonnet 4.5 è stato ritirato il 30 novembre 2026. Opus 4.5 verrà ritirato il 22 gennaio 2027. Le date valgono per l'API Anthropic e sono nella pagina delle [deprecazioni dei modelli](https://platform.claude.com/docs/en/about-claude/model-deprecations).

#### Quale modello scegliere

Parti da **Opus 5.6** e cambia solo se hai un motivo:

- **Sonnet 5.6** per eseguire un piano già scritto e per i subagent di media difficoltà.
- **Haiku 5.5** per i lavori ripetitivi, dove conta il costo di ogni chiamata.
- **Fable 5.2** per i pochi lavori su cui Opus si è fermato.

Fino all'estate la scala era semplice: più pagavi, più il modello era capace. Adesso non è più così lineare. Nella tabella dell'annuncio Opus 5.6 supera in quasi tutte le prove Fable 5.2, che costa il doppio, anche se la guida di Anthropic indica ancora Fable come il più capace. Sali di gradino solo quando una prova sul tuo codice mostra che serve.

Anche il listino racconta solo una parte del costo. Contano altre tre cose:

- **Il tokenizer.** Da Opus 4.7 in poi lo stesso testo produce circa il 30% di token in più. I prezzi dei modelli precedenti non si confrontano direttamente.
- **La cache.** Rileggere il contesto già inviato costa il 5% dell'input su Opus 5.6 e Sonnet 5.6 e il 2,5% su Fable 5.2.
- **L'effort.** Un livello più alto produce più ragionamento, che si paga come output.

La stessa idea torna con `opusplan` ([sezione 5.5](05-plan-mode.md#55-opusplan-il-modello-giusto-per-la-cosa-giusta)) e con la scelta del modello per i subagent (capitolo 12).

### 1.6 Modello e harness: cosa trasforma un modello in un agente

Un modello da solo non apre file, non lancia test e non legge l'output di un compilatore: riceve testo e produce testo. A farne un agente è il software che gli sta attorno. Claude Code è questo strato: fornisce i tool e gestisce il contesto che il modello vede. La documentazione lo chiama **agentic harness** ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). La distinzione serve per tutto il resto del libro. Permessi, `CLAUDE.md`, skill, MCP e subagent agiscono sull'harness, non sul modello.

#### Il cervello e il corpo

Il **modello** è il cervello: legge il contesto, ragiona, decide il passo successivo e lo strumento da usare. L'harness è il corpo, con le mani e gli attrezzi. Costruisce il system prompt, descrive i tool, esegue le chiamate e applica i permessi. Decide anche che cosa entra nella finestra di contesto e che cosa ne esce quando si riempie. Senza tool, Claude può solo rispondere con del testo.

Per questo **lo stesso modello può dare risultati molto diversi in harness diversi**. Cambiano le istruzioni di sistema, gli strumenti e le loro descrizioni. Cambiano anche la compattazione del contesto e il punto in cui l'agente si ferma a chiedere.

Anthropic ne ha dato una misura in [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents). Claude Sonnet 3.5 ha raggiunto lo stato dell'arte su SWE-bench Verified dopo alcuni ritocchi precisi alle *descrizioni* dei tool. Il modello era lo stesso. Già nel 2024, in [Building effective agents](https://www.anthropic.com/research/building-effective-agents), l'azienda consigliava di curare l'interfaccia fra agente e computer (la chiamava ACI) quanto quelle per le persone.

Anche Claude Code adatta l'harness al modello. Prendi gli strumenti per la lista di attività (`TaskCreate`, `TaskList` e simili). Sono attivi di default solo fino a Opus 4.7 e Sonnet 4.6 e su Haiku 4.5. I modelli più recenti, spiega la [tools reference](https://code.claude.com/docs/en/tools-reference), seguono il lavoro in più passi senza una checklist scritta, e quelle definizioni occupano contesto.

#### Il ciclo agentico

La documentazione divide il ciclo in tre fasi che si intrecciano: raccogliere il contesto, agire, verificare i risultati. Visto da fuori conviene scomporlo un po' di più:

1. **Obiettivo**: descrivi che cosa vuoi ottenere.
2. **Raccolta del contesto**: l'agente cerca i file pertinenti, li legge, consulta `CLAUDE.md` e l'output dei comandi.
3. **Piano**: decide la sequenza di passi. In Plan Mode il piano è esplicito e lo approvi tu ([capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)).
4. **Azione tramite tool**: modifica un file, lancia un comando, interroga un servizio.
5. **Osservazione**: legge l'output dei test, l'errore del compilatore, la risposta dell'API.
6. **Iterazione**: corregge la rotta e riparte, finché il task è concluso o serve una tua decisione.

Il punto 5 distingue un agente da un generatore di codice. A ogni passo l'agente deve ricevere dall'ambiente un riscontro reale, che Anthropic chiama *ground truth*. L'harness quindi deve far girare test e build e restituire l'esito al modello. Tu resti dentro il ciclo: interrompi quando vuoi con `Esc`, oppure accodi una correzione mentre l'agente lavora.

Attorno al ciclo l'harness gestisce tre cose:

- **Il contesto.** La finestra contiene conversazione, file letti, output dei comandi, `CLAUDE.md`, memorie, skill caricate e istruzioni di sistema. Quando raggiunge la soglia di compattazione, Claude Code riassume la conversazione, e le istruzioni date all'inizio possono andare perse ([capitolo 8](08-contesto.md#8-gestione-del-contesto), in particolare la [sezione 8.5](08-contesto.md#85-compressione-compact-e-clear)).
- **I permessi.** Quali azioni richiedono conferma lo stabilisce l'harness, con le modalità di permesso e le regole in `settings.json` ([capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail)).
- **Le istruzioni persistenti.** Il system prompt lo definisce Anthropic, il `CLAUDE.md` lo scrivi tu e l'harness lo carica in ogni sessione. Metti lì le regole durature, perché la cronologia viene compattata.

#### I tool fondamentali

Gli harness di coding hanno più o meno gli stessi strumenti di base. Le tabelle riportano i nomi usati da Claude Code secondo la [tools reference](https://code.claude.com/docs/en/tools-reference). Sono le stringhe da scrivere nelle regole di permesso, nelle liste di tool dei subagent e nei matcher degli hook.

**Lavorare sul codice**

| Funzione | Tool in Claude Code | Perché conta |
|----|-----|---------|
| Lettura file | `Read` | Senza leggere il codice reale il modello lavora a memoria e inventa |
| Scrittura e modifica | `Write`, `Edit` | `Edit` sostituisce un testo esatto e univoco: modifiche mirate, verificabili in un diff |
| Ricerca nel codice | `Glob`, `Grep` (vedi più sotto) | Trovare i file giusti prima di leggerli risparmia contesto |
| Shell | `Bash`, `PowerShell` | Test, build, git: è da qui che arriva la verifica |
| Processi lunghi | `Bash` in background, `Monitor` | Server di sviluppo e watch build senza bloccare il ciclo |

**Organizzare il lavoro e uscire dal progetto**

| Funzione | Tool in Claude Code | Perché conta |
|----|-----|---------|
| Pianificazione e task | `EnterPlanMode`, `ExitPlanMode`, `TaskCreate` e affini | Separano il pensare dal fare e tengono traccia dei passi |
| Delega | `Agent` | Un subagent lavora in un contesto separato e restituisce un riassunto |
| Domande all'utente | `AskUserQuestion` | Domande a scelta multipla per chiarire i requisiti prima di agire |
| Web | `WebSearch`, `WebFetch` | Documentazione aggiornata oltre la data di addestramento |
| Integrazioni esterne | tool dei server MCP, `ToolSearch` | Estendono l'agente oltre il filesystem; gli schemi si caricano su richiesta |

L'elenco completo è più lungo e comprende per esempio `LSP`, per la diagnostica e la navigazione del codice. Due dettagli cambiano da un ambiente all'altro:

- **Ricerca.** Su Windows `Glob` e `Grep` sono attivi di default. Su macOS, Linux e WSL Claude Code cerca con `find` e `grep` tramite `Bash`, in versioni integrate di `bfs` e `ugrep`.
- **Comandi in background.** Nelle sessioni non presidiate (Agent SDK, CI, cloud) si fermano dopo 30 minuti, estendibili fino a 2 ore. Con `claude -p "prompt"` il limite di partenza è 10 minuti. Nelle sessioni interattive non c'è limite. L'elenco si apre con `/tasks`.

#### Le parti di un harness

Ogni parte dell'harness è una leva distinta. Due progetti open source del 2026 le mostrano bene.

**DeepSeek Harness** (`dsh`) è l'harness di DeepSeek, in TypeScript e con licenza MIT. Il motto è *«everything is a plugin»*: ogni parte è un modulo che sostituisci dalla configurazione, compreso il ciclo agentico. I suoi pacchetti sono l'inventario di un harness completo:

- la sessione e la sua persistenza, il system prompt e il contesto, la compattazione;
- l'adattatore verso il modello, i tool con le loro descrizioni, la shell e il filesystem;
- i permessi e la sandbox;
- le skill, i subagent, il piano e i server MCP.

Con nomi quasi identici, sono i pezzi di Claude Code che trovi nei prossimi capitoli.

**Harness²** è un framework di ricerca di Google Research (Apache 2.0, in Python), presentato a ottobre 2026 con un articolo scientifico. Individua otto componenti modificabili: system prompt, guardrail, memoria, indicazioni sull'uso dei tool, subagent, skill, script e plugin. Prova delle modifiche sullo stesso task e compone quelle che funzionano, **senza toccare i pesi del modello**. Sui benchmark del progetto basta un passaggio per migliorare GLM-5 e Gemini 3.5 Flash rispetto al loro harness di partenza. Usa OpenCode o Codex come esecutori e, precisa il README, non è un prodotto ufficiale Google.

In Claude Code il system prompt è di Anthropic, ma quasi tutte le altre parti le regoli tu. `CLAUDE.md` e le skill lavorano sul contesto, le regole di permesso e la sandbox sui guardrail, i subagent sulla delega. Hook, plugin e mod cambiano il comportamento attorno al ciclo. Se un agente sbaglia sempre nello stesso modo, controlla queste parti prima di cambiare modello.

#### Un harness fatto in casa

L'harness più piccolo possibile si costruisce sopra l'API. Il meccanismo è nella documentazione sul [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview):

1. la tua applicazione chiama l'API con la conversazione e la definizione dei tool (nome, descrizione, schema dei parametri);
2. se il modello vuole usare uno strumento, la risposta si chiude con `stop_reason: "tool_use"` e contiene uno o più blocchi `tool_use` con nome e argomenti;
3. il tuo codice esegue l'operazione;
4. una nuova chiamata rimanda il risultato in un blocco `tool_result`;
5. si ripete finché il modello non risponde con il testo finale.

Basta una ventina di righe di codice. Un prodotto deve fare molto altro: decidere quali azioni consentire, isolare i comandi pericolosi, evitare che un output gigantesco riempia il contesto, salvare e riprendere le sessioni. Per non riscrivere tutto c'è l'[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), in Python e TypeScript. Ha gli stessi tool, lo stesso ciclo e la stessa gestione del contesto di Claude Code, con permessi, sessioni, hook, subagent e MCP.

Quanta strada ci sia fra le venti righe e un prodotto l'ho scoperto con **Hernesto** ([github.com/mavidasnc/hernesto](https://github.com/mavidasnc/hernesto)). È un agente da terminale in Python, nato come semplice CLI per chattare con i modelli tramite OpenRouter. Un passo alla volta è diventato un piccolo harness. Ha un ciclo agentico, le skill e un contesto costruito da file Markdown. I suoi strumenti coprono file, shell, ricerca e download dal web, posta IMAP, invio di email, messaggi Telegram e server MCP.

Ogni strumento in più ha richiesto una regola in più:

- percorsi confinati nella cartella di lavoro;
- conferma per i comandi pericolosi, per l'invio di un'email e per lo spostamento di un messaggio nel cestino;
- un tetto di spesa per sessione.

Il README ammette il punto debole: lo strumento `run_command` non ha una vera sandbox. La conferma protegge dalla distrazione, non da un modello che volesse aggirarla. Claude Code la sandbox ce l'ha, e la fa rispettare il sistema operativo. Devi però attivarla.

#### Che cosa rende buono un harness

Quattro criteri per giudicare un harness, Claude Code compreso:

- **Permessi**: granulari per tool e per percorso, con modalità diverse per contesti diversi. In Claude Code vanno dalla modalità manuale, che chiede conferma, a quella auto, in cui decide un classifier ([capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail), in particolare la [sezione 9.5](09-sicurezza.md#95-modalità-pericolose)).
- **Sandboxing**: restrizioni imposte dal sistema operativo, che non dipendono dalla buona volontà del modello. La [sandbox di Bash](https://code.claude.com/docs/en/sandboxing) usa Seatbelt su macOS e bubblewrap su Linux e WSL2, e sul Windows nativo non è supportata. È spenta finché non la attivi con `/sandbox`. Limita i danni di un errore, ma Anthropic avverte che non è un confine di sicurezza: contro un attacco serve un container o una macchina virtuale ([sezione 9.8](09-sicurezza.md#98-sandbox-e-managed-settings)).
- **Gestione del contesto**: compattazione automatica, skill e schemi MCP caricati su richiesta, subagent con una finestra propria ([capitolo 8](08-contesto.md#8-gestione-del-contesto)).
- **Estensibilità**: conoscenza, strumenti e automazioni da aggiungere senza toccare il prodotto. In Claude Code passa per skill, MCP ([capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni)), subagent ([capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)), hook, plugin e mod. I mod cambiano interfaccia e comportamento dall'interno, dalla v2.1.287 ([sezione 14.8](14-plugin.md#148-mod-plugin-che-cambiano-claude-code-dallinterno)). La mappa completa è nella [sezione 14.1](14-plugin.md#141-meccanismi-di-estensione-di-claude-code-una-mappa).

Anche gli app builder e gli IDE con agente della [sezione 1.2](#12-claude-code-rispetto-a-lovable-replit-e-altri-ambienti-ai) sono harness. Cambiano dove gira il codice, quali tool sono esposti e quanto controllo resta a te. Il confronto fra Claude Code e gli altri harness di coding, con lo stesso schema per ciascuno, è nel [capitolo 16](16-harness.md#16-gli-harness-claude-code-e-gli-altri-agenti-di-coding).

### 1.7 Dal prompt engineering al graph engineering

In pochi anni sono passate parecchie etichette che finiscono con «engineering»: prompt, context, harness, loop e, da ultimo, graph. In parte sono mode, nate su un blog o su un post. Sotto, però, si è spostato davvero il punto in cui lo sviluppatore mette il proprio lavoro.

Leggile come **strati che si sommano**, non come fasi che si sostituiscono. Il prompt resta dentro il contesto, il contesto dentro l'harness, l'harness sotto il loop. Ogni strato eredita i difetti di quello sottostante. La tabella indica quando ciascun termine si è affermato: la pratica spesso è precedente.

| Fase | Periodo | Domanda | Cosa cambia |
|-----|----|--------|--------|
| Prompt engineering | 2020-2022 | Come formulo la richiesta? | L'output dipende dalla formulazione |
| Context engineering | giugno 2025 | Che cosa deve vedere il modello? | Si cura l'intera finestra, a ogni turno |
| Harness engineering | febbraio 2026 | In quale ambiente lavora l'agente? | Tool, permessi, verifiche, correzioni permanenti |
| Loop engineering | giugno 2026 | Chi scrive il prompt successivo? | L'umano esce dal ciclo turno per turno |
| Graph engineering | luglio 2026 | Chi controlla chi fra agenti e loop? | Dal singolo ciclo alla rete di cicli |

#### Prompt engineering

È lo strato più antico: formulare la richiesta in modo che il modello produca ciò che serve. Il termine si diffonde nel 2020 con GPT-3, quando si scopre che pochi esempi ben scelti nel prompt bastano a far eseguire compiti nuovi. Prima serviva addestrare il modello. Diventa popolare con ChatGPT, alla fine del 2022. La paternità è contesa e qui non la attribuisco. In Claude Code ogni sessione parte ancora da un prompt, che però produce un'azione e non solo una risposta. Se ne occupa il [capitolo 6](06-prompt-engineering.md#6-prompt-engineering-scrivere-prompt-efficaci).

#### Context engineering

A giugno 2025 Tobi Lütke, CEO di Shopify, [scrive su X](https://x.com/tobi/status/1935533422589399127) di preferire «context engineering» a «prompt engineering». Secondo lui descrive meglio l'abilità centrale: fornire tutto il contesto che rende il compito risolvibile. Il 25 giugno Andrej Karpathy [rilancia](https://x.com/karpathy/status/1937902205765607626), e parla dell'arte di riempire la finestra con le informazioni giuste per il passo successivo.

Il 29 settembre 2025 Anthropic formalizza il concetto in [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). Sono le strategie per mantenere l'insieme ottimale di token durante l'inferenza. Non si cura più un solo messaggio. Si cura l'intera finestra, a ogni turno: system prompt, tool, file letti, cronologia, memoria. Nel libro ne parlano la [sezione 6.4.4](06-prompt-engineering.md#644-context-engineering-scegliere-che-cosa-entra-nella-finestra), il [capitolo 7](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory) su `CLAUDE.md` e Auto Memory e il [capitolo 8](08-contesto.md#8-gestione-del-contesto) sulla gestione del contesto.

#### Harness engineering

Il 5 febbraio 2026 Mitchell Hashimoto descrive in [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) la regola che chiama *engineering the harness*. Ogni volta che l'agente sbaglia, investi il tempo necessario perché non ripeta mai più quell'errore. Gli dai istruzioni persistenti e strumenti per verificarsi da solo. Nello stesso mese OpenAI pubblica un resoconto intitolato proprio [«Harness engineering»](https://openai.com/index/harness-engineering/), firmato da Ryan Lopopolo, e il termine si consolida.

La domanda diventa in quale ambiente lavora il modello: quali tool ha, quali permessi, quali verifiche lo correggono. È l'harness della [sezione 1.6](#16-modello-e-harness-cosa-trasforma-un-modello-in-un-agente). Lo ritrovi nei permessi (capitolo 9), negli hook (capitolo 13) e nel confronto del [capitolo 16](16-harness.md#16-gli-harness-claude-code-e-gli-altri-agenti-di-coding).

#### Loop engineering

A inizio giugno 2026 Boris Cherny, responsabile di Claude Code in Anthropic, racconta in un'intervista che non scrive più prompt a Claude. Scrive loop che girano per conto proprio. Il 7 giugno Addy Osmani dà un nome alla pratica nell'articolo [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) e la colloca «un piano sopra l'harness». Avverte anche che un loop senza sorveglianza sbaglia senza sorveglianza.

Lo sviluppatore non dialoga più turno per turno. Progetta il sistema che genera il prompt successivo e il suo innesco, cioè un orario o un evento del repository. Soprattutto fissa una condizione di arresto che una macchina possa verificare. In Claude Code usi `/loop` e `/schedule` (capitolo 4) e i [workflow dinamici](15-workflow-avanzati.md#1511-orchestrazione-su-larga-scala-i-workflow-dinamici) della sezione 15.11. La condizione di completamento la fissa `/goal` ([sezione 15.12](15-workflow-avanzati.md#1512-dare-un-obiettivo-verificabile-goal)).

#### Graph engineering

È il termine più giovane e il più fragile. Lo amplifica Peter Steinberger con [un post su X](https://x.com/steipete/status/2078277297791189132) del 18 luglio 2026. Chiede se si parli ancora di loop o si sia già passati ai grafi. Non l'ha coniato lui: usi isolati risalgono al 2024. Quattro giorni dopo LangChain [rivendica](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) di praticarlo da tre anni e lo definisce, con una certa ironia, l'ultimo prodotto della fabbrica di contenuti di X.

Oggi circolano almeno tre significati:

- un grafo di workflow che impone percorsi predeterminati a uno o più agenti, nello stile di LangGraph;
- una rete di agenti e di loop che si controllano a vicenda;
- un uso dei knowledge graph per costruire il contesto, che però appartiene al context engineering.

In questo libro vale il secondo. Il singolo loop diventa un mattone, e tu decidi quali agenti esistono, chi verifica chi e in quale punto firma un essere umano. Gli strumenti sono i subagent e gli Agent Teams del [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato) e, su scala più ampia, i workflow dinamici della sezione 15.11.

#### I contrappunti

Altre tre etichette non fanno parte della sequenza. Il **vibe coding**, battezzato da Karpathy a febbraio 2025, è uno stile: accetti il codice generato senza leggerlo. È comodo per un prototipo e pericoloso altrove. L'**agentic engineering**, proposto dallo stesso Karpathy a inizio febbraio 2026, è il nome generale per il lavoro di chi orchestra agenti e li supervisiona. Comprende harness, loop e graph. Lo **spec-driven development**, spinto fra gli altri dallo Spec Kit di GitHub a settembre 2025, fa della specifica la fonte di verità. È parente stretto del Plan Mode ([capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)).

#### La lezione operativa

I nomi più recenti potrebbero non sopravvivere all'anno. La direzione resta: ti allontani dalla singola risposta e lavori sul sistema che le produce. Nessuno strato però rende inutile quello precedente. Un loop costruito su un contesto confuso ripete la confusione a ogni giro. Una rete di agenti senza verifiche affidabili moltiplica gli errori.

Per questo il libro procede dal basso: prima il prompt e il contesto, poi permessi, hook ed estensioni, infine subagent, workflow e obiettivi verificabili. Sali di uno strato solo quando quello sotto regge.

---

> ← [Premessa](00-premessa.md) | [Indice](README.md) | [2. Installazione e setup](02-installazione.md) →
