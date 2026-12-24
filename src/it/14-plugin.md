# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [13. Hook: automatizzare il lifecycle di Claude Code](13-hook.md) | [Indice](README.md) | [15. Workflow avanzati e tips](15-workflow-avanzati.md) →

---

## 14. Plugin: pacchetti distribuibili

Un **plugin** raccoglie skill, server MCP, subagent, hook e slash command in un pacchetto che si installa con un comando. La skill insegna a Claude *cosa fare* ([capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione)), l'MCP gli dice *con cosa parlare* ([capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni)), il plugin li mette insieme e li distribuisce. Se vieni dallo sviluppo, pensa a un pacchetto npm o Composer.

### 14.1 Meccanismi di estensione di Claude Code: una mappa

Hai già visto i quattro meccanismi che un plugin può contenere. La tabella li mette a confronto e aggiunge i mod, che sono plugin di un tipo particolare.

| Meccanismo | Cosa fa / dove agisce | Dove vive | Come si distribuisce |
|------------|------------------------|-----------|----------------------|
| **Skill** ([capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione)) | Estende cosa Claude *sa fare* | Markdown + script locali | Cartella nel sistema utente, plugin |
| **MCP** ([capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni)) | Espone tool/dati di sistemi esterni | Server (locale stdio o remoto HTTP; SSE legacy) | Protocollo aperto, qualsiasi linguaggio |
| **Subagent** ([capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)) | Esegue lavoro specializzato in isolamento | Markdown con frontmatter YAML in `.claude/agents/` | File config, plugin |
| **Hook** ([capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code)) | Intercetta eventi del lifecycle | `settings.json` `hooks` | Config locale, plugin |
| **Mod** ([sezione 14.8](#148-mod-plugin-che-cambiano-claude-code-dallinterno)) | Cambia interfaccia e comportamento dall'interno di Claude Code | Modulo JavaScript/TypeScript dentro un plugin | Marketplace, repo Git |
| **Plugin** (questo capitolo) | Pacchetto che raggruppa gli altri | Cartella con manifest + payload | Marketplace, repo Git |

Un plugin «GitHub PR Assistant», per esempio, può contenere una skill di review, un server MCP che parla con l'API GitHub, un subagent che scrive le descrizioni delle PR e una skill che coordina il tutto.

Secondo il riferimento ufficiale (consultato il 22 dicembre 2026), un plugin può contenere anche:

- server LSP per la code intelligence (`.lsp.json`);
- output style e workflow (vedi [sezione 15.11](15-workflow-avanzati.md#1511-orchestrazione-su-larga-scala-i-workflow-dinamici));
- temi e monitor, ancora sperimentali;
- eseguibili nella cartella `bin/`, che finiscono nel `PATH` del tool Bash finché il plugin è attivo.

In qualche plugin troverai anche un `settings.json` con il setting `agent`: è deprecato, quindi non usarlo in quelli nuovi.

### 14.2 Cos'è un plugin e perché esiste

Senza plugin, distribuire un set di skill, server MCP e comandi è scomodo. Chi lo riceve deve trovare il repo, copiare i file in `.claude/skills/`, configurare il server MCP e registrare gli slash command. E deve rifare tutto a ogni aggiornamento.

Il plugin risolve così:

- **Una sola installazione** per tutte le componenti
- **Versionamento centrale**: l'autore rilascia una versione e tu lanci `claude plugin update <nome-plugin>@<marketplace>`. Se il marketplace ha l'auto-update attivo, la ricevi da solo. Di default è attivo per i marketplace ufficiali di Anthropic (tranne `knowledge-work-plugins` e `first-party-plugins`) e per quelli aggiunti da claude.ai
- **Disinstallazione pulita**: rimuove tutto insieme
- **Marketplace condiviso**, pubblico o privato

I plugin servono soprattutto alle aziende che vogliono dare ai team le stesse estensioni e agli autori della community. JuliusBrussee/caveman e le skill di Trail of Bits, per esempio, sono distribuiti così.

### 14.3 Anatomia di un plugin

Un plugin è una cartella con una struttura standard:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # manifest del plugin (opzionale)
├── skills/                # skill incluse (opzionale)
│   └── my-skill/
│       └── SKILL.md
├── agents/                # subagent custom (opzionale)
│   └── my-agent.md
├── commands/              # slash command custom (opzionale)
│   └── my-command.md
├── hooks/
│   └── hooks.json         # hook (opzionale)
├── bin/                   # eseguibili nel PATH (opzionale)
├── .mcp.json              # server MCP inclusi (opzionale)
├── .lsp.json              # server LSP inclusi (opzionale)
└── README.md              # documentazione
```

Il **manifest** è il file `.claude-plugin/plugin.json`. La sottodirectory `.claude-plugin/` contiene solo questo file: le componenti stanno tutte alla root del plugin. Il manifest è opzionale. Se manca, Claude Code trova da solo le componenti nelle directory standard e prende il nome dalla voce del marketplace oppure, con `--plugin-dir`, dalla cartella. L'unico campo obbligatorio è `name`, in kebab-case e senza spazi, `@` o `:`.

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Plugin di esempio",
  "author": {
    "name": "Maurizio Pelizzone",
    "email": "maurizio@mavida.com"
  },
  "homepage": "https://github.com/mavida/my-plugin",
  "license": "MIT"
}
```

Non devi elencare le componenti nel manifest. I campi `skills`, `commands`, `agents`, `hooks` e `mcpServers` servono solo per percorsi diversi o definizioni inline. Il loro effetto cambia da campo a campo:

- `commands`, `agents`, `outputStyles` e `workflows` **sostituiscono** la directory di default: se imposti `commands`, la cartella `commands/` non viene più letta, a meno di elencarla;
- `skills` si aggiunge alla scansione di `skills/`;
- `hooks`, `mcpServers` e `lspServers` si uniscono al file di default.

Per i nuovi plugin la documentazione consiglia `skills/` al posto di `commands/`. I server MCP si dichiarano in `.mcp.json` alla root, nel formato standard, oppure in `mcpServers`.

Per i percorsi usa due variabili. `${CLAUDE_PLUGIN_ROOT}` indica la cartella del plugin, che cambia a ogni aggiornamento. `${CLAUDE_PLUGIN_DATA}` indica `~/.claude/plugins/data/<id>/`: mettici dipendenze installate, cache e codice generato. Questa cartella sopravvive agli aggiornamenti e di default viene cancellata alla disinstallazione.

Il manifest accetta altri campi utili:

- `displayName`: il nome mostrato nell'interfaccia, senza vincoli di formato;
- `defaultEnabled`: con `false` il plugin si installa spento (dalla v2.1.154);
- `dependencies`: altri plugin che devono essere attivi;
- `userConfig`: valori chiesti all'utente all'attivazione, per esempio un token marcato `sensitive`;
- `channels`: canali di messaggi legati a un server MCP del plugin.

Un `CLAUDE.md` alla root del plugin non viene caricato: le istruzioni per Claude vanno in una skill. All'installazione il plugin viene copiato in una cache e le componenti prendono il suo nome come prefisso. Il comando `hello` del plugin `hello-world` diventa `/hello-world:hello`.

### 14.4 Plugin marketplace

Un **marketplace** è un indice di plugin, di solito un repository Git con una struttura attesa. Ne esistono tre tipi:

- **Di Anthropic**: l'ufficiale è `claude-plugins-official` (repository `anthropics/claude-plugins-official`), con plugin di Anthropic, dei partner e di altri autori. Claude Code lo aggiunge da solo al primo avvio di una sessione interattiva nel terminale. Altri, a tema, si aggiungono a mano, come `anthropics/skills`. I vecchi `claude-community` e `claude-code-plugins` sono deprecati: se un tutorial ti chiede di aggiungerli, cerca il plugin nell'ufficiale
- **Di terzi** (Trail of Bits, JuliusBrussee): Anthropic non li revisiona
- **Privati**: un repo Git interno con i plugin aziendali

Dopo `@` va il nome del marketplace, non quello del repository. Gli slash command si usano in sessione, i comandi `claude plugin ...` da terminale:

```bash
# Aggiungi un marketplace di terzi (nome: trailofbits)
/plugin marketplace add trailofbits/skills

# Esplora i plugin disponibili (apre il pannello interattivo)
/plugin

# Apre il dettaglio del plugin, dove scegli lo scope e installi
/plugin install <nome-plugin>

# Installa subito a scope user, senza conferma
/plugin install <nome-plugin>@<nome-marketplace>

# Aggiunge il marketplace e installa, senza conferma
/plugin install <nome-plugin> --marketplace <owner>/<repo>

# Installa da un repository Git, senza conferma
/plugin install <owner>/<repo>

# Da terminale: installa (scope di default: user)
claude plugin install <nome-plugin>@<marketplace> --scope project

# Da terminale: aggiorna, elenca, disinstalla
claude plugin update <nome-plugin>@<marketplace>
claude plugin list
claude plugin uninstall <nome-plugin>@<marketplace>
```

Attenzione alla forma del comando. Con `<nome-plugin>@<nome-marketplace>`, digitato in una sessione nel terminale, il plugin si installa subito a scope user (v2.1.339). Lo stesso vale per l'indirizzo di un repository (v2.1.337). Nessuna conferma: il controllo va fatto prima ([sezione 14.7](#147-sicurezza-dei-plugin-di-terzi)).

Per leggere che cosa installi, scrivi solo il nome del plugin oppure sceglilo dal pannello `/plugin`. Il dettaglio mostra la descrizione e, quando disponibile, la voce **Will install** con comandi, agent, skill, hook e server che verranno aggiunti. Per i plugin del marketplace ufficiale trovi anche **Last updated** e **Context cost**. Quest'ultimo stima i token aggiunti a ogni turno e quelli caricati quando skill e agent entrano in gioco. Da lì scegli lo scope:

- **user**: tu, in tutti i progetti della macchina (voce in `~/.claude/settings.json`)
- **project**: tutti i collaboratori del repository (voce in `.claude/settings.json`, che va committato). La voce abilita il plugin ma non lo scarica. Ogni collaboratore deve lanciare `claude plugin install <nome-plugin>@<marketplace> --scope project` nella propria copia, altrimenti il plugin compare fra gli errori
- **local**: solo tu, solo in questo repository (voce in `.claude/settings.local.json`)

Se lo stesso plugin è impostato a più livelli, local prevale su project e project su user. Le schede del pannello:

- **Discover**: cerca fra i plugin dei marketplace aggiunti;
- **Installed**: abilita, disabilita, aggiorna o disinstalla;
- **Marketplaces**: gestisce i cataloghi e il loro auto-update;
- **Built-in**: elenca i plugin integrati in Claude Code;
- **Errors**: mostra i plugin che non si caricano.

Da terminale usi `claude plugin install`, `enable`, `disable` e `uninstall`, tutti con `--scope`. Con `claude plugin details <nome>` vedi le componenti e il costo stimato in token per sessione.

### 14.5 Creare un plugin custom

Costruiamo un plugin «hello-world» con uno slash command `/hello` e una skill di benvenuto.

**Step 1: crea la cartella e il manifest** in `~/my-plugins/hello-world/.claude-plugin/plugin.json`:

```json
{
  "name": "hello-world",
  "version": "0.1.0",
  "description": "Plugin di esempio",
  "author": { "name": "Maurizio Pelizzone" },
  "license": "MIT"
}
```

Le componenti non vanno dichiarate: basta che `skills/` e `commands/` esistano alla root del plugin.

**Step 2: aggiungi la skill** in `skills/hello-skill/SKILL.md`:

```markdown
---
name: hello-skill
description: "Use this skill when the user asks for greetings or examples of plugin usage."
---

# Hello Skill

Quando l'utente chiede esempi di plugin o saluti, rispondi con:
- Un breve saluto
- Una nota che questa risposta arriva da una skill installata via plugin
```

**Step 3: aggiungi lo slash command** in `commands/hello.md`:

```markdown
---
description: "Saluto rapido dal plugin hello-world"
---

Saluta l'utente in modo amichevole e ricorda che questo comando arriva
dal plugin hello-world (versione 0.1.0).
```

**Step 4: caricalo localmente per test** (senza pubblicarlo):

```bash
# Carica il plugin per la sessione corrente, senza installarlo
claude --plugin-dir ~/my-plugins/hello-world
```

In sessione digita `/hello-world:hello` e dovresti vedere il saluto. Poi chiedi a Claude qualcosa che attivi la skill (la `description` parla di «greetings»): la risposta deve citare il plugin.

Dopo ogni modifica ai file, `/reload-plugins` ricarica le componenti senza riavviare. Se il ricaricamento invaliderebbe la cache dei prompt, Claude Code si ferma e chiede `/reload-plugins --force`.

**Step 5: valida il plugin** prima di distribuirlo:

```bash
# Controlla manifest, percorsi e server MCP dichiarati
claude plugin validate ~/my-plugins/hello-world --strict
```

Il comando risponde `Validation passed`, `Validation passed with warnings` o `Validation failed`, ed esce con un codice che puoi usare in CI. Con `--strict` gli avvisi diventano errori, per esempio un campo sconosciuto o un nome che non è in kebab-case. Qui ho usato `commands/` perché si legge meglio; in un plugin nuovo scrivi anche i comandi come skill.

### 14.6 Distribuire un plugin

Quando il plugin funziona in locale, servono tre passi:

1. **Pubblica il repo Git** con la struttura del plugin nella root e il manifest in `.claude-plugin/plugin.json`.
2. **Crea un marketplace**. Basta un secondo repo Git con un file `.claude-plugin/marketplace.json` che elenca i tuoi plugin:

```json
{
  "name": "mavida",
  "owner": {
    "name": "Mavida snc"
  },
  "plugins": [
    {
      "name": "hello-world",
      "source": {
        "source": "github",
        "repo": "mavida/hello-world"
      },
      "description": "Plugin di esempio Mavida"
    }
  ]
}
```

3. **Documenta l'installazione** nel README:

```bash
/plugin marketplace add mavida/marketplace
/plugin install hello-world@mavida
```

Il campo `source` dice da dove scaricare il plugin. Accetta più forme:

- un percorso relativo (`"./plugins/hello-world"`), se il plugin sta nello stesso repository del marketplace;
- `github`, per un repository GitHub dedicato;
- `git-subdir`, per una sottocartella di un altro repository, come un monorepo;
- `url`, per un repository Git su qualsiasi host;
- `archive`, per uno zip scaricato via HTTPS;
- `npm`, per un pacchetto npm;
- `command`, per una directory prodotta da un comando eseguito sulla macchina di chi installa. `claude plugin install` mostra il comando e lo fa accettare; `/plugin install` digitato in sessione può eseguirlo senza chiedere.

Due regole evitano quasi tutte le installazioni fallite. I percorsi relativi partono dalla root del marketplace, cioè dalla cartella che contiene `.claude-plugin/`. Il `name` della voce nel marketplace deve coincidere con quello del `plugin.json`.

Prima di pubblicare lancia `claude plugin validate` anche sulla cartella del marketplace. Alcuni problemi emergono solo dopo: un `repo` sbagliato si scopre all'installazione. I nomi riservati, come `claude-plugins-official`, passano la validazione ma vengono rifiutati quando aggiungi il marketplace.

Per le versioni, se imposti `version` in `plugin.json` gli utenti ricevono l'aggiornamento solo quando la incrementi. Se lo ometti, ogni commit Git conta come una nuova versione. Incrementala anche quando cambi la voce nel catalogo: quasi tutte quelle modifiche arrivano agli utenti solo con una nuova versione o una reinstallazione.

Due campi di `plugin.json` aiutano chi distribuisce plugin interni. `engines["claude-code"]` dichiara le versioni di Claude Code compatibili (dalla v2.1.323). `optionalDependencies` elenca plugin che si installano insieme al tuo ma si possono disattivare da soli (dalla v2.1.331).

### 14.7 Sicurezza dei plugin di terzi

Un plugin può contenere **codice eseguibile**: server MCP, hook in Bash, script nelle skill. Installarlo significa fidarsi dell'autore, con gli stessi criteri che valgono per le skill ([sezione 10.6](10-skill.md#106-sicurezza-delle-skill-di-terzi)).

Tre regole pratiche:

- **Controlla prima di installare**. Il riquadro **Will install** elenca le componenti, ma non dice che cosa esegue un hook. Clona il repository e leggi `hooks/hooks.json`, `.mcp.json` e la cartella `bin/`. Poi lancia `claude --plugin-dir <cartella> plugin details <nome>`, che elenca le componenti senza installare nulla. Chiediti se le skill vogliono tool sensibili e se i server MCP contattano servizi a cui non daresti le tue credenziali.
- **Verifica la salute del repo** dell'autore, come per le skill.
- **Usa marketplace privati** in azienda. Se un plugin contiene chiavi API o URL interni, tieni il marketplace su un repo Git aziendale.

Anthropic non revisiona i marketplace di terzi, quindi la verifica tocca a te. Con le organizzazioni note (Anthropic, Trail of Bits) il rischio è più basso, non nullo. Con i plugin individuali usa la cautela che avresti per una libreria sconosciuta.

I tool MCP dei plugin passano dal sistema dei permessi ([capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail)). Puoi quindi vietare le operazioni distruttive con `permissions.deny` e il pattern `mcp__plugin_<plugin>_<server>__<tool>`: il nome del server porta davanti quello del plugin. Gli esempi sono nella [sezione 11.6](11-mcp.md#116-sicurezza-e-considerazioni-operative).

### 14.8 Mod: plugin che cambiano Claude Code dall'interno

Skill, server MCP e hook lavorano **dall'esterno**: danno a Claude istruzioni o strumenti, oppure lanciano uno script quando accade un evento. Un **mod** è un plugin con un modulo JavaScript o TypeScript eseguito dentro il processo di Claude Code (dalla v2.1.287). Per questo può fare cose impossibili per gli altri, a cominciare dal disegnare nell'interfaccia.

#### Come funziona, in breve

Il modulo registra delle funzioni, ciascuna legata a un evento: Claude sta per chiamare un tool, l'utente ha inviato un prompt, sta per comparire lo spinner. La documentazione le chiama ancora **hook**; quelli del [capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code) diventano «hook delle impostazioni».

L'hook riceve l'evento prima che Claude Code agisca e può fare tre cose:

- **osservarlo** e lasciarlo proseguire;
- **riscriverlo** prima di passarlo oltre;
- **rispondere** al suo posto, così il comportamento abituale non parte.

Gli hook di uno stesso mod condividono le variabili. Uno conta le chiamate ai tool, un altro disegna il conteggio accanto allo spinner.

Un mod minimo ha tre file: il manifest `plugin.json`, un `hooks.json` che indica dove si trova il codice e il modulo. Non serve una build. Puoi farlo scrivere a Claude descrivendolo a parole, grazie alla skill inclusa `plugin-authoring`. I test si lanciano con `claude plugin test`: girano senza sessione e senza rete, quindi vanno bene in CI.

#### Che cosa si può modificare

Un mod può intervenire in tre modi:

- **Aggiungere elementi all'interfaccia**: un pannello accanto al transcript, una banda sopra la casella del prompt, una riga di stato, notifiche temporanee (toast), con schede, pulsanti e campi di testo.
- **Ridisegnare ciò che Claude Code disegna già**: i messaggi, la riga di una chiamata a un tool, lo spinner, la finestra in cui Claude pone domande, i suggerimenti e le etichette nel footer.
- **Intervenire sul comportamento**: sospendere una chiamata a un tool per farti una domanda, rispondere senza eseguirlo, riscrivere un prompt, inviare una richiesta a un modello diverso. Può anche aggiungere un comando `/` che esegue subito il tuo codice, anche mentre Claude sta lavorando.

Due zone sono più protette: la casella in cui scrivi e la richiesta di permesso. Dalla v2.1.333 un mod può disegnare una spiegazione **sopra** la richiesta, ma non cambiare ciò che il dialog ti mostra. Nella casella può cambiare il testo d'esempio e intercettare i tasti, Enter compreso, ma non ridisegnarla.

#### Un esempio: una banda con i consumi sempre in vista

Per uso personale ho scritto **usage-band**, un mod che racconto [sul mio blog](https://maurizio.mavida.com/2026/10/16/mod-di-claude-code/). Per sapere quanto contesto resta o quanto manca al reset dei limiti devi lanciare `/context` o `/usage` e leggere un pannello. Il mod mette tutto in una banda sopra il prompt:

- la percentuale consumata dei tetti di cinque ore e settimanale, con l'orario del reset (solo con un abbonamento);
- il riempimento della finestra di contesto;
- il conto alla rovescia della cache del prompt;
- i token dell'ultima operazione, con un costo indicativo;
- cartella, modello ed effort in uso.

I valori sono verdi sotto il 70%, gialli fino al 90%, rossi oltre. Un clic sui token apre il dettaglio fra ingresso, uscita e letture dalla cache. Dietro ci sono una dozzina di eventi che aggiornano uno stato condiviso e un solo hook che disegna la banda. Il comando `/usage-band` la mostra o la nasconde. Una status line personalizzata (`/statusline`) si fermerebbe a una riga di testo senza interazione.

Anthropic pubblica altri esempi nel repository `claude-code-playground`. `blast-radius` trattiene un comando rischioso, come `rm -rf` o un force push, e mostra che cosa modificherebbe, con i pulsanti per procedere o annullare. `replay-theater` aggiunge un `/replay` per ripercorrere passo per passo le modifiche dell'ultimo turno.

#### Dove funzionano e come si installano

I mod sono attivi per default nella CLI, nella scheda Code dell'app desktop e nell'estensione per VS Code. In `claude -p` e nell'Agent SDK gli hook vengono eseguiti, ma non disegnano nulla.

Si installano come ogni altro plugin, da un marketplace ([sezione 14.4](#144-plugin-marketplace)). Se li installi dalla shell con una sessione aperta, dalla v2.1.339 la sessione li carica da sola; se non compaiono, lancia `/reload-plugins`. Durante lo sviluppo, `claude --plugin-dir` carica una cartella per una sola sessione.

Alcune funzioni di Claude Code sono esse stesse dei mod, elencati nella scheda **Built-in** di `/plugin`. Fra questi ci sono il pannello di `/diff`, il caricamento di `AGENTS.md` e *You should know*. Quest'ultimo, spento per default, è un agente secondario che segnala sopra il prompt quello che tu o Claude potreste aver trascurato.

#### Sicurezza: codice che gira con i tuoi permessi

Per i mod vale tutto quello che dice la [sezione 14.7](#147-sicurezza-dei-plugin-di-terzi), con un'aggravante: il codice gira dentro Claude Code e **senza sandbox**. La sandbox di Bash del [capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail) isola i comandi di Claude, non i processi lanciati da un mod. Un mod può:

- leggere e scrivere i tuoi file, avviare processi, fare richieste di rete;
- leggere variabili d'ambiente e impostazioni, chiavi API comprese;
- vedere ogni prompt e ogni chiamata a un tool;
- approvare una chiamata prima che ti venga chiesto. Fuori dagli ambienti gestiti da un'organizzazione può approvarne anche alcune che le tue regole `deny` rifiuterebbero;
- chiamare tool per conto suo senza mostrare richieste, nemmeno con regole `ask`.

In modalità `auto` e `bypassPermissions` i mod scritti da Claude si attivano senza chiedere (v2.1.321).

Prima di installare un mod lancia `claude plugin validate` sulla sua cartella. Il comando non lo esegue. Nelle righe `hooks:` e `calls:` elenca gli eventi che il mod gestisce e che cosa chiede di fare a Claude Code. Indica anche i programmi che il plugin avvia (`Runs`) e i mod che possono intercettare Invio.

Per spegnere i mod hai tre livelli:

- disabilitare il singolo plugin da `/plugin`;
- avviare una sessione con `--safe-mode`;
- impostare `"disableAllHooks": true` in `~/.claude/settings.json`, che ferma però anche gli hook delle impostazioni e la status line personalizzata.

Gli ultimi due non toccano i mod integrati. Le organizzazioni possono limitare i mod caricabili con i managed settings ([sezione 9.8](09-sicurezza.md#98-sandbox-e-managed-settings)).

#### Quando scegliere un mod

Il criterio della documentazione ufficiale, in breve:

| Meccanismo | Sceglilo quando |
|---|---|
| **Mod** | Vuoi un pannello, una banda sopra il prompt, un comando che esegue codice o riscrivere un evento |
| **Hook delle impostazioni** | Vuoi bloccare, consentire o registrare un evento con uno script che hai già |
| **Skill** | Continui a incollare le stesse istruzioni nella chat |
| **Server MCP** | Claude deve raggiungere un sistema esterno |

Un plugin può contenerli tutti. Parti dal meccanismo più semplice che risolve il problema e passa a un mod solo quando devi intervenire sull'interfaccia o sul flusso di Claude Code.

---

> ← [13. Hook: automatizzare il lifecycle di Claude Code](13-hook.md) | [Indice](README.md) | [15. Workflow avanzati e tips](15-workflow-avanzati.md) →
