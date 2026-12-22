# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [11. MCP: integrare servizi esterni](11-mcp.md) | [Indice](README.md) | [13. Hook: automatizzare il lifecycle di Claude Code](13-hook.md) →

---

## 12. Subagent: orchestrare lavoro specializzato

Un **subagent** è un'istanza di Claude con un contesto, dei tool e un system prompt propri. La sessione principale lo chiama per delegargli un lavoro preciso. Qui trovi come crearlo, come invocarlo, quanto costa e quando farne a meno.

### 12.1 Cosa sono e perché ti servono

Pensa alle **schede del browser**. Il main agent è la scheda principale: più file legge e più output riceve, più si appesantisce. I subagent sono schede separate. Lavorano per conto loro e alla fine passano alla scheda principale solo il risultato.

Risolvono tre problemi:

1. **Contesto saturo**. Se il main agent legge 50 file per trovare un pattern, quei 50 file restano nel contesto. Se li legge un subagent, resta solo il sommario. Vedi anche il [capitolo 8](08-contesto.md#8-gestione-del-contesto).
2. **Specializzazione**. Un main agent generalista sa fare una code review. Un subagent con un system prompt da «code reviewer specializzato in sicurezza WordPress» la fa meglio, con criteri stabili tra una sessione e l'altra.
3. **Delega multipla**. Per un task come *«rivedi questa PR su sicurezza, performance e stile»* puoi usare tre subagent e ricevere tre sommari indipendenti.

### 12.2 Subagent vs main agent: la differenza concreta

Un subagent differisce dal main agent in quattro aspetti:

- **Context window separato**: parte da zero e vede il prompt che la sessione principale gli passa.
- **Tool limitati**: puoi scegliere quali dargli (es. solo `Read`, `Grep`, `Glob` per un agent in sola lettura).
- **System prompt dedicato**: ha istruzioni proprie, indipendenti da quelle della sessione principale.
- **Modello diverso**: può girare su un altro modello (es. Haiku per task massivi mentre la sessione principale resta su Opus).

Di norma il subagent lo invoca Claude con il tool `Agent` (prima si chiamava `Task`, e l'alias `Task(...)` funziona ancora). Tu chiedi un risultato, e il main agent decide se delegare in base alla `description` del subagent. Puoi scavalcare questa scelta in due modi:

- con la menzione `@`, che chiede un agent preciso per un singolo task (vedi [sezione 12.6](#126-invocazione-automatica-vs-esplicita));
- con `claude --agent <nome>`, che fa girare l'intera sessione come quel subagent, con i suoi tool, il suo modello e il suo system prompt. Per renderlo il default di un progetto imposta `"agent": "<nome>"` in `.claude/settings.json`; il flag prevale sul setting.

### 12.3 I subagent built-in

Claude Code ha già alcuni subagent pronti. Quelli che incontri ogni giorno sono tre:

- **Explore** cerca nel codebase quando bisogna leggere molti file. Eredita il modello della sessione principale; se la sessione è su Fable, con un abbonamento o con l'API Anthropic scende a Opus. Non ha `Edit`, `Write` e `NotebookEdit`, ma ha `Bash`: un comando shell può comunque modificare file. Accetta tre livelli di approfondimento: `quick` (ricerca mirata), `medium` (esplorazione moderata) e `very thorough` (ricerca esaustiva).
- **Plan** progetta un piano di implementazione in Plan Mode (vedi [capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)). Eredita il modello della sessione e ha gli stessi tool di Explore. È Claude a decidere se usare Explore e Plan.
- **general-purpose** è l'agent generalista per i task in più passi. Ha tutti i tool disponibili ai subagent. Usa il modello indicato da `CLAUDE_CODE_SUBAGENT_MODEL`, se l'hai impostata e nient'altro ne assegna uno, altrimenti quello della sessione (l'ordine completo è nella [sezione 12.8](#chi-decide-il-modello-di-un-subagent)). È quello che parte quando dici *«delega questa cosa a un subagent»* senza specificare quale.

Per restare veloci ed economici, Explore e Plan non caricano i file `CLAUDE.md` né lo stato di git. Gli altri li caricano.

Esistono poi quattro agent di uso più interno:

- `claude` ha tutti i tool disponibili ai subagent e serve quando nessun agent più specifico va bene. È anche l'agent predefinito delle sessioni in background.
- `statusline-setup` gira su Sonnet e configura la status line quando lanci `/statusline`.
- `claude-code-guide` gira su Haiku e risponde alle domande sulla CLI.
- `web-fetch` legge le pagine web, di norma su Haiku.

### 12.4 Creare un subagent custom

Puoi **chiederlo a Claude** o **scrivere il file** a mano. Il risultato è lo stesso: un file Markdown.

**Chiedendolo a Claude.** Descrivi l'agent che ti serve e dove salvarlo, per esempio *«crea in `~/.claude/agents/` un subagent in sola lettura che rivede il codice PHP, su Sonnet»*. Claude scrive il file con `name`, `description`, `tools`, `model` e una bozza del system prompt, che poi rifinisci.

Per vedere i subagent al lavoro c'è `/tasks`, che mostra anche il modello di ciascuno. Quelli finiti restano sotto «Earlier in this session»: puoi riaprirne il transcript e mandare un altro messaggio (v2.1.319).

**Scrivendo il file.** Un subagent è un file Markdown con frontmatter YAML. La cartella ne determina lo scope:

- **Progetto**: `.claude/agents/<nome>.md`, committato nel repo e condiviso col team.
- **Utente**: `~/.claude/agents/<nome>.md`, personale, valido in tutti i progetti della macchina.

Ecco un subagent per l'audit di sicurezza dei plugin WordPress:

```markdown
---
name: wp-security-auditor
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries, REST API
  endpoints, AJAX handlers.
tools: Read, Grep, Glob
model: sonnet
color: red
---

Sei un auditor di sicurezza specializzato in plugin WordPress.

Per ogni file PHP che analizzi, verifica nell'ordine:

1. **Nonce verification** su ogni handler che modifica stato
   (form submit, AJAX action, REST endpoint).
2. **Capability check** (`current_user_can()`) prima di azioni
   privilegiate.
3. **Sanitizzazione input**: tutti i `$_GET`, `$_POST`, `$_REQUEST`
   passati attraverso `sanitize_text_field`, `sanitize_email`,
   `absint`, ecc., a seconda del tipo atteso.
4. **Escaping output**: ogni stringa stampata deve passare per
   `esc_html`, `esc_attr`, `esc_url`, `wp_kses_post` a seconda
   del contesto.
5. **Query SQL**: usare sempre `$wpdb->prepare()` per query con
   variabili. Mai concatenazione diretta.
6. **File operations**: validare path, evitare path traversal.

Riferimenti normativi:

- Plugin Security Handbook: https://developer.wordpress.org/plugins/security/
- WordPress Coding Standards: https://developer.wordpress.org/coding-standards/

Output strutturato per ogni file:

- File e riga
- Severity: critical / high / medium / low
- Vulnerabilità identificata
- Fix consigliato con esempio di codice corretto

Non modificare codice. Limitati al report.
```

Con i soli `Read`, `Grep` e `Glob` l'agent **non può** modificare file, lanciare comandi shell o accedere alla rete. Per un audit di sicurezza è quello che vuoi.

Le tabelle elencano i campi del frontmatter (documentazione ufficiale al 22 dicembre 2026, CLI v2.1.355). Solo `name` e `description` sono obbligatori. Un campo scritto male viene ignorato senza errori, quindi rispetta il camelCase.

**Identità, modello e tool**

| Campo | Tipo | Funzione |
|-----------|-------|------------------------|
| `name` | string | ID univoco, per esempio `code-reviewer`; non può iniziare con `-` né contenere `:` |
| `description` | string | Quando delegare a questo subagent |
| `model` | string | `haiku`, `sonnet`, `opus`, `fable`, `inherit` o ID completo |
| `effort` | string | Livello di effort, da `low` a `max`; prevale su quello della sessione (vedi [sezione 12.8](#128-ottimizzazione-costi-via-model-routing)) |
| `tools` | lista | Allowlist di tool ammessi (default: eredita tutto) |
| `disallowedTools` | lista | Denylist di tool vietati (applicata prima di `tools`) |
| `mcpServers` | lista | Server MCP, per nome o con definizione inline |

**Contesto e memoria**

| Campo | Tipo | Funzione |
|-----------|-------|------------------------|
| `skills` | lista | Skill caricate per intero nel contesto all'avvio |
| `memory` | string | Scope Auto Memory: `user`, `project`, `local`, o assente |
| `omitClaudeMd` | booleano | `true` non carica i `CLAUDE.md` utente, progetto e locale (v2.1.271) |
| `autoCompactWindow` | numero | Finestra di auto-compact del subagent, da `100000` token in su; può solo abbassare quella della sessione (v2.1.296) |
| `experimental` | oggetto | Opzioni sperimentali; `cacheTtl: 5m` o `1h` per la cache dei prompt (v2.1.248) |

**Permessi ed esecuzione**

| Campo | Tipo | Funzione |
|-----------|-------|------------------------|
| `permissionMode` | string | `default` (alias `manual`, v2.1.200), `acceptEdits`, `auto`, `dontAsk`, `plan`, `bypassPermissions` |
| `maxTurns` | numero | Turni massimi; poi l'output torna marcato come parziale |
| `background` | booleano | `true` lo tiene in background anche se Claude lo chiede in foreground |
| `isolation` | string | Imposta a `worktree` per isolare l'agent in un worktree git temporaneo |
| `initialPrompt` | string | Primo turno inviato in automatico quando l'agent gira come sessione (`--agent`) |
| `hooks` | oggetto | Hook attivi solo mentre l'agent gira (vedi [capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code)) |
| `color` | string | Colore di display nella sessione |

Due precisazioni sui permessi. Se lasci vuoto `permissionMode`, il subagent eredita la modalità della sessione principale. Se lo compili, conta la modalità della sessione:

- in `bypassPermissions`, `acceptEdits` o auto mode il subagent gira in quella stessa modalità e il tuo valore viene ignorato;
- in `plan` il subagent resta in Plan Mode;
- in `default` o `dontAsk` vale il tuo campo, tranne `bypassPermissions`: in quel caso il subagent tiene la modalità della sessione.

Per sicurezza, i subagent distribuiti con un plugin (vedi [capitolo 14](14-plugin.md#14-plugin-pacchetti-distribuibili)) ignorano `hooks`, `mcpServers` e `permissionMode`.

### 12.5 Gerarchia di precedenza

Se lo stesso nome esiste a più livelli, l'ordine di precedenza è questo, dal più alto al più basso:

1. **Managed settings** (configurazione dell'organizzazione)
2. **Flag `--agents`** (subagent definiti al lancio per una sola sessione)
3. **`.claude/agents/`** del progetto
4. **`~/.claude/agents/`** dell'utente
5. **Agent forniti dai plugin installati**

Dentro il progetto, Claude Code cerca le cartelle `.claude/agents/` risalendo dalla directory corrente fino alla root del repository. Se due cartelle annidate definiscono lo stesso `name`, vince la più vicina alla directory di lavoro. Con `repo/.claude/agents/reviewer.md` e `repo/packages/api/.claude/agents/reviewer.md`, lavorando in `repo/packages/api` vale il secondo.

Puoi ordinare le definizioni in sottocartelle come `agents/review/` o `agents/research/`. L'identità resta quella del campo `name`. Due file con lo stesso `name` nella stessa cartella `agents/`, sottocartelle comprese, fanno caricare uno solo dei due; `/doctor` segnala il doppione.

Una convenzione pratica: in `~/.claude/agents/` gli agent personali e generici (es. `code-reviewer-style`, `commit-message-writer`), in `.claude/agents/` quelli specifici del progetto, condivisi via Git.

Gli agent dei plugin usano il namespace `<plugin>:<agent-name>`, quindi non collidono. Qui anche la sottocartella entra nel nome: il file `agents/review/security.md` del plugin `my-plugin` diventa `my-plugin:review:security`.

### 12.6 Invocazione automatica vs esplicita

Un subagent parte in due modi.

**Automatica.** Il main agent legge la `description` dei subagent disponibili e delega se il task corrisponde. È il campo più importante del frontmatter: scrivici i **trigger concreti** del tuo workflow.

```yaml
# Brutto (vago, non triggera bene)
description: Agent for WordPress security.

# Buono (specifico, indica trigger reali)
description: |
  Use this agent to audit WordPress plugin code for security issues.
  Triggers on: PHP files in wp-content/plugins, mentions of nonce,
  capability checks, sanitize_*, esc_*, $wpdb queries.
```

**Esplicita.** Per usare un agent preciso, menzionalo con `@`:

```
@agent-wp-security-auditor analizza le ultime modifiche al
plugin in wp-content/plugins/access-control/
```

Digitando `@` si apre un elenco con gli agent disponibili. Se ne scegli uno, la menzione prende la forma `@"wp-security-auditor (agent)"`. La forma `@agent-<nome>` si scrive a mano e viene risolta all'invio. Per gli agent dei plugin la sintassi è `@agent-<plugin>:<nome>`.

La menzione decide quale subagent parte, non il suo prompt. Il messaggio arriva a Claude, che scrive il task per il subagent a partire dalla tua richiesta.

Se vuoi che l'intera sessione lavori come un certo agent, lancia `claude --agent wp-security-auditor` oppure imposta il setting `agent` (vedi [sezione 12.2](#122-subagent-vs-main-agent-la-differenza-concreta)).

### 12.7 Parallelismo: pattern di delega multipla

I subagent girano in due modalità. In **foreground** il main agent aspetta il risultato prima di andare avanti. In **background**, la modalità predefinita, più subagent lavorano insieme mentre tu continui.

È il meccanismo giusto per la ricerca parallela, con più subagent su aree diverse del codebase. Lo usano anche `/simplify`, con quattro agent di review in parallelo, e `/batch`, con un subagent per ogni unità di lavoro. Nelle sessioni interattive, per far aspettare Claude devi impostare `CLAUDE_CODE_FORK_SUBAGENT` a `0` nel blocco `env` di `settings.json` e chiederglielo.

Quando un subagent in background ha bisogno di un permesso, la richiesta compare nella sessione principale con il nome del subagent. Puoi approvare, oppure premere `Esc` per negare quella chiamata senza fermarlo. Attenzione: una risposta valida per il resto della sessione vale anche per la conversazione principale.

Un esempio con tre revisori:

```
Tu: "Revisiona questa PR con tre angoli: sicurezza, performance,
     stile. Delega ciascun angolo a un subagent dedicato e
     riassumi i tre report alla fine."

Claude:
  → Agent(wp-security-auditor)    [analisi sicurezza]   ← 60s
    Risultato: 3 issue di sicurezza in 2 file

  → Agent(performance-reviewer)   [analisi performance] ← 45s
    Risultato: 2 query N+1, 1 cache mancante

  → Agent(style-reviewer)         [analisi stile]       ← 30s
    Risultato: 5 violazioni PSR-12, 2 commenti obsoleti

  Summary unificato per la PR.
  Tempo totale: ≈60 s in background, invece di 135 s in serie.
```

Il vantaggio principale è la **context isolation**. Ogni subagent legge i file nella propria scheda, e nel main agent arrivano solo i tre report. In background si guadagna anche tempo: il totale si avvicina a quello del più lento dei tre.

**Il giro sviluppatore e revisore.** I subagent servono anche in sequenza: uno scrive, un altro controlla. Il revisore non ha visto nascere il codice, quindi lo giudica senza conoscere le intenzioni di chi l'ha scritto. Per una fase di lavoro consistente, come un modulo nuovo di un plugin, chiedi a Claude di procedere così:

1. Il main agent, o un subagent sviluppatore, completa la fase.
2. Un subagent revisore in sola lettura, per esempio `wp-security-auditor`, controlla il risultato e restituisce una lista di problemi. Non corregge nulla.
3. Chi ha scritto il codice sistema i problemi, poi il revisore ricontrolla.
4. Dopo tre giri ci si ferma. Se restano problemi aperti, Claude te li elenca e decidi tu.

Scrivi il tetto dei giri nella richiesta. Usa questo schema per il lavoro a fasi. Su una modifica piccola il controllo costa più di quanto rende (vedi [sezione 12.9](#129-quando-non-usarli)).

#### Subagent annidati e limiti di concorrenza

Un subagent può delegare a subagent propri. Una sola richiesta può così diventare un albero di agenti, e ognuno consuma token. Il default è un tetto di **tre livelli** sotto la conversazione principale (v2.1.219). Arrivato al limite, il subagent non riceve più il tool `Agent` e fa il lavoro da sé.

Due variabili d'ambiente fissano i limiti:

- **`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`** indica quanti livelli sono ammessi: il default è `3`, e con `1` disattivi l'annidamento.
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`** indica quanti subagent possono girare insieme: il default è 64, o 32 sulle macchine con 4 GB di memoria o meno (v2.1.349). Oltre la soglia compare `Concurrent subagent limit reached`, e Claude avvia gli altri man mano che i primi finiscono.

Il secondo limite non vale per le sessioni con `ultracode` attivo (vedi [sezione 15.11](15-workflow-avanzati.md#1511-orchestrazione-su-larga-scala-i-workflow-dinamici)), per gli agenti dei workflow e per i teammate. Con 64 subagent in parallelo una richiesta generica può costare molto: se paghi a consumo, abbassalo. Questa configurazione spegne l'annidamento e limita a cinque i subagent in parallelo:

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",
    "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "5"
  }
}
```

Con l'Agent SDK passi le due variabili nell'opzione `env` e puoi aggiungere un tetto di spesa: `max_budget_usd` in Python, `maxBudgetUsd` in TypeScript. Raggiunta la soglia, l'SDK rifiuta nuovi subagent, ferma quelli in background e chiude la query con l'esito `error_max_budget_usd`.

**Agent Teams** serve quando gli agenti devono dialogare fra loro. Più istanze di Claude Code lavorano insieme, con una task list condivisa e una casella di messaggi. I teammate si scrivono direttamente, mentre un subagent riferisce al main agent. Per attivarla imposta `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` nell'ambiente o in `settings.json`. In pratica:

- ogni sessione ha un unico team implicito. Claude aggiunge un teammate ogni volta che chiama il tool `Agent` con un parametro `name` (salvo i fork e le chiamate che passano `isolation`);
- anche un normale subagent a cui Claude dà un nome parte quindi come teammate, senza chiederti conferma. Per tornare ai subagent classici imposta la variabile a `0`;
- i teammate nascono solo nelle sessioni interattive: con `-p` e nell'Agent SDK un subagent con nome resta un subagent;
- per un ruolo riusabile chiedi un teammate *«usando l'agent type security-reviewer»*: riceve tool, modello e istruzioni di quella definizione di subagent;
- il setting `teammateMode` in `~/.claude/settings.json` decide come li vedi. Il default è `"in-process"`, tutti nel terminale principale; `"auto"`, `"tmux"` e `"iterm2"` abilitano i pannelli affiancati.

> **⚠️ Feature sperimentale, da maneggiare con prudenza.** Anthropic dichiara Agent Teams sperimentale e disattivata per default nella [pagina ufficiale](https://code.claude.com/docs/en/agent-teams). Le limitazioni principali:
>
> - se chiudi e riprendi la sessione, i teammate in-process restano fermi: chiedi al lead di crearne di nuovi
> - un task finito può non risultare completato, e blocca quelli che ne dipendono
> - lo shutdown è lento: i teammate finiscono prima la richiesta in corso
> - c'è **un solo team per sessione**, niente team annidati, e il lead non si può cambiare
> - i subagent lanciati da un teammate in-process girano solo in foreground
> - ogni teammate parte con la modalità di permesso del lead: non puoi sceglierne una diversa al lancio
> - i pannelli affiancati richiedono tmux o iTerm2; su Windows, tmux dentro WSL
>
> Di solito la delega a più subagent basta. Usa Agent Teams per code review su prospettive diverse, debugging con ipotesi concorrenti o refactor in cui ogni teammate ha un layer suo.

Se decidi di usarli, gli eventi hook `TeammateIdle`, `TaskCreated` e `TaskCompleted` (vedi [sezione 13.3, Eventi del lifecycle](13-hook.md#133-eventi-del-lifecycle)) ti danno dei controlli automatici. Puoi bloccare un task malformato, rifiutare il «completato» se i test falliscono, rimettere al lavoro un teammate che si è fermato troppo presto.

### 12.8 Ottimizzazione costi via model routing

Con il campo `model` puoi **mandare i task semplici a Haiku** invece che al modello della sessione principale. Sui piani a pagamento quello di partenza è Opus. Sull'API Anthropic gli alias puntano oggi a Opus 5.6, Sonnet 5.6 e Haiku 5.5; prezzi e cronologia sono nella [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude). Haiku costa una frazione degli altri due. Per pattern matching su molti file, classificazione ed estrazione strutturata la qualità basta.

Un caso tipico: devi trovare, tra 50 file PHP, quali usano `$wpdb->query()` con concatenazione invece di `$wpdb->prepare()`. È riconoscimento di pattern, non ragionamento architetturale.

```yaml
---
name: wp-sql-injection-scanner
description: |
  Use this agent to scan PHP files for direct concatenation in
  $wpdb queries (potential SQL injection). Triggers on: requests
  to audit SQL safety, mentions of $wpdb, manual SQL hardening.
tools: Read, Grep, Glob
model: haiku    # Haiku basta e avanza, costa molto meno
---

Sei uno scanner di SQL injection per WordPress.

Cerca tutti i file che chiamano $wpdb->query(),
$wpdb->get_results(), $wpdb->get_var(), $wpdb->get_row()
con stringhe SQL che concatenano variabili (`.` o interpolazione).

Per ogni occorrenza:
- File e riga
- Snippet della query incriminata
- Versione corretta usando $wpdb->prepare()

Ignora i casi in cui la query è 100% statica (nessuna variabile).
```

Il main agent su Opus coordina e scrive il report finale, il subagent su Haiku fa lo scan. Per i subagent di media difficoltà, come eseguire un piano già scritto, la via di mezzo è `model: sonnet`. La stessa logica guida [`opusplan` nel capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere).

Anche l'effort incide sul conto. Un subagent che gira sul modello della sessione ne usa l'effort. Su un modello diverso usa invece il livello che hai salvato per quel modello, o il suo default (v2.1.317). Per fissarlo scrivi il campo `effort` nel frontmatter. `CLAUDE_CODE_SUBAGENT_EFFORT` dà un default a tutti i subagent che non lo indicano (v2.1.316).

#### Chi decide il modello di un subagent

Quando lancia un subagent, Claude Code sceglie il modello in quest'ordine:

1. il parametro `model` che Claude passa alla singola invocazione;
2. il campo `model` del frontmatter, dove `inherit` significa «il modello della conversazione principale»;
3. la variabile d'ambiente `CLAUDE_CODE_SUBAGENT_MODEL`, se impostata con un alias o un ID di modello;
4. il modello della conversazione principale, o quello del subagent che lo ha lanciato se è annidato.

`CLAUDE_CODE_SUBAGENT_MODEL` vale anche per i teammate e per gli agenti dei workflow, ma è un **default**. Frontmatter e scelta per singola invocazione hanno la precedenza, e da sola non cambia il modello di Explore e Plan. Se vuoi un solo modello per tutti i subagent, aggiungi `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257). Impostata da sola, questa seconda variabile fa girare i subagent sul modello della conversazione principale.

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

Per l'effetto opposto, cioè impedire che un subagent parta su Opus, metti la regola `Agent(model:opus)` nella lista `deny` dei permessi. Blocca le chiamate al tool `Agent` il cui parametro `model` vale `opus`; se Claude non passa il parametro, la regola non scatta. Il modello di un subagent custom si governa nel suo frontmatter.

Nella stessa lista, `Agent(nome-agent)` disattiva un singolo subagent, anche built-in (per esempio `Agent(Explore)`). `Agent` senza parentesi toglie a Claude la possibilità di delegare.

```json
{
  "permissions": {
    "deny": ["Agent(model:opus)"]
  }
}
```

### 12.9 Quando NON usarli

I subagent non sono sempre la scelta giusta:

- **Task brevi**. Se bastano 2-3 file, il main agent fa prima. Descrivere il task, aspettare e leggere il risultato costa più del lavoro.
- **Quando il sommario perde informazioni**. Se il main agent deve vedere il contenuto dei file, la delega ti danneggia: riceve una sintesi, non i dati.
- **Lavoro iterativo**. In un refactor correggi il tiro a ogni passo: modifico, testo, modifico ancora. Lo strumento giusto è il main agent, con un `/compact` ogni tanto.
- **Task ad alto rischio**. Nelle operazioni distruttive (delete, force push, migrazioni DB) un'interpretazione sbagliata costa cara: tienile sul main agent, in Plan Mode.

Nel dubbio parti con il main agent. Se ti accorgi di aver letto 30 file per produrre 200 token di output, quello era un lavoro da subagent.

#### Opus 5 e la tendenza a delegare

La guida ufficiale ai prompt per Opus 5 avverte che il modello delega più volentieri dei predecessori. La delega ripaga su filoni di lavoro corposi e indipendenti, ma sui task piccoli moltiplica costi e tempi. Anche Fable 5.2 delega volentieri nei prodotti di coding che lo invitano a farlo, e i subagent possono pesare molto sul costo di una sessione.

Su Opus 5 Claude Code aggiunge un'istruzione che frena la delega, ma solo con il proprio system prompt, cioè il preset `claude_code`. Se usi l'Agent SDK con un system prompt personalizzato, o senza, devi scriverla tu. La guida propone questo esempio:

```text
Delegate to a subagent only for large tasks that are genuinely
independent and parallelizable, such as a wide multi-file
investigation. Do not delegate work you can finish yourself in a
handful of tool calls, and do not use subagents to verify or
double-check your own work. If one subagent can complete the task,
use one rather than several, and keep spawn counts low.
```

La frase «do not use subagents to verify» riguarda i controlli che il modello lancia di sua iniziativa sul proprio lavoro. Il revisore che imposti tu per un'intera fase ([sezione 12.7](#127-parallelismo-pattern-di-delega-multipla)) è un caso diverso. La stessa guida dice che Opus 5 gestisce bene le coppie autore e verificatore.

Un'istruzione orienta il modello ma non lo vincola. Per un limite che regga comunque usa i controlli della sezione 12.7: `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` e, nell'Agent SDK, `max_budget_usd`.

### 12.10 Subagent, Skill e Hook a confronto

Questi tre meccanismi di estensione si confondono facilmente (il quarto, MCP, è nel [capitolo 11](11-mcp.md#11-mcp-integrare-servizi-esterni)).

**Che cosa sono**

| **Aspetto** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Cos'è | Agent specializzato con context separato | Playbook riusabile nel main context | Script che intercetta eventi del lifecycle |
| Come si scrive | File `.md` con frontmatter YAML | File `SKILL.md` con frontmatter YAML | Comando shell, endpoint HTTP, tool MCP, prompt o agent |
| Dove vivono | `.claude/agents/`, `~/.claude/agents/`, plugin | `.claude/skills/`, `~/.claude/skills/`, plugin | `settings.json` (anche managed), plugin, frontmatter di skill e subagent |
| Caso d'uso tipico | Ricerca isolata, review specializzata, task massivi | Convenzioni di progetto, playbook ricorrenti, domain knowledge | Validazione comandi, audit, blocco operazioni rischiose |

**Come lavorano**

| **Aspetto** | **Subagent** | **Skill** | **Hook** |
|---|------|------|-------|
| Come si attiva | Delega del main agent o `@agent-name` esplicito | Match automatico sulla `description` o `/skill-name` | Automaticamente su evento |
| Scope contesto | Context window separato | Inline nel main context | Side effect; può iniettare contesto con `additionalContext` |
| Output | Sommario al main agent | Contenuto integrato nella conversazione | Decisione (`allow/deny/ask` su `PreToolUse`) o azione |

In una riga: **una Skill arricchisce il main agent, un Subagent lo sostituisce per il task delegato, un Hook interviene intorno al main agent senza farne parte**.

Spesso si combinano: una Skill fa delegare un task a un Subagent, e un Hook ne controlla i tool call.

---

> ← [11. MCP: integrare servizi esterni](11-mcp.md) | [Indice](README.md) | [13. Hook: automatizzare il lifecycle di Claude Code](13-hook.md) →
