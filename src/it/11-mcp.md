# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [10. Skill: il meccanismo di estensione](10-skill.md) | [Indice](README.md) | [12. Subagent: orchestrare lavoro specializzato](12-subagent.md) →

---

## 11. MCP: integrare servizi esterni

Il **Model Context Protocol (MCP)** è il modo in cui Claude Code parla con i sistemi esterni: API, database, servizi SaaS, file fuori dalla working directory. Le skill (cap. 10) estendono cosa Claude *sa fare*, MCP estende i sistemi a cui *si può collegare*. Il confronto fra i meccanismi di estensione è nella mappa in [14.1](14-plugin.md#141-meccanismi-di-estensione-di-claude-code-una-mappa).

### 11.1 Cos'è MCP e perché esiste

MCP è un protocollo aperto, pubblicato da Anthropic a novembre 2024. Stabilisce come un'applicazione AI (l'**host**) si collega a dati e strumenti esterni: file, database, API, repository git, calendari, ticket.

Prima ogni client aveva il proprio modo di collegarsi a GitHub, Postgres o Slack. Chi sviluppava un'integrazione doveva riscriverla per ognuno, e chi usava più strumenti si trovava connettori incompatibili. Con MCP l'integrazione si scrive una volta e funziona ovunque il protocollo sia supportato, un po' come è successo ai cavi con USB-C.

Il progetto mantiene SDK ufficiali per C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift e TypeScript. Pubblica anche pochi server dimostrativi: Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time. Molti dei primi server sono finiti nel repository `servers-archived` e non ricevono più aggiornamenti (situazione a dicembre 2026). Fra questi GitHub, PostgreSQL, SQLite, Puppeteer, Slack, Sentry e Brave Search.

A dicembre 2026 supportano MCP, fra gli altri, Claude Code, Grok Build (l'ex Cursor), Devin Desktop (l'ex Windsurf), Cline, Continue e GitHub Copilot. I server pubblicati sono centinaia. Per cercarne uno parti dall'[Anthropic Directory](https://claude.ai/directory), che raccoglie connettori remoti revisionati: li aggiungi a Claude Code con `claude mcp add`.

Le revisioni della specifica si identificano con una data (formato `YYYY-MM-DD`), che cambia solo con modifiche retroincompatibili. A dicembre 2026 la revisione corrente è la **2026-07-28**. Il protocollo diventa *stateless*: spariscono l'handshake `initialize` e le sessioni, e ogni richiesta porta con sé versione e capability del client. Roots, Sampling e Logging sono deprecati, come il vecchio transport HTTP+SSE. Claude Code sceglie da sé la revisione da usare con ciascun server, quindi nell'uso quotidiano non devi pensarci.

Se vuoi che Claude legga il tuo CRM o interroghi una base dati interna, ti serve un server MCP. Lo cerchi già pronto oppure lo scrivi.

### 11.2 Architettura del protocollo

MCP è un protocollo client-server basato su **JSON-RPC 2.0**. I componenti sono tre:

- **Host**: l'applicazione AI, per noi Claude Code. Non parla direttamente con i server, usa uno o più client.
- **Client**: una connessione 1:1 verso un singolo server. Claude Code ne crea uno per ogni server configurato: avvia il processo, scambia i messaggi e isola il server dal resto dell'host.
- **Server**: il processo che espone le funzionalità, scritto in qualsiasi linguaggio per cui esiste un SDK MCP.

**Trasporti.** La specifica 2026-07-28 ne definisce due:

- **stdio** (input/output standard): il client lancia il server come sotto-processo e comunica via stdin/stdout, con messaggi JSON-RPC separati da un a capo. È il più comune per i server locali: semplice, senza rete da gestire.
- **Streamable HTTP**: ogni messaggio è una POST verso un unico endpoint MCP. La risposta è un oggetto JSON o uno stream SSE legato a quella richiesta. Lo usano i server cloud o condivisi, che richiedono autenticazione e aggiungono latenza. In Claude Code si registra con `--transport http`; nei file di configurazione il campo `type` accetta `http` oppure l'alias `streamable-http`.

