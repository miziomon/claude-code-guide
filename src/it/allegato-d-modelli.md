# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Allegato C — Note di rilascio](allegato-c-note-di-rilascio.md) | [Indice](README.md) | [Note sull'autore](note-sull-autore.md) →

---

## Allegato D — Cronologia dei modelli

Da novembre 2025 a dicembre 2026 Anthropic ha pubblicato un modello nuovo quasi ogni mese. Qui trovi che cosa è cambiato a ogni uscita e che effetto ha avuto su Claude Code. I modelli superati hanno poche righe, quelli in uso oggi una scheda completa.

I dati sono aggiornati al 22 dicembre 2026 e vengono dalle fonti ufficiali elencate nell'[Allegato B](allegato-b-fonti.md#allegato-b--fonti). I prezzi sono in dollari per milione di token, input e output. La tabella con tutti i prezzi e gli alias è nella [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude).

<figure class="timeline">
<img src="../assets/timeline-modelli.svg" alt="Timeline dei modelli Claude da novembre 2025 a dicembre 2026, divisa in quattro righe: Fable, Opus, Sonnet e Haiku">
<figcaption>Le uscite da Opus 4.5 a Sonnet 5.6. I cerchi pieni sono i modelli che oggi rispondono agli alias <code>fable</code>, <code>opus</code>, <code>sonnet</code> e <code>haiku</code>.</figcaption>
</figure>

### La generazione 4 (novembre 2025 - maggio 2026)

**Opus 4.5** (24 novembre 2025, 5/25). Il prezzo di Opus scende a un terzo e nasce il parametro effort. È deprecato: verrà ritirato il 22 gennaio 2027.

**Opus 4.6** (5 febbraio 2026, 5/25). È il primo Opus con la finestra da un milione di token. In Claude Code debutta con gli Agent Teams (v2.1.32).

**Sonnet 4.6** (17 febbraio 2026, 3/15). Porta la finestra da un milione nella fascia media (v2.1.45). In Claude Code questo modello e Opus 4.6 la usano solo con il suffisso `[1m]`.

**Opus 4.7** (16 aprile 2026, 5/25). Segue le istruzioni alla lettera, e i prompt vanno scritti di conseguenza (capitolo 6). Introduce l'effort `xhigh` (v2.1.111) e un tokenizer nuovo. Lo stesso testo produce circa il 30% di token in più.

**Opus 4.8** (28 maggio 2026, 5/25). Quando non è sicuro lo dice, invece di inventare. Arriva con i workflow dinamici (v2.1.154). Oggi riceve le richieste di cybersecurity bloccate su Fable e Opus.

### La generazione 5 (giugno - luglio 2026)

**Fable 5 e Mythos 5** (9 giugno 2026, 10/50). Inaugurano una classe sopra Opus, pensata per il lavoro autonomo molto lungo (v2.1.170). Sono lo stesso modello. Fable ha in più dei filtri di sicurezza ed è aperto a tutti, Mythos è riservato alle organizzazioni approvate.

**Sonnet 5** (30 giugno 2026, 2/10). Costa meno di Sonnet 4.6 e controlla da solo il proprio lavoro (v2.1.197). Resta il classifier predefinito dell'auto mode.

**Opus 5** (24 luglio 2026, 5/25). Verifica senza che glielo chiedi e delega volentieri ai subagent (v2.1.219). Per questo le istruzioni «ricontrolla tutto» nei vecchi `CLAUDE.md` fanno solo spendere token.

### L'autunno 2026: costi più bassi

**Fable 5.1 e Mythos 5.1** (1° settembre 2026, 10/50). Il listino non cambia, ma rileggere la cache costa il 75% in meno. Secondo Anthropic una sessione tipica costa circa un quarto in meno (v2.1.257).

**Opus 5.5** (22 settembre 2026, 4/20). È il primo Opus della generazione 5 a scendere di prezzo e diventa il default di tutti i piani a pagamento (v2.1.280). Il thinking è sempre attivo e l'effort parte da `medium`. Resta il default del piano Enterprise.

**Sonnet 5.5** (28 settembre 2026, 2/10). Ha lo stesso listino di Sonnet 5, ma usa meno token e risponde più in fretta (v2.1.284). Rileggere la cache costa la metà.

**Haiku 5.5** (7 ottobre 2026, 0,10/0,50). È ancora il modello dietro l'alias `haiku` sull'API Anthropic (v2.1.293). Porta nella fascia economica la finestra da un milione di token e il thinking adattivo. Attenzione al prezzo: sopra i 100.000 token di prompt sale a 0,50/2,50. Usalo per i lavori ripetitivi e per i subagent di esplorazione.

### Fable 5.2 e Mythos 5.2 (9 novembre 2026)

