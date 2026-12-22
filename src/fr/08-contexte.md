# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) | [Sommaire](README.md) | [9. Sécurité, permissions et garde-fous](09-securite.md) →

---

## 8. La gestion du contexte

La fenêtre de contexte est la ressource la plus précieuse de Claude Code, et celle que la plupart des utilisateurs gèrent le plus mal. Comprendre ce qui la remplit, comment elle se dégrade quand elle est trop pleine et comment intervenir avant que cela ne devienne un problème, c'est ce qui sépare un usage occasionnel d'un usage professionnel de la CLI.

### 8.1 Ce qu'est le contexte et pourquoi il compte

Le **contexte** est la quantité totale d'informations que le modèle voit en un seul tour : le system prompt de Claude Code, les fichiers `CLAUDE.md` chargés, l'historique de la conversation, la sortie des outils exécutés, le contenu des fichiers lus, les définitions des skills et des outils MCP actifs. Tout cela se mesure en **tokens**, des unités de texte : un token correspond grosso modo à 4 caractères en anglais, un peu moins en français.

Au 30 octobre 2026, on rencontre deux tailles de fenêtre dans Claude Code :

- **1 000 000 de tokens** : la fenêtre native des modèles récents, c'est-à-dire Fable, Sonnet 5 et suivants, Opus 4.7 et suivants et Haiku 5.5, qui l'utilisent toujours sur l'API Anthropic, sans suffixe ni configuration (voir 8.7).
- **200 000 tokens** : cela reste la fenêtre d'Opus 4.6 et de Sonnet 4.6 quand on ne choisit pas la variante `[1m]`, de Haiku 4.5 et de Sonnet 4.5, ainsi que des déploiements qui limitent la fenêtre, comme certains gateways ou l'option `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

Disposer d'une grande fenêtre ne signifie pas obtenir des performances constantes sur toute sa longueur. Anthropic a documenté explicitement un phénomène appelé **context rot** : à mesure que le nombre de tokens augmente, la précision et la capacité de rappel du modèle se dégradent. Ce n'est pas un bug : c'est une conséquence architecturale de la structure des transformers, fondée sur l'attention (des relations entre chaque paire de tokens, dont le nombre explose de façon quadratique avec la taille). En pratique, un modèle dont le contexte est occupé à 90 % **ne travaille pas comme un modèle frais à 10 %**, même si la fenêtre est la même.

Concrètement, cela signifie que le contexte doit être traité comme une **ressource rare, pas comme une poubelle**. La bonne pratique n'est pas « je charge tout et on verra bien » : c'est choisir avec soin ce qui entre, ce qui sort, et quand remettre à zéro et repartir. C'est la discipline qu'on appelle aujourd'hui le *context engineering* : la [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering) en retrace l'histoire, tandis que la [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choisir-ce-qui-entre-dans-la-fenêtre) l'aborde du point de vue de l'écriture des prompts.

### 8.2 Ce qui pèse dans le contexte

Une session Claude Code, avant même que vous n'écriviez le premier prompt, a déjà chargé un certain nombre de tokens. Connaître les catégories vous aide à comprendre où intervenir.

| Catégorie | Poids indicatif | Quand elle se charge |
|---|---|---|
| **System prompt** | ~4 200 tokens | Toujours, au démarrage |
| **Environment info** (cwd, OS, shell, git status) | ~280 tokens | Toujours, au démarrage |
| **MCP tools (deferred)** | ~120 tokens (noms seulement, schémas à la demande) | Toujours, au démarrage |
| **MEMORY.md (index d'Auto Memory)** | jusqu'à ~6 500 tokens (max 200 lignes / 25 Ko) | Toujours, si Auto Memory est active |
| **CLAUDE.md (hiérarchiques)** | dépend de la longueur | Toujours, **en entier**, à chaque session |
| **Descriptions des skills** | budget global égal à 1 % de la fenêtre ; max 1 536 caractères par skill | Toujours, pour les skills invocables par le modèle |
| **Règles avec `paths:`** | dépend de la longueur | Seulement quand Claude lit un fichier correspondant |
| **Tool results** (fichiers lus, sortie Bash, etc.) | très variable, souvent le poste le plus lourd | Dynamiquement, pendant le travail |
| **Conversation** (vos prompts + les réponses) | variable | Dynamiquement |

> Les valeurs sont indicatives et tirées de la page [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentation de Claude Code. Elles varient selon la session, le modèle et la configuration. Pour mesurer vos valeurs réelles, utilisez `/context`.

Trois points qu'il vaut la peine de retenir :

**1. Les `CLAUDE.md` sont chargés en entier à chaque session.** Il n'y a pas d'index : tout le contenu entre dans le contexte. Le cache de prompt (voir 8.10) en réduit le coût dans les tours suivants, mais pas la place qu'ils occupent dans la fenêtre. Les instructions qui ne concernent qu'une partie du codebase peuvent devenir des règles dans `.claude/rules/` avec un frontmatter `paths:` (voir [section 7.5](07-memoire.md#75-claudemd-hiérarchique)), qui ne se chargent que lorsque Claude travaille sur les fichiers correspondants. Anthropic recommande de garder chaque `CLAUDE.md` sous les **200 lignes** : au-delà, le modèle a plus de mal à suivre toutes les instructions, et vous consommez des tokens pour rien. Si vous vous retrouvez avec un `CLAUDE.md` de 400 lignes, vous y mettez probablement des choses qui devraient aller dans des skills, dans la documentation du projet ou dans `CLAUDE.local.md`.

**2. Les skills installées occupent du contexte même quand elles ne sont pas déclenchées.** C'est le point le plus sous-estimé. Chaque skill active contribue au contexte par sa **description** (nécessaire pour que le modèle puisse décider de l'invoquer). Le contenu complet de la skill n'est chargé que lorsqu'elle est déclenchée, mais la description est toujours là. La liste des descriptions a un budget global égal à 1 % de la fenêtre de contexte, et chaque entrée est tronquée à 1 536 caractères : quand les skills sont trop nombreuses, Claude Code retire les descriptions en commençant par celles que vous invoquez le moins, en ne laissant que le nom, et avec la description disparaissent les mots-clés dont le modèle a besoin pour choisir la bonne skill. Un utilisateur qui a 50 skills installées « au cas où » n'épuise pas la fenêtre, mais rend l'activation automatique moins fiable que celui qui en a 10 bien choisies. **N'installez que les skills que vous utilisez réellement** : pour les autres, envisagez `disable-model-invocation: true` dans le frontmatter (ce qui retire aussi la description du contexte) ou, sans toucher au fichier, le réglage `skillOverrides` avec la valeur `"name-only"` (le nom seulement) ou `"user-invocable-only"` (invocable uniquement par vous avec `/nom`).

**3. Les tool results sont la catégorie qui explose.** Lire 30 fichiers PHP pour chercher un pattern peut facilement représenter plus de 50 000 tokens de tool results. Un `npm run build` à la sortie verbeuse, encore plus. C'est là que se joue l'essentiel de la saturation, et c'est là que les subagents (voir 8.6) font la plus grande différence.

### 8.3 Les signes d'un contexte saturé

Quand le contexte approche de la limite, le modèle commence à se comporter de façon reconnaissable :

- **Il « oublie » des choses dites plus tôt** : des réponses qui ignorent une décision prise deux tours auparavant ou qui répètent des explications déjà données
- **Des réponses plus lentes** : plus de tokens à traiter, c'est plus de temps de réponse
- **Des erreurs « bêtes »** qu'il ne faisait pas avant : il utilise la mauvaise convention, cite un nom de fichier inexistant, propose du code incohérent avec le reste du projet
- **Un avertissement dans la status line** si vous l'avez configurée avec un indicateur de contexte

> **Ce qu'il ne faut PAS faire quand vous voyez ces signes.** Continuer à « réexpliquer » est la réaction instinctive, et c'est exactement la mauvaise : chaque nouvelle explication gonfle encore le contexte. De même, répéter le prompt sous une forme plus détaillée n'aide pas, au contraire. Le remède est structurel, pas linguistique : utilisez `/context`, lisez ce qui pèse, agissez avec `/compact` ou `/clear`. Voir 8.4 et 8.5.

### 8.4 La commande `/context` : lire et agir

`/context` est le moyen le plus direct de **voir combien de contexte vous consommez** avant que le problème ne devienne visible dans le comportement du modèle. Lancée à n'importe quel moment, elle affiche :

- le **pourcentage de contexte utilisé** sur le total disponible
- la **répartition par catégorie** : system prompt, CLAUDE.md, skills, conversation, fichiers lus, sortie des outils

Dans le terminal, la sortie réelle est une **grille colorée** où chaque cellule représente une portion de la fenêtre, accompagnée de la légende des catégories, de la liste des fichiers `CLAUDE.md` et de mémoire chargés et de suggestions d'optimisation sur les outils lourds, la mémoire trop volumineuse et la capacité restante ; si la conversation dépasse la fenêtre, un avertissement indique de combien on est au-delà de la limite et quelle commande libère de la place. En mode plein écran, le détail par entrée est compressé pour laisser la grille visible, et `/context all` le développe. La ligne des skills indique la taille de la liste après application du budget, c'est-à-dire ce que le modèle reçoit réellement.

L'exemple qui suit est un **schéma simplifié**, pas une reproduction de la sortie, et sert uniquement à raisonner sur les catégories (fenêtre de 1M, celle par défaut sur les modèles actuels) :

```
/context