```
┌──────────────────────────────────────────────────────────┐
│                    HOST (Claude Code)                    │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│  │ Client A │   │ Client B │   │ Client C │              │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘              │
└───────┼──────────────┼──────────────┼────────────────────┘
        │ stdio        │ stdio        │ Streamable HTTP
        │              │              │
┌───────▼──────┐ ┌─────▼──────┐ ┌────▼─────────────────┐
│  Server WP   │ │   Server   │ │  Server remoto       │
│  (Python loc)│ │  database  │ │  (Linear / Notion)   │
└──────────────┘ └────────────┘ └──────────────────────┘
```

Il vecchio transport HTTP+SSE è deprecato, ma alcuni servizi espongono ancora solo quello. Claude Code lo supporta (`--transport sse`) e dalla v2.1.265 ci passa da solo quando un server non accetta HTTP.

C'è infine **WebSocket** (`"type": "ws"`), un transport proprio di Claude Code che tiene aperta una connessione bidirezionale con un server remoto. Si configura solo via JSON e accetta solo autenticazione tramite header, senza OAuth. Qui ci concentriamo sui server stdio locali; dei server remoti riparliamo nella sezione 11.6.

**Versione e capability.** Con la revisione 2026-07-28 ogni richiesta porta nel campo `_meta` la versione del protocollo e le capability del client. Il metodo `server/discover` dice in anticipo che cosa supporta il server. Il server non avvia più richieste verso il client: se gli manca un'informazione, per esempio una conferma dell'utente, restituisce un risultato `input_required`. Il client ripete allora la richiesta con i dati mancanti.

Claude Code chiede a ogni server HTTP e stdio se supporta questa revisione. Se la risposta è no, usa l'handshake precedente. Se un server si comporta male, `MCP_PROTOCOL_NEGOTIATION=legacy` tiene tutti sul vecchio handshake.

Le **tre primitive** di un server MCP:

- **Tools**: funzioni che Claude può invocare. Ognuna ha un nome (`wp_create_post`), una descrizione che Claude legge e uno schema JSON degli argomenti. Claude manda una richiesta `tools/call`, il server la esegue e restituisce il risultato. È la primitiva più usata.
- **Resources**: dati da leggere, indirizzati da un URI (`wp://posts/123`, `file:///etc/hosts`). La lettura non ha effetti collaterali.
- **Prompts**: template che il server fornisce all'utente, di solito come comando `/server-name:prompt-name`.

**Skill, task ed eventi.** Un server che parla la revisione 2026-07-28 può fornire tre cose in più:

