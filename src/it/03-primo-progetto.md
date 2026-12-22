# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [2. Installazione e setup](02-installazione.md) | [Indice](README.md) | [4. Comandi e scorciatoie essenziali](04-comandi.md) →

---

## 3. Il primo progetto end-to-end

Vediamo un flusso completo, con un plugin WordPress da analizzare.

### 3.1 Step 1: Posizionati nella directory del progetto

```bash
cd ~/mavida/wp-access-control-block
```

> Claude Code usa **sempre** la directory corrente come contesto di lavoro. Per lavorare su un progetto specifico non lanciare `claude` dalla home.

### 3.2 Step 2: Inizializza il progetto

```bash
claude
```

Una volta dentro la sessione interattiva, esegui:

```
/init
```

Il comando analizza la struttura del progetto e genera nella root un file `CLAUDE.md`, oppure propone miglioramenti se esiste già. Il file contiene:

- Panoramica del progetto (stack tecnologico rilevato)
- Architettura principale
- Comandi di build/test rilevati (da `package.json`, `composer.json`, ecc.)
- Convenzioni del codice

Ci sono anche due varianti:

- Con la variabile d'ambiente `CLAUDE_CODE_NEW_INIT=1`, `/init` ti chiede prima quali file generare, fra `CLAUDE.md`, skill e hook.
- Se arrivi da OpenAI Codex, Gemini CLI o Cursor, `/import` porta in Claude Code file di istruzioni, server MCP, comandi, subagent e skill presenti sulla macchina. Con `--dry-run` mostra che cosa importerebbe senza scrivere nulla. Per Codex e Gemini CLI te lo propone lo stesso `/init`.

### 3.3 Step 3: Rivedi e personalizza CLAUDE.md

Il file generato è un punto di partenza. Aprilo e verifica tre cose:

- I **comandi** (build, test, lint) sono quelli che usi e funzionano se lanciati dalla root.
- Le **convenzioni** sono quelle che vuoi, non il riflesso delle incoerenze del codebase.
- Ci sono le **regole non scritte**, quelle che conosci solo tu e che Claude non può ricavare da nessun file: «niente jQuery», «i test girano sul database vero».

Per rileggerlo senza lasciare la sessione usa `/memory`, che apre i file `CLAUDE.md`, oppure chiedi a Claude di mostrartelo. Il [capitolo 7](07-memoria.md#7-memoria-persistente-claudemd-e-auto-memory) spiega che cosa mettere nel file, con esempi completi.

### 3.4 Step 4: Prima richiesta

> **Attenzione alla modalità di partenza**: dalla v2.1.284 le sessioni interattive partono in auto mode su tutti i piani. Claude quindi modifica quasi tutti i file ed esegue quasi tutti i comandi senza chiedere. Scrivere «Non modificare nulla» è un'istruzione, non un blocco.

Prima di scrivere il prompt scegli la modalità:

- **Sola lettura**: premi `Shift+Tab` fino a vedere `plan mode on`. Se non compare, esci e riavvia con `claude --permission-mode plan`. In Plan Mode le modifiche ai file restano bloccate finché non approvi un piano, ma un comando di shell può ancora cambiarne ([capitolo 5](05-plan-mode.md#5-plan-mode-pensare-prima-di-scrivere)).
- **Conferma a ogni azione**: è la modalità Manual. Dall'auto mode ci arrivi con il primo `Shift+Tab`, oppure avvia con `claude --permission-mode manual`.
- **Auto mode**: non devi fare nulla. Come funziona è spiegato nella [sezione 9.5](09-sicurezza.md#95-modalità-pericolose).

Per questa esplorazione usa Plan Mode e scrivi:

```
Analizza la struttura del plugin e spiegami:
1. Come è organizzato il codice (namespaces, pattern)
2. Come viene registrato il Gutenberg block
3. Dove sono gestiti i controlli di accesso
Non modificare nulla, solo esplora e riporta.
```

Claude legge i file rilevanti, scrive l'analisi e si ferma in attesa di altre istruzioni.

### 3.5 Step 5: Esci dalla sessione

```
/exit
```

Oppure usa `/quit`, che è un alias, o premi `Ctrl+D` due volte (la prima mostra solo un suggerimento di conferma). Se sei collegato a una sessione in background, `/exit` si limita a staccarti e la sessione continua a lavorare.

Uscire non cancella niente: la conversazione resta salvata sulla macchina e puoi riprenderla da dove l'hai lasciata. Chiudi pure la sessione quando hai finito un blocco di lavoro, invece di lasciarla aperta per giorni ad accumulare contesto.

### 3.6 Step 6: Riprendi dove hai lasciato

Quando torni al progetto:

```bash
cd ~/mavida/wp-access-control-block
claude --continue
```

Il flag `--continue` (forma breve `-c`) carica la sessione più recente di questa directory. Per riprenderne un'altra:

- `claude --resume` (o `-r`) mostra una lista di sessioni passate tra cui scegliere. Accetta anche l'ID o il nome di una sessione (`claude --resume auth-refactor`).
- Il nome si assegna con `--name` all'avvio o con `/rename` durante il lavoro.
- Dentro una sessione già aperta usa `/resume [sessione]`.
- Nella lista compaiono, marcate `bg`, anche le sessioni in background. Dalla v2.1.285, se ne riprendi una ancora in esecuzione si apre direttamente in questo terminale.

---

> ← [2. Installazione e setup](02-installazione.md) | [Indice](README.md) | [4. Comandi e scorciatoie essenziali](04-comandi.md) →
