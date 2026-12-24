# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) | [Sommaire](README.md) | [9. Sécurité, permissions et garde-fous](09-securite.md) →

---

## 8. La gestion du contexte

La fenêtre de contexte est la ressource la plus précieuse de Claude Code, et celle que beaucoup gèrent le plus mal. Dans ce chapitre, vous verrez ce qui la remplit, comment le travail du modèle se dégrade quand elle est trop pleine et comment intervenir avant.

### 8.1 Ce qu'est le contexte et pourquoi il compte

Le **contexte** est tout ce que le modèle voit en un seul tour :

- le system prompt de Claude Code
- les fichiers `CLAUDE.md` chargés
- l'historique de la conversation
- la sortie des outils et le contenu des fichiers lus
- les définitions des skills et des outils MCP actifs

Il se mesure en **tokens**. Avec les modèles actuels, à partir d'Opus 4.7, un million de tokens contient environ 555 000 mots anglais, soit 2,5 millions de caractères. Avec les précédents, c'était environ 750 000 mots.

Au 22 décembre 2026, on trouve deux tailles de fenêtre dans Claude Code :

- **1 000 000 de tokens** : c'est la fenêtre native de Fable, de Sonnet 5 et suivants, d'Opus 4.7 et suivants et de Haiku 5.5. Ils l'utilisent sans suffixe ni configuration, y compris sur Bedrock, Google Cloud et Foundry (voir 8.7).
- **200 000 tokens** : c'est la fenêtre de Haiku 4.5, ainsi que d'Opus 4.6 et de Sonnet 4.6 sans la variante `[1m]`. Elle vaut aussi là où la fenêtre est limitée, comme sur certains gateways ou avec `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.

Ne confondez pas la fenêtre du modèle avec la **fenêtre d'auto-compact**. Celle-ci est le seuil au-delà duquel Claude Code résume la conversation. Sur les modèles à 1M, elle est par défaut de 400 000 tokens (voir 8.5).

Une grande fenêtre ne garantit pas des performances constantes. Anthropic a documenté le **context rot** : à mesure que les tokens augmentent, le modèle devient moins précis et retrouve moins bien les informations. Ce n'est pas un bug, cela tient à l'architecture des transformers. Chaque token est en relation avec tous les autres, et le nombre de relations croît de façon quadratique. En pratique, un modèle dont le contexte est rempli à 90 % ne travaille pas comme un modèle frais à 10 %.

Ne chargez donc pas tout pour voir ce qui se passe. Choisissez ce qui entre, ce qui sort et quand repartir de zéro. Aujourd'hui, cette discipline s'appelle le *context engineering*. La [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering) en retrace l'histoire, la [section 6.4.4](06-prompt-engineering.md#644-context-engineering-choisir-ce-qui-entre-dans-la-fenêtre) l'applique à l'écriture des prompts.

### 8.2 Ce qui pèse dans le contexte

Avant même votre premier prompt, une session a déjà chargé un certain nombre de tokens. D'autres éléments s'ajoutent pendant que vous travaillez.

**Toujours présents, dès le démarrage**

| Catégorie | Poids indicatif |
|---------|----------|
| System prompt | ~4 200 tokens |
| Environment info (cwd, OS, shell, git status) | ~280 tokens |
| MCP tools (deferred) | ~120 tokens (noms seulement, schémas à la demande) |
| `MEMORY.md`, l'index d'Auto Memory (si elle est active) | jusqu'à ~10 000 tokens (max 200 lignes / 25 Ko) |
| `CLAUDE.md` hiérarchiques, en entier | dépend de la longueur |
| Skill descriptions (seulement les skills invocables par le modèle) | budget global égal à 1 % de la fenêtre ; max 1 536 caractères par skill |

**Ajoutés pendant le travail**

| Catégorie | Poids indicatif |
|---------|----------|
| Règles avec `paths:`, seulement quand Claude lit, écrit ou modifie un fichier correspondant | dépend de la longueur |
| Tool results (fichiers lus, sortie Bash, etc.) | très variable, souvent le poste le plus lourd |
| Conversation (vos prompts + les réponses) | variable |

> Les valeurs sont indicatives et viennent de la page [Explore the context window](https://code.claude.com/docs/en/context-window) de la documentation. Elles changent selon la session, le modèle et la configuration. Pour mesurer les vôtres, utilisez `/context`.

Trois catégories méritent votre attention.

**1. Les `CLAUDE.md` sont chargés en entier à chaque session.** Le cache de prompt (voir 8.10) en réduit le coût dans les tours suivants, mais pas la place qu'ils occupent. Anthropic recommande de garder chaque fichier sous les **200 lignes** : au-delà, vous consommez des tokens et le modèle suit moins bien les instructions. Si le vôtre en a 400, déplacez-en une partie dans des skills, dans la documentation du projet ou dans `CLAUDE.local.md`. Les instructions qui ne concernent qu'une partie du code peuvent devenir des règles dans `.claude/rules/` avec un frontmatter `paths:`. Elles ne se chargent que lorsque Claude travaille sur les fichiers correspondants (voir [section 7.5](07-memoire.md#75-claudemd-hiérarchique)).

**2. Les skills installées occupent du contexte même si vous ne les utilisez pas.** Le contenu complet n'entre que lorsqu'une skill est invoquée, mais la description est toujours là : le modèle en a besoin pour décider s'il doit l'utiliser. La liste a un budget égal à 1 % de la fenêtre de contexte, et chaque entrée est tronquée à 1 536 caractères. Si les skills sont trop nombreuses, Claude Code retire les descriptions de celles que vous invoquez le moins et ne laisse que le nom. Les mots-clés qui servent à choisir la bonne skill disparaissent avec elles.

Avec 50 skills installées « au cas où », la fenêtre ne s'épuise pas, mais l'activation automatique est moins fiable qu'avec 10 skills bien choisies. N'installez que celles que vous utilisez. Pour les autres, vous avez deux solutions :

- `disable-model-invocation: true` dans le frontmatter, qui retire aussi la description du contexte ;
- le paramètre `skillOverrides`, qui ne touche pas au fichier. Avec `"name-only"`, il ne reste que le nom. Avec `"user-invocable-only"`, vous seul pouvez invoquer la skill, avec `/nom`.

**3. Les tool results sont la catégorie qui grossit le plus.** Lire 30 fichiers PHP pour chercher un pattern peut coûter plus de 50 000 tokens. Un `npm run build` verbeux, encore plus. C'est là que les subagents (voir 8.6) font gagner le plus de place.

### 8.3 Les signes d'un contexte saturé

Quand le contexte approche de la limite, le comportement du modèle change :

- **Il oublie des choses déjà dites.** Il ignore une décision prise deux tours plus tôt ou répète des explications déjà données.
- **Il répond plus lentement.** Il a plus de tokens à traiter.
- **Il fait des erreurs qu'il ne faisait pas avant.** Il utilise la mauvaise convention, cite un fichier inexistant, propose du code incohérent avec le projet.

Si vous avez configuré une status line avec l'indicateur de contexte, vous le voyez aussi à cet endroit. Le champ `used_percentage` se rapporte à la fenêtre d'auto-compact. Pour la fenêtre complète, calculez `total_input_tokens * 100 / context_window_size`.

> **Ce qu'il ne faut pas faire.** Le réflexe est d'expliquer à nouveau, ou de répéter le prompt avec plus de détails. Vous ajoutez ainsi du texte à un contexte déjà plein. Lancez plutôt `/context`, regardez ce qui pèse et utilisez `/compact` ou `/clear`. Voir 8.4 et 8.5.

### 8.4 La commande `/context` : lire et agir

`/context` vous dit combien de contexte vous consommez, avant que le problème ne se voie dans les réponses. La commande affiche :

- le **pourcentage de contexte utilisé**, calculé sur la fenêtre d'auto-compact et non sur celle du modèle
- la **répartition par catégorie** : system prompt, CLAUDE.md, skills, conversation, fichiers lus, sortie des outils

Dans le terminal, vous voyez une grille colorée, où chaque cellule est une portion de la fenêtre. Elle est accompagnée de la légende, de la liste des fichiers `CLAUDE.md` et de mémoire chargés et de quelques suggestions : outils lourds, mémoire trop volumineuse, capacité restante. Si la conversation dépasse la fenêtre, un avertissement indique de combien et quelle commande libère de la place.

En mode plein écran, le détail par entrée est compressé, et `/context all` le développe. La ligne des skills indique la taille de la liste après application du budget, c'est-à-dire ce que le modèle reçoit vraiment.

L'exemple qui suit est un schéma simplifié, pas la sortie réelle. Il correspond à un modèle à 1M avec la fenêtre d'auto-compact par défaut de 400 000 tokens :

```
/context

