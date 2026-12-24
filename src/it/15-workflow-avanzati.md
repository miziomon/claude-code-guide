# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [14. Plugin: pacchetti distribuibili](14-plugin.md) | [Indice](README.md) | [16. Gli harness: Claude Code e gli altri agenti di coding](16-harness.md) →

---

## 15. Workflow avanzati e tips

I capitoli precedenti hanno spiegato i singoli strumenti: comandi, Plan Mode, memoria, contesto, sicurezza, skill, plugin, subagent, hook. Qui li metti insieme. Il capitolo ha tre parti:

- quattro **workflow pratici** per il lavoro quotidiano (15.1-15.4);
- otto **tips** per lavorare più in fretta (15.5-15.12);
- una panoramica dei modi in cui Claude Code lavora fuori dalla singola sessione di terminale (15.13).

### 15.1 Onboarding su un repository esistente

```
Prompt: "Sei appena stato assegnato a questo progetto. Analizza la
struttura, identifica:
1. Pattern architetturali principali (MVC, hexagonal, ecc.)
2. Come è gestita l'autenticazione
3. Dove sono i punti di integrazione con servizi esterni
4. Convenzioni di naming e stile
5. Eventuali debiti tecnici evidenti

Produci un documento di onboarding in docs/ONBOARDING.md.
Non modificare altro codice."
```

**Perché funziona:**

- Obiettivo chiaro con lista numerata
- Output specifico (un file in posizione nota)
- Vincolo esplicito («non modificare altro»)

### 15.2 Bug hunting con TDD

```
Prompt: "Bug report: quando un utente con ruolo 'editor' prova a
modificare un post 'private', riceve errore 500. Log allegato:
[incolla log].

Workflow richiesto:
1. Attiva Plan Mode e analizza il codice coinvolto
2. Scrivi PRIMA un test che riproduca il bug (deve fallire)
3. Correggi il bug con la modifica MINIMA necessaria
4. Verifica che il test passi
5. Esegui la suite completa per escludere regressioni"
```

**Perché funziona:**

- Forza un approccio TDD disciplinato
- Evita le «correzioni veloci» che nascondono il sintomo
- Il test scritto prima diventa documentazione del bug

### 15.3 Refactoring sicuro

```
Prompt: "Il modulo includes/class-order-processor.php è diventato
ingestibile (800 righe, responsabilità multiple). Voglio
rifattorizzarlo.

Fase 1 — CARATTERIZZAZIONE (Plan Mode):
- Identifica tutte le responsabilità attualmente mescolate
- Proponi una scomposizione in classi più piccole
- Elenca i test che DEVONO esistere prima di toccare il codice

Fermati qui e aspetta la mia approvazione del piano."
```

Dopo la tua approvazione:

```
"Procedi con la Fase 2:
- Scrivi i test di caratterizzazione che bloccano il
  comportamento attuale
- Eseguili e conferma che passano tutti
- Fai un commit con messaggio 'test: caratterizzazione pre-refactoring'"
```

E poi:

```
"Fase 3 — refactoring incrementale:
- Estrai una responsabilità alla volta
- Dopo ogni estrazione, esegui i test
- Se fallisce anche UN solo test, fermati e chiedi"
```

### 15.4 Audit di performance

```
Prompt: "Analizza il build di produzione e identifica i 5 problemi
di performance a più alto impatto. Per ciascuno:
- File e linee coinvolti
- Impatto stimato (ms, KB, richieste HTTP)
- Fix proposto
- Complessità del fix (bassa/media/alta)

Ordina per rapporto impatto/complessità. Non modificare nulla."
```

I tips che seguono (15.5-15.12) si leggono in qualunque ordine.

### 15.5 Vim mode

Se vieni da Vim, attiva la modalità in `/config` → Editor mode. Avrai la navigazione con `hjkl` e i comandi `d`, `y`, `p` e simili. Vale solo per l'**editing del prompt** nella casella di input, non per i file del progetto, che Claude modifica per conto suo.

È comoda sui prompt lunghi e strutturati che questa guida consiglia. Con `b`, `w` e `ciw` correggi una parola a metà di dieci righe senza passare dalle frecce. Se non usi Vim, le scorciatoie readline di default (sezione 4.7) bastano per l'uso quotidiano.

### 15.6 Custom slash command

Puoi creare slash command personalizzati salvando file Markdown in `.claude/commands/`. Il contenuto del file è il prompt che Claude esegue quando invochi il comando.

