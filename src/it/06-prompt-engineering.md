# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode: pensare prima di scrivere](05-plan-mode.md) | [Indice](README.md) | [7. Memoria persistente: CLAUDE.md e Auto Memory](07-memoria.md) →

---

## 6. Prompt engineering: scrivere prompt efficaci

Conosci i comandi, le scorciatoie e Plan Mode: sai *cosa* puoi chiedere a Claude Code. Adesso vediamo *come* chiederlo. Il prompt engineering è questo, e spesso decide se ottieni il risultato al primo colpo o dopo tre tentativi. È anche la base tecnica del *vibe coding* di cui parla la [Premessa](00-premessa.md#premessa). Lì non scrivi il codice riga per riga: scrivi istruzioni precise e il modello genera il codice che avevi in mente.

Il modo ingenuo di lavorare con l'IA ha un nome, **Hope Coding**. Lanci una richiesta generica e *speri* che il modello indovini. Ogni tanto funziona, spesso no, e nei casi peggiori produce codice che sembra giusto e non lo è. Tratta invece l'IA come un collaboratore senior che prende tutto alla lettera. Digli di cosa hai bisogno, in quale contesto, con quali vincoli e in che formato vuoi la risposta.

Il prompt engineering del 2026 non è quello del 2023. Le formule magiche e l'«agisci come un esperto» contano meno, perché i modelli sono migliorati. Restano importanti due cose: la **struttura** del prompt (contesto, task, vincoli, output) e le informazioni che metti a disposizione del modello prima di chiedere. La seconda si chiama *context engineering*. In Claude Code passa da `CLAUDE.md`, Auto Memory e file letti dai subagent, e la approfondiamo nei capitoli 7 e 8.

> **Quanto durano questi consigli.** Le tecniche che seguono riflettono lo stato dell'arte a dicembre 2026 (Claude 4.x e la generazione 5, cioè Claude 5.x) e cambiano in fretta. Per gli aggiornamenti consulta la [doc Anthropic ufficiale](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), che rimanda alle guide di ciascun modello, e la [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 Cos'è il prompt engineering e perché conta in CLI

Il prompt engineering è la tecnica di scrivere richieste che producono risultati prevedibili e utili da un LLM. Con Claude Code tieni a mente tre cose:

- **Un prompt lungo non è un prompt migliore.** Se è prolisso, il modello rischia di perdere il punto. Conta quante informazioni utili contiene.
- **Un prompt brillante non basta.** Se è vago, il risultato è mediocre. Una lista di controllo noiosa ma specifica funziona molto meglio.
- **In CLI il prompt è un'azione.** Nella chat web ottieni solo testo. Claude Code invece usa i **tool**: legge file, esegue comandi, modifica codice. Una richiesta ambigua può quindi produrre azioni sbagliate sul tuo filesystem, non solo una risposta sbagliata.

### 6.2 Anatomia di un prompt ben fatto

Un prompt ben fatto ha quattro ingredienti, più uno opzionale:

1. **Contesto**: qual è il progetto, chi è il pubblico (se serve), quale stack usi e quali vincoli di dominio ci sono.
2. **Task**: l'azione richiesta. Chiedi un task per volta: se mescoli richieste diverse, il risultato è confuso.
3. **Vincoli**: cosa il modello deve fare e cosa no. Per esempio lunghezza, tono, standard di codice e divieti («non usare jQuery», «niente librerie esterne», «max 100 righe»).
4. **Formato di output**: una tabella Markdown, un JSON con uno schema preciso, «solo codice senza spiegazioni», un elenco puntato.
5. **(Opzionale) Ruolo**: «agisci come un senior backend engineer». È l'ultimo perché nei task tecnici ben specificati pesa poco, come spiega la prossima sezione.

Ecco la stessa richiesta scritta in due modi. Versione vaga:

```
Scrivimi una funzione per validare un'email
```

Versione strutturata:

```
Contesto: progetto Node.js + TypeScript, validazione lato server
di form di registrazione utente. Vincolo di compatibilità con
Node 22 LTS, niente dipendenze esterne.

Task: implementa una funzione che valida una stringa email.

Vincoli:
- Pure TypeScript, no librerie
- Restituisce un Result type discriminato { ok: true, email: string } |
  { ok: false, reason: 'invalid_format' | 'invalid_domain' | 'too_long' }
- Lunghezza massima accettata: 254 caratteri (RFC 5321)
- Validazione formato base + verifica TLD presente
- Test unitari Vitest in un secondo blocco di codice

Formato output: due blocchi di codice TypeScript distinti
(implementazione + test), nessuna spiegazione fra di essi.
```

Il compito è lo stesso, ma la seconda versione dà un risultato molto migliore. Il modello non è diventato più intelligente: ha meno occasioni di sbagliare.

### 6.3 Dai ruoli ai vincoli strutturali (la rivoluzione 2026)

Per anni il primo consiglio sui prompt è stato di iniziare dal ruolo: «agisci come un senior security engineer», «sei un esperto di architetture cloud». Con i modelli di allora funzionava, perché il ruolo cambiava lo stile e la profondità della risposta.

Con i modelli di punta del 2026 il ruolo conta meno. La [guida Anthropic alle best practice di prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) vale per tutti i modelli attuali (consultata a dicembre 2026). Mette al primo posto le **istruzioni chiare e dirette**, poi il contesto con la motivazione delle istruzioni, gli esempi curati e i tag XML. Il ruolo viene dopo, e la guida lo colloca nel system prompt per orientare comportamento e tono.

Il motivo è semplice: se contesto, task e vincoli sono specifici, il modello capisce da solo quale competenza serve. Se hai già scritto «plugin WordPress su PHP 8.1, namespace PSR-4, codice per produzione», aggiungere «agisci come un senior PHP engineer» cambia poco.

In alcuni casi il ruolo resta utile:

| Situazione | Il ruolo aiuta? |
|---|---|
| Task tecnico ben specificato su modello di punta (Claude 5.x, GPT equivalenti) | No: ripete contesto e task |
| Voce narrativa forte (storytelling, copy con tono distintivo) | Sì: guida lo stile |
| Domini con riferimenti normativi ambigui (legale, fiscale, sanitario) | Sì: orienta l'interpretazione |
| Modelli più piccoli o gratuiti | Sì: sono più sensibili al ruolo |
| System prompt persistente (es. Claude Projects, custom subagent) | Sì: dà un'identità stabile alla sessione |

Per il lavoro tecnico di tutti i giorni concentrati sui vincoli.

#### Delimitatori XML-like: il pattern moderno

Quando il prompt ha più parti, separale con dei **tag in stile XML**. Il modello distingue meglio le istruzioni dal resto, per esempio dal codice da analizzare. È utile soprattutto nelle conversazioni lunghe.

```
<contesto>
Progetto WordPress, plugin custom, PHP 8.1.
Tema base: Astra. Editor a blocchi: Gutenberg.
</contesto>

<task>
Genera CSS custom per i pulsanti primari del tema (classe
.wp-block-button__link) con effetto hover moderno: leggera scala,
transizione fluida, ombra sottile.
</task>

<vincoli>
- No !important
- Responsive (mobile-first)
- Usa variabili CSS per i colori
- Commenti in italiano
</vincoli>

<formato_output>
Solo codice CSS, pronto per Aspetto → Personalizza → CSS aggiuntivo.
Nessuna spiegazione testuale.
</formato_output>
```

I nomi dei tag li scegli tu: non è XML vero, servono solo a separare i blocchi. La guida Anthropic raccomanda nomi descrittivi e coerenti da un prompt all'altro. Se il contenuto ha una gerarchia naturale, puoi annidarli.

I tag servono anche per il testo incollato, se costruisci applicazioni sull'API. La [guida di Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) suggerisce di racchiudere ogni blocco copiato da altrove (una mail, una pagina web) tra due tag `<pasted_content>`. I due tag hanno lo stesso identificativo casuale, generato dall'applicazione. Nel system prompt spieghi poi che le istruzioni lì dentro valgono solo se l'utente lo chiede nel suo messaggio. È una difesa in più contro la prompt injection indiretta, ma non una garanzia: i tag sono testo semplice e si possono imitare.

### 6.4 Le tecniche fondamentali

Ogni tecnica risolve un certo tipo di problema. Queste cinque coprono la maggior parte dei casi di chi lavora con il codice.

#### 6.4.1 Chain of Thought (CoT) — ragionamento passo passo

Chiedi al modello di **ragionare per fasi prima di rispondere**. Bastano formule semplici: «pensa passo dopo passo», «prima analizza, poi proponi». Il modello scompone il problema e affronta una parte alla volta, invece di saltare subito alla conclusione.

Un esempio, la diagnosi di un sito lento:

```
Un sito WordPress + WooCommerce è diventato lento nelle ultime
settimane (TTFB > 3s sulle pagine prodotto).

Prima di proporre soluzioni, ragiona per fasi:

1. Elenca le cause più probabili di un peggioramento del TTFB
   su WP/WooCommerce in produzione.
2. Per ogni causa, indica come verificarla (strumento gratuito,
   query SQL, log da controllare).
3. Ordina le cause per probabilità + facilità di verifica.
4. SOLO DOPO aver completato i tre step sopra, proponi un piano
   di intervento in 5 step ordinati.

Non saltare ai consigli generici tipo "usa un caching plugin".
Voglio l'analisi diagnostica prima.
```

La numerazione in 4 fasi impedisce al modello di prendere scorciatoie. La penultima riga («non saltare ai consigli generici») blocca la risposta più comune.

> L'**extended thinking** è la versione del CoT integrata nel modello, che ragiona in un blocco separato prima di rispondere. Su Opus 5.5 e successivi, Sonnet 5.5 e successivi, Haiku 5.5 e sui modelli Fable è sempre attivo. Nemmeno `Alt+T` (`Option+T` su macOS) lo spegne.
>
> In Claude Code hai due leve. La prima è l'**effort**: lo regoli con `/effort` (sezione 4.5) e vale anche per i turni successivi. La seconda è la parola **`ultrathink`**, che scrivi in un punto qualsiasi del prompt. Dalla v2.1.311 porta quel solo turno a effort `xhigh`, poi si torna al livello di prima (in VS Code dalla v2.1.316). Funziona su Opus 5.5 e successivi, Sonnet 5.5 e successivi, Haiku 5.5, Fable 5.1 e successivi: la parola si colora quando ha effetto. Sugli altri modelli aggiunge solo un'istruzione al prompt. Formule come «think hard» sono testo normale.
>
> Il ragionamento resta compresso nell'interfaccia. `Ctrl+O` apre il transcript ([sezione 4.7](04-comandi.md#47-scorciatoie-da-tastiera)), ma per leggere i riassunti del thinking devi impostare `showThinkingSummaries: true` in `settings.json`.

Il CoT scritto a mano serve ancora quando il thinking è spento, cosa possibile per esempio su Opus 5, Sonnet 5 e Haiku 4.5. In quel caso la [guida Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) consiglia di far ragionare Claude sul problema e di chiedere la risposta finale in un tag `<answer>`. Con il thinking attivo, invece, un semplice «ragiona a fondo» rende spesso più di un piano scritto a mano. La scaletta numerata resta utile quando vuoi decidere tu l'ordine dell'analisi che leggerai nella risposta.

Non chiedere però al modello di **trascrivere il proprio ragionamento interno**. Sui modelli recenti i filtri di sicurezza possono rifiutare la richiesta: chi usa l'API riceve `stop_reason: "refusal"` con la categoria `reasoning_extraction`. La [guida di Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) consiglia di lasciare il ragionamento nei blocchi di thinking. Puoi sempre chiedere una breve spiegazione della risposta o un riassunto di ciò che ha fatto.

>
> **Vale la pena quando**: diagnosi, debugging, decisioni architetturali e altri lavori in più fasi, dove il rischio è una risposta preconfezionata. Se il thinking è sempre attivo e ti serve più ragionamento, alza l'effort o usa `ultrathink`.
>
> **È imbottitura quando**: task semplici e ben definiti («rinomina questa funzione», «scrivi un test per X»). Per la [documentazione di Claude Code](https://code.claude.com/docs/en/best-practices) «think step by step» è testo normale. Può spingere un po' Claude, ma non oltre il livello di effort impostato (vedi sezione 6.6).
>

#### 6.4.2 Few-Shot Prompting — insegnare per esempi

Invece di descrivere il risultato, **mostralo con alcuni esempi**. Il modello riconosce lo schema e lo applica al nuovo input. È la tecnica più efficace per mantenere lo stesso stile su contenuti ricorrenti e per ottenere formati difficili da descrivere a parole.

Un esempio, le FAQ in tono colloquiale:

```
Devo scrivere FAQ per un sito di prodotti per la prima infanzia.
Tono: confidenziale, mai paternalistico, qualche emoji ma con
parsimonia. Risposta sintetica, max 3 righe.

Ti do due esempi del tono che voglio:

❓ Quando posso iniziare lo svezzamento?
   Le linee guida pediatriche italiane parlano di 6 mesi compiuti,
   ma ogni bimbo ha i suoi tempi 🌱. Parlane sempre col tuo
   pediatra prima di partire.

❓ Posso lavare i biberon in lavastoviglie?
   Sì, se la temperatura supera i 60 °C. Ma ricordati di
   sterilizzarli a parte una volta a settimana — la lavastoviglie
   non basta a eliminare tutto.

Ora scrivimi 5 FAQ nello stesso tono su questi argomenti:
1. Sterilizzazione del ciuccio
2. Allergie alimentari nei primi 12 mesi
3. Quando passare dal latte materno al latte di proseguimento
4. Posizione di sicurezza per il sonno
5. Vaccinazioni obbligatorie 2026
```

I due esempi sono completi. Mostrano il formato (emoji, domanda, 2-3 righe), il tono (confidenziale ma responsabile) e una regola mai scritta: nel dubbio, rimanda al pediatra.

Qui il formato è semplice e due esempi bastano. Per i casi più complessi la [guida Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) ne consiglia da tre a cinque. Devono essere vicini al caso reale e abbastanza diversi da coprire i casi limite, altrimenti il modello impara regolarità che non volevi. Racchiudili in tag `<example>` (più esempi dentro `<examples>`), così non si confondono con le istruzioni.

>
> **Vale la pena quando**: tono di voce, microcopy, schede prodotto, FAQ, classificazioni con etichette tue, formati difficili da spiegare. Di norma bastano da due a cinque esempi ben scelti.
>
> **È imbottitura quando**: task tecnici già chiari a parole. Per un test JUnit basta indicare lo stack in una frase: 2 esempi sprecano contesto. Evita anche gli 8-10 esempi «per sicurezza», perché il modello finisce per copiarli e perde generalità.
>

#### 6.4.3 Panel of Experts (Tavola rotonda)

Secondo me è la tecnica che più di tutte vale la pena imparare a fondo. Simuli una **discussione tra specialisti virtuali**, ognuno con il proprio punto di vista, e chiedi al modello di segnalarti i conflitti. Serve quando devi decidere e vuoi sentire anche le obiezioni che non ti verrebbero in mente. La sintesi finale conta poco: ti interessano i compromessi che ogni scelta comporta.

Usala per:

- **Scegliere uno stack** per un nuovo progetto (a «PHP+MySQL o Node+PostgreSQL?» ogni specialista risponde in modo diverso)
- **Valutare un'architettura** prima di scrivere il codice
- **Mettere alla prova un'idea** che ti sembra buona, per scoprire dove si rompe prima di andare in produzione
- **Chiedere un parere** prima di una decisione con conseguenze (refactor grosso, migrazione DB, una libreria che entrerà in molti file)
- **Capire un argomento** che conosci poco, ascoltando più voci

Questo prompt è un modello che puoi riusare nello sviluppo software:

```
Sei in una sessione dedicata esclusivamente ad analizzare,
suggerire ed eventualmente creare frammenti di codice.
Comportati come se stessimo facendo un dibattito in una
tavola rotonda con i seguenti esperti virtuali:

– Ingegnere informatico full stack
– Programmatore esperto in PHP
– Programmatore esperto in JavaScript, Node e React
– Database Administrator e Data Engineer
– Designer esperto in UX
– Project Manager

Per ogni domanda voglio una risposta da ciascun esperto con
la propria opinione. Se ci sono osservazioni discordanti,
fammelo notare. Ogni proposta di codice va spiegata e
commentata passo passo.
```

Funziona per tre motivi:

- **I punti di vista sono diversi.** Il full stack vede l'insieme, PHP e JS lo stack tecnico, il DBA i dati, la UX l'utente finale, il PM tempi e priorità.
- **I conflitti sono richiesti.** Senza «se ci sono osservazioni discordanti, fammelo notare» il modello tende a inventare un accordo. Il dissenso è la parte più utile.
- **Il codice va spiegato passo passo.** Così è più facile scoprire le proposte che sembrano giuste e non lo sono.

Facciamo un caso. Devi creare un tracker di task interno per un team da 8 persone. Hai tre strade: un'app PHP+MySQL, un'app Next.js + PostgreSQL o uno strumento no-code. Lanci il prompt qui sopra e prosegui così:

```
Domanda: per un task tracker interno (team 8 persone, ~500
task/mese, dashboard con filtri e una API REST per integrazione
con Slack), valutate tre opzioni:
1. App PHP+MySQL custom
2. Next.js + PostgreSQL custom
3. Tool no-code (Airtable, Notion, ClickUp)

Voglio pro/contro da ognuno di voi, e una raccomandazione
finale con i trade-off principali esplicitati.
```

Di solito il full stack ragiona sul costo di manutenzione in 3 anni, mentre PHP e JS confrontano l'esperienza di sviluppo. Il DBA solleva il tema delle migrazioni. La UX ricorda che il no-code ha già un'interfaccia eccellente, che tu non rifarai mai così bene. Il PM dice: «A 8 persone non vale la pena scrivere niente, prendete Notion». È la voce che da solo non avresti ascoltato.

>
> **Vale la pena quando**: decisioni di architettura o di stack con pro e contro reali, che non riesci a pesare da solo.
>
> **È imbottitura quando**: domande con una sola risposta tecnica («qual è la complessità di un quicksort?»). Il dibattito allunga la risposta e non aggiunge nulla.
>

#### 6.4.4 Context engineering: scegliere che cosa entra nella finestra

Puoi formulare bene la richiesta, ma il modello sa solo quello che gli dai. Non può rivedere un'architettura senza vedere il codice, né scrivere una scheda prodotto senza le brand guidelines e le schede esistenti.

Il **context engineering** è la scelta di cosa mettere a disposizione del modello prima della domanda: file, esempi, documentazione, screenshot. Se il contesto è pulito e pertinente, anche un prompt semplice funziona bene.

Il termine si è affermato a metà 2025. Anthropic lo ha definito nell'articolo [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) del 29 settembre 2025. È l'insieme delle strategie per scegliere e mantenere i token migliori durante l'inferenza. Conta tutto ciò che entra nella finestra: istruzioni di sistema, tool, server MCP, dati esterni, cronologia dei messaggi. L'articolo lo presenta come l'evoluzione naturale del prompt engineering. Come le due discipline si collocano tra le altre «ingegnerie» dell'IA è il tema della [sezione 1.7](01-cosè-claude-code.md#17-dal-prompt-engineering-al-graph-engineering).

Nella chat web significa caricare PDF, allegare immagini e usare i Project per conservare brief e file di riferimento. In Claude Code passa da tre meccanismi:

- **`CLAUDE.md`** (vedi capitolo 7): il contesto del progetto, con stack, convenzioni e regole, caricato a ogni sessione.
- **Auto Memory** (vedi capitolo 7): quello che Claude impara e annota da solo, valido anche nelle sessioni successive.
- **Subagent** (vedi capitolo 12): se il materiale è tanto, lo legge un subagent e a te arriva solo il riassunto.

L'articolo di Anthropic descrive tre tecniche per i task lunghi e, a parte, il retrieval just in time. Le ritrovi tutte in Claude Code:

- **Compaction**: vicino alla soglia di compattazione la conversazione viene riassunta e si riparte dal riassunto. In Claude Code è `/compact`, più la compattazione automatica che la CLI esegue da sé (sezione 8.5).
- **Note strutturate**: l'agente scrive appunti fuori dalla finestra e li rilegge quando servono. È il principio di Auto Memory e dei file di avanzamento che puoi fargli tenere.
- **Architetture a sub-agent**: agenti specializzati lavorano su compiti circoscritti, con una finestra pulita, e restituiscono una sintesi (sezione 8.6 e capitolo 12).
- **Retrieval just in time**: l'agente conserva solo riferimenti leggeri, come percorsi di file, query e link, e carica i dati al momento del bisogno. Per esempio usa `head` e `tail` per leggere una parte di un file grande.

**Più contesto non è automaticamente meglio.** L'articolo parla di «attention budget»: l'attenzione del modello è limitata e ogni token in più ne consuma un po'. Conviene quindi cercare il più piccolo insieme di token utili a ottenere il risultato. Anche la ricerca di [Chroma sul context rot](https://www.trychroma.com/research/context-rot) mostra che il modello peggiora quando il contesto cresce. Ne parla il [capitolo 8](08-contesto.md#8-gestione-del-contesto).

>
> **Vale la pena quando**: il risultato dipende da materiale che il modello non conosce, come codebase, brand guidelines, schemi DB, decisioni passate. Quasi sempre rende più di un prompt elaborato.
>
> **È imbottitura quando**: carichi tutto, perché il [context rot](08-contesto.md#81-cosè-il-contesto-e-perché-conta) peggiora le risposte. Scegli i file pertinenti al task, non l'intera cartella `vendor/` o tutto l'archivio email.
>

#### 6.4.5 Meta-prompting (il prompt per il prompt)

Se il task è nuovo o complesso e non sai da dove iniziare, **chiedi al modello di scrivere il prompt**:

```
Nel ruolo di Expert Prompt Engineer, devi aiutarmi a costruire
un prompt efficace per un'altra sessione.

Obiettivo della sessione futura: [descrivi il task in modo grezzo]

Procedi così:
1. Analizza la mia richiesta. Identifica le ambiguità e le
   informazioni mancanti.
2. Fammi 3-5 domande di chiarimento. Aspetta le mie risposte.
3. Dopo le mie risposte, scrivimi il prompt finale completo,
   strutturato con contesto/task/vincoli/formato output.

Inizia con le domande.
```

Il modello non scrive subito il prompt, perché gli mancano informazioni. Prima ti fa le domande, e spesso sono proprio quelle a cui non avevi pensato.

>
> **Vale la pena quando**: task nuovo o vago, dominio che non conosci, brief di marketing da tradurre in specifica tecnica. Va bene anche per i prompt da riusare, cioè da promuovere in `CLAUDE.md` o in una skill.
>
> **È imbottitura quando**: sai già formulare la richiesta. Per un refactor banale fai prima a scriverla in 30 secondi.
>

#### Tabella riassuntiva: quale tecnica per quale problema

| Tecnica | Problema che risolve | Indizio «è quella giusta» |
|---|---|---|
| **Anatomia 4+1** | Output vago, generico, non utilizzabile | Devi solo essere più specifico |
| **Delimitatori XML-like** | Prompt lungo dove il modello confonde le sezioni | Hai 3+ blocchi diversi nel prompt |
| **Chain of Thought** | Risposte che saltano i passaggi intermedi | Decisione complessa, in più fasi; con il thinking attivo prima effort o `ultrathink` |
| **Few-Shot** | Output che non rispetta uno stile preciso | Hai 2-5 esempi dello stile desiderato |
| **Panel of Experts** | Decisione importante con pro e contro non chiari | Vuoi sentire voci diverse, non una sintesi |
| **Context Engineering** | Il modello non conosce il tuo contesto | Hai materiale di riferimento da caricare |
| **Meta-prompting** | Non sai bene da dove iniziare | Task nuovo, vago, da formalizzare |

Nel 2026 rendono di più le istruzioni esplicite, il contesto curato e gli esempi, quando il formato li richiede. Un CoT scritto ovunque, un panel su domande chiuse o il meta-prompting su task banali aggiungono token e spesso peggiorano il risultato.

### 6.5 Specificità di Claude Code rispetto alla chat

Rispetto alla chat, in Claude Code cambiano tre cose:

- **Tool use**: il prompt può attivare azioni. «Cerca tutte le funzioni che usano `mysql_query`» in chat produce un suggerimento. In CLI Claude cerca davvero nei file e ti dà la lista reale.
- **Plan Mode** (vedi capitolo 5): separa la pianificazione dall'esecuzione. Per i task non banali è il modo più sicuro di formulare richieste rischiose.
- **`CLAUDE.md` e skill**: i prompt che funzionano non si riscrivono ogni volta. Diventano istruzioni permanenti in `CLAUDE.md` (vedi capitolo 7) o skill (vedi capitolo 10). Come scegliere lo spiega la sezione 6.9.

### 6.6 I modelli della generazione 5: cosa togliere dai prompt e cosa aggiungere

Da Opus 4.7 in poi i modelli seguono le istruzioni alla lettera: fanno quello che scrivi, non quello che volevi dire. Vale anche per le istruzioni vecchie. Una riga che avevi messo nel `CLAUDE.md` per correggere il difetto di un altro modello viene eseguita ancora oggi, e a volte peggiora il risultato. Con un modello nuovo, quindi, si comincia togliendo.

Anthropic pubblica una guida ai prompt per ogni modello recente. Le ultime sono quelle di [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) e [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2). Come usarle dipende da come lavori:

- **Se chiami l'API**, i testi pronti delle guide sono per te. Li aggiungi al system prompt della tua applicazione, ma solo se vedi il difetto che correggono.
- **Se usi Claude Code**, non serve copiarli. Lo precisa la guida di Opus 5.6: Claude Code costruisce da sé le richieste e i prompt. A te è utile la descrizione dei comportamenti, per scrivere meglio la singola richiesta, scegliere l'effort e ripulire il `CLAUDE.md`.

I prompt che funzionano già si tengono: le guide di Opus 5.6 e Sonnet 5.6 consigliano di cambiare solo ciò che vedi andare storto. I consigli per ogni modello sono nelle schede dell'[Allegato D](allegato-d-modelli.md#allegato-d--cronologia-dei-modelli). Qui trovi sei punti da controllare con tutti.

**Togli le verifiche generiche.** Opus 5 controlla il proprio lavoro senza che glielo chiedi. Formule come «double-check your answer» o «use a subagent to verify» aggiungono un secondo controllo: spendi più token e la qualità resta uguale. La [sua guida](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) dice di toglierle, non di riscriverle. Tieni invece i controlli che si possono eseguire, come «i test devono passare» o «`npm run build` deve terminare senza errori». Dicono al modello quando ha finito. A effort `low` servono ancora di più, perché lì i modelli Sonnet recenti verificano meno il proprio lavoro.

**Delimita il perimetro.** Opus 5 può aggiungere passaggi che non hai chiesto. Sonnet 5.5 aggiunge volentieri test e documentazione, Sonnet 5.6 può fare altre modifiche. Se il lavoro è circoscritto, scrivilo nella richiesta: «fai la modifica più piccola che risolve il problema, il resto proponilo». Conta anche di chi è il codice. Se dici a Fable 5.2 che il repository è suo, elimina più duplicati, ma tocca anche parti che non hai nominato.

Per chi usa l'API, la guida di Opus 5 propone questo testo. In Claude Code puoi adattarne una riga nel `CLAUDE.md`, se il modello allarga il lavoro in ogni sessione:

```
Deliver what was asked, at the scope intended. Make routine
judgment calls yourself, and check in only when different
readings of the request would lead to materially different
work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as
asked rather than quietly narrowing, widening, or transforming
it. Finish the whole task, and stop short of actions that are
clearly beyond what was asked.
```

**Chiedi la lunghezza che ti serve.** Opus 5 scrive risposte e documenti più lunghi dei modelli precedenti. Opus 5.6 è più conciso di Opus 5.5 e in rari casi lascia fuori dettagli utili. L'effort non risolve: regola quanto il modello pensa, non quanto scrive. Indica un limite di parole, oppure chiedi «riporta tutti i punti, anche quelli minori». Per i documenti la guida di Opus 5 suggerisce:

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**Nelle review chiedi tutto e filtra dopo.** Opus 5 trova molti bug reali. Se però il prompt dice «segnala solo i problemi gravi», lo prende alla lettera e ne riporta meno. Fatti dare tutti i problemi e filtrali in un secondo passaggio, come nel caso 3 della sezione 6.7 con il campo `severity`.

**Regola l'effort, non chiedere di pensare di più o di meno.** In Claude Code i modelli attuali partono da `medium` (sezione 1.5). Lo stesso nome non indica la stessa quantità di ragionamento su modelli diversi: quando cambi modello riparti dal default e prova anche `low`. Il comando è `/effort` (capitolo 4).

Sali a `high` o `xhigh` quando è facile dimenticare un caso limite, per esempio con un bug in codice che non hai scritto. Usa `max` solo per i problemi difficili: sul lavoro normale costa di più e spesso non rende di più. Le frasi come «rispondi senza ragionare» non sono affidabili: su Fable 5.2 non fermano il thinking da `medium` in su.

**Descrivi gli aggiornamenti che vuoi ricevere.** Opus 5 racconta ogni passo. Opus 5.6, Sonnet 5.6 e Fable 5.2 possono invece mettersi al lavoro senza dirti che cosa faranno. Se vuoi saperlo, chiedilo: «prima di iniziare dimmi in una frase che cosa farai». Se vuoi approvare il piano prima che tocchi i file, usa Plan Mode (capitolo 5).

Quando cambi modello, rileggi il `CLAUDE.md` e le skill e cerca tre cose:

- formule come «ricontrolla», «verifica due volte», «pensa con attenzione»;
- richieste di segnalare solo i problemi gravi;
- divieti assoluti nati per un caso particolare. Fable 5.2 prende ogni «mai» alla lettera: scrivi quando vale la regola e perché.

Queste indicazioni vengono dai test di Anthropic. Provale sul tuo lavoro prima di adottarle.

### 6.7 Esempi before/after

Tre casi realistici di sviluppo, in versione vaga e in versione strutturata.

**Caso 1: refactoring**

Prima:

```
Refactora questa funzione per renderla più leggibile
```

Dopo:

```
Contesto: codice TypeScript di un'app Node, funzione che gestisce
auth login. Stile del progetto: PSR-style ma per TS, max 60 righe
per funzione, no nested ternary, early returns preferiti.

Task: refactor della funzione `authenticateUser` qui sotto.

Vincoli:
- Mantieni esattamente la stessa firma pubblica e lo stesso
  comportamento (i test devono continuare a passare).
- Spezza la funzione in 2-3 funzioni helper private se serve.
- Sostituisci i nested if con early returns.
- Niente librerie esterne nuove.

Formato output: 1) blocco TypeScript col nuovo codice,
2) breve riassunto in bullet di cosa hai cambiato e perché.
```

**Caso 2: generazione test**

Prima:

```
Scrivi i test per questa funzione
```

Dopo:

```
Contesto: Vitest, modulo di validazione email TypeScript (vedi
funzione qui sotto).

Task: scrivi una test suite Vitest per `validateEmail`.

Vincoli:
- Coverage: tutti i return path della funzione
- Test edge case: email vuota, troppo lunga (>254), formato
  invalido (no @, @ multipli, no TLD), TLD numerico
- Niente snapshot test
- Usa `describe` per raggruppare per scenario, `it` per i casi

Formato output: solo blocco di codice TS, nessuna spiegazione.
```

**Caso 3: output strutturato per pipeline**

Prima:

```
Analizza questa funzione e dimmi se ha problemi di sicurezza
```

Dopo:

```
Contesto: code review pre-commit, output verrà parsato da uno
script Python per inserire findings in un report.

Task: analizza la funzione PHP qui sotto per problemi di sicurezza
(SQL injection, XSS, missing nonce, capability check, segreti
hardcoded).

Vincoli:
- Segnala tutti i problemi che trovi, anche a severity bassa:
  il filtro lo applica lo script a valle
- Per ogni finding: severity (critical/high/medium/low), riga,
  spiegazione, fix consigliato

Formato output: SOLO JSON, nessun testo prima o dopo, schema:

{
  "findings": [
    {
      "severity": "critical" | "high" | "medium" | "low",
      "line": <number>,
      "type": "<sql_injection | xss | missing_nonce | ...>",
      "description": "<string>",
      "suggested_fix": "<string>"
    }
  ],
  "summary": {
    "critical": <number>,
    "high": <number>,
    "medium": <number>,
    "low": <number>
  }
}
```

Il primo vincolo chiede tutti i problemi, anche quelli minori. Con «segnala solo i problemi gravi» il modello ne riporterebbe meno. Il campo `severity` permette allo script di filtrare dopo (vedi sezione 6.6).

### 6.8 Anti-pattern comuni

Questi sono gli errori più frequenti:

- **Hope Coding**: «scrivimi una descrizione prodotto», «correggi questo bug», «refactora questa funzione». Mancano contesto, vincoli e formato, quindi il risultato è casuale.
- **Più task in un prompt**: «refactora la funzione, scrivi i test, aggiorna la documentazione e committa». Il modello può trascurarne qualcuno e la qualità di ognuno cala. Meglio un task per volta.
- **Affidarsi al ruolo come scorciatoia**: «agisci come un senior engineer» completa un buon prompt, non lo sostituisce.
- **Contesto troppo lungo o caotico**: 50 file caricati «per sicurezza», 200 righe di log irrilevanti, un progetto intero quando bastava una sintesi. Il modello peggiora (capitolo 8).
- **Ambiguità nei vincoli**: «non troppo lungo», «in tono adeguato». Scrivi vincoli misurabili: «max 100 righe», «tono confidenziale come negli esempi sotto».
- **Istruzioni di verifica ereditate**: «ricontrolla sempre la risposta», «verifica due volte prima di chiudere». Con i modelli che si controllano da soli aumentano solo il consumo (sezione 6.6). I controlli eseguibili, come i test da far passare, restano validi.
- **Non documentare i prompt che funzionano**: riscriverli è tempo perso (vedi 6.9).

### 6.9 Promuovere un prompt: quando va in CLAUDE.md o in una skill

Un prompt che funziona può avere tre destinazioni:

- **Nessuna**: lo riscrivi quando serve. Va bene per i task occasionali.
- **`CLAUDE.md`** (vedi capitolo 7): viene caricato a ogni sessione. È il posto delle regole che valgono sempre nel progetto, come convenzioni di codice, comandi di build e divieti.
- **Skill** in `.claude/skills/` (vedi [capitolo 10](10-skill.md#10-skill-il-meccanismo-di-estensione)): è il posto dei workflow ricorrenti, che richiami con un solo comando e non servono in ogni prompt.

Le regole pratiche sono due. **Una correzione si salva alla seconda volta**: costa una riga in `CLAUDE.md` ed evita un errore. **Un prompt di lavoro diventa una skill alla terza**, perché una skill va scritta e mantenuta.

I custom slash command di `.claude/commands/` funzionano ancora, ma sono confluiti nelle skill. Per le differenze e la migrazione vedi la [sezione 15.6](15-workflow-avanzati.md#156-custom-slash-command).

### 6.10 Prompt library: archiviare e versionare

I prompt che funzionano meritano un archivio. Bastano poche abitudini:

- **Una cartella** `prompts/` con un file per ogni prompt: `code-review-php.md`, `refactor-typescript.md` ecc. Vanno bene anche un unico file Markdown o Notion.
- **Una scheda** per ogni prompt: caso d'uso, testo, problemi noti.
- **Le versioni**: quando modifichi un prompt, conserva la versione precedente con un suffisso (`-v1.md`, `-v2.md`) e annota cosa è cambiato e perché.
- **I fallimenti**: quando un prompt sbaglia, segna il caso: ti servirà per migliorarlo.

I prompt che usi più spesso in Claude Code puoi trasformarli in skill ([sezione 6.9](#69-promuovere-un-prompt-quando-va-in-claudemd-o-in-una-skill)).

---

> ← [5. Plan Mode: pensare prima di scrivere](05-plan-mode.md) | [Indice](README.md) | [7. Memoria persistente: CLAUDE.md e Auto Memory](07-memoria.md) →
