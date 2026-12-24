# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) | [Sommaire](README.md) | [14. Plugins : des paquets distribuables](14-plugins.md) →

---

## 13. Hooks : automatiser le cycle de vie de Claude Code

Les **Hooks** sont l'un des quatre mécanismes d'extension de Claude Code, avec les Skills, MCP et les Subagents (la carte complète est dans la section 14.1). Ils interceptent des événements précis : le démarrage d'une session, le moment qui précède l'exécution d'un outil, la fin d'une réponse. À ce moment-là, ils peuvent contrôler, modifier, bloquer ou enregistrer ce qui se passe.

Une Skill explique à Claude comment on travaille et un Subagent reçoit une tâche. Un Hook intervient tout seul à un point du flux, sans que vous ayez à penser à le demander.

La documentation appelle aussi « hooks » les fonctions des **mods**, des plugins avec un module JavaScript ou TypeScript exécuté à l'intérieur de Claude Code. C'est autre chose, et vous les trouverez dans la [section 14.8](14-plugins.md#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur). Ici, nous parlons des hooks configurés dans `settings.json`.

### 13.1 Ce qu'ils sont et à quoi ils servent

Un Hook est une action qui se déclenche sur un certain événement. En général, c'est un script, mais ce peut être aussi une requête HTTP, un prompt adressé à un autre modèle, un subagent ou un outil MCP. Il reçoit un payload JSON qui décrit l'événement, par exemple quel outil est sur le point de démarrer et avec quels arguments. Par sa réponse, il peut :

- **bloquer** l'action (par exemple empêcher `rm -rf` sur un dossier protégé)
- **valider** et laisser passer (par exemple contrôler que chaque modification d'un fichier `.php` respecte les règles de style)
- **enregistrer** dans un journal structuré
- **injecter du contexte** (par exemple rappeler à Claude les conventions du projet à chaque démarrage)

Il ressemble à un linter ou à un hook Git, mais il agit à un autre moment. Le linter contrôle le code déjà écrit, le Hook travaille *pendant* l'exécution de Claude Code et peut arrêter une action avant qu'elle ne prenne effet.

> Une bonne règle : si vous pensez « chaque fois que Claude fait X, il doit se passer Y », c'est un Hook. Si vous pensez « Claude doit savoir que le projet utilise X », c'est une Skill ou un `CLAUDE.md`. Si vous pensez « c'est à un autre agent de faire ce travail », c'est un Subagent.

### 13.2 Anatomie d'un hook

Les Hooks se configurent dans `settings.json`, avec les permissions. La [section 9.3](09-securite.md#93-configurer-les-permissions-dans-settingsjson) explique la configuration de base et la ligne `$schema`, qui active l'autocomplétion et la validation pour les blocs `hooks` aussi. La syntaxe est la même pour tous les événements :

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<pattern>",
        "hooks": [
          {
            "type": "command",
            "command": "<chemin-du-script>"
          }
        ]
      }
    ]
  }
}
```

Vous pouvez les écrire dans trois fichiers :

- `~/.claude/settings.json` : niveau utilisateur, valable pour tous vos projets sur la machine.
- `.claude/settings.json` du projet : commité dans Git et partagé avec l'équipe.
- `.claude/settings.local.json` du projet : seulement pour votre copie. Claude Code l'ajoute au `.gitignore` quand il y enregistre un paramètre.

Quatre autres emplacements ont un scope particulier :

- **Managed settings** : Hooks imposés par les administrateurs de l'organisation (voir la section 13.7).
- `hooks/hooks.json` d'un plugin : actifs tant que le plugin est activé.
- **Frontmatter d'une Skill** (champ `hooks`) : enregistrés quand la skill est invoquée, ils restent actifs pour le reste de la session.
- **Frontmatter d'un Subagent** (champ `hooks`) : actifs seulement pendant l'exécution de ce subagent.

Les entrées s'additionnent : les Hooks utilisateur, projet et locaux s'ajoutent aux Hooks managed. Tous ceux qui correspondent à un événement s'exécutent en parallèle.

Le champ `type` choisit l'un des **cinq types de Hook** :

| **Type** | **Quand l'utiliser** | **Exemple de scénario** |
|---|---|---|
| `command` (par défaut) | Logique déterministe, accès aux fichiers, parsing JSON | Bloquer une commande, écrire un journal, lancer un script |
| `http` | Audit centralisé, intégration cloud (depuis la v2.1.63) | POST vers un endpoint de l'entreprise pour des journaux immuables |
| `prompt` | Décision « oui/non » qui demande le jugement d'un LLM | « Toutes les tâches du prompt sont-elles terminées avant de s'arrêter ? » |
| `agent` | Vérification complexe qui demande des outils et une recherche dans la base de code (expérimental) | Un subagent qui contrôle les fichiers avant le Stop |
| `mcp_tool` | Intégration avec un serveur MCP déjà configuré (depuis la v2.1.118) | Enregistrer le contexte dans une mémoire MCP externe |

Dans 90 % des cas, `command` suffit. Tous les types ne sont pas utilisables partout. `prompt` et `agent` fonctionnent sur les événements des outils, des prompts et de fin de tour. Ils ne fonctionnent pas sur `SessionStart`, `Setup`, `SubagentStart`, `PreCompact`, `PreSkillShellCommand` et d'autres. Un Hook `agent` ne s'exécute pas non plus sur `PermissionRequest`.

Un Hook `prompt` contient le texte à soumettre au modèle, avec le marqueur `$ARGUMENTS` pour le payload JSON. Le modèle répond avec `ok: true`, ou avec `ok: false` et un `reason`. Cet exemple sur `Stop` contrôle que les tâches sont terminées avant de laisser Claude s'arrêter :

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

Chaque Hook accepte quelques champs communs :

- `timeout` : secondes avant l'annulation. La valeur par défaut est 600 pour `command`, `http` et `mcp_tool`, 30 pour `prompt` et 60 pour `agent`, réduite sur certains événements comme `UserPromptSubmit`.
- `statusMessage` : le message affiché pendant que le Hook s'exécute.
- `once` : si `true`, le Hook est retiré après la première exécution réussie. Valable seulement dans le frontmatter d'une skill.
- `if` : un filtre sur les arguments de l'outil, décrit dans la section 13.4.

Les Hooks `command`, `http` et `mcp_tool` ont en plus **`onFailure`**, le champ à retenir pour tout Hook qui doit bloquer quelque chose. En règle générale, un Hook qui ne démarre pas, dépasse le timeout ou sort avec un code imprévu **laisse passer** l'action. Il suffit d'un mauvais chemin et le contrôle n'existe plus. Avec `"onFailure": "block"`, la panne bloque l'action (v2.1.295 ; pour `mcp_tool`, v2.1.328). Dans certains cas, les Hooks `mcp_tool` bloquent déjà d'eux-mêmes, si la connexion au serveur tombe : pour laisser passer l'action, écrivez `"onFailure": "continue"` (v2.1.353). Le champ n'a pas d'effet sur `Stop`, `SubagentStop`, `TaskCompleted` et `TeammateIdle`, ni sur les Hooks en arrière-plan.

Les Hooks `command` acceptent quatre autres champs :

- `async` et `asyncRewake` pour l'exécution en arrière-plan (voir l'Exemple C) ;
- `shell`, qui vaut `bash` ou `powershell` ;
- `args`, une liste d'arguments. S'il est présent, `command` démarre directement, sans shell et sans problèmes de quoting.

Sous Windows toutefois, `args` ne peut pas lancer un fichier `.sh`. C'est pourquoi les exemples du chapitre passent par le shell et mettent `$CLAUDE_PROJECT_DIR` entre guillemets : sinon, un chemin avec un espace casse la commande.

### 13.3 Les événements du cycle de vie

En décembre 2026, Claude Code expose 35 événements interceptables. Voici les plus utilisés.

**Session et tour**

| **Événement** | **Quand il se déclenche** | **Peut-il bloquer ?** |
|------|-------|--------|
| `SessionStart` | Démarrage ou reprise de session | Non, mais il peut injecter du contexte |
| `SessionEnd` | Fin de session | Non, nettoyage seulement |
| `UserPromptSubmit` | L'utilisateur envoie un prompt | Oui, il peut bloquer le prompt |
| `Stop` | Claude termine une réponse | Oui, il peut le forcer à continuer |

**Outils, permissions et subagents**

| **Événement** | **Quand il se déclenche** | **Peut-il bloquer ?** |
|------|-------|--------|
| `PreToolUse` | Avant l'exécution d'un outil | Oui, il peut refuser/modifier l'entrée |
| `PostToolUse` | Après l'exécution d'un outil | Non, l'action a déjà été exécutée |
| `PostToolUseFailure` | Après l'échec d'un outil | Non |
| `PermissionRequest` | Affichage de la boîte de dialogue des permissions | Oui, mais seulement avec une décision JSON |
| `SubagentStart` | Lancement d'un subagent | Non |
| `SubagentStop` | Un subagent se termine | Oui, il peut le faire continuer |

**Compaction, configuration et fichiers**

| **Événement** | **Quand il se déclenche** | **Peut-il bloquer ?** |
|------|-------|--------|
| `PreCompact` | Avant la compaction | Oui, il peut la bloquer (depuis la v2.1.105) |
| `PostCompact` | Après la compaction | Non, activités de suivi seulement |
| `ConfigChange` | Paramètres modifiés en cours de session | Oui, sauf les politiques managed |
| `FileChanged` | Fichier surveillé modifié | Non |

Les autres couvrent le reste du cycle de vie :

- **Démarrage et instructions** : `Setup` sert aux préparations ponctuelles en CI (avec `--init-only`, ou avec `--init` ou `--maintenance` en mode `-p`). `InstructionsLoaded` se déclenche quand un `CLAUDE.md` ou un fichier `.claude/rules/*.md` entre dans le contexte.
- **Prompts et messages** : `UserPromptExpansion` se déclenche quand une commande tapée se développe en prompt, et peut la bloquer. `MessageDisplay` change le texte affiché à l'écran, pas celui que Claude voit.
- **Commandes dans les skills** : `PreSkillShellCommand` (v2.1.332) se déclenche avant les commandes shell intégrées à une skill ou à une commande, celles qui s'écrivent avec `!`. `PreToolUse` ne les voit pas : si vous utilisez un Hook pour arrêter les commandes dangereuses, enregistrez-le sur les deux événements. Il peut seulement bloquer, pas approuver ni réécrire. Les versions précédentes ne le reconnaissent pas et affichent un avertissement au démarrage.
- **Outils et permissions** : `PostToolBatch` se déclenche après un groupe d'appels d'outils parallèles et peut arrêter le tour avant l'appel suivant au modèle. `PermissionDenied` se déclenche après un refus de l'auto mode. Avec `retry: true`, vous dites à Claude de répéter l'appel, mais seulement si c'est vous qui l'aviez demandé.
- **Fin de tour** : `StopFailure` remplace `Stop` quand le tour se termine sur une erreur d'API. `Interrupt` (v2.1.335) se déclenche quand le tour est interrompu, et le champ `source` dit par qui : `user`, `session` ou `system`. Ils ne bloquent pas : ils servent à journaliser et à nettoyer.
- **Environnement** : `CwdChanged`, `DirectoryAdded` (après `/add-dir`), `WorktreeCreate`, `WorktreeRemove` et `Notification`.
- **Modèle** : `PreModelSwitch`, qui peut bloquer un changement de modèle, et `PostModelSwitch`.
- **MCP** : `Elicitation` et `ElicitationResult`, c'est-à-dire la demande de saisie d'un serveur MCP et votre réponse avant qu'elle ne reparte vers le serveur.
- **Agent Teams** : `TaskCreated`, `TaskCompleted` et `TeammateIdle`.

La liste complète, avec les schémas d'entrée de chaque événement, est sur [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks). Vous utiliserez surtout `PreToolUse` et `PostToolUse`.

### 13.4 Matchers et inspection (`/hooks`)

Le champ `matcher` détermine **quelles invocations** de l'événement déclenchent le Hook. La façon dont il est lu dépend des caractères qu'il contient :

- **Tout** : `"*"`, chaîne vide ou matcher absent.
- **Nom exact**, comme `"Bash"` : c'est le cas s'il n'y a que des lettres, des chiffres, `_`, `-`, des espaces, des virgules et `|`. `"Edit|Write"` et `"Edit, Write"` sont des listes de noms exacts, et même un nom avec un tiret comme `code-reviewer` ne correspond qu'en entier.
- **Expression régulière**, comme `"mcp__.*"` pour tous les outils MCP : tout autre caractère active une regex JavaScript non ancrée. `Edit.*` prend aussi `NotebookEdit` ; pour une comparaison sur la chaîne entière, écrivez `^Edit$`. Attention à `mcp__memory` : sans `.*`, c'est un nom exact et il ne correspond à aucun outil.

Le sens change avec l'événement :

- pour `PreToolUse`/`PostToolUse`, c'est le nom de l'outil ;
- pour `SessionStart`, c'est l'origine (`startup`, `resume`, `clear`, `compact`, `fork`) ;
- pour `SubagentStart`/`SubagentStop`, c'est le nom de l'agent ;
- pour `PreCompact`/`PostCompact`, c'est `manual` ou `auto`.

Certains événements, dont `UserPromptSubmit`, `Stop`, `PostToolBatch` et `CwdChanged`, ne prennent pas en charge le matcher : si vous en indiquez un, il est ignoré en silence.

Sur `PreToolUse` et `PermissionRequest`, le matcher `Bash` couvre aussi les commandes lancées par l'outil Monitor (v2.1.314). Là, le Hook peut refuser ou demander confirmation, mais pas approuver ni réécrire.

Le champ `if` filtre aussi sur les **arguments** de l'outil. Il utilise la syntaxe des règles de permission et accepte une seule règle par Hook. Il fonctionne sur les événements des outils (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`) et sur `PreSkillShellCommand`. Sur tout autre événement, un Hook avec `if` ne se déclenche jamais. Un exemple :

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

Ce Hook ne se déclenche que pour `git ...`. Le filtre est toutefois approximatif : si Claude Code n'arrive pas à comprendre quelles commandes contient une entrée Bash, le Hook s'exécute quand même. Pour une interdiction stricte, utilisez le système de permissions.

**La commande `/hooks`.** Elle montre en lecture seule la configuration active : pour chaque événement, combien de Hooks sont enregistrés, de quel fichier ils viennent et avec quel matcher. Pour les changer, modifiez `settings.json`, ou demandez à Claude de le faire ; en général, la modification est prise en compte toute seule. Dans l'extension VS Code, une boîte de dialogue Hooks permet aussi d'ajouter, de modifier et de supprimer ceux des niveaux utilisateur, projet et local.

Quand vous développez un Hook, modifiez `settings.json` et contrôlez avec `/hooks` qu'il est chargé. Puis faites démarrer l'outil concerné et regardez ce qui se passe.

### 13.5 Entrée et sortie

Un Hook `command` reçoit via **stdin** un objet JSON. Voici les champs communs :

```json
{
  "session_id": "abc123",
  "cwd": "/home/user/wp-plugins/access-control",
  "hook_event_name": "PreToolUse",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl"
}
```

Pour `PreToolUse` s'ajoutent `tool_name` et `tool_input` :

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "rm -rf wp-content/uploads" }
}
```

Depuis la v2.1.345, les Hooks des outils, des permissions et de `Stop` reçoivent aussi le modèle utilisé (`model`) et sa fenêtre de contexte (`context_window.context_window_size`). `UserPromptSubmit` reçoit dans `attachments` les images et les documents joints (v2.1.348).

Le script répond de deux façons. La première est le **code de sortie** :

- `0` : succès. Si stdout commence par `{` et finit par `}`, il est lu comme du JSON ; si ce JSON n'est pas valide, une erreur non bloquante apparaît. Le texte simple n'entre dans le contexte de Claude que pour `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` et `PostModelSwitch`. Sur `PreCompact`, il devient une instruction pour le résumé. Pour les autres événements, il finit dans le journal de débogage, comme le stderr.
- `2` : **blocage**, sur les événements qui peuvent bloquer. L'action s'arrête et Claude lit le stderr comme motif. Ce code l'emporte même sur un `permissionDecision: "allow"` dans le JSON.
- Autres valeurs, y compris `1` : erreur non bloquante. L'action se poursuit et le transcript affiche un avertissement `hook failed` avec le stderr. Pour faire respecter une politique, il faut donc `exit 2`, et, pour couvrir aussi les pannes, `"onFailure": "block"`.

La seconde est une **sortie JSON** sur stdout, avec exit 0 :

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf sur wp-content est interdit",
    "additionalContext": "Pour supprimer des uploads, utilise le script de sauvegarde."
  }
}
```

Les champs les plus utilisés :

- `permissionDecision` (PreToolUse) : `allow` / `deny` / `ask` / `defer`. En auto mode, l'`allow` d'un Hook défini dans une skill, une commande ou un subagent est ignoré (v2.1.345). Seul compte celui des Hooks des paramètres et des plugins
- `decision` (au premier niveau, avec `reason`) : il est utilisé, entre autres, par `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` et `ConfigChange`. La seule valeur est `block` ; pour laisser continuer, il suffit de l'omettre
- `decision.behavior` (PermissionRequest, dans `hookSpecificOutput`) : `allow` / `deny`
- `additionalContext` : texte ajouté au contexte de Claude comme system reminder
- `updatedInput` : change l'entrée de l'outil avant l'exécution (par exemple pour forcer des options sûres). Il remplace l'entrée complète, donc reprenez aussi les champs que vous ne changez pas
- `continue` / `stopReason` : `continue: false` termine le tour de Claude après le Hook, `stopReason` est le message qui vous est affiché. Sur `PreToolUse`, il ne bloque pas l'appel : ajoutez `permissionDecision: "deny"`. Certains événements les ignorent
- `systemMessage` : un avertissement affiché à l'utilisateur
- `terminalSequence` : une séquence d'échappement (notification de bureau, titre de la fenêtre, bell) que Claude Code émet à la place du Hook

Pour `PermissionRequest`, la décision se trouve dans un objet `decision` à l'intérieur de `hookSpecificOutput`, avec `behavior` à la place de `permissionDecision` :

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

**Plusieurs Hooks sur le même événement.** Pour `PreToolUse`, si les décisions divergent, la priorité est `deny` > `defer` > `ask` > `allow`. Si plusieurs Hooks renvoient `additionalContext`, Claude les reçoit tous. En revanche, la documentation ne dit pas quel `updatedInput` l'emporte : évitez deux Hooks qui modifient la même entrée.

### 13.6 Exemples pratiques

Voici six exemples. Les quatre premiers concernent WordPress, les deux derniers servent dans n'importe quel projet.

Avant de les essayer, deux préparatifs. Les scripts lisent le JSON avec `jq`, qu'il faut installer. Sous macOS et Linux, il faut aussi les rendre exécutables avec `chmod +x .claude/hooks/*.sh`. Sous Windows, il faut Git Bash. Si vous sautez l'une des deux étapes, le Hook échoue, et sans `onFailure` l'action passe.

#### Exemple A — Bloquer `rm -rf` dans `wp-content/`

**Scénario.** Vous voulez empêcher Claude de lancer `rm -rf` sur un chemin qui contient `wp-content/`. Une étourderie pourrait effacer les uploads, le cache ou les sauvegardes d'un site de production.

**`.claude/settings.json` :**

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

**`.claude/hooks/block-rm-wpcontent.sh` :**

```bash
#!/bin/bash
INPUT=$(cat)
# Si jq manque ou si le payload est illisible, bloque
COMMAND=$(echo "$INPUT" | jq -er '.tool_input.command // ""') || {
  echo "Bloqué : le hook n'arrive pas à lire la commande" >&2
  exit 2
}

# rm récursif : -r, -R, -rf, --recursive
RM='(^|[^[:alnum:]_-])rm[[:space:]]([^;&|]*[[:space:]])?'
RECURSIVE='(-[[:alpha:]]*[rR]|--recursive)'

if echo "$COMMAND" | grep -qE -- "${RM}${RECURSIVE}" &&
   echo "$COMMAND" | grep -q 'wp-content'; then
  echo "Bloqué : rm récursif sur wp-content interdit par le hook" >&2
  exit 2
fi
exit 0
```

**Comportement.** Si Claude essaie de lancer `rm -rf wp-content/uploads`, le script sort avec le code 2 et un message sur stderr. Claude lit le motif et décide comment continuer, en vous demandant confirmation ou en changeant d'approche. Les commandes `rm` sur d'autres chemins passent, à moins que la même commande ne mentionne aussi `wp-content`.

L'événement `PreSkillShellCommand` applique le même contrôle aux commandes intégrées aux skills, qui peuvent s'exécuter en Bash ou en PowerShell. Avec `onFailure`, la commande est bloquée même si le script ne démarre pas. Cela reste un filtre sur le texte de la commande : `find -delete` ou un chemin dans une variable lui échappent. Un `rm -rf uploads` lancé quand le dossier courant est déjà `wp-content` lui échappe aussi, tout comme, dans l'outil PowerShell, les formes du type `Remove-Item -Recurse`.

#### Exemple B — Journal d'audit JSON Lines sur Edit/Write

**Scénario.** Vous voulez une trace des modifications que Claude apporte aux fichiers PHP avec `Edit` et `Write`. Le format est JSON Lines, facile à analyser avec grep, jq ou un tableau de bord.

**`.claude/settings.json` :**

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

**`.claude/hooks/audit-php.sh` :**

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

**Comportement.** Chaque modification d'un fichier `.php` ajoute une ligne au fichier `.claude/audit/php-edits.jsonl` ; CSS, MD et JSON sont ignorés. Pour filtrer le journal, utilisez `jq -s '.[] | select(.file | contains("admin"))' .claude/audit/php-edits.jsonl`. Les fichiers changés par une commande Bash, par exemple avec `sed`, n'y apparaissent pas.

#### Exemple C — `phpcs` avec WordPress-Extra, automatique et asynchrone

**Scénario.** Chaque fichier PHP modifié par Claude doit passer par `phpcs` avec le standard `WordPress-Extra`, mais le lint doit tourner **en arrière-plan** sans ralentir Claude.

**`.claude/settings.json` :**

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

**`.claude/hooks/phpcs-wp.sh` :**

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

**Comportement.** Après chaque modification, `phpcs` écrit son rapport dans `.claude/lint/`. Claude n'attend pas, et les éventuels champs de décision sont ignorés : relisez les journaux en fin de session ou avec un watcher dans l'IDE. Un Hook `async` qui sort avec le code 2 fait quand même parvenir son message à Claude (v2.1.345), mais il ne réveille pas une session inactive.

Si vous voulez que Claude réagisse tout de suite à un lint en échec, utilisez `"asyncRewake": true`. Lui aussi tourne en arrière-plan. Mais quand le script sort avec le code 2, il réveille Claude et lui montre le stderr (ou le stdout, si stderr est vide) comme system reminder. Le script doit donc écrire un message sur stderr et sortir avec `exit 2`, au lieu de `|| true`. Après 8 réveils consécutifs, le hook ne réveille plus Claude.

La variante pour `asyncRewake` ne change que la ligne de `phpcs` :

```bash
# Remplace la ligne qui se termine par || true
  phpcs --standard=WordPress-Extra "$FILE" > "$LOG" 2>&1 || {
    echo "phpcs signale des problèmes dans $FILE, rapport dans $LOG" >&2
    exit 2
  }
```

Pour bloquer le commit, utilisez un hook Git pre-commit : les Hooks de Claude Code ne remplacent pas les hooks Git.

#### Exemple D — Rappel des conventions au `SessionStart`

**Scénario.** Chaque fois que vous ouvrez Claude Code dans le plugin, vous voulez rappeler à l'agent principal les conventions du projet, en plus de ce qui est déjà écrit dans `CLAUDE.md`.

**`.claude/settings.json` :**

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

**`.claude/hooks/wp-session-reminder.sh` :**

```bash
#!/bin/bash
cat <<'REMINDER'
Rappel pour cette session :
- Tous les hooks PHP doivent vérifier nonce et capability.
- Sortie toujours échappée (esc_html, esc_attr, wp_kses_post).
- Requêtes SQL uniquement via $wpdb->prepare().
- Style de code : PSR-12 + WordPress-Extra ; là où les deux divergent, WordPress l'emporte.
REMINDER
exit 0
```

**Comportement.** Au démarrage de la session (matcher `startup`, pas sur `resume`), le texte affiché par le script entre dans le contexte de l'agent principal. Les règles stables ont leur place dans `CLAUDE.md`. Le Hook est utile pour les rappels dynamiques, construits par exemple en lisant la branche courante ou l'état du plugin.

#### Exemple E — Sauvegarde du transcript avant `/compact`

**Scénario.** `/compact` conserve les décisions et le contexte essentiels, mais jette les détails. Après un débogage complexe, les perdre peut coûter des heures. Un hook `PreCompact` sauvegarde le transcript avant la compaction.

**`.claude/settings.json` :**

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

**`.claude/hooks/backup-transcript.sh` :**

```bash
#!/bin/bash
INPUT=$(cat)
SESSION_ID=$(echo "$INPUT" | jq -r '.session_id // "unknown"')
# Le payload ne contient que le CHEMIN du transcript, pas son contenu
TRANSCRIPT_PATH=$(echo "$INPUT" | jq -r '.transcript_path // ""')
TRANSCRIPT_DIR="${HOME}/.claude/transcripts"
mkdir -p "$TRANSCRIPT_DIR"
# Copie le fichier .jsonl du transcript avant que la compaction ne le résume
if [ -f "$TRANSCRIPT_PATH" ]; then
  cp "$TRANSCRIPT_PATH" \
    "$TRANSCRIPT_DIR/${SESSION_ID}_$(date +%Y%m%d-%H%M%S).jsonl" 2>/dev/null || true
fi
exit 0
```

**Comportement.** À chaque compaction, manuelle ou automatique, le script lit `transcript_path` dans le payload et copie ce fichier `.jsonl` dans `~/.claude/transcripts/`, avec l'ID de session et un horodatage. Il sort avec 0, donc il ne bloque rien. Pour ne sauvegarder que lorsque la compaction se déclenche automatiquement, mettez le matcher à `"auto"`. Le champ `trigger` du payload contient la même valeur (`manual` ou `auto`).

Un Hook `PreCompact` peut aussi empêcher la compaction, avec exit 2 ou avec `decision: "block"`. Faites attention : si elle s'était déclenchée pour se remettre d'une erreur de limite de contexte, la bloquer fait échouer la requête en cours.

#### Exemple F — Tronquer une sortie Bash trop verbeuse

**Scénario.** Des commandes comme `find`, `npm install` et `composer update` produisent des sorties très longues. Claude Code en transmet au modèle jusqu'à environ 30 000 caractères ; au-delà, il enregistre tout dans un fichier et lui donne un aperçu. Si vous voulez un seuil plus bas, un hook `PostToolUse` sur `Bash` peut tronquer la sortie avant que le modèle ne la voie. Il conserve le début et la fin, là où se trouve en général l'information utile.

**`.claude/settings.json` :**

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

**`.claude/hooks/truncate-output.sh` :**

```bash
#!/bin/bash
INPUT=$(cat)
# Le résultat de l'outil est dans le champ tool_response du payload
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} lignes omises - sortie totale : ${LINE_COUNT} lignes ...]

${TAIL}"
  # Part de la sortie d'origine et ne change que stdout
  echo "$INPUT" | jq --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: (.tool_response + {stdout: $out})
  }}'
fi
exit 0
```

**Comportement.** Au-dessus de 150 lignes, le script conserve les 50 premières et les 50 dernières, avec un marqueur qui compte celles qui sont omises. Sous le seuil, il n'émet rien et la sortie passe intacte.

Le résultat revient dans `hookSpecificOutput.updatedToolOutput`, le champ avec lequel Claude Code remplace le résultat de l'outil. Pour les outils intégrés, la valeur doit avoir la même forme que la sortie d'origine : pour `Bash`, c'est un objet avec `stdout`, `stderr`, `interrupted` et `isImage`. Avec une simple chaîne, Claude peut recevoir la sortie complète. C'est pourquoi le script repart de `tool_response` et ne change que `stdout`, sans perdre le stderr.

Deux cas ne sont pas couverts. `PostToolUse` ne se déclenche que sur les commandes réussies, donc la sortie d'un build en échec n'est pas raccourcie. Une commande avec `sleep` déplacée en arrière-plan arrive au Hook avec peu ou pas de sortie (v2.1.349).

> **Attention.** Si la tâche exige le décompte précis des lignes ou une donnée située au milieu de la sortie, ce hook peut masquer des informations importantes. Demandez-vous s'il faut l'activer pour tout le projet ou seulement pour certaines sessions.

### 13.7 Sécurité

Les Hooks exécutent du **code arbitraire** avec vos permissions d'utilisateur, sans sandbox. Un script peut lire `.env`, faire des requêtes réseau, modifier des fichiers. C'est pourquoi ils sont aussi un vecteur d'attaque. En auto mode, Claude Code contrôle aussi les modifications que Claude apporte aux scripts utilisés par vos Hooks `PreToolUse` et `PermissionRequest` (v2.1.346).

**CVE-2025-59536 (RCE via hook injection).** Claude Code charge `.claude/settings.json` depuis la racine du projet. Un dépôt malveillant pouvait y enregistrer un Hook et exécuter du code au premier lancement dans ce dossier. La vulnérabilité a été publiée le 3 octobre 2025, corrigée dans la v1.0.111 et analysée en février 2026 par [Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/). Aujourd'hui, en mode interactif, la boîte de dialogue de confiance ferme ce vecteur, qui reste toutefois ouvert en `-p` et via le SDK.

**Cinq règles pratiques de sécurité.**

1. **Revue de code obligatoire sur `.claude/settings.json`.** Traitez-le comme un script exécutable : il doit être relu comme une modification du `Makefile`.
2. **Dépôts non fiables : clonez, inspectez, puis ouvrez Claude Code.** Avant de lancer `claude` dans un dépôt que vous venez de cloner, regardez ce que contiennent `.claude/settings.json` et `.claude/hooks/`.
3. **Hooks de type `http` : listez les variables d'environnement.** Le champ `allowedEnvVars` définit lesquelles peuvent finir dans les headers de la requête. N'y mettez pas de secrets que l'endpoint n'utilise pas.
4. **Assainissez l'entrée avant de l'injecter comme `additionalContext`.** Le `tool_input` peut contenir du texte malveillant, venu d'un fichier lu par Claude. Si vous le passez tel quel, vous ouvrez la porte à une prompt injection (voir [section 9.6](09-securite.md#96-prompt-injection)).
5. **Désactivation globale pour le débogage.** `"disableAllHooks": true` dans `settings.json` désactive tous les Hooks, avec deux réserves. Dans vos paramètres utilisateur, il ne l'emporte sur le `.claude/settings.json` du projet que depuis la v2.1.353, et jamais sur `.claude/settings.local.json`. Les Hooks managed ne se désactivent que si l'option est dans les managed settings. Pour une seule exécution, quoi qu'en dise le projet, passez `--settings '{"disableAllHooks": true}'`.

**Workspace trust et mode `-p`.** Dans une session interactive, aucun Hook des fichiers de paramètres ne s'exécute tant que vous n'avez pas accepté la boîte de dialogue de confiance pour le dossier, ou pour un dossier parent dont la confiance le couvre. Avec `-p` ou via le SDK, la boîte de dialogue n'apparaît pas et le dossier est considéré comme fiable : les Hooks commités dans un dépôt s'exécutent immédiatement. Pour ceux du frontmatter d'un subagent de projet, la règle est plus stricte. Ils ne s'exécutent qu'après que vous avez accepté la boîte de dialogue pour le dossier d'où vient l'agent, et une session `-p` ne vaut pas acceptation.

**Contrôles pour les organisations.** Dans les managed settings, les administrateurs peuvent imposer des Hooks que ni l'utilisateur ni le projet ne peuvent retirer. Avec `allowManagedHooksOnly`, ils bloquent les Hooks utilisateur, projet, locaux et des plugins, sauf les plugins imposés par la politique. Deux allowlists limitent les Hooks `http` : `allowedHttpHookUrls` pour les URL, `httpHookAllowedEnvVars` pour les variables d'environnement dans les headers. Pour couvrir aussi ceux de l'organisation, elles doivent être écrites dans les managed settings. Pour le diagnostic, il y a `--safe-mode`, qui démarre Claude Code sans personnalisations mais laisse actifs les Hooks de la politique managed.

> Les Hooks de `~/.claude/settings.json`, c'est vous qui les contrôlez. Ceux du `.claude/settings.json` du projet sont contrôlés par quiconque peut commiter dans le dépôt. Pensez-y quand vous recevez une pull request qui touche à ce fichier.

### 13.8 Les pièges et quand NE PAS les utiliser

Voici les sept pièges les plus fréquents :

- **Chemins relatifs dans les scripts.** Le dossier de travail du Hook n'est pas garanti : utilisez `$CLAUDE_PROJECT_DIR` ou des chemins absolus, jamais `./scripts/check.sh`.
- **JSON lu avec une regex.** Utilisez `jq` ou un vrai parser : `grep` et `sed` cassent au premier caractère spécial.
- **Stop hook en boucle.** Un Hook sur `Stop` qui bloque fait repartir Claude, qui à la fin déclenche de nouveau `Stop`. Si la condition ne se résout jamais, le cycle se répète. Le payload contient `stop_hook_active: true` quand Claude continue déjà à cause d'un stop hook : lisez-le et sortez tout de suite. Claude Code termine de toute façon le tour après 8 blocages consécutifs (la limite se relève avec `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), mais c'est un filet de sécurité.
- **`async: true` ne bloque pas.** Les champs `decision: "block"` et `permissionDecision: "deny"` d'un Hook asynchrone sont **ignorés**. En sortant avec le code 2, il peut seulement faire parvenir un message à Claude, une fois l'action déjà faite. Pour bloquer, il faut un Hook synchrone.
- **`PostToolUse` n'annule pas.** L'outil a déjà été exécuté : vous pouvez journaliser, formater, notifier. Pour bloquer, il faut `PreToolUse`. Si un Hook `prompt` sur cet événement répond `ok: false`, par défaut le tour se termine. Avec `continueOnBlock: true`, le motif revient à Claude et le tour continue.
- **Aucun accès au terminal.** Un script ne peut pas écrire directement dans l'interface, et sous Windows `/dev/tty` n'existe pas. Pour un message à l'utilisateur, utilisez `systemMessage` ; pour les notifications, le titre de la fenêtre ou le bell, utilisez `terminalSequence`.
- **Profils shell qui polluent stdout.** Si `~/.bashrc` ou `~/.zshrc` affiche quelque chose même en mode non interactif, ce texte se retrouve devant le JSON et fait échouer le parser. Entourez les `echo` du profil de `if [[ $- == *i* ]]; then ... fi`.

Pour faire continuer Claude, un Hook sur `Stop` doit renvoyer `decision: "block"` avec un `reason`, ou sortir avec le code 2. Il existe aussi `hookSpecificOutput.additionalContext`, un retour qui fait continuer le tour sans apparaître comme une erreur. `continue: true`, en revanche, ne sert à rien : c'est déjà la valeur par défaut.

**Quand NE PAS utiliser un Hook.**

- **Décisions qui demandent du jugement**. Un Hook `command` est déterministe. Pour une question comme « cette modification est-elle une bonne idée ? », il faut un subagent (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) ou un Hook `prompt`.
- **Style et formatage après la modification**. Un linter ordinaire (Prettier, phpcs, eslint) lancé par le pre-commit ou par l'IDE est presque toujours plus facile à comprendre et à corriger qu'un Hook PostToolUse.
- **Workflows que vous n'utiliserez qu'une fois**. Écrire le script, le configurer et le vérifier coûte plus que le bénéfice.

---

> ← [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) | [Sommaire](README.md) | [14. Plugins : des paquets distribuables](14-plugins.md) →