Context usage: 8% (84 000 / 1 000 000 tokens)

  System prompt:           ~4 200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 niveaux):   ~2 800 tokens
  Skills (8 actives):      ~3 100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18 000 tokens
  Tool results:           ~54 800 tokens
```

#### Lecture stratégique par catégorie

La partie utile, c'est de comprendre **où se trouve le poids**, parce que cela détermine le bon remède :

- **Tool results gonflés (>50 % du total)** → vous avez lu beaucoup de fichiers ou exécuté des commandes verbeuses. Solution : `/compact` résume en conservant les décisions et les fichiers clés, et élimine le bruit.
- **Conversation gonflée** → vous avez mélangé trop de tâches dans la même session, ou vous traînez de vieilles clarifications qui ne sont plus pertinentes. Solution : envisagez `/clear` si vous êtes à un changement de tâche.
- **System + CLAUDE.md + Skills élevés** → la « tare » de la session est trop lourde et ne se règle pas avec `/compact` ou `/clear`, parce qu'elle est structurelle : vous devez revoir combien de skills sont actives, la longueur de vos `CLAUDE.md` et si Auto Memory a trop accumulé dans `MEMORY.md`.

#### Seuils indicatifs

> **Note sur les chiffres qui suivent.** Les pourcentages de cette liste sont empiriques : ils reflètent la pratique courante et l'expérience de l'auteur en sessions réelles sur des codebases PHP/JS de taille moyenne. Anthropic ne publie pas de seuils officiels au-delà de la notion générale de « context rot » : prenez ces valeurs comme un point de départ, pas comme une consigne. Si vous travaillez sur un monorepo de plus de 1M de tokens, sur des tâches synthétiques ou avec un pipeline très particulier, vos seuils utiles seront différents.

- **Sous 50 %** : pas d'inquiétude, travaillez normalement.
- **50-75 %** : commencez à envisager de clore la tâche en cours et de lancer `/compact` avant d'en ouvrir une nouvelle.
- **Au-delà de 75 %** : c'est le moment d'intervenir, avec `/compact` si vous voulez garder le fil ou avec `/clear` si vous changez complètement de sujet. Au-dessus de 85 %, envisagez aussi de passer à un modèle à fenêtre de 1M (voir 8.7), si la tâche le justifie.

#### Quand la lancer

`/context` est particulièrement utile à trois moments :

- **Avant une tâche lourde** : si vous allez demander un Plan Mode sur une zone étendue ou un audit de nombreux fichiers, savoir que vous partez de 70 % vous évite de découvrir à mi-chemin que le modèle commence à oublier.
- **Quand vous sentez le modèle « ralentir »** : avant de conclure que « Claude est bête aujourd'hui », vérifiez le contexte, parce qu'il est souvent simplement saturé.
- **En session longue, par routine** : même sans signal, la lancer toutes les 30-40 minutes vous donne un contrôle proactif plutôt que réactif.

### 8.5 La compression : `/compact` et `/clear`

Ce sont les deux principaux outils de compression. Différence importante :

- **`/compact`** compresse la conversation en un résumé, en conservant les décisions et le contexte clé. **Vous continuez à travailler avec le fil de la discussion**, mais avec beaucoup moins de tokens. Idéal en milieu de session, quand vous avez clos une phase et que vous en ouvrez une autre, liée à la première.

  Syntaxe optionnelle pour orienter le résumé :

  ```
  /compact en conservant les décisions d'architecture
           du refactor auth et le pattern adopté
           pour le rate limiting
  ```

  Sans instructions, Claude décide de ce qui est important ; avec des instructions, c'est vous qui lui dites sur quoi se concentrer et ce qu'il peut jeter sans regret.

- **`/clear`** remet complètement le contexte à zéro. **Session fraîche**, mais `CLAUDE.md`, les skills, le system prompt et Auto Memory restent (ils relèvent du système, pas de la conversation). À utiliser quand vous changez complètement de tâche et que rien de la précédente ne vous sert. Les alias `/reset` et `/new` font la même chose ; avec `/clear nom`, vous donnez une étiquette à la conversation précédente, qui reste récupérable avec `/resume`.

Exemple de flux typique :

```
[Début de matinée]
> Refactor du module auth pour utiliser JWT
[2 heures de travail, /context indique 78%]