Context usage: 21% (84 000 / 400 000 tokens)

  System prompt:           ~4 200 tokens
  Environment + MCP:         ~400 tokens
  CLAUDE.md (3 niveaux):   ~2 800 tokens
  Skills (8 actives):      ~3 100 tokens
  MEMORY.md:                 ~680 tokens
  Conversation:           ~18 000 tokens
  Tool results:           ~54 800 tokens
```

#### Lecture stratégique par catégorie

Regardez où se trouve le poids, car le remède change :

- **Tool results au-delà de 50 % du total** : vous avez lu beaucoup de fichiers ou exécuté des commandes verbeuses. Utilisez `/compact`, qui conserve les décisions et les fichiers clés et écarte le reste.
- **Conversation gonflée** : vous avez mélangé trop de tâches, ou vous traînez de vieilles clarifications. Si vous changez de tâche, utilisez `/clear`.
- **System prompt, CLAUDE.md et skills élevés** : c'est le poids fixe de la session, et ni `/compact` ni `/clear` ne le réduisent. Revoyez le nombre de skills actives, la longueur de vos `CLAUDE.md` et la taille qu'a prise `MEMORY.md`.

#### Seuils indicatifs

Les modèles actuels ont une fenêtre d'un million de tokens, mais il est rarement utile de la remplir. La précision baisse avec le nombre de tokens, et chaque tour renvoie toute la conversation. Raisonnez donc en tokens, pas en pourcentage : `/context` affiche les deux.

| Tokens utilisés | Que faire |
|------|-------------|
| Jusqu'à 100 000 | Travaillez normalement |
| 100 000-200 000 | Terminez la tâche en cours, puis `/compact` avant d'en ouvrir une qui lui est liée |
| Au-delà de 200 000 | Intervenez : `/compact` pour garder le fil, `/clear` si vous changez de sujet |
| Environ 367 000 | Claude Code compacte tout seul, avec la fenêtre par défaut |

Avec la fenêtre par défaut de 400 000 tokens, 100 000 et 200 000 correspondent à 25 % et 50 % dans `/context`. Avec `/autocompact 1M`, ils passent à 10 % et 20 %.

> **D'où viennent ces chiffres.** Les 367 000 tokens viennent de la documentation. Les autres seuils sont ceux de l'auteur, tirés de sessions sur du code PHP et JS de taille moyenne : Anthropic n'en publie pas d'officiels. Prenez-les comme point de départ.

#### Choisir la fenêtre avec `/autocompact`

`/autocompact` sans argument affiche la valeur en vigueur. Avec une valeur entre 100K et 1M, vous décidez quand Claude Code compacte tout seul :

| Commande | Quand l'utiliser |
|------|-------------|
| `/autocompact auto` | C'est la valeur par défaut, 400 000 tokens. Elle convient à presque tous les projets |
| `/autocompact 200k` | Tâches courtes et séparées, ou consommation à contenir : les requêtes restent plus petites |
| `/autocompact 1M` | Un seul travail qui doit garder ensemble beaucoup de fichiers (voir 8.7). Compacte autour de 967 000 tokens |
| `/autocompact 100k` | Haiku 5.5, qui coûte cinq fois plus cher au-delà de 100 000 tokens de prompt |

Pour décider, posez-vous trois questions :

- **Faut-il tout avoir sous les yeux en même temps ?** Si oui, élargissez la fenêtre. Si une partie à la fois suffit, laissez `auto`.
- **Avez-vous besoin du contenu ou seulement de la réponse ?** Si la conclusion d'une recherche vous suffit, confiez-la à un subagent (voir 8.6) : les fichiers lus restent dans son contexte.
- **La tâche a-t-elle changé ?** Alors il ne vous faut pas plus de place, il vous faut `/clear`.

Le choix vaut pour le modèle en cours et reste enregistré. Une fois terminé le travail qui demandait 1M, revenez à la valeur par défaut avec `/autocompact auto`.

#### Quand lancer `/context`

- **Avant une tâche lourde**, comme un Plan Mode sur une zone étendue ou un audit de nombreux fichiers. Si vous partez déjà de 200 000 tokens, mieux vaut le savoir tout de suite.
- **Quand le modèle ralentit ou se trompe.** Avant de conclure que « Claude est bête aujourd'hui », vérifiez le contexte.
- **Toutes les 30-40 minutes dans les sessions longues**, même sans signe particulier.

### 8.5 La compression : `/compact` et `/clear`

- **`/compact`** résume la conversation et conserve les décisions et le contexte clé. Vous continuez à travailler sans perdre le fil, mais avec beaucoup moins de tokens. Utilisez-la en milieu de session, quand vous terminez une phase et que vous en ouvrez une autre qui lui est liée.

  Vous pouvez indiquer sur quoi se concentrer :

  ```
  /compact en conservant les décisions d'architecture
           du refactoring auth et le pattern adopté
           pour le rate limiting
  ```

  Sans instructions, c'est Claude qui décide de ce qui est important. Avec Sonnet 5.6, demandez aussi de conserver les chemins des fichiers, qu'il peut perdre dans le résumé (voir [Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles)).

- **`/clear`** ouvre une nouvelle session. `CLAUDE.md`, les skills, le system prompt et Auto Memory restent, car ils ne font pas partie de la conversation. Utilisez-la quand vous changez de tâche et que rien de la précédente ne vous sert. Les alias `/reset` et `/new` font la même chose. Avec `/clear nom`, vous donnez une étiquette à la conversation précédente, que vous retrouvez avec `/resume`.

Une journée type :

```
[Début de matinée]
> Refactoring du module auth pour utiliser JWT
[2 heures de travail, /context indique 230 000 tokens]

