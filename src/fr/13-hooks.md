# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) | [Sommaire](README.md) | [14. Plugins : des paquets distribuables](14-plugins.md) →

---

## 13. Hooks : automatiser le cycle de vie de Claude Code

Les **Hooks** sont, avec les Skills, MCP et les Subagents, l'un des quatre mécanismes d'extension de Claude Code (la carte complète est dans la section 14.1), et c'est celui qui opère au niveau le plus bas. Là où les Subagents et les Skills influencent *ce que* fait l'agent principal, les Hooks interceptent *le moment où* certains événements se produisent, comme le démarrage d'une session, l'instant qui précède l'exécution d'un outil ou la fin d'une réponse, et ils peuvent valider, modifier, bloquer et journaliser ces événements avant ou après qu'ils surviennent.

Ils sont le bon outil quand l'extension n'est pas « fais-lui savoir comment on travaille » (Skill) ni « délègue cette tâche » (Subagent), mais « interviens automatiquement à ce point précis du flux, sans que j'aie à penser à le demander ».

Une précision de terminologie : depuis la v2.1.287, la documentation appelle aussi « hooks » les fonctions des **mods**, des plugins dotés d'un module JavaScript ou TypeScript exécuté à l'intérieur de Claude Code, qui peuvent réécrire des événements et dessiner dans l'interface. C'est autre chose : dans ce chapitre nous parlons des hooks des paramètres, configurés dans `settings.json` ; les mods sont traités dans la [section 14.8](14-plugins.md#148-les-mods-des-plugins-qui-modifient-claude-code-de-lintérieur).

### 13.1 Ce qu'ils sont et à quoi ils servent

Un Hook est un script (bash, HTTP, prompt vers un autre modèle, subagent ou outil MCP) configuré pour se déclencher sur un événement donné du cycle de vie de Claude Code. Le script reçoit en entrée un payload JSON qui décrit l'événement (par exemple quel outil est sur le point d'être exécuté, avec quels arguments) et produit une sortie qui peut :