I custom command sono confluiti nelle **skill** (capitolo 10): `.claude/commands/deploy.md` e `.claude/skills/deploy/SKILL.md` producono lo stesso `/deploy`. Il file singolo funziona ancora ed è comodo per ricette brevi come quelle di questa sezione. Per i lavori nuovi la documentazione consiglia la skill, che può avere una cartella di file di supporto.

#### Struttura di un file comando

```markdown
---
description: Breve descrizione che appare nel picker
allowed-tools: Read, Bash, Glob
argument-hint: "[area-da-analizzare]"
---

Qui il prompt del comando. Puoi usare $ARGUMENTS per riferire l'eventuale
argomento passato (es. /security-audit src/auth).
```

Il **frontmatter YAML** è opzionale ma consigliato:

- `description`: appare nel picker `/` e nell'elenco dei comandi disponibili.
- `allowed-tools`: i tool che Claude può usare **senza chiedere il permesso** nel turno in cui invochi il comando. Al messaggio successivo il permesso decade. Gli altri tool restano disponibili con le normali regole di permesso. Per toglierne qualcuno mentre il comando è attivo usa `disallowed-tools`.
- `argument-hint`: il suggerimento per l'argomento mostrato nel picker.

Per leggere i singoli argomenti usa `$ARGUMENTS[0]`, `$ARGUMENTS[1]` e così via. Le forme brevi `$0` e `$1` accettano una sola cifra.

#### Esempio base: audit di sicurezza

Il file è `.claude/commands/security-audit.md`:

```markdown
---
description: Audit OWASP top-10 per il codice PHP del plugin
allowed-tools: Read, Grep, Glob
---
Esegui un audit di sicurezza focalizzato su:
1. SQL injection nelle query dirette
2. XSS negli output non escaped
3. CSRF senza nonce verification
4. Path traversal nelle operazioni filesystem
5. Credenziali hardcoded

Per ogni issue trovata: file, riga, severity (low/medium/high/critical),
fix suggerito.
```

#### Ricetta: `/audit-context` — snapshot del consumo prima di un task pesante

Il file è `.claude/commands/audit-context.md`:

```markdown
---
description: "Snapshot contesto: dimensioni config, server MCP attivi"
allowed-tools: Bash, Read
---
L'utente ha appena lanciato /context e /usage: i loro output sono visibili
nella conversazione qui sopra.

1. Esegui wc -l CLAUDE.md .claude/settings.json 2>/dev/null per misurare
   le dimensioni dei file di configurazione del progetto.
2. Se esiste, leggi la sezione mcpServers di .mcp.json ed elenca i server
   configurati a livello di progetto.

Poi riepiloga in tre righe: percentuale di contesto usata (dai dati di
/context), voci più pesanti, e se c'è qualcosa da fare prima di continuare
(compattare, disabilitare un server MCP inutilizzato, ecc.).
```

La ricetta funziona in due tempi, perché Claude **non può eseguire** da solo `/context` e `/usage` (di cui `/cost` è un alias). Sono comandi dell'interfaccia, riservati a te. Prima li lanci tu, poi invochi `/audit-context`. Claude incrocia i dati appena mostrati con le dimensioni dei file di configurazione. È il controllo preventivo della [sezione 8.4](08-contesto.md#84-il-comando-context-leggere-e-agire), con la sintesi scritta dal modello.

