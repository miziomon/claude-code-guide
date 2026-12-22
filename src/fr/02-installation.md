# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. Qu'est-ce que Claude Code](01-claude-code.md) | [Sommaire](README.md) | [3. Le premier projet de bout en bout](03-premier-projet.md) →

---

## 2. Installation et configuration

### 2.1 Abonnements compatibles

Claude Code **n'est pas inclus dans l'offre gratuite** : il faut un abonnement Pro, Max, Ultra, Team ou Enterprise, ou bien un compte Claude Console avec facturation à l'usage. À la place d'un compte Anthropic, une organisation peut faire passer Claude Code par un fournisseur cloud : Amazon Bedrock, Agent Platform de Google Cloud, Microsoft Foundry ou Claude Platform on AWS. Dans ce cas, pas de connexion depuis le navigateur : on définit les variables d'environnement du fournisseur et la facturation suit le contrat cloud.

Le tableau résume les abonnements, avec les prix en dollars relevés sur claude.com/pricing au 30 octobre 2026 (hors taxes ; entre parenthèses, le prix mensuel avec facturation annuelle) :

| Abonnement | Coût (indicatif) | Indiqué pour |
|-------|-------------------|--------------|
| **Claude Pro** | 20 $/mois (17 $) | Usage individuel modéré, développeurs freelance |
| **Claude Max** | 100 $/mois | Usage intensif (5x Pro toutes les 5 heures et chaque semaine), accès étendu à Opus |
| **Claude Ultra** | 200 $/mois | Workflows quasi autonomes, sessions multi-agents (10x Pro par semaine, sans la limite des 5 heures) |
| **Team** | Siège Standard 25 $ (20 $), Premium 125 $ (100 $) | Équipes de 2 à 150 personnes, administration centralisée |
| **Enterprise** | 20 $/siège (annuel) plus l'usage aux tarifs API | Organisations avec des exigences de conformité |
| **API (Claude Console)** | Paiement au token | CI/CD, automatisations, usage occasionnel |

> **Crédits API inclus** : depuis le 7 octobre 2026, Max inclut 100 dollars par mois de crédits API, Ultra 200 et Team jusqu'à 500 partagés entre les sièges ; ils se dépensent sur l'API et l'Agent SDK avec une clé de la Console reliée à l'abonnement, tandis que l'usage avec la connexion de l'abonnement continue d'être décompté des limites de celui-ci.

> **Remarque** : le prix au token de l'API dépend du modèle. Au 30 octobre 2026, on va de 0,10 $/0,50 $ par million de tokens (entrée/sortie) pour Haiku 5.5 (jusqu'à 100K tokens de prompt) à 2 $/10 $ pour Sonnet 5.5, 4 $/20 $ pour Opus 5.5, et jusqu'à 10 $/50 $ pour Fable 5.1 ; la chronologie avec les prix de chaque modèle se trouve dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude) et les fiches détaillées dans l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles) (données indicatives, à vérifier systématiquement sur le site d'Anthropic).

### 2.2 Configuration requise

