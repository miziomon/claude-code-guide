# Guida Pratica a Claude Code CLI

> **Versione 6.3.0 — dicembre 2026** — verificata su Claude Code v2.1.355
> Licenza [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagent: orchestrare lavoro specializzato](12-subagent.md) | [Indice](README.md) | [14. Plugin: pacchetti distribuibili](14-plugin.md) →

---

## 13. Hook: automatizzare il lifecycle di Claude Code

Gli **Hook** sono uno dei quattro meccanismi di estensione di Claude Code, insieme a Skill, MCP e Subagent (la mappa completa è nella sezione 14.1). Intercettano eventi precisi: l'avvio di una sessione, il momento prima di eseguire un tool, la fine di una risposta. A quel punto possono controllare, modificare, bloccare o registrare quello che succede.

Una Skill spiega a Claude come si lavora e un Subagent riceve un task. Un Hook interviene da solo in un punto del flusso, senza che tu debba ricordarti di chiederlo.

La documentazione chiama «hook» anche le funzioni dei **mod**, plugin con un modulo JavaScript o TypeScript eseguito dentro Claude Code. Sono un'altra cosa, e li trovi nella [sezione 14.8](14-plugin.md#148-mod-plugin-che-cambiano-claude-code-dallinterno). Qui parliamo degli hook configurati in `settings.json`.

### 13.1 Cosa sono e a cosa servono

Un Hook è un'azione che scatta a un certo evento. Di solito è uno script, ma può essere anche una richiesta HTTP, un prompt a un altro modello, un subagent o un tool MCP. Riceve un payload JSON che descrive l'evento, per esempio quale tool sta per partire e con quali argomenti. Con la sua risposta può:

- **bloccare** l'azione (es. impedire `rm -rf` su una cartella protetta)
- **validare** e lasciar passare (es. controllare che ogni edit di un file `.php` rispetti le regole di stile)
- **registrare** in un log strutturato
- **iniettare contesto** (es. ricordare a Claude le convenzioni del progetto a ogni avvio)

Somiglia a un linter o a un git hook, ma agisce in un altro momento. Il linter controlla il codice già scritto, l'Hook lavora *durante* l'esecuzione di Claude Code e può fermare un'azione prima che abbia effetto.

> Una buona regola: se pensi «ogni volta che Claude fa X, deve succedere Y», è un Hook. Se pensi «Claude deve sapere che il progetto usa X», è una Skill o un `CLAUDE.md`. Se pensi «questo lavoro lo faccia un altro agent», è un Subagent.

### 13.2 Anatomia di un hook