Con il tool Skill, invece, Claude può invocare le skill, i custom command e le skill bundled come `/code-review`. Può lanciare anche pochi comandi built-in, per esempio `/init` e `/security-review` (per quest'ultimo può chiederti conferma).

#### Ricetta: `/snapshot` — preservare lo stato prima di compattare

Il file è `.claude/commands/snapshot.md`:

```markdown
---
description: Salva un brief della sessione in docs/snapshots/ prima di /compact
allowed-tools: Bash, Write
---
Prima di procedere con /compact o /clear, crea uno snapshot testuale dello
stato attuale della sessione.

1. Elenca i file modificati: git diff --name-only HEAD (o git status --short).
2. Riepiloga in massimo 10 bullet le decisioni architetturali prese, i problemi
   risolti, e i task ancora aperti.
3. Scrivi il riassunto in docs/snapshots/ con nome snapshot-YYYYMMDD-HHMM.md.

Il file di snapshot serve come brief per la sessione successiva che riprende
questo lavoro con --resume. Tienilo conciso: 200-300 parole, bullet point,
niente introduzioni.
```

Lancia `/snapshot` e poi `/compact`: i dettagli importanti restano su file e il contesto si libera. Quando riprendi con `--resume`, il brief è già in `docs/snapshots/`. Se il lavoro passa a un altro agente o a un'altra cartella, c'è la skill `handoff` ([sezione 10.3.6](10-skill.md#1036-mattpocockskills)).

> **Slash command vs hook.** I custom slash command li invochi tu quando servono. Gli hook (capitolo 13) scattano da soli, a ogni evento a cui sono collegati. Le due cose si completano: l'hook dell'[Esempio E](13-hook.md#esempio-e--backup-transcript-prima-di-compact) salva sempre il transcript, `/snapshot` scrive un riassunto leggibile.

### 15.7 Modalità headless per CI/CD

Il flag `-p` (print) esegue Claude in modalità non interattiva, adatta alle pipeline:

```bash
# Esempio GitHub Actions
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json
```

Con `--output-format json` l'output è strutturato e lo step successivo può leggerlo. Se ti servono campi precisi aggiungi `--json-schema`: il risultato segue lo schema e arriva nel campo `structured_output`.

In CI lo stesso comando deve partire nelle stesse condizioni su ogni macchina. A questo serve **`--bare`**, che non carica hook, skill, plugin, server MCP, auto memory e `CLAUDE.md`. A Claude restano gli strumenti essenziali. La documentazione consiglia questa modalità per script e pipeline e in futuro la renderà il default di `-p`.

Prima di adottarla controlla due cose:

- **Autenticazione**: `--bare` non legge le credenziali OAuth né il portachiavi di sistema, quindi il login dell'abbonamento non vale. Serve `ANTHROPIC_API_KEY`, oppure un `apiKeyHelper` passato con `--settings`. Amazon Bedrock, Google Cloud Agent Platform e Microsoft Foundry usano le proprie credenziali come sempre.
- **Restrizioni**: dalla v2.1.286 si collegano solo i server MCP indicati sulla riga di comando. Il modello non riceve system reminder e non partono task in background. Un comando shell che raggiunge il timeout viene fermato.

In CI indica anche il modello con l'ID completo, non con un alias (vedi i [flag CLI essenziali](04-comandi.md#42-flag-cli-essenziali)). Così la pipeline non cambia comportamento quando l'alias passa a un modello nuovo.

In una pipeline nessuno può rispondere alle richieste di permesso. Con `--permission-prompts none` tutto ciò che chiederebbe conferma viene negato e l'esecuzione prosegue. Le regole di permesso e la modalità scelta decidono comunque per prime.

```bash
claude -p "Aggiorna le dipendenze ed esegui i test" \
       --permission-mode auto --permission-prompts none
```

Il **codice di uscita** dice allo step successivo com'è andata: `0` se l'esecuzione riesce, un altro valore se fallisce. Dalla v2.1.337 `claude -p` esce con `1` anche quando l'auto mode non ha potuto controllare un'azione, quindi una pipeline prima verde può fallire. Per tornare al comportamento precedente c'è `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.

Attenzione anche alle sessioni riprese con `-p --continue` o `-p --resume`. Se la sessione è nata con un altro account o un'altra API key, l'esecuzione può fermarsi: succede, per esempio, passando dal tuo computer alla CI. Se il passaggio è voluto, aggiungi `--allow-account-switch`.

Su GitHub non serve scrivere a mano lo step con `claude -p`: c'è l'**azione ufficiale** `anthropics/claude-code-action@v1`. Esegue Claude Code nei workflow del repository e risponde alle menzioni `@claude` in issue e pull request. Se le passi un `prompt`, parte da sola su qualunque evento, cron compreso.

Per configurarla lancia `/install-github-app` da una sessione nel repository (funziona solo con github.com). Il comando installa la GitHub App e prepara la pull request con i file del workflow. Salva anche come secret una API key (`ANTHROPIC_API_KEY`) o un token dell'abbonamento (`CLAUDE_CODE_OAUTH_TOKEN`). Per un secret condiviso fra più repository usa la API key, perché il token resta legato all'abbonamento di chi l'ha generato.

>
> **Costi dell'headless.** Con il login dell'abbonamento, `claude -p`, l'Agent SDK e le app di terze parti consumano i normali limiti del piano. Anthropic aveva annunciato un credito mensile separato dal 15 giugno 2026, ma quel giorno ha **sospeso** il cambio. Con una API key paghi a consumo.
>
> Dal 7 ottobre 2026 i piani Max, Ultra e Team includono crediti API mensili. Coprono anche `claude -p` e l'Agent SDK, se usi una API key della Console collegata al piano (capitolo 2). I dati sono verificati al 22 dicembre 2026. Prima di stimare i costi di una pipeline ricontrolla la pagina di supporto ufficiale (<https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan>).
>

### 15.8 Recap delle sessioni

Se lasci il terminale e torni dopo qualche minuto, Claude Code mostra un riepilogo di una riga di quello che è successo nella sessione. Con `/recap` lo chiedi quando vuoi.

Il recap automatico si prepara in background. Compare se sono passati almeno tre minuti dall'ultimo turno, il terminale non ha il focus e la sessione ha almeno tre turni. Non esce mai due volte di seguito né in modalità non interattiva. Per disattivarlo apri `/config`, voce **Session recap**. Automatico o richiesto, è limitato a 400 caratteri.

Non sostituisce il transcript, ma basta a ritrovare il filo in due casi:

- **Torni da una riunione** e non ricordi dove eravate rimasti tu e Claude.
- **Passi il lavoro a un collega**, o a te stesso del giorno dopo, e devi raccontare la sessione senza rileggerla tutta. Se servono i dettagli, esporta la conversazione con `/export`.

### 15.9 Checkpoint Git strategici

Prima di task rischiosi, chiedi esplicitamente:

> *"Prima di procedere, fai un commit con messaggio 'checkpoint pre-refactoring' così abbiamo un punto di ritorno sicuro."*

Se qualcosa va storto, `git reset --hard` seguito dall'hash di quel commit ti riporta al punto di partenza. Attenzione: cancella tutto ciò che è venuto dopo, comprese le modifiche non committate.

Claude Code salva anche **checkpoint** propri: uno a ogni prompt che avvia un turno, con i file modificati dai suoi tool di editing. Per tornare indietro usa `/rewind` (alias `/checkpoint` e `/undo`), oppure premi `Esc` due volte con la casella di input vuota. Dal menu ripristini il codice, la conversazione o entrambi.

I checkpoint però non tracciano i file toccati solo da comandi Bash, come un `rm` o un `mv`. Per i task rischiosi il commit resta il punto di ritorno più affidabile.

### 15.10 Fork della conversazione

Un prompt non ha dato il risultato sperato e vuoi riformularlo? Apri il menu di rewind della [sezione 15.9](#159-checkpoint-git-strategici) e scegli un messaggio precedente. La conversazione torna a quel punto (e, se vuoi, anche il codice) e ritrovi il prompt nella casella, pronto da modificare. Quello che veniva dopo esce dalla conversazione. Se la casella contiene testo, il doppio `Esc` la svuota soltanto e salva la bozza nella cronologia.

Per provare una strada diversa **senza perdere** la conversazione attuale ci sono tre comandi:

- `/branch` crea un ramo della conversazione e ti ci sposta. L'originale resta e lo ritrovi con `/resume`. Da riga di comando l'equivalente è `claude --continue --fork-session`.
- `/fork` copia la conversazione in una nuova sessione in background, che vedi nell'agent view (sezione 15.13). Tu continui a lavorare qui.
- `/subtask` affida un compito laterale a un subagent che eredita l'intera conversazione. Il risultato torna in questa sessione.

### 15.11 Orchestrazione su larga scala: i workflow dinamici

Gli Agent Teams (capitolo 12) coordinano pochi agenti che dialogano fra loro. Se il lavoro è ampio e si divide in molte parti indipendenti, Claude Code ha i **workflow dinamici**. Sono script di orchestrazione che il modello scrive ed esegue: fanno partire decine di subagent in parallelo, raccolgono i risultati e li sintetizzano.

Lo script gira in background e la sessione resta reattiva. I risultati intermedi stanno nello script, quindi non riempiono il contesto della conversazione.

Puoi avviarli in tre modi:

- **La parola chiave `ultracode`** in un prompt avvia un workflow per quel singolo task. Vale anche una richiesta a parole, per esempio «usa un workflow». La parola conta solo se la digiti tu: in un webhook o in un commento di pull request inoltrato nella sessione non avvia nulla. Puoi disattivarla in `/config` (voce Ultracode keyword trigger).
- **L'impostazione Ultracode** lascia decidere a Claude, che pianifica un workflow per ogni richiesta sostanziosa. È un interruttore nello slider di `/effort`: si attiva con `Tab`, oppure con `/effort ultracode on` e `off`. Non cambia l'effort e resta acceso a qualunque livello. Solo l'avvio con `claude --effort ultracode` imposta anche `xhigh`.
- **`/deep-research <domanda>`** è un workflow già pronto. Cerca sul web da più angolazioni, incrocia le fonti, vota le affermazioni e restituisce un report con le citazioni.

Sul piano Pro i workflow dinamici vanno prima attivati dalla voce Dynamic workflows di `/config`. Mentre girano, **`/workflows`** mostra fasi, agenti attivi e token spesi, e permette di metterli in pausa o fermarli. Dalla v2.1.345 il tasto `p` riprende anche un workflow fallito o fermato. Gli agenti che avevano già finito non ripartono.

Per le dimensioni c'è una **guideline**, un consiglio a Claude su quanti agenti usare:

- `small`: meno di 5 agenti, il default sul piano Pro;
- `medium`: meno di 10, il default sugli altri piani;
- `large`: meno di 50;
- `unrestricted`: nessuna indicazione.

Si cambia dalla voce Dynamic workflow size di `/config`, con `/config workflowSizeGuideline=small` o con la chiave `workflowSizeGuideline` in un file di settings.

I **tetti rigidi**, invece, sono due. In parallelo lavorano al massimo sedici agenti, meno se la macchina ha poche CPU. La variabile `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` cambia questo numero, da 1 a 256. Una singola esecuzione non supera i mille agenti complessivi.

Se un workflow pianifica più di 25 agenti, o supera la stima di 1,5 milioni di token, compare l'avviso `Large workflow`. Con Ultracode acceso l'avviso non c'è, perché attivandolo hai già accettato le esecuzioni grandi.

Un workflow **consuma molti più token** della stessa richiesta in una conversazione normale, perché fa lavorare molti agenti insieme. Conviene quando il problema è grande davvero: l'audit di un intero monorepo, una migrazione su centinaia di file, una ricerca che non entra in una sola finestra di contesto. Per una modifica mirata basta il main agent, con un eventuale subagent.

Accendi Ultracode per una sessione di lavoro su larga scala e spegnilo subito dopo. In abbonamento ogni richiesta attinge ai limiti di sessione e settimanali, che così finiscono prima. Prima di lanciare un workflow su tutto il repository, provalo su una sola cartella. Poi guarda in `/workflows` quanti token spende ciascun agente.

### 15.12 Dare un obiettivo verificabile: `/goal`

Con **`/goal`** non dici a Claude *cosa fare*, ma *quando ha finito*. Fissi una condizione di completamento e Claude continua a lavorare, turno dopo turno, finché non è soddisfatta.

Dopo ogni turno un **valutatore**, un modello piccolo e veloce (di norma Haiku), dà uno di tre verdetti:

- *non ancora*: Claude prosegue e usa la motivazione come guida per il turno successivo;
- *raggiunto*: l'obiettivo si chiude;
- *impossibile*: la condizione non potrà mai essere soddisfatta. L'obiettivo si chiude e la motivazione resta nel transcript.

Puoi annullarlo in ogni momento con `/goal clear`. Un esempio:

```
/goal tutti i test in test/auth passano e il lint è pulito
```

Funziona bene con il lavoro basato sui test: scrivi un test che fallisce, poi dai come obiettivo farlo passare. Tieni presenti quattro regole:

- **Lunghezza**: la condizione può arrivare a 8.000 caratteri (4.000 prima della v2.1.354).
- **Limite di turni**: per i task aperti aggiungi una clausola come «fermati dopo N turni».
- **Prove visibili**: il valutatore giudica solo ciò che Claude mostra nella conversazione. Non esegue comandi per conto proprio.
- **Permessi**: `/goal` non cambia la modalità in uso. Perché i turni proseguano senza di te serve l'auto mode, altrimenti Claude si ferma a chiedere.

Se un turno va in **errore**, dipende dal tipo. L'obiettivo si chiude con un avviso se devi intervenire tu: autenticazione, credito esaurito, modello non disponibile, contesto che la compattazione non riesce a liberare. Con gli altri errori resta attivo. Nelle sessioni interattive Claude Code ritenta da solo fino a tre volte dopo un sovraccarico o una connessione caduta. Davanti a un limite di utilizzo, invece, mette l'obiettivo in pausa.

Se un subagent o un comando in background sono ancora in corso, la valutazione slitta. Dopo 30 minuti di attesa scatta un *check-in*: Claude controlla i task in esecuzione e ferma quelli bloccati. L'intervallo si regola con `CLAUDE_CODE_GOAL_CHECKIN_MINUTES`. Il valore `0` disattiva sia i check-in sia i tentativi automatici.

`/goal` si combina bene con i modelli adatti al lavoro autonomo lungo, come Fable 5.2. È la forma più semplice di quello che la [sezione 1.7](01-cosè-claude-code.md#17-dal-prompt-engineering-al-graph-engineering) chiama *loop engineering*. Non guidi ogni turno: progetti la condizione di arrivo, la verifica che la dimostra e il limite che ferma il ciclo. I workflow dinamici aggiungono il lavoro in parallelo. I loop programmati e le sessioni in background della prossima sezione portano il ciclo fuori dalla sessione aperta. Se la condizione è vaga, il ciclo gira a lungo e consuma molto senza arrivare a un risultato.

### 15.13 Oltre il terminale: sessioni parallele, programmate e remote

Fin qui il libro ha dato per scontata una sessione aperta in un terminale, con te davanti. Claude Code però lavora anche in altri modi: più sessioni in parallelo, prompt ripetuti a intervalli, esecuzioni programmate nel cloud, sessioni locali guidate dal telefono.

Ogni sessione in più consuma i limiti dell'abbonamento come una sessione interattiva. E più autonomia lasci, più conta quello che hai deciso prima: prompt, permessi, condizione di arrivo. I dati che seguono sono quelli della documentazione al 22 dicembre 2026. Diverse di queste funzioni sono ancora in research preview.

#### Sessioni parallele: worktree e agent view

*In breve: più sessioni sulla stessa macchina, ciascuna in un worktree isolato, con l'agent view per sorvegliarle da un solo terminale.*

Due sessioni sullo stesso repository possono sovrascriversi le modifiche a vicenda. Per evitarlo c'è `claude -w <nome>` (forma lunga `--worktree`), che avvia Claude in un **git worktree** isolato sotto `.claude/worktrees/<nome>`. È un checkout separato, su un proprio branch; serve almeno un commit nel repository. Due terminali con due nomi diversi danno due sessioni che non si toccano.

Per non tenere aperti dieci terminali c'è l'**agent view** (in research preview), che si apre con `claude agents`. Mostra tutte le sessioni in background, divise fra quelle che lavorano, quelle che aspettano una risposta e quelle concluse. Ogni prompt digitato lì avvia una nuova sessione. Con la barra spaziatrice vedi l'ultimo output e rispondi senza entrare, con `Enter` apri la conversazione completa.

Una sessione può andare in background in tre modi:

- dalla shell, `claude --bg "<prompt>"` la avvia direttamente lì;
- dentro una sessione, `/background` (alias `/bg`) la sposta e libera il terminale;
- `/fork` ne manda in background una copia.

Prima di modificare file, una sessione avviata in background (dall'agent view, con `--bg` o con `/fork`) si sposta da sé in un worktree proprio. Quella spostata con `/background`, invece, continua a modificare i file dove già lavorava. In un repository senza commit, poi, tutte modificano direttamente la cartella. Le sessioni sopravvivono alla chiusura del terminale e alla sospensione del computer, ma si fermano allo spegnimento.

**Committa prima di eliminare una sessione**: il suo worktree viene cancellato con lei, comprese le modifiche non committate. E tieni d'occhio la quota: dieci sessioni in parallelo la consumano circa dieci volte più in fretta di una. Di solito oltre tre o quattro sessioni non riesci più a rivedere tutto quello che producono.

#### Ripetere un prompt: `/loop`

*In breve: lo stesso prompt ripetuto a intervalli finché la sessione resta aperta.*

`/loop` è una skill bundled che ripete un prompt finché la sessione resta aperta. Per esempio, `/loop 5m controlla se il deploy è finito` lo esegue ogni cinque minuti.

- **Senza intervallo**, è Claude a scegliere ogni volta un'attesa fra un minuto e un'ora. Il loop finisce quando un turno termina senza programmare il successivo.
- **Senza prompt**, esegue una manutenzione predefinita: prosegue il lavoro in sospeso, cura la pull request del branch, fa pulizia. Puoi sostituirla con un file `.claude/loop.md`.

È adatto a sorvegliare una build o una review per qualche ora. Si ferma con la sessione, e i task ricorrenti scadono comunque dopo 30 giorni (7 prima della v2.1.330). Se il prompt lancia una skill che dichiara `allowed-tools` o hook, Claude chiede il permesso. Per evitarlo aggiungi `Skill(nome)` a `permissions.allow`.

La differenza con `/goal` è in ciò che fa partire il turno successivo. `/goal` riparte appena il precedente finisce e si ferma a condizione soddisfatta, `/loop` riparte allo scadere di un intervallo.

#### Portare avanti una pull request: `/ship` e `/steward`

*In breve: Claude apre la pull request, la rivede e corregge CI e commenti; il merge lo fai tu.*

`/ship` è una skill bundled da lanciare quando la modifica è finita. Committa, fa il push, apre la pull request se manca e la rivede con `/code-review`. Poi la **sorveglia** finché la sessione resta aperta: corregge i controlli falliti, risolve i conflitti e risponde ai commenti dei revisori. `/steward` salta la review iniziale e sorveglia una pull request già aperta.

Funzionano su GitHub, GitLab, Bitbucket e Azure DevOps. Su GitHub serve la CLI `gh` con l'accesso già fatto. Perché procedano senza di te servono l'auto mode e il computer acceso. La sorveglianza dura al massimo 7 giorni, finisce se chiudi la sessione e si ferma con `/ship stop`.

Prima di lanciare `/ship` controlla quattro cose:

- **File locali**: può committare tutte le modifiche non committate, compresi i file nuovi. Guarda `git status` e metti da parte con `git stash push -u -- <file>` ciò che non c'entra.
- **Segreti**: li riconosce solo dal nome del file, come `.env`. Una chiave scritta dentro un altro file finisce nel commit.
- **Merge**: Claude ha l'istruzione di non farlo, ma lavora con le tue credenziali. Con l'auto-merge attivo la pull request può essere unita appena i controlli passano. Disattivalo e proteggi il branch di destinazione.
- **Fiducia**: durante la sorveglianza può girare sul tuo computer il codice di chi scrive sul tuo branch o su quello di destinazione. Usa i due comandi solo se ti fidi di tutte queste persone.

#### Lavoro programmato: cloud scheduled task e task del Desktop

*In breve: esecuzioni pianificate senza una sessione aperta, nel cloud con i cloud scheduled task o in locale con i task del Desktop.*

Per un'esecuzione che non dipende da una sessione aperta le strade sono due.

I **cloud scheduled task**, che prima si chiamavano routine, sono configurazioni salvate con prompt, repository e connettori. Girano sull'infrastruttura cloud di Anthropic, anche a portatile chiuso. Sono in research preview sui piani Pro, Max, Ultra, Team ed Enterprise. Si creano su claude.ai/code/routines, dall'app Desktop o dalla CLI con `/schedule` (alias `/routines`), per esempio `/schedule daily PR review at 9am`. Partono a orario, con un intervallo minimo di un'ora, oppure via API e da eventi GitHub.

Lavorano in autonomia, di norma in auto mode, su un clone fresco del repository e non sui tuoi file locali. Se un'azione richiede comunque un permesso, l'esecuzione aspetta che tu risponda dalla sua pagina. **Tutto ciò che fanno appare a tuo nome**: commit, pull request, messaggi sui connettori. Dai loro solo i repository e i connettori necessari.

I **task programmati del Desktop** sono l'alternativa locale. Hanno accesso ai tuoi file e ai tuoi strumenti, ma partono solo con l'app aperta e il computer sveglio. Al risveglio Desktop recupera una sola esecuzione mancata degli ultimi sette giorni. Un task delle nove può quindi partire alle ventitré, e il prompt deve prevederlo.

#### Pilotare da remoto: Remote Control

*In breve: una sessione che gira sulla tua macchina, seguita e guidata dal telefono o dal browser.*

Remote Control collega claude.ai/code o l'app mobile di Claude a una sessione che **continua a girare sulla tua macchina**. File system, server MCP e configurazione restano locali. Il telefono o il browser mostrano la sessione e le mandano i tuoi messaggi.

Si avvia in tre modi:

- `claude remote-control`, in modalità server;
- `claude --remote-control`, per una sessione interattiva che usi anche dal terminale;
- `/remote-control`, dentro una sessione esistente. `/remote-control off` la scollega e `/rename` le dà un nome.

Il processo locale fa solo richieste HTTPS in uscita e non apre porte in ingresso. Il computer deve restare acceso, con il processo `claude` in esecuzione. Serve un **abbonamento**: le API key non sono supportate. Non funziona con Amazon Bedrock, Google Cloud Agent Platform o Microsoft Foundry, né dietro un gateway.

#### Sessioni cloud

*In breve: una sessione su una macchina virtuale di Anthropic, che lavora su un clone del repository anche a portatile chiuso.*

Una sessione cloud gira su una macchina virtuale gestita da Anthropic. La avvii da claude.ai/code (Claude Code on the web), dalla scheda Code dell'app mobile o dal Desktop, scegliendo **Cloud** al posto di Local. Dal terminale il comando è `claude --cloud "<task>"`; il vecchio `--remote` è un alias deprecato.

La macchina clona il **remote GitHub** al branch corrente, non il tuo checkout: prima fai il push dei commit locali. In alcuni casi, per esempio se il repository non ha un remote, `claude --cloud` carica invece una copia del repository locale. Per clonare da un remote e aprire pull request serve GitHub.

Per portare nel terminale la conversazione e il branch di una sessione cloud usa `claude --teleport`, o `/teleport` dentro una sessione. Dal terminale il contrario non è possibile: una sessione locale già avviata non si può spedire nel cloud. Le sessioni cloud condividono i limiti di utilizzo con il resto dell'account.

#### App Desktop e Agent SDK

*In breve: un'interfaccia grafica per gli stessi meccanismi e una libreria per portare il ciclo agentico dentro un'applicazione tua.*

L'**app Desktop** (macOS e Windows, Linux in beta) ha una scheda Code con sessioni parallele isolate e revisione visuale dei diff. Mostra anche l'anteprima dell'applicazione in esecuzione e lo stato delle pull request. Sceglila se preferisci un'interfaccia grafica: i meccanismi sono quelli descritti sopra.

L'**Agent SDK** è una libreria Python e TypeScript con lo stesso ciclo agentico di Claude Code: tool, permessi, sessioni e hook. Serve quando l'agente deve vivere dentro un'applicazione tua. Per i prodotti destinati ad altri, salvo approvazione, Anthropic richiede l'autenticazione con API key e non con il login di claude.ai.

Parti dalla sessione interattiva. Passa a una modalità più autonoma solo quando il task è ripetitivo, verificabile e ha una condizione di arrivo chiara. Se non sapresti scrivere il `/goal` di un lavoro, quel lavoro non è pronto per girare di notte nel cloud. La tabella mette a confronto le modalità.

| Modalità | Dove gira | Quando usarla | Limiti principali |
|-----|-----|------|--------|
| `claude -w` | Tua macchina, worktree | Due o tre task paralleli seguiti da te | Un terminale per sessione |
| Agent view (`claude agents`, `--bg`) | Tua macchina, in background | Più task indipendenti da sorvegliare | Research preview; si ferma allo spegnimento; quota moltiplicata |
| `/loop` | Sessione aperta | Polling di build, deploy, PR | Si ferma con la sessione; scade dopo 30 giorni |
| `/ship`, `/steward` | Sessione aperta | Portare una pull request fino al merge | Committa le modifiche locali; usa le tue credenziali; massimo 7 giorni |
| Task del Desktop | Tua macchina, app aperta | Lavoro ricorrente su file locali | Computer sveglio; recupera una sola esecuzione |
| Cloud scheduled task (`/schedule`) | Cloud Anthropic | Lavoro ricorrente o su eventi, senza di te | Research preview; clone fresco; agisce a tuo nome |
| Remote Control | Tua macchina | Seguire dal telefono una sessione locale | Solo abbonamento; computer acceso |
| Sessione cloud (`--cloud`) | Cloud Anthropic | Task lunghi da lanciare e riprendere altrove | GitHub per clonare e aprire pull request; consuma i limiti dell'account |
| Agent SDK | Tuo processo | Agenti dentro un'applicazione tua | Codice da scrivere e mantenere; con l'abbonamento consuma i limiti del piano (vedi Allegato A, voce Agent SDK) |

---

> ← [14. Plugin: pacchetti distribuibili](14-plugin.md) | [Indice](README.md) | [16. Gli harness: Claude Code e gli altri agenti di coding](16-harness.md) →
