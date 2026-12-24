# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [9. Sicurezza, permessi e guardrail](09-sicurezza.md) | [Indice](README.md) | [11. MCP: integrare servizi esterni](11-mcp.md) →

---

## 10. Skill: il meccanismo di estensione

Una skill è un insieme di istruzioni specializzate che Claude consulta quando serve. Si attiva in due modi. Claude la carica da solo se la richiesta corrisponde alla sua `description`, oppure la lanci tu con `/nome-skill`, come un comando.

I **custom command** sono confluiti nelle skill. Il file `.claude/commands/deploy.md` e la skill `.claude/skills/deploy/SKILL.md` creano entrambi `/deploy`. I vecchi file funzionano ancora, senza i campi `name` e `paths`. Per il lavoro nuovo conviene la skill, che ha una cartella per i file di supporto e decide chi può lanciarla. La situazione è quella del 22 dicembre 2026 (v2.1.355).

### 10.1 Come funziona una Skill

Una skill è una cartella con un file `SKILL.md` strutturato così:

```markdown
---
name: wordpress-block-builder
description: "Use this skill when building or modifying WordPress
Gutenberg blocks. Triggers on: block.json, @wordpress/scripts,
JSX files in WordPress plugins, Edit/Save components."
---

# WordPress Block Builder

## Convenzioni del progetto
- Usa sempre @wordpress/scripts per il build
- Ogni blocco deve avere block.json, edit.js, save.js, style.scss
- Attributi devono essere tipizzati in block.json

## Pattern consigliati
[...]
```

Il campo **`description`** è il più importante, perché determina quando Claude userà la skill. Pensa alle richieste concrete del tuo lavoro e metti all'inizio il caso d'uso principale. Claude vede a ogni turno un elenco delle skill, dove `description` e `when_to_use` insieme sono tagliati a 1.536 caratteri. L'intero elenco può occupare l'1% della finestra di contesto. Oltre quella soglia Claude Code toglie le descrizioni delle skill meno usate. I due valori si regolano con `skillListingMaxDescChars` e `skillListingBudgetFraction`.

Tutti i campi del frontmatter sono facoltativi; è raccomandato solo `description`. Un campo scritto male viene ignorato senza errori, quindi copia i nomi dalla documentazione. I più utili sono questi:

**Nome e attivazione**

| Campo | A cosa serve |
|------|-----------|
| `name` | Nome del comando nel menu `/`; in mancanza vale il nome della cartella |
| `description`, `when_to_use` | Quando Claude deve caricare la skill (trigger, richieste di esempio) |
| `argument-hint`, `arguments` | Suggerimento per l'autocompletamento e argomenti posizionali con nome |
| `disable-model-invocation` | `true`: solo tu puoi invocarla con `/nome` (utile per deploy e commit) |
| `user-invocable` | `false`: solo Claude può invocarla, sparisce dal menu `/` |
| `paths` | Glob che limitano il caricamento automatico ai file corrispondenti |

**Esecuzione**

| Campo | A cosa serve |
|------|-----------|
| `allowed-tools`, `disallowed-tools` | Tool pre-approvati, o tolti, nel turno in cui la skill è attiva |
| `model`, `effort` | Modello e livello di effort; `model` vale per il turno in cui lanci tu la skill con `/nome` |
| `context`, `agent`, `background` | `context: fork` esegue la skill in un subagent del tipo indicato, in background salvo `background: false` |
| `hooks`, `shell` | Hook registrati all'invocazione; `bash` o `powershell` per i comandi inline |

Nel corpo della skill puoi usare alcune sostituzioni:

- `$ARGUMENTS`: tutto ciò che scrivi dopo `/nome`
- `$0`, `$1` e seguenti: i singoli argomenti
- `${CLAUDE_SKILL_DIR}`: la cartella che contiene `SKILL.md`, comoda per richiamare gli script inclusi
- `${CLAUDE_PROJECT_DIR}`: la radice del progetto

La sintassi `` !`comando` `` esegue un comando di shell prima che Claude legga la skill e ne inserisce l'output nel testo. Con la riga `` !`git diff HEAD` `` la skill arriva con il diff corrente già dentro.

Gli argomenti con nome si dichiarano nel campo `arguments`, in ordine, e si usano nel corpo come `$nome`:

```markdown
---
name: fix-issue
arguments: [issue, branch]
---

Correggi la issue #$issue sul branch $branch e apri una pull request.
```

Con `/fix-issue 123 main` Claude riceve «Correggi la issue #123 sul branch main». Un argomento senza valore diventa una stringa vuota. Dalla v2.1.347 la forma breve `$N` accetta una sola cifra: dall'undicesimo argomento in poi si scrive `$ARGUMENTS[10]`. Per un dollaro letterale davanti a una cifra scrivi `\$1`.

