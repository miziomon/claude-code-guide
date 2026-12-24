# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [1. Qu'est-ce que Claude Code](01-claude-code.md) | [Sommaire](README.md) | [3. Le premier projet de bout en bout](03-premier-projet.md) →

---

## 2. Installation et configuration

### 2.1 Abonnements compatibles

Claude Code **n'est pas inclus dans l'offre gratuite**. Il faut un abonnement Pro, Max, Ultra, Team ou Enterprise, ou bien un compte de la Claude Console avec facturation à l'usage.

Une organisation peut aussi utiliser Claude Code par l'intermédiaire d'un fournisseur cloud : Amazon Bedrock, Agent Platform de Google Cloud, Microsoft Foundry ou Claude Platform on AWS. Au lieu de se connecter depuis le navigateur, on définit les variables d'environnement du fournisseur, et l'on paie avec le contrat cloud.

Les prix sont en dollars, hors taxes, relevés sur claude.com/pricing au 22 décembre 2026. Entre parenthèses figure le prix mensuel avec facturation annuelle.

<!-- vérifié le 22 décembre 2026 sur claude.com/pricing (prix des forfaits et de l'API) -->

| Forfait | Coût (indicatif) | Indiqué pour |
|-------|-------------------|--------------|
| **Claude Pro** | 20 $/mois (17 $) | Usage individuel modéré, développeurs freelance |
| **Claude Max** | 100 $/mois | Usage intensif (5x Pro toutes les 5 heures et chaque semaine), Fable inclus jusqu'à la moitié de la limite hebdomadaire |
| **Claude Ultra** | 200 $/mois | Workflows quasi autonomes, sessions multi-agents (10x Pro par semaine, sans la limite des 5 heures pour les comptes vérifiés) |
| **Team** | Siège Standard 25 $ (20 $), Premium 125 $ (100 $) | Équipes de 2 à 150 personnes, administration centralisée |
| **Enterprise** | 20 $/siège (annuel, minimum 20 sièges) plus l'usage aux tarifs API | Organisations avec des exigences de conformité |
| **API (Claude Console)** | Paiement au token | CI/CD, automatisations, usage occasionnel |

> **Crédits API inclus** : chaque mois, Max inclut 100 dollars de crédits API, Ultra 200 et Team jusqu'à 500 partagés entre les sièges. Ils s'activent depuis les paramètres de facturation de claude.ai, en reliant une organisation de la Console. Ils valent pour l'API et l'Agent SDK, avec une clé de cette organisation, pas pour les sessions interactives de Claude Code. Les crédits non utilisés expirent à la fin de chaque cycle de facturation.

> **Remarque** : avec la facturation à l'usage, le prix dépend du modèle. Vous trouverez les tarifs dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude) et les fiches dans l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles).

### 2.2 Configuration requise

- **macOS** : 13.0 (Ventura) ou supérieur
- **Linux** : Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Windows** : Windows 10 (1809+), Windows 11 ou Windows Server 2019+, en natif ou via WSL2 (recommandé) ; Git for Windows est facultatif
- **Matériel** : au moins 4 Go de RAM, processeur x64 ou ARM64
- **Shell** : Bash, Zsh, PowerShell ou CMD
- **Connexion internet** : toujours nécessaire (le modèle tourne sur les serveurs d'Anthropic)

La méthode recommandée est le **native installer**, pour trois raisons :

1. Il ne dépend pas de Node.js
2. Il se met à jour tout seul en arrière-plan
3. Il évite les problèmes de permissions typiques de `npm install -g`

Si vous préférez un gestionnaire de paquets, vous avez ces alternatives :

- **Homebrew** : `brew install --cask claude-code` suit le canal `stable`, avec environ une semaine de retard. Pour avoir tout de suite les nouveautés, installez `claude-code@latest`
- **WinGet** : `winget install Anthropic.ClaudeCode`
- **apt, dnf et apk** : dépôts signés pour Debian, Fedora, RHEL et Alpine
- **npm** : voir la section 2.6

Homebrew, WinGet et les gestionnaires de paquets Linux ne se mettent pas à jour tout seuls. Pour Homebrew et WinGet, vous pouvez activer la mise à jour automatique avec la variable `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1`.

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
   - `-s` active le mode silencieux (pas de barre de progression)
   - `-S` affiche quand même les erreurs si quelque chose tourne mal
   - `-L` suit les redirections HTTP
3. Le pipe `|` passe le script à `bash`, qui l'exécute
4. Le script télécharge le binaire adapté à votre plateforme, le place dans `~/.local/bin` et configure la mise à jour automatique

> **Note de sécurité** : avant d'exécuter un script téléchargé depuis internet, il vaut mieux savoir ce qu'il contient. En entreprise, téléchargez-le, lisez-le, puis exécutez-le séparément.

L'installeur suit le canal `latest`, qui reçoit chaque release dès sa publication. Si vous préférez plus de prudence, choisissez `stable` : il distribue une version datant d'environ une semaine et saute les releases avec des régressions importantes.

```bash
# Installe depuis le canal stable au lieu de latest
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

Le canal choisi vaut aussi pour les mises à jour automatiques. Vous le changez depuis `/config` ou avec le paramètre `autoUpdatesChannel` (`"latest"` ou `"stable"`) dans `settings.json`. Un modèle qui vient de sortir peut demander une version que `stable` ne distribue pas encore : pour l'utiliser tout de suite, il faut `latest`.

### 2.4 Installation sur Windows

Ouvrez **PowerShell** et exécutez (les privilèges d'administrateur ne sont pas nécessaires) :

```powershell
# Télécharge et exécute le script PowerShell officiel
irm https://claude.ai/install.ps1 | iex
```

**Comment ça fonctionne :**

- `irm` est l'alias de `Invoke-RestMethod` : il télécharge le contenu de l'URL
- `iex` est l'alias de `Invoke-Expression` : il exécute le contenu téléchargé comme script PowerShell

Pour l'invite de commandes classique (CMD), il existe un installeur dédié :

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Si vous voyez une erreur**, vérifiez dans quel shell vous êtes : l'invite de PowerShell affiche `PS C:\>`, celle de CMD seulement `C:\>`. Avec `'irm' is not recognized`, vous êtes dans CMD et vous avez utilisé la commande pour PowerShell. Avec `The token '&&' is not a valid statement separator`, c'est l'inverse.

**Git for Windows est facultatif depuis la v2.1.120.** S'il est installé, Claude Code utilise Git Bash pour l'outil Bash et dispose aussi de l'outil PowerShell. S'il manque, il exécute les commandes uniquement avec PowerShell. Je vous conseille de l'installer quand même : beaucoup d'exemples du guide et beaucoup de scripts de projets supposent un shell bash.

Si Claude Code ne trouve pas Git Bash, indiquez-en le chemin dans `settings.json` :

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

### 2.5 Installation via WSL2 (recommandée sous Windows)

WSL2 est un environnement Linux à l'intérieur de Windows. Je le conseille à la place de l'installation native de la section 2.4 pour trois raisons :

- Vous avez un vrai shell bash et les mêmes outils (git, make, compilateurs) qu'en CI. Les guides écrits pour Linux valent aussi tels quels.
- Si vous développez en PHP, Node ou Python pour des serveurs Linux, vous évitez les différences de plateforme : séparateurs de chemins, fins de ligne, permissions, scripts bash qui n'existent pas sous PowerShell.
- La sandbox intégrée de l'outil Bash, qui isole les commandes exécutées par Claude ([section 9.8](09-securite.md#98-sandbox-et-managed-settings)), fonctionne sous WSL2 mais pas sous Windows natif ni sous WSL1.

Ouvrez PowerShell et installez WSL2 :

```powershell
# Installe WSL2 (redémarrage requis)
wsl --install
```

Après le redémarrage, ouvrez Ubuntu (installé par défaut) et utilisez la commande Linux :

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

À partir de là, lancez toujours `claude` depuis le terminal WSL, pas depuis PowerShell ni CMD. À la première connexion, il peut arriver que le navigateur ne s'ouvre pas, ou qu'il affiche une erreur de connexion vers `localhost`. Dans ce cas :

1. Appuyez sur `c` pour copier l'URL de connexion
2. Ouvrez-la dans le navigateur et connectez-vous
3. Collez le code affiché à l'invite `Paste code here if prompted`

Deux précautions pour bien travailler dans WSL2 :

- **Dépôts** : clonez-les dans le système de fichiers Linux (`~/projets/`), pas sous `/mnt/c/`. L'accès aux disques de Windows est beaucoup plus lent, et Claude Code lit et écrit pas mal de fichiers.
- **Éditeur** : avec l'extension Remote-WSL de VS Code, vous ouvrez les projets directement dans l'environnement Linux. Le terminal intégré est déjà le bon shell pour lancer `claude`.

WSL2 est cependant un second environnement à maintenir, avec des mises à jour, des dotfiles et des identifiants Git en double. Si vous ne travaillez qu'avec des outils Windows, l'installation de la section 2.4 est plus simple.

### 2.6 Installation alternative via npm

N'utilisez npm que si vous avez une raison précise, par exemple un environnement où c'est le standard :

```bash
# Le paquet requiert Node.js 18 ou supérieur
npm install -g @anthropic-ai/claude-code
```

Le paquet npm installe le même binaire natif que l'installeur, et la commande `claude` n'utilise pas Node.js à l'exécution. Avec une version de Node plus ancienne, npm affiche un avertissement `EBADENGINE`, mais l'installation se termine.

Pour mettre à jour, utilisez `npm install -g @anthropic-ai/claude-code@latest`. Évitez `npm update -g`, qui pourrait ne pas vous amener à la dernière release. Pour fixer une version précise, npm n'est pas nécessaire : le native installer l'accepte aussi en argument (`bash -s 2.1.89`, par exemple).

> **N'utilisez pas `sudo`**. Si vous obtenez des erreurs de permissions, utilisez `nvm` (Node Version Manager) : il installe Node dans votre répertoire personnel et le problème ne se présente pas.

### 2.7 Vérifier l'installation

Après l'installation, ouvrez une nouvelle fenêtre du terminal et vérifiez que tout fonctionne :

```bash
# Vérifie la version installée
claude --version

# Diagnostic de l'installation et des paramètres, en lecture seule
claude doctor
```

Si la commande `claude` est introuvable, c'est que le dossier d'installation n'est pas encore dans le `PATH`. Le [guide de résolution des problèmes](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) explique comment l'ajouter.

Quand quelque chose ne va pas, partez de `claude doctor`. Sans ouvrir de session, il affiche l'état de l'installation, les erreurs dans les fichiers de paramètres, les avertissements avec la correction suggérée et le résultat de la dernière mise à jour automatique.

Dans une session, il y a en revanche `/doctor`, une skill qui fait un contrôle plus large : installations en double, `PATH`, skills, serveurs MCP et plugins inutilisés, hooks lents. Si vous confirmez, elle applique aussi les corrections. Depuis la v2.1.283, `/doctor prompt-audit` cherche des consignes dépassées ou contradictoires dans vos `CLAUDE.md`, dans les skills et dans les autres instructions ; depuis la v2.1.354, il contrôle aussi les mémoires enregistrées.

Pour mettre à jour tout de suite, sans attendre le contrôle en arrière-plan, utilisez `claude update`. Si vous avez installé avec Homebrew ou WinGet, utilisez la commande du gestionnaire de paquets : `brew upgrade --cask claude-code` ou `winget upgrade Anthropic.ClaudeCode`.

### 2.8 Authentification

Entrez dans le dossier d'un projet et démarrez Claude Code. Au premier lancement, `claude` ouvre le navigateur pour la connexion :

```bash
cd ~/mon-projet
claude
```

Connectez-vous avec votre compte Anthropic, celui du forfait Pro, Max, Ultra, Team ou Enterprise. La session est enregistrée et reste valide même si vous redémarrez le terminal. Si le navigateur ne s'ouvre pas, appuyez sur `c` pour copier l'URL de connexion. Si le navigateur affiche un code, collez-le à l'invite `Paste code here if prompted`.

Vous pouvez aussi gérer la connexion hors session, avec trois sous-commandes :

- `claude auth login` pour vous connecter (avec `--console`, vous utilisez la Claude Console et la facturation à l'usage au lieu de l'abonnement)
- `claude auth status` pour vérifier l'état : la commande se termine avec le code 0 si vous êtes authentifié et 1 sinon
- `claude auth logout` pour vous déconnecter

#### Environnements sans navigateur

Pour la CI/CD et les serveurs, vous avez deux solutions. Avec un abonnement, vous générez un token OAuth valable un an avec `claude setup-token` et vous le définissez dans la variable `CLAUDE_CODE_OAUTH_TOKEN`. La commande affiche le token dans le terminal sans l'enregistrer, et ce token ne peut faire que des requêtes au modèle.

Avec la facturation à l'usage, vous utilisez plutôt une clé API de la Claude Console :

```bash
# À ajouter à ~/.zshrc, ~/.bashrc ou ~/.profile
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

> **Attention à la clé API oubliée** : si `ANTHROPIC_API_KEY` est définie, Claude Code demande une fois s'il doit l'utiliser. Si vous approuvez, il l'utilise à la place de l'abonnement, avec facturation à l'usage. En mode non interactif (`-p`), il l'utilise toujours, sans demander. Pour revenir à l'abonnement, supprimez la variable (`unset ANTHROPIC_API_KEY`) et vérifiez avec `/status` quel identifiant est actif.

#### Deux comptes sur la même machine

Si vous utilisez plusieurs comptes, par exemple un professionnel et un personnel, attribuez à chacun un répertoire de configuration avec la variable `CLAUDE_CONFIG_DIR`. Chaque répertoire a ses paramètres, son historique de sessions et sa connexion. Sous macOS, Linux et WSL, cela se fait en trois étapes.

1. Ajoutez un alias à `~/.zshrc` ou `~/.bashrc` et ouvrez un nouveau terminal :

```bash
# claude-work utilise le compte professionnel, claude reste le compte personnel
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
```

2. Lancez `claude-work` et connectez-vous avec le compte professionnel. La connexion n'est demandée que la première fois.

3. Si vous voulez aussi vos instructions personnelles dans ce profil, reliez-les. Depuis la v2.1.347, quand `CLAUDE_CONFIG_DIR` est définie, Claude Code ne charge plus le `CLAUDE.md` et les règles qui se trouvent dans `~/.claude` :

```bash
# Importe le CLAUDE.md personnel dans le profil professionnel
echo '@~/.claude/CLAUDE.md' >> ~/.claude-work/CLAUDE.md

# Relie aussi le dossier des règles, si vous l'utilisez
ln -s ~/.claude/rules ~/.claude-work/rules
```

Sautez la troisième étape si vous préférez séparer aussi les instructions. Dans l'alias, le tilde fonctionne parce que c'est le shell qui le développe. Si vous définissez plutôt la variable dans le bloc `env` de votre `settings.json`, écrivez le chemin absolu : là, `~` n'est pas développé.

---

> ← [1. Qu'est-ce que Claude Code](01-claude-code.md) | [Sommaire](README.md) | [3. Le premier projet de bout en bout](03-premier-projet.md) →
