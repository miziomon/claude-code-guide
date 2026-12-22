# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. Cos'è Claude Code](01-cosè-claude-code.md) | [Indice](README.md) | [3. Il primo progetto end-to-end](03-primo-progetto.md) →

---

## 2. Installazione e setup

### 2.1 Piani compatibili

Claude Code **non è incluso nel piano gratuito**. Serve un abbonamento Pro, Max, Ultra, Team o Enterprise, oppure un account della Claude Console con fatturazione a consumo.

Un'organizzazione può anche usare Claude Code attraverso un provider cloud: Amazon Bedrock, Agent Platform di Google Cloud, Microsoft Foundry o Claude Platform on AWS. Al posto del login dal browser si impostano le variabili d'ambiente del provider, e si paga con il contratto cloud.

I prezzi sono in dollari, tasse escluse, rilevati su claude.com/pricing al 22 dicembre 2026. Fra parentesi c'è il prezzo mensile con fatturazione annuale.

<!-- verificato il 22 dicembre 2026 su claude.com/pricing (prezzi dei piani e dell'API) -->

| Piano | Costo (indicativo) | Indicato per |
|-------|-------------------|--------------|
| **Claude Pro** | $20/mese ($17) | Uso individuale moderato, sviluppatori freelance |
| **Claude Max** | $100/mese | Uso intensivo (5x Pro ogni 5 ore e ogni settimana), Fable incluso fino a metà del limite settimanale |
| **Claude Ultra** | $200/mese | Workflow near-autonomous, sessioni multi-agente (10x Pro a settimana, senza il limite delle 5 ore per gli account verificati) |
| **Team** | Posto Standard $25 ($20), Premium $125 ($100) | Team da 2 a 150 persone, amministrazione centralizzata |
| **Enterprise** | $20/posto (annuale, minimo 20 posti) più l'uso a tariffe API | Organizzazioni con esigenze di compliance |
| **API (Claude Console)** | Pay-per-token | CI/CD, automazioni, uso sporadico |

> **Crediti API inclusi**: ogni mese Max include 100 dollari di crediti API, Ultra 200 e Team fino a 500 condivisi fra i posti. Si attivano dalle impostazioni di fatturazione di claude.ai, collegando un'organizzazione della Console. Valgono per l'API e l'Agent SDK, con una chiave di quella organizzazione, non per le sessioni interattive di Claude Code. I crediti non usati scadono alla fine di ogni ciclo di fatturazione.

> **Nota**: con la fatturazione a consumo il prezzo dipende dal modello. Trovi il listino nella [sezione 1.5](01-cosè-claude-code.md#15-la-linea-temporale-dei-modelli-claude) e le schede nell'[Allegato D](allegato-d-modelli.md#allegato-d--cronologia-dei-modelli).

### 2.2 Requisiti di sistema

- **macOS**: 13.0 (Ventura) o superiore
- **Linux**: Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows**: Windows 10 (1809+), Windows 11 o Windows Server 2019+, in modo nativo oppure tramite WSL2 (consigliato); Git for Windows è facoltativo
- **Hardware**: almeno 4 GB di RAM, processore x64 o ARM64
- **Shell**: Bash, Zsh, PowerShell o CMD
- **Connessione internet**: sempre necessaria (il modello gira sui server Anthropic)

Il metodo raccomandato è il **native installer**, per tre motivi:

1. Non dipende da Node.js
2. Si aggiorna da solo in background
3. Evita i problemi di permessi tipici di `npm install -g`

Se preferisci un gestore di pacchetti, hai queste alternative:

- **Homebrew**: `brew install --cask claude-code` segue il canale `stable`, circa una settimana indietro. Per avere subito le novità installa `claude-code@latest`
- **WinGet**: `winget install Anthropic.ClaudeCode`
- **apt, dnf e apk**: repository firmati per Debian, Fedora, RHEL e Alpine
- **npm**: vedi la sezione 2.6

Homebrew, WinGet e i gestori di pacchetti Linux non si aggiornano da soli. Per Homebrew e WinGet puoi attivare l'aggiornamento automatico con la variabile `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1`.

### 2.3 Installazione su macOS e Linux

Apri il terminale ed esegui:

```bash
# Scarica ed esegue lo script di installazione ufficiale
curl -fsSL https://claude.ai/install.sh | bash
```

**Cosa fa questo comando, passo passo:**

1. `curl` scarica lo script dall'URL di Anthropic
2. `-fsSL` sono quattro flag combinati:
   - `-f` fa fallire curl in caso di errore HTTP (evita di eseguire pagine di errore)
   - `-s` attiva la modalità silenziosa (niente progress bar)
   - `-S` mostra comunque gli errori se qualcosa va storto
   - `-L` segue i redirect HTTP
3. La pipe `|` passa lo script a `bash`, che lo esegue
4. Lo script scarica il binario per la tua piattaforma, lo mette in `~/.local/bin` e configura l'auto-update

> **Nota di sicurezza**: prima di eseguire uno script scaricato da internet conviene sapere che cosa contiene. In un contesto enterprise scaricalo, leggilo e poi eseguilo separatamente.

L'installer segue il canale `latest`, che riceve ogni release appena pubblicata. Se preferisci più prudenza scegli `stable`: distribuisce una versione di circa una settimana prima e salta le release con regressioni importanti.

```bash
# Installa dal canale stable invece che da latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

Il canale scelto vale anche per gli aggiornamenti automatici. Lo cambi da `/config` oppure con l'impostazione `autoUpdatesChannel` (`"latest"` o `"stable"`) in `settings.json`. Un modello appena uscito può richiedere una versione che `stable` non distribuisce ancora: per usarlo subito serve `latest`.

### 2.4 Installazione su Windows

Apri **PowerShell** ed esegui (non servono i privilegi di amministratore):

```powershell
# Scarica ed esegue lo script PowerShell ufficiale
irm https://claude.ai/install.ps1 | iex
```

**Come funziona:**

- `irm` è l'alias di `Invoke-RestMethod`: scarica il contenuto dell'URL
- `iex` è l'alias di `Invoke-Expression`: esegue il contenuto scaricato come script PowerShell

Per il prompt dei comandi classico (CMD) c'è un installer dedicato:

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Se vedi un errore**, controlla in quale shell sei: il prompt di PowerShell mostra `PS C:\>`, quello di CMD solo `C:\>`. Con `'irm' is not recognized` sei in CMD e hai usato il comando per PowerShell. Con `The token '&&' is not a valid statement separator` è il contrario.

**Git for Windows è facoltativo dalla v2.1.120.** Se è installato, Claude Code usa Git Bash per il tool Bash e ha a disposizione anche il tool PowerShell. Se manca, esegue i comandi solo con PowerShell. Ti consiglio di installarlo comunque: molti esempi della guida e molti script dei progetti presuppongono una shell bash.

Se Claude Code non trova Git Bash, indicane il percorso in `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Installazione via WSL2 (consigliata per Windows)

WSL2 è un ambiente Linux dentro Windows. Lo consiglio al posto dell'installazione nativa della sezione 2.4 per tre motivi:

- Hai una shell bash vera e gli stessi strumenti (git, make, compilatori) che girano in CI. Anche le guide scritte per Linux valgono così come sono.
- Se sviluppi PHP, Node o Python per server Linux, eviti le differenze di piattaforma: path separator, line ending, permessi, script bash che in PowerShell non esistono.
- La sandbox integrata del tool Bash, che isola i comandi eseguiti da Claude ([sezione 9.8](09-sicurezza.md#98-sandbox-e-managed-settings)), funziona su WSL2 ma non su Windows nativo né su WSL1.

Apri PowerShell e installa WSL2:

```powershell
# Installa WSL2 (richiede riavvio)
wsl --install
```

Dopo il riavvio, apri Ubuntu (installato di default) e usa il comando Linux:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Da qui in poi lancia `claude` sempre dal terminale WSL, non da PowerShell o CMD. Al primo login può capitare che il browser non si apra, o che mostri un errore di connessione verso `localhost`. In quel caso:

1. Premi `c` per copiare l'URL di login
2. Aprilo nel browser e accedi
3. Incolla il codice che compare al prompt `Paste code here if prompted`

Due accortezze per lavorare bene in WSL2:

- **Repository**: clonali dentro il filesystem Linux (`~/progetti/`), non sotto `/mnt/c/`. L'accesso ai dischi di Windows è molto più lento, e Claude Code legge e scrive parecchi file.
- **Editor**: con l'estensione Remote-WSL di VS Code apri i progetti direttamente nell'ambiente Linux. Il terminale integrato è già la shell giusta per lanciare `claude`.

WSL2 è però un secondo ambiente da mantenere, con aggiornamenti, dotfile e credenziali Git duplicate. Se lavori solo con strumenti Windows, l'installazione della sezione 2.4 è più semplice.

### 2.6 Installazione alternativa via npm

Usa npm solo se hai un motivo specifico, per esempio un ambiente dove è lo standard:

```bash
# Il pacchetto richiede Node.js 18 o superiore
npm install -g @anthropic-ai/claude-code
```

Il pacchetto npm installa lo stesso binario nativo dell'installer, e il comando `claude` non usa Node.js durante l'esecuzione. Con una versione di Node più vecchia npm stampa un avviso `EBADENGINE`, ma l'installazione si completa.

Per aggiornare usa `npm install -g @anthropic-ai/claude-code@latest`. Evita `npm update -g`, che potrebbe non portarti all'ultima release. Per fissare una versione precisa non serve npm: anche il native installer la accetta come argomento (`bash -s 2.1.89`, per esempio).

> **Non usare `sudo`**. Se ottieni errori di permessi, usa `nvm` (Node Version Manager): installa Node nella tua home directory e il problema non si presenta.

### 2.7 Verifica dell'installazione

Dopo l'installazione apri una nuova finestra del terminale e verifica che tutto funzioni:

```bash
# Controlla la versione installata
claude --version

# Diagnostica dell'installazione e delle impostazioni, in sola lettura
claude doctor
```

Se il comando `claude` non viene trovato, la cartella di installazione non è ancora nel `PATH`. La [guida alla risoluzione dei problemi](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) spiega come aggiungerla.

Quando qualcosa non va, parti da `claude doctor`. Senza aprire una sessione stampa lo stato dell'installazione, gli errori nei file di impostazioni, gli avvisi con la correzione suggerita e l'esito dell'ultimo aggiornamento automatico.

Dentro una sessione c'è invece `/doctor`, una skill che fa un controllo più ampio: installazioni doppie, `PATH`, skill, server MCP e plugin inutilizzati, hook lenti. Se confermi, applica anche le correzioni. Dalla v2.1.283 `/doctor prompt-audit` cerca indicazioni superate o in conflitto nei tuoi `CLAUDE.md`, nelle skill e nelle altre istruzioni; dalla v2.1.354 controlla anche le memorie salvate.

Per aggiornare subito, senza attendere il controllo in background, usa `claude update`. Se hai installato con Homebrew o WinGet, usa il comando del package manager: `brew upgrade --cask claude-code` oppure `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Autenticazione

Entra nella cartella di un progetto e avvia Claude Code. Al primo avvio `claude` apre il browser per il login:

```bash
cd ~/mio-progetto
claude
```

Accedi con il tuo account Anthropic, quello del piano Pro, Max, Ultra, Team o Enterprise. La sessione viene salvata e resta valida anche se riavvii il terminale. Se il browser non si apre, premi `c` per copiare l'URL di login. Se il browser mostra un codice, incollalo al prompt `Paste code here if prompted`.

Puoi gestire il login anche fuori dalla sessione, con tre sottocomandi:

- `claude auth login` per accedere (con `--console` usi la Claude Console e la fatturazione a consumo invece dell'abbonamento)
- `claude auth status` per controllare lo stato: esce con codice 0 se sei autenticato e 1 altrimenti
- `claude auth logout` per disconnetterti

#### Ambienti senza browser

Per CI/CD e server hai due strade. Con un abbonamento generi un token OAuth valido un anno con `claude setup-token` e lo imposti nella variabile `CLAUDE_CODE_OAUTH_TOKEN`. Il comando stampa il token a terminale senza salvarlo, e il token può solo fare richieste al modello.

Con la fatturazione a consumo usi invece una API key della Claude Console:

```bash
# Aggiungi a ~/.zshrc, ~/.bashrc o ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Attenzione all'API key dimenticata**: se `ANTHROPIC_API_KEY` è impostata, Claude Code chiede una volta se usarla. Se approvi, la usa al posto dell'abbonamento, con addebito a consumo. In modalità non interattiva (`-p`) la usa sempre, senza chiedere. Per tornare all'abbonamento rimuovi la variabile (`unset ANTHROPIC_API_KEY`) e controlla con `/status` quale credenziale è attiva.

#### Due account sulla stessa macchina

Se usi più account, per esempio uno di lavoro e uno personale, assegna a ciascuno una directory di configurazione con la variabile `CLAUDE_CONFIG_DIR`. Ogni directory ha impostazioni, cronologia delle sessioni e login separati. Su macOS, Linux e WSL si fa in tre passaggi.

1. Aggiungi un alias a `~/.zshrc` o `~/.bashrc` e apri un nuovo terminale:

```bash
# claude-work usa l'account di lavoro, claude resta quello personale
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

2. Lancia `claude-work` e accedi con l'account di lavoro. Il login viene chiesto solo la prima volta.

3. Se vuoi le tue istruzioni personali anche in quel profilo, collegale. Dalla v2.1.347, quando `CLAUDE_CONFIG_DIR` è impostata, Claude Code non carica più il `CLAUDE.md` e le regole che stanno in `~/.claude`:

```bash
# Importa il CLAUDE.md personale nel profilo di lavoro
echo '@~/.claude/CLAUDE.md' >> ~/.claude-work/CLAUDE.md

# Collega anche la cartella delle regole, se la usi
ln -s ~/.claude/rules ~/.claude-work/rules
```

Salta il terzo passaggio se preferisci tenere separate anche le istruzioni. Nell'alias la tilde funziona perché la espande la shell. Se invece imposti la variabile nel blocco `env` del tuo `settings.json`, scrivi il percorso assoluto: lì `~` non viene espansa.

---

> ← [1. Cos'è Claude Code](01-cosè-claude-code.md) | [Indice](README.md) | [3. Il primo progetto end-to-end](03-primo-progetto.md) →