Fable 5.2 costa **8/40**, il 20% in meno di Fable 5.1, e scrive fino al 30% più veloce. Rileggere la cache costa 0,20 dollari. Per la prima volta la classe Fable ha una fast mode, che costa il doppio e in abbonamento consuma solo crediti di utilizzo. Mythos 5.2 è lo stesso modello, riservato alle organizzazioni verificate.

Nei dati dell'annuncio il salto più netto è sul lavoro tecnico lungo. Su FrontierCode 2.0 passa dal 32,4% al 49,1%.

In Claude Code è il modello dell'alias `fable` dalla v2.1.321. Parte da effort `medium`, mentre sull'API il default è `high`. Nessun piano lo usa come modello di partenza, quindi devi sceglierlo tu con `/model fable`.

La guida ufficiale ai prompt dà tre consigli utili anche nella CLI:

- **Pota il `CLAUDE.md`.** Fable 5.2 segue alla lettera ogni vecchia cautela. Al posto di «mai» scrivi quando vale la regola e perché.
- **Di' che cosa resta da fare.** A effort basso può fermarsi prima della fine, e «continua» è troppo vago.
- **Tieni d'occhio le deleghe.** Usa volentieri i subagent, che possono pesare molto sul conto.

Usalo per migrazioni enormi e problemi aperti, dopo aver provato Opus 5.6.

### Opus 5.6 (21 dicembre 2026)

Opus 5.6 costa **4/20**, come Opus 5.5, e lo sostituisce come punto di partenza. Dalla v2.1.354 è il default dei piani Pro, Max, Ultra e Team e dell'API. Sul piano Enterprise il default resta Opus 5.5, e i modelli 5.6 si possono scegliere solo dopo che un amministratore li ha abilitati.

Il guadagno si vede soprattutto a effort `medium`, che è il default. Su FrontierCode 2.0, a quel livello, passa dal 31% di Opus 5.5 al 56%, con un costo per esecuzione più basso. Nella tabella dell'annuncio è anche davanti a Fable 5.2 in quasi tutte le prove, a metà prezzo. Sono numeri di Anthropic: prima di cambiare abitudini fai una prova sul tuo codice.

Quando passi da Opus 5.5 controlla quattro cose:

- **Effort.** Il livello che avevi salvato non viene ereditato. Riparti da `medium` e prova anche `low`.
- **Prompt.** Quelli scritti per Opus 5.5 vanno bene così. Correggi solo ciò che vedi andare storto.
- **Fast mode.** Per ora funziona solo su Google Cloud. Altrove, per andare veloce, resta su Opus 5.5.
- **Conservazione dei dati.** Anthropic conserva i dati per 30 giorni, salvo accordi specifici. Opus 5.5 non aveva questo vincolo: se lavori per clienti con regole severe, verificalo prima.

Per tornare indietro basta `/model claude-opus-5-5`.

### Sonnet 5.6 (21 dicembre 2026)

Sonnet 5.6 costa **2/10**, come Sonnet 5.5. È il modello dell'alias `sonnet` dalla v2.1.354 e quello che esegue i piani di `opusplan`. Su FrontierCode 2.0, all'effort più alto, sale dal 42,2% al 52,1%. Su Terminal-Bench 4.1 invece scende di poco, dal 68,8% al 67,9%.

Il listino è uguale, il conto no. Con le impostazioni di Claude Code costa circa il 10% in più di Sonnet 5.5, perché carica più tool nel contesto. Se il costo conta, prova l'effort `low`: secondo Anthropic costa meno che a `medium` e dà spesso risultati migliori di Sonnet 5.5.

Anche qui tre consigli dalla guida ai prompt:

- **Delimita il lavoro.** Può fare modifiche che non hai chiesto. Scrivi «fai la modifica più piccola che risolve il problema».
- **Chiedi un rapporto completo.** Alla fine può tacere qualche dettaglio. Fatti elencare modifiche, errori e cose non verificate.
- **Proteggi i percorsi dei file.** Quando compatta la conversazione può perderli. Dai a `/compact` l'istruzione di conservarli.

Usalo per eseguire un piano già scritto e per i subagent di media difficoltà.

### Quando un filtro blocca la richiesta

I modelli recenti hanno filtri di sicurezza in quattro ambiti. Se un filtro scatta, Claude Code ripete la richiesta su un altro modello. Può succedere anche con codice innocuo, per esempio in un test di sicurezza sul tuo sito.

| Modello | Cybersecurity | Biologia | Crittoanalisi | Ricerca LLM |
|----------|----------|----------|----------|----------|
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |

Haiku 5.5 non ha un sostituto: la richiesta finisce con un rifiuto. Il cambio per la crittoanalisi richiede la v2.1.345. Per disattivare il cambio automatico apri `/config` e alla voce «Switch models when a message is flagged» scegli «Ask each time».

---

<section class="interior-blank"></section>

---

> ← [Allegato C — Note di rilascio](allegato-c-note-di-rilascio.md) | [Indice](README.md) | [Note sull'autore](note-sull-autore.md) →
