# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Memoria persistente: CLAUDE.md e Auto Memory](07-memoria.md) | [Indice](README.md) | [9. Sicurezza, permessi e guardrail](09-sicurezza.md) →

---

## 8. Gestione del contesto

La finestra di contesto è la risorsa più preziosa di Claude Code, e quella che molti gestiscono peggio. In questo capitolo vedi che cosa la riempie, come peggiora il lavoro del modello quando è troppo piena e come intervenire prima.

### 8.1 Cos'è il contesto e perché conta

Il **contesto** è tutto ciò che il modello vede in un singolo turno:

- il system prompt di Claude Code
- i file `CLAUDE.md` caricati
- la cronologia della conversazione
- l'output dei tool e i contenuti dei file letti
- le definizioni delle skill e dei tool MCP attivi

Si misura in **token**. Con i modelli attuali, da Opus 4.7 in poi, un milione di token contiene circa 555.000 parole inglesi, o 2,5 milioni di caratteri. Con i precedenti le parole erano circa 750.000.

Al 22 dicembre 2026 in Claude Code trovi due dimensioni di finestra:

- **1.000.000 token**: è la finestra nativa di Fable, Sonnet 5 e successivi, Opus 4.7 e successivi e Haiku 5.5. La usano senza suffissi né configurazioni, anche su Bedrock, Google Cloud e Foundry (vedi 8.7).
- **200.000 token**: è la finestra di Haiku 4.5, e di Opus 4.6 e Sonnet 4.6 senza la variante `[1m]`. Vale anche dove la finestra è limitata, come in alcuni gateway o con `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

Non confondere la finestra del modello con la **finestra di auto-compact**. Questa è la soglia oltre la quale Claude Code riassume la conversazione. Sui modelli da 1M quella predefinita è di 400.000 token (vedi 8.5).

Una finestra grande non garantisce prestazioni costanti. Anthropic ha documentato il **context rot**: man mano che i token crescono, il modello diventa meno accurato e ritrova peggio le informazioni. Non è un bug, dipende dall'architettura dei transformer. Ogni token è in relazione con tutti gli altri, e le relazioni crescono in modo quadratico. In pratica, un modello con il contesto al 90% non lavora come uno fresco al 10%.

Quindi non caricare tutto per vedere cosa succede. Scegli che cosa entra, che cosa esce e quando ripartire da zero. Oggi questa disciplina si chiama *context engineering*. La [sezione 1.7](01-cosè-claude-code.md#17-dal-prompt-engineering-al-graph-engineering) ne ricostruisce la storia, la [sezione 6.4.4](06-prompt-engineering.md#644-context-engineering-scegliere-che-cosa-entra-nella-finestra) la applica alla scrittura dei prompt.

### 8.2 Cosa pesa nel contesto

Prima ancora del tuo primo prompt, una sessione ha già caricato un certo numero di token. Altre voci si aggiungono mentre lavori.

**Sempre presenti, dall'avvio**

| Categoria | Peso indicativo |
|---------|----------|
| System prompt | ~4.200 token |
| Environment info (cwd, OS, shell, git status) | ~280 token |
| MCP tools (deferred) | ~120 token (solo nomi, schemi on-demand) |
| `MEMORY.md`, l'indice di Auto Memory (se è attiva) | fino a ~10.000 token (max 200 righe / 25 KB) |
| `CLAUDE.md` gerarchici, per intero | dipende dalla lunghezza |
| Skill descriptions (solo skill invocabili dal modello) | budget complessivo pari all'1% della finestra; max 1.536 caratteri per skill |

**Aggiunte durante il lavoro**

| Categoria | Peso indicativo |
|---------|----------|
| Regole con `paths:`, solo quando Claude legge, scrive o modifica un file che corrisponde | dipende dalla lunghezza |
| Tool results (file letti, output Bash, ecc.) | molto variabile, spesso la voce più grossa |
| Conversation (tuoi prompt + risposte) | variabile |

> I valori sono indicativi e vengono dalla pagina [Explore the context window](https://code.claude.com/docs/en/context-window) della documentazione. Cambiano con la sessione, il modello e la configurazione. Per misurare i tuoi usa `/context`.

Tre categorie meritano attenzione.

**1. I `CLAUDE.md` si caricano per intero a ogni sessione.** Il prompt cache (vedi 8.10) ne abbatte il costo nei turni successivi, ma non lo spazio che occupano. Anthropic raccomanda di tenere ogni file sotto le **200 righe**: oltre, consumi token e il modello segue peggio le istruzioni. Se il tuo ne ha 400, sposta una parte in skill, documentazione di progetto o `CLAUDE.local.md`. Le istruzioni che riguardano solo una parte del codice possono diventare regole in `.claude/rules/` con un frontmatter `paths:`. Si caricano solo quando Claude lavora sui file corrispondenti (vedi [sezione 7.5](07-memoria.md#75-claudemd-gerarchici)).

**2. Le skill installate occupano contesto anche se non le usi.** Il contenuto completo entra solo quando una skill viene invocata, ma la descrizione c'è sempre: serve al modello per decidere se usarla. L'elenco ha un budget pari all'1% della finestra di contesto, e ogni voce è troncata a 1.536 caratteri. Se le skill sono troppe, Claude Code toglie le descrizioni di quelle che invochi meno e lascia solo il nome. Spariscono così le parole chiave che servono a scegliere la skill giusta.

Con 50 skill installate «perché non si sa mai» la finestra non si esaurisce, ma l'attivazione automatica è meno affidabile che con 10 scelte bene. Installa solo quelle che usi. Per le altre hai due strade:

- `disable-model-invocation: true` nel frontmatter, che toglie dal contesto anche la descrizione;
- l'impostazione `skillOverrides`, che non tocca il file. Con `"name-only"` resta solo il nome. Con `"user-invocable-only"` la skill la invochi solo tu, con `/nome`.

**3. I tool results sono la categoria che cresce di più.** Leggere 30 file PHP per cercare un pattern può costare oltre 50.000 token. Un `npm run build` verboso, ancora di più. È qui che i subagent (vedi 8.6) fanno risparmiare più spazio.

### 8.3 Segnali di contesto saturo

Quando il contesto si avvicina al limite, il comportamento del modello cambia:

- **Dimentica cose già dette.** Ignora una decisione di due turni prima o ripete spiegazioni già date.
- **Risponde più lentamente.** Ha più token da elaborare.
- **Fa errori che prima non faceva.** Usa la convenzione sbagliata, cita un file inesistente, propone codice incoerente con il progetto.

Se hai configurato una status line con l'indicatore di contesto, lo vedi anche lì. Il campo `used_percentage` si riferisce alla finestra di auto-compact. Per la finestra piena calcola `total_input_tokens * 100 / context_window_size`.

> **Cosa non fare.** La reazione istintiva è spiegare di nuovo, o ripetere il prompt con più dettagli. Così aggiungi altro testo a un contesto già pieno. Lancia invece `/context`, guarda che cosa pesa e usa `/compact` o `/clear`. Vedi 8.4 e 8.5.

### 8.4 Il comando `/context`: leggere e agire

`/context` ti dice quanto contesto stai consumando, prima che il problema si veda dalle risposte. Mostra:

- la **percentuale di contesto usata**, calcolata sulla finestra di auto-compact e non su quella del modello
- la **suddivisione per categoria**: system prompt, CLAUDE.md, skill, conversazione, file letti, output dei tool

Nel terminale vedi una griglia colorata, in cui ogni cella è una porzione della finestra. La accompagnano la legenda, l'elenco dei file `CLAUDE.md` e di memoria caricati e alcuni suggerimenti: tool pesanti, memoria gonfia, capacità residua. Se la conversazione supera la finestra, un avviso indica di quanto e quale comando libera spazio.

In modalità fullscreen il dettaglio per voce è compresso, e `/context all` lo espande. La riga delle skill riporta la dimensione dell'elenco dopo il taglio del budget, cioè ciò che il modello riceve davvero.

L'esempio che segue è uno schema semplificato, non l'output reale. Si riferisce a un modello da 1M con la finestra di auto-compact predefinita di 400.000 token:

```
/context