Gli Hook si configurano in `settings.json`, insieme ai permessi. La [sezione 9.3](09-sicurezza.md#93-configurare-i-permessi-in-settingsjson) spiega il setup di base e la riga `$schema`, che abilita autocomplete e validazione anche per i blocchi `hooks`. La sintassi è la stessa per tutti gli eventi:

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<pattern>",
        "hooks": [
          {
            "type": "command",
            "command": "<percorso-script>"
          }
        ]
      }
    ]
  }
}
```

Puoi scriverli in tre file:

- `~/.claude/settings.json`: livello utente, vale per tutti i tuoi progetti sulla macchina.
- `.claude/settings.json` del progetto: committato in Git e condiviso col team.
- `.claude/settings.local.json` del progetto: solo per la tua copia. Claude Code lo aggiunge al `.gitignore` quando vi salva un'impostazione.

Altri quattro posti hanno uno scope particolare:

- **Managed settings**: Hook imposti dagli amministratori dell'organizzazione (vedi sezione 13.7).
- `hooks/hooks.json` di un plugin: attivi finché il plugin è abilitato.
- **Frontmatter di una Skill** (campo `hooks`): registrati quando la skill viene invocata, restano attivi per il resto della sessione.
- **Frontmatter di un Subagent** (campo `hooks`): attivi solo mentre quel subagent è in esecuzione.

Le voci si sommano: gli Hook utente, di progetto e locali si aggiungono a quelli managed. Tutti quelli che corrispondono a un evento girano in parallelo.

Il campo `type` sceglie uno dei **cinque tipi di Hook**:

| **Tipo** | **Quando usarlo** | **Esempio di scenario** |
|---|---|---|
| `command` (default) | Logica deterministica, accesso file, parsing JSON | Bloccare un comando, scrivere un log, lanciare uno script |
| `http` | Audit centralizzato, integrazione cloud (dalla v2.1.63) | POST a un endpoint aziendale per log immutabili |
| `prompt` | Decisione «sì/no» che richiede capacità di giudizio LLM | «Tutti i task del prompt sono completati prima di terminare?» |
| `agent` | Verifica complessa che richiede tool e ricerca codebase (sperimentale) | Un subagent che controlla i file prima dello Stop |
| `mcp_tool` | Integrazione con un server MCP già configurato (dalla v2.1.118) | Salvare il contesto in una memoria MCP esterna |

Per il 90% dei casi basta `command`. Non tutti i tipi valgono ovunque. `prompt` e `agent` funzionano sugli eventi dei tool, dei prompt e di fine turno. Non funzionano su `SessionStart`, `Setup`, `SubagentStart`, `PreCompact`, `PreSkillShellCommand` e altri. Un Hook `agent` non gira nemmeno su `PermissionRequest`.

Un Hook `prompt` contiene il testo da sottoporre al modello, con il segnaposto `$ARGUMENTS` per il payload JSON. Il modello risponde con `ok: true`, oppure con `ok: false` e un `reason`. Questo esempio su `Stop` controlla che i task siano completi prima di lasciar finire Claude:

```json
{
  "hooks": {
    "Stop": [{ "hooks": [{
      "type": "prompt",
      "prompt": "Evaluate if Claude should stop: $ARGUMENTS. Check if all tasks are complete."
    }] }]
  }
}
```

Ogni Hook accetta alcuni campi comuni:

- `timeout`: secondi prima dell'annullamento. Il default è 600 per `command`, `http` e `mcp_tool`, 30 per `prompt` e 60 per `agent`, ridotto su alcuni eventi come `UserPromptSubmit`.
- `statusMessage`: il messaggio mostrato mentre l'Hook gira.
- `once`: se `true`, l'Hook viene rimosso dopo la prima esecuzione riuscita. Vale solo nel frontmatter di una skill.
- `if`: un filtro sugli argomenti del tool, descritto nella sezione 13.4.

Gli Hook `command`, `http` e `mcp_tool` hanno poi **`onFailure`**, il campo da ricordare per ogni Hook che deve bloccare qualcosa. Di norma un Hook che non parte, va in timeout o esce con un codice imprevisto **lascia passare** l'azione. Basta un percorso sbagliato e il controllo non c'è più. Con `"onFailure": "block"` il guasto blocca l'azione (v2.1.295; per `mcp_tool` v2.1.328). Gli Hook `mcp_tool` in alcuni casi bloccano già da soli, se cade la connessione al server: per lasciar passare l'azione scrivi `"onFailure": "continue"` (v2.1.353). Il campo non ha effetto su `Stop`, `SubagentStop`, `TaskCompleted` e `TeammateIdle`, né sugli Hook in background.

Gli Hook `command` accettano altri quattro campi:

- `async` e `asyncRewake` per l'esecuzione in background (vedi l'Esempio C);
- `shell`, che vale `bash` o `powershell`;
- `args`, una lista di argomenti. Se c'è, `command` parte direttamente, senza shell e senza problemi di quoting.

Su Windows però `args` non può lanciare un file `.sh`. Per questo gli esempi del capitolo passano dalla shell e mettono `$CLAUDE_PROJECT_DIR` tra virgolette: senza, un percorso con uno spazio rompe il comando.

### 13.3 Eventi del lifecycle

A dicembre 2026 Claude Code espone 35 eventi intercettabili. Questi sono i più usati.

**Sessione e turno**

| **Evento** | **Quando si attiva** | **Può bloccare?** |
|------|-------|--------|
| `SessionStart` | Avvio o ripresa sessione | No, ma può iniettare contesto |
| `SessionEnd` | Termine sessione | No, solo cleanup |
| `UserPromptSubmit` | Utente invia un prompt | Sì, può bloccare il prompt |
| `Stop` | Claude finisce una risposta | Sì, può forzare a continuare |

**Tool, permessi e subagent**

| **Evento** | **Quando si attiva** | **Può bloccare?** |
|------|-------|--------|
| `PreToolUse` | Prima dell'esecuzione di un tool | Sì, può negare/modificare l'input |
| `PostToolUse` | Dopo l'esecuzione di un tool | No, l'azione è già stata eseguita |
| `PostToolUseFailure` | Dopo un tool fallito | No |
| `PermissionRequest` | Mostra dialog permessi | Sì, ma solo con una decisione JSON |
| `SubagentStart` | Spawn di un subagent | No |
| `SubagentStop` | Subagent termina | Sì, può farlo proseguire |

**Compaction, configurazione e file**

| **Evento** | **Quando si attiva** | **Può bloccare?** |
|------|-------|--------|
| `PreCompact` | Prima della compaction | Sì, può bloccarla (dalla v2.1.105) |
| `PostCompact` | Dopo la compaction | No, solo attività di follow-up |
| `ConfigChange` | Settings modificati in sessione | Sì, tranne le policy managed |
| `FileChanged` | File watchato modificato | No |

Gli altri coprono il resto del ciclo di vita:

- **Avvio e istruzioni**: `Setup` serve per le preparazioni una tantum in CI (con `--init-only`, oppure con `--init` o `--maintenance` in modalità `-p`). `InstructionsLoaded` scatta quando un `CLAUDE.md` o un file `.claude/rules/*.md` entra nel contesto.
- **Prompt e messaggi**: `UserPromptExpansion` scatta quando un comando digitato si espande in un prompt, e può bloccarlo. `MessageDisplay` cambia il testo mostrato a schermo, non quello che Claude vede.
- **Comandi dentro le skill**: `PreSkillShellCommand` (v2.1.332) scatta prima dei comandi shell incorporati in una skill o in un comando, quelli scritti con `!`. `PreToolUse` non li vede: se usi un Hook per fermare i comandi pericolosi, registralo su entrambi gli eventi. Può solo bloccare, non approvare né riscrivere. Le versioni precedenti non lo riconoscono e aprono un avviso all'avvio.
- **Tool e permessi**: `PostToolBatch` scatta dopo un gruppo di tool call parallele e può fermare il turno prima della chiamata successiva al modello. `PermissionDenied` scatta dopo un rifiuto dell'auto mode. Con `retry: true` dici a Claude di ripetere la chiamata, ma solo se l'avevi chiesta tu.
- **Fine turno**: `StopFailure` sostituisce `Stop` quando il turno termina per un errore API. `Interrupt` (v2.1.335) scatta quando il turno viene interrotto, e il campo `source` dice da chi: `user`, `session` o `system`. Non bloccano: servono per log e pulizia.
- **Ambiente**: `CwdChanged`, `DirectoryAdded` (dopo `/add-dir`), `WorktreeCreate`, `WorktreeRemove` e `Notification`.
- **Modello**: `PreModelSwitch`, che può bloccare un cambio di modello, e `PostModelSwitch`.
- **MCP**: `Elicitation` ed `ElicitationResult`, cioè la richiesta di input di un server MCP e la tua risposta prima che torni al server.
- **Agent Teams**: `TaskCreated`, `TaskCompleted` e `TeammateIdle`.

La lista completa, con gli schemi di input di ogni evento, è su [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks). Userai soprattutto `PreToolUse` e `PostToolUse`.

### 13.4 Matcher e ispezione (`/hooks`)

Il campo `matcher` stabilisce **quali invocazioni** dell'evento attivano l'Hook. Il modo in cui viene letto dipende dai caratteri che contiene:

- **Tutto**: `"*"`, stringa vuota o matcher assente.
- **Nome esatto**, come `"Bash"`: vale se ci sono solo lettere, cifre, `_`, `-`, spazi, virgole e `|`. `"Edit|Write"` e `"Edit, Write"` sono elenchi di nomi esatti, e anche un nome con il trattino come `code-reviewer` vale solo per intero.
- **Espressione regolare**, come `"mcp__.*"` per tutti i tool MCP: qualunque altro carattere attiva una regex JavaScript non ancorata. `Edit.*` prende anche `NotebookEdit`; per un confronto sull'intera stringa scrivi `^Edit$`. Attento a `mcp__memory`: senza `.*` è un nome esatto e non corrisponde ad alcun tool.

Il significato cambia con l'evento:

- per `PreToolUse`/`PostToolUse` è il nome del tool;
- per `SessionStart` è l'origine (`startup`, `resume`, `clear`, `compact`, `fork`);
- per `SubagentStart`/`SubagentStop` è il nome dell'agent;
- per `PreCompact`/`PostCompact` è `manual` o `auto`.

Alcuni eventi, tra cui `UserPromptSubmit`, `Stop`, `PostToolBatch` e `CwdChanged`, non supportano il matcher: se lo indichi viene ignorato in silenzio.

Su `PreToolUse` e `PermissionRequest` il matcher `Bash` copre anche i comandi lanciati dal tool Monitor (v2.1.314). Lì l'Hook può negare o chiedere conferma, ma non approvare o riscrivere.

Il campo `if` filtra anche sugli **argomenti** del tool. Usa la sintassi delle regole di permesso e accetta una sola regola per Hook. Vale sugli eventi dei tool (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`) e su `PreSkillShellCommand`. Su qualunque altro evento un Hook con `if` non scatta mai. Un esempio:

```json
{
  "matcher": "Bash",
  "hooks": [
    {
      "type": "command",
      "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-git.sh",
      "if": "Bash(git *)"
    }
  ]
}
```

Questo Hook scatta solo per `git ...`. Il filtro è però approssimativo: se Claude Code non riesce a capire quali comandi contiene un input Bash, l'Hook gira comunque. Per un divieto rigido usa il sistema dei permessi.

**Comando `/hooks`.** Mostra in sola lettura la configurazione attiva: per ogni evento, quanti Hook sono registrati, da quale file provengono e con quale matcher. Per cambiarli modifica `settings.json`, o chiedi a Claude di farlo; di norma la modifica viene letta da sola. Nell'estensione VS Code un dialog Hooks permette anche di aggiungere, modificare e rimuovere quelli utente, di progetto e locali.

Quando sviluppi un Hook, modifica `settings.json` e controlla con `/hooks` che sia caricato. Poi fai partire il tool interessato e guarda che cosa succede.

### 13.5 Input e output

Un Hook `command` riceve via **stdin** un oggetto JSON. Questi sono i campi comuni:

```json
{
  "session_id": "abc123",
  "cwd": "/home/user/wp-plugins/access-control",
  "hook_event_name": "PreToolUse",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl"
}
```

Per `PreToolUse` si aggiungono `tool_name` e `tool_input`:

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "rm -rf wp-content/uploads" }
}
```

Dalla v2.1.345 gli Hook dei tool, dei permessi e di `Stop` ricevono anche il modello in uso (`model`) e la sua finestra di contesto (`context_window.context_window_size`). `UserPromptSubmit` riceve in `attachments` le immagini e i documenti allegati (v2.1.348).

Lo script risponde in due modi. Il primo è l'**exit code**:

- `0`: successo. Se stdout inizia con `{` e finisce con `}` viene letto come JSON; se quel JSON non è valido, compare un errore non bloccante. Il testo semplice entra nel contesto di Claude solo per `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` e `PostModelSwitch`. Su `PreCompact` diventa un'istruzione per il sommario. Per gli altri eventi finisce nel debug log, come lo stderr.
- `2`: **blocco**, sugli eventi che possono bloccare. L'azione si ferma e Claude legge lo stderr come motivo. Prevale anche su un `permissionDecision: "allow"` nel JSON.
- Altri valori, compreso `1`: errore non bloccante. L'azione procede e il transcript mostra un avviso `hook failed` con lo stderr. Per far rispettare una policy serve quindi `exit 2`, e per coprire anche i guasti `"onFailure": "block"`.

Il secondo è un **output JSON** su stdout, con exit 0:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf su wp-content è vietato",
    "additionalContext": "Per cancellare upload usa lo script di backup."
  }
}
```

I campi più usati:

- `permissionDecision` (PreToolUse): `allow` / `deny` / `ask` / `defer`. In auto mode l'`allow` di un Hook definito in una skill, un comando o un subagent viene ignorato (v2.1.345). Vale quello degli Hook dei settings e dei plugin
- `decision` (top-level, insieme a `reason`): lo usano, fra gli altri, `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` e `ConfigChange`. L'unico valore è `block`; per lasciar procedere basta ometterlo
- `decision.behavior` (PermissionRequest, dentro `hookSpecificOutput`): `allow` / `deny`
- `additionalContext`: testo aggiunto al contesto di Claude come system reminder
- `updatedInput`: cambia l'input del tool prima dell'esecuzione (es. forzare flag sicuri). Sostituisce l'intero input, quindi riporta anche i campi che non cambi
- `continue` / `stopReason`: `continue: false` chiude il turno di Claude dopo l'Hook, `stopReason` è il messaggio mostrato a te. Su `PreToolUse` non blocca la chiamata: aggiungi `permissionDecision: "deny"`. Alcuni eventi li ignorano
- `systemMessage`: un avviso mostrato all'utente
- `terminalSequence`: una sequenza di escape (notifica desktop, titolo della finestra, bell) che Claude Code emette al posto dell'Hook

Per `PermissionRequest` la decisione sta in un oggetto `decision` dentro `hookSpecificOutput`, con `behavior` al posto di `permissionDecision`:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

**Più Hook sullo stesso evento.** Per `PreToolUse`, se le decisioni divergono, la precedenza è `deny` > `defer` > `ask` > `allow`. Se più Hook restituiscono `additionalContext`, Claude li riceve tutti. La documentazione non dice invece quale `updatedInput` prevalga: evita due Hook che modificano lo stesso input.

### 13.6 Esempi pratici

Seguono sei esempi. I primi quattro riguardano WordPress, gli ultimi due servono in qualunque progetto.

Prima di provarli, due preparativi. Gli script leggono il JSON con `jq`, che va installato. Su macOS e Linux vanno poi resi eseguibili con `chmod +x .claude/hooks/*.sh`. Su Windows serve Git Bash. Se salti uno dei due passi l'Hook fallisce, e senza `onFailure` l'azione passa.

#### Esempio A — Bloccare `rm -rf` in `wp-content/`

**Scenario.** Vuoi impedire a Claude di lanciare `rm -rf` su un path che contiene `wp-content/`. Una svista potrebbe cancellare upload, cache o backup di un sito di produzione.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-wpcontent.sh",
            "onFailure": "block"
          }
        ]
      }
    ],
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-wpcontent.sh",
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/block-rm-wpcontent.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
# Se jq manca o il payload non si legge, blocca
COMMAND=$(echo "$INPUT" | jq -er '.tool_input.command // ""') || {
  echo "Bloccato: l'hook non riesce a leggere il comando" >&2
  exit 2
}

# rm ricorsivo: -r, -R, -rf, --recursive
RM='(^|[^[:alnum:]_-])rm[[:space:]]([^;&|]*[[:space:]])?'
RECURSIVE='(-[[:alpha:]]*[rR]|--recursive)'

if echo "$COMMAND" | grep -qE -- "${RM}${RECURSIVE}" &&
   echo "$COMMAND" | grep -q 'wp-content'; then
  echo "Bloccato: rm ricorsivo su wp-content vietato dall'hook" >&2
  exit 2
fi
exit 0
```

**Comportamento.** Se Claude prova a lanciare `rm -rf wp-content/uploads`, lo script esce con codice 2 e un messaggio in stderr. Claude legge il motivo e decide come procedere, chiedendoti conferma o cambiando approccio. I comandi `rm` su altri path passano, a meno che lo stesso comando nomini anche `wp-content`.

L'evento `PreSkillShellCommand` applica lo stesso controllo ai comandi incorporati nelle skill, che possono girare in Bash o in PowerShell. Con `onFailure` il comando è bloccato anche se lo script non parte. Resta un filtro sul testo del comando: `find -delete` o un percorso dentro una variabile gli sfuggono. Gli sfuggono anche un `rm -rf uploads` lanciato quando la cartella corrente è già `wp-content` e, nel tool PowerShell, le forme come `Remove-Item -Recurse`.

#### Esempio B — Audit log JSON Lines su Edit/Write

**Scenario.** Vuoi un audit trail delle modifiche che Claude fa ai file PHP con `Edit` e `Write`. Il formato è JSON Lines, facile da analizzare con grep, jq o una dashboard.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-php.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/audit-php.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // ""')

if [[ "$FILE" == *.php ]]; then
  mkdir -p "$CLAUDE_PROJECT_DIR/.claude/audit"
  jq -nc --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
         --arg session "$(echo "$INPUT" | jq -r '.session_id')" \
         --arg tool   "$(echo "$INPUT" | jq -r '.tool_name')" \
         --arg file   "$FILE" \
    '{ts: $ts, session: $session, tool: $tool, file: $file}' \
    >> "$CLAUDE_PROJECT_DIR/.claude/audit/php-edits.jsonl"
fi
exit 0
```

**Comportamento.** Ogni modifica a un file `.php` aggiunge una riga al file `.claude/audit/php-edits.jsonl`; CSS, MD e JSON sono ignorati. Per filtrare il log usa `jq -s '.[] | select(.file | contains("admin"))' .claude/audit/php-edits.jsonl`. I file cambiati da un comando Bash, per esempio con `sed`, non compaiono.

#### Esempio C — `phpcs` con WordPress-Extra automatico, async

**Scenario.** Ogni file PHP modificato da Claude deve passare da `phpcs` con lo standard `WordPress-Extra`, ma il lint deve girare **in background** senza rallentare Claude.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/phpcs-wp.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/phpcs-wp.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // ""')

if [[ "$FILE" == *.php ]] && command -v phpcs >/dev/null; then
  LOG="$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log"
  mkdir -p "$(dirname "$LOG")"
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || true
fi
exit 0
```

**Comportamento.** Dopo ogni edit `phpcs` scrive il report in `.claude/lint/`. Claude non aspetta, e gli eventuali campi di decisione vengono ignorati: rivedi i log a fine sessione o con un watcher nell'IDE. Un Hook `async` che esce con codice 2 fa arrivare comunque il suo messaggio a Claude (v2.1.345), ma non risveglia una sessione inattiva.

Se vuoi che Claude reagisca subito a un lint fallito, usa `"asyncRewake": true`. Anche questo gira in background. Quando lo script esce con codice 2, però, risveglia Claude e gli mostra lo stderr (o lo stdout, se stderr è vuoto) come system reminder. Lo script deve quindi scrivere un messaggio su stderr e uscire con `exit 2`, invece di `|| true`. Dopo 8 risvegli consecutivi l'hook non risveglia più Claude.

La variante per `asyncRewake` cambia solo la riga di `phpcs`:

```bash
# Sostituisce la riga che termina con || true
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || {
    echo "phpcs segnala problemi in $FILE, report in $LOG" >&2
    exit 2
  }
```

Per bloccare il commit usa un pre-commit hook Git: gli Hook di Claude Code non sostituiscono i Git hook.

#### Esempio D — Reminder convenzioni a `SessionStart`

**Scenario.** Ogni volta che apri Claude Code dentro il plugin, vuoi ricordare al main agent le convenzioni del progetto, oltre a quanto già scritto in `CLAUDE.md`.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/wp-session-reminder.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/wp-session-reminder.sh`:**

```bash
#!/bin/bash
cat <<'REMINDER'
Reminder per questa sessione:
- Tutti gli hook PHP devono verificare nonce e capability.
- Output sempre escapato (esc_html, esc_attr, wp_kses_post).
- Query SQL solo via $wpdb->prepare().
- Stile codice: PSR-12 + WordPress-Extra; dove le due divergono, vince WordPress.
REMINDER
exit 0
```

**Comportamento.** All'avvio della sessione (matcher `startup`, non su `resume`) il testo stampato dallo script entra nel contesto del main agent. Le regole stabili stanno bene in `CLAUDE.md`. L'Hook è utile per i reminder dinamici, costruiti leggendo per esempio il branch corrente o lo stato del plugin.

#### Esempio E — Backup transcript prima di `/compact`

**Scenario.** `/compact` conserva decisioni e contesto chiave, ma butta via i dettagli. Dopo un debug complesso perderli può costare ore. Un hook `PreCompact` salva il transcript prima della compaction.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PreCompact": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/backup-transcript.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/backup-transcript.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
SESSION_ID=$(echo "$INPUT" | jq -r '.session_id // "unknown"')
# Il payload contiene solo il PERCORSO del transcript, non il contenuto
TRANSCRIPT_PATH=$(echo "$INPUT" | jq -r '.transcript_path // ""')
TRANSCRIPT_DIR="${HOME}/.claude/transcripts"
mkdir -p "$TRANSCRIPT_DIR"
# Copia il file .jsonl del transcript prima che la compaction lo riassuma
if [ -f "$TRANSCRIPT_PATH" ]; then
  cp "$TRANSCRIPT_PATH" \
    "$TRANSCRIPT_DIR/${SESSION_ID}_$(date +%Y%m%d-%H%M%S).jsonl" 2>/dev/null || true
fi
exit 0
```

**Comportamento.** A ogni compaction, manuale o automatica, lo script legge `transcript_path` dal payload e copia quel file `.jsonl` in `~/.claude/transcripts/`, con session ID e timestamp. Esce con 0, quindi non blocca nulla. Per salvare solo quando la compaction scatta in automatico, imposta il matcher a `"auto"`. Il campo `trigger` del payload riporta lo stesso valore (`manual` o `auto`).

Un Hook `PreCompact` può anche impedire la compaction, con exit 2 o con `decision: "block"`. Fai attenzione: se era scattata per recuperare da un errore di limite del contesto, bloccarla fa fallire la richiesta in corso.

#### Esempio F — Troncamento output verbosi da Bash

**Scenario.** Comandi come `find`, `npm install` e `composer update` producono output lunghissimi. Claude Code ne passa al modello fino a circa 30.000 caratteri; oltre, salva tutto in un file e gli dà un'anteprima. Se vuoi una soglia più bassa, un hook `PostToolUse` su `Bash` può troncare l'output prima che il modello lo veda. Conserva testa e coda, dove di solito sta l'informazione utile.

**`.claude/settings.json`:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/truncate-output.sh"
          }
        ]
      }
    ]
  }
}
```

**`.claude/hooks/truncate-output.sh`:**

```bash
#!/bin/bash
INPUT=$(cat)
# Il risultato del tool è nel campo tool_response del payload
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} righe omesse - output totale: ${LINE_COUNT} righe ...]

${TAIL}"
  # Parte dall'output originale e cambia solo stdout
  echo "$INPUT" | jq --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: (.tool_response + {stdout: $out})
  }}'
fi
exit 0
```

**Comportamento.** Sopra le 150 righe lo script conserva le prime 50 e le ultime 50, con un marcatore che conta quelle omesse. Sotto soglia non emette nulla e l'output passa intatto.

Il risultato torna in `hookSpecificOutput.updatedToolOutput`, il campo con cui Claude Code sostituisce il tool result. Per i tool built-in il valore deve avere la stessa forma dell'output originale: per `Bash` è un oggetto con `stdout`, `stderr`, `interrupted` e `isImage`. Con una stringa semplice Claude può ricevere l'output completo. Per questo lo script riparte da `tool_response` e cambia solo `stdout`, senza perdere lo stderr.

Due casi restano fuori. `PostToolUse` scatta solo sui comandi riusciti, quindi l'output di una build fallita non viene accorciato. Un comando con `sleep` spostato in background arriva all'Hook con poco o nessun output (v2.1.349).

> **Attenzione.** Se il task richiede il conteggio preciso delle righe o un dato che sta a metà dell'output, questo hook può nascondere informazioni importanti. Valuta se attivarlo per tutto il progetto o solo per alcune sessioni.

### 13.7 Sicurezza

Gli Hook eseguono **codice arbitrario** con i tuoi permessi utente, senza sandbox. Uno script può leggere `.env`, fare richieste di rete, modificare file. Per questo sono anche un vettore di attacco. In auto mode Claude Code controlla anche le modifiche di Claude agli script usati dai tuoi Hook `PreToolUse` e `PermissionRequest` (v2.1.346).

**CVE-2025-59536 (RCE via hook injection).** Claude Code carica `.claude/settings.json` dalla root del progetto. Un repository malevolo poteva registrare lì un Hook ed eseguire codice al primo avvio in quella cartella. La vulnerabilità è stata pubblicata il 3 ottobre 2025, corretta nella v1.0.111 e analizzata nel febbraio 2026 da [Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/). Oggi in modalità interattiva il dialog di fiducia chiude quel vettore, che resta però aperto in `-p` e via SDK.

**Cinque regole pratiche di sicurezza.**

1. **Code review obbligatoria su `.claude/settings.json`.** Trattalo come uno script eseguibile: va revisionato come una modifica al `Makefile`.
2. **Repository non fidati: clona, ispeziona, poi apri Claude Code.** Prima di lanciare `claude` in un repo appena clonato, guarda che cosa contengono `.claude/settings.json` e `.claude/hooks/`.
3. **Hook di tipo `http`: elenca le variabili d'ambiente.** Il campo `allowedEnvVars` definisce quali possono finire negli header della richiesta. Non metterci segreti che l'endpoint non usa.
4. **Sanitizza l'input prima di iniettarlo come `additionalContext`.** Il `tool_input` può contenere testo malevolo, arrivato da un file letto da Claude. Se lo passi così com'è apri la porta a una prompt injection (vedi [sezione 9.6](09-sicurezza.md#96-prompt-injection)).
5. **Disabilitazione globale per debug.** `"disableAllHooks": true` in `settings.json` spegne tutti gli Hook, con due avvertenze. Nei tuoi settings utente prevale sul `.claude/settings.json` del progetto solo dalla v2.1.353, e mai su `.claude/settings.local.json`. Gli Hook managed si spengono solo se il flag è nei managed settings. Per una singola esecuzione, qualunque cosa dica il progetto, passa `--settings '{"disableAllHooks": true}'`.

**Workspace trust e modalità `-p`.** In una sessione interattiva nessun Hook dei file di settings gira finché non accetti il dialog di fiducia per la cartella, o per una cartella superiore la cui fiducia la copre. Con `-p` o via SDK il dialog non compare e la cartella è considerata fidata: gli Hook committati in un repository girano subito. Per quelli nel frontmatter di un subagent di progetto la regola è più severa. Girano solo dopo che hai accettato il dialog per la cartella da cui proviene l'agent, e una sessione `-p` non vale come accettazione.

**Controlli per le organizzazioni.** Nei managed settings gli amministratori possono imporre Hook che utente e progetto non possono rimuovere. Con `allowManagedHooksOnly` bloccano gli Hook utente, di progetto, locali e dei plugin, tranne i plugin forzati dalla policy. Due allowlist limitano gli Hook `http`: `allowedHttpHookUrls` per gli URL, `httpHookAllowedEnvVars` per le variabili d'ambiente negli header. Per coprire anche quelli dell'organizzazione vanno scritte nei managed settings. Per la diagnosi c'è `--safe-mode`, che avvia Claude Code senza personalizzazioni ma lascia attivi gli Hook della policy managed.

> Gli Hook in `~/.claude/settings.json` li controlli tu. Quelli nel `.claude/settings.json` del progetto li controlla chiunque possa committare nel repo. Ricordalo quando ricevi una pull request che tocca quel file.

### 13.8 Gotchas e quando NON usarli

Queste sono le sette trappole più frequenti:

- **Path relativi negli script.** La cartella di lavoro dell'Hook non è garantita: usa `$CLAUDE_PROJECT_DIR` o path assoluti, mai `./scripts/check.sh`.
- **JSON letto con una regex.** Usa `jq` o un parser vero: `grep` e `sed` si rompono al primo carattere speciale.
- **Stop hook in loop.** Un Hook su `Stop` che blocca fa ripartire Claude, che alla fine attiva di nuovo `Stop`. Se la condizione non si risolve mai, il ciclo si ripete. Il payload contiene `stop_hook_active: true` quando Claude sta già continuando per uno stop hook: leggilo ed esci subito. Claude Code chiude comunque il turno dopo 8 blocchi consecutivi (il limite si alza con `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), ma è una rete di sicurezza.
- **`async: true` non blocca.** I campi `decision: "block"` e `permissionDecision: "deny"` di un Hook asincrono vengono **ignorati**. Uscendo con codice 2 può solo far arrivare un messaggio a Claude, ad azione già avvenuta. Per bloccare serve un Hook sincrono.
- **`PostToolUse` non annulla.** Il tool è già stato eseguito: puoi loggare, formattare, notificare. Per bloccare serve `PreToolUse`. Se un Hook `prompt` su questo evento risponde `ok: false`, per default il turno si chiude. Con `continueOnBlock: true` il motivo torna a Claude e il turno prosegue.
- **Nessun accesso al terminale.** Uno script non può scrivere direttamente nell'interfaccia, e su Windows `/dev/tty` non esiste. Per un messaggio all'utente usa `systemMessage`, per notifiche, titolo della finestra o bell usa `terminalSequence`.
- **Profili shell che sporcano lo stdout.** Se `~/.bashrc` o `~/.zshrc` stampa qualcosa anche in modalità non interattiva, quel testo finisce davanti al JSON e fa fallire il parser. Avvolgi gli `echo` di profilo in `if [[ $- == *i* ]]; then ... fi`.

Per far continuare Claude, un Hook su `Stop` deve restituire `decision: "block"` con un `reason`, oppure uscire con codice 2. In alternativa c'è `hookSpecificOutput.additionalContext`, un feedback che fa proseguire il turno senza comparire come errore. `continue: true` invece non serve: è già il valore di default.

**Quando NON usare un Hook.**

- **Decisioni che richiedono giudizio**. Un Hook `command` è deterministico. Per una domanda come «questo edit è una buona idea?» serve un subagent (vedi [capitolo 12](12-subagent.md#12-subagent-orchestrare-lavoro-specializzato)) o un Hook `prompt`.
- **Stile e formattazione dopo l'edit**. Un linter normale (Prettier, phpcs, eslint) lanciato da pre-commit o dall'IDE è quasi sempre più facile da capire e da correggere di un Hook PostToolUse.
- **Workflow che userai una volta sola**. Scrivere lo script, configurarlo e verificarlo costa più del vantaggio.

---

> ← [12. Subagent: orchestrare lavoro specializzato](12-subagent.md) | [Indice](README.md) | [14. Plugin: pacchetti distribuibili](14-plugin.md) →