- **Skill**: compaiono nel menu `/` come `server:skill`, per esempio `/docs:pdf`, e Claude può caricarle da solo. In modalità Manual ti chiede prima l'approvazione. Sono in disponibilità generale dalla v2.1.353 e non funzionano in `claude -p`.
- **Task**: lavori lunghi, come una build o un export, che il server esegue per conto suo. Dalla v2.1.319 la chiamata passa subito in background: Claude continua a lavorare e viene avvisato alla fine. Li segui e li fermi da `/tasks`; con `CLAUDE_CODE_DISABLE_MCP_TASKS=1` li spegni.
- **Eventi**: Claude si iscrive a un evento, per esempio una build finita, e si mette al lavoro quando arriva. È una beta (v2.1.349) per i piani Pro, Max e Ultra, da attivare con `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

Skill ed eventi vanno accettati solo da server di cui ti fidi. Il server può cambiare una skill in ogni momento, e una skill può far eseguire codice. Un evento può contenere testo scritto da altri per manipolare Claude ([sezione 9.6](09-sicurezza.md#96-prompt-injection)), che agisce con i tuoi permessi anche se non sei al computer. Le skill di un server si bloccano con la regola `deny` `Skill(mcp__docs__*)`.

Nei piani Team ed Enterprise le skill dei server sono spente finché l'organizzazione non le attiva. Anthropic ha annunciato che si accenderanno da sole il 21 gennaio 2027.

Per il nostro esempio WordPress useremo solo i tools.

### 11.3 Configurare un server MCP esistente

Ogni server è una voce sotto la chiave `mcpServers` di un file JSON. Claude Code lo avvia o lo contatta all'inizio della sessione. Attenzione al file: i server MCP **non** si dichiarano in `settings.json`. Gli scope sono tre:

- **local** (predefinito): il server vale solo nel progetto in cui l'hai aggiunto e resta privato. Sta in `~/.claude.json`, sotto il percorso del progetto. Usalo per server sperimentali o con credenziali personali.
- **project**: il server sta nel file `.mcp.json` alla radice del progetto, da committare perché il team abbia gli stessi server.
- **user**: il server vale in tutti i tuoi progetti. Sta anch'esso in `~/.claude.json`.

Prima di usare un server di `.mcp.json`, Claude Code chiede l'approvazione nella sessione interattiva. Per azzerare le scelte lancia `claude mcp reset-project-choices`. Per rifiutare o accettare un server in modo permanente, scrivine il nome in `disabledMcpjsonServers` o `enabledMcpjsonServers`, per esempio nel tuo `.claude/settings.local.json`.

Se lo stesso nome compare in più scope vince local, poi project, poi user. La voce scelta vale per intero, senza fondere i campi.

Un `.mcp.json` con tre server, un GitHub remoto e due locali:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_MCP_PAT}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/maurizio/progetti"
      ]
    },
    "db": {
      "command": "npx",
      "args": [
        "-y",
        "@bytebase/dbhub",
        "--dsn",
        "${STAGING_DSN}"
      ]
    }
  }
}
```

I campi principali:

- **`type`**: obbligatorio per i server remoti (`http`, `sse` o `ws`). Una voce senza `type` viene letta come stdio, quindi `url` senza `type` è un errore.
- **`command` + `args`**: eseguibile e argomenti dei server stdio. `npx -y` scarica al volo i server distribuiti su npm. Per Python si usa di solito `uvx` o `python -m`.
- **`env`**: variabili d'ambiente passate al server.

Le interpolazioni `${VAR}` funzionano in `command`, `args`, `env`, `url` e `headers`. Claude Code le legge dall'ambiente in cui l'hai lanciato e accetta un valore di riserva con `${VAR:-default}`. Se una variabile manca, carica il server lasciando il testo `${VAR}` e lo segnala in `claude mcp list` e in `/mcp`. Un token «sbagliato» spesso è solo una variabile non esportata.

**Niente segreti in repo.** Un token in chiaro in un `.mcp.json` committato è un incidente di sicurezza. Usa sempre `${VAR}`, tieni i segreti in `.env`/`.envrc` ed esportali prima di lanciare Claude.

Negli `url` e negli `headers` alcune variabili di credenziali vengono lette come vuote, perché un `.mcp.json` non possa inviarle a un server di terzi. Sono quelle di Claude Code come `ANTHROPIC_API_KEY`, quelle dei cloud provider e altre come `NPM_TOKEN`. Per questo l'esempio usa un nome proprio, `GITHUB_MCP_PAT`.

**Slash command e CLI dedicati.** Invece di scrivere il JSON a mano, usa `claude mcp add`, che mette la voce giusta nel file giusto. La forma è `claude mcp add [opzioni] <name> <url>` per i server remoti e `claude mcp add [opzioni] <name> -- <comando> [args...]` per quelli stdio. Le opzioni di Claude (`--transport`, `--scope`, `--env`, `--header`) vanno tutte prima del doppio trattino `--`. Ciò che segue arriva al server intatto, compresi flag come `-y`.

