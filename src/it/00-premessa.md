# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Prefazione](00-prefazione.md) | [Indice](README.md) | [1. Cos'è Claude Code](01-cosè-claude-code.md) →

---

## Premessa

*Una guida pensata per chi vuole iniziare a usare Claude Code in modo professionale.*

Questa guida è un'introduzione pratica a **Claude Code**, la CLI agentica di Anthropic. Porta Claude nel terminale come collaboratore operativo: legge il codice, esegue comandi, modifica file e gestisce workflow completi.

È scritta per sviluppatori che vogliono lavorarci sul serio, senza affidarsi al passaparola o a tutorial sparsi. Il percorso va dall'installazione ai workflow avanzati. Gli esempi vengono da progetti WordPress/PHP e Node/TypeScript.

### Perché questa guida

Negli ultimi mesi ho visto passare parecchi contenuti su Claude Code. A un certo punto ho riconosciuto due categorie ricorrenti.

La prima sono i **video tutorial** che ti spiegano cos'è lo strumento e si fermano lì. Sono utili nei primi dieci minuti, poi ti accorgi di aver guardato un trailer. Hai visto cosa può fare in astratto, ma non sai ancora come usarlo su un tuo progetto.

La seconda sono le **guide a scambio email**. Il post sui social dice *«ho preparato la guida definitiva, lasciami un commento e te la mando»*. Seguono messaggio privato, landing page, form e newsletter, con spam annesso. A volte il PDF in fondo è anche fatto bene, ma in attenzione e privacy lo paghi troppo.

Così ho pensato una cosa abbastanza ovvia:

> *Sto usando ogni giorno uno strumento che serve esattamente a produrre lavori complessi in tempi brevi.*
> *Perché non lo uso per scrivere la guida fatta bene che mi sarebbe piaciuto leggere e che non ho trovato?*

Quello che hai sotto gli occhi è il risultato, verificato sulla documentazione ufficiale di Anthropic e sul changelog di Claude Code. Non ci sono flag inventati né skill pescate da thread Reddit non controllati. Non devi scrivere messaggi, lasciare un'email o iscriverti a una newsletter. È un PDF con licenza **Creative Commons BY-SA 4.0**: lo scarichi, lo leggi, lo stampi, lo passi ai colleghi se lo trovi utile.

Le segnalazioni dei lettori fanno parte del lavoro. Trovi i contatti nella sezione [Feedback ed errata corrige](#feedback-ed-errata-corrige). Il QR code in copertina porta alla pagina ufficiale della guida.

### A chi si rivolge

- Sviluppatori web (PHP, JavaScript, Python) con familiarità con il terminale e Git
- Professionisti che vogliono portare l'AI nel lavoro quotidiano in modo consapevole
- Team tecnici che stanno valutando strumenti AI agentici per lo sviluppo
- Partecipanti ai workshop Mavida su *vibe coding* (sviluppo guidato da prompt strutturati invece che a mano) e AI-assisted development

### Cosa troverai

- **Capitoli 1-6, le basi**: cosa fa Claude Code, installazione, primo progetto, comandi essenziali, Plan Mode e prompt engineering. Il capitolo 1 racconta anche come si è passati dal prompt al contesto, all'harness e al loop.
- **Capitoli 7-14, i meccanismi**: memoria persistente con `CLAUDE.md`, gestione del contesto, sicurezza, skill, MCP, subagent, hook e plugin.
- **Capitolo 15**: workflow pratici, superfici diverse dal terminale e attività pianificate.
- **Capitolo 16**: Claude Code a confronto con gli altri harness di coding.
- **Capitolo 17**: quando conviene la CLI e quando è meglio restare nella chat.

### Cosa non troverai

Questa non è una reference completa: per quella c'è la documentazione ufficiale, linkata nell'Allegato B. L'obiettivo è farti lavorare in modo produttivo in una o due giornate, sapendo dove approfondire quando serve. Non troverai nemmeno promesse sulle capacità dell'AI. I rischi reali sono spiegati uno per uno: sicurezza, prompt injection, costi nascosti dei token.

### Come leggerla

Se sei alle prime armi, leggi in sequenza almeno fino al capitolo 7. Se hai già installato Claude Code e cerchi best practice specifiche, parti dall'indice. In fondo trovi quattro allegati:

- **Allegato A**: glossario dei termini ricorrenti;
- **Allegato B**: fonti per verifiche e approfondimenti;
- **Allegato C**: note di rilascio della CLI, con le novità che toccano i temi della guida;
- **Allegato D**: cronologia dei modelli Claude, con le schede di ciascuno.

### Come è stata scritta questa guida

Questa guida su Claude Code è stata scritta con Claude Code. È nata in italiano. Le edizioni inglese, francese e spagnola sono traduzioni dell'originale, allineate sezione per sezione.

Il sorgente è in Markdown, diviso in file più piccoli raccolti in `src/capitoli/`, uno per sezione. A fine lavoro i file vengono ricomposti in `claude-code-guide-it.md`. Una pipeline in Python, basata su **Pandoc** e **WeasyPrint**, genera tutto con il comando `python scripts/build_pdf.py`. Ne escono sedici PDF, quattro per lingua: il formato A4 per la stampa da ufficio, il 17×24 cm per il libro e la copertina, chiara e scura.

Ogni capitolo è stato discusso, scritto e affinato in sessioni di Claude Code. Il modello rileggeva il documento intero per tenere coerenti i capitoli, controllava i riferimenti incrociati e aggiornava il `CHANGELOG.md` a ogni release. Per le scelte editoriali da discutere, come un titolo o la posizione di una sezione, usavo Plan Mode prima di toccare il file. Le versioni seguono una semantica simile a SemVer: minor per nuovi capitoli o sezioni, patch per le correzioni.

La parte umana resta tutta: l'idea iniziale, i tagli, la voce, la revisione finale, le decisioni di tono. Claude Code ha tolto la fatica meccanica di tenere allineati contenuto, struttura, rimandi e build. A me è rimasto più tempo per scrivere bene.

### Feedback ed errata corrige

Claude Code cambia in fretta, e qualche errore può essere sfuggito alle verifiche. **Se trovi un refuso, un esempio che non funziona, una procedura obsoleta o un argomento da approfondire, segnalalo.** Le segnalazioni entrano nelle versioni successive, con un riconoscimento a chi le ha mandate nelle note di rilascio.

Scrivi a **[maurizio@mavida.com](mailto:maurizio@mavida.com)** indicando, se puoi, capitolo e sezione. Aggiornamenti, errata corrige e nuove versioni sono su **[maurizio.mavida.com/guida-claude-code](https://maurizio.mavida.com/guida-claude-code/)**, che raggiungi anche con il QR code in copertina. Ogni segnalazione è benvenuta, anche la più piccola.

---

> ← [Prefazione](00-prefazione.md) | [Indice](README.md) | [1. Cos'è Claude Code](01-cosè-claude-code.md) →
