# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [3. Il primo progetto end-to-end](03-primo-progetto.md) | [Indice](README.md) | [5. Plan Mode: pensare prima di scrivere](05-plan-mode.md) →

---

## 4. Comandi e scorciatoie essenziali

Claude Code si comanda scrivendo: non ha menu a discesa né pulsanti. Questo capitolo spiega prima le tre famiglie di comandi, poi quelli che userai ogni giorno.

### 4.1 La sintassi a comandi: perché funziona così

Le tre famiglie agiscono in momenti diversi:

- **Flag CLI**, passati a `claude` da terminale: `claude --continue`, `claude -p "prompt"`, `claude --model sonnet`. Decidono come si avvia una sessione.
- **Slash command**, digitati dentro la sessione: `/init`, `/clear`, `/plan`, `/model`. Cambiano lo stato o eseguono un'azione.
- **Scorciatoie da tastiera**: `Shift+Tab`, `Esc Esc`, `Alt+P`. Cambiano modi e impostazioni mentre lavori.

Senza un menu, come scopri che cosa esiste? Digita `/` da solo nella sessione: si apre un elenco filtrabile di tutti gli slash command, compresi quelli dei plugin e i tuoi. Con `/co` restano, tra gli altri, `/compact`, `/config`, `/copy`, `/continue` e `/cost`. Per i flag c'è `claude --help` da terminale.

È lo stesso principio di git, vim e SQL: **efficienza maggiore della scopribilità**. La prima volta imparare un comando costa più di un clic. Poi lo digiti in mezzo secondo, cento volte al giorno.

