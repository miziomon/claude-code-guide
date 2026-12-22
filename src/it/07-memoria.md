# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [6. Prompt engineering: scrivere prompt efficaci](06-prompt-engineering.md) | [Indice](README.md) | [8. Gestione del contesto](08-contesto.md) →

---

## 7. Memoria persistente: CLAUDE.md e Auto Memory

Claude Code ha due meccanismi di memoria persistente, che si completano. **`CLAUDE.md`** contiene le istruzioni che scrivi tu. **Auto Memory** contiene gli appunti che Claude prende da solo mentre lavora con te.

La prima parte del capitolo (7.1-7.6) riguarda `CLAUDE.md`: come si genera, cosa contiene, come si organizza su più livelli. La seconda (7.7-7.13) riguarda Auto Memory.

Il file `CLAUDE.md` nella root del progetto è il contratto tra te e Claude. Claude Code lo legge a ogni sessione, così non devi ripetere ogni volta il contesto. È anche il posto giusto per i prompt che funzionano e che ti ritrovi a riscrivere in molte sessioni (vedi [capitolo 6](06-prompt-engineering.md#6-prompt-engineering-scrivere-prompt-efficaci)).

Il tuo repository è già configurato per altri agenti con un file `AGENTS.md`? Dalla v2.1.277 Claude Code lo legge come istruzioni di progetto. Per default lo fa solo se nella directory di lavoro e in quelle superiori non trova `CLAUDE.md`, `.claude/CLAUDE.md` o `CLAUDE.local.md`. Puoi cambiare il comportamento da `/config`, alla voce **Project instructions**, per esempio per leggere entrambi i file. Il confronto fra le convenzioni dei diversi harness è nel [capitolo 16](16-harness.md#16-gli-harness-claude-code-e-gli-altri-agenti-di-coding).

### 7.1 Generare CLAUDE.md con /init

Su un progetto senza `CLAUDE.md` il modo più rapido per partire è `/init`. Claude analizza la struttura delle cartelle, i file di configurazione (`package.json`, `composer.json`, `requirements.txt`), il README e i test. Poi genera una bozza con stack, comandi principali e convenzioni.

```bash
# Dalla root del progetto
claude
> /init
```

La bozza va sempre riletta e completata a mano, per due ragioni:

- Claude può sbagliare le convenzioni quando il codice non è uniforme (es. metà del progetto in camelCase, metà in snake_case);
- alcune regole non sono scritte nel codice e Claude non può indovinarle: «qui non si usa jQuery», «ogni endpoint deve avere uno schema Zod», «i test toccano il database vero, mai mock».

Se un `CLAUDE.md` esiste già, `/init` non lo sovrascrive ma propone miglioramenti.

Con la variabile d'ambiente `CLAUDE_CODE_NEW_INIT=1` il comando diventa un percorso interattivo. Ti chiede quali elementi predisporre (`CLAUDE.md`, skill, hook), esplora il codebase con un subagent e fa domande su ciò che manca. Prima di scrivere qualunque file ti mostra una proposta da rivedere.

`/init` legge anche le istruzioni di altri strumenti:

- le regole di Cursor (`.cursor/rules/` o `.cursorrules`);
- quelle di Copilot (`.github/copilot-instructions.md`);
- con la variabile impostata, anche `AGENTS.md` e le regole di Devin Desktop, l'ex Windsurf (`.devin/rules/`, `.windsurf/rules/` o `.windsurfrules`), e di Cline (`.clinerules`).

Per una migrazione più ampia c'è `/import`. Copia una volta sola i file di istruzioni come `AGENTS.md` in coda al `CLAUDE.md` corrispondente, e porta con sé server MCP, comandi, subagent e skill.

### 7.2 Cosa mettere in CLAUDE.md

Una buona struttura include:

1. **Descrizione del progetto**: cos'è, a chi serve
2. **Stack tecnologico**: linguaggi, framework, versioni
3. **Convenzioni di codice**: naming, pattern, stile commenti
4. **Comandi principali**: build, test, lint, deploy
5. **Architettura ad alto livello**: cartelle chiave, flusso dati
6. **Cosa NON fare**: anti-pattern, regole invalicabili

Quando conviene aggiungere una riga? La documentazione ufficiale indica quattro casi:

- Claude commette lo stesso errore una seconda volta;
- una code review trova qualcosa che Claude avrebbe dovuto sapere;
- ripeti in chat una correzione già data nella sessione precedente;
- un nuovo collega avrebbe bisogno della stessa informazione.

Altri accorgimenti, verificati al 22 dicembre 2026:

- **Lunghezza**: resta sotto le 200 righe per file. I file più lunghi consumano contesto e Claude li segue peggio. Le procedure in più passi vanno in una skill. Le regole che valgono per una sola parte del codebase vanno in una regola con `paths:` (vedi [sezione 7.5](#75-claudemd-gerarchici)).
- **Commenti HTML**: Claude Code toglie i commenti a livello di blocco (`<!-- note per i manutentori -->`) prima di caricare il file. Puoi quindi lasciare note ai colleghi senza consumare token. Quelli dentro i blocchi di codice restano.
- **Revisione periodica**: `/doctor prompt-audit` (dalla v2.1.283) cerca istruzioni scritte per modelli precedenti, riferimenti a file o comandi inesistenti e contraddizioni. Controlla `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, regole, skill, subagent e output style; dalla v2.1.354 anche le memorie salvate. Applica le modifiche solo se glielo chiedi.
- **Compattazione**: una sezione `# Compact instructions` nel `CLAUDE.md` alla root del progetto dice che cosa conservare quando `/compact` riassume la conversazione (vedi [capitolo 8](08-contesto.md#8-gestione-del-contesto)).
- **Lingua**: la documentazione non ne indica una. Io tengo il mio in italiano, con i termini tecnici in inglese, perché sono io a rileggerlo.

Pensa anche alle sessioni in cui non ci sei. «Se qualcosa non è chiaro, fermati e chiedi» funziona in una sessione interattiva. In un lavoro pianificato o in background nessuno risponde, e Claude rischia di restare fermo. Distingui i due casi:

```markdown
- Se qualcosa non è chiaro:
  - in una sessione interattiva fermati, indica cosa
    ti confonde e chiedi;
  - in una sessione autonoma (pianificata, in background,
    senza nessuno davanti) dichiara l'ipotesi e procedi,
    tranne che per azioni distruttive o irreversibili.
```

Le sessioni che lavorano senza di te sono nella [sezione 15.13](15-workflow-avanzati.md#1513-oltre-il-terminale-sessioni-parallele-programmate-e-remote).

Per Claude il `CLAUDE.md` è contesto, non una configurazione imposta. Un divieto senza eccezioni va in un hook o in una regola dei permessi (capitoli 9 e 13).

### 7.3 Esempio 1: Plugin WordPress

```markdown
# WP Access Control Block

## Descrizione
Plugin WordPress che aggiunge un Gutenberg block per controllare
la visibilità dei contenuti in base allo stato di login dell'utente.

## Stack
- PHP 8.1+
- WordPress 6.0+
- JavaScript con @wordpress/scripts (JSX)
- SCSS con metodologia BEM

## Convenzioni
- Commenti in codice: **italiano**
- README e documentazione utente: **inglese**
- Naming PHP: PSR-12, namespace `Mavida\WPAccessControl\`
- Naming JS: camelCase, componenti React in PascalCase
- CSS: BEM strict (`.block__element--modifier`)

## Comandi
- Build: `npm run build`
- Dev watch: `npm run start`
- Lint PHP: `composer lint`
- Lint JS: `npm run lint:js`
- Test PHP: `composer test`

## Struttura
- `src/` — sorgenti JS/SCSS (JSX, SCSS)
- `build/` — output compilato (non toccare manualmente)
- `includes/` — logica PHP lato server
- `block.json` — manifest del blocco

## Regole invalicabili
- NON usare jQuery nei nuovi componenti
- NON committare file in `build/`
- Ogni hook PHP deve avere nonce verification
- I render callback server-side devono essere **escaped** con le funzioni WP
```

### 7.4 Esempio 2: Progetto Node/TypeScript generico

```markdown
# API Analytics Service

## Descrizione
Microservizio REST per raccogliere e aggregare eventi di analytics.

## Stack
- Node.js 22 LTS
- TypeScript 5.4 (strict mode)
- Fastify 4
- PostgreSQL 16 + Prisma ORM
- Vitest per i test

## Convenzioni
- Tutti i tipi esportati devono essere in `src/types/`
- Schema Zod per validazione input (mai fidarsi del client)
- Commenti JSDoc per tutte le funzioni pubbliche
- Niente `any`, usa `unknown` e narrow

## Comandi
- Dev: `pnpm dev`
- Build: `pnpm build`
- Test: `pnpm test`
- Test coverage: `pnpm test:coverage`
- Migrazioni DB: `pnpm prisma migrate dev`

## Architettura
- `src/routes/` — endpoint HTTP
- `src/services/` — logica di business
- `src/repositories/` — accesso dati
- `src/schemas/` — validazione Zod

## Regole invalicabili
- NON importare direttamente Prisma client nei `routes/` — passare per `repositories/`
- Ogni endpoint deve avere uno schema Zod per body/params/query
- Test obbligatori per ogni nuovo service
```

### 7.5 CLAUDE.md gerarchici

Claude Code può leggere più `CLAUDE.md`, dal generale al particolare. I file vengono **concatenati** nel contesto e non si sovrascrivono: quelli più specifici arrivano per ultimi. Se due istruzioni si contraddicono, però, Claude può sceglierne una in modo arbitrario. Tienile coerenti. L'ordine di caricamento è questo:

1. file di **managed policy**: `/Library/Application Support/ClaudeCode/CLAUDE.md` su macOS, `/etc/claude-code/CLAUDE.md` su Linux e WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` su Windows; lo distribuisce l'IT aziendale, vale per tutti gli utenti della macchina e non può essere escluso
2. `~/.claude/CLAUDE.md`: regole globali utente (oppure il `CLAUDE.md` nella cartella indicata da `CLAUDE_CONFIG_DIR`)
3. `<monorepo-root>/CLAUDE.md`: regole del monorepo
4. `<project>/CLAUDE.md` oppure `<project>/.claude/CLAUDE.md`: regole del singolo progetto, condivise con il team tramite git
5. `<project>/CLAUDE.local.md`: preferenze personali sul progetto (vedi sezione 7.13)

All'avvio Claude Code carica i `CLAUDE.md` e i `CLAUDE.local.md` della directory di lavoro e di quelle superiori, partendo dalla più alta (la root del filesystem è esclusa). In ogni directory `CLAUDE.local.md` arriva dopo `CLAUDE.md`.

I file nelle **sottodirectory** si caricano invece on demand, quando Claude legge, scrive o modifica un file in quella sottodirectory. Per vedere che cosa è stato caricato all'avvio usa `/context all`, alla voce **Memory files**.

#### Regole globali utente (`~/.claude/CLAUDE.md`)

È il tuo file personale e vale su tutti i progetti che apri da questa macchina. Lo trovi in:

- **Linux/macOS**: `~/.claude/CLAUDE.md`
- **Windows**: `C:\Users\<tuo-utente>\.claude\CLAUDE.md`

Contiene le preferenze che non dipendono dal progetto: lingua dei commenti, stile delle risposte, tool che usi sempre, cose da non fare mai.

Se imposti `CLAUDE_CONFIG_DIR` per usare un'altra cartella di configurazione, dalla v2.1.347 le istruzioni in `~/.claude` non vengono più caricate. Per conservarle fai due cose:

- scrivi `@~/.claude/CLAUDE.md` nel `CLAUDE.md` della nuova cartella;
- rendi la sua `rules` un collegamento simbolico a `~/.claude/rules`.

Il valore della variabile dev'essere un percorso assoluto, perché Claude Code non espande la tilde. In un alias, come quello della [sezione 2.8](02-installazione.md#28-autenticazione), la espande la shell.

#### Cos'è un monorepo

Un monorepo è un singolo repository Git con più progetti correlati. Per esempio più plugin WordPress della stessa azienda, oppure un'API, un frontend e una libreria condivisa.

Una struttura tipica:

```
my-monorepo/
├── CLAUDE.md                    ← regole comuni a tutti i sotto-progetti
├── plugins/
│   ├── access-control/
│   │   └── CLAUDE.md            ← regole specifiche di questo plugin
│   └── analytics/
│       └── CLAUDE.md            ← regole specifiche di questo plugin
└── shared/
    └── utils/
```

Il `CLAUDE.md` del monorepo contiene ciò che è comune: convenzioni di naming, stack di base, comandi di build. I `CLAUDE.md` dei singoli progetti contengono le regole che valgono solo lì.

#### Differenze rispetto al singolo progetto

In un progetto isolato i livelli sono due, regole utente e regole di progetto. Il `CLAUDE.md` del progetto contiene tutto ciò che in un monorepo divideresti su due file. Va benissimo così: i livelli servono solo a evitare duplicazioni.

#### Esempio pratico a tre livelli

Supponiamo che tu sviluppi plugin WordPress in un monorepo.

**`~/.claude/CLAUDE.md`**, con le preferenze personali valide ovunque:

```markdown
# Preferenze personali

- Commenti nel codice: italiano
- Risposte: concise, vai dritto al punto, niente preamboli
- Quando proponi codice PHP, segui sempre PSR-12
- Non proporre soluzioni con jQuery se esiste un'alternativa vanilla JS
- Prima di modifiche strutturali grandi, chiedi conferma
```

**`<monorepo-root>/CLAUDE.md`**, con le regole comuni a tutti i plugin del monorepo:

```markdown
# Monorepo Plugin WordPress

## Stack comune
- PHP 8.1+, WordPress 6.4+
- Build con @wordpress/scripts (npm)
- Test con PHPUnit + WP Test Suite

## Convenzioni comuni
- Namespace radice: `MyCompany\`
- Tutti i plugin sono prefissati `mc-` (es. `mc-access-control`)
- I file di traduzione vivono in `<plugin>/languages/`

## Comandi orchestrati
- Build di tutti i plugin: `npm run build:all`
- Test di tutti i plugin: `composer test:all`

## Regole invalicabili
- Ogni hook deve verificare nonce e capability
- Nessun output non escapato: usare `esc_html`, `esc_attr`, `wp_kses_post`
```

**`<monorepo-root>/plugins/access-control/CLAUDE.md`**, con le regole valide solo per questo plugin:

```markdown
# Plugin: Access Control

## Descrizione
Gutenberg block per controllare la visibilità dei contenuti
in base allo stato di login dell'utente.

## Specificità
- Block name: `mycompany/access-control`
- Render server-side via `render_callback` (no JS in frontend)
- Le regole di visibilità sono in `includes/Visibility/Rules.php`

## Cosa NON toccare
- Non modificare `block.json` senza rigenerare l'asset manifest
- I filtri `mc_access_control_can_view` sono API pubblica: niente breaking change
```

Quando apri Claude Code dentro `plugins/access-control/`, Claude vede tutti e tre i livelli insieme. Tu scrivi ogni regola una volta sola, al livello giusto.

#### Escludere file specifici con `claudeMdExcludes`

In un monorepo molto grande i `CLAUDE.md` di altri team, nelle directory superiori, possono contenere istruzioni inutili per il tuo lavoro. Con `claudeMdExcludes` li salti, indicando percorsi o pattern glob da confrontare con il percorso assoluto dei file. Mettila in `.claude/settings.local.json`, così l'esclusione resta sulla tua macchina:

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

La chiave funziona a ogni livello (utente, progetto, locale o managed policy) e gli array dei diversi livelli si sommano. Il `CLAUDE.md` di managed policy non si può escludere.

#### Importare file con la sintassi `@path`

Un `CLAUDE.md` può includere altri file con la sintassi `@percorso/del/file`. I file importati vengono caricati nel contesto all'avvio, insieme al `CLAUDE.md` che li richiama. Le regole, verificate sulla documentazione al 22 dicembre 2026, sono queste:

- i percorsi possono essere relativi o assoluti; quelli relativi partono dal **file che contiene l'import**, non dalla directory di lavoro;
- un file importato può importarne altri, fino a **quattro passaggi**;
- un percorso con spazi richiede una barra rovesciata prima di ogni spazio (`@Design\ Docs/api.md`); tra virgolette non viene importato;
- su Windows i percorsi si scrivono con la barra normale (`@C:/Users/me/docs/api.md`): con le barre rovesciate il file non viene caricato;
- gli import dentro code span e blocchi di codice vengono ignorati: per citare un percorso senza importarlo, racchiudilo tra backtick.

Un import di progetto che punta **fuori dalla directory di lavoro**, per esempio nella home, è considerato esterno. La prima volta Claude Code ti mostra l'elenco dei file e chiede l'approvazione. Se rifiuti, gli import restano disattivati e la richiesta non si ripresenta. La protezione serve perché in un progetto condiviso quei file può averli committati qualcun altro. Gli import nei tuoi file utente, come `~/.claude/CLAUDE.md` e `~/.claude/rules/`, si caricano senza conferma.

```markdown
Panoramica del progetto in @README.md, comandi npm in @package.json.

# Istruzioni aggiuntive
- Flusso git: @docs/git-instructions.md
```

Attenzione: gli import organizzano un file lungo, ma **non riducono il costo in contesto**, perché tutto viene caricato all'avvio. Per risparmiare token usa le regole con `paths:` descritte qui sotto.

Gli import sono comodi per condividere le istruzioni con altri harness. Scrivi un `CLAUDE.md` che contiene `@AGENTS.md`, seguito dalle sole istruzioni per Claude, e mantieni un unico file comune (vedi [capitolo 16](16-harness.md#16-gli-harness-claude-code-e-gli-altri-agenti-di-coding)).

#### Regole modulari: `.claude/rules/` e `~/.claude/rules/`

Nei progetti più grandi puoi dividere le istruzioni in più file Markdown dentro `.claude/rules/`, uno per argomento (`testing.md`, `api-design.md`). Claude Code legge anche le sottocartelle, per esempio `frontend/` o `backend/`.

Una regola senza frontmatter si carica all'avvio, con la stessa priorità di `.claude/CLAUDE.md`. Con il campo `paths:` nel frontmatter YAML diventa **condizionale**. Entra nel contesto solo quando Claude legge, scrive o modifica un file che corrisponde a uno dei pattern glob:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# Regole per le API

- Ogni endpoint valida l'input
- Usa il formato standard delle risposte di errore
```

`paths` è l'unico campo che Claude Code legge in una regola; gli altri vengono ignorati senza errori. Accetta una lista YAML o una stringa separata da virgole. Con le parentesi graffe indichi più estensioni in un solo pattern (`src/**/*.{ts,tsx}`). È lo strumento più efficace per tenere corto il `CLAUDE.md` principale: le istruzioni su una parte del codebase non pesano sulle altre sessioni.

Le regole personali, valide su tutti i progetti, vanno in `~/.claude/rules/`. Claude Code le carica prima di quelle di progetto, ma nessuna delle due prevale. Se si contraddicono, Claude può seguire l'una o l'altra.

La cartella di progetto supporta i collegamenti simbolici, utili per condividere le regole tra più repository. Un link che punta fuori dalla directory di lavoro vale però come un import esterno. Le regole collegate si caricano solo dopo l'approvazione, e soltanto se non hanno il campo `paths:`. Per le regole personali la via più semplice resta `~/.claude/rules/`.

### 7.6 La lezione di Karpathy e le quattro regole di Forrest Chang

Il 26 gennaio 2026 Andrej Karpathy, cofondatore di OpenAI ed ex direttore AI di Tesla, ha pubblicato su X [un thread](https://x.com/karpathy/status/2015883857489522876) molto citato. Raccontava che in poche settimane il suo lavoro si era rovesciato. Prima scriveva a mano l'80% del codice e lasciava il 20% agli agenti, adesso il contrario. Lo definiva *"easily the biggest change to my basic coding workflow in 2 decades of programming"*.

La parte più utile è la diagnosi. I modelli non fanno più errori di sintassi, ma *"subtle conceptual errors that a slightly sloppy, hasty junior dev might do"*. Sbagliano i concetti, come uno sviluppatore junior frettoloso.

#### La diagnosi: tre difetti ricorrenti

I difetti che Karpathy descrive sono tre:

- **Assunzioni silenziose.** I modelli decidono per conto tuo e non verificano (*"they make wrong assumptions on your behalf and just run along with them without checking"*). Non chiedono chiarimenti e non segnalano le incoerenze.
- **Over-engineering cronico.** Complicano codice e API, aggiungono astrazioni e non ripuliscono il codice morto che hanno generato.
- **Modifiche non richieste.** Cambiano o rimuovono codice e commenti che «non gli piacciono» mentre lavorano su altro.

Il consiglio più citato del thread è una frase sola: *"Don't tell it what to do, give it success criteria and watch it go"*. Dai a Claude criteri di successo verificabili e lascialo iterare finché non li soddisfa.

#### Il file di Forrest Chang e le quattro regole

Il giorno dopo Forrest Chang (nome reale Jiayuan Zhang, fondatore della startup Multica) ha trasformato la diagnosi in un `CLAUDE.md` di 65 righe. È nel repository [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), che il primo giorno ha raccolto circa 5.800 stelle e al 22 dicembre 2026 ne ha circa 243.000. Molti lo chiamano «il CLAUDE.md di Karpathy», ma il file è di Chang. Karpathy non lo ha mai avallato pubblicamente.

Le quattro regole, con le formule originali del file:

1. **Think Before Coding** (*"Don't assume. Don't hide confusion. Surface tradeoffs."*): dichiarare le ipotesi, presentare le interpretazioni alternative invece di sceglierne una in silenzio, fermarsi e chiedere quando qualcosa non è chiaro.
2. **Simplicity First** (*"Minimum code that solves the problem. Nothing speculative."*): nessuna funzionalità non richiesta, nessuna astrazione per codice usato una sola volta; se duecento righe potevano essere cinquanta, si riscrivono.
3. **Surgical Changes** (*"Touch only what you must. Clean up only your own mess."*): niente refactoring di passaggio; rimuovere gli import e le funzioni rese orfane dalle proprie modifiche, ma non il codice morto preesistente.
4. **Goal-Driven Execution** (*"Define success criteria. Loop until verified."*): trasformare le richieste vaghe in obiettivi verificabili. «Aggiungi la validazione» diventa «scrivi i test per gli input non validi, poi falli passare».

Il file di Chang non descrive il progetto: contiene solo **vincoli** sul comportamento di Claude. È anche breve, quindi costa pochissimo contesto. Troppe regole, invece, si diluiscono a vicenda, come spiego nel [capitolo 8](08-contesto.md#8-gestione-del-contesto).

Usalo come base da adattare al tuo progetto, accanto alle sezioni descrittive viste in 7.2 e non al loro posto. Le quattro regole dicono *come* lavora l'agente. Stack, comandi e architettura puoi fornirli solo tu.

#### Due note di metodo

La prima riguarda i numeri. Sul file circolano percentuali senza metodologia né fonte primaria, come gli errori ridotti «dal 40% al 3%»: ignorale.

La seconda riguarda l'efficacia. Un `CLAUDE.md` attenua tendenze che nascono dall'addestramento del modello, ma non le elimina. Quello che l'agente produce va comunque riletto.

Già nel [marzo 2025](https://x.com/karpathy/status/1899876370492383450) Karpathy osservava che quasi tutta la documentazione tecnica è scritta per persone che cliccano tra pagine HTML, mentre *"99.9% of attention is about to be LLM attention"*. Proponeva che ogni progetto avesse un singolo file Markdown pensato per la finestra di contesto di un modello. `CLAUDE.md` applica la stessa idea alle istruzioni di progetto.

---

### 7.7 Auto Memory: cos'è e cosa cambia

Senza memoria persistente ogni sessione parte da zero, e la correzione che dai oggi va ripetuta domani. Con Auto Memory Claude annota le correzioni che gli saranno utili e le riapplica nelle sessioni successive.

Claude non salva qualcosa a ogni sessione: valuta se l'informazione servirà in conversazioni future. La documentazione, al 22 dicembre 2026, distingue quattro tipi di memorie, registrati nel campo `type` del frontmatter di ciascun file:

- `user`: il tuo ruolo, le tue competenze e le tue preferenze di lavoro;
- `feedback`: le correzioni che dai a Claude e gli approcci che confermi;
- `project`: il lavoro in corso, le scadenze e le decisioni che Claude non può ricavare dal codice o dalla cronologia git;
- `reference`: dove trovare informazioni esterne al progetto, come un issue tracker o una dashboard.

Claude **non salva** ciò che può ricavare dal codebase, come architettura, percorsi dei file e correzioni di bug. Non salva nemmeno ciò che è già scritto nei tuoi `CLAUDE.md`.

Puoi anche chiedergli di ricordare qualcosa di preciso: «ricorda che i test delle API richiedono un'istanza Redis locale». La nota finisce in Auto Memory. Per aggiungerla a `CLAUDE.md` devi chiederlo espressamente o modificare il file tu stesso.

> **Esempio concreto.** Lavori su un codebase PHP che usa `snake_case` per i nomi di funzione, ma Claude propone `camelCase`. Tu correggi, e Auto Memory annota la convenzione. Nella sessione successiva Claude può proporre `snake_case` senza che tu lo ripeta.

### 7.8 Requisiti e abilitazione

- **Versione minima**: Claude Code 2.1.59. Verifica con `claude --version` e aggiorna se necessario.
- **Stato di default**: attiva, non devi fare nulla.
- **Comando di gestione**: `/memory` elenca `CLAUDE.md`, `CLAUDE.local.md` e le altre posizioni di memoria, utente e di progetto. Mostra anche i file non ancora creati: se ne selezioni uno, lo crea. Da qui attivi o disattivi Auto Memory e apri la cartella delle memorie. Per sapere quali file sono stati caricati all'avvio usa invece `/context all`.
- **Disabilitazione persistente**: l'interruttore di `/memory` salva la chiave `autoMemoryEnabled` nelle impostazioni utente (`~/.claude/settings.json`). Per spegnere la funzione in un solo progetto, imposta la stessa chiave nei settings di quel progetto:

  ```json
  { "autoMemoryEnabled": false }
  ```

- **Disabilitazione via env**: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` spegne la funzione per la singola sessione, utile in CI/CD. Attenzione al valore `0`: non significa «non disabilitare» ma «forza attiva», anche quando `autoMemoryEnabled: false` la disattiverebbe.
- **Spostare la cartella**: `autoMemoryDirectory` salva le memorie in un percorso a tua scelta, per esempio una cartella sincronizzata o cifrata. Accetta un percorso assoluto o che inizia con `~/` e funziona in qualunque scope (utente, progetto, locale, policy o `--settings`). Se arriva dai settings di un repository, vale la stessa regola di workspace trust prevista per gli hook.

### 7.9 Dove vivono le memorie

Path standard:

- **Linux/macOS**: `~/.claude/projects/<project>/memory/`
- **Windows**: `C:\Users\<tuo-utente>\.claude\projects\<project>\memory\`

Il segmento `<project>` deriva dal **repository Git**: tutti i worktree e le sottodirectory dello stesso repo condividono la stessa memoria. Fuori da un repo Git conta la root della working directory.

Attenzione: conta il repository locale, non l'URL del remote. Due cloni dello stesso progetto in percorsi diversi hanno memorie distinte. Per condividerle, puntali alla stessa cartella con `autoMemoryDirectory` in `settings.json`. La memoria resta comunque sulla tua macchina: non viene sincronizzata tra computer o ambienti cloud.

Dalla v2.1.234 puoi anche scegliere tu il nome della cartella `<project>`, impostando `CLAUDE_CODE_PROJECT_DIR_NAME` accanto a `CLAUDE_CONFIG_DIR`. Tutti i progetti avviati con quella configurazione condividono allora un'unica memoria. Ricorda che con `CLAUDE_CONFIG_DIR` le istruzioni in `~/.claude` non si caricano più (sezione 7.5).

La pulizia periodica dei transcript, regolata da `cleanupPeriodDays`, non tocca le memorie. Restano finché tu o Claude non le modificate o le cancellate.

### 7.10 Anatomia della cartella memory

Dentro `memory/` c'è un **indice**, accompagnato da un file per ciascuna memoria (i topic file).

```
~/.claude/projects/myproject/memory/
├── MEMORY.md              ← indice (una riga per memoria)
├── user_role.md           ← una memoria
├── feedback_testing.md    ← una memoria
└── ...                    ← altri topic file creati da Claude
```

- **`MEMORY.md`** è l'indice e viene caricato a ogni sessione, ma solo per le **prime 200 righe** o i **primi 25 KB**, a seconda di quale soglia arriva prima. Quando il file si avvicina al limite, Claude Code ricorda a Claude di accorciarlo: una riga per voce, dettagli nei topic file, voci obsolete fuse o eliminate. Se lo supera, la scrittura riesce ma Claude riceve un errore che gli chiede di riscrivere l'indice. Dalla v2.1.354 lo vedi anche tu, con un avviso all'avvio e una riga in `/status`.
- I **topic file** (`user_role.md`, `feedback_testing.md`, ecc.) non si caricano all'avvio. Claude li legge on demand, quando gli serve l'informazione, quindi possono essere lunghi senza riempire il contesto.

Quando Claude scrive una memoria con un frontmatter YAML, Claude Code registra l'ora nel campo `modified` (dalla v2.1.214). Così tu e Claude potete capire quanto è recente un'informazione.

Il `CLAUDE.md`, invece, all'avvio viene letto per intero (fino a 4 MiB; un file più grande viene saltato). Per i `CLAUDE.md` delle sottodirectory e le regole con `paths:` il limite è più basso. Sono 150.000 caratteri con i modelli recenti da 1M token, 40.000 con una finestra da 200K. Oltre quella soglia Claude riceve solo l'inizio del file.

### 7.11 Auto Memory e subagent

I subagent (vedi capitolo 12) non ricevono l'Auto Memory della sessione principale. Fanno eccezione i fork, che ereditano la conversazione del genitore. Un subagent può però avere una memoria **propria**: la attivi con il campo `memory` nel frontmatter della sua definizione. Il valore decide lo scope e la cartella:

- `user`: `~/.claude/agent-memory/<nome-agent>/`, per ciò che il subagent deve ricordare su tutti i progetti;
- `project`: `.claude/agent-memory/<nome-agent>/`, per una conoscenza del progetto condivisibile tramite git;
- `local`: `.claude/agent-memory-local/<nome-agent>/`, per una conoscenza del progetto da non versionare.

Con la memoria attiva il subagent riceve le istruzioni per gestirla e le prime 200 righe (o 25 KB) del suo `MEMORY.md`. Claude Code gli abilita anche i tool Read, Write ed Edit. È utile per i compiti ricorrenti: un agent di code review, per esempio, impara nel tempo lo stile che preferisci. Se Auto Memory è spenta, il campo `memory` non ha effetto.

Il campo `omitClaudeMd` (dalla v2.1.271) fa l'opposto. Con il valore `true` il subagent parte senza i `CLAUDE.md` utente, di progetto e locali; quelli di managed policy restano. Serve quando il prompt di delega contiene già tutto.

### 7.12 Quando disabilitarla

I file di Auto Memory restano sul tuo computer (vedi [sezione 7.9](#79-dove-vivono-le-memorie)). Quando una sessione li carica, però, il loro contenuto viaggia verso l'API insieme al resto della conversazione.

L'uso dei dati per l'addestramento non dipende da Auto Memory ma dal tuo account. Per i piani Free, Pro, Max e Ultra decide l'impostazione sulla privacy. Per i piani commerciali (Team, Enterprise, API e piattaforme terze) Anthropic dichiara di non addestrare i modelli generativi su codice e prompt inviati a Claude Code. Fa eccezione chi aderisce a programmi come il Development Partner Program (pagina *Data usage* della documentazione, al 22 dicembre 2026).

Disabilitarla serve quindi soprattutto al controllo locale, in tre casi:

- **Codebase con dati sensibili**: se in chat compaiono dati reali (PII, segreti, dati clinici), meglio non lasciarne traccia in un file. Potrebbe finire in un backup o essere letto da chi ha accesso alla macchina.
- **Progetti regolamentati**: in ambito sanità, finanza o GDPR alcune policy aziendali vietano la memoria persistente fuori dai sistemi controllati.
- **Sessioni esplorative**: provi un approccio che forse abbandonerai e non vuoi che Claude lo riproponga in futuro come una regola.

Nel dubbio, parti con la funzione attiva e disabilitala per sessione o per progetto quando serve.

### 7.13 CLAUDE.md vs Auto Memory: quando usare cosa

| **Aspetto** | **CLAUDE.md** | **Auto Memory** |
|---|---|---|
| Chi lo scrive | Tu | Claude |
| Cosa contiene | Istruzioni e regole | Apprendimenti e pattern emersi lavorando |
| Scope | Progetto, utente, organizzazione | Per repository (un'unica cartella, condivisa tra i worktree) |
| Caricato in sessione | Sempre, per intero (quelli delle sottodirectory on demand) | `MEMORY.md` sempre (prime 200 righe o 25 KB), topic file on demand |
| Tipico contenuto | Stack, convenzioni, comandi, regole invalicabili | Comandi di build ricorrenti, sfumature di stile, errori già corretti |

Metti in `CLAUDE.md` le **regole invalicabili** e lascia ad Auto Memory le sfumature che emergono lavorando. Se una memoria è importante e stabile, **promuovila**: trasferiscila a mano in `CLAUDE.md`. C'è una ragione tecnica. Dalla v2.1.348 `MEMORY.md` non viene più presentato a Claude come istruzioni da seguire alla lettera. Il CHANGELOG indica `CLAUDE.md` come posto per le regole rigide.

> Esiste anche **`CLAUDE.local.md`**. Lo scrivi tu, come `CLAUDE.md`, ma vale solo per la tua copia locale, e Claude lo legge per ultimo nella sua directory. Serve per le preferenze personali su un progetto condiviso: URL della tua sandbox, dati di test, percorsi di tool locali. Tre cautele:
>
> - **git**: non è escluso in automatico, aggiungilo a mano al `.gitignore` (con `CLAUDE_CODE_NEW_INIT=1`, l'opzione personale di `/init` lo fa per te);
> - **worktree**: se git lo ignora, il file esiste solo nel worktree in cui l'hai creato. Per condividere istruzioni personali tra worktree importa un file dalla home (`@~/.claude/istruzioni-progetto.md`);
> - **`AGENTS.md`**: se il progetto si affida ad `AGENTS.md`, la presenza di `CLAUDE.local.md` fa sì che Claude smetta di leggerlo. Per evitarlo imposta **Project instructions** su `claude-md-and-agents-md`.

**Alternativa community: `claude-mem`.** È un plugin (vedi cap. 14) che affronta lo stesso problema in un altro modo. Registra automaticamente le chiamate ai tool e le fa riassumere a un secondo agente. Salva tutto in un database SQLite locale, con indici semantici e per parola chiave. È utile se lavori su molte sessioni e vuoi poter chiedere «abbiamo già risolto questo?».

La licenza è Apache 2.0 (al 22 dicembre 2026). Prima di installarlo valuta tre cose:

- un servizio HTTP locale resta in ascolto;
- la telemetria anonima e gli aggiornamenti automatici sono attivi per default (entrambi disattivabili);
- lo storage è binario e non si versiona in git.

Io partirei dal sistema nativo, e valuterei `claude-mem` solo se ti serve davvero cercare tra le sessioni passate. Il link al repo è nell'Allegato B.

---

> ← [6. Prompt engineering: scrivere prompt efficaci](06-prompt-engineering.md) | [Indice](README.md) | [8. Gestione del contesto](08-contesto.md) →