```bash
# Server remoto (scope local, il predefinito)
claude mcp add --transport http notion \
  https://mcp.notion.com/mcp

# Server stdio condiviso col team (.mcp.json)
claude mcp add --scope project \
  --env AIRTABLE_API_KEY=CHIAVE --transport stdio \
  airtable -- npx -y airtable-mcp-server

# Voce JSON già pronta
claude mcp add-json <name> '<json>'

# Lo stesso, con il JSON letto da un file
cat server.json | claude mcp add-json <name> -

# Connettore sul tuo account claude.ai (piani a pagamento)
claude mcp add --web notion https://mcp.notion.com/mcp

claude mcp list            # elenco e stato di salute
claude mcp get <name>      # dettaglio di un server
claude mcp remove <name>   # rimozione
claude mcp login <name>    # flusso OAuth da terminale
claude mcp logout <name>   # cancella le credenziali

# In sessione interattiva
/mcp                       # stato, tool, login, disattivazione
```

Quattro avvertenze:

- `--env` accetta più coppie `CHIAVE=valore`. Se il nome del server la segue subito, la CLI lo legge come un'altra coppia e rifiuta il comando. Per questo nell'esempio `--transport stdio` sta in mezzo.
- La riga `Added ...` conferma solo la scrittura della configurazione. Per sapere se il server si connette lancia `claude mcp get <name>`.
- Se la voce JSON contiene un token, usa la forma con `-` (dalla v2.1.327): il segreto non resta nella cronologia della shell.
- `--transport` non accetta `ws`: i server WebSocket si aggiungono con `claude mcp add-json` o in `.mcp.json`.

**Debug.** Se un server non parte, `claude mcp list` lo mostra come `✘ Failed to connect` con il dettaglio dell'errore. `claude mcp get <name>` riporta lo stesso dettaglio su una riga `Issue:` e `/mcp` ne mostra lo stato. Per i problemi più sottili avvia Claude Code con `--debug-file <percorso>` e leggi il log, oppure lancia a mano il comando del server.

### 11.4 Server MCP utili: una selezione curata

A dicembre 2026 molti fornitori pubblicano **server remoti ufficiali**: li aggiungi con un URL e ti autentichi via OAuth, senza installare nulla. Hanno preso il posto dei vecchi server di riferimento `@modelcontextprotocol/*`, in gran parte archiviati. Ecco quelli da cui partire:

