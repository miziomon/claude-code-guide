# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [4. Comandi e scorciatoie essenziali](04-comandi.md) | [Indice](README.md) | [6. Prompt engineering: scrivere prompt efficaci](06-prompt-engineering.md) →

---

## 5. Plan Mode: pensare prima di scrivere

In **Plan Mode** Claude legge il progetto, può lanciare comandi shell di esplorazione e propone un piano. Le modifiche ai file restano bloccate finché non approvi. È probabilmente la prima funzione da imparare per usare Claude Code in sicurezza.

### 5.1 Perché è importante

Senza Plan Mode Claude esegue subito: chiedi una «piccola correzione» e ti ritrovi 12 file modificati in 15 secondi. Con Plan Mode prima si ragiona sul piano, poi si tocca il codice.

### 5.2 Come attivarlo

Hai tre modi per entrare:

- **`/plan`** funziona da qualunque modo di permesso. Puoi aggiungere subito il compito: `/plan correggi il bug di autenticazione`.
- **`Shift+Tab`** passa al modo di permesso successivo. Premilo finché nella prompt bar leggi `⏸ plan mode on`.
- **`claude --permission-mode plan`** avvia la sessione già in pianificazione.

Il ciclo di `Shift+Tab` è `default → acceptEdits → plan`, poi `bypassPermissions` e `auto` quando sono disponibili (vedi la [sezione 4.7](04-comandi.md#47-scorciatoie-da-tastiera)). Da `default` servono quindi due pressioni. Da `auto`, che dalla v2.1.284 è il modo di partenza su tutti i piani, ne servono tre, perché la prima riporta a `default`.

> **Controlla sempre l'indicatore**: se la sessione è partita in modalità fullscreen, con un terminale largo almeno 110 colonne, `/plan` può aprire il piano in una barra laterale. In quel caso resti nel modo di permesso in cui eri, `Shift+Tab` salta `plan` e le modifiche **non** sono bloccate. Se non leggi `plan mode on`, esci e riavvia con `claude --permission-mode plan`.

Per far partire in Plan Mode tutte le sessioni da terminale di un progetto, imposta `"defaultMode": "plan"` dentro `permissions` in `.claude/settings.json`.

> **Nota Windows**: se `Shift+Tab` non cambia modo, usa `Alt+M` oppure il comando `/plan`. Succede quando il runtime non abilita la modalità di input VT.

### 5.3 Strumenti disponibili in Plan Mode

Claude usa gli strumenti di lettura e ricerca:

- `Read` per leggere i file
- `Glob` e `Grep` per cercare, ma solo su Windows: dalla v2.1.117 su macOS, Linux e WSL Claude cerca con `find` e `grep` attraverso `Bash`
- `WebFetch` e `WebSearch` per la ricerca online
- `Agent` (il tool un tempo chiamato `Task`) per delegare ricerche a subagent, quando Claude lo ritiene utile

Anche **`Bash` è ammesso**, per i comandi di esplorazione. Chi li controlla dipende dalla sessione:

- Se l'auto mode è disponibile, li esamina il suo classifier al posto tuo: quelli approvati girano, quelli respinti vengono bloccati. È il comportamento di default, regolato dall'impostazione `useAutoModeDuringPlan`.
- Se l'auto mode non è disponibile, o hai messo `useAutoModeDuringPlan` a `false`, Claude Code chiede la tua approvazione. Fanno eccezione i comandi che riconosce come di sola lettura.

Le **modifiche ai file** (`Edit`, `Write`, `NotebookEdit`) restano bloccate fino all'approvazione del piano. Il blocco riguarda solo questi strumenti: un comando shell che gira durante la pianificazione può comunque cambiare dei file.

C'è un caso in cui il blocco non vale: le sessioni interattive da terminale avviate con il modo `bypassPermissions` disponibile nel ciclo. Claude riceve ancora l'istruzione di non modificare nulla, ma Claude Code non la fa rispettare.

### 5.4 Esempio di workflow con Plan Mode

```
[/plan, oppure Shift+Tab fino a "plan mode on"]

Prompt: "Devo migrare il sistema di logging da error_log() a Monolog.
Analizza tutte le occorrenze e proponi un piano di migrazione incrementale."

Claude risponde con:
- Elenco dei 23 file coinvolti
- Strategia di migrazione in 4 fasi
- Rischi e punti di attenzione
- Stima di complessità per ogni fase

[Rivedi il piano]
[Se ok: scegli un'opzione "Yes" nel menu di approvazione]
[Claude esegue il piano]
```

Per trovare le occorrenze di `error_log()` Claude lancia `grep` attraverso `Bash`. Se l'auto mode è disponibile, il classifier approva da sé i comandi di sola lettura e non ti chiede nulla.

#### Approvare (o respingere) il piano

Quando il piano è pronto, Claude lo presenta e chiede come procedere con un menu a tre voci:

- **Yes, and use auto mode**: approva e prosegue in auto mode. Se l'auto mode non è disponibile, la voce diventa **Yes, auto-accept edits**. Se hai avviato la sessione con il modo `bypassPermissions` disponibile, propone di passare a quello.
- **Yes, manually approve edits**: approva, ma ogni modifica ti verrà sottoposta una per una.
- **No, keep planning**: resta in Plan Mode e dici a Claude che cosa cambiare.

Prima di scegliere puoi premere `Ctrl+G` per aprire il piano nel tuo editor di testo e correggerlo.

> **Attenzione a `Shift+Tab`**: davanti a questo menu **approva il piano**. Per uscire senza approvare premi prima `Esc`, poi `Shift+Tab`. Quando il menu non è aperto, invece, `Shift+Tab` esce da Plan Mode passando al modo successivo del ciclo.

Se l'esplorazione ha riempito la finestra di contesto, è utile l'impostazione `showClearContextOnPlanAccept`. Aggiunge in cima al menu una quarta voce, che approva il piano e insieme svuota il contesto accumulato durante la pianificazione.

Dopo l'approvazione, per tornare a pianificare rientra con `Shift+Tab` o anteponi `/plan` al prompt successivo.

### 5.5 opusplan: il modello giusto per la cosa giusta

Per analizzare un problema complesso serve un modello che ragiona bene. Eseguire un piano già approvato è spesso un lavoro più meccanico: edit ripetitivi, codice di pattern già definito, comandi da lanciare.

**`opusplan`** è un alias di modello che segue questa divisione: usa **Opus durante Plan Mode** e passa da solo a Sonnet quando approvi il piano. Lo attivi così:

```bash
# Durante una sessione
/model opusplan

# All'avvio
claude --model opusplan

# In settings.json (persistente)
{ "model": "opusplan" }
```

>
> **`opusplan` e la finestra da 1M.** In Plan Mode `opusplan` usa la **stessa finestra di contesto dell'alias `opus`**. Quanto è grande dipende dai modelli a cui puntano gli alias:
>
> - Con i modelli attuali dell'API Anthropic (Opus 5.6 in pianificazione, Sonnet 5.6 in esecuzione, vedi [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude)) entrambe le fasi hanno la finestra da 1M, su tutti i piani e senza configurazione.
> - Se hai fissato gli alias su Opus 4.6 e Sonnet 4.6, la finestra resta a 200K. Per avere 1M su entrambe le fasi usa l'alias **`opusplan[1m]`**, selezionabile anche da `/model` dalla v2.1.265 ([fonte ufficiale](https://code.claude.com/docs/en/model-config#opusplan-model-setting)).
>
> In alternativa, `claude --model opus` (oppure `/model opus` in sessione) mette tutto su Opus. Paghi Opus anche in esecuzione, quindi tienilo per i casi che lo giustificano, come un audit cross-modulo o un refactor che attraversa decine di file.
>

#### Perché ha senso (token economy)

A dicembre 2026, sull'API Anthropic, Opus 5.6 costa 4/20 dollari per milione di token (input/output) e Sonnet 5.6 2/10, cioè la metà. Di solito è nell'esecuzione che si accumula il grosso dei token: lettura di file, scrittura di codice, output dei tool. Se la affidi a Sonnet e tieni Opus per il piano, la spesa scende.

Di quanto, dipende da come dividi la sessione tra le due fasi: Anthropic non pubblica stime. Se la conversazione viene compattata durante la pianificazione, anche il riassunto lo scrive Opus e può costare di più. Per misurare il consumo in tempo reale usa [`/context`, nel capitolo 8](08-contesto.md#8-gestione-del-contesto).

#### Il principio: non sempre serve Opus

È facile pensare che convenga usare sempre il modello migliore. Opus però fa la differenza sul **ragionamento complesso**, non su ogni task. Per rinominare una variabile, applicare un pattern già deciso o fare un refactor guidato da regex, Sonnet è adeguato e più rapido.

> Chiamare Opus per un edit ripetitivo è come lanciare la full test suite end-to-end per verificare il cambio di una costante: paghi tempo e token per una garanzia di cui non hai bisogno.

#### Quando NON serve usarlo

- **Task semplici e circoscritti**: per un bug isolato o una modifica a un singolo file basta Sonnet. Con `opusplan` attivo useresti Opus inutilmente ogni volta che entri in Plan Mode per abitudine.
- **Sessioni senza Plan Mode**: se non pianifichi mai, `opusplan` usa solo Sonnet. Tanto vale impostare `sonnet`.
- **Lavori in abbonamento**: Opus è compreso nel piano, quindi non risparmi in fattura. Al massimo consumi più lentamente i limiti d'uso.

#### Disponibilità

`opusplan` è elencato nella [tabella ufficiale degli alias di modello](https://code.claude.com/docs/en/model-config#model-aliases) accanto a `default`, `best`, `fable`, `sonnet`, `opus`, `haiku`, `sonnet[1m]` e `opus[1m]`. Lavora sulla coppia Opus e Sonnet: non coinvolge Fable, che si sceglie con `fable`. Se non lo trovi, controlla la versione con `claude --version` e aggiorna con `claude update`.

---

> ← [4. Comandi e scorciatoie essenziali](04-comandi.md) | [Indice](README.md) | [6. Prompt engineering: scrivere prompt efficaci](06-prompt-engineering.md) →