Context usage: 21% (84.000 / 400.000 token)

  System prompt:           ~4.200 token
  Environment + MCP:         ~400 token
  CLAUDE.md (3 livelli):   ~2.800 token
  Skills (8 attive):       ~3.100 token
  MEMORY.md:                 ~680 token
  Conversation:           ~18.000 token
  Tool results:           ~54.800 token
```

#### Lettura strategica per categoria

Guarda dove sta il peso, perché il rimedio cambia:

- **Tool results oltre il 50% del totale**: hai letto molti file o eseguito comandi verbosi. Usa `/compact`, che conserva decisioni e file chiave e scarta il resto.
- **Conversation gonfia**: hai mescolato troppi task, o ti porti dietro chiarimenti vecchi. Se stai cambiando task, usa `/clear`.
- **System prompt, CLAUDE.md e skill alti**: è il peso fisso della sessione, e né `/compact` né `/clear` lo riducono. Rivedi quante skill hai attive, quanto sono lunghi i `CLAUDE.md` e quanto è cresciuto `MEMORY.md`.

#### Soglie indicative

I modelli attuali hanno una finestra da 1 milione di token, ma riempirla di rado conviene. La precisione cala con il numero di token, e ogni turno rispedisce tutta la conversazione. Per questo ragiona in token, non in percentuale: `/context` li mostra entrambi.

| Token in uso | Che cosa fare |
|------|-------------|
| Fino a 100.000 | Lavora normalmente |
| 100.000-200.000 | Chiudi il task in corso, poi `/compact` prima di aprirne uno collegato |
| Oltre 200.000 | Intervieni: `/compact` per conservare il filo, `/clear` se cambi argomento |
| Circa 367.000 | Claude Code compatta da solo, con la finestra predefinita |

Con la finestra predefinita di 400.000 token, 100.000 e 200.000 corrispondono al 25% e al 50% di `/context`. Con `/autocompact 1M` diventano il 10% e il 20%.

> **Da dove vengono questi numeri.** I 367.000 token vengono dalla documentazione. Le altre soglie sono dell'autore, da sessioni su codice PHP e JS di taglia media: Anthropic non ne pubblica di ufficiali. Usale come punto di partenza.

#### Scegliere la finestra con `/autocompact`

`/autocompact` senza argomenti mostra il valore in uso. Con un valore tra 100K e 1M decidi quando Claude Code compatta da solo:

| Comando | Quando conviene |
|------|-------------|
| `/autocompact auto` | È il valore predefinito, 400.000 token. Va bene per quasi tutti i progetti |
| `/autocompact 200k` | Task brevi e separati, o consumi da contenere: le richieste restano più piccole |
| `/autocompact 1M` | Un solo lavoro che deve tenere insieme molti file (vedi 8.7). Compatta intorno ai 967.000 token |
| `/autocompact 100k` | Haiku 5.5, che oltre i 100.000 token di prompt costa cinque volte tanto |

Per decidere fatti tre domande:

- **Il materiale serve tutto insieme?** Se sì, alza la finestra. Se serve un pezzo alla volta, lascia `auto`.
- **Serve il contenuto o solo la risposta?** Se ti basta la conclusione di una ricerca, falla fare a un subagent (vedi 8.6): i file letti restano nel suo contesto.
- **Il task è cambiato?** Allora non serve più spazio, serve `/clear`.

La scelta vale per il modello in uso e resta salvata. Finito il lavoro che chiedeva 1M, torna al valore predefinito con `/autocompact auto`.

#### Quando lanciare `/context`

- **Prima di un task pesante**, come un Plan Mode su un'area grossa o un audit di molti file. Se parti già da 200.000 token, meglio saperlo subito.
- **Quando il modello rallenta o sbaglia.** Prima di concludere che «Claude oggi è stupido», controlla il contesto.
- **Ogni 30-40 minuti nelle sessioni lunghe**, anche senza segnali.

### 8.5 Compressione: `/compact` e `/clear`

- **`/compact`** riassume la conversazione e conserva decisioni e contesto chiave. Continui a lavorare con il filo del discorso, ma con molti meno token. Usalo a metà sessione, quando chiudi una fase e ne apri un'altra collegata.

  Puoi indicare su che cosa concentrarsi:

  ```
  /compact mantenendo le decisioni architetturali
           del refactor auth e il pattern adottato
           per il rate limiting
  ```

  Senza istruzioni decide Claude che cosa è importante. Con Sonnet 5.6 chiedi anche di conservare i percorsi dei file, che nel riassunto può perdere (vedi [Allegato D](allegato-d-modelli.md#allegato-d--cronologia-dei-modelli)).

- **`/clear`** apre una sessione nuova. Restano `CLAUDE.md`, skill, system prompt e Auto Memory, che non fanno parte della conversazione. Usalo quando cambi task e non ti serve nulla del precedente. Gli alias `/reset` e `/new` fanno la stessa cosa. Con `/clear nome` dai un'etichetta alla conversazione precedente, che recuperi con `/resume`.

Una giornata tipica:

```
[Inizio mattina]
> Refactor del modulo auth per usare JWT
[2 ore di lavoro, /context dice 230.000 token]