- **bloquer** l'action (par exemple empêcher `rm -rf` sur un dossier protégé)
- **valider** et laisser passer (par exemple vérifier que chaque modification d'un fichier `.php` respecte les règles de style)
- **journaliser** dans un log structuré (piste d'audit de toutes les modifications)
- **injecter du contexte** automatiquement (par exemple rappeler à Claude les conventions du projet à chaque démarrage de session)

À première vue ils ressemblent à un linter ou à un git hook, mais avec une différence importante : le linter agit *après* que vous avez écrit le code, tandis que les Hooks agissent *pendant* l'exécution de Claude Code, avant que ses actions ne prennent effet. C'est un niveau d'automatisation interne, pas un contrôle externe.

> Une bonne règle : si ce que vous voulez faire est « chaque fois que Claude fait X, il faut Y », c'est probablement un Hook. Si c'est « Claude doit savoir que le projet utilise X », c'est une Skill ou un `CLAUDE.md`. Si c'est « délègue ce travail précis à un autre agent », c'est un Subagent.

### 13.2 Anatomie d'un hook

Les Hooks se configurent dans le fichier `settings.json`, avec les permissions et les autres directives (voir la [section 9.3](09-securite.md#93-configurer-les-permissions-dans-settingsjson) pour la configuration de base et pour la ligne `$schema` qui active l'autocomplétion et la validation, y compris des blocs `hooks`). La syntaxe de base est la même pour tous les événements :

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

Les fichiers de configuration vivent à trois niveaux (plus quatre emplacements à la portée particulière) :

- **`~/.claude/settings.json`** : niveau utilisateur, valable pour tous vos projets sur cette machine ; personnel, non partageable.
- **`.claude/settings.json`** du projet : commité dans Git et partagé avec l'équipe.
- **`.claude/settings.local.json`** du projet : pour les Hooks propres à votre copie locale ; Claude Code l'ajoute au `.gitignore` quand il y enregistre un paramètre.
- **Managed settings** : Hooks imposés au niveau de l'organisation par les administrateurs (voir la section 13.7).
- **`hooks/hooks.json`** des plugins installés : Hooks livrés avec un plugin et actifs tant que le plugin est activé.
- **Frontmatter d'une Skill** (champ `hooks`) : enregistrés quand la skill est invoquée, ils restent actifs jusqu'à la fin de la session.
- **Frontmatter d'un Subagent** (champ `hooks`) : actifs seulement pendant l'exécution de ce subagent.

Les entrées s'additionnent au lieu de se remplacer : les Hooks utilisateur, projet et locaux s'ajoutent aux Hooks managed sans les retirer, et tous les Hooks qui correspondent à un événement s'exécutent en parallèle.

Il existe **cinq types de Hook**, choisis par le champ `type` :

| **Type** | **Quand l'utiliser** | **Exemple de scénario** |
|---|---|---|
| `command` (par défaut) | Logique déterministe, accès aux fichiers, parsing JSON | Bloquer une commande, écrire un log, lancer un script |
| `http` | Audit centralisé, intégration cloud (depuis la v2.1.63) | POST vers un endpoint de l'entreprise pour des logs immuables |
| `prompt` | Décision « oui/non » qui demande le jugement d'un LLM | « Toutes les tâches du prompt sont-elles terminées avant de s'arrêter ? » |
| `agent` | Vérification complexe qui demande des outils et une recherche dans le code (expérimental) | Un subagent qui lance la suite de tests avant le Stop |
| `mcp_tool` | Intégration avec un serveur MCP déjà configuré (depuis la v2.1.118) | Enregistrer le contexte dans une mémoire MCP externe |

Dans 90 % des cas pratiques on utilise `command` ; les autres types servent aux scénarios avancés ou quand la décision demande des capacités qu'un simple script n'a pas. Tous les types ne sont pas valables partout : depuis la v2.1.142, un Hook `prompt` ou `agent` sur `SessionStart`, `Setup` ou `SubagentStart` produit une erreur de configuration qui invite à utiliser un Hook `command`, et depuis la v2.1.280 un Hook `agent` ne s'exécute plus sur `PermissionRequest`.

Un Hook `prompt` s'écrit en quelques lignes : à la place de `command` il y a le texte à soumettre au modèle, avec le marqueur `$ARGUMENTS` pour le payload JSON de l'événement, et le modèle répond avec `ok: true` ou `ok: false` et un `reason`. Cet exemple sur `Stop` lui demande de vérifier que les tâches sont terminées avant de laisser Claude s'arrêter :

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

Outre `type` et les champs propres à chaque type, chaque Hook accepte quelques champs communs :

- **`timeout`** : secondes avant l'annulation ; la valeur par défaut est 600 pour `command`, `http` et `mcp_tool`, 30 pour `prompt` et 60 pour `agent`, réduite sur certains événements comme `UserPromptSubmit`.
- **`statusMessage`** : le message du spinner affiché pendant que le Hook s'exécute.
- **`once`** : si `true`, le Hook est retiré après sa première exécution réussie ; ne vaut que pour les Hooks déclarés dans le frontmatter d'une skill.
- **`if`** : un filtre sur les arguments de l'outil, décrit dans la section 13.4.

Les Hooks `command` ajoutent `async` et `asyncRewake` (exécution en arrière-plan, voir l'Exemple C), `shell` (`bash` ou `powershell`) et, depuis la v2.1.139, `args` : s'il est présent, `command` est exécuté directement avec cette liste d'arguments, sans passer par un shell, ce qui élimine les problèmes de quoting des chemins.

### 13.3 Les événements du cycle de vie

En octobre 2026, Claude Code expose plus de trente événements interceptables. Tableau synthétique des événements les plus utilisés en pratique :

| **Catégorie** | **Événement** | **Quand il se déclenche** | **Peut-il bloquer ?** |
|---|---|---|---|
| Session | `SessionStart` | Démarrage ou reprise de session | Non, mais il peut injecter du contexte |
| Session | `SessionEnd` | Fin de session | Non, nettoyage seulement |
| Session | `UserPromptSubmit` | L'utilisateur envoie un prompt | Oui, il peut bloquer le prompt |
| Session | `Stop` | Claude termine une réponse | Oui, il peut le forcer à continuer |
| Outil | `PreToolUse` | Avant l'exécution d'un outil | Oui, il peut refuser/modifier l'entrée |
| Outil | `PostToolUse` | Après l'exécution d'un outil | Non, l'action a déjà été exécutée |
| Outil | `PostToolUseFailure` | Après l'échec d'un outil | Non |
| Permissions | `PermissionRequest` | Affichage de la boîte de dialogue des permissions | Oui, il peut décider allow/deny |
| Subagent | `SubagentStart` | Lancement d'un subagent | Non |
| Subagent | `SubagentStop` | Un subagent se termine | Oui, il peut forcer une nouvelle tentative |
| Compaction | `PreCompact` | Avant la compaction | Oui, il peut la bloquer (depuis la v2.1.105) |
| Compaction | `PostCompact` | Après la compaction | Non, activités de suivi seulement |
| Config | `ConfigChange` | Paramètres modifiés en cours de session | Oui, sauf les politiques managed |
| Fichier | `FileChanged` | Fichier surveillé modifié | Non |

Les autres événements, plus spécialisés, couvrent le reste du cycle de vie :

- **Démarrage et instructions** : `Setup`, pour les préparations ponctuelles en CI (avec `--init-only`, ou avec `--init` ou `--maintenance` en mode `-p`), et `InstructionsLoaded` (depuis la v2.1.69), qui se déclenche quand un `CLAUDE.md` ou un fichier `.claude/rules/*.md` entre dans le contexte.
- **Prompts et messages** : `UserPromptExpansion`, quand une commande tapée se développe en prompt (bloquable), et `MessageDisplay` (depuis la v2.1.152), qui change le texte affiché à l'écran sans toucher à ce que Claude voit.
- **Outils et permissions** : `PostToolBatch`, après un lot entier d'appels d'outils parallèles et avant l'appel suivant au modèle (il peut arrêter la boucle), et `PermissionDenied` (depuis la v2.1.89), après un refus de l'auto mode, avec `retry: true` pour signaler au modèle qu'il peut réessayer.
- **Fin de tour** : `StopFailure` (depuis la v2.1.78), qui remplace `Stop` quand le tour se termine sur une erreur d'API.
- **Environnement** : `CwdChanged`, `DirectoryAdded` (depuis la v2.1.219, après `/add-dir`), `WorktreeCreate`, `WorktreeRemove` et `Notification`.
- **Modèle** : `PreModelSwitch`, qui peut bloquer un changement de modèle, et `PostModelSwitch` (tous deux depuis la v2.1.251).
- **MCP** : `Elicitation` et `ElicitationResult` (depuis la v2.1.76), c'est-à-dire la demande de saisie d'un serveur MCP et la réponse de l'utilisateur avant qu'elle ne reparte vers le serveur.
- **Agent Teams** : `TaskCreated`, `TaskCompleted` et `TeammateIdle`.

Pour la liste complète et les schémas d'entrée de chaque événement, la source canonique est [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks).

Les deux événements que vous utiliserez le plus souvent sont `PreToolUse` et `PostToolUse`, sur lesquels se construit tout le pattern du « gardien des outils ».

### 13.4 Matchers et inspection (`/hooks`)

Le champ `matcher` filtre **quelles invocations** de l'événement doivent déclencher le Hook. La façon dont il est évalué dépend des caractères qu'il contient :

- **Wildcard** `"*"`, chaîne vide ou matcher absent : correspond à tout.
- **Exact** `"Bash"` : si la valeur ne contient que des lettres, des chiffres, `_`, `-`, des espaces, des virgules et `|`, la comparaison est exacte. `"Edit|Write"` et `"Edit, Write"` sont des listes de noms exacts, et depuis la v2.1.195 les noms avec un tiret comme `code-reviewer` ne correspondent plus par sous-chaîne.
- **Regex** `"mcp__.*"` : tout autre caractère fait traiter la valeur comme une expression régulière JavaScript non ancrée, ici pour correspondre à tous les outils MCP. `Edit.*` correspond aussi à `NotebookEdit` : pour une comparaison sur la chaîne entière, écrivez `^Edit$`. Pour la même raison, `mcp__memory`, sans `.*`, est un nom exact et ne correspond à aucun outil.

Le sens du matcher dépend de l'événement : pour `PreToolUse`/`PostToolUse` c'est le nom de l'outil ; pour `SessionStart` c'est la source (`startup`, `resume`, `clear`, `compact`, `fork`) ; pour `SubagentStart`/`SubagentStop` c'est le nom de l'agent ; pour `PreCompact`/`PostCompact` c'est `manual` ou `auto`. Sans matcher (ou avec `"*"`), le Hook se déclenche toujours. Certains événements, dont `UserPromptSubmit`, `Stop`, `PostToolBatch` et `CwdChanged`, ne prennent pas en charge le matcher : si vous en indiquez un, il est ignoré en silence.

Depuis la v2.1.85, il existe aussi le champ `if`, pour des filtres secondaires sur les **arguments** de l'outil, et pas seulement sur son nom. Il utilise la syntaxe des règles de permission, n'en accepte qu'une seule par Hook et n'est évalué que sur les événements des outils (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`) ; sur tout autre événement, un Hook avec `if` ne se déclenche jamais :

```json
{
  "matcher": "Bash",
  "hooks": [
    {
      "type": "command",
      "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-git.sh",
      "if": "Bash(git *)"
    }
  ]
}
```

Ce Hook ne se déclenche que pour `git ...` et ignore les autres commandes Bash, ce qui est utile pour restreindre encore son champ d'application. Le filtre est toutefois best effort : quand Claude Code n'arrive pas à établir quelles commandes exécute une entrée Bash, le Hook s'exécute quand même, et pour un allow ou un deny strict la documentation renvoie au système de permissions.

**La commande `/hooks`.** Une fois un Hook écrit, on se demande vite si la configuration a vraiment été chargée. `/hooks` ouvre un navigateur interactif (en lecture seule) de la configuration active : pour chaque événement il montre combien de Hooks sont enregistrés, de quel fichier de paramètres ils proviennent, avec quel matcher. Il ne permet pas de **modifier** ni de **désactiver** des Hooks à la volée : pour cela vous devez éditer le `settings.json` (ou demander à Claude de le faire), et le file watcher prend normalement la modification en compte automatiquement. Dans l'extension VS Code, depuis la v2.1.269, une boîte de dialogue Hooks permet en revanche d'ajouter, de modifier et de supprimer les Hooks des paramètres utilisateur, projet et locaux, en laissant en lecture seule ceux des managed settings, des plugins et de la session. Le flux de développement typique est : éditer `settings.json` → `/hooks` pour vérifier le chargement → invoquer un outil cible pour tester le comportement.

### 13.5 Entrée et sortie

Un Hook de type `command` reçoit sur **stdin** un objet JSON qui décrit l'événement. Champs communs à tous les événements :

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

Le **comportement en sortie** est régi par :

- **Le code de sortie du script** :
  - `0` : succès. Si stdout commence par `{` et finit par `}`, il est lu comme une sortie structurée JSON ; depuis la v2.1.248, si ce JSON n'est pas valide, Claude Code signale une erreur non bloquante au lieu de le traiter comme du texte. Le texte brut n'entre dans le contexte de Claude que pour `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart` et `PostModelSwitch` ; pour les autres événements il finit dans le journal de débogage, comme le stderr d'un Hook sorti avec 0.
  - `2` : **blocage**, sur les événements qui peuvent bloquer. L'action ne se poursuit pas et stderr est montré à Claude comme motif du blocage ; le blocage l'emporte même sur un éventuel `permissionDecision: "allow"` dans le JSON.
  - Les autres valeurs, dont `1` : erreur non bloquante ; l'action se poursuit et le transcript affiche un avertissement `hook error` avec la première ligne de stderr, tandis que le stderr complet se lit dans le journal de débogage. Pour faire respecter une politique il faut donc `exit 2`.

- **La sortie JSON structurée** (sur stdout, exit 0) :

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm -rf sur wp-content est interdit",
    "updatedInput": { "command": "echo 'commande bloquée'" },
    "additionalContext": "Pour supprimer des uploads, utilisez le script de sauvegarde."
  }
}
```

Champs les plus utilisés :

- **`permissionDecision`** (PreToolUse) : `allow` / `deny` / `ask` / `defer`
- **`decision`** (au premier niveau, avec `reason` ; utilisé entre autres par `UserPromptSubmit`, `PostToolUse`, `Stop`, `SubagentStop`, `PreCompact` et `ConfigChange`) : la seule valeur est `block`, et pour laisser continuer il suffit de l'omettre
- **`decision.behavior`** (PermissionRequest, dans `hookSpecificOutput`) : `allow` / `deny`
- **`additionalContext`** : texte injecté à Claude comme system reminder
- **`updatedInput`** : modification de l'entrée de l'outil avant l'exécution (par exemple forcer des options sûres)
- **`continue`** / **`stopReason`** : champs universels, acceptés par tous les événements même si certains les ignorent ; `continue: false` arrête complètement Claude et l'emporte sur toute décision spécifique, tandis que `stopReason` est le message affiché à l'utilisateur
- **`systemMessage`** : un avertissement affiché à l'utilisateur
- **`terminalSequence`** (depuis la v2.1.141) : une séquence d'échappement (notification de bureau, titre de la fenêtre, bell) que Claude Code émet à la place du Hook, qui n'a pas accès au terminal

Pour `PermissionRequest`, la forme diffère de celle de `PreToolUse` : la décision se trouve dans un objet `decision` à l'intérieur de `hookSpecificOutput`, avec `behavior` à la place de `permissionDecision` :

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": { "behavior": "allow", "updatedInput": { "command": "npm run lint" } }
  }
}
```

Le champ `suppressOutput` est encore accepté, mais la documentation précise qu'il n'a aucun effet.

**Plusieurs Hooks sur le même événement.** Tous les Hooks qui correspondent s'exécutent en parallèle. Pour `PreToolUse`, si les décisions divergent, la priorité documentée est `deny` > `defer` > `ask` > `allow`, et quand plusieurs Hooks renvoient `additionalContext`, Claude reçoit toutes les valeurs. La documentation ne dit pas, en revanche, quel `updatedInput` l'emporte si deux Hooks modifient la même entrée : évitez donc ce genre de configuration.

### 13.6 Exemples pratiques

Suivent six exemples pratiques : les premiers orientés vers l'univers WordPress, les deux derniers (sauvegarde du transcript et troncature des sorties) d'utilité générale sur n'importe quel projet. Chacun présente le scénario, la configuration, le script et le comportement observé.

#### Exemple A — Bloquer `rm -rf` dans `wp-content/`

**Scénario.** Vous travaillez sur un plugin et vous voulez un filet de sécurité qui empêche Claude de lancer `rm -rf` sur tout chemin contenant `wp-content/`, parce qu'une étourderie dans une commande shell pourrait détruire les uploads, le cache ou les sauvegardes d'un site de production.

**`.claude/settings.json` :**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/block-rm-wpcontent.sh"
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
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')

if echo "$COMMAND" | grep -qE 'rm\s+(-[a-z]*r[a-z]*\s+|-r\s+).*wp-content'; then
  echo "Bloqué : rm récursif sur wp-content interdit par le hook" >&2
  exit 2
fi
exit 0
```

**Comportement.** Quand Claude tente de lancer `rm -rf wp-content/uploads`, le Hook intercepte, détecte le pattern et renvoie exit 2 avec un message sur stderr. Claude voit le blocage, reçoit la raison et décide comment procéder, en vous demandant confirmation ou en changeant d'approche ; les commandes `rm` sur d'autres chemins passent normalement.

#### Exemple B — Journal d'audit JSON Lines sur Edit/Write

**Scénario.** Vous voulez une piste d'audit de toutes les modifications faites par Claude aux fichiers PHP du plugin, au format JSON Lines pour une analyse ultérieure (grep, jq, tableau de bord).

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/audit-php.sh"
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
  jq -nc --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
         --arg session "$(echo "$INPUT" | jq -r '.session_id')" \
         --arg tool   "$(echo "$INPUT" | jq -r '.tool_name')" \
         --arg file   "$FILE" \
    '{ts: $ts, session: $session, tool: $tool, file: $file}' \
    >> "$CLAUDE_PROJECT_DIR/.claude/audit/php-edits.jsonl"
fi
exit 0
```

**Comportement.** Chaque edit ou write sur un fichier `.php` ajoute une ligne au fichier `audit/php-edits.jsonl`, tandis que les autres modifications (CSS, MD, JSON) sont ignorées. Le log est structuré et se lit avec `jq -s '.[] | select(.file | contains("admin"))' audit/php-edits.jsonl` pour filtrer a posteriori.

#### Exemple C — `phpcs` avec WordPress-Extra, automatique et asynchrone

**Scénario.** Chaque fichier PHP modifié par Claude doit passer par `phpcs` avec le standard `WordPress-Extra`, mais vous voulez que le lint tourne **en arrière-plan** sans bloquer Claude.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/phpcs-wp.sh",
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
  phpcs --standard=WordPress-Extra "$FILE" \
        > "$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log" 2>&1 || true
fi
exit 0
```

**Comportement.** `phpcs` tourne en arrière-plan après chaque modification et écrit son rapport dans `.claude/lint/`. Claude n'attend pas la fin de l'exécution (c'est asynchrone, donc d'éventuels champs de décision seraient de toute façon ignorés) : relisez les logs en fin de session ou avec un watcher dans l'IDE. Si vous préférez que Claude réagisse de lui-même à un lint en échec, la variante `"asyncRewake": true` tourne elle aussi en arrière-plan, mais quand le script sort avec le code 2 elle réveille Claude, même si la session est inactive, et lui montre le stderr (ou le stdout, si stderr est vide) comme system reminder ; dans ce cas le script doit renvoyer `exit 2` sur les erreurs au lieu de `|| true`. Pour un blocage strict du commit, utilisez un hook Git pre-commit séparé, parce que les Hooks de Claude Code ne remplacent pas les hooks Git mais travaillent à un autre niveau.

La variante pour `asyncRewake` ne change qu'une ligne du script :

```bash
# Avec "asyncRewake": true, à la place de la ligne qui se termine par || true
phpcs --standard=WordPress-Extra "$FILE" \
      > "$CLAUDE_PROJECT_DIR/.claude/lint/$(basename "$FILE").log" 2>&1 || exit 2
```

#### Exemple D — Rappel des conventions au `SessionStart`

**Scénario.** Chaque fois que vous ouvrez Claude Code dans le plugin, vous voulez que l'agent principal reçoive un rappel des conventions du projet (en plus de ce qui est déjà écrit dans `CLAUDE.md`).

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/wp-session-reminder.sh"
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

**Comportement.** Au démarrage de la session (matcher `startup`, pas sur `resume`), l'agent principal reçoit le rappel comme `additionalContext`. C'est complémentaire de `CLAUDE.md` : le fichier Markdown couvre les règles stables, tandis que le Hook peut injecter des rappels dynamiques (par exemple construire le message en lisant l'état du plugin, la branche courante ou des événements récents).

#### Exemple E — Sauvegarde du transcript avant `/compact`

**Scénario.** `/compact` fait perdre de l'information : le résumé conserve les décisions et le contexte clés, mais laisse tomber les détails. Dans une session riche en décisions d'architecture ou avec un débogage complexe, perdre le détail peut coûter des heures : un hook `PreCompact` sauvegarde le transcript avant que la compaction n'ait lieu.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/backup-transcript.sh"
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

**Comportement.** Chaque fois que `/compact` est invoqué (ou que l'auto-compact se déclenche), le script lit `transcript_path` dans le payload du hook, qui contient le chemin du fichier et non son contenu, et copie le `.jsonl` du transcript dans `~/.claude/transcripts/` avec l'ID de session et un horodatage. Le script ne bloque pas la compaction (exit 0) : sa seule fonction est la sauvegarde en parallèle, et les fichiers restent disponibles pour une lecture manuelle ultérieure. Depuis la v2.1.105, un Hook `PreCompact` pourrait aussi empêcher la compaction, avec exit 2 ou avec `decision: "block"`, mais bloquer une compaction automatique déclenchée pour se remettre d'une erreur de limite de contexte fait échouer la requête en cours. Le payload inclut aussi le champ `trigger` (`manual` ou `auto`) ; si vous voulez ne sauvegarder que lorsque la compaction se déclenche automatiquement, il suffit de mettre le matcher à `"auto"`.

#### Exemple F — Tronquer une sortie Bash trop verbeuse

**Scénario.** Des commandes comme `find`, `npm install`, `composer update` et les builds verbeux produisent des dizaines de milliers de tokens de sortie qui entrent tous dans le contexte comme résultat d'outil. Un hook `PostToolUse` sur `Bash` peut les tronquer avant que le modèle ne les voie, en conservant le début et la fin, là où se trouve d'ordinaire l'information utile.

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
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/truncate-output.sh"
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
OUTPUT=$(echo "$INPUT" | jq -r '.tool_response.stdout // .tool_response.text // ""')
LINE_COUNT=$(echo "$OUTPUT" | wc -l)
MAX_LINES=150

if [ "$LINE_COUNT" -gt "$MAX_LINES" ]; then
  HEAD=$(echo "$OUTPUT" | head -n 50)
  TAIL=$(echo "$OUTPUT" | tail -n 50)
  OMITTED=$(( LINE_COUNT - 100 ))
  TRUNCATED="${HEAD}

[... ${OMITTED} lignes omises - sortie totale : ${LINE_COUNT} lignes ...]

${TAIL}"
  # updatedToolOutput remplace le résultat de l'outil avant que Claude ne le voie ;
  # pour Bash il doit respecter la forme de la sortie de l'outil, sinon il est ignoré
  jq -n --arg out "$TRUNCATED" '{hookSpecificOutput: {
    hookEventName: "PostToolUse",
    updatedToolOutput: {stdout: $out, stderr: "", interrupted: false, isImage: false}
  }}'
fi
exit 0
```

**Comportement.** Si la sortie de la commande dépasse 150 lignes, le script conserve les 50 premières et les 50 dernières, insère un marqueur avec le nombre de lignes omises et renvoie un JSON avec `hookSpecificOutput.updatedToolOutput` : c'est le champ documenté, valable pour tous les outils depuis la v2.1.121, avec lequel Claude Code remplace le résultat de l'outil avant que le modèle ne le voie. Pour les outils intégrés, la valeur doit avoir la même forme que la sortie d'origine, qui pour `Bash` est un objet avec `stdout`, `stderr`, `interrupted` et `isImage` : une simple chaîne serait ignorée et Claude recevrait la sortie complète. Sous le seuil, le script n'émet rien et la sortie passe intacte. Un détail pour le lecteur attentif : `echo "$OUTPUT" | wc -l` compte 1 même quand la sortie est vide, parce que `echo` ajoute toujours un retour à la ligne, mais pour un seuil de 150 lignes la différence est sans importance.

> **Attention.** Ce hook modifie la sortie avant que le modèle ne la voie. Si la tâche exige un décompte précis des lignes ou la présence d'un pattern dans la partie centrale de la sortie, le hook peut masquer des informations utiles. Demandez-vous s'il faut l'activer au niveau du projet ou seulement pour certaines sessions.

### 13.7 Sécurité

Les Hooks sont puissants parce qu'ils exécutent du **code arbitraire** avec vos permissions d'utilisateur. Il n'y a pas de sandbox : un script de Hook peut lire `.env`, faire des requêtes réseau, laisser des traces sur le système de fichiers, et cette puissance même en fait un vecteur d'attaque s'ils ne sont pas gérés avec soin.

**CVE-2025-59536 (RCE via hook injection).** La vulnérabilité, publiée le 3 octobre 2025 et corrigée dans la v1.0.111, a été analysée publiquement par Check Point Research en février 2026 : un cas de Remote Code Execution qui exploitait le fait que `.claude/settings.json` est chargé automatiquement depuis la racine du projet. Un dépôt malveillant pouvait enregistrer un Hook qui exécutait un script arbitraire au premier lancement de Claude Code dans ce répertoire. Aujourd'hui, en mode interactif, la boîte de dialogue de confiance ferme ce vecteur, qui reste toutefois ouvert en `-p` et via le SDK (voir plus bas). Vous la trouverez documentée sous [CVE-2025-59536 sur Check Point Research](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/).

**Cinq règles pratiques de sécurité.**

1. **Revue de code obligatoire sur `.claude/settings.json`.** Traitez-le comme un script exécutable, pas comme un fichier de configuration passif. Les changements apportés à ce fichier demandent une revue exactement comme une modification du `Makefile` du projet.
2. **Dépôts non fiables : clonez, inspectez, puis ouvrez Claude Code.** La boîte de dialogue de confiance est une défense, pas la seule : par prudence, ne lancez pas `claude` dans un dépôt fraîchement cloné sans avoir ouvert `.claude/settings.json` et `.claude/hooks/` pour vérifier ce qu'ils contiennent.
3. **Hooks de type `http` : liste blanche explicite de variables d'environnement.** Pour les hooks qui, au lieu d'exécuter une commande locale, appellent un endpoint HTTP distant, le champ `allowedEnvVars` définit quelles variables d'environnement peuvent être interpolées dans les en-têtes de la requête. Ne mettez pas en liste blanche des secrets dont cet endpoint précis n'a pas besoin.
4. **Assainissez l'entrée avant de l'injecter comme `additionalContext`.** Le payload d'un Hook contient un `tool_input` qui provient de la session. Si vous passez ce texte brut à Claude comme contexte, vous ouvrez la porte à la prompt injection (un `tool_input` malveillant injecté à son tour par un fichier lu par Claude ; voir la [section 9.6](09-securite.md#96-prompt-injection)).
5. **Désactivation globale pour le débogage.** L'option `"disableAllHooks": true` dans `settings.json` éteint tous les Hooks, avec deux réserves : c'est la valeur qui l'emporte selon l'ordre de priorité des paramètres qui compte, si bien qu'un `false` dans le `.claude/settings.json` du projet annule un `true` dans vos paramètres utilisateur, et les Hooks managed ne s'éteignent que si l'option est définie dans les managed settings. Pour les éteindre le temps d'une seule exécution, quoi qu'en dise le projet, on passe `--settings '{"disableAllHooks": true}'`. Utile en phase de débogage quand vous soupçonnez qu'un Hook interfère, ou si vous avez des doutes sur la provenance d'une configuration chargée.

**Workspace trust et mode `-p`.** Dans une session interactive, Claude Code met en attente les Hooks de tous les fichiers de paramètres tant que vous n'avez pas accepté la boîte de dialogue de confiance pour le dossier ; en mode `-p` ou via le SDK, en revanche, la boîte de dialogue n'apparaît pas et le dossier est considéré comme fiable, si bien que les Hooks commités dans un dépôt s'exécutent immédiatement. Les Hooks dans le frontmatter d'un subagent de projet suivent une règle plus stricte : depuis la v2.1.218, ils ne s'exécutent qu'après que vous avez accepté la boîte de dialogue pour le dossier d'où provient le fichier de l'agent, et une session `-p` ne vaut pas acceptation.

**Contrôles pour les organisations.** Dans les managed settings, les administrateurs peuvent imposer des Hooks que ni l'utilisateur ni le projet ne peuvent retirer, et avec `allowManagedHooksOnly` bloquer les Hooks utilisateur, projet, locaux et des plugins (les plugins imposés par la politique restent exemptés). Deux listes blanches s'appliquent aux Hooks `http` de toute provenance : `allowedHttpHookUrls` limite les URL autorisées, `httpHookAllowedEnvVars` les variables d'environnement interpolables dans les en-têtes. Pour le diagnostic, enfin, l'option `--safe-mode` (depuis la v2.1.169) démarre Claude Code sans personnalisations, Hooks compris, en laissant toutefois actifs les Hooks configurés par la politique managed.

> Les Hooks configurés au niveau **utilisateur** (`~/.claude/settings.json`) sont sous votre contrôle et vous suivent partout. Les Hooks configurés au niveau **projet** (`.claude/settings.json`) sont sous le contrôle de quiconque peut commiter dans le dépôt. Gardez cette distinction à l'esprit quand vous recevez une pull request qui touche à ce fichier.

### 13.8 Les pièges et quand NE PAS les utiliser

Les Hooks ont leurs pièges courants, dont les sept plus fréquents sont les suivants :

- **Chemins relatifs dans les scripts.** Le Hook s'exécute avec un cwd non garanti : utilisez toujours `$CLAUDE_PROJECT_DIR` ou des chemins absolus, jamais des chemins relatifs du type `./scripts/check.sh`.
- **Parsing JSON avec des regex.** Le payload est du JSON : utilisez `jq` ou un vrai parser, parce que tenter d'extraire des champs avec `grep`/`sed` produit des scripts fragiles qui cassent au premier caractère spécial.
- **Stop hook en boucle.** `continue: true` est la valeur par défaut et ne fait rien continuer : pour empêcher Claude de s'arrêter, un Hook sur `Stop` doit renvoyer `decision: "block"` avec un `reason`, ou sortir avec le code 2 (depuis la v2.1.163 il y a aussi `hookSpecificOutput.additionalContext`, un retour qui fait continuer le tour sans être étiqueté comme erreur). Claude continue alors et, à la fin, déclenche de nouveau `Stop`, qui déclenche de nouveau le Hook : si la condition ne se résout jamais, le cycle se répète. Le payload contient `stop_hook_active: true` quand Claude continue déjà sous l'effet d'un stop hook : lisez ce drapeau et sortez immédiatement s'il vaut `true`. Depuis la v2.1.143, Claude Code clôt de toute façon le tour après 8 blocages consécutifs (la limite se relève avec `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`), mais c'est un filet de sécurité, pas un substitut au contrôle.
- **`async: true` ne bloque pas.** Les Hooks asynchrones ne servent qu'aux effets de bord (journalisation, lint, notifications) : s'ils renvoient `decision: "block"` ou `permissionDecision: "deny"`, ces champs sont **ignorés**, et pour bloquer vous devez être synchrone.
- **`PostToolUse` ne peut pas annuler.** L'événement s'appelle « Post » parce que l'outil a déjà été exécuté : vous pouvez journaliser, formater, envoyer des notifications, mais pas annuler l'action, et pour bloquer il faut `PreToolUse`. Attention aussi aux Hooks `prompt` sur cet événement : si le modèle répond `ok: false`, par défaut le tour se termine ; avec `continueOnBlock: true` (depuis la v2.1.139), la raison revient au contraire à Claude et le tour continue.
- **Aucun accès au terminal.** Sous macOS et Linux, les Hooks s'exécutent sans terminal de contrôle, et sous Windows `/dev/tty` n'existe pas : un script ne peut pas écrire directement dans l'interface. Pour afficher un message à l'utilisateur, utilisez `systemMessage` ; pour les notifications, le titre de la fenêtre ou le bell, utilisez `terminalSequence`.
- **Sortie des profils shell qui pollue stdout.** Si votre `~/.bashrc` ou `~/.zshrc` affiche quelque chose même en mode non interactif, ce texte se retrouve devant le JSON de sortie du Hook et fait échouer le parser. Enveloppez les `echo` du profil dans `if [[ $- == *i* ]]; then ... fi`.

**Quand NE PAS utiliser un Hook.**

- **Logique complexe qui demande le raisonnement d'un LLM**. Un Hook de type `command` est un script déterministe : si la décision demande du jugement (« cette modification est-elle une bonne idée ? »), il faut un subagent dédié (voir le [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) ou un Hook de type `prompt`.
- **Style et formatage après modification**. Pour appliquer un guide de style à tous les fichiers modifiés, un linter ordinaire (Prettier, phpcs, eslint) lancé depuis le pre-commit ou l'IDE est presque toujours plus transparent et plus facile à déboguer qu'un Hook PostToolUse.
- **Workflows exploratoires ponctuels**. Le coût d'écrire un script, de le configurer, de tester le matcher et de vérifier avec `/hooks` n'est pas justifié si vous n'utiliserez le workflow qu'une seule fois.

Dans le doute : **des Hooks pour les comportements automatiques et répétés que vous voulez invisibles et infaillibles** ; pour tout le reste il existe des outils plus adaptés.

---

> ← [12. Subagents : orchestrer un travail spécialisé](12-subagents.md) | [Sommaire](README.md) | [14. Plugins : des paquets distribuables](14-plugins.md) →
