# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [16. Gli harness: Claude Code e gli altri agenti di coding](16-harness.md) | [Indice](README.md) | [Postfazione](postfazione.md) →

---

## 17. Conclusioni: perché la CLI e non solo la chat

Resta una domanda legittima: *perché usare Claude Code CLI quando posso incollare il codice in una chat del browser?*

La chat va benissimo, e in alcuni casi è la scelta migliore. Le differenze che contano sono tre.

### 17.1 Contesto persistente: smettere di presentarsi ogni volta

In una chat nuova, senza altra preparazione, Claude non sa nulla del tuo progetto: convenzioni di naming, stack, regole invalicabili, comandi di build. Devi rispiegare tutto, oppure sperare che lo indovini dal codice che incolli.

Con la CLI scrivi queste cose una volta nel **`CLAUDE.md`**, e Claude Code lo legge a ogni sessione. Quando il progetto cambia, `/init` ti propone come aggiornarlo. Con `--continue` e `--resume` riprendi una conversazione interrotta giorni prima. Auto Memory conserva ciò che Claude impara sul progetto ([sezione 7.7](07-memoria.md#77-auto-memory-cosè-e-cosa-cambia)). Le sessioni nel cloud proseguono anche a portatile chiuso ([sezione 15.13](15-workflow-avanzati.md#1513-oltre-il-terminale-sessioni-parallele-programmate-e-remote)).

È la stessa logica di `.editorconfig`, `.eslintrc` e `.gitignore`: le regole stanno in un file del progetto, non nella tua testa.

### 17.2 Autonomia agentica: esegue, non solo suggerisce

Nella chat Claude produce testo e tu fai da ponte. Copi il codice nell'editor, salvi, esegui il test, leggi l'errore, lo incolli in chat, aspetti la correzione e ricominci.

Nella CLI Claude lavora **dentro il terminale**: legge i file, esegue i comandi, vede gli errori, fa commit, apre PR, interroga database via MCP. Il ciclo «scrivi, testa, correggi» sta tutto in una conversazione:

```
Tu:      "Il test auth/login.test.js fallisce. Capisci perché e correggi."

Claude:  [legge il test]
         [legge il codice sotto test]
         [esegue npm test -- auth/login.test.js]
         [analizza l'output]
         [identifica il bug]
         [modifica il codice]
         [riesegue il test]
         [tutto verde]
         "Corretto. Il problema era nella gestione del token expiry.
          Ho modificato validateToken() alle righe 34-38."
```

Questa autonomia ha dei rischi: per questo il libro dedica capitoli interi alla sicurezza e a Plan Mode. Se la gestisci bene, però, affronti anche lavori che in chat non inizieresti nemmeno, perché coordinarli a mano costa troppo.

### 17.3 Integrazione nel workflow reale

Lo sviluppo professionale comprende anche git, test, linting, CI/CD, code review, dipendenze e ambienti. La chat resta fuori da tutto questo, la CLI ci lavora dentro.

**Git nativo.** Claude Code fa commit, apre branch, risolve merge conflict, scrive commit message Conventional Commits e gestisce stash. Non devi spiegargli il diff: lo legge da `git diff`.

**Test e lint in loop.** Esegue la test suite, legge gli errori del linter e riprova finché non passa. Tu non copi niente da una finestra all'altra.

**CI/CD headless.** Con il flag `-p` Claude diventa un comando da pipeline, componibile con gli altri via pipe:

```bash
gh pr diff 142 | claude -p "Fai una security review di questo diff: \
  elenca i problemi in ordine di severità" > review-pr-142.md
```

Metti uno step del genere in un workflow GitHub Actions e hai una code review automatica a ogni push. La variante con `--output-format json`, che gli step successivi possono leggere, è nella [sezione 15.7](15-workflow-avanzati.md#157-modalità-headless-per-cicd).

Se il repository è su GitHub c'è anche l'azione ufficiale `anthropics/claude-code-action@v1`, che configuri con `/install-github-app`. Porta Claude dentro issue e pull request: basta menzionare `@claude` in un commento.

### 17.4 Quando la chat resta la scelta giusta

In questi casi conviene aprire claude.ai:

- **Brainstorming concettuale** senza codice specifico: «Quali pattern posso usare per implementare un feature flag system?»
- **Apprendimento di un framework nuovo**: ti serve una spiegazione, non l'esecuzione
- **Domande architetturali astratte**: «Vale la pena introdurre CQRS in questo contesto?»
- **Revisione di singoli snippet** da codice che non hai in locale: incolli la funzione e ne discuti
- **Argomenti diversi dal codice**: scrittura, analisi di documenti, pianificazione

A dicembre 2026 il confine non passa più fra terminale e browser. Claude Code gira anche nel browser (Claude Code on the web, con sessioni nel cloud), nell'app mobile e nell'app Desktop. Con Remote Control segui e guidi dal telefono una sessione locale ([sezione 15.13](15-workflow-avanzati.md#1513-oltre-il-terminale-sessioni-parallele-programmate-e-remote)). La vera distinzione è fra un assistente che conversa e un agente che lavora sul tuo codice con i tuoi strumenti.

La regola pratica: se la risposta che cerchi è codice da integrare nel progetto, usa la CLI. Se è un'idea, un principio o una spiegazione, basta la chat.

### 17.5 Da dove cominciare

Se stai iniziando, installa Claude Code e provalo su un progetto piccolo e non critico. Scrivi un `CLAUDE.md` decente e usa Plan Mode per i task non banali. I primi due giorni sono i più faticosi, poi diventa più facile. Dopo una settimana decidi se fa per te.

---

> ← [16. Gli harness: Claude Code e gli altri agenti di coding](16-harness.md) | [Indice](README.md) | [Postfazione](postfazione.md) →