/compact mantenendo decisione di JWT con refresh token rotation

[Apertura nuova fase]
> Ora aggiungi i test unitari sul nuovo modulo auth

[Pomeriggio, task completamente diverso]
/clear

> Aggiorna la documentazione API per riflettere il cambio di endpoint
```

#### Auto-compact: quando la compattazione parte da sola

Se non intervieni, Claude Code compatta da solo vicino alla soglia, con lo stesso meccanismo di `/compact`. Una finestra piena quindi non chiude la sessione. Il momento dipende dal modello:

- **Modelli con 1M nativo**: il valore predefinito, `auto`, è di 400.000 token e la compattazione scatta intorno ai 367.000. Lo indica la [configurazione dei modelli](https://code.claude.com/docs/en/model-config).
- **Opus 4.6 e Sonnet 4.6 senza `[1m]`**: compattano al confine dei 200.000.

Il valore di 400.000 è arrivato con la v2.1.334, in rilascio graduale. Prima lo scatto era intorno ai 967.000 token. Fa eccezione una conversazione già oltre i 400.000 token: se la riprendi, usa tutta la finestra da 1M fino alla prima compattazione.

La compattazione automatica arriva spesso a metà di un task e decide da sola che cosa conservare. Anticipala con un `/compact` mirato a fine fase.

Puoi spostare la soglia in tre modi:

- **`/autocompact`** con un valore, come visto nella sezione 8.4. Vale da subito e per le sessioni successive con lo stesso modello.
- **`--autocompact`** all'avvio, per una singola sessione, senza modificare l'impostazione salvata.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, pensata per script e ambienti cloud. Accetta un numero di token come `500000`, anche nella forma `500k`, e prevale su comando, flag e impostazione.

Claude Code salva la scelta nelle impostazioni utente, sotto `modelSettings`, separata per modello. Se passi da Opus 5.5 a Opus 5.6 devi quindi reimpostarla. La trovi anche in `/config`, alla riga «Auto-compact window». Per una soglia unica su tutti i modelli scrivi la chiave `autoCompactWindow` nel file di impostazioni.

Altre tre variabili regolano la compattazione:

- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` indica a quale percentuale della finestra di auto-compact compattare. A parità di finestra può solo anticipare lo scatto. Attenzione, però: sui modelli con 1M nativo riporta a 1M anche la finestra predefinita. Con 50 compatti a circa 500.000 token, non a 200.000.
- `DISABLE_AUTO_COMPACT=1` spegne la compattazione automatica, compresa quella a riposo, e lascia `/compact`.
- `DISABLE_COMPACT=1` le spegne tutte.