/compact en conservant la décision JWT avec refresh token rotation

[Ouverture d'une nouvelle phase]
> Ajoute maintenant les tests unitaires sur le nouveau module auth

[Après-midi, tâche complètement différente]
/clear

> Mets à jour la documentation de l'API pour refléter le changement d'endpoint
```

#### Auto-compact : quand la compaction démarre toute seule

Si vous n'intervenez pas, Claude Code compacte automatiquement quand la conversation approche de la limite, avec le même mécanisme que `/compact` : une fenêtre pleine ne ferme donc pas la session. Le point de déclenchement dépend du modèle et de la configuration : en octobre 2026, les modèles à fenêtre native de 1M compactent par défaut autour de 967 000 tokens, valeur indiquée sur la page [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentation, tandis qu'Opus 4.6 et Sonnet 4.6 sans `[1m]` compactent à la frontière des 200 000. Le problème pratique, c'est que la compaction automatique arrive quand elle veut, souvent au milieu d'une tâche, et décide seule de ce qu'elle conserve : c'est pourquoi il vaut mieux la devancer avec un `/compact` ciblé en fin de phase.

Le seuil peut être déplacé de trois façons :

- **`/autocompact`** avec une valeur entre 100K et 1M, par exemple `/autocompact 500k` : il vaut pour la session en cours et pour les suivantes, parce qu'il est enregistré dans les réglages utilisateur sous `autoCompactWindow` ; `/autocompact auto` revient au seuil par défaut du modèle.
- **`--autocompact`** au démarrage, pour une seule session, sans modifier le réglage enregistré.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, pensée pour les scripts et les environnements cloud : elle n'accepte qu'un nombre entier comme `500000` et prévaut sur la commande, l'option et le réglage.

Pour compacter plus tôt sans changer la fenêtre, il y a `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, un pourcentage qui ne peut qu'abaisser le seuil ; `DISABLE_AUTO_COMPACT=1` désactive la compaction automatique en laissant `/compact` disponible, tandis que `DISABLE_COMPACT=1` désactive les deux.

#### Ce qui survit à la compaction

La compaction remplace l'historique par un résumé, mais tout ne finit pas dans ce résumé. Le tableau synthétise la page [Explore the context window](https://code.claude.com/docs/en/context-window) en octobre 2026 :

| Élément | Après la compaction |
|---|---|
| System prompt et output style | Restent inchangés |
| `CLAUDE.md` de la racine et règles sans `paths:` | Rechargés depuis le disque |
| Auto Memory | Rechargée depuis le disque |
| Plan écrit en Plan Mode | Rechargé depuis le disque |
| Règles avec `paths:` et `CLAUDE.md` des sous-dossiers | Résumés ; ils reviennent quand Claude relit un fichier correspondant |
| Fichiers lus ou modifiés | Les cinq modifiés le plus récemment sont relus ; au-delà de 5 000 tokens, seul le chemin reste |
| Skills invoquées | Réinjectées, jusqu'à 5 000 tokens par skill et 25 000 au total |
| Liste des descriptions des skills | Non réinjectée |
| Contexte ajouté par les hooks | Résumé avec le reste |

Deux conséquences pratiques : une règle qui doit résister à la compaction doit être déplacée dans le `CLAUDE.md` de la racine ou privée de son frontmatter `paths:`, et dans une skill longue, les instructions les plus importantes doivent être placées au début, parce que la troncature conserve la partie initiale du fichier. Pour un contrôle plus fin, on peut utiliser un hook `SessionStart` avec le matcher `compact` pour réinjecter du contexte après chaque compaction (voir [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)).

#### Compacter seulement une partie et reprendre le fil

Entre `/compact` et `/clear`, il existe deux outils intermédiaires. Le premier est `/rewind` : une fois un message sélectionné, les entrées **Summarize from here** et **Summarize up to here** résument respectivement la partie qui suit ou celle qui précède dans la conversation, en laissant le reste intact. Le second est `/recap` (depuis la v2.1.108), qui génère un récapitulatif de la session de 400 caractères au maximum, à lire dans le terminal : il ne remplace pas l'historique et ne libère donc pas de contexte, mais il est utile pour reprendre le fil après une pause, et c'est la même fonction que Claude Code exécute de lui-même quand vous revenez au terminal après vous en être éloigné quelques minutes.

### 8.6 Les subagents : la stratégie structurelle

`/compact` et `/clear` sont des **remèdes réactifs** : vous agissez quand le contexte est déjà plein. Les subagents sont l'outil **préventif** : ils évitent que le contexte de l'agent principal se remplisse de choses dont il n'a pas besoin.

La documentation d'Anthropic le dit explicitement : les subagents permettent de *« préserver le contexte en gardant l'exploration et l'implémentation hors de la conversation principale »*. Le mécanisme, décrit en détail au [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé), est simple :

- L'agent principal **délègue** une tâche précise à un subagent (intégré, comme `Explore`, ou personnalisé).
- Le subagent tourne dans sa **fenêtre de contexte séparée**, avec des outils et des instructions dédiés.
- Quand il a terminé, il ne renvoie à l'agent principal **qu'un résumé** du résultat : pas les 30 fichiers lus, pas la sortie de build de 80 Ko, seulement le distillat.

Trois cas où le pattern rapporte le plus :

- **Recherche d'un pattern dans de nombreux fichiers.** Une requête comme *« Trouve toutes les fonctions PHP du plugin qui n'ont pas de nonce verification »*, si elle est traitée par l'agent principal, signifie lire ~50 fichiers et les garder en contexte pour toujours ; déléguée à un subagent, elle signifie recevoir un résumé de 7 fonctions vulnérables avec ligne et fichier, et c'est tout.
- **Audits massifs.** Une code review automatique sur un plugin entier : trois subagents en parallèle (sécurité, performance, style) produisent trois résumés indépendants, et l'agent principal les agrège sans voir le détail des fichiers lus par chacun.
- **Exploration d'une zone inconnue.** Avant d'entamer un refactor, confier à un subagent `Explore` la requête *« comprends comment le module de notifications est structuré »* renvoie un résumé architectural d'environ 1 500 tokens, au lieu de 60 000 tokens de fichiers de code dans le contexte principal.

Une bonne heuristique : **si vous vous rendez compte d'avoir lu 30 fichiers pour produire seulement 200 tokens de sortie, c'était un travail pour un subagent**.

### 8.7 Les modèles à fenêtre de 1M de tokens : quand passer

Sur les modèles actuels, la question « quand passer à 1M » ne se pose plus : la fenêtre de 1M est le défaut sur l'API et dans Claude Code, et le suffixe `[1m]` ne reste nécessaire que pour Opus 4.6 et Sonnet 4.6. Il reste utile de savoir quand le million de tokens change vraiment ce qu'on peut faire, parce qu'un grand contexte n'est pas gratuit en termes d'attention du modèle (voir le context rot dans la [section 8.1](#81-ce-quest-le-contexte-et-pourquoi-il-compte)). Ce qui compte, c'est que sur l'API, à partir de la génération 4.6, **cela ne coûte pas plus cher par token** : la tarification est identique entre 200K et 1M et vous ne payez que les tokens que vous utilisez (seule exception, Haiku 5.5, qui au-delà de 100K tokens de prompt double ou quintuple ses tarifs).

#### Les modèles à 1M natif (octobre 2026)

Depuis Opus 4.7, la question s'est presque résolue d'elle-même : sur l'API Anthropic, tous les modèles récents tournent **toujours** avec la fenêtre de 1M, sans suffixe ni configuration.

| Modèle | Fenêtre dans Claude Code | Notes |
|---|---|---|
| Fable 5.1, Fable 5 | 1M natif | Classe supérieure |
| Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | 1M natif | `opus` pointe vers Opus 5.5 |
| Sonnet 5.5, Sonnet 5 | 1M natif | `sonnet` pointe vers Sonnet 5.5 |
| Haiku 5.5 | 1M natif | `haiku` pointe vers Haiku 5.5 ; au-delà de 100K tokens de prompt, coûte plus cher |
| Opus 4.6, Sonnet 4.6 | 200K, 1M avec `[1m]` | Sur certains abonnements, exige des crédits d'utilisation |
| Haiku 4.5, Sonnet 4.5 | 200K | Sonnet 4.5 est déprécié, retrait le 30 novembre 2026 |

#### Syntaxe d'activation pour les modèles qui l'exigent

Le suffixe `[1m]` reste la syntaxe officielle, mais il ne sert que pour Opus 4.6 et Sonnet 4.6 (sur les modèles à 1M natif, il n'a aucun effet) :

```bash
# Pendant une session
/model claude-opus-4-6[1m]

# Au démarrage depuis le terminal
claude --model "claude-sonnet-4-6[1m]"

# Variable d'environnement (défaut pour chaque nouvelle session)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **État actuel (vérifié le 30 octobre 2026 sur la [documentation officielle](https://platform.claude.com/docs/en/build-with-claude/context-windows) et sur la [configuration des modèles de Claude Code](https://code.claude.com/docs/en/model-config))** : avec `[1m]`, Opus 4.6 est inclus dans les abonnements Max, Team et Enterprise, tandis que Sonnet 4.6 exige des crédits d'utilisation sur tous les abonnements ; sur l'API pay-as-you-go, les deux sont pleinement accessibles. Derrière un gateway LLM, ou sur Bedrock, Google Cloud et Foundry, la fenêtre effective dépend du déploiement : si le gateway s'arrête à 200K, `/autocompact 200k` évite que Claude Code tente de remplir un million de tokens que le gateway n'accepte pas. Pour l'état toujours à jour, référez-vous au [tableau officiel des modèles](https://platform.claude.com/docs/en/models/overview).

#### Quand passer à 1M a du sens

Scénarios concrets :

- **Audit d'un plugin de plus de 80 fichiers PHP** où il faut tenir ensemble une bonne partie du code pour raisonner sur des patterns croisés (par exemple tous les points d'accès à la base de données, cartographiés en une seule passe).
- **Comparaison structurée entre deux grosses branches** avant un merge complexe.
- **Migration transversale à plusieurs modules** où les décisions dans une zone dépendent de la façon dont 5-6 autres zones du codebase fonctionnent.
- **Documentation legacy volumineuse** que vous voulez garder complète dans le contexte pour générer un nouveau guide cohérent avec l'ensemble.

#### Quand ce n'est PAS nécessaire

- **Tâches centrées sur quelques fichiers** (3-10) : 200K suffisent largement.
- **Débogage ponctuel** ou correction d'un bug isolé.
- **Refactor incrémental** où vous travaillez une fonction à la fois.
- **Sessions exploratoires** où vous changez souvent de direction : mieux vaut un `/clear` de temps en temps qu'une fenêtre monstrueuse à gérer.

Même avec 1M, le [context rot](#81-ce-quest-le-contexte-et-pourquoi-il-compte) demeure : la grande fenêtre n'est pas une excuse pour « tout y jeter », mais un outil pour les scénarios où l'ampleur est vraiment nécessaire, à utiliser avec la même discipline qu'à 200K.

### 8.8 Règle pratique et état d'esprit

> Si vous vous rendez compte d'avoir fait trois choses différentes dans la même session, vous auriez probablement dû utiliser `/clear` deux fois.

Des sessions ciblées produisent de meilleurs résultats et consomment moins de tokens. Le principe qui sous-tend tout cela : le contexte est **une ressource rare, pas une poubelle**. Tout ce qui y entre doit mériter sa place.

#### Les outils de gestion du contexte : où les trouver dans le guide

La gestion du contexte traverse tout le guide, elle ne se limite pas à ce chapitre. Pour approfondir :

- **Le bon modèle pour la tâche** : [section 5.5](05-plan-mode.md#55-opusplan-le-bon-modèle-pour-chaque-tâche) (`opusplan`, choix du modèle)
- **Un `CLAUDE.md` bien dimensionné** : [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory) (sous les 200 lignes)
- **Une Auto Memory qui ne gonfle pas** : [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory) (`MEMORY.md` comme index, topic files à la demande)
- **Seulement les skills qui servent** : [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)
- **Les subagents comme stratégie structurelle** : [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)
- **Les hooks pour réduire le bruit en session** : [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code) (par exemple des filtres sur la sortie des outils)

### 8.9 Choisir la bonne architecture : tableau de décision

Les cinq mécanismes d'extension de Claude Code (`CLAUDE.md`, Auto Memory, Skills, Subagents, Hooks) se recouvrent dans leurs cas d'usage et font vite naître la question *« lequel utiliser pour quoi ? »*. Les décisions de conception s'entremêlent : une convention de code va-t-elle dans `CLAUDE.md` ou dans une skill ? Une automatisation va-t-elle dans un hook ou dans une commande slash personnalisée ? L'exploration d'une zone inconnue doit-elle être faite par l'agent principal ou déléguée à un subagent ? Les sections suivantes en sont la carte unifiée.

#### 8.9.1 CLAUDE.md

| Clé | Valeur |
|---|---|
| **Cas d'usage** | Conventions, stack, règles intangibles qui valent pour chaque session d'un projet (langage, framework, structure des dossiers, commandes de build, anti-patterns à éviter). |
| **Coût en contexte** | Élevé : chargé en entier à chaque session. Gardez le fichier < 200 lignes. |
| **Quand l'utiliser** | Vous avez des règles stables que le modèle doit toujours connaître avant de commencer à travailler. |
| **Limite** | Le fichier de projet ne couvre ni les préférences communes à plusieurs projets (pour celles-ci, `~/.claude/CLAUDE.md` et `~/.claude/rules/`) ni les apprentissages dynamiques (pour ceux-là, Auto Memory). |

**Description détaillée.** Le fichier `CLAUDE.md` est la première chose que Claude lit à l'ouverture d'une session dans un projet. Il contient les règles qui valent *toujours* : langage de programmation et version, framework utilisé, structure de dossiers attendue, commandes de build et de test, anti-patterns qui ne doivent jamais entrer dans le code. Chaque ligne est une contrainte opérationnelle que Claude doit respecter sur n'importe quelle tâche, à n'importe quel moment.

**Quand l'utiliser.** Le test pratique est simple : cette règle doit-elle valoir aussi la prochaine fois que j'ouvre Claude Code sur ce projet ? Si la réponse est oui, elle va dans `CLAUDE.md` ; si elle ne vaut que pour la session en cours ou pour une seule tâche, elle va dans la conversation ou dans Auto Memory.

**Limite.** Le `CLAUDE.md` de projet ne s'étend pas aux préférences qui traversent plusieurs projets : pour celles-ci, il y a le fichier utilisateur `~/.claude/CLAUDE.md` et les règles personnelles dans `~/.claude/rules/`, qui valent pour tous les projets de la machine. Il n'est pas adapté à la documentation discursive : il est fait pour des règles opérationnelles sèches, pas pour des tutoriels. Et il ne s'adapte pas dynamiquement à ce que Claude apprend au fil du temps : il est statique par définition.

#### 8.9.2 Auto Memory

| Clé | Valeur |
|---|---|
| **Cas d'usage** | Apprentissages qui traversent les sessions d'un même dépôt : commandes de build, corrections à retenir, décisions que Claude ne peut pas déduire du code. |
| **Coût en contexte** | Faible : seul `MEMORY.md` (l'index, max ~6,5K tokens) est chargé ; les topic files sont à la demande. |
| **Quand l'utiliser** | Vous voulez que Claude apprenne au fil du temps de votre façon de travailler, sans répéter les mêmes instructions à chaque nouvelle session. |
| **Limite** | Ce n'est pas un dépôt de documentation : seulement des règles et préférences concises. Si l'index `MEMORY.md` dépasse 200 lignes, il faut l'élaguer. |

**Description détaillée.** L'Auto Memory est organisée en un index `MEMORY.md` (~6,5K tokens, toujours chargé) et en topic files chargés à la demande (voir [section 7.10](07-memoire.md#710-anatomie-du-dossier-de-mémoire)). Claude y écrit de lui-même quand il apprend quelque chose qui vaut la peine d'être retenu : une de vos façons de travailler, une préférence de style, une correction que vous avez dû donner plusieurs fois.

**Quand l'utiliser.** Quand vous remarquez que vous devez corriger Claude sur la même chose toutes les trois sessions, c'est le signe que cet apprentissage mérite d'être conservé. À la différence de `CLAUDE.md`, que vous écrivez vous-même, Auto Memory recueille ce que Claude apprend seul, mais elle reste liée au projet et à la machine locale (voir [section 7.9](07-memoire.md#79-où-vivent-les-mémoires)). Les préférences que vous voulez valables dans tous les projets vont plutôt dans `~/.claude/CLAUDE.md` ou dans `~/.claude/rules/`.

**Limite.** Ce n'est ni un wiki ni une base de connaissances : si l'index `MEMORY.md` approche du plafond des 200 lignes (ou des 25 Ko) chargées au démarrage, le bénéfice s'inverse, parce que le contexte s'alourdit et que ce qui dépasse le seuil n'est même pas lu. Élaguer périodiquement les entrées obsolètes fait partie de la maintenance.

#### 8.9.3 Skills

| Clé | Valeur |
|---|---|
| **Cas d'usage** | Playbook codifié et réutilisable (procédure, grille d'analyse, pattern d'écriture) invocable depuis n'importe quelle session. |
| **Coût en contexte** | Faible : la description (max 1 536 caractères) entre dans une liste au budget global de 1 % de la fenêtre ; contenu complet seulement si elle est invoquée. |
| **Quand l'utiliser** | Une procédure récurrente que vous voulez standardiser ou distribuer (`/security-review`, `/simplify`, skills d'entreprise). |
| **Limite** | Avec beaucoup de skills, le budget s'épuise et les descriptions les moins utilisées sont retirées : 10 skills ciblées > 50 « au cas où ». |

**Description détaillée.** Une skill est un fichier Markdown que le système injecte dans le contexte quand elle est invoquée via une commande slash (`/nom-skill`). Elle peut contenir des instructions détaillées, des check-lists, des références à des patterns ou des frameworks : en pratique, un « manuel opératoire » spécialisé que Claude exécute à la demande. Les skills peuvent orchestrer des subagents, utiliser des outils et produire des sorties structurées.

**Quand l'utiliser.** Vous avez une procédure que vous répétez souvent et que vous voulez exécuter de façon cohérente, ou que vous voulez partager avec l'équipe. Le coût d'écriture est payé une fois ; le bénéfice de cohérence s'accumule à chaque invocation. Le cas typique : revue de sécurité, analyse de performance, refactoring selon un style convenu.

**Limite.** La description de chaque skill invocable par le modèle est chargée *toujours* dans le contexte, avec le budget de 1 % et la troncature à 1 536 caractères décrits dans la [section 8.2](#82-ce-qui-pèse-dans-le-contexte) : le risque n'est pas de saturer le contexte mais de perdre les descriptions des skills que vous invoquez le moins, et avec elles les mots-clés qui servent à les activer au bon moment. Règle pratique : n'installez que les skills que vous utilisez au moins une fois par semaine.

#### 8.9.4 Subagents

| Clé | Valeur |
|---|---|
| **Cas d'usage** | Tâche très gourmande en lecture qui gonflerait le contexte principal : audit, exploration de codebase, recherche de patterns dans de nombreux fichiers, analyses comparatives. |
| **Coût en contexte** | Quasi nul sur le principal : il tourne dans une fenêtre séparée et ne renvoie que le résumé. La vraie économie structurelle de tokens. |
| **Quand l'utiliser** | Vous êtes sur le point de lire plus de 20 fichiers pour produire une sortie synthétique, ou vous voulez paralléliser 3 audits indépendants. |
| **Limite** | Latence plus élevée (c'est un autre appel), aucun état partagé entre subagent et principal (sauf les forks, qui héritent de la conversation), le résumé peut perdre des détails. |

**Description détaillée.** Le subagent est une instance séparée de Claude qui opère dans une fenêtre de contexte indépendante. L'agent principal le lance avec une tâche précise, le subagent exécute (lit des fichiers, parcourt le codebase, construit une analyse), puis ne renvoie *que le résultat synthétique*. L'agent principal ne voit aucun des fichiers que le subagent a lus, et c'est tout l'intérêt : le coût d'une lecture massive ne pollue pas le contexte principal.

**Quand l'utiliser.** Chaque fois que vous êtes sur le point de faire entrer dans le contexte principal plus de 10-20 fichiers pour produire ensuite une sortie de quelques lignes. Particulièrement efficace en parallèle : trois subagents qui explorent trois zones du codebase simultanément terminent en moins de temps et avec moins de tokens au total qu'un seul agent principal qui les explore l'une après l'autre.

**Limite.** Le subagent ne partage pas d'état avec le principal (à l'exception des forks, qui héritent de la conversation : voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)) : si l'agent principal a déjà analysé quelque chose ou a un raisonnement en cours, le subagent ne le voit pas. Et le résumé renvoyé peut perdre des nuances qui étaient dans les fichiers d'origine : si la décision exige les détails, ne déléguez pas.

#### 8.9.5 Hooks

| Clé | Valeur |
|---|---|
| **Cas d'usage** | Automatisation déterministe sur les événements du cycle de vie (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.) : formatage, validation, journalisation, blocages de sécurité. |
| **Coût en contexte** | Nul ou négatif : souvent, un hook *réduit* le contexte en filtrant une sortie bruyante avant qu'elle n'atteigne le modèle. |
| **Quand l'utiliser** | Vous voulez que quelque chose se produise **toujours** en réponse à un événement, indépendamment de la décision du modèle. |
| **Limite** | Il est déterministe, pas sémantique : il ne « comprend » pas, il exécute. Il ne remplace pas un subagent ou une skill quand le jugement du modèle est nécessaire. |

**Description détaillée.** Un hook est une commande shell (ou un script) que le système exécute automatiquement lorsqu'un événement du cycle de vie de Claude Code se produit : avant que Claude utilise un outil, après qu'il l'a utilisé, quand l'utilisateur envoie un message, quand la session se termine. À la différence d'une skill (que Claude *choisit* d'invoquer) ou d'un subagent (que Claude *décide* de lancer), le hook se déclenche *toujours* : Claude n'a pas son mot à dire.

**Quand l'utiliser.** Quand la règle est absolue : cela doit se produire toujours, ou jamais. `prettier` après chaque `Edit`, un lint check avant chaque `Bash`, le blocage de patterns de commandes dangereuses : ce sont tous des hooks. La certitude d'exécution est la propriété clé : aucun modèle n'« oublie » un hook.

**Limite.** Un hook ne comprend pas le contexte : il exécute son script sans savoir *pourquoi* Claude utilise cet outil. Il n'est pas adapté aux décisions sémantiques (« formate seulement si c'est un fichier de production ») : pour celles-ci, il faut le jugement de Claude, donc une skill ou une instruction dans `CLAUDE.md`.

**Comment choisir le bon mécanisme.** Le but n'est pas de choisir « le meilleur dans l'absolu » mais celui qui se trouve au bon endroit de la chaîne. Trois principes pratiques :

- **`CLAUDE.md` est la base**, pas une ambition : si la règle ne vaut pas pour chaque session du projet, elle n'y va pas.
- **Skills et subagents** travaillent ensemble : souvent, une skill orchestre un subagent (par exemple `/security-review` délègue à un subagent `Explore` la lecture massive, puis compose le rapport).
- **Le hook est latéral** : il ne remplace aucun des quatre autres, il les *complète* à coût nul quand il faut une action automatique et prévisible.

Quand vous vous rendez compte que vous répétez la même instruction trois sessions de suite, vous avez un candidat pour `CLAUDE.md` ou Auto Memory. Quand vous vous rendez compte que vous lisez des dizaines de fichiers pour produire un résumé, vous avez un candidat pour un subagent. Quand vous vous rendez compte que vous voulez garantir que quelque chose *se produise quoi qu'il arrive*, vous avez un candidat pour un hook.

### 8.10 Le cache de prompt et l'observabilité de la consommation

Claude Code applique automatiquement le **cache de prompt** d'Anthropic à chaque requête : comme il renvoie à chaque tour le contexte entier, la partie restée identique à la requête précédente est relue depuis le cache à coût réduit, et seule la partie nouvelle est traitée de zéro. Comprendre comment il fonctionne et comment le surveiller vous permet de travailler en connaissance de cause au lieu de payer des tokens sans le savoir.

#### Comment fonctionne le cache de prompt

Le **cache de prompt** est un mécanisme d'Anthropic qui mémorise le préfixe d'une requête, c'est-à-dire sa partie initiale, pour le réutiliser dans les requêtes suivantes sans le retraiter. En pratique, la première fois que Claude traite un bloc de texte long et stable, il l'écrit dans le cache ; dans les tours suivants, ce bloc est relu depuis le cache au lieu d'être retransmis et recalculé de zéro.

**Pourquoi cela compte économiquement :** la lecture depuis le cache coûte en général **10 % du prix normal des tokens d'entrée**, soit une économie de 90 % sur le préfixe fixe ; sur les modèles les plus récents, la remise est encore plus forte (5 % sur Opus 5.5 et Sonnet 5.5, 2,5 % sur Fable 5.1). Il réduit aussi la latence : les tokens déjà traités sautent le forward pass du modèle. Dans une session longue avec un system prompt volumineux et de nombreux serveurs MCP actifs, la différence se fait sentir aussi bien sur le coût que sur la vitesse de réponse.

La correspondance est exacte et par préfixe : il n'existe pas de cache par fichier ou par segment, et un changement à un endroit quelconque recalcule tout ce qui vient après. Pour en tirer le meilleur parti, Claude Code ordonne chaque requête en **trois couches**, de la plus stable à la plus volatile :

| Couche | Contenu | Change quand |
|---|---|---|
| System prompt | Instructions de base, définitions des outils | L'ensemble des outils chargés change |
| Contexte du projet | `CLAUDE.md`, Auto Memory, règles sans `paths:` | Au démarrage, après `/clear` ou `/compact` |
| Conversation | Messages, réponses, tool results | À chaque tour |

Un changement dans la conversation laisse en cache les deux couches supérieures ; un changement dans le system prompt invalide tout. Le modèle et l'effort n'apparaissent pas dans le tableau mais comptent : chaque modèle a son propre cache, et sur la plupart des modèles chaque niveau d'effort aussi, à l'exception, en octobre 2026, d'Opus 5.5, Sonnet 5.5 et Fable 5.1 avec clé API ou abonnement. Pour qu'un bloc entre dans le cache, il doit en outre dépasser un **seuil minimal de tokens** :

| Modèle | Minimum de tokens |
|---|---|
| Fable 5.1, Fable 5, Opus 5.5, Opus 5, Sonnet 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1 024 tokens |
| Opus 4.7 | 2 048 tokens |
| Opus 4.6, Opus 4.5 | 4 096 tokens |
| Haiku 4.5 | 4 096 tokens |

Le system prompt de Claude Code (~4 200 tokens) dépasse le seuil sur tous les modèles et est toujours candidat au cache. Depuis la v2.1.154, Claude Code adopte par défaut un *system prompt* plus léger (*lean system prompt*) sur tous les modèles sauf Haiku, Sonnet et les Opus jusqu'au 4.7 (à l'époque, donc, le seul Opus 4.8) ; aujourd'hui, l'exclusion ne concerne plus que Haiku 4.5, Sonnet 5, Opus 4.7 et les modèles antérieurs, tandis que Sonnet 5.5, Opus 4.8 et suivants et les Fable utilisent le prompt léger, et la variable `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` ou `0`) force l'un des deux choix sur n'importe quel modèle. Le prompt léger allège encore le préfixe fixe, donc la valeur indiquée ici est à prendre comme un ordre de grandeur.

**TTL du cache.** Le cache expire après une période d'inactivité, et chaque requête qui le lit remet le compteur à zéro. L'API propose deux durées, 5 minutes et une heure, et la seconde coûte plus cher en écriture. En octobre 2026, Claude Code demande l'heure pour la conversation principale seulement avec un abonnement Claude, dans la limite de l'usage inclus dans l'abonnement ; avec une clé API, un cloud provider ou des crédits d'utilisation, le défaut est 5 minutes, et c'est toujours le cas pour les subagents, les workflows et la compaction. Le TTL se choisit avec le réglage `promptCacheTtl` (ou `CLAUDE_CODE_PROMPT_CACHE_TTL`) pour la conversation principale et avec `subagentPromptCacheTtl` pour le reste, tous deux avec les seules valeurs `5m` et `1h`.

**Ce qui invalide le cache.** Le tour suivant est plus lent et plus coûteux, puis le nouveau préfixe revient en cache : cela se produit quand vous changez de modèle (y compris avec `opusplan`, qui passe d'Opus à Sonnet à chaque entrée ou sortie du Plan Mode), quand vous changez d'effort sur les modèles où chaque niveau a son propre cache, quand vous activez le fast mode, quand vous connectez ou retirez un serveur MCP dont les outils sont chargés immédiatement plutôt que différés, quand vous activez un plugin qui fournit des serveurs MCP, quand vous refusez un outil entier avec une règle de deny sans tool search, quand vous compactez la conversation, quand de nombreuses images s'accumulent et après une mise à jour de Claude Code.

**Ce qui ne l'invalide pas.** Modifier les fichiers du dépôt, changer de permission mode ou d'output style, invoquer des skills et des commandes, utiliser `/recap` et `/rewind` ou lancer un subagent ne touchent pas au préfixe. Il en va de même pour une modification de `CLAUDE.md` pendant la session, qui en revanche **ne s'applique pas** : le fichier de la racine et le fichier utilisateur sont lus une fois au démarrage, et la nouvelle version n'entre qu'au prochain `/clear`, `/compact` ou redémarrage.

**Les fichiers lus.** Les contenus lus avec `Read` et les autres tool results entrent dans la couche de la conversation : dès le tour suivant, ils font partie du préfixe et sont relus depuis le cache, mais la première écriture se paie en entier et ils restent dans la fenêtre tant que vous ne compactez pas. C'est pourquoi ils restent le coût direct le plus difficile à amortir.

#### Surveiller avec `/cost` et `/usage`

`/usage` (dont `/cost` et `/stats` sont des alias ; `/stats` ouvre directement l'onglet des statistiques) affiche la consommation de la session en cours, les limites de l'abonnement et les statistiques d'activité. Le bloc Session indique les tokens de la session par modèle, avec une estimation en dollars calculée localement au prix catalogue : il est conçu pour ceux qui utilisent l'API, tandis qu'avec un abonnement Pro ou Max le montant n'a aucune valeur de facturation, et ce sont plutôt les barres d'utilisation de l'abonnement, affichées sur le même écran, qui comptent. L'exemple suivant est celui de la [documentation sur les coûts](https://code.claude.com/docs/en/costs) :

```
Total cost:            $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

La ligne `Prompt cache (main)` (depuis la v2.1.251 ; raccourcie ici) est la plus utile pour savoir si le cache travaille : elle indique le nombre de requêtes, la part des tokens d'entrée servis depuis le cache, les *miss* avec l'heure du dernier et les tokens réécrits, les reconstructions attendues dues à une compaction et l'état du cache, chaud ou froid, avec le TTL en vigueur. Depuis la v2.1.260, elle indique aussi la cause probable du dernier miss, comme un changement dans les définitions des outils. Elle ne concerne que la conversation principale, pas les subagents, et `/clear` la remet à zéro avec le reste du bloc. La lecture utile reste le rapport entre lectures et écritures :

- **Part élevée de tokens depuis le cache, peu de miss** → excellent : la « tare » fixe est amortie sur de nombreux tours.
- **Miss fréquents** → le préfixe s'invalide sans cesse : cherchez un changement de modèle ou d'effort, un serveur MCP qui se connecte en cours de session avec ses outils chargés immédiatement, une compaction qui vient d'avoir lieu.
- **Aucune donnée de cache** → la ligne se termine par `no prompt caching reported by the API` : vérifiez le gateway et le provider, qui pourraient retirer les marqueurs de cache.

Lancez-la tous les 15-20 tours dans les sessions longues. Avec un abonnement, le même écran montre aussi quelle part de la consommation récente revient aux skills, aux subagents, aux plugins et à chaque serveur MCP, et signale les comportements, comme le contexte long ou les miss de cache, qui pèsent pour au moins 10 %. Si vous voyez un tour particulièrement lourd, vous avez trouvé où quelque chose de très volumineux a été lu : un candidat pour la délégation à un subagent (voir [§8.6](#86-les-subagents-la-stratégie-structurelle)).

#### Les variables d'environnement utiles

```bash
# TTL d'une heure pour la conversation principale
# même avec une clé API ou un cloud provider
# (les écritures dans le cache coûtent plus cher)
CLAUDE_CODE_PROMPT_CACHE_TTL=1h

# Budget de thinking fixe : seulement pour les modèles
# à budget fixe, comme Opus 4.6 et Sonnet 4.6 sans
# raisonnement adaptatif
MAX_THINKING_TOKENS=8000
```

L'option `--exclude-dynamic-system-prompt-sections` sert quant à elle aux charges automatisées à plusieurs utilisateurs :

```bash
# Avec -p, déplace le contexte propre à l'utilisateur (par
# exemple le chemin d'Auto Memory) hors du system prompt :
# le cache devient réutilisable entre utilisateurs et machines
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` n'est plus le levier principal pour contenir les tokens de sortie : Fable, Sonnet 5 et suivants et Opus 4.7 et suivants utilisent toujours le raisonnement adaptatif et ignorent les valeurs différentes de zéro, et sur Opus 5.5, Sonnet 5.5 et Fable, même `0` n'éteint pas le thinking. Sur ces modèles, le bouton de réglage est le niveau d'effort, à ajuster avec `/effort` ou depuis le sélecteur de `/model`. À des fins de débogage, `DISABLE_PROMPT_CACHING=1` désactive le cache sur tous les modèles.

> Pour la désactivation d'Auto Memory (une autre entrée qui fait partie du préfixe), voir [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory). Pour la surveillance du poids des serveurs MCP et la façon de désactiver les serveurs inutilisés, voir [section 11.7](11-mcp.md#117-gérer-le-coût-des-serveurs-mcp-sur-le-contexte).

---

> ← [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) | [Sommaire](README.md) | [9. Sécurité, permissions et garde-fous](09-securite.md) →