/compact en conservant la décision JWT avec refresh token rotation

[Ouverture d'une nouvelle phase]
> Ajoute maintenant les tests unitaires sur le nouveau module auth

[Après-midi, tâche complètement différente]
/clear

> Mets à jour la documentation de l'API pour refléter le changement d'endpoint
```

#### Auto-compact : quand la compaction démarre toute seule

Si vous n'intervenez pas, Claude Code compacte tout seul à l'approche du seuil, avec le même mécanisme que `/compact`. Une fenêtre pleine ne ferme donc pas la session. Le moment dépend du modèle :

- **Modèles à 1M natif** : la valeur par défaut, `auto`, est de 400 000 tokens et la compaction se déclenche autour de 367 000. C'est ce qu'indique la [configuration des modèles](https://code.claude.com/docs/en/model-config).
- **Opus 4.6 et Sonnet 4.6 sans `[1m]`** : ils compactent à la limite des 200 000.

La valeur de 400 000 est arrivée avec la v2.1.334, en déploiement progressif. Avant, la compaction se déclenchait autour de 967 000 tokens. Une conversation qui dépasse déjà les 400 000 tokens fait exception : si vous la reprenez, elle utilise toute la fenêtre de 1M jusqu'à la première compaction.

La compaction automatique arrive souvent au milieu d'une tâche et décide seule de ce qu'elle conserve. Devancez-la avec un `/compact` ciblé en fin de phase.

Vous pouvez déplacer le seuil de trois façons :

- **`/autocompact`** avec une valeur, comme on l'a vu dans la section 8.4. Elle s'applique tout de suite, puis dans les sessions suivantes avec le même modèle.
- **`--autocompact`** au démarrage, pour une seule session, sans modifier le paramètre enregistré.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, pensée pour les scripts et les environnements cloud. Elle accepte un nombre de tokens comme `500000`, y compris sous la forme `500k`, et prévaut sur la commande, l'option et le paramètre.

Claude Code enregistre le choix dans les paramètres utilisateur, sous `modelSettings`, séparément pour chaque modèle. Si vous passez d'Opus 5.5 à Opus 5.6, vous devez donc le refaire. Vous le trouvez aussi dans `/config`, à la ligne « Auto-compact window ». Pour un seuil unique sur tous les modèles, écrivez la clé `autoCompactWindow` dans le fichier de paramètres.

Trois autres variables règlent la compaction :

- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` indique à quel pourcentage de la fenêtre d'auto-compact compacter. À fenêtre égale, elle ne peut qu'avancer le déclenchement. Mais attention : sur les modèles à 1M natif, elle ramène aussi à 1M la fenêtre par défaut. Avec 50, vous compactez à environ 500 000 tokens, pas à 200 000.
- `DISABLE_AUTO_COMPACT=1` désactive la compaction automatique, y compris celle au repos, et laisse `/compact`.
- `DISABLE_COMPACT=1` les désactive toutes.

La **compaction au repos** (*idle compaction*) est active par défaut. Si vous laissez inactive pendant près d'une heure une conversation de plus de 200 000 tokens, Claude Code la résume avant que le cache n'expire. À votre retour, vous trouvez un résumé à la place de la conversation. Cela n'arrive qu'avec le cache d'une heure, donc en général avec un abonnement et dans la limite de l'usage inclus (voir 8.10). Pour la désactiver, utilisez la ligne « Idle compaction » de `/config` ou `"idleCompaction": false` dans les paramètres.

#### Ce qui survit à la compaction

La compaction remplace l'historique par un résumé, mais tout ne finit pas dans ce résumé. Les deux tableaux synthétisent la page [Explore the context window](https://code.claude.com/docs/en/context-window) en décembre 2026.

**Reste ou revient tout seul**

| Élément | Après la compaction |
|--------|---------|
| System prompt et output style | Restent inchangés |
| `CLAUDE.md` de la racine et règles sans `paths:` | Rechargés depuis le disque |
| Auto Memory | Rechargée depuis le disque |
| Plan écrit en Plan Mode | Rechargé depuis le disque |
| Liste des descriptions des skills | Rechargée |

**Est réduit ou revient en partie**

| Élément | Après la compaction |
|--------|---------|
| Règles avec `paths:` et `CLAUDE.md` des sous-dossiers | Résumés ; ils reviennent quand Claude relit un fichier correspondant |
| Fichiers lus ou modifiés | Il reste les chemins de cinq fichiers au maximum, les plus récents parmi les fichiers modifiés ; Claude les relit si besoin |
| Skills invoquées | Réinjectées, jusqu'à 5 000 tokens par skill et 25 000 au total |
| Contexte ajouté par les hooks | Résumé avec le reste |

Si une règle doit résister à la compaction, déplacez-la dans le `CLAUDE.md` de la racine ou retirez-lui le frontmatter `paths:`. Dans une skill longue, placez les instructions les plus importantes au début, car la troncature conserve la partie initiale du fichier. Pour un contrôle plus fin, il y a le hook `SessionStart` avec le matcher `compact`, qui réinjecte du contexte après chaque compaction (voir [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)).

#### Compacter seulement une partie et reprendre le fil

Pour ne résumer qu'une partie de la conversation, utilisez `/rewind`. Sélectionnez un message et choisissez **Summarize from here** pour la partie qui suit, ou **Summarize up to here** pour celle qui précède. Le reste demeure intact.

`/recap` génère un récapitulatif de la session de 400 caractères au maximum, à lire dans le terminal. Il ne remplace pas l'historique, donc il ne libère pas de contexte. Il sert à reprendre le fil après une pause. Claude Code l'affiche aussi de lui-même, quand vous revenez au terminal après quelques minutes.

Si le travail doit passer à un autre dossier, à un autre outil ou à un collègue, il y a la skill `handoff` de Matt Pocock. Elle résume la conversation dans un document, enregistré dans le dossier temporaire du système, à partir duquel un autre agent peut reprendre. Vous la trouverez dans la [section 10.3.6](10-skills.md#1036-mattpocockskills).

### 8.6 Les subagents : la stratégie structurelle

`/compact` et `/clear` s'utilisent quand le contexte est déjà plein. Les subagents évitent qu'il ne se remplisse. Selon la documentation d'Anthropic, ils permettent de *« préserver le contexte en gardant l'exploration et l'implémentation hors de la conversation principale »*. Le [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé) les explique en détail. En bref :

1. L'agent principal délègue une tâche à un subagent, intégré comme `Explore` ou personnalisé.
2. Le subagent travaille dans une **fenêtre séparée**, avec ses propres outils et instructions.
3. À la fin, il ne renvoie qu'un résumé : pas les 30 fichiers lus, pas les 80 Ko de sortie du build.

C'est surtout utile dans trois cas :

- **Recherche d'un pattern dans de nombreux fichiers.** Prenez la demande *« Trouve toutes les fonctions PHP du plugin qui n'ont pas de nonce verification »*. L'agent principal lirait ~50 fichiers et les garderait en contexte. Avec un subagent, vous recevez un résumé de 7 fonctions vulnérables, avec le fichier et la ligne.
- **Audits massifs.** Pour la code review d'un plugin, trois subagents en parallèle (sécurité, performance, style) produisent trois résumés. L'agent principal les regroupe sans voir les fichiers un par un.
- **Exploration d'une zone inconnue.** Avant un refactoring, demandez à `Explore` : *« comprends comment le module de notifications est structuré »*. Vous recevez un résumé d'environ 1 500 tokens au lieu de 60 000 tokens de code.

Si vous vous rendez compte que vous avez lu 30 fichiers pour produire 200 tokens de sortie, c'était un travail pour un subagent.

### 8.7 Les modèles à fenêtre de 1M de tokens : quand passer

Sur les modèles actuels, la fenêtre de 1M est déjà là, sur l'API et dans Claude Code. Le suffixe `[1m]` ne sert que pour Opus 4.6 et Sonnet 4.6. Mais Claude Code compacte autour de 367 000 tokens : pour utiliser toute la fenêtre, il faut `/autocompact 1M`.

Sur l'API, à partir de la génération 4.6, le prix par token est identique entre 200K et 1M. La seule exception est Haiku 5.5, qui multiplie ses tarifs par cinq au-delà de 100K tokens de prompt. Vous payez toutefois tous les tokens que vous utilisez, et un grand contexte coûte en attention du modèle (voir le context rot dans la [section 8.1](#81-ce-quest-le-contexte-et-pourquoi-il-compte)).

#### Les modèles à 1M natif (décembre 2026)

| Modèle | Fenêtre dans Claude Code | Notes |
|---|---|---|
| Fable 5.2, Fable 5.1, Fable 5 | 1M natif | `fable` pointe vers Fable 5.2 |
| Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7 | 1M natif | `opus` pointe vers Opus 5.6 |
| Sonnet 5.6, Sonnet 5.5, Sonnet 5 | 1M natif | `sonnet` pointe vers Sonnet 5.6 |
| Haiku 5.5 | 1M natif | `haiku` pointe vers Haiku 5.5 ; au-delà de 100K tokens de prompt, coûte plus cher |
| Opus 4.6, Sonnet 4.6 | 200K, 1M avec `[1m]` | Sur certains forfaits, exige des crédits d'utilisation |
| Haiku 4.5 | 200K | Sans variante à 1M |

#### Syntaxe d'activation pour les modèles qui l'exigent

Pour Opus 4.6 et Sonnet 4.6, ajoutez le suffixe au nom du modèle :

```bash
# Pendant une session
/model claude-opus-4-6[1m]

# Au démarrage depuis le terminal
claude --model "claude-sonnet-4-6[1m]"

# Variable d'environnement (valeur par défaut pour chaque nouvelle session)
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6[1m]
```

> **État actuel (vérifié le 22 décembre 2026 sur la [documentation officielle](https://platform.claude.com/docs/en/build-with-claude/context-windows) et sur la [configuration des modèles de Claude Code](https://code.claude.com/docs/en/model-config)).** Avec `[1m]`, Opus 4.6 est inclus dans les forfaits Max, Ultra, Team et Enterprise et exige des crédits d'utilisation sur Pro. Sonnet 4.6 les exige sur tous les forfaits par abonnement. Sur l'API pay-as-you-go, les deux sont accessibles.
>
> Derrière un gateway LLM, la fenêtre effective dépend de sa configuration. Si le gateway s'arrête à 200K, réglez `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` : Claude Code compactera ainsi avant de dépasser la limite. Pour l'état à jour, il y a le [tableau officiel des modèles](https://platform.claude.com/docs/en/models/overview).

#### Quand utiliser toute la fenêtre de 1M a du sens

Le choix se fait aujourd'hui entre les 400 000 tokens par défaut et `/autocompact 1M`. Il vaut la peine de relever le seuil dans des cas comme ceux-ci :

- **Audit d'un plugin de plus de 80 fichiers PHP**, quand vous devez raisonner sur des patterns croisés. Un exemple : tous les points d'accès à la base de données, en une seule passe.
- **Comparaison entre deux grosses branches** avant un merge complexe.
- **Migration touchant plusieurs modules**, quand les décisions dans une zone dépendent du fonctionnement de 5-6 autres.
- **Documentation legacy volumineuse**, à garder complète dans le contexte pour écrire un nouveau guide cohérent avec l'ensemble.

#### Quand ce n'est PAS nécessaire

- **Tâches sur peu de fichiers** (3-10) : les 400 000 tokens par défaut suffisent largement.
- **Débogage ponctuel** ou correction d'un bug isolé.
- **Refactoring incrémental**, une fonction à la fois.
- **Sessions exploratoires** où vous changez souvent de direction : mieux vaut un `/clear` de temps en temps.

### 8.8 Règle pratique et état d'esprit

> Si vous vous rendez compte que vous avez fait trois choses différentes dans la même session, vous auriez probablement dû utiliser `/clear` deux fois.

Les sessions ciblées donnent de meilleurs résultats et consomment moins de tokens. Le contexte est **une ressource rare, pas une poubelle**.

#### Les outils de gestion du contexte : où les trouver dans le guide

- Le bon modèle pour la tâche : [section 5.5](05-plan-mode.md#55-opusplan-le-bon-modèle-pour-chaque-tâche) (`opusplan`, choix du modèle)
- `CLAUDE.md` sous les 200 lignes et `MEMORY.md` comme index, avec les fichiers thématiques à la demande : [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory)
- Seulement les skills qui servent : [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)
- Subagents : [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)
- Hooks pour filtrer la sortie des outils : [chapitre 13](13-hooks.md#13-hooks-automatiser-le-cycle-de-vie-de-claude-code)

### 8.9 La bonne architecture : comment choisir

Claude Code s'étend avec cinq mécanismes : `CLAUDE.md`, Auto Memory, skills, subagents et hooks. Leurs cas d'usage se recoupent. Une convention de code va-t-elle dans `CLAUDE.md` ou dans une skill ? Une automatisation va-t-elle dans un hook ou dans une commande slash personnalisée ? Une zone inconnue, est-ce l'agent principal qui l'explore ou un subagent ?

#### 8.9.1 CLAUDE.md

- **Cas d'usage** : conventions, stack, règles intangibles qui valent pour chaque session d'un projet (langage, framework, structure des dossiers, commandes de build, anti-patterns à éviter).
- **Coût en contexte** : élevé, chargé en entier à chaque session. Gardez le fichier < 200 lignes.
- **Quand l'utiliser** : vous avez des règles stables que le modèle doit toujours connaître avant de commencer à travailler.
- **Limite** : le fichier de projet ne couvre ni les préférences communes à plusieurs projets (pour celles-ci, `~/.claude/CLAUDE.md` et `~/.claude/rules/`) ni les apprentissages dynamiques (pour ceux-là, Auto Memory).

`CLAUDE.md` est la première chose que Claude lit quand vous ouvrez une session dans un projet. Chaque ligne est une règle à respecter dans n'importe quelle tâche.

Pour décider, posez-vous une question : cette règle doit-elle valoir aussi la prochaine fois que j'ouvre Claude Code ici ? Si oui, elle va dans `CLAUDE.md`. Si elle ne vaut que pour la session ou pour une seule tâche, écrivez-la dans le chat.

Le fichier contient des règles opérationnelles concises, pas de la documentation rédigée ni des tutoriels. Il est statique : il ne s'adapte pas à ce que Claude apprend au fil du temps.

#### 8.9.2 Auto Memory

- **Cas d'usage** : apprentissages qui traversent les sessions d'un même dépôt : commandes de build, corrections à retenir, décisions que Claude ne peut pas déduire du code.
- **Coût en contexte** : faible, car seul `MEMORY.md` est chargé (index, max ~10 000 tokens) ; les fichiers thématiques sont à la demande.
- **Quand l'utiliser** : vous voulez que Claude apprenne au fil du temps de votre façon de travailler, sans répéter les mêmes instructions à chaque nouvelle session.
- **Limite** : ce n'est pas un dépôt de documentation : seulement des règles et préférences concises. Si l'index `MEMORY.md` dépasse 200 lignes, il faut l'élaguer.

Claude écrit de lui-même dans Auto Memory quand il apprend quelque chose à retenir : une de vos façons de travailler, une préférence de style, une correction répétée. L'index `MEMORY.md` se charge toujours, les fichiers thématiques seulement au besoin (voir [section 7.10](07-memoire.md#710-anatomie-du-dossier-de-mémoire)).

Si vous corrigez Claude sur la même chose pour la deuxième fois, cette correction est à mémoriser. La mémoire reste liée au projet et à la machine locale (voir [section 7.9](07-memoire.md#79-où-vivent-les-mémoires)). Les préférences valables dans tous les projets vont dans `~/.claude/CLAUDE.md` ou dans `~/.claude/rules/`.

Au démarrage, Claude Code ne lit que les 200 premières lignes (ou 25 Ko) de l'index. Ce qui dépasse le seuil n'est pas lu : supprimez donc régulièrement les entrées obsolètes.

#### 8.9.3 Skills

- **Cas d'usage** : playbook codifié et réutilisable (procédure, grille d'analyse, pattern d'écriture) invocable depuis n'importe quelle session.
- **Coût en contexte** : faible, la description (max 1 536 caractères) entre dans une liste au budget global de 1 % de la fenêtre ; contenu complet seulement si elle est invoquée.
- **Quand l'utiliser** : une procédure récurrente que vous voulez standardiser ou distribuer (`/security-review`, `/simplify`, skills d'entreprise).
- **Limite** : avec beaucoup de skills, le budget s'épuise et les descriptions les moins utilisées sont retirées : mieux vaut 10 skills ciblées que 50 « au cas où ».

Une skill est un fichier Markdown qui entre dans le contexte quand vous l'invoquez avec `/nom-skill` ou quand Claude la choisit. Elle contient des instructions, des check-lists et des références à des patterns ou à des frameworks. Elle peut aussi orchestrer des subagents, utiliser des outils et produire des sorties structurées.

Écrivez-la pour une procédure que vous répétez souvent, ou que vous voulez partager avec l'équipe. Les cas typiques sont la revue de sécurité, l'analyse de performance et le refactoring selon un style convenu. Vous l'écrivez une fois et vous obtenez la même démarche à chaque invocation.

Le risque, avec trop de skills, est de perdre les descriptions de celles que vous invoquez le moins (voir [section 8.2](#82-ce-qui-pèse-dans-le-contexte)). Règle pratique : n'installez que les skills que vous utilisez au moins une fois par semaine.

#### 8.9.4 Subagents

- **Cas d'usage** : tâche très gourmande en lecture qui gonflerait le contexte principal : audit, exploration de la base de code, recherche de patterns dans de nombreux fichiers, analyses comparatives.
- **Coût en contexte** : presque nul sur l'agent principal, car il tourne dans une fenêtre séparée et ne renvoie que le résumé.
- **Quand l'utiliser** : vous êtes sur le point de lire plus de 20 fichiers pour produire une sortie synthétique, ou vous voulez paralléliser 3 audits indépendants.
- **Limite** : latence plus élevée (c'est un autre appel), aucun état partagé entre subagent et agent principal (sauf les forks, qui héritent de la conversation), le résumé peut perdre des détails.

Le subagent est une instance séparée de Claude. Il reçoit une tâche précise, lit les fichiers, construit l'analyse et ne renvoie que le résultat. Les fichiers qu'il a lus n'entrent pas dans le contexte principal.

Utilisez-le quand vous êtes sur le point de lire plus de 20 fichiers pour une sortie de quelques lignes. Il fonctionne bien en parallèle. Trois subagents sur trois zones de la base de code finissent avant un seul agent principal qui les explore l'une après l'autre, et le contexte principal reste léger.

Le subagent ne voit pas les analyses et les raisonnements déjà faits par l'agent principal. Les forks font exception : ils héritent de la conversation (voir [chapitre 12](12-subagents.md#12-subagents-orchestrer-un-travail-spécialisé)). Si une décision exige les détails des fichiers d'origine, ne déléguez pas.

#### 8.9.5 Hooks

- **Cas d'usage** : automatisation déterministe sur les événements du cycle de vie (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, etc.) : formatage, validation, journalisation, blocages de sécurité.
- **Coût en contexte** : nul ou négatif, car un hook *réduit* souvent le contexte en filtrant une sortie bruyante avant qu'elle n'arrive au modèle.
- **Quand l'utiliser** : vous voulez que quelque chose se produise toujours en réponse à un événement, indépendamment de la décision du modèle.
- **Limite** : il est déterministe, pas sémantique : il ne « comprend » pas, il exécute. Il ne remplace pas un subagent ou une skill quand il faut le jugement du modèle.

Un hook est une commande shell, ou un script, qui démarre tout seul sur un événement de Claude Code. Par exemple avant ou après l'utilisation d'un outil, à l'envoi d'un message, en fin de session. C'est Claude qui décide d'utiliser une skill ou un subagent ; le hook, lui, se déclenche toujours.

Utilisez-le quand une chose doit se produire toujours, ou jamais. Quelques exemples : `prettier` après chaque `Edit`, un lint check avant chaque `Bash`, le blocage des commandes dangereuses.

Le hook ne sait pas pourquoi Claude utilise cet outil. Pour une règle comme « formate seulement si c'est un fichier de production », il faut le jugement de Claude, donc une skill ou une instruction dans `CLAUDE.md`.

**Comment choisir.** Partez du symptôme :

- Vous corrigez Claude sur la même chose pour la deuxième fois : mettez la règle dans `CLAUDE.md` ou dans Auto Memory. Dans `CLAUDE.md` ne va que ce qui vaut pour chaque session du projet.
- Vous lisez des dizaines de fichiers pour produire un résumé : utilisez un subagent.
- Vous répétez la même procédure pour la troisième fois : écrivez une skill. Elle peut à son tour déléguer : `/security-review`, par exemple, confie la lecture massive à un subagent `Explore`, puis compose le rapport.
- Vous voulez que quelque chose se produise dans tous les cas : utilisez un hook. Il s'ajoute aux quatre autres, il ne les remplace pas.

### 8.10 Le cache de prompt et l'observabilité de la consommation

À chaque tour, Claude Code renvoie tout le contexte. Pour ne pas le payer en entier à chaque fois, il applique de lui-même le cache de prompt d'Anthropic.

#### Comment fonctionne le cache de prompt

Le **cache de prompt** mémorise le préfixe d'une requête, c'est-à-dire sa partie initiale. Dans la requête suivante, la partie restée identique est relue depuis le cache, et seule la partie nouvelle est traitée de zéro.

La lecture coûte en général **10 % du prix normal des tokens d'entrée**, soit une économie de 90 %. Sur les modèles les plus récents, elle coûte encore moins : 5 % sur Opus 5.6, Opus 5.5, Sonnet 5.6 et Sonnet 5.5, 2,5 % sur Fable 5.2 et Fable 5.1. Les réponses arrivent aussi plus vite. Dans une session longue, avec de nombreux serveurs MCP actifs, la différence se sent.

La correspondance est exacte : un changement à un endroit quelconque recalcule tout ce qui vient après. Il n'existe pas de cache par fichier. C'est pourquoi Claude Code ordonne chaque requête en **trois couches**, de la plus stable à la plus variable :

| Couche | Contenu | Change quand |
|---|---|---|
| System prompt | Instructions de base, définitions des outils | L'ensemble des outils chargés change |
| Contexte du projet | `CLAUDE.md`, Auto Memory, règles sans `paths:` | Au démarrage, après `/clear` ou `/compact` |
| Conversation | Messages, réponses, tool results | À chaque tour |

Un changement dans la conversation laisse en cache les deux couches supérieures. Un changement dans le system prompt invalide tout. Le modèle et l'effort comptent aussi. Chaque modèle a son propre cache, et sur la plupart des modèles chaque niveau d'effort aussi. Font exception, en décembre 2026, Opus 5.5 et suivants, Sonnet 5.5 et suivants, Fable 5.1 et suivants et Haiku 5.5.

Pour entrer dans le cache, un bloc doit dépasser un seuil minimal de tokens :

| Modèle | Minimum de tokens |
|---|---|
| Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6 | 1 024 tokens |
| Opus 4.7 | 2 048 tokens |
| Opus 4.6, Opus 4.5 | 4 096 tokens |
| Haiku 4.5 | 4 096 tokens |

Le system prompt de Claude Code (~4 200 tokens) dépasse le seuil sur tous les modèles. La valeur est un ordre de grandeur, car les modèles les plus récents utilisent une version plus courte. La version complète reste en place sur Haiku 4.5, Sonnet 5, Opus 4.7 et les modèles antérieurs. Avec `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (`1` ou `0`), vous choisissez vous-même laquelle utiliser.

**TTL du cache.** Le cache expire après une période d'inactivité, et chaque requête qui le lit remet le compteur à zéro. L'API propose deux durées, 5 minutes et une heure. La seconde coûte plus cher en écriture.

En décembre 2026, Claude Code ne demande la durée d'une heure que pour la conversation principale, avec un abonnement Claude et dans la limite de l'usage inclus dans le forfait. Avec une clé API, un fournisseur cloud ou des crédits d'utilisation, la valeur par défaut est de 5 minutes. C'est aussi le cas, en général, pour les subagents, les workflows et la compaction. Vous pouvez choisir vous-même, avec les valeurs `5m` et `1h` :

- pour la conversation principale, le paramètre `promptCacheTtl` ou la variable `CLAUDE_CODE_PROMPT_CACHE_TTL` ;
- pour le reste, le paramètre `subagentPromptCacheTtl`.

**Ce qui invalide le cache.** Après l'une de ces actions, le tour suivant est plus lent et plus coûteux, puis le nouveau préfixe revient en cache :

- vous changez de modèle, y compris avec `opusplan`, qui passe d'Opus à Sonnet à chaque entrée ou sortie du Plan Mode
- vous changez d'effort sur les modèles où chaque niveau a son propre cache
- vous activez le fast mode
- vous connectez ou retirez un serveur MCP dont les outils sont chargés tout de suite et non en différé, ou vous activez un plugin qui en fournit un
- vous refusez un outil entier avec une règle de deny, sans tool search
- vous compactez la conversation
- vous accumulez beaucoup d'images
- vous mettez à jour Claude Code

**Ce qui ne l'invalide pas.** Vous pouvez modifier les fichiers du dépôt, changer de mode de permission ou d'output style, invoquer des skills et des commandes, utiliser `/recap` et `/rewind` ou lancer un subagent. Une modification de `CLAUDE.md` pendant la session laisse elle aussi le cache intact, mais elle **ne s'applique pas tout de suite**. Claude Code lit le fichier de la racine et le fichier utilisateur au démarrage. La nouvelle version entre au prochain `/clear`, `/compact` ou redémarrage.

**Les fichiers lus.** Les contenus lus avec `Read` et les autres tool results entrent dans la couche de la conversation. Dès le tour suivant, ils sont relus depuis le cache, mais la première écriture se paie en entier. Ils restent dans la fenêtre tant que vous ne compactez pas.

#### Surveiller avec `/cost` et `/usage`

`/usage` affiche la consommation de la session, les limites du forfait et les statistiques d'activité. `/cost` et `/stats` sont des alias, et `/stats` ouvre directement l'onglet des statistiques.

Le bloc Session indique les tokens par modèle et une estimation en dollars, calculée localement au prix catalogue. Il sert à ceux qui utilisent l'API. Avec un abonnement Pro, Max ou Ultra, le montant n'est pas ce que vous payez : regardez les barres d'utilisation du forfait sur le même écran. Voici l'exemple de la [documentation sur les coûts](https://code.claude.com/docs/en/costs) :

```
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output,
                       940.0k cache read, 50.0k cache write ($0.55)
```

Après la première réponse de l'API, le bloc a une ligne de plus, `Prompt cache (main)`. La documentation la montre dans un exemple séparé, avec des chiffres indépendants de ceux qui précèdent :

```
Prompt cache (main):   14 requests · 91% of input tokens
                       from cache · 2 misses · warm (1h TTL)
```

La ligne, raccourcie ici, dit si le cache travaille. Elle indique :

- le nombre de requêtes et la part des tokens d'entrée servis depuis le cache
- les *miss*, avec l'heure du dernier, les tokens réécrits et la cause probable, comme un changement dans les définitions des outils
- les reconstructions attendues après une compaction
- l'état du cache, chaud ou froid, avec le TTL en vigueur

Elle ne concerne que la conversation principale, pas les subagents, et `/clear` la remet à zéro avec le reste du bloc. Lisez-la ainsi :

- **Part élevée depuis le cache, peu de miss** : tout va bien, le poids fixe est amorti sur de nombreux tours.
- **Miss fréquents** : le préfixe change sans cesse. Cherchez un changement de modèle ou d'effort, un serveur MCP connecté en cours de session avec ses outils chargés tout de suite, une compaction qui vient d'avoir lieu.
- **Aucune donnée de cache** : la ligne se termine par `no prompt caching reported by the API`. Vérifiez le gateway et le fournisseur, qui pourraient retirer les marqueurs de cache.

Dans les sessions longues, lancez `/usage` tous les 15-20 tours. Avec un abonnement, vous voyez aussi combien pèsent les skills, les subagents, les plugins et chaque serveur MCP. L'écran signale les comportements qui comptent pour au moins 10 %, comme le contexte long ou les miss de cache. Si un tour est très lourd, c'est que Claude y a lu quelque chose de volumineux : la prochaine fois, déléguez-le à un subagent (voir [section 8.6](#86-les-subagents-la-stratégie-structurelle)).

#### Les variables d'environnement utiles

```bash
# TTL d'une heure pour la conversation principale
# même avec une clé API ou un fournisseur cloud
# (les écritures dans le cache coûtent plus cher)
CLAUDE_CODE_PROMPT_CACHE_TTL=1h

# Budget de thinking fixe : seulement pour les modèles
# à budget fixe, comme Opus 4.6 et Sonnet 4.6 sans
# raisonnement adaptatif
MAX_THINKING_TOKENS=8000
```

L'option `--exclude-dynamic-system-prompt-sections` sert quant à elle aux charges de travail automatisées à plusieurs utilisateurs :

```bash
# Avec -p, déplace le contexte propre à l'utilisateur (par
# exemple le chemin d'Auto Memory) hors du system prompt :
# le cache devient réutilisable entre utilisateurs et machines
claude -p --exclude-dynamic-system-prompt-sections "query"
```

`MAX_THINKING_TOKENS` ne compte plus guère. Fable, Sonnet 5 et suivants, Haiku 5.5 et Opus 4.7 et suivants utilisent toujours le raisonnement adaptatif et ignorent les valeurs différentes de zéro. Sur Opus 5.5 et suivants, Sonnet 5.5 et suivants, Haiku 5.5 et Fable, même `0` ne désactive pas le thinking. Pour contenir les tokens de sortie, réglez l'effort, avec `/effort` ou depuis le sélecteur de `/model`.

Pour le débogage, `DISABLE_PROMPT_CACHING=1` désactive le cache sur tous les modèles.

> Pour désactiver Auto Memory, une autre entrée qui fait partie du préfixe, voir le [chapitre 7](07-memoire.md#7-mémoire-persistante-claudemd-et-auto-memory). Pour mesurer le poids des serveurs MCP et désactiver ceux qui ne servent pas, voir la [section 11.7](11-mcp.md#117-gérer-le-coût-des-serveurs-mcp-sur-le-contexte).

---

> ← [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) | [Sommaire](README.md) | [9. Sécurité, permissions et garde-fous](09-securite.md) →