> **Comandi e richieste.** Pensa al prompt come a una shell: in bash digiti `git status`, in Claude Code digiti `/context`. Quasi tutti i comandi built-in e le scorciatoie sono **deterministici**: agiscono sulla sessione senza passare dal modello. Le skill invocate come slash command, per esempio `/code-review` o `/simplify`, sono invece prompt che il modello esegue ([sezione 4.4](#44-slash-command-il-cuore-della-sessione-interattiva)).

Tre prefissi completano la sintassi (sezione 4.8). Sono `@` per citare un file o un subagent (vedi [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)), `!` per eseguire una riga di shell, `/` per i comandi.

> **I comandi cambiano spesso.** Erano una trentina a metà 2025; a dicembre 2026 la reference ufficiale ha circa 130 voci, skill incluse. Qui trovi i più stabili e usati. Per l'elenco completo ci sono `claude --help` da terminale, `/help` o `/` in sessione e la [CLI reference ufficiale](https://code.claude.com/docs/en/cli-reference).

### 4.2 Flag CLI essenziali

Questi sono i flag di uso quotidiano. Più sotto trovi i dettagli dei più importanti.

**Aprire o riprendere una sessione**

| Flag | Cosa fa |
|---------|------------|
| `claude` | Avvia una sessione interattiva |
| `claude "prompt"` | Avvia con un prompt iniziale già scritto |
| `claude --continue` (`-c`) | Riprende l'ultima sessione della directory |
| `claude --resume` (`-r`) | Apre un picker delle sessioni passate per scegliere |

**Regolare la sessione**

| Flag | Cosa fa |
|---------|------------|
| `claude --model <nome>` | Sceglie il modello (es. `sonnet`, `opus`, `haiku`, `fable`, `best`, `opusplan`) |
| `claude --permission-mode <modo>` | Avvia in un modo di permessi specifico (`manual` o `default`, che sono lo stesso modo, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) |
| `claude --add-dir <path>` | Aggiunge directory di lavoro accessibili oltre alla `cwd` |
| `claude --dangerously-skip-permissions` | Salta tutte le conferme. Solo in ambienti isolati (vedi capitolo 9) |

**Script e informazioni**

| Flag | Cosa fa |
|---------|------------|
| `claude --print "prompt"` (`-p`) | Headless: esegue, stampa ed esce |
| `claude --output-format <fmt>` | Formato output: `text`, `json`, `stream-json` (per pipeline CI/CD) |
| `claude --version` (`-v`) | Mostra la versione installata |
| `claude --help` (`-h`) | Lista i flag principali |

#### `-p` / `--print`: modalità headless

Esegue un solo prompt, stampa il risultato ed esce, senza aprire una sessione interattiva. È la base di ogni integrazione CI/CD:

```bash
# Esempio: review automatica delle modifiche di una PR
claude -p "Review the changes in this PR and flag any security issues" \
       --output-format json > review.json

# Pipeline: passare un file via stdin
cat changelog.md | claude -p "Riassumi questo changelog in 5 bullet points"
```

Con `--output-format json` l'output è strutturato e lo step successivo della pipeline può leggerlo. Per limitare l'esecuzione ci sono `--max-turns` e `--max-budget-usd` (sezione 4.3).

#### `-c` / `--continue` e `-r` / `--resume`

Riprendono una conversazione in due modi diversi:

- `claude -c` riapre l'ultima sessione di questa directory. Ti serve quando hai chiuso il terminale dieci minuti fa.
- `claude -r` apre l'elenco delle sessioni passate, con nome, data e primo prompt. Ti serve per ritrovare la conversazione di tre giorni fa sul refactor del modulo auth.

Entrambi accettano anche un prompt, per ripartire con una richiesta nuova. Con `-r` va scritto dopo il nome o l'ID della sessione:

```bash
claude -c "Continua dal punto del refactor: ora aggiungi i test"
claude -r "refactor-auth" "Ora aggiungi i test"
```

#### `--model` e i suoi alias

Gli alias sono `sonnet`, `opus`, `haiku` e `fable`. A questi si aggiungono `best`, che usa lo stesso modello di `opus`, e la modalità ibrida `opusplan` (vedi [capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)). Ogni alias passa da solo al modello più recente della famiglia: lo stesso `--model sonnet` fra un mese può puntare a una versione diversa. I modelli di oggi sono nella [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude).

In CI/CD, dove il risultato deve essere **riproducibile**, usa l'ID completo, come `claude-sonnet-5-6` o `claude-opus-5-6`. Dalla generazione 4.6 in poi anche gli ID senza data indicano una versione fissa.

### 4.3 Flag CLI avanzati

Sono flag specialistici, raggruppati per scenario. L'elenco aggiornato è nella [CLI reference](https://code.claude.com/docs/en/cli-reference).

**Script e pipeline**

| Categoria | Flag principali | Quando ti servono |
|----|---------|-------|
| Esecuzione limitata | `--max-turns N`, `--max-budget-usd X` | Limitare costo o profondità in modalità headless |
| Output strutturato | `--output-format json` o `stream-json`, `--json-schema <schema>`, `--include-hook-events` | Parsing automatico in pipeline, validazione schema |
| Performance | `--bare`, `--exclude-dynamic-system-prompt-sections` | Avvio veloce per gli script, uso migliore della cache |
| Diagnostica | `--debug`, `--verbose`, `--debug-file <path>`, `--safe-mode` | Capire perché un hook o un server MCP non funziona; `--safe-mode` avvia senza customizzazioni (CLAUDE.md, skill, hook, MCP) |

**Sessioni**

| Categoria | Flag principali | Quando ti servono |
|----|---------|-------|
| Sessioni avanzate | `--fork-session`, `--session-id <UUID>`, `--name "<nome>"` (`-n`), `--no-session-persistence` | Diramare una sessione, sceglierne l'ID, non salvarla su disco |
| Sessioni cloud e remote | `--cloud "task"` (il vecchio `--remote` è un alias deprecato), `--remote-control [nome]` (`--rc`), `--teleport`, `--from-pr <numero>` | Avviare sessioni cloud, controllare quella locale da claude.ai, riportarle nel terminale |
| Worktree e team | `--worktree <name>` (`-w`), `--tmux`, `--teammate-mode` | Lavoro parallelo su branch isolati con git worktree |

**Modello, istruzioni e tool**

| Categoria | Flag principali | Quando ti servono |
|----|---------|-------|
| Effort/thinking | `--effort <livello>`: `low`, `medium`, `high`, `xhigh`, `max`, `ultracode` | Scegliere fra velocità e profondità |
| System prompt | `--system-prompt "..."`, `--append-system-prompt "..."`, `--system-prompt-file <path>` | Personalizzare o estendere le istruzioni di sistema |
| Subagent inline | `--agent <nome>`, `--agents '{"name":{"description":"...","prompt":"..."}}'` | Definire subagent al volo senza creare file |
| MCP e plugin | `--mcp-config <path>`, `--strict-mcp-config`, `--plugin-dir <path>`, `--tools "Read,Edit"`, `--allowedTools`, `--disallowedTools` | Configurazione fine di tool e integrazioni |

Ci sono poi i **subcomandi**, che di norma non aprono una sessione interattiva. Questo è il quadro a dicembre 2026.

**Installazione e accesso**

| Subcomando | Cosa fa |
|--------|----------|
| `claude doctor` | Diagnostica dell'installazione |
| `claude install [versione]`, `claude update` | Installa o aggiorna la CLI |
| `claude auth login`, `logout`, `status` | Gestisce l'autenticazione |
| `claude setup-token` | Crea un token di lunga durata per la CI |

**Configurazione e dati**

| Subcomando | Cosa fa |
|--------|----------|
| `claude plugin <subcommand>`, `claude mcp <subcommand>` | Gestiscono plugin e server MCP |
| `claude import [source]` | Importa la configurazione di Codex, Gemini CLI o Cursor |
| `claude auto-mode defaults`, `config`, `reset` | Mostrano o ripristinano le regole del classifier dell'auto mode |
| `claude purge [path]` | Cancella i dati locali di un progetto (transcript, attività, cronologia); con `--dry-run` mostra prima che cosa eliminerebbe |

**Sessioni in background e review**

| Subcomando | Cosa fa |
|--------|----------|
| `claude agents` | Apre l'*agent view*, da cui segui e lanci sessioni parallele |
| `claude attach <id>`, `claude logs <id>`, `claude stop <id>`, `claude respawn <id>`, `claude rm <id>` | Gestiscono le sessioni in background una per una dalla shell; dopo `rm` la conversazione resta in `claude --resume` |
| `claude ultrareview [target]` | La review nel cloud in modalità non interattiva; in sessione si usa `/code-review ultra` |

### 4.4 Slash command: il cuore della sessione interattiva

Quando digiti `/` vedi insieme comandi di quattro origini diverse:

- **Comandi built-in** (`/init`, `/clear`, `/compact`, `/plan`, `/model`, `/hooks`): fanno parte del programma.
- **Skill** (`/code-review`, `/simplify`, `/loop`, `/batch`): sono istruzioni scritte per il modello, spiegate nel [capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione). Si invocano con la stessa sintassi.
- **Comandi custom**: li scrivi tu in `.claude/commands/`. È il formato più vecchio, oggi fuso nelle skill ma ancora funzionante (sezione 15.6, [Custom slash command](15-workflow-avanzati.md#156-custom-slash-command)).
- **Prompt MCP**: li espongono i server MCP installati, nel formato `/mcp__<server>__<prompt>`.

### 4.5 Slash command essenziali

Questi sono i comandi che incontrerai più spesso. Per tutti gli altri lancia `/help` in sessione o apri la [reference ufficiale](https://code.claude.com/docs/en/commands).

**Progetto e contesto**

| Comando | Cosa fa |
|-------|--------------|
| `/init` | Genera `CLAUDE.md` analizzando il progetto |
| `/plan [descrizione]` | Entra in Plan Mode (niente modifiche ai file) |
| `/clear [nome]` | Nuova conversazione a contesto vuoto; il nome etichetta quella vecchia in `/resume` (alias: `/reset`, `/new`) |
| `/compact [istruzioni]` | Comprime la conversazione in un sommario |
| `/context [all]` | Visualizza l'uso del contesto con suggerimenti; `all` espande il dettaglio |
| `/memory` | Gestisce Auto Memory e apre i file `CLAUDE.md` |

**Modello, costi e impostazioni**

| Comando | Cosa fa |
|-------|--------------|
| `/model [nome]` | Cambia modello e lo salva come default per le sessioni successive |
| `/effort [livello]` | Imposta effort: da `low` a `xhigh`, `max`, `auto`; anche `status` e `ultracode` |
| `/fast`, `/fast on`, `/fast off` | Attiva o disattiva la fast mode: sull'API Anthropic solo con Fable 5.2, Opus 5.5 e Opus 5; in abbonamento consuma crediti di utilizzo |
| `/usage` | Costo sessione, limiti del piano, statistiche (alias: `/cost`, `/stats`) |
| `/config [chiave=valore]` | Apre le impostazioni (tema, modello, output style); con `chiave=valore` ne cambia una senza aprirle |
| `/hooks` | Mostra gli hook configurati, in sola lettura |

**Riprendere o diramare una conversazione**

| Comando | Cosa fa |
|-------|--------------|
| `/resume [sessione]` | Riprende una conversazione (alias: `/continue`) |
| `/rename [nome]` | Rinomina la sessione corrente per ritrovarla in `/resume`; senza nome ne genera uno dalla conversazione |
| `/rewind` | Riavvolge codice e conversazione a un checkpoint (alias: `/checkpoint`, `/undo`) |
| `/branch [nome]` | Crea un branch della conversazione corrente e ti ci sposta |
| `/fork [prompt]` | Copia la conversazione in una nuova sessione in background |
| `/subtask <task>` | Affida un compito laterale a un subagent che eredita la conversazione |

**Durante il lavoro**

| Comando | Cosa fa |
|-------|--------------|
| `/btw [domanda]` | Domanda laterale che resta fuori dalla conversazione; senza domanda riapre l'ultima |
| `/tasks` | Lavoro in background della sessione: subagent (anche finiti), task programmati, `/loop`, goal e fork; `x` ferma una voce (alias: `/bashes`) |
| `/recap` | Riepilogo in una riga della sessione corrente |
| `/help` | Lista tutti i comandi disponibili |
| `/exit` o `/quit` | Chiude la sessione |

**Modifiche e risultati**

| Comando | Cosa fa |
|-------|--------------|
| `/diff` | Mostra le modifiche non committate e quelle di ogni turno, con una scheda per repository |
| `/code-review [livello]` | Review del diff o di una PR; `ultra` la esegue nel cloud (alias: `/review`) |
| `/security-review` | Cerca vulnerabilità nelle modifiche del branch rispetto al branch di default di `origin` |
| `/copy [N]` | Copia l'ultima risposta negli appunti; con `N` la N-esima dalla fine. Se contiene blocchi di codice ti fa scegliere quali (`w` salva su file, utile via SSH) |

> Se uno di questi comandi non compare nell'elenco, prova prima ad aggiornare con `claude update`.

#### `/init` — generare CLAUDE.md per un progetto nuovo

È il primo comando da lanciare su un repository nuovo. Dalla root del progetto analizza struttura, file di configurazione e dipendenze, poi scrive una bozza di `CLAUDE.md` da rifinire a mano. I dettagli sono nel capitolo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory).

#### `/plan` e Plan Mode

Claude analizza il progetto, può lanciare comandi shell di esplorazione e propone un piano. Non modifica i file finché non approvi. È il modo più sicuro di affrontare un lavoro grosso, e ha un capitolo suo: [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere).

#### `/clear`, `/compact`, `/context` — gestione del contesto

Il tema è trattato nel capitolo [8. Gestione del contesto](08-contesto.md#8-gestione-del-contesto). I tre comandi:

- `/clear` azzera tutto e riparte da una sessione pulita.
- `/compact` riassume la conversazione, conserva le decisioni chiave e libera token.
- `/context` mostra quanto contesto stai usando.

Un esempio:

```
[Dopo aver letto 30 file e fatto un refactor pesante]
/context
> Context usage: 55% (220k / 400k token)
>   Tool results: 160k (file letti, output di build)
>   Conversation: 48k

/compact mantenendo la decisione di usare Repository pattern
> [conversazione compressa, contesto liberato]
```

#### `/memory` — Auto Memory

Elenca i file `CLAUDE.md` e li apre, attiva o disattiva Auto Memory e apre la cartella delle memorie. Per sapere quali file sono stati caricati usa `/context all`. Vedi il capitolo [7. Memoria persistente](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory).

#### `/agents` — subagent

Oggi `/agents` si limita a ricordarti come si creano i subagent: chiedendolo a Claude, oppure scrivendo i file in `.claude/agents/` (progetto) o `~/.claude/agents/` (utente). Il wizard interattivo non c'è più. Il resto è nel capitolo [12. Subagent](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato).

Per vedere i subagent della sessione, compresi quelli già terminati, usa `/tasks`. Dove è attiva la messaggistica fra sessioni c'è anche `/list-agents` (alias `/peers`), che elenca subagent, teammate e altre sessioni a cui Claude può scrivere.

#### `/hooks` — ispezione configurazione hook

Per ogni evento mostra quanti hook sono registrati e da quale file di settings arrivano. È in sola lettura: per modificarli apri `settings.json`. Vedi il capitolo [13. Hook](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code).

#### `/model` e `/effort` — scegliere il modello giusto

`/model` apre l'elenco dei modelli e cambia quello in uso. Con `Enter` la scelta diventa il default delle sessioni successive, con `s` vale solo per quella corrente. Il flag `--model` e la variabile `ANTHROPIC_MODEL` valgono sempre per una sola sessione. Per `opusplan` vedi il capitolo [5. Plan Mode](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere).

`/effort` regola quanto il modello ragiona: un livello più alto costa di più e richiede più tempo. Il default è `medium` su tutti i modelli dietro gli alias di oggi ([sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude)). Funziona così:

- Il livello si salva **per modello**, quindi ognuno conserva il proprio. Quello salvato per Opus 5.5 o Sonnet 5.5 non passa ai 5.6.
- `Enter` nello slider, o un livello scritto dopo `/effort`, lo salva come default. Con `s` vale solo per la sessione corrente.
- `Shift+↑` e `Shift+↓` lo alzano o lo abbassano senza aprire lo slider ([sezione 4.7](#47-scorciatoie-da-tastiera)).
- `max` vale solo per la sessione in corso. `auto` cancella il livello salvato e torna al default, `/effort status` mostra quello in uso.
- **Ultracode** è un interruttore a parte, non un livello. Quando è attivo, Claude affida i compiti sostanziosi a un [workflow dinamico](15-workflow-avanzati.md#1511-orchestrazione-su-larga-scala-i-workflow-dinamici) (sezione 15.11). Si accende e si spegne con `Tab` nello slider o con `/effort ultracode [on|off]`.

Per ragionare di più su un solo turno scrivi `ultrathink` nel prompt. Sui modelli recenti Claude Code esegue quel turno a effort `xhigh`, poi torna al livello della sessione. Se non vuoi questa parola chiave, imposta `CLAUDE_CODE_DISABLE_ULTRATHINK=1`.

#### `/rewind`, `/branch`, `/fork` — checkpoint conversazionale

Servono a tornare indietro o a provare una strada diversa:

- `/rewind` riporta codice e conversazione a un **punto precedente**, oppure riassume la conversazione dal messaggio che scegli. Usalo quando un percorso si è rivelato sbagliato.
- `/branch [nome]` crea un **ramo** della conversazione e ti ci sposta. L'originale resta intatta e la ritrovi con `/resume`.
- `/fork [prompt]` copia la conversazione in una **nuova sessione in background**, visibile in `claude agents`. Tu continui in quella corrente.

Se invece vuoi che il risultato torni qui, usa `/subtask <task>`: affida il lavoro a un subagent che eredita la conversazione. La scelta fra questi comandi è ripresa in [Fork della conversazione](15-workflow-avanzati.md#1510-fork-della-conversazione) (sezione 15.10).

#### `/btw` — la domanda laterale

Ti permette di fare una domanda che non entra nella conversazione. Claude risponde in base al contesto attuale, senza usare tool:

```
/btw che differenza c'è tra @wordpress/scripts e @wordpress/create-block?
> [Claude risponde a memoria, niente file letti, niente edit]
```

Va bene per un chiarimento veloce durante un compito lungo. Senza argomenti riapre l'ultimo scambio, e le risposte precedenti si sfogliano con `Shift+←` e `Shift+→` (oppure `[` e `]`) e si cancellano con `x`. Lo storico sparisce quando chiudi Claude Code.

#### `/code-review` — trovare i bug prima del commit

È una skill bundled ([capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione)) che cerca **bug di correttezza** nelle modifiche del tuo branch. Sulla maggior parte dei modelli segnala solo quelli e le violazioni del tuo `CLAUDE.md`. Per riusi mancati, semplificazioni e inefficienze c'è `/simplify`, che applica le pulizie senza cercare bug. `/verify` avvia invece l'applicazione e controlla che una modifica funzioni davvero.

La review gira in un subagent in background, con una finestra di contesto propria. Tu continui a lavorare, e i risultati arrivano nella conversazione quando sono pronti. Funziona su ogni piano e consuma l'utilizzo della sessione, come qualunque altra richiesta.

Il comando accetta tre indicazioni, in quest'ordine:

- Il livello, da `low` a `max`. Con `low` vedi solo le segnalazioni più sicure, da `medium` in su la copertura si allarga. Se non lo scrivi, Claude Code riusa l'ultimo che hai digitato, anche in un'altra sessione, e ti avvisa. `ultra` sposta la review nel cloud ([sezione 4.6](#46-slash-command-per-workflow-specifici)).
- I flag, spiegati qui sotto.
- Che cosa rivedere: il numero di una pull request, un branch, un intervallo di commit o un percorso. Se non lo indichi, sulla maggior parte dei modelli la review confronta tutto il branch con quello di default. Aggiunge le modifiche non committate, ma solo ai file già tracciati. Con i branch impilati di Graphite o git-town guarda solo quello corrente.

```
# Review del branch corrente, con il livello usato l'ultima volta
/code-review

# Copertura ampia sulla pull request 1234
/code-review high 1234

# Solo src/auth, applicando subito le correzioni
/code-review medium --fix src/auth

# Gli ultimi 15 commit, senza limite di segnalazioni
/code-review --max-findings all HEAD~15..HEAD

# Anche i rilievi minori e i bug che c'erano già
/code-review --include-nits --include-pre-existing
```

Sui modelli Fable e da Opus 5.5 in poi, sotto il livello `max`, la review nasconde i **rilievi minori** e i bug preesistenti. Se non segnala nulla, quindi, qualcosa può esserci lo stesso: i due flag dell'ultimo esempio lo mostrano. I problemi di sicurezza e le violazioni di `REVIEW.md` compaiono sempre.

Altri due flag decidono che fine fanno le segnalazioni:

- `--fix` chiede a Claude di correggere i file, rispettando la tua modalità di permesso. Le modifiche arrivano da un subagent e `/rewind` non le annulla tutte: per tornare indietro usa git.
- `--comment` pubblica le segnalazioni come commenti inline sulla pull request GitHub, oppure come nota su una merge request GitLab tramite la CLI `glab`.

Le regole di review del team vanno in un file **`REVIEW.md`** nella radice del repository. Puoi aggiungerne altri nelle sottocartelle, per le modifiche che le riguardano. Claude Code legge la versione che sta sul branch di default di `origin`, aggiornata all'ultimo fetch. Finché il file è solo sul tuo branch, non ha effetto.

Se scrivi una skill di progetto chiamata `code-review`, prende il posto di quella inclusa. Per impedire a Claude di avviare la review di sua iniziativa, imposta `"code-review": "user-invocable-only"` dentro `skillOverrides` in `settings.json`.

#### `/security-review` — le vulnerabilità del branch

Confronta il tuo branch con quello di default del remote `origin` e cerca i rischi tipici: injection, problemi di autenticazione e autorizzazione, dati sensibili esposti. Claude può lanciarlo anche da una richiesta in linguaggio naturale («controlla la sicurezza di queste modifiche prima della PR»): in quel caso può chiederti prima conferma.

```
# Prima di aprire la pull request
/security-review
```

Il comando ha bisogno di `origin/HEAD`, il riferimento che indica il branch di default del remote. In un clone completo c'è sempre, mentre manca nei checkout a branch singolo, in molte pipeline di CI e nei repository senza `origin`. In quei casi vedi l'errore `ambiguous argument 'origin/HEAD...'`. Se il remote esiste, crea il riferimento:

```bash
# Chiede al remote quale sia il suo branch di default
git fetch origin
git remote set-head origin --auto

# In alternativa, indicandolo esplicitamente
git remote set-head origin main
```

Trova le sviste più comuni, ma non sostituisce un audit di sicurezza. La difesa principale restano i permessi e i guardrail del [capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail).

### 4.6 Slash command per workflow specifici

Gli altri comandi, raggruppati per categoria. I dettagli di ognuno sono nella [reference ufficiale](https://code.claude.com/docs/en/commands).

**Revisione del codice**

| Categoria | Comandi |
|----|----------|
| Review nel cloud | `/code-review ultra` (alias `/ultrareview`), `/autofix-pr [prompt]` |
| Code review e verifica locale | `/code-review [livello] [--fix] [--comment]` (alias `/review`), `/security-review`, `/simplify`, `/verify`, `/run` |
| Pull request | `/ship` apre la PR, la rivede e corregge CI e commenti; `/steward` segue una PR già aperta. Il merge resta a te ([sezione 15.13](15-workflow-avanzati.md#portare-avanti-una-pull-request-ship-e-steward)) |

**Lavoro in sessione**

| Categoria | Comandi |
|----|----------|
| Esecuzione e batch | `/batch <istruzione>`, `/loop [interval] [prompt]`, `/schedule [descrizione]` (alias `/routines`), `/goal [condizione]`, `/deep-research <domanda>` |
| Lavoro in background | `/tasks` (alias `/bashes`), `/background` (alias `/bg`), `/stop`, `/workflows` |
| Modello e contesto | `/autocompact [token]`, `/add-dir <path>` |
| Artifact (dove disponibili) | `/artifacts`, `/design [brief]`, `/slides [brief]` |
| Esportazione | `/export [filename]`, `/copy [N]` |

**Configurare Claude Code**

| Categoria | Comandi |
|----|----------|
| Permessi e configurazione | `/permissions` (alias `/allowed-tools`), `/sandbox`, `/fewer-permission-prompts`, `/auto-mode-setup`, `/update-config [richiesta]` |
| MCP, plugin e skill | `/mcp`, `/plugin` (alias `/plugins`), `/reload-plugins`, `/skills`, `/reload-skills`, `/skill-doctor` |
| Esperienza terminale | `/theme`, `/output-style`, `/keybindings`, `/terminal-setup`, `/tui classic` o `/tui fullscreen`, `/focus`, `/cd <dir>`, `/statusline`, `/color` |
| Accessibilità e input | `/voice`, con modo facoltativo `hold`, `tap` o `off` |
| Diagnostica e troubleshooting | `/doctor`, `/debug [descrizione]`, `/usage` |

**Account e altri ambienti**

| Categoria | Comandi |
|----|----------|
| Integrazione IDE/web | `/ide`, `/desktop` (alias `/app`), `/teleport` (alias `/tp`), `/web-setup`, `/remote-control` (alias `/rc`), `/remote-env`, `/chrome` |
| Migrazione e integrazioni | `/import [sorgente]` (da Codex, Gemini CLI o Cursor), `/install-github-app`, `/install-slack-app`, `/setup-bedrock`, `/setup-vertex` |
| Auth, profilo e limiti | `/login`, `/logout`, `/privacy-settings`, `/upgrade`, `/usage-credits` |
| Stato e statistiche | `/status`, `/insights`, `/changelog` (alias `/release-notes`), `/team-onboarding` |
| Apprendimento e feedback | `/powerup`, `/feedback`, `/bug` |

### 4.7 Scorciatoie da tastiera

#### Modi di permesso (il ciclo principale)

`Shift+Tab` passa da un modo di permesso all'altro, in quest'ordine: `default` (che l'indicatore chiama *Manual*), `acceptEdits`, `plan`. Se sono disponibili seguono `bypassPermissions` e `auto`. Da `auto` la prima pressione riporta a `default`.

Le sessioni interattive partono in `auto` su tutti i piani, quindi per arrivare a **Plan Mode** servono tre pressioni. Da `default` ne bastano due. Per uscirne, premi finché non torni al modo voluto: quello attivo è sempre indicato sotto il prompt. Davanti al menu di approvazione, invece, `Shift+Tab` **approva il piano**: premi prima `Esc` ([capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)). Su Windows, se il terminale non riconosce `Shift+Tab`, usa `Alt+M`.

#### Modello e thinking

| Scorciatoia | Azione |
|----|-------|
| `Alt+P` (`Option+P` su macOS) | Apre l'elenco dei modelli senza cancellare il prompt in corso |
| `Alt+T` (`Option+T` su macOS) | Attiva o disattiva l'extended thinking; nessun effetto su Fable, Haiku 5.5 e, dalla 5.5 in poi, Opus e Sonnet, che ragionano sempre |
| `Alt+O` (`Option+O` su macOS) | Attiva o disattiva la fast mode, sugli stessi modelli di `/fast` ([sezione 4.5](#45-slash-command-essenziali)) |
| `Shift+↑` / `Shift+↓` | Alza o abbassa di un livello l'effort, solo per la sessione corrente (dalla v2.1.354) |
| `Ctrl+X` poi `=` o `-` | Lo stesso, per i terminali che non trasmettono `Shift+↑` (Apple Terminal, Git Bash, Konsole) |

Le scorciatoie dell'effort non funzionano con il Claude apps gateway, né sull'API Anthropic se hai spento la telemetria. Su macOS `Option+P` richiede *Option as Meta key* nelle impostazioni del terminale, `Option+T` no.

#### Sessione e flusso

**Interrompere e uscire**

| Scorciatoia | Azione |
|----|-------|
| `Ctrl+C` | Interrompe l'operazione in corso; a riposo, la prima pressione svuota l'input e la seconda esce |
| `Ctrl+D` | A input vuoto esce dalla sessione: la prima pressione chiede conferma, la seconda entro 800 ms chiude. Con del testo cancella il carattere dopo il cursore |
| `Esc` | Interrompe Claude a metà turno, conservando il lavoro fatto; chiude i dialoghi |
| `Esc Esc` | Con testo nell'input lo cancella e lo salva nella history; a input vuoto apre il menu di `/rewind` |

**Input, schermo e background**

| Scorciatoia | Azione |
|----|-------|
| `Ctrl+L` | Ridisegna lo schermo (input e conversazione restano) |
| `Ctrl+S` | Mette da parte il prompt in corso; a input vuoto lo ripristina |
| `Ctrl+V` | Incolla un'immagine dagli appunti (`Alt+V` su Windows e WSL) |
| `Ctrl+T` | Mostra o nasconde la checklist delle attività di Claude |
| `Ctrl+Enter` o `Ctrl+X Ctrl+S` | Invia subito i messaggi in coda; la seconda forma funziona in ogni terminale |
| `?` | A input vuoto, apre il pannello delle scorciatoie |
| `Ctrl+B` | Manda in background i comandi e gli agenti in corso (in tmux: due volte) |
| `Ctrl+X Ctrl+K` | Ferma tutti i subagent in background (due volte entro 3 secondi per confermare) |

Se premi `Enter` mentre Claude lavora, il messaggio va **in coda** e non interrompe il turno. Claude lo legge appena finiscono le chiamate ai tool in corso. I comandi e le righe `!` partono invece a fine turno, nell'ordine in cui li hai scritti. Per correggere ciò che è in coda premi `Freccia su` dalla prima riga dell'input.

Quando l'auto mode blocca un comando, o la sandbox blocca un sito, puoi decidere dalla tastiera senza riscrivere il prompt:

| Scorciatoia | Azione |
|----|-------|
| `Ctrl+X Y` | Consente sempre l'azione bloccata |
| `Ctrl+X O` | La consente una volta sola; per un sito bloccato dalla sandbox, per tutta la sessione |
| `Ctrl+X D` | La nega e passa alla richiesta successiva |

Prima di scegliere «sempre» leggi il [capitolo 9](09-sicurezza.md#9-sicurezza-permessi-e-guardrail).

#### Transcript e history

| Scorciatoia | Azione |
|----|-------|
| `Ctrl+O` | Apre il transcript viewer, con il dettaglio di ogni tool e chiamata MCP |
| `Ctrl+R` | Cerca nella history dei prompt |
| `Frecce su/giù` (o `Ctrl+P`/`Ctrl+N`) | Naviga nella history |

Il transcript viewer si chiude con `q` o `Esc`. Gli altri tasti dipendono dal renderer:

- Nel classico, `Ctrl+E` espande e contrae tutto il contenuto.
- In quello fullscreen (`/tui fullscreen`), `[` scrive l'intera conversazione nello scrollback, dove puoi cercare con `Cmd+F` e copiare. `v` la apre in `$VISUAL`/`$EDITOR`, `{` e `}` saltano fra i prompt, `?` mostra le scorciatoie.

#### Editing del prompt (readline-style)

| Scorciatoia | Azione |
|----|-------|
| `Ctrl+A` | Inizio riga |
| `Ctrl+E` | Fine riga |
| `Ctrl+K` | Cancella fino a fine riga |
| `Ctrl+U` | Cancella fino a inizio riga |
| `Ctrl+W` | Cancella fino allo spazio precedente (un intero path in un colpo) |
| `Ctrl+Y` | Reincolla l'ultimo testo cancellato |
| `Alt+B` / `Alt+F` | Sposta il cursore di una parola indietro / avanti |
| `Ctrl+G` o `Ctrl+X Ctrl+E` | Apre il prompt in `$EDITOR`, comodo per i testi lunghi |
| `Ctrl+_` | Annulla l'ultima modifica all'input |

Sono le convenzioni di `bash`, `zsh` ed Emacs.

#### Multiline

| Metodo | Disponibilità |
|---|---|
| `\` + `Enter` | Tutti i terminali |
| `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Windows Terminal dalla 1.25, Apple Terminal su macOS 27 (nativo) |
| `Option+Enter` (macOS) | Dopo configurazione *Option as Meta* |
| `Ctrl+J` | Tutti i terminali |

Su VS Code, Grok Build (l'ex Cursor), Devin Desktop, Zed e Alacritty prima della 0.16 esegui una volta `/terminal-setup`, che configura `Shift+Enter`. In Windows Terminal prima della 1.25 `Shift+Enter` invia il prompt: usa `Ctrl+J`.

#### Modalità Vi

Se vieni da Vim, attivala con `/config` → Editor mode → Vim. Hai i modi NORMAL, INSERT e VISUAL, i movimenti (`hjkl`, `w`/`e`/`b`, `0`/`$`, `f{char}`) e gli operatori (`d`, `c`, `y`, `>`/`<`). L'elenco completo è nella [documentazione della modalità interattiva](https://code.claude.com/docs/en/interactive-mode).

### 4.8 La sintassi `@`, `!`, `/` — i tre prefissi che cambiano tutto

Tre caratteri aprono altrettante scorciatoie dentro il prompt.

#### `/` — il picker comandi

A inizio riga apre l'elenco di tutti gli slash command della sessione. Continua a digitare per restringerlo:

```
/co
> /compact     Comprimi conversazione...
> /config      Apri pannello settings...
> /context     Visualizza uso contesto...
> /continue    Alias di /resume...
> /copy        Copia ultima risposta...
> /cost        Alias di /usage...
```

#### `!` — bash inline

A inizio riga esegue il resto **come comando shell**, senza passare dal modello e senza chiedere permessi. L'output entra nella conversazione:

```
!git status --short
> M  src/claude-code-guide-it.md
> M  scripts/style.css

!ls -la output/
> total 2.6M
> -rw-r--r-- ... claude-code-guide-it-a4-v6.0.0.pdf
> -rw-r--r-- ... claude-code-guide-it-17x24-v6.0.0.pdf
```

È comodo per i controlli rapidi (`git status`, `ls`, `pwd`, `echo $VAR`). Due dettagli da conoscere:

- Claude risponde da solo all'output appena arriva. Con `! npm test` ottieni subito la spiegazione dei fallimenti, ma la risposta costa quanto un prompt normale. Per avere solo l'output nel contesto imposta `"respondToBashCommands": false` in `settings.json`.
- Di norma questi comandi girano **fuori dalla sandbox** anche quando è attiva, perché la sandbox riguarda i comandi lanciati da Claude. Vale anche in modalità *strict*.

#### `@` — riferimenti a file e subagent

In qualunque punto della frase apre un elenco che completa due cose:

- I percorsi di file e cartelle del progetto. Scrivi `@src/`, premi `Tab` e arrivi a `src/claude-code-guide-it.md`: Claude legge quel file.
- I subagent disponibili. `@agent-wp-security-auditor` ne invoca uno per nome (vedi [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)).

Si possono combinare:

```
Rivedi @src/claude-code-guide-it.md per refusi nei capitoli 5 e 6.
Quando trovi una sezione che parla di sicurezza,
delega a @agent-wp-security-auditor per audit più approfondito.
```

---

> ← [3. Il primo progetto end-to-end](03-primo-progetto.md) | [Indice](README.md) | [5. Plan Mode: pensare prima di scrivere](05-plan-mode.md) →