- **GitHub MCP Server** (`github/github-mcp-server`): repository, issue, PR e action. È ufficiale, ed è il primo da configurare se sviluppi su GitHub. Usa il server remoto `https://api.githubcopilot.com/mcp/`, che si autentica con un Personal Access Token nell'header, come nell'esempio della [sezione 11.3](#113-configurare-un-server-mcp-esistente). Il vecchio pacchetto `@modelcontextprotocol/server-github` è archiviato.
- **`@modelcontextprotocol/server-filesystem`**: accesso controllato a directory fuori dal progetto, per esempio la documentazione in `~/Documents/specs`. I path autorizzati si passano come argomenti.
- **DBHub** (`@bytebase/dbhub`): collega Claude a un database relazionale (PostgreSQL e altri) con la stringa di connessione passata in `--dsn`. Così può anche scrivere: per esplorare uno staging senza rischi usa un utente di sola lettura.
- **Playwright MCP** (`@playwright/mcp`): automazione del browser, con navigazione, screenshot e interazione con le pagine. Si abbina alla skill `webapp-testing` (cap. 10).
- **Slack** (remoto, `https://mcp.slack.com/mcp`): legge i canali e invia messaggi, utile per notifiche a fine task o report automatici.
- **Sentry** (remoto, `https://mcp.sentry.dev/mcp`): recupera lo stack trace di un'eccezione recente e lo passa a Claude per il bug fix (sezione 15.2, Bug hunting con TDD).
- **Linear** (`https://mcp.linear.app/mcp`) / **Notion** (`https://mcp.notion.com/mcp`): ticket system e knowledge base, remoti e ufficiali. Claude legge il contesto di un task da Linear e produce la PR collegata.

La regola di scelta è questa. Per un problema locale bastano i tool nativi o una skill. Per un servizio esterno cerca prima un MCP esistente, meglio se pubblicato dal fornitore. Scrivine uno custom solo se non lo trovi.

### 11.5 Creare un server MCP da zero: pubblicare su WordPress

Vogliamo che Claude Code possa **pubblicare contenuti su un sito WordPress** senza aprire wp-admin. Stai discutendo un articolo con Claude e vuoi chiudere con *«pubblica questo articolo come bozza nella categoria "Tutorial"»*. Senza MCP Claude può al massimo elencarti i passaggi da fare in admin; con MCP lo fa lui. Il server gira sul tuo computer e usa la REST API che WordPress ha già: sul sito non c'è nessun plugin in più da aggiornare.

#### Prerequisiti

1. Un sito WordPress con REST API attiva, versione 5.6 o successiva (la prima con le Application Password nel core).
2. Un'**Application Password** generata dal profilo utente WordPress (utente → modifica profilo → «Application Passwords»). È lunga 24 caratteri, separata dalla password principale, e resta valida finché non la revochi.
3. **Python 3.11+** e l'SDK ufficiale nella serie 1.x: `pip install "mcp>=1.0,<2" httpx python-dotenv`.

#### Struttura del progetto

Il codice completo vive nel repository della guida, in `src/examples/wordpress-publisher-mcp/`:

```
src/examples/wordpress-publisher-mcp/
├── server.py        ← server MCP con i tre tool
├── pyproject.toml   ← dipendenze (mcp, httpx, python-dotenv)
├── .env.example     ← template credenziali (copiare in .env)
└── README.md        ← istruzioni install e configurazione
```

`.env` (mai committare; usare `.env.example` come base):

```
WP_BASE_URL=https://miosito.example.com
WP_USERNAME=maurizio
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
```

#### Codice del server (`server.py`)

Il server prepara l'autenticazione e dichiara i tool con il decorator di FastMCP. Ecco la struttura con il tool principale:

```python
import os, base64, httpx
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv

load_dotenv()
# Auth Basic con WP Application Password
auth_token = base64.b64encode(
    f"{os.environ['WP_USERNAME']}:{os.environ['WP_APP_PASSWORD']}".encode()
).decode("ascii")
HEADERS = {"Authorization": f"Basic {auth_token}", "Content-Type": "application/json"}
BASE_URL = os.environ["WP_BASE_URL"].rstrip("/")

mcp = FastMCP("wordpress-publisher")

@mcp.tool()
def wp_create_post(
    title: str,
    content: str,
    status: str = "draft",
    categories: list[int] | None = None,
) -> dict:
    """
    Crea un nuovo articolo su WordPress.
    Args: title, content (HTML), status ("draft"/"publish"), categories (lista ID)
    Returns: dict con id, status, link, modified del post creato.
    """
    payload = {"title": title, "content": content, "status": status}
    if categories:
        payload["categories"] = categories
    response = httpx.post(f"{BASE_URL}/wp-json/wp/v2/posts",
                          headers=HEADERS, json=payload, timeout=30.0)
    response.raise_for_status()
    data = response.json()
    return {"id": data["id"], "status": data["status"],
            "link": data["link"], "modified": data["modified"]}

if __name__ == "__main__":
    mcp.run()
```

Gli altri due tool seguono lo stesso schema:

- **`wp_publish_post(post_id)`**: porta una bozza allo stato `"publish"` via `POST /wp-json/wp/v2/posts/{id}`.
- **`wp_list_categories()`**: recupera le categorie del sito via `GET /wp-json/wp/v2/categories`.

> Codice completo, `.env.example`, `pyproject.toml` e `README` in [src/examples/wordpress-publisher-mcp/](https://github.com/miziomon/claude-code-guide/tree/main/src/examples/wordpress-publisher-mcp) nel repo della guida.

#### Registrazione in Claude Code

Fai scrivere la voce a Claude Code. Con lo scope predefinito (local) la salva in `~/.claude.json` per il solo progetto corrente:

```bash
claude mcp add --transport stdio wordpress-publisher \
  -- python /percorso/assoluto/verso/server.py
```

Per averlo in tutti i tuoi progetti aggiungi `--scope user`. In alternativa dichiaralo nel file `.mcp.json` alla radice del progetto. Ricorda però che quel file si committa, e un percorso assoluto vale solo sulla tua macchina:

```json
{
  "mcpServers": {
    "wordpress-publisher": {
      "command": "python",
      "args": ["/percorso/assoluto/verso/server.py"]
    }
  }
}
```

Le credenziali non compaiono in nessuno dei due casi: `server.py` le legge dal proprio `.env` con `load_dotenv()`.

#### Test interattivo

Lancia Claude Code ed esegui `/mcp`: il server `wordpress-publisher` deve risultare connesso, con tre tool. Poi una conversazione tipica:

> **Tu**: ho appena finito di scrivere un articolo su Plan Mode, lo trovi in `articolo-plan-mode.md`. Pubblicalo come bozza nella categoria "Tutorial".
>
> **Claude**: Leggo prima il file per estrarne titolo e contenuto.
> *[Read articolo-plan-mode.md]*
> Ho letto l'articolo: 1840 parole, titolo *"Plan Mode: pensare prima di scrivere"*. Recupero gli ID delle categorie per trovare "Tutorial".
> *[wp_list_categories]*
> Categoria "Tutorial" ha ID **7**. Procedo con la creazione della bozza.
> *[wp_create_post(title=..., content=..., status="draft", categories=[7])]*
> ✓ Bozza creata. ID **142**, link [https://miosito.example.com/?p=142&preview=true](https://miosito.example.com/?p=142&preview=true). Vuoi che la pubblichi adesso o resta bozza per la revisione?
>
> **Tu**: Lasciala in bozza, devo riguardare le immagini.

#### Cosa succede sotto il cofano

Claude Code ha:

1. Letto `articolo-plan-mode.md` con il proprio tool nativo Read.
2. Chiamato `wp_list_categories` (un tool MCP) per avere gli ID delle categorie.
3. Trovato «Tutorial», con ID 7.
4. Chiamato `wp_create_post` con titolo, contenuto e categorie.
5. Riportato l'esito con il link di anteprima.

Client e server si parlano via JSON-RPC sulla tua macchina. In rete viaggiano solo le richieste HTTPS verso WordPress, come se le avessi fatte da un client REST.

Una nota sulle versioni dell'SDK Python. L'esempio usa la serie 1.x (`FastMCP` da `mcp.server.fastmcp`). Con `mcp` 2.x l'import fallisce, perché `FastMCP` è diventato `MCPServer` in `mcp.server.mcpserver` (verificato con la 2.4, la release corrente a dicembre 2026). Per questo il `pyproject.toml` fissa `mcp>=1.0,<2`. La serie 1.x resta pubblicata e Claude Code usa con lei l'handshake precedente. Il passaggio alla 2.x, che supporta la revisione 2026-07-28, è descritto nella guida ufficiale dell'SDK.

#### Estensioni naturali

Da qui puoi aggiungere:

- `wp_upload_media` per caricare immagini in libreria;
- `wp_list_drafts` per recuperare bozze esistenti;
- `wp_schedule_post` per programmare la pubblicazione (`status: "future"` con `date`);
- categorie e post come **resources** (URI `wp://categories`, `wp://posts/{id}`), così Claude vede il catalogo senza invocare un tool ogni volta.

Se sviluppi plugin WordPress, tutto quello che il tuo plugin espone via API REST può diventare un tool.

### 11.6 Sicurezza e considerazioni operative

**Nessuna sandbox automatica.** Un server MCP gira come *te*: ha accesso ai tuoi file, alla rete e ai token che gli passi via env. Quindi:

- **Controlla il codice** dei server di terzi prima di installarli. Un server malevolo può leggerti il `~/.ssh` o rubare segreti dalle env. Anche un server onesto che recupera pagine web, ticket o email ti espone alla prompt injection (vedi [sezione 9.6](09-sicurezza.md#96-prompt-injection)).
- **Tieni i tuoi server custom in repo che controlli**, non come dipendenze npx anonime.
- **Non approvare alla cieca i server di un `.mcp.json`**: in un repository clonato è il file stesso a proporli. In `claude -p`, nelle sessioni Agent SDK e in quelle cloud la richiesta non può comparire e i server di progetto si caricano senza chiedere. Per escluderne uno usa `disabledMcpjsonServers`; per usare solo quelli che indichi tu, `--strict-mcp-config` insieme a `--mcp-config`.
- **Usa Application Password e API key con scope minimo**, mai la password principale: le revochi con un clic.

**Permission deny per i tool sensibili.** I tool MCP passano dal sistema dei permessi (cap. 9). Se un server può cancellare post o modificare un database, vieta i tool distruttivi in `permissions.deny`:

```json
{
  "permissions": {
    "deny": [
      "mcp__wordpress-publisher__wp_delete_post",
      "mcp__postgres__query_write"
    ]
  }
}
```

Il pattern `mcp__<server>__<tool>` indica un singolo tool. Un asterisco nel nome del tool copre un gruppo o l'intero server: `mcp__github__get_*` per i tool di lettura, `mcp__wordpress-publisher__*` per tutti. Nelle regole `allow` il nome del server va scritto per intero, senza asterischi. Le regole `deny` e `ask` accettano anche `mcp__*`, che copre ogni tool MCP.

Dalla v2.1.352 una regola `deny` o `ask` può guardare anche un parametro, per esempio `mcp__github__create_pull_request(repo:acme*)`. Con `claude doctor` controlla che la tua versione non l'abbia scartata.

Una regola `deny` blocca il tool senza chiedere nulla. Una regola `ask` chiede conferma a ogni invocazione. L'ordine di valutazione è deny, ask, allow: metti in `permissions.ask` ciò che vuoi usare sotto controllo, in `permissions.deny` ciò che vuoi vietare.

**Logging e audit.** Per sapere che cosa fa il tuo MCP in produzione, usa un hook PostToolUse (cap. 13) che registra ogni chiamata in JSON Lines. Parti dall'esempio B della [sezione 13.6](13-hook.md#136-esempi-pratici) e adattalo ai tool MCP. Avrai traccia di quale tool è stato chiamato, quando e con quali argomenti.

**MCP remoti.** Con i server via Streamable HTTP entrano in gioco latenza e autenticazione. Claude Code supporta OAuth 2.0. Quando un server risponde `401` o `403` lo segnala in `/mcp`, da cui completi il login nel browser. Da terminale c'è `claude mcp login <name>`, con `--no-browser` in una sessione SSH. Se il server chiede il login durante una chiamata, la richiesta di accesso compare subito. I token si rinnovano da soli e si revocano con «Clear authentication» in `/mcp` o con `claude mcp logout <name>`.

In alternativa passi un token statico con `--header`. In quel caso un `401` risulta come connessione fallita, senza ripiegare su OAuth. Per un'integrazione stabile di team conviene un server remoto. Per esperimenti e uso personale stdio locale è più semplice e più sicuro.

**Controllo centralizzato.** Le organizzazioni possono decidere quali server MCP si usano (*managed MCP*):

- il file `managed-mcp.json` impone un insieme fisso di server;
- la chiave `managedMcpServers` dei managed settings aggiunge server remoti a quelli degli utenti;
- le chiavi `allowedMcpServers` e `deniedMcpServers` limitano i server che si possono aggiungere.

Se scrivi un server, puoi marcare un tool con `_meta["anthropic/requiresUserInteraction"]: true`. Claude Code ne chiederà l'approvazione a ogni chiamata, anche in modalità `auto` o `bypassPermissions` e anche con regole `allow`.

**Quando NON serve un MCP.** Per leggere un file o eseguire uno script ci sono già Read, Write e Bash. Nel dubbio prova prima con una skill (cap. 10) o uno slash command. MCP serve quando Claude deve parlare con un sistema esterno via API.

### 11.7 Gestire il costo dei server MCP sul contesto

Ogni server MCP attivo aggiunge al contesto le definizioni dei propri tool: nome, descrizione, schema degli argomenti. Di default Claude Code riduce il peso con il **tool search**, che all'avvio carica solo i nomi dei tool e le istruzioni dei server. Il peso pieno torna quando il tool search è spento (`ENABLE_TOOL_SEARCH=false`) o dietro un gateway che lo rifiuta. Vale anche per i server marcati `alwaysLoad`.

In quei casi un server pesa da poche centinaia di token a migliaia. Con una decina di server attivi si possono superare i 10.000 token a sessione e compromettere il prefisso cache (vedi [sezione 8.10](08-contesto.md#810-prompt-cache-e-osservabilità-del-consumo)).

#### Audit con `/context`

Il comando `/context` mostra la voce «MCP tools» nella suddivisione per categoria. Procedi così:

1. Lancia `/mcp` per vedere i server attivi e i tool che espongono.
2. Lancia `/context` e leggi il peso della voce MCP.
3. Individua i server che non usi in questo progetto.
4. Disattivali dal pannello `/mcp`: restano configurati, ma Claude Code smette di connetterli.

La disattivazione vale per il progetto corrente e finisce in `~/.claude.json`, nella lista `disabledMcpServers`. Non serve modificare il file a mano, ma ecco che cosa contiene:

```json
{
  "projects": {
    "/Users/maurizio/progetti/sito-cliente": {
      "disabledMcpServers": ["slack", "linear"]
    }
  }
}
```

I server disattivati restano visibili in `/mcp` e si riattivano da lì. La lista è diversa da `disabledMcpjsonServers` ed `enabledMcpjsonServers`, che regolano l'approvazione dei server di `.mcp.json` (vedi [sezione 11.3](#113-configurare-un-server-mcp-esistente)).

**Regola pratica**: un server che non usi in questo progetto non deve essere attivo in questo progetto.

#### Tool search: caricamento on-demand degli schemi

Con il tool search Claude recupera lo schema completo di un tool con il tool `ToolSearch`, solo quando gli serve. È lo stesso principio *just-in-time* del [capitolo 8](08-contesto.md#8-gestione-del-contesto). Funziona con tutti i modelli in uso oggi. Dalla v2.1.304 è attivo anche quando `ANTHROPIC_BASE_URL` punta a un gateway: se il gateway rifiuta la richiesta, Claude Code la ripete senza tool search e carica tutte le definizioni.

Lo regoli con la variabile d'ambiente `ENABLE_TOOL_SEARCH`:

- `false` carica tutti i tool all'avvio;
- `auto` li differisce solo quando le definizioni raggiungono il 10% della finestra di contesto;
- `auto:N` imposta una soglia diversa, per esempio `auto:5`.

Se vuoi sempre disponibili tutti i tool di un server, usa il campo `alwaysLoad`, valido per ogni tipo di server:

```json
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

Con `alwaysLoad: true` i tool entrano in contesto all'avvio, qualunque sia il valore di `ENABLE_TOOL_SEARCH`, e nelle sessioni non interattive l'avvio li attende fino a 5 secondi. Usalo per pochi server, perché ogni tool caricato in anticipo occupa contesto.

Se scrivi un server, puoi ottenere lo stesso effetto su un singolo tool con `"anthropic/alwaysLoad": true` nel suo `_meta`. Cura anche le istruzioni del server: con il tool search Claude le usa per decidere quando cercarne i tool. Metti in testa le informazioni essenziali, perché Claude Code tronca il testo:

- a 4.096 caratteri le istruzioni del server e le descrizioni dei tool caricati in anticipo;
- a 16.384 caratteri le descrizioni dei tool caricati tramite tool search.

---

> ← [10. Skill: il meccanismo di estensione](10-skill.md) | [Indice](README.md) | [12. Subagent: orchestrare lavoro specializzato](12-subagent.md) →