La **compattazione a riposo** (*idle compaction*) è attiva per default. Se lasci ferma per quasi un'ora una conversazione sopra i 200.000 token, Claude Code la riassume prima che scada la cache. Al ritorno trovi un sommario al posto della conversazione. Succede solo con la cache da un'ora, quindi di norma con un abbonamento entro l'uso incluso (vedi 8.10). Per spegnerla usa la riga «Idle compaction» di `/config` o `"idleCompaction": false` nelle impostazioni.

#### Cosa sopravvive alla compattazione

La compattazione sostituisce la cronologia con un sommario, ma non tutto finisce nel riassunto. Le due tabelle sintetizzano la pagina [Explore the context window](https://code.claude.com/docs/en/context-window) a dicembre 2026.

**Resta o torna da solo**

| Elemento | Dopo la compattazione |
|--------|---------|
| System prompt e output style | Restano invariati |
| `CLAUDE.md` della radice e regole senza `paths:` | Ricaricati dal disco |
| Auto Memory | Ricaricata dal disco |
| Piano scritto in Plan Mode | Ricaricato dal disco |
| Elenco delle descrizioni delle skill | Ricaricato |

**Si riduce o torna in parte**

| Elemento | Dopo la compattazione |
|--------|---------|
| Regole con `paths:` e `CLAUDE.md` delle sottocartelle | Riassunti; tornano quando Claude rilegge un file corrispondente |
| File letti o modificati | Restano i percorsi di al massimo cinque file, i più recenti fra i modificati; Claude li rilegge se servono |
| Skill invocate | Reiniettate, fino a 5.000 token per skill e 25.000 in totale |
| Contesto aggiunto dagli hook | Riassunto con il resto |

Se una regola deve resistere alla compattazione, spostala nel `CLAUDE.md` della radice o toglile il frontmatter `paths:`. In una skill lunga metti all'inizio le istruzioni più importanti, perché il troncamento conserva la parte iniziale del file. Per un controllo più fine c'è l'hook `SessionStart` con matcher `compact`, che reinietta contesto dopo ogni compattazione (vedi [capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code)).

#### Compattare solo una parte e riprendere il filo

Per riassumere solo una parte della conversazione usa `/rewind`. Seleziona un messaggio e scegli **Summarize from here** per la parte successiva, o **Summarize up to here** per quella precedente. Il resto rimane intatto.

`/recap` genera un riepilogo della sessione di al massimo 400 caratteri, da leggere nel terminale. Non sostituisce la cronologia, quindi non libera contesto. Serve a riprendere il filo dopo una pausa. Claude Code lo mostra anche da sé, quando torni al terminale dopo qualche minuto.

Se il lavoro deve passare a un'altra cartella, a un altro strumento o a un collega, c'è la skill `handoff` di Matt Pocock. Riassume la conversazione in un documento, salvato nella cartella temporanea del sistema, da cui un altro agente può ripartire. La trovi nella [sezione 10.3.6](10-skill.md#1036-mattpocockskills).

### 8.6 Subagent: la strategia strutturale

`/compact` e `/clear` si usano quando il contesto è già pieno. I subagent evitano che si riempia. Secondo la documentazione Anthropic permettono di *«preservare il contesto mantenendo esplorazione e implementazione fuori dalla conversazione principale»*. Il [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato) li spiega in dettaglio. In breve:

1. Il main agent delega un task a un subagent, built-in come `Explore` oppure custom.
2. Il subagent lavora in una **finestra separata**, con tool e istruzioni propri.
3. Alla fine restituisce solo un sommario: non i 30 file letti, non gli 80 KB di output della build.

Conviene soprattutto in tre casi:

- **Ricerca di pattern in molti file.** Prendi la richiesta *«Trova tutte le funzioni PHP che non hanno nonce verification nel plugin»*. Il main agent leggerebbe ~50 file e li terrebbe in contesto. Con un subagent ricevi un sommario di 7 funzioni vulnerabili, con file e riga.
- **Audit massivi.** Per la code review di un plugin, tre subagent paralleli (sicurezza, performance, stile) producono tre sommari. Il main agent li aggrega senza vedere i singoli file.
- **Esplorazione di un'area sconosciuta.** Prima di un refactor chiedi a `Explore` *«capisci come è strutturato il modulo notifiche»*. Ricevi un sommario di circa 1.500 token al posto di 60.000 token di codice.

Se ti accorgi di aver letto 30 file per produrre 200 token di output, era un lavoro da subagent.

### 8.7 Modelli con finestra 1M token: quando passarci

Sui modelli attuali la finestra da 1M c'è già, sull'API e in Claude Code. Il suffisso `[1m]` serve solo per Opus 4.6 e Sonnet 4.6. Claude Code però compatta intorno ai 367.000 token: per usare tutta la finestra serve `/autocompact 1M`.

Sull'API, dalla generazione 4.6 in poi, il prezzo per token è identico tra 200K e 1M. L'unica eccezione è Haiku 5.5, che oltre 100K token di prompt quintuplica le tariffe. Paghi però tutti i token che usi, e un contesto grande costa in attenzione del modello (vedi il context rot nella [sezione 8.1](#81-cosè-il-contesto-e-perché-conta)).

#### Modelli con 1M nativo (dicembre 2026)

| Modello | Finestra in Claude Code | Note |
|---|---|---|
| Fable 5.2, Fable 5.1, Fable 5 | 1M nativo | `fable` punta a Fable 5.2 |
| Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | 1M nativo | `opus` punta a Opus 5.6 |
| Sonnet 5.6, Sonnet 5.5, Sonnet 5 | 1M nativo | `sonnet` punta a Sonnet 5.6 |
| Haiku 5.5 | 1M nativo | `haiku` punta a Haiku 5.5; oltre 100K token di prompt costa di più |
| Opus 4.6, Sonnet 4.6 | 200K, 1M con `[1m]` | Su alcuni piani richiede crediti di utilizzo |
| Haiku 4.5 | 200K | Senza variante da 1M |

#### Sintassi di attivazione per i modelli che la richiedono

Per Opus 4.6 e Sonnet 4.6 aggiungi il suffisso al nome del modello:

```bash
# Durante una sessione
/model claude-opus-4-6[1m]

# All'avvio dal terminale
claude --model "claude-sonnet-4-6[1m]"

# Variabile d'ambiente (default per ogni nuova sessione)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **Stato attuale (verificato il 22 dicembre 2026 sulla [documentazione ufficiale](https://platform.claude.com/docs/en/build-with-claude/context-windows) e sulla [configurazione dei modelli di Claude Code](https://code.claude.com/docs/en/model-config)).** Con `[1m]`, Opus 4.6 è incluso nei piani Max, Ultra, Team ed Enterprise e richiede crediti di utilizzo su Pro. Sonnet 4.6 li richiede su tutti i piani in abbonamento. Sull'API pay-as-you-go entrambi sono accessibili.
>
> Dietro un gateway LLM la finestra effettiva dipende da come è configurato. Se il gateway si ferma a 200K, imposta `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`: così Claude Code compatta prima di superare il limite. Per lo stato aggiornato c'è la [tabella modelli ufficiale](https://platform.claude.com/docs/en/models/overview).

#### Quando ha senso usare tutta la finestra da 1M

La scelta di oggi è fra i 400.000 token predefiniti e `/autocompact 1M`. Conviene alzare la soglia in casi come questi:

- **Audit di un plugin con oltre 80 file PHP**, quando devi ragionare su pattern incrociati. Un esempio: tutti i punti in cui si accede al database, in una sola passata.
- **Confronto tra due branch grandi** prima di un merge complesso.
- **Migrazione cross-modulo**, quando le decisioni in un'area dipendono da come lavorano altre 5-6.
- **Documentazione legacy estesa**, da tenere completa nel contesto per scrivere una guida nuova coerente con tutto.

#### Quando NON serve

- **Task su pochi file** (3-10): i 400.000 token predefiniti bastano e avanzano.
- **Debug puntuali** o fix di un bug isolato.
- **Refactor incrementale**, una funzione alla volta.
- **Sessioni esplorative** in cui cambi spesso direzione: meglio un `/clear` ogni tanto.

### 8.8 Regola pratica e mentalità

> Se ti accorgi di aver fatto tre cose diverse nella stessa sessione, probabilmente avresti dovuto usare `/clear` due volte.

Le sessioni focalizzate danno risultati migliori e consumano meno token. Il contesto è **una risorsa scarsa, non una pattumiera**.

#### Strumenti di gestione del contesto: dove sono nella guida

- Modello giusto per il task: [sezione 5.5](05-plan-mode.md#55-opusplan-il-modello-giusto-per-la-cosa-giusta) (`opusplan`, scelta del modello)
- `CLAUDE.md` sotto le 200 righe e `MEMORY.md` come indice, con i topic file on-demand: [capitolo 7](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory)
- Solo le skill che servono: [capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione)
- Subagent: [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)
- Hook per filtrare l'output dei tool: [capitolo 13](13-hook.md#13-hook-automatizzare-il-lifecycle-di-claude-code)

### 8.9 L'architettura giusta: guida alla scelta

Claude Code si estende con cinque meccanismi: `CLAUDE.md`, Auto Memory, skill, subagent e hook. I casi d'uso si sovrappongono. Una convenzione di codice va in `CLAUDE.md` o in una skill? Un'automazione va in un hook o in un custom slash command? Un'area sconosciuta la esplora il main agent o un subagent?

#### 8.9.1 CLAUDE.md

- **Caso d'uso**: convenzioni, stack, regole invalicabili che valgono per ogni sessione di un progetto (linguaggio, framework, struttura cartelle, comandi build, anti-pattern da evitare).
- **Costo contesto**: alto, caricato per intero ogni sessione. Tieni il file < 200 righe.
- **Quando usarlo**: hai regole stabili che il modello deve sempre conoscere prima di iniziare a lavorare.
- **Limite**: il file di progetto non copre le preferenze cross-progetto (per quelle, `~/.claude/CLAUDE.md` e `~/.claude/rules/`) né gli apprendimenti dinamici (per quelli, Auto Memory).

`CLAUDE.md` è la prima cosa che Claude legge quando apri una sessione in un progetto. Ogni riga è una regola da rispettare in qualunque task.

Per decidere fatti una domanda: questa regola deve valere anche la prossima volta che apro Claude Code qui? Se sì, va in `CLAUDE.md`. Se vale solo per la sessione o per un singolo task, scrivila in chat.

Il file contiene regole operative asciutte, non documentazione discorsiva o tutorial. È statico: non si adatta a ciò che Claude impara nel tempo.

#### 8.9.2 Auto Memory

- **Caso d'uso**: apprendimenti che attraversano le sessioni dello stesso repository: comandi di build, correzioni da ricordare, decisioni che Claude non può ricavare dal codice.
- **Costo contesto**: basso, perché si carica solo `MEMORY.md` (indice, max ~10.000 token); i topic file sono on-demand.
- **Quando usarlo**: vuoi che Claude impari nel tempo da come lavori, senza ripetere le stesse istruzioni a ogni nuova sessione.
- **Limite**: non è un repository di documentazione: solo regole/preferenze concise. Se l'indice `MEMORY.md` cresce oltre 200 righe va potato.

Claude scrive da solo in Auto Memory quando impara qualcosa da ricordare: un tuo modo di lavorare, una preferenza di stile, una correzione ripetuta. L'indice `MEMORY.md` si carica sempre, i topic file solo quando servono (vedi [sezione 7.10](07-memoria.md#710-anatomia-della-cartella-memory)).

Se correggi Claude sulla stessa cosa per la seconda volta, quella correzione va memorizzata. La memoria resta legata al progetto e alla macchina locale (vedi [sezione 7.9](07-memoria.md#79-dove-vivono-le-memorie)). Le preferenze valide in ogni progetto vanno in `~/.claude/CLAUDE.md` o in `~/.claude/rules/`.

All'avvio Claude Code legge solo le prime 200 righe (o 25 KB) dell'indice. Ciò che supera la soglia non viene letto, quindi elimina periodicamente le voci obsolete.

#### 8.9.3 Skill

- **Caso d'uso**: playbook codificato e riusabile (procedura, framework di analisi, pattern di scrittura) invocabile da qualunque sessione.
- **Costo contesto**: basso, la descrizione (max 1.536 caratteri) entra in un elenco con budget complessivo dell'1% della finestra; contenuto pieno solo se invocata.
- **Quando usarla**: una procedura ricorrente che vuoi standardizzare o distribuire (`/security-review`, `/simplify`, skill aziendali).
- **Limite**: con molte skill il budget si esaurisce e le descrizioni meno usate vengono tolte: meglio 10 skill mirate che 50 «non si sa mai».

Una skill è un file Markdown che entra nel contesto quando la invochi con `/nome-skill` o quando Claude la sceglie. Contiene istruzioni, check-list e riferimenti a pattern o framework. Può anche orchestrare subagent, usare tool e produrre output strutturati.

Scrivila per una procedura che ripeti spesso, o che vuoi condividere con il team. I casi tipici sono la review di sicurezza, l'analisi di performance e il refactoring secondo uno stile concordato. La scrivi una volta e ottieni lo stesso procedimento a ogni invocazione.

Il rischio, con troppe skill, è perdere le descrizioni di quelle che invochi meno (vedi [sezione 8.2](#82-cosa-pesa-nel-contesto)). Regola pratica: installa solo le skill che usi almeno una volta a settimana.

#### 8.9.4 Subagent

- **Caso d'uso**: task read-heavy che gonfierebbe il main context: audit, esplorazione codebase, ricerca pattern in molti file, analisi comparative.
- **Costo contesto**: quasi zero sul main, perché gira in finestra separata, restituisce solo il sommario.
- **Quando usarlo**: stai per leggere 20+ file per produrre un output sintetico, oppure vuoi parallelizzare 3 audit indipendenti.
- **Limite**: latenza maggiore (è un'altra chiamata), niente stato condiviso tra subagent e main (salvo i fork, che ereditano la conversazione), il sommario può perdere dettagli.

Il subagent è un'istanza separata di Claude. Riceve un task preciso, legge i file, costruisce l'analisi e restituisce solo il risultato. I file che ha letto non entrano nel contesto principale.

Usalo quando stai per leggere più di 20 file per un output di poche righe. Funziona bene in parallelo. Tre subagent su tre aree del codebase finiscono prima di un solo main agent che le esplora in sequenza, e il contesto principale resta leggero.

Il subagent non vede le analisi e i ragionamenti già fatti dal main agent. Fanno eccezione i fork, che ereditano la conversazione (vedi [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)). Se una decisione richiede i dettagli dei file originali, non delegare.

#### 8.9.5 Hook

- **Caso d'uso**: automazione deterministica su eventi del lifecycle (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, ecc.): formattazione, validazione, log, blocchi di sicurezza.
- **Costo contesto**: zero o negativo, perché spesso un hook *riduce* il contesto filtrando output rumoroso prima che arrivi al modello.
- **Quando usarlo**: vuoi che qualcosa accada sempre in risposta a un evento, indipendentemente dalla decisione del modello.
- **Limite**: è deterministico, non semantico: non «capisce», esegue. Non sostituisce subagent o skill quando serve giudizio del modello.

Un hook è un comando shell, o uno script, che parte da solo a un evento di Claude Code. Per esempio prima o dopo l'uso di un tool, all'invio di un messaggio, a fine sessione. Se usare una skill o un subagent lo decide Claude, l'hook invece scatta sempre.

Usalo quando una cosa deve succedere sempre, o mai. Alcuni esempi: `prettier` dopo ogni `Edit`, un lint check prima di ogni `Bash`, il blocco dei comandi pericolosi.

L'hook non sa perché Claude sta usando quel tool. Per una regola come «formatta solo se è un file di produzione» serve il giudizio di Claude, quindi una skill o un'istruzione in `CLAUDE.md`.

**Come scegliere.** Parti dal sintomo:

- Correggi Claude sulla stessa cosa per la seconda volta: metti la regola in `CLAUDE.md` o in Auto Memory. In `CLAUDE.md` va solo ciò che vale per ogni sessione del progetto.
- Leggi decine di file per produrre un sommario: usa un subagent.
- Ripeti la stessa procedura per la terza volta: scrivi una skill. Può a sua volta delegare: `/security-review`, per esempio, affida la lettura massiva a un subagent `Explore` e poi compone il report.
- Vuoi che qualcosa succeda comunque: usa un hook. Si affianca agli altri quattro, non li sostituisce.

### 8.10 Prompt cache e osservabilità del consumo

A ogni turno Claude Code rispedisce l'intero contesto. Per non pagarlo ogni volta per intero applica da solo il prompt cache di Anthropic.

#### Come funziona il prompt cache

Il **prompt cache** memorizza il prefisso di una richiesta, cioè la sua parte iniziale. Nella richiesta successiva la parte rimasta identica viene riletta dalla cache, e solo quella nuova viene elaborata da zero.

La lettura costa di norma il **10% del prezzo normale dei token di input**, con un risparmio del 90%. Sui modelli più recenti costa ancora meno: 5% su Opus 5.6, Opus 5.5, Sonnet 5.6 e Sonnet 5.5, 2,5% su Fable 5.2 e Fable 5.1. Anche le risposte arrivano prima. In una sessione lunga, con molti server MCP attivi, la differenza si sente.

La corrispondenza è esatta: un cambiamento in un punto qualsiasi ricalcola tutto ciò che viene dopo. Non esiste una cache per singolo file. Per questo Claude Code ordina ogni richiesta in **tre layer**, dal più stabile al più variabile:

| Layer | Contenuto | Cambia quando |
|---|---|---|
| System prompt | Istruzioni di base, definizioni dei tool | Cambia l'insieme dei tool caricati |
| Contesto di progetto | `CLAUDE.md`, Auto Memory, regole senza `paths:` | All'avvio, dopo `/clear` o `/compact` |
| Conversazione | Messaggi, risposte, tool results | A ogni turno |

Un cambiamento nella conversazione lascia in cache i due layer superiori. Uno nel system prompt invalida tutto. Contano anche modello ed effort. Ogni modello ha la sua cache, e sulla maggior parte dei modelli ce l'ha anche ogni livello di effort. Fanno eccezione, a dicembre 2026, Opus 5.5 e successivi, Sonnet 5.5 e successivi, Fable 5.1 e successivi e Haiku 5.5.

Per entrare in cache un blocco deve superare una soglia minima di token:

| Modello | Minimo token |
|---|---|
| Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5 | 512 token |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1.024 token |
| Opus 4.7 | 2.048 token |
| Opus 4.6, Opus 4.5 | 4.096 token |
| Haiku 4.5 | 4.096 token |

Il system prompt di Claude Code (~4.200 token) supera la soglia su tutti i modelli. Il valore è un ordine di grandezza, perché i modelli più recenti usano una versione più breve. Quella completa resta su Haiku 4.5, Sonnet 5, Opus 4.7 e modelli precedenti. Con `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` o `0`) scegli tu quale usare.

**TTL della cache.** La cache scade dopo un periodo di inattività, e ogni richiesta che la legge azzera il timer. L'API ha due durate, 5 minuti e un'ora. La seconda costa di più in scrittura.

A dicembre 2026 Claude Code chiede l'ora solo per la conversazione principale, con un abbonamento Claude entro l'uso incluso nel piano. Con API key, cloud provider o crediti di utilizzo il default è 5 minuti. Lo è di norma anche per subagent, workflow e compattazione. Puoi scegliere tu, con i valori `5m` e `1h`:

- per la conversazione principale, l'impostazione `promptCacheTtl` o la variabile `CLAUDE_CODE_PROMPT_CACHE_TTL`;
- per il resto, l'impostazione `subagentPromptCacheTtl`.

**Cosa invalida la cache.** Dopo una di queste azioni il turno successivo è più lento e costoso, poi il nuovo prefisso torna in cache:

- cambi modello, anche con `opusplan`, che passa da Opus a Sonnet a ogni ingresso o uscita dal Plan Mode
- cambi effort sui modelli in cui ogni livello ha la sua cache
- attivi la fast mode
- colleghi o rimuovi un server MCP con i tool caricati subito anziché differiti, o abiliti un plugin che ne fornisce uno
- neghi un tool intero con una regola di deny, senza tool search
- compatti la conversazione
- accumuli molte immagini
- aggiorni Claude Code

**Cosa non la invalida.** Puoi modificare i file del repository, cambiare permission mode o output style, invocare skill e comandi, usare `/recap` e `/rewind` o lanciare un subagent. Anche una modifica a `CLAUDE.md` durante la sessione lascia intatta la cache, ma **non si applica subito**. Claude Code legge il file della radice e quello utente all'avvio. La nuova versione entra al successivo `/clear`, `/compact` o riavvio.

**I file letti.** I contenuti letti con `Read` e gli altri tool results entrano nel layer della conversazione. Dal turno successivo si rileggono dalla cache, ma la prima scrittura si paga per intero. Restano nella finestra finché non compatti.

#### Monitorare con `/cost` e `/usage`

`/usage` mostra il consumo della sessione, i limiti del piano e le statistiche di attività. `/cost` e `/stats` sono alias, e `/stats` apre direttamente la tab delle statistiche.

Il blocco Session riporta i token per modello e una stima in dollari, calcolata in locale a prezzo di listino. Serve a chi usa l'API. Con un abbonamento Pro, Max o Ultra la cifra non è ciò che paghi: guarda le barre di utilizzo del piano nella stessa schermata. Questo è l'esempio della [documentazione sui costi](https://code.claude.com/docs/en/costs):

```
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
```

Dopo la prima risposta dell'API il blocco ha una riga in più, `Prompt cache (main)`. La documentazione la mostra in un esempio separato, con numeri indipendenti da quelli qui sopra:

```
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

La riga, qui accorciata, dice se la cache lavora. Riporta:

- il numero di richieste e la quota di token di input serviti dalla cache
- i *miss*, con l'orario dell'ultimo, i token riscritti e la causa probabile, come un cambiamento nelle definizioni dei tool
- le ricostruzioni attese dopo una compattazione
- lo stato della cache, calda o fredda, con il TTL in vigore

Riguarda solo la conversazione principale, non i subagent, e `/clear` la azzera con il resto del blocco. Leggila così:

- **Quota alta dalla cache, pochi miss**: va tutto bene, il peso fisso si ammortizza su molti turni.
- **Miss frequenti**: il prefisso cambia di continuo. Cerca un cambio di modello o di effort, un server MCP collegato a metà sessione con i tool caricati subito, una compattazione appena avvenuta.
- **Nessun dato di cache**: la riga termina con `no prompt caching reported by the API`. Controlla gateway e provider, che potrebbero rimuovere i marcatori di cache.

Nelle sessioni lunghe lancia `/usage` ogni 15-20 turni. Con un abbonamento vedi anche quanto pesano skill, subagent, plugin e singoli server MCP. La schermata segnala i comportamenti che incidono per almeno il 10%, come il contesto lungo o i miss di cache. Se un turno è molto pesante, lì Claude ha letto qualcosa di voluminoso: la prossima volta delegalo a un subagent (vedi [sezione 8.6](#86-subagent-la-strategia-strutturale)).

#### Env var rilevanti

```bash
# TTL di un'ora per la conversazione principale
# anche con API key o cloud provider
# (le scritture in cache costano di più)
CLAUDE_CODE_PROMPT_CACHE_TTL=1h

# Budget fisso di thinking: solo per i modelli a budget
# fisso, come Opus 4.6 e Sonnet 4.6 senza ragionamento
# adattivo
MAX_THINKING_TOKENS=8000
```

Il flag `--exclude-dynamic-system-prompt-sections` serve invece ai carichi automatizzati con più utenti:

```bash
# Con -p sposta il contesto per utente (per esempio il
# percorso di Auto Memory) fuori dal system prompt:
# la cache diventa riusabile tra utenti e macchine
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` ormai conta poco. Fable, Sonnet 5 e successivi, Haiku 5.5 e Opus 4.7 e successivi usano sempre il ragionamento adattivo e ignorano i valori diversi da zero. Su Opus 5.5 e successivi, Sonnet 5.5 e successivi, Haiku 5.5 e Fable nemmeno `0` spegne il thinking. Per contenere i token di output regola l'effort, con `/effort` o dal selettore di `/model`.

Per il debug, `DISABLE_PROMPT_CACHING=1` disattiva la cache su tutti i modelli.

> Per disabilitare Auto Memory, un'altra voce che entra nel prefisso, vedi il [capitolo 7](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory). Per misurare il peso dei server MCP e disattivare quelli inutilizzati, vedi la [sezione 11.7](11-mcp.md#117-gestire-il-costo-dei-server-mcp-sul-contesto).

---

> ← [7. Memoria persistente: CLAUDE.md e Auto Memory](07-memoria.md) | [Indice](README.md) | [9. Sicurezza, permessi e guardrail](09-sicurezza.md) →