- **macOS** : 13.0 (Ventura) ou supérieur
- **Linux** : Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows** : Windows 10 (1809+), Windows 11 ou Windows Server 2019+, en natif ou via WSL2 (recommandé) ; Git for Windows est facultatif
- **Matériel** : au moins 4 Go de RAM, processeur x64 ou ARM64
- **Shell** : Bash, Zsh, PowerShell ou CMD
- **Connexion internet** : toujours nécessaire (le modèle tourne sur les serveurs d'Anthropic)

La méthode recommandée est le **native installer**, qui a trois avantages :

1. Aucune dépendance à Node.js
2. Mise à jour automatique en arrière-plan
3. Aucun des problèmes de permissions typiques de `npm install -g`

Ce n'est pas la seule voie : Claude Code s'installe aussi avec Homebrew (`brew install --cask claude-code`), avec WinGet (`winget install Anthropic.ClaudeCode`), avec les dépôts signés apt, dnf et apk pour Debian, Fedora, RHEL et Alpine, ou encore via npm (section 2.6). Avec ces méthodes, cependant, la mise à jour reste manuelle : Homebrew, WinGet et les gestionnaires de paquets Linux n'utilisent pas la mise à jour automatique du native installer.

Les sections qui suivent couvrent l'installation sur chaque plateforme.

### 2.3 Installation sur macOS et Linux

Ouvrez le terminal et exécutez :

```bash
# Télécharge et exécute le script d'installation officiel
curl -fsSL https://claude.ai/install.sh | bash
```

**Ce que fait cette commande, étape par étape :**

1. `curl` télécharge le script depuis l'URL d'Anthropic
2. `-fsSL` combine quatre options :
   - `-f` fait échouer curl en cas d'erreur HTTP (évite d'exécuter des pages d'erreur)
   - `-s` mode silencieux (pas de barre de progression)
   - `-S` affiche quand même les erreurs si quelque chose tourne mal
   - `-L` suit les redirections HTTP
3. Le pipe `|` passe le script téléchargé directement à `bash` pour exécution
4. Le script télécharge le binaire adapté à votre plateforme, le place dans `~/.local/bin` et configure la mise à jour automatique

> **Note de sécurité** : exécuter via un pipe des scripts téléchargés depuis internet est une pratique à évaluer. Si vous travaillez dans un contexte enterprise, téléchargez d'abord le script, inspectez-le, puis exécutez-le séparément.

Par défaut, l'installeur suit le canal `latest`, qui reçoit chaque release dès sa publication. Si vous préférez plus de prudence, choisissez le canal `stable`, qui distribue une version datant d'environ une semaine et saute les releases avec des régressions importantes :

```bash
# Installe depuis le canal stable au lieu de latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

Le canal choisi à l'installation devient celui des mises à jour automatiques ; on le change ensuite depuis `/config` ou avec le réglage `autoUpdatesChannel` (`"latest"` ou `"stable"`) dans `settings.json`.

### 2.4 Installation sur Windows

Ouvrez **PowerShell** et exécutez (les privilèges d'administrateur ne sont pas nécessaires) :

```powershell
# Télécharge et exécute le script PowerShell officiel
irm https://claude.ai/install.ps1 | iex
```

**Comment ça fonctionne :**

- `irm` est l'alias de `Invoke-RestMethod` : il télécharge le contenu de l'URL
- `iex` est l'alias de `Invoke-Expression` : il exécute le contenu téléchargé comme script PowerShell

Si vous travaillez dans l'invite de commandes classique (CMD), il existe un installeur dédié :

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Si vous voyez l'erreur** `'irm' is not recognized`, vous êtes dans CMD et non dans PowerShell ; si c'est `The token '&&' is not a valid statement separator` qui apparaît, vous avez lancé la commande pour CMD dans PowerShell. L'invite de PowerShell affiche `PS C:\>`, celle de CMD seulement `C:\>`.

**Git for Windows est facultatif depuis la v2.1.120.** S'il est installé, Claude Code utilise Git Bash pour l'outil Bash et dispose aussi de l'outil PowerShell ; s'il manque, il exécute les commandes shell avec l'outil PowerShell. L'installer reste quand même conseillé, parce que beaucoup d'exemples de ce guide et beaucoup de scripts de projets supposent un shell bash. Si Claude Code ne trouve pas Git Bash, indiquez-lui le chemin dans `settings.json` :

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Installation via WSL2 (recommandée sous Windows)

Pour les projets de type Unix, WSL2 offre un environnement plus propre et plus compatible, et c'est pour cela que je le recommande plutôt que l'installation native de la section 2.4 : vous avez un vrai shell bash, le même outillage (git, make, compilateurs, gestionnaires de versions) qui tournera ensuite en CI, et toute la documentation écrite pour Linux fonctionne sans adaptation. Si vous développez du PHP, du Node ou du Python destinés à des serveurs Linux, travailler dans WSL2 élimine à la racine toute une classe de surprises dues aux différences de plateforme (séparateurs de chemins, fins de ligne, permissions, scripts bash qui n'existent pas sous PowerShell). Il y a aussi un argument de sécurité : la sandbox intégrée de l'outil Bash, qui isole les commandes exécutées par Claude ([section 9.8](09-securite.md#98-sandbox-et-managed-settings)), fonctionne sous WSL2 mais pas sous Windows natif ni sous WSL1.

```powershell
# Installe WSL2 (redémarrage requis)
wsl --install
```

Après le redémarrage, ouvrez Ubuntu (installé par défaut) et utilisez la commande Linux :

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

L'installation et le lancement de `claude` se font dans le terminal WSL, pas depuis PowerShell ni CMD. À la première connexion, il peut arriver que le navigateur Windows n'arrive pas à joindre le serveur de callback local de Claude Code : dans ce cas la page affiche un code, à coller dans le terminal à l'invite `Paste code here if prompted`.

Deux précautions pratiques pour ne pas perdre le bénéfice. La première concerne **l'emplacement des dépôts** : clonez-les dans le système de fichiers Linux (`~/projets/`), pas sous `/mnt/c/`, parce que les E/S à travers le pont entre les deux mondes sont beaucoup plus lentes et que les sessions de Claude Code, qui lisent et écrivent pas mal de fichiers, s'en ressentiraient de façon tangible. La seconde concerne **l'éditeur** : avec l'extension Remote-WSL de VS Code, vous ouvrez les projets directement dans l'environnement Linux et le terminal intégré est déjà le bon shell pour lancer `claude`. Pour être honnête, l'inconvénient de WSL2 est le coût initial d'un second environnement à maintenir (mises à jour, dotfiles, identifiants Git en double) : si votre travail est entièrement natif Windows, l'installation PowerShell de la section 2.4 reste le choix le plus simple.

### 2.6 Installation alternative via npm

Si vous avez des raisons précises d'utiliser npm (par exemple des environnements où npm est le standard) :

```bash
# Le paquet requiert Node.js 22 ou supérieur
npm install -g @anthropic-ai/claude-code
```

Le paquet npm installe le même binaire natif que l'installeur, et la commande `claude` n'utilise pas Node.js à l'exécution : avec une version de Node plus ancienne, npm affiche un avertissement `EBADENGINE`, mais l'installation se termine. Pour mettre à jour, utilisez `npm install -g @anthropic-ai/claude-code@latest` et évitez `npm update -g`, qui respecte la plage de versions de l'installation d'origine et pourrait ne pas vous amener à la dernière release. Pour fixer une version précise, npm n'est pas nécessaire : le native installer l'accepte aussi en argument (`bash -s 2.1.89`, par exemple).

> **N'utilisez pas `sudo`**. Si vous obtenez des erreurs de permissions, la bonne solution est d'utiliser `nvm` (Node Version Manager), qui installe Node dans votre répertoire personnel et évite le problème à la racine.

### 2.7 Vérifier l'installation

Après l'installation, vérifiez que tout fonctionne :

```bash
# Vérifie la version installée
claude --version

# Diagnostic de l'installation et des réglages, en lecture seule
claude doctor
```

La commande `claude doctor` est votre meilleure amie quand quelque chose ne va pas : sans ouvrir de session, elle affiche l'état de l'installation, les erreurs de validation des fichiers de réglages et les avertissements avec la correction suggérée, ainsi que le résultat de la dernière mise à jour automatique. À ne pas confondre avec `/doctor`, qui se lance dans une session : c'est une skill qui fait un contrôle plus large (installations en double, `PATH`, skills, serveurs MCP et plugins inutilisés, hooks lents) et qui, après confirmation, peut aussi appliquer les corrections. Depuis la v2.1.283, `/doctor prompt-audit` examine quant à lui vos `CLAUDE.md`, vos skills et vos autres instructions à la recherche de consignes dépassées ou contradictoires.

Pour mettre à jour tout de suite, sans attendre le contrôle en arrière-plan, utilisez `claude update`. Si vous avez installé avec Homebrew ou WinGet (section 2.2), utilisez plutôt la commande de mise à jour du gestionnaire de paquets : `brew upgrade --cask claude-code` ou `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Authentification

Au premier lancement, `claude` ouvre le navigateur pour l'OAuth :

```bash
cd ~/mon-projet
claude
```

Connectez-vous avec votre compte Anthropic (celui de l'abonnement Pro, Max, Ultra, Team ou Enterprise) : la session est enregistrée et persiste entre les redémarrages du terminal. Si le navigateur ne s'ouvre pas, appuyez sur `c` pour copier l'URL de connexion ; si, après la connexion, le navigateur affiche un code au lieu de revenir au terminal, collez-le à l'invite `Paste code here if prompted`. La même connexion est aussi disponible hors session, avec trois sous-commandes :

- `claude auth login` pour se connecter (avec `--console`, vous utilisez la Claude Console et la facturation à l'usage au lieu de l'abonnement)
- `claude auth status` pour vérifier l'état, qui se termine avec le code 0 si vous êtes authentifié et 1 sinon
- `claude auth logout` pour se déconnecter

**Pour les environnements headless** (CI/CD, serveurs), deux solutions s'offrent à vous. Avec un abonnement, vous pouvez générer un token OAuth valable un an avec `claude setup-token` et le définir dans la variable `CLAUDE_CODE_OAUTH_TOKEN` : la commande l'affiche dans le terminal sans l'enregistrer, et le token ne peut faire que des requêtes au modèle. Avec la facturation à l'usage, vous utilisez plutôt une clé API de la Claude Console :

```bash
# À ajouter à ~/.zshrc, ~/.bashrc ou ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Attention à la clé API oubliée** : si `ANTHROPIC_API_KEY` est définie, en mode interactif Claude Code demande une fois s'il doit l'utiliser et, une fois approuvée, l'utilise à la place de l'abonnement, avec facturation à l'usage ; en mode non interactif (`-p`), il l'utilise toujours. Si vous voulez revenir à l'abonnement, supprimez la variable (`unset ANTHROPIC_API_KEY`) et vérifiez avec `/status` quel identifiant est actif.

Si vous utilisez plusieurs comptes, par exemple un professionnel et un personnel, attribuez à chacun son propre répertoire de configuration avec la variable `CLAUDE_CONFIG_DIR` : chaque répertoire a ses réglages, son historique de sessions et sa connexion séparés. Un alias rend le passage immédiat, par exemple :

```bash
# claude-work utilise le compte professionnel, claude reste le compte personnel
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

---

> ← [1. Qu'est-ce que Claude Code](01-claude-code.md) | [Sommaire](README.md) | [3. Le premier projet de bout en bout](03-premier-projet.md) →