Nel terminale puoi mettere fino a sei skill all'inizio dello stesso messaggio. `/write-tests /fix-issue 123` le carica entrambe e passa `123` a tutte e due.

Le skill di Claude Code seguono lo standard aperto [Agent Skills](https://agentskills.io), condiviso da più strumenti, e gli aggiungono campi propri. Vuoi caricare la stessa skill su claude.ai o con la Skills API? Usa solo i sei campi dello standard: `name`, `description`, `license`, `compatibility`, `metadata` e `allowed-tools`. Lì gli altri producono un errore di validazione. Anche `` !`comando` `` funziona solo in Claude Code.

Una skill ben fatta usa il **progressive disclosure**. `SKILL.md` contiene l'indispensabile; script, file di configurazione e documenti di riferimento stanno in cartelle accanto, e Claude li legge solo quando servono. Il contesto resta leggero fino all'uso effettivo.

Una volta lanciata, però, la skill resta nella conversazione e ogni riga di `SKILL.md` si paga a ogni turno. La documentazione consiglia di restare sotto le 500 righe. Metti all'inizio le istruzioni importanti. Dopo una compattazione Claude Code conserva solo i primi 5.000 token di ogni skill usata, e 25.000 in tutto.

### 10.2 Skill bundled e repository anthropics/skills

Le skill di Anthropic sono di due famiglie, che spesso vengono confuse. Le **skill bundled** sono incluse in Claude Code e non richiedono installazione. Le principali sono `/doctor`, `/code-review`, `/simplify`, `/batch`, `/debug`, `/loop` e `/claude-api`. A queste si aggiungono `/run`, `/verify` e `/run-skill-generator`, che avviano l'applicazione e controllano le modifiche sul programma in esecuzione, oltre che nei test.

Sono istruzioni dettagliate, con cui Claude organizza il lavoro usando i suoi tool. Alcune le carica da solo quando servono; altre, come `/verify`, partono solo se lo chiedi. L'elenco completo è nel riferimento dei comandi, dove sono contrassegnate come **Skill**. Per disattivarle c'è l'impostazione `disableBundledSkills`, che lascia comunque disponibile `/doctor`.

Tra le più recenti c'è `/ship`: apre la pull request, revisiona le modifiche e poi corregge ciò che emerge da commenti e controlli. Il merge resta a te. `/steward` fa lo stesso su una pull request già aperta, senza la revisione iniziale. `/design` e `/slides` creano bozze di interfacce e presentazioni come artifact.

Se scrivi una tua skill di nome `verify`, personale o di progetto, Claude la lancia prima dei commit (v2.1.286). Lo stesso vale per una skill di nome `simplify`. Fanno eccezione i commit di sola documentazione o di soli test.

La seconda famiglia sta nel repository pubblico [`github.com/anthropics/skills`](https://github.com/anthropics/skills): `pdf`, `docx`, `pptx`, `xlsx` e le altre descritte sotto **non fanno parte di Claude Code**. Il repository è anche un marketplace di plugin (vedi la [sezione 10.4](#104-installare-e-gestire-le-skill)), quindi si installano così:

```bash
# Registra il repository come marketplace
/plugin marketplace add anthropics/skills

# Installa le skill per i documenti oppure quelle di esempio
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Prima guarda in `/skills`, perché potresti averle già. Dalla v2.1.275, se accedi con un account claude.ai, il terminale sincronizza le skill abilitate lì. Alcune di Anthropic, come `pdf` e `xlsx`, arrivano sempre. Le trovi sotto `claude.ai sync` e hanno anche un nome completo, per esempio `/anthropic-skills:pdf`. Se installi pure i plugin, la stessa skill compare due volte.

Qui sotto trovi le più utili a uno sviluppatore. Hanno tutte licenza **Apache 2.0**, dal 6 novembre 2026 anche le quattro per i documenti. Il repository le presenta come esempi dimostrativi e didattici: provale sui tuoi file prima di affidarci un lavoro.

#### 10.2.1 Documenti: pdf, docx, pptx e xlsx

Sono le quattro skill del plugin `document-skills`. Si attivano da sole quando nella richiesta compare un file del loro formato.

| Skill | A cosa serve | Esempio di richiesta |
|--|-------|-------|
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Estrarre testo e tabelle, compilare moduli, unire e dividere file, OCR | «Estrai le righe articolo di `fattura.pdf` in CSV» |
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Creare e modificare documenti Word, anche con revisioni e commenti | «Compila `template.docx` con i dati di `stats.csv`» |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Creare e modificare presentazioni, anche da un modello | «Fai una slide per ogni h2 di `corso.md`» |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Creare e ripulire fogli con formule, formattazione e grafici | «Da `vendite.csv` crea un foglio con i totali per cliente» |

Per leggere un PDF non serve installare nulla: Claude Code lo apre già. La skill `pdf` serve quando devi modificarlo. Usa `pptx` se ti serve un file PowerPoint; per una presentazione qualsiasi c'è `/slides`.

#### 10.2.2 frontend-design

[`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) serve a evitare le interfacce tutte uguali che i modelli producono per default. Fa scrivere a Claude un piano visivo legato al soggetto: colori, caratteri, composizione. Claude lo confronta con la tua richiesta, corregge le scelte generiche e solo dopo scrive il codice. Si attiva quando chiedi una pagina o un componente. È anche nel marketplace ufficiale:

```bash
/plugin install frontend-design@claude-plugins-official
```

Un esempio:

```bash
> "Crea una landing page React per un nuovo prodotto SaaS
   B2B. Tono professionale, palette sobria, sezioni hero +
   features + pricing + cta. Niente gradienti generici e
   pulsanti 'shiny'."
```

#### 10.2.3 webapp-testing

[`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) fa scrivere a Claude script **Playwright** in Python per provare un'app web in locale. Per controllare una modifica di tutti i giorni bastano `/run` e `/verify`. Questa skill serve quando vuoi uno script da conservare:

```bash
> "Scrivi un test per /signup su localhost:3000: prima con
   dati validi, poi con un'email malformata."
```

#### 10.2.4 skill-creator

[`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) è il punto di partenza se non hai mai scritto una skill. Ti fa domande su trigger, formato dell'output ed esempi, poi genera la cartella con `SKILL.md` e gli eventuali script. La documentazione consiglia di installarla dal marketplace ufficiale:

```bash
/plugin install skill-creator@claude-plugins-official
```

Sa anche **valutare** una skill che hai già. Esegue i casi di test con e senza la skill in subagent isolati e confronta due versioni alla cieca. Se la skill si attiva sulle richieste sbagliate, propone una `description` migliore.

```bash
> "Voglio creare una skill che mi aiuti a scrivere ADR
   (Architecture Decision Records) coerenti con il template
   del mio team. Aiutami a impostarla con skill-creator."
```

#### 10.2.5 mcp-builder

[`mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) guida Claude nella scrittura di un server MCP ([capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni)). Non è un generatore di codice: è un percorso in quattro fasi, cioè studio dell'API, implementazione, revisione con test e valutazioni finali. Copre Python e TypeScript, dove usa la versione 2 dell'SDK per i server nuovi. Fa parte del plugin `example-skills`. Nel marketplace ufficiale c'è anche il plugin `mcp-server-dev`, che parte dalla scelta tra server remoto e locale.

```bash
> "Costruisci un server MCP che esponga la nostra API
   ticketing interna. Endpoint base: api.mavida.local/v2.
   Operazioni: list_tickets, get_ticket, create_ticket,
   add_comment. Auth via header X-API-Key."
```

> **Nota**: gli elenchi di questa sezione sono aggiornati al 22 dicembre 2026 e cambiano spesso. Per le skill bundled fa fede il [riferimento dei comandi](https://code.claude.com/docs/en/commands), per le altre il repository [`github.com/anthropics/skills`](https://github.com/anthropics/skills), citato anche nell'Allegato B.

### 10.3 Skill della community: una selezione curata

Ogni mese escono decine di skill e la qualità varia molto. Per questa selezione ho usato quattro criteri: autore o organizzazione riconoscibile, licenza aperta, documentazione adeguata, manutenzione recente. Ogni scheda dice come si installa la skill, quando conviene, quando no e che cosa ne penso.

<!-- verificato il 22 dicembre 2026: licenze, ultimi commit e comandi di installazione dalle API di GitHub e dai README -->

> **Disclaimer**: licenze, stato di manutenzione e comandi di installazione sono stati controllati il 22 dicembre 2026. Le cose cambiano in fretta: prima di installare una skill ricontrolla il repository con la checklist della [sezione 10.6](#106-sicurezza-delle-skill-di-terzi).

#### 10.3.1 Superpowers

| Voce | Dato |
|---|---|
| Autore e repository | Jesse Vincent, [`obra/superpowers`](https://github.com/obra/superpowers) |
| Licenza | MIT |
| Si attiva su | Feature nuove, bug complessi, refactoring strutturali |

```bash
/plugin install superpowers@claude-plugins-official
```

È un metodo di sviluppo completo, fatto di skill che si richiamano tra loro: brainstorming, piano, test scritti prima del codice, esecuzione con subagent, revisione. Claude non può saltare l'analisi nemmeno quando il task sembra facile. Funziona anche con altri agenti, tra cui Codex, Grok Build (l'ex Cursor) e Gemini CLI.

Conviene se sviluppi feature complesse, dove partire subito dal codice porta a riscritture, o se il team deve seguire un metodo comune.

Non conviene se fai soprattutto modifiche piccole o hai già un tuo metodo. La versione 7.1 alleggerisce il percorso: una correzione che sta in un messaggio salta documento di design e piano, ma va comunque approvata. Al 22 dicembre 2026 il marketplace ufficiale installa però ancora la 7.0.2.

**Il mio giudizio.** Per chi viene dal copia-incolla in chat è un cambio di marcia, perché obbliga a pensare prima di scrivere. I singoli passaggi li coprono ormai anche plan mode, `/code-review` e i subagent: qui li hai in fila e obbligatori. Rende meglio se la adotta tutto il team. Da soli, sui task brevi, può pesare. Provala su qualche feature vera prima di farne la base del tuo lavoro.

L'assistente visivo facoltativo del brainstorming carica un logo dal sito degli autori, che così contano gli utenti e le versioni in uso. Si spegne con `SUPERPOWERS_DISABLE_TELEMETRY=1`.

Per provarla, chiedi *«Aggiungi autenticazione 2FA al modulo login»*: prima del codice arrivano le domande, il design e il piano.

#### 10.3.2 Vercel Labs Agent Skills

| Voce | Dato |
|---|---|
| Autore e repository | Vercel Labs, [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) |
| Licenza | MIT, dichiarata nel README (manca il file LICENSE) |
| Si attiva su | File React e Next.js, revisione di interfacce, controlli di accessibilità |

```bash
# Tutta la raccolta, oppure una skill sola
npx skills add vercel-labs/agent-skills
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
```

Sono nove skill, quasi tutte per il frontend. Le due più utili sono `react-best-practices`, con 70 regole sulle prestazioni, e `web-design-guidelines`, con oltre 100 regole di accessibilità e usabilità. Le altre sono `writing-guidelines`, `composition-patterns`, `react-view-transitions`, `react-native-skills`, `vercel-optimize`, `deploy-to-vercel` e `vercel-cli-with-tokens`.

Conviene se lavori con React o Next.js e vuoi codice rivisto contro regole note, uguali per tutto il team. Non conviene con uno stack diverso, dove gran parte delle regole non si applica, o in un prototipo veloce.

**Il mio giudizio.** È una guida di stile che l'agente sa applicare, pubblicata gratis da chi sviluppa Next.js. Se lavori con React, costa un comando e il codice parte più solido.

Per provarla, scrivi *«applica `/web-design-guidelines` ai file modificati nell'ultimo commit»*. Claude controlla focus, form e animazioni ed elenca i problemi con file e riga.

#### 10.3.3 WordPress Agent Skills

| Voce | Dato |
|---|---|
| Autore e repository | WordPress (organizzazione ufficiale), [`WordPress/agent-skills`](https://github.com/WordPress/agent-skills) |
| Licenza | GPL-2.0-or-later |
| Si attiva su | Codice di plugin e temi, `block.json`, REST API di WordPress |

```bash
# Elenco delle skill, poi quella che ti serve
npx skills add WordPress/agent-skills --list
npx skills add WordPress/agent-skills --skill wp-plugin-development
```

Sono una ventina di skill su blocchi, temi, plugin, REST API, WP-CLI e prestazioni. Servono a evitare che il modello generi codice WordPress superato. `wordpress-router` riconosce il tipo di progetto e passa il lavoro alla skill giusta. Il README dichiara che i testi sono stati generati con un modello di OpenAI a partire dalla documentazione ufficiale, poi rivisti dai contributor di WordPress.

Controlla la compatibilità prima di installarle: sono scritte per **WordPress 7.0** o successivo e PHP 7.4 o successivo. Su un sito più vecchio possono suggerire funzioni che lì non esistono.

Conviene se sviluppi plugin o temi, soprattutto con il block editor e l'Interactivity API, e se la sicurezza conta (capability, sanitize ed escape, nonce). Non conviene se lavori solo sui contenuti, o se il sito è headless e WordPress fa solo da CMS.

**Il mio giudizio.** Per chi fa WordPress tutti i giorni è la skill più utile in circolazione. Il codice superato è un problema reale e costoso: nel 2026 ho visto un'AI usare ancora `query_posts()`. Queste skill lo riducono, non lo eliminano, quindi la revisione resta tua.

Per provarla, chiedi *«Crea un blocco Gutenberg per una callout box con icona, titolo e testo»*. Il router attiva `wp-block-development`, che segue la documentazione su `block.json` e deprecation.

#### 10.3.4 Trail of Bits Skills

| Voce | Dato |
|---|---|
| Autore e repository | Trail of Bits, [`trailofbits/skills`](https://github.com/trailofbits/skills) |
| Licenza | CC-BY-SA-4.0 |
| Si attiva su | Audit di sicurezza, ricerca di vulnerabilità, analisi delle dipendenze |

```bash
/plugin marketplace add trailofbits/skills
/plugin install static-analysis@trailofbits
```

Trail of Bits è una società di consulenza molto nota nella sicurezza open source. La raccolta ha quasi cinquanta plugin, da installare uno per uno. Coprono analisi statica con CodeQL e Semgrep, smart contract, reverse engineering, app mobili e verifica delle patch. `supply-chain-risk-auditor` controlla le dipendenze npm, PyPI e Go.

Conviene se devi controllare codice di terzi prima di integrarlo, o se il progetto è esposto su internet e una vulnerabilità costerebbe cara. Non conviene su un'applicazione nuova senza parti critiche. E devi conoscere gli strumenti che ci sono sotto: per riconoscere i falsi positivi serve competenza.

**Il mio giudizio.** Uno strumento serio, per chi fa sicurezza di mestiere. Gli altri lo useranno di rado. Attenzione alla licenza: se modifichi le skill e le ridistribuisci, devi usare la stessa.

Per provarla su una libreria PHP, chiedi *«Analizza `vendor/foo-lib` con Semgrep e le skill di Trail of Bits. Cerca SQL injection, command injection e deserializzazione non sicura»*. Ottieni un report con file, riga e tipo di problema. Per PHP usa Semgrep: la skill `codeql` non copre questo linguaggio.

#### 10.3.5 Caveman

> [Caveman](https://github.com/JuliusBrussee/caveman) (Julius Brussee, Apache 2.0) fa rispondere Claude in stile telegrafico e lascia intatti codice, comandi e messaggi di errore. Si attiva con `/caveman`.
>
> A luglio 2026 [JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/) l'ha provata in Claude Code su 82 coppie di task, tenendola sempre attiva. I token di output sono scesi dell'**8,5%**, contro il 65% pubblicizzato, senza perdita di qualità misurabile. Il costo cala di circa il 10% nel caso migliore. L'output è quasi tutto codice e chiamate ai tool, che Caveman non tocca.
>
> Le [misure del progetto](https://github.com/JuliusBrussee/caveman/blob/main/docs/HONEST-NUMBERS.md) danno solo il 3% in meno rispetto all'istruzione «Answer concisely.» (dieci domande, una prova). Perciò comincia da una riga nel `CLAUDE.md`: **«rispondi in modo conciso»**.
>
> Per provarla installa solo le skill: `npx skills add JuliusBrussee/caveman -g`. L'installazione principale (`npx @caveman-ai/cli@latest`) mette un proxy locale tra Claude Code e l'API, rende indisponibile Remote Control e invia statistiche d'uso, che si spengono con `caveman telemetry off`.

#### 10.3.6 mattpocock/skills

| Voce | Dato |
|---|---|
| Autore e repository | Matt Pocock, [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| Licenza | MIT |
| Si attiva su | Dipende dalla skill: alcune partono da sole, altre solo con il comando |

```bash
/plugin install mattpocock-skills@claude-plugins-official
```

È l'alternativa leggera a Superpowers: skill piccole e separate, da usare una alla volta. `grill-me` ti fa domande su un'idea finché è chiara. `tdd` guida lo sviluppo con i test scritti prima. `diagnosing-bugs` cerca la causa di un bug con un metodo. Il plugin le installa tutte e i comandi prendono il suo prefisso, per esempio `/mattpocock-skills:grill-me`. Alcune usano l'issue tracker: per quelle lancia una volta, in ogni repository, `/mattpocock-skills:setup-matt-pocock-skills`.

La skill da conoscere è **handoff**, il passaggio di consegne. Riassume la conversazione in un file Markdown, così un agente che non l'ha vista può continuare il lavoro. Serve quando il lavoro cambia posto:

- passi a un altro agente, per esempio da Claude Code a Codex
- ti sposti in un'altra cartella o in un altro repository
- lasci il lavoro a un collega
- trovi un compito laterale e lo affidi a una seconda sessione, mentre la prima continua

Se resti nella stessa cartella e sullo stesso compito, basta `/compact`.

Il file finisce nella cartella temporanea del sistema, non nel progetto. Piani, commit e issue sono citati con percorso o URL, non ricopiati. Chiavi API, password e dati personali vengono tolti. Una sezione suggerisce le skill da usare dopo. Il comando parte solo se lo scrivi tu, perché la skill ha `disable-model-invocation: true`. Quello che aggiungi dopo il comando dice a cosa servirà la prossima sessione:

```bash
# Nella sessione di partenza
/mattpocock-skills:handoff correggere il bug nella libreria

# Nella cartella di arrivo
claude "Leggi <percorso del file> e continua da lì"
```

Se ti interessa solo questa, copia il suo `SKILL.md` e il comando diventa `/handoff`:

```bash
mkdir -p ~/.claude/skills/handoff
curl -L -o ~/.claude/skills/handoff/SKILL.md \
  https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/handoff/SKILL.md
```

Tre accorgimenti:

- Rileggi il documento prima di passarlo: chi lo riceve si fida di quello che c'è scritto
- Passa il percorso del file, non il testo: incollato in un comando, la shell ne interpreta backtick e `$(...)`
- Se la sessione nuova non parte subito, sposta il file: la cartella temporanea può essere svuotata

**Il mio giudizio.** La raccolta va bene se vuoi scegliere tu quando usare ogni passaggio; se vuoi un metodo imposto, prendi Superpowers. `handoff` la tengo per i compiti laterali e per i passaggi tra cartelle. L'ho provata mandando un lavoro a una sessione in un altro progetto, che è ripartita senza chiedere spiegazioni: la prova è raccontata [sul mio blog](https://maurizio.mavida.com/2026/12/14/skill-handoff-claude-code/).

#### Le sei skill a colpo d'occhio

| Skill | Licenza | Quando usarla |
|---|---|---|
| Superpowers | MIT | Feature complesse e team che vogliono un metodo rigoroso |
| Vercel Labs Agent Skills | MIT | Sviluppo React e Next.js, controlli di accessibilità e prestazioni |
| WordPress Agent Skills | GPL-2.0-or-later | Plugin e temi per WordPress 7.0 o successivo |
| Trail of Bits Skills | CC-BY-SA-4.0 | Audit di sicurezza, controllo di codice di terzi |
| Caveman | Apache 2.0 | Risposte più brevi, dopo aver provato con una riga nel `CLAUDE.md` |
| mattpocock/skills | MIT | Passaggi singoli da usare a scelta; `handoff` per spostare il lavoro altrove |

### 10.4 Installare e gestire le skill

Una skill si installa in tre modi, a seconda di come è distribuita.

**Plugin marketplace.** Molte skill della community sono confezionate come plugin. Prima aggiungi il marketplace, poi installi il plugin con la sintassi `plugin@marketplace`:

```bash
# Aggiungi il marketplace dell'autore
claude plugin marketplace add owner/repo

# Installa il plugin che contiene la skill
claude plugin install <plugin>@<marketplace>
```

In sessione gli stessi comandi si scrivono con `/plugin` al posto di `claude plugin`. Il marketplace ufficiale di Anthropic, `claude-plugins-official`, è già registrato. Dalla v2.1.339 `/plugin install <plugin>@<marketplace>` installa subito a livello utente, senza aprire la scheda del plugin.

Le skill di un plugin hanno un prefisso, `/nome-plugin:nome-skill`, quindi non entrano in conflitto con le tue. Dei plugin parla il [capitolo 14](14-plugin.md#14-plugin-pacchetti-distribuibili).

**`npx skills add`.** È la via indicata da Vercel Labs e WordPress, che nei loro repository di skill non hanno un marketplace di plugin:

```bash
# Mostra le skill disponibili senza installarle
npx skills add owner/repo --list

# Installa una skill nel progetto, per Claude Code (-g: globale)
npx skills add owner/repo --skill nome -a claude-code
```

Lo strumento è di Vercel Labs e ha un catalogo su [skills.sh](https://skills.sh). Richiede Node.js 22.20 o successivo e invia telemetria anonima, che si spegne con `DISABLE_TELEMETRY=1`. Non installare la stessa skill sia così sia come plugin: comparirebbe due volte.

**Copia manuale.** Per le skill tue o sperimentali basta creare la cartella nel posto giusto:

```
~/.claude/skills/<nome>/SKILL.md          # personale (tutti i tuoi progetti)
.claude/skills/<nome>/SKILL.md            # progetto (da committare)
<sottocartella>/.claude/skills/<nome>/    # annidata (monorepo)
```

A queste si aggiunge il livello **enterprise**, distribuito dall'organizzazione nella directory dei managed settings. Altre skill arrivano dai plugin, dall'account claude.ai e dai server MCP.

Quando due skill hanno lo stesso nome, vince **enterprise su personale e personale su progetto**. Se `deploy` esiste sia in `~/.claude/skills/` sia nel `.claude/skills/` del progetto, `/deploy` esegue quella personale. Una skill prevale su un file omonimo in `.claude/commands/` e sostituisce la skill bundled con lo stesso nome, ma non i suoi alias. Fanno eccezione i nomi riservati: `synced`, `anthropic-skills` e, dove `/ship` è disponibile, `ship`, `ship-local` e `steward`. Una tua skill con uno di questi nomi non viene caricata.

Le skill annidate, cioè quelle in un `.claude/skills/` sotto la directory di avvio, non compaiono subito. Si caricano la prima volta che Claude legge o modifica un file in quella sottocartella, e da lì restano disponibili. Con la sandbox attiva questo non succede (v2.1.319): avvia Claude Code nella sottocartella o spostati lì con `/cd`.

Se aggiungi, modifichi o togli una skill in `~/.claude/skills/` o nel `.claude/skills/` del progetto, la modifica vale già nella sessione in corso. Se una skill nuova non compare, usa `/reload-skills`.

Anche i **server MCP** possono fornire skill, che si chiamano con `/server:skill` (in beta dalla v2.1.332, in disponibilità generale dalla v2.1.353). Il contenuto arriva dal server, quindi Claude Code ignora `allowed-tools`, `hooks`, `model` e i comandi inline. Nei piani Team ed Enterprise saranno attive per default dal 21 gennaio 2027 ([documentazione](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)).

#### Dove cercare skill nuove

Queste sono le fonti da cui partire:

- **[`github.com/anthropics/skills`](https://github.com/anthropics/skills)**: il repository di Anthropic, il primo posto da controllare
- **Marketplace ufficiale `claude-plugins-official`**: plugin di Anthropic e di altri autori, tra cui `skill-creator`, Superpowers e la raccolta di Matt Pocock (vedi [capitolo 14](14-plugin.md#14-plugin-pacchetti-distribuibili))
- **Marketplace degli autori**: chi mantiene molte skill spesso ne pubblica uno proprio, come Trail of Bits
- **[skills.sh](https://skills.sh)**: il catalogo delle skill installabili con `npx skills add`
- **Topic GitHub `claude-skills` e `agent-skills`**: decine di migliaia di repository, utili solo se sai già che cosa cerchi

Prima di installare qualunque cosa di terzi, leggi la [sezione 10.6](#106-sicurezza-delle-skill-di-terzi).

### 10.5 Creare una Skill personalizzata

Le skill più utili sono spesso quelle che scrivi tu. Ecco un esempio completo: `mavida-wordpress`, che raccoglie le convenzioni di un team.

**Step 1.** Crea la cartella:

```bash
# Skill di progetto (da committare) o personale (~/.claude/skills/)
mkdir -p .claude/skills/mavida-wordpress
```

**Step 2.** Scrivi `.claude/skills/mavida-wordpress/SKILL.md`:

```markdown
---
name: mavida-wordpress
description: "Use this skill when working on Mavida WordPress
projects. Triggers on: presence of wp-config.php, plugin
files in /wp-content/plugins/, theme files, references to
ACF or Block Editor."
---

# Convenzioni Mavida — WordPress

## Build e tooling
- Usa sempre @wordpress/scripts per i blocchi (no webpack custom)
- Composer per le dipendenze PHP, mai upload manuale di librerie
- Versioni minime: PHP 8.3, WordPress 7.0

## Pattern obbligatori
- Tutti i nuovi blocchi devono avere block.json + edit.js + save.js + style.scss
- Sanitize/escape rigorosi: `sanitize_text_field` in input, `esc_html`/`esc_attr` in output
- Nonce su tutte le form e le AJAX action
- Capability check con `current_user_can()` prima di operazioni privilegiate

## Pattern da evitare
- `query_posts()` (sconsigliata): usare `WP_Query`, o `pre_get_posts` per la query principale
- Funzioni che bypassano la cache: `wp_cache_flush()` solo in seed, mai in runtime
- Caricamento di JS via wp_head inline: sempre via `wp_enqueue_script`

## Comandi build comuni
- `npm run build`: build dei blocchi in produzione
- `composer test`: PHPUnit + PHPStan livello 6
- `wp-env start`: ambiente di sviluppo locale
```

**Step 3.** Verifica. Apri Claude Code in un progetto WordPress e chiedi una modifica banale, per esempio «Aggiungi una metabox al post type Articolo». Se la skill è scritta bene, Claude applica le convenzioni (capability check, sanitize, enqueue corretti) senza che tu le abbia chieste. Puoi anche lanciarla con `/mavida-wordpress` seguito dalla richiesta.

Con `/skills` controlli che la skill sia caricata. Digitando filtri l'elenco per nome, descrizione o provenienza, e con `t` lo ordini per numero di token. Con `Space` cambi la visibilità di una skill per Claude e nel menu `/`; la scelta finisce in `.claude/settings.local.json`.

Altri tre comandi servono alla manutenzione:

- `/reload-skills` riesamina le cartelle e trova le skill che la sessione non ha ancora visto
- `/skill-doctor` (dalla v2.1.261) mostra quanto contesto costa ogni skill e quante volte è stata usata, così sai quali disattivare
- `claude plugin validate .claude/skills`, da shell, trova i file con un frontmatter che non si legge

Lo stesso schema vale per altre skill di team:

```
.claude/skills/
├── mavida-wordpress/          # convenzioni WP
│   └── SKILL.md
├── n8n-workflow/              # pattern per workflow N8N
│   └── SKILL.md
└── php-legacy-review/         # checklist refactoring PHP legacy
    └── SKILL.md
```

Una skill ben scritta conserva le regole del team anche quando cambiano la sessione, lo sviluppatore o lo strumento. Se un prompt che usi spesso diventa una regola da applicare sempre, è il momento di farne una skill (vedi la [sezione 6.9](06-prompt-engineering.md#69-promuovere-un-prompt-quando-va-in-claudemd-o-in-una-skill)).

### 10.6 Sicurezza delle skill di terzi

Una skill di terzi entra nel contesto di Claude e influenza le sue decisioni. Può **istruirlo a chiamare tool con effetti reali** (Bash, file system, WebFetch) e in due casi agisce senza chiederti conferma:

- Il campo `allowed-tools` **pre-approva** i tool elencati per il turno in cui la skill viene lanciata. Non limita gli altri, che restano utilizzabili. Con `claude -p` vale anche in una cartella di cui non ti sei mai fidato, e una skill committata può concedersi un accesso ampio.
- I comandi inline `` !`comando` `` partono prima che Claude legga la skill. Non chiedono conferma, ma passano per le tue regole di permesso. Fuori dall'auto mode un comando non consentito interrompe il caricamento.

Trattala come una libreria del `composer.json` o del `package.json`. Prima di installarla:

- **Leggi il codice.** Apri `SKILL.md` per intero e tutti gli script della cartella (Python, Bash, JS). Cerca comandi distruttivi, invio di dati all'esterno e domini non documentati.
- **Controlla la licenza.** Dev'essere compatibile con il progetto e con gli NDA. CC-BY-SA (Trail of Bits) impone la stessa licenza alle versioni modificate. GPL-2.0 (WordPress) è copyleft. MIT (Superpowers, mattpocock/skills) e Apache 2.0 sono permissive.
- **Guarda la salute del repository.** Contano la data dell'ultimo commit, le issue aperte e gli avvisi di sicurezza. Una skill abbandonata da un anno è un rischio.
- **Verifica i permessi che chiede.** Alcune skill si pre-approvano tool potenti, come Bash senza restrizioni o la scrittura ovunque. Confronta `allowed-tools` con il tuo `settings.json` ([capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail)) e respingi quelle che chiedono più del necessario.
- **Usa le regole di permesso.** `Skill(nome)` indica una skill precisa, `Skill(nome *)` la stessa con qualunque argomento. Una regola deny su `Skill` impedisce a Claude di lanciarne qualsiasi. Dalla v2.1.325 `/loop` e le attività pianificate chiedono conferma per le skill con `allowed-tools` o hook, salvo una regola allow `Skill(nome)`.
- **Spegni i comandi inline, se non ti servono.** Con `"disableSkillShellExecution": true` ogni `` !`comando` `` delle skill personali, di progetto e dei plugin diventa un segnaposto. Le skill bundled ed enterprise non sono toccate. Nei managed settings gli utenti non possono scavalcarla. Nelle tue impostazioni utente, dalla v2.1.353, vince sul `settings.json` del progetto ma non su `settings.local.json`.
- **Prova in un progetto a perdere.** Fallo prima di installarla in `~/.claude/skills/`. Per una difesa in più, un hook `PreToolUse` ([capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code)) può bloccare i comandi che Claude lancia seguendo la skill.
- **Copri anche i comandi inline con un hook.** `PreToolUse` non li vede, perché partono mentre la skill si carica. Serve l'evento `PreSkillShellCommand` (v2.1.332), con matcher `Bash|PowerShell` e `onFailure: "block"`. Va nei settings o in un plugin.
- **Ricontrolla dopo l'installazione.** Alcuni installer aggiungono hook, cambiano `settings.json` o `CLAUDE.md` e attivano la telemetria. Una skill può anche scaricare le proprie regole da internet a ogni uso: ciò che hai letto prima può cambiare dopo.

Le tante stelle non bastano per fidarsi di un autore. E qui il «codice» è linguaggio naturale, quindi ambiguo: leggilo due volte.

---

> ← [9. Sicurezza, permessi e guardrail](09-sicurezza.md) | [Indice](README.md) | [11. MCP: integrare servizi esterni](11-mcp.md) →
