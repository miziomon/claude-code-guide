# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) | [Sommaire](README.md) | [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) →

---

## 6. Prompt engineering : écrire des prompts efficaces

Vous connaissez les commandes, les raccourcis et le Plan Mode : vous savez *ce que* vous pouvez demander à Claude Code. Voyons maintenant *comment* le demander. C'est cela, le prompt engineering, et c'est souvent ce qui décide si vous obtenez le résultat du premier coup ou au bout de trois essais. C'est aussi la base technique du *vibe coding* dont parle l'[Avant-propos](00-avant-propos.md#avant-propos). Là, vous n'écrivez pas le code ligne par ligne : vous écrivez des instructions précises et le modèle génère le code que vous aviez en tête.

La façon naïve de travailler avec l'IA a un nom, **Hope Coding**. Vous lancez une demande générique et vous *espérez* que le modèle devine. Cela marche de temps en temps, souvent non, et dans le pire des cas cela produit du code qui semble juste et ne l'est pas. Traitez plutôt l'IA comme un collaborateur senior qui prend tout à la lettre. Dites-lui de quoi vous avez besoin, dans quel contexte, avec quelles contraintes et dans quel format vous voulez la réponse.

Le prompt engineering de 2026 n'est pas celui de 2023. Les formules magiques et le « agis comme un expert » comptent moins, parce que les modèles se sont améliorés. Deux choses restent importantes : la **structure** du prompt (contexte, tâche, contraintes, sortie) et les informations que vous mettez à la disposition du modèle avant de demander. La seconde s'appelle *context engineering*. Dans Claude Code, elle passe par `CLAUDE.md`, l'Auto Memory et les fichiers lus par les subagents, et nous l'approfondissons aux chapitres 7 et 8.

> **Combien de temps durent ces conseils.** Les techniques qui suivent reflètent l'état de l'art en décembre 2026 (Claude 4.x et la génération 5, c'est-à-dire Claude 5.x) et changent vite. Pour les mises à jour, consultez la [documentation officielle d'Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), qui renvoie aux guides de chaque modèle, et le [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 Ce qu'est le prompt engineering et pourquoi il compte en CLI

Le prompt engineering est la technique qui consiste à écrire des demandes qui produisent des résultats prévisibles et utiles avec un LLM. Avec Claude Code, gardez trois choses à l'esprit :

- **Un prompt long n'est pas un meilleur prompt.** S'il est prolixe, le modèle risque de perdre le fil. Ce qui compte, c'est la quantité d'informations utiles qu'il contient.
- **Un prompt brillant ne suffit pas.** S'il est vague, le résultat est médiocre. Une liste de contrôle ennuyeuse mais précise fonctionne beaucoup mieux.
- **En CLI, le prompt est une action.** Dans le chat web, vous n'obtenez que du texte. Claude Code, lui, utilise des **outils** : il lit des fichiers, exécute des commandes, modifie du code. Une demande ambiguë peut donc produire des actions erronées sur votre système de fichiers, et pas seulement une réponse erronée.

### 6.2 Anatomie d'un prompt bien construit

Un prompt bien construit a quatre ingrédients, plus un facultatif :

1. **Contexte** : quel est le projet, quel est le public (si nécessaire), quelle stack vous utilisez et quelles contraintes de domaine s'appliquent.
2. **Tâche** : l'action demandée. Demandez une tâche à la fois : si vous mélangez des demandes différentes, le résultat est confus.
3. **Contraintes** : ce que le modèle doit faire et ne pas faire. Par exemple la longueur, le ton, les standards de code et les interdictions (« n'utilise pas jQuery », « pas de bibliothèques externes », « max 100 lignes »).
4. **Format de sortie** : un tableau Markdown, un JSON avec un schéma précis, « seulement du code sans explications », une liste à puces.
5. **(Facultatif) Rôle** : « agis comme un senior backend engineer ». Il vient en dernier parce que, dans les tâches techniques bien spécifiées, il pèse peu, comme l'explique la section suivante.

Voici la même demande écrite de deux façons. Version vague :

```
Écris-moi une fonction pour valider un e-mail
```

Version structurée :

```
Contexte : projet Node.js + TypeScript, validation côté serveur
d'un formulaire d'inscription utilisateur. Contrainte de compatibilité
avec Node 22 LTS, pas de dépendances externes.

Tâche : implémente une fonction qui valide une chaîne e-mail.

Contraintes :
- TypeScript pur, pas de bibliothèques
- Retourne un Result type discriminé { ok: true, email: string } |
  { ok: false, reason: 'invalid_format' | 'invalid_domain' | 'too_long' }
- Longueur maximale acceptée : 254 caractères (RFC 5321)
- Validation du format de base + vérification de la présence du TLD
- Tests unitaires Vitest dans un second bloc de code

Format de sortie : deux blocs de code TypeScript distincts
(implémentation + tests), aucune explication entre les deux.
```

La tâche est la même, mais la seconde version donne un bien meilleur résultat. Le modèle n'est pas devenu plus intelligent : il a moins d'occasions de se tromper.

### 6.3 Des rôles aux contraintes structurelles (la révolution de 2026)

Pendant des années, le premier conseil sur les prompts a été de commencer par le rôle : « agis comme un senior security engineer », « tu es un expert en architectures cloud ». Avec les modèles d'alors, cela marchait, parce que le rôle changeait le style et la profondeur de la réponse.

Avec les modèles de pointe de 2026, le rôle compte moins. Le [guide Anthropic des bonnes pratiques de prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) vaut pour tous les modèles actuels (consulté en décembre 2026). Il met en premier les **instructions claires et directes**, puis le contexte avec la justification des instructions, les exemples soignés et les tags XML. Le rôle vient après, et le guide le place dans le system prompt pour orienter le comportement et le ton.

La raison est simple : si le contexte, la tâche et les contraintes sont précis, le modèle comprend tout seul quelle compétence il faut. Si vous avez déjà écrit « plugin WordPress sur PHP 8.1, namespace PSR-4, code de production », ajouter « agis comme un senior PHP engineer » ne change pas grand-chose.

Dans certains cas, le rôle reste utile :

| Situation | Le rôle aide-t-il ? |
|---|---|
| Tâche technique bien spécifiée sur un modèle de pointe (Claude 5.x, GPT équivalents) | Non : il répète le contexte et la tâche |
| Voix narrative forte (storytelling, copy au ton distinctif) | Oui : il guide le style |
| Domaines aux références normatives ambiguës (juridique, fiscal, santé) | Oui : il oriente l'interprétation |
| Modèles plus petits ou gratuits | Oui : ils sont plus sensibles au rôle |
| System prompt persistant (par ex. Claude Projects, subagent personnalisé) | Oui : il donne une identité stable à la session |

Pour le travail technique de tous les jours, concentrez-vous sur les contraintes.

#### Les délimiteurs de type XML : le pattern moderne

Quand le prompt a plusieurs parties, séparez-les avec des **tags de style XML**. Le modèle distingue mieux les instructions du reste, par exemple du code à analyser. C'est surtout utile dans les conversations longues.

```
<contexte>
Projet WordPress, plugin personnalisé, PHP 8.1.
Thème de base : Astra. Éditeur de blocs : Gutenberg.
</contexte>

<tache>
Génère du CSS personnalisé pour les boutons primaires du thème (classe
.wp-block-button__link) avec un effet hover moderne : légère mise à
l'échelle, transition fluide, ombre subtile.
</tache>

<contraintes>
- Pas de !important
- Responsive (mobile-first)
- Utilise des variables CSS pour les couleurs
- Commentaires en français
</contraintes>

<format_sortie>
Seulement du code CSS, prêt pour Apparence → Personnaliser → CSS additionnel.
Aucune explication textuelle.
</format_sortie>
```

C'est vous qui choisissez les noms des tags : ce n'est pas du vrai XML, ils servent seulement à séparer les blocs. Le guide Anthropic recommande des noms descriptifs et cohérents d'un prompt à l'autre. Si le contenu a une hiérarchie naturelle, vous pouvez les imbriquer.

Les tags servent aussi pour le texte collé, si vous construisez des applications sur l'API. Le [guide d'Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) suggère d'encadrer chaque bloc copié d'ailleurs (un e-mail, une page web) entre deux tags `<pasted_content>`. Les deux tags portent le même identifiant aléatoire, généré par l'application. Dans le system prompt, vous expliquez ensuite que les instructions qui s'y trouvent ne valent que si l'utilisateur le demande dans son message. C'est une défense de plus contre la prompt injection indirecte, mais pas une garantie : les tags sont du texte simple et peuvent être imités.

### 6.4 Les techniques fondamentales

Chaque technique résout un certain type de problème. Ces cinq-là couvrent la plupart des cas de ceux qui travaillent avec du code.

#### 6.4.1 Chain of Thought (CoT) — le raisonnement étape par étape

Demandez au modèle de **raisonner par phases avant de répondre**. Des formules simples suffisent : « réfléchis étape par étape », « analyse d'abord, propose ensuite ». Le modèle décompose le problème et traite une partie à la fois, au lieu de sauter tout de suite à la conclusion.

Un exemple, le diagnostic d'un site lent :

```
Un site WordPress + WooCommerce est devenu lent ces dernières
semaines (TTFB > 3s sur les pages produit).

Avant de proposer des solutions, raisonne par phases :

1. Liste les causes les plus probables d'une dégradation du TTFB
   sur WP/WooCommerce en production.
2. Pour chaque cause, indique comment la vérifier (outil gratuit,
   requête SQL, journal à contrôler).
3. Classe les causes par probabilité + facilité de vérification.
4. SEULEMENT APRÈS avoir terminé les trois étapes ci-dessus, propose
   un plan d'intervention en 5 étapes ordonnées.

Ne saute pas aux conseils génériques du genre "utilise un plugin de cache".
Je veux d'abord l'analyse diagnostique.
```

La numérotation en 4 phases empêche le modèle de prendre des raccourcis. L'avant-dernière ligne (« ne saute pas aux conseils génériques ») bloque la réponse la plus courante.

> L'**extended thinking** est la version du CoT intégrée au modèle, qui raisonne dans un bloc séparé avant de répondre. Sur Opus 5.5 et suivants, Sonnet 5.5 et suivants, Haiku 5.5 et sur les modèles Fable, il est toujours actif. Même `Alt+T` (`Option+T` sous macOS) ne le désactive pas.
>
> Dans Claude Code, vous avez deux leviers. Le premier est l'**effort** : vous le réglez avec `/effort` (section 4.5) et il vaut aussi pour les tours suivants. Le second est le mot **`ultrathink`**, que vous écrivez n'importe où dans le prompt. Depuis la v2.1.311, il porte ce seul tour à l'effort `xhigh`, puis on revient au niveau d'avant (dans VS Code, depuis la v2.1.316). Il fonctionne sur Opus 5.5 et suivants, Sonnet 5.5 et suivants, Haiku 5.5, Fable 5.1 et suivants : le mot se colore quand il a un effet. Sur les autres modèles, il ajoute seulement une instruction au prompt. Des formules comme « think hard » sont du texte normal.
>
> Le raisonnement reste replié dans l'interface. `Ctrl+O` ouvre le transcript ([section 4.7](04-commandes.md#47-les-raccourcis-clavier)), mais pour lire les résumés du thinking, vous devez régler `showThinkingSummaries: true` dans `settings.json`.

Le CoT écrit à la main sert encore quand le thinking est désactivé, ce qui est possible par exemple sur Opus 5, Sonnet 5 et Haiku 4.5. Dans ce cas, le [guide Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) conseille de faire raisonner Claude sur le problème et de demander la réponse finale dans un tag `<answer>`. Avec le thinking actif, en revanche, un simple « raisonne à fond » donne souvent plus qu'un plan écrit à la main. Le plan numéroté reste utile quand vous voulez décider vous-même de l'ordre de l'analyse que vous lirez dans la réponse.

Ne demandez pas pour autant au modèle de **transcrire son propre raisonnement interne**. Sur les modèles récents, les filtres de sécurité peuvent refuser la demande : ceux qui utilisent l'API reçoivent `stop_reason: "refusal"` avec la catégorie `reasoning_extraction`. Le [guide d'Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) conseille de laisser le raisonnement dans les blocs de thinking. Vous pouvez toujours demander une brève explication de la réponse ou un résumé de ce qu'il a fait.

>
> **Cela vaut la peine quand** : diagnostics, débogage, décisions d'architecture et autres travaux en plusieurs phases, où le risque est une réponse toute faite. Si le thinking est toujours actif et qu'il vous faut plus de raisonnement, augmentez l'effort ou utilisez `ultrathink`.
>
> **C'est du remplissage quand** : tâches simples et bien définies (« renomme cette fonction », « écris un test pour X »). Pour la [documentation de Claude Code](https://code.claude.com/docs/en/best-practices), « think step by step » est du texte normal. Il peut pousser un peu Claude, mais pas au-delà du niveau d'effort réglé (voir section 6.6).
>

#### 6.4.2 Few-Shot Prompting — apprendre par l'exemple

Au lieu de décrire le résultat, **montrez-le avec quelques exemples**. Le modèle reconnaît le schéma et l'applique à la nouvelle entrée. C'est la technique la plus efficace pour garder le même style sur des contenus récurrents et pour obtenir des formats difficiles à décrire avec des mots.

Un exemple, des FAQ sur un ton familier :

```
Je dois écrire des FAQ pour un site de produits pour la petite enfance.
Ton : proche, jamais paternaliste, quelques emojis mais avec
parcimonie. Réponse synthétique, max 3 lignes.

Je te donne deux exemples du ton que je veux :

❓ Quand puis-je commencer la diversification alimentaire ?
   Les recommandations pédiatriques italiennes parlent de 6 mois révolus,
   mais chaque bébé a son rythme 🌱. Parles-en toujours à ton
   pédiatre avant de commencer.

❓ Puis-je laver les biberons au lave-vaisselle ?
   Oui, si la température dépasse 60 °C. Mais pense à les
   stériliser à part une fois par semaine — le lave-vaisselle
   ne suffit pas à tout éliminer.

Maintenant écris-moi 5 FAQ dans le même ton sur ces sujets :
1. Stérilisation de la tétine
2. Allergies alimentaires dans les 12 premiers mois
3. Quand passer du lait maternel au lait de suite
4. Position de sommeil sécurisée
5. Vaccinations obligatoires 2026
```

Les deux exemples sont complets. Ils montrent le format (emoji, question, 2-3 lignes), le ton (proche mais responsable) et une règle jamais écrite : dans le doute, renvoyer au pédiatre.

Ici, le format est simple et deux exemples suffisent. Pour les cas plus complexes, le [guide Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) en conseille de trois à cinq. Ils doivent être proches du cas réel et assez différents pour couvrir les cas limites, sinon le modèle apprend des régularités que vous ne vouliez pas. Encadrez-les de tags `<example>` (plusieurs exemples dans `<examples>`), pour qu'ils ne se confondent pas avec les instructions.

>
> **Cela vaut la peine quand** : ton de voix, microcopy, fiches produit, FAQ, classifications avec vos propres étiquettes, formats difficiles à expliquer. En général, deux à cinq exemples bien choisis suffisent.
>
> **C'est du remplissage quand** : tâches techniques déjà claires avec des mots. Pour un test JUnit, il suffit d'indiquer la stack en une phrase : 2 exemples gaspillent du contexte. Évitez aussi les 8-10 exemples « par sécurité », parce que le modèle finit par les copier et perd en généralité.
>

#### 6.4.3 Panel d'experts (table ronde)

À mon avis, c'est la technique qui mérite le plus d'être apprise à fond. Vous simulez une **discussion entre spécialistes virtuels**, chacun avec son propre point de vue, et vous demandez au modèle de vous signaler les conflits. Elle sert quand vous devez décider et que vous voulez entendre aussi les objections qui ne vous viendraient pas à l'esprit. La synthèse finale compte peu : ce qui vous intéresse, ce sont les compromis que chaque choix implique.

Utilisez-la pour :

- **Choisir une stack** pour un nouveau projet (à « PHP+MySQL ou Node+PostgreSQL ? », chaque spécialiste répond différemment)
- **Évaluer une architecture** avant d'écrire le code
- **Mettre à l'épreuve une idée** qui vous semble bonne, pour découvrir où elle casse avant d'aller en production
- **Demander un avis** avant une décision qui a des conséquences (gros refactoring, migration de base de données, une bibliothèque qui entrera dans beaucoup de fichiers)
- **Comprendre un sujet** que vous connaissez peu, en écoutant plusieurs voix

Ce prompt est un modèle que vous pouvez réutiliser dans le développement logiciel :

```
Tu es dans une session dédiée exclusivement à analyser,
suggérer et éventuellement créer des fragments de code.
Comporte-toi comme si nous tenions un débat en
table ronde avec les experts virtuels suivants :

– Ingénieur informatique full stack
– Programmeur expert en PHP
– Programmeur expert en JavaScript, Node et React
– Database Administrator et Data Engineer
– Designer expert en UX
– Project Manager

Pour chaque question, je veux une réponse de chaque expert avec
sa propre opinion. S'il y a des observations discordantes,
signale-les-moi. Chaque proposition de code doit être expliquée et
commentée étape par étape.
```

Il fonctionne pour trois raisons :

- **Les points de vue sont différents.** Le full stack voit l'ensemble, PHP et JS la stack technique, le DBA les données, l'UX l'utilisateur final, le PM les délais et les priorités.
- **Les conflits sont demandés.** Sans « s'il y a des observations discordantes, signale-les-moi », le modèle tend à inventer un accord. Le désaccord est la partie la plus utile.
- **Le code doit être expliqué étape par étape.** Il est ainsi plus facile de repérer les propositions qui semblent justes et ne le sont pas.

Prenons un cas. Vous devez créer un tracker de tâches interne pour une équipe de 8 personnes. Vous avez trois voies : une app PHP+MySQL, une app Next.js + PostgreSQL ou un outil no-code. Vous lancez le prompt ci-dessus et vous continuez ainsi :

```
Question : pour un tracker de tâches interne (équipe de 8 personnes, ~500
tâches/mois, dashboard avec filtres et une API REST pour l'intégration
avec Slack), évaluez trois options :
1. App PHP+MySQL sur mesure
2. Next.js + PostgreSQL sur mesure
3. Outil no-code (Airtable, Notion, ClickUp)

Je veux les pour/contre de chacun de vous, et une recommandation
finale avec les principaux compromis explicités.
```

D'ordinaire, le full stack raisonne sur le coût de maintenance sur 3 ans, tandis que PHP et JS comparent l'expérience de développement. Le DBA soulève la question des migrations. L'UX rappelle que le no-code a déjà une interface excellente, que vous ne referez jamais aussi bien. Le PM dit : « À 8 personnes, ça ne vaut pas la peine d'écrire quoi que ce soit, prenez Notion ». C'est la voix que, seul, vous n'auriez pas écoutée.

>
> **Cela vaut la peine quand** : décisions d'architecture ou de stack avec de vrais pour et contre, que vous n'arrivez pas à peser seul.
>
> **C'est du remplissage quand** : questions qui n'ont qu'une seule réponse technique (« quelle est la complexité d'un quicksort ? »). Le débat allonge la réponse et n'ajoute rien.
>

#### 6.4.4 Context engineering : choisir ce qui entre dans la fenêtre

Vous pouvez bien formuler la demande, mais le modèle ne sait que ce que vous lui donnez. Il ne peut pas revoir une architecture sans voir le code, ni écrire une fiche produit sans les brand guidelines et les fiches existantes.

Le **context engineering**, c'est le choix de ce que vous mettez à la disposition du modèle avant la question : fichiers, exemples, documentation, captures d'écran. Si le contexte est propre et pertinent, même un prompt simple fonctionne bien.

Le terme s'est imposé à la mi-2025. Anthropic l'a défini dans l'article [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) du 29 septembre 2025. C'est l'ensemble des stratégies pour choisir et maintenir les meilleurs tokens pendant l'inférence. Tout ce qui entre dans la fenêtre compte : instructions système, outils, serveurs MCP, données externes, historique des messages. L'article le présente comme l'évolution naturelle du prompt engineering. La place des deux disciplines parmi les autres « ingénieries » de l'IA est le sujet de la [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering).

Dans le chat web, cela signifie charger des PDF, joindre des images et utiliser les Projects pour conserver briefs et fichiers de référence. Dans Claude Code, il passe par trois mécanismes :

- **`CLAUDE.md`** (voir chapitre 7) : le contexte du projet, avec la stack, les conventions et les règles, chargé à chaque session.
- **Auto Memory** (voir chapitre 7) : ce que Claude apprend et note de lui-même, valable aussi dans les sessions suivantes.
- **Subagents** (voir chapitre 12) : s'il y a beaucoup de documents, un subagent les lit et vous ne recevez que le résumé.

L'article d'Anthropic décrit trois techniques pour les tâches longues et, à part, le retrieval just in time. Vous les retrouvez toutes dans Claude Code :

- **Compaction** : près du seuil de compaction, la conversation est résumée et on repart du résumé. Dans Claude Code, c'est `/compact`, plus la compaction automatique que la CLI exécute d'elle-même (section 8.5).
- **Notes structurées** : l'agent écrit des notes hors de la fenêtre et les relit quand il en a besoin. C'est le principe de l'Auto Memory et des fichiers d'avancement que vous pouvez lui faire tenir.
- **Architectures à sub-agents** : des agents spécialisés travaillent sur des tâches délimitées, avec une fenêtre propre, et rendent une synthèse (section 8.6 et chapitre 12).
- **Retrieval just in time** : l'agent ne conserve que des références légères, comme des chemins de fichiers, des requêtes et des liens, et charge les données au moment où il en a besoin. Par exemple, il utilise `head` et `tail` pour lire une partie d'un gros fichier.

**Plus de contexte n'est pas automatiquement mieux.** L'article parle d'« attention budget » : l'attention du modèle est limitée et chaque token supplémentaire en consomme un peu. Mieux vaut donc chercher le plus petit ensemble de tokens utiles pour obtenir le résultat. La recherche de [Chroma sur le context rot](https://www.trychroma.com/research/context-rot) montre elle aussi que le modèle se dégrade quand le contexte grandit. Le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte) en parle.

>
> **Cela vaut la peine quand** : le résultat dépend d'éléments que le modèle ne connaît pas, comme la base de code, les brand guidelines, les schémas de base de données, les décisions passées. C'est presque toujours plus rentable qu'un prompt élaboré.
>
> **C'est du remplissage quand** : vous chargez tout, parce que le [context rot](08-contexte.md#81-ce-quest-le-contexte-et-pourquoi-il-compte) dégrade les réponses. Choisissez les fichiers pertinents pour la tâche, pas tout le dossier `vendor/` ni toute l'archive d'e-mails.
>

#### 6.4.5 Méta-prompting (le prompt pour le prompt)

Si la tâche est nouvelle ou complexe et que vous ne savez pas par où commencer, **demandez au modèle d'écrire le prompt** :

```
Dans le rôle d'Expert Prompt Engineer, tu dois m'aider à construire
un prompt efficace pour une autre session.

Objectif de la session future : [décris la tâche de façon brute]

Procède ainsi :
1. Analyse ma demande. Identifie les ambiguïtés et les
   informations manquantes.
2. Pose-moi 3-5 questions de clarification. Attends mes réponses.
3. Après mes réponses, écris-moi le prompt final complet,
   structuré avec contexte/tâche/contraintes/format de sortie.

Commence par les questions.
```

Le modèle n'écrit pas le prompt tout de suite, parce qu'il lui manque des informations. Il vous pose d'abord les questions, et ce sont souvent justement celles auxquelles vous n'aviez pas pensé.

>
> **Cela vaut la peine quand** : tâche nouvelle ou vague, domaine que vous ne connaissez pas, brief marketing à traduire en spécification technique. Cela convient aussi aux prompts à réutiliser, c'est-à-dire à promouvoir dans `CLAUDE.md` ou dans une skill.
>
> **C'est du remplissage quand** : vous savez déjà formuler la demande. Pour un refactoring banal, vous irez plus vite en l'écrivant en 30 secondes.
>

#### Tableau récapitulatif : quelle technique pour quel problème

| Technique | Problème qu'elle résout | Indice « c'est la bonne » |
|---|---|---|
| **Anatomie 4+1** | Sortie vague, générique, inutilisable | Vous devez seulement être plus précis |
| **Délimiteurs de type XML** | Prompt long où le modèle confond les sections | Vous avez 3 blocs différents ou plus dans le prompt |
| **Chain of Thought** | Réponses qui sautent les étapes intermédiaires | Décision complexe, en plusieurs phases ; avec le thinking actif, d'abord l'effort ou `ultrathink` |
| **Few-Shot** | Sortie qui ne respecte pas un style précis | Vous avez 2-5 exemples du style voulu |
| **Panel d'experts** | Décision importante aux pour et contre peu clairs | Vous voulez entendre des voix différentes, pas une synthèse |
| **Context Engineering** | Le modèle ne connaît pas votre contexte | Vous avez des documents de référence à charger |
| **Méta-prompting** | Vous ne savez pas bien par où commencer | Tâche nouvelle, vague, à formaliser |

En 2026, ce qui rapporte le plus, ce sont les instructions explicites, le contexte soigné et les exemples, quand le format les exige. Un CoT écrit partout, un panel sur des questions fermées ou le méta-prompting sur des tâches banales ajoutent des tokens et dégradent souvent le résultat.

### 6.5 Les spécificités de Claude Code par rapport au chat

Par rapport au chat, trois choses changent dans Claude Code :

- **Tool use** : le prompt peut déclencher des actions. « Cherche toutes les fonctions qui utilisent `mysql_query` » produit en chat une suggestion. En CLI, Claude cherche vraiment dans les fichiers et vous donne la liste réelle.
- **Plan Mode** (voir chapitre 5) : il sépare la planification de l'exécution. Pour les tâches non banales, c'est la façon la plus sûre de formuler des demandes risquées.
- **`CLAUDE.md` et skills** : les prompts qui fonctionnent ne se réécrivent pas à chaque fois. Ils deviennent des instructions permanentes dans `CLAUDE.md` (voir chapitre 7) ou des skills (voir chapitre 10). La section 6.9 explique comment choisir.

### 6.6 Les modèles de génération 5 : ce qu'il faut retirer des prompts et ce qu'il faut ajouter

À partir d'Opus 4.7, les modèles suivent les instructions à la lettre : ils font ce que vous écrivez, pas ce que vous vouliez dire. Cela vaut aussi pour les vieilles instructions. Une ligne que vous aviez mise dans le `CLAUDE.md` pour corriger le défaut d'un autre modèle est encore exécutée aujourd'hui, et parfois elle dégrade le résultat. Avec un nouveau modèle, on commence donc par retirer.

Anthropic publie un guide des prompts pour chaque modèle récent. Les derniers sont ceux d'[Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), de [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) et de [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2). La façon de les utiliser dépend de votre façon de travailler :

- **Si vous appelez l'API**, les textes prêts à l'emploi des guides sont pour vous. Vous les ajoutez au system prompt de votre application, mais seulement si vous voyez le défaut qu'ils corrigent.
- **Si vous utilisez Claude Code**, inutile de les copier. Le guide d'Opus 5.6 le précise : Claude Code construit lui-même les requêtes et les prompts. Ce qui vous est utile, c'est la description des comportements, pour mieux écrire chaque demande, choisir l'effort et nettoyer le `CLAUDE.md`.

Les prompts qui fonctionnent déjà se gardent : les guides d'Opus 5.6 et de Sonnet 5.6 conseillent de ne changer que ce que vous voyez mal tourner. Les conseils pour chaque modèle sont dans les fiches de l'[Annexe D](annexe-d-modeles.md#annexe-d--chronologie-des-modèles). Voici six points à vérifier avec tous.

**Retirez les vérifications génériques.** Opus 5 vérifie son propre travail sans que vous le lui demandiez. Des formules comme « double-check your answer » ou « use a subagent to verify » ajoutent un second contrôle : vous dépensez plus de tokens et la qualité reste la même. [Son guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) dit de les retirer, pas de les réécrire. Gardez en revanche les contrôles qui peuvent s'exécuter, comme « les tests doivent passer » ou « `npm run build` doit se terminer sans erreur ». Ils disent au modèle quand il a fini. À l'effort `low`, ils sont encore plus utiles, parce que les modèles Sonnet récents y vérifient moins leur propre travail.

**Délimitez le périmètre.** Opus 5 peut ajouter des étapes que vous n'avez pas demandées. Sonnet 5.5 ajoute volontiers des tests et de la documentation, Sonnet 5.6 peut faire d'autres modifications. Si le travail est délimité, écrivez-le dans la demande : « fais la plus petite modification qui résout le problème ; le reste, propose-le ». Savoir à qui appartient le code compte aussi. Si vous dites à Fable 5.2 que le dépôt est à lui, il élimine plus de doublons, mais il touche aussi à des parties que vous n'avez pas mentionnées.

Pour ceux qui utilisent l'API, le guide d'Opus 5 propose ce texte. Dans Claude Code, vous pouvez en adapter une ligne dans le `CLAUDE.md`, si le modèle élargit le travail à chaque session :

```
Deliver what was asked, at the scope intended. Make routine
judgment calls yourself, and check in only when different
readings of the request would lead to materially different
work. If the request seems mistaken or a better approach
exists, say so in a sentence and continue with the task as
asked rather than quietly narrowing, widening, or transforming
it. Finish the whole task, and stop short of actions that are
clearly beyond what was asked.
```

**Demandez la longueur qu'il vous faut.** Opus 5 écrit des réponses et des documents plus longs que les modèles précédents. Opus 5.6 est plus concis qu'Opus 5.5 et, dans de rares cas, laisse de côté des détails utiles. L'effort ne résout rien : il règle combien le modèle réfléchit, pas combien il écrit. Indiquez une limite de mots, ou demandez « rapporte tous les points, même mineurs ». Pour les documents, le guide d'Opus 5 suggère :

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**Dans les reviews, demandez tout et filtrez ensuite.** Opus 5 trouve beaucoup de vrais bugs. Mais si le prompt dit « signale seulement les problèmes graves », il le prend à la lettre et en rapporte moins. Faites-vous donner tous les problèmes et filtrez-les dans une seconde étape, comme dans le cas 3 de la section 6.7 avec le champ `severity`.

**Réglez l'effort, ne demandez pas de réfléchir plus ou moins.** Dans Claude Code, les modèles actuels partent de `medium` (section 1.5). Le même nom n'indique pas la même quantité de raisonnement sur des modèles différents : quand vous changez de modèle, repartez de la valeur par défaut et essayez aussi `low`. La commande est `/effort` (chapitre 4).

Montez à `high` ou `xhigh` quand il est facile d'oublier un cas limite, par exemple avec un bug dans du code que vous n'avez pas écrit. N'utilisez `max` que pour les problèmes difficiles : sur le travail normal, il coûte plus cher et souvent ne donne rien de plus. Les phrases comme « réponds sans raisonner » ne sont pas fiables : sur Fable 5.2, elles n'arrêtent pas le thinking à partir de `medium`.

**Décrivez les mises à jour que vous voulez recevoir.** Opus 5 raconte chaque étape. Opus 5.6, Sonnet 5.6 et Fable 5.2 peuvent au contraire se mettre au travail sans vous dire ce qu'ils vont faire. Si vous voulez le savoir, demandez-le : « avant de commencer, dis-moi en une phrase ce que tu vas faire ». Si vous voulez approuver le plan avant qu'il ne touche aux fichiers, utilisez le Plan Mode (chapitre 5).

Quand vous changez de modèle, relisez le `CLAUDE.md` et les skills et cherchez trois choses :

- les formules comme « revérifie », « vérifie deux fois », « réfléchis attentivement » ;
- les demandes de ne signaler que les problèmes graves ;
- les interdictions absolues nées d'un cas particulier. Fable 5.2 prend chaque « jamais » à la lettre : écrivez quand la règle s'applique et pourquoi.

Ces indications viennent des tests d'Anthropic. Essayez-les sur votre travail avant de les adopter.

### 6.7 Exemples avant/après

Trois cas réalistes de développement, en version vague et en version structurée.

**Cas 1 : refactoring**

Avant :

```
Refactore cette fonction pour la rendre plus lisible
```

Après :

```
Contexte : code TypeScript d'une app Node, fonction qui gère
le login auth. Style du projet : PSR-style mais pour TS, max 60 lignes
par fonction, pas de ternaires imbriqués, early returns de préférence.

Tâche : refactoring de la fonction `authenticateUser` ci-dessous.

Contraintes :
- Garde exactement la même signature publique et le même
  comportement (les tests doivent continuer à passer).
- Découpe la fonction en 2-3 fonctions helper privées si nécessaire.
- Remplace les if imbriqués par des early returns.
- Pas de nouvelles bibliothèques externes.

Format de sortie : 1) bloc TypeScript avec le nouveau code,
2) bref récapitulatif à puces de ce que tu as changé et pourquoi.
```

**Cas 2 : génération de tests**

Avant :

```
Écris les tests pour cette fonction
```

Après :

```
Contexte : Vitest, module de validation d'e-mail TypeScript (voir
fonction ci-dessous).

Tâche : écris une suite de tests Vitest pour `validateEmail`.

Contraintes :
- Couverture : tous les return path de la fonction
- Tests de cas limites : e-mail vide, trop long (>254), format
  invalide (pas de @, @ multiples, pas de TLD), TLD numérique
- Pas de snapshot test
- Utilise `describe` pour regrouper par scénario, `it` pour les cas

Format de sortie : seulement un bloc de code TS, aucune explication.
```

**Cas 3 : sortie structurée pour un pipeline**

Avant :

```
Analyse cette fonction et dis-moi si elle a des problèmes de sécurité
```

Après :

```
Contexte : code review pre-commit, la sortie sera parsée par un
script Python pour insérer les findings dans un rapport.

Tâche : analyse la fonction PHP ci-dessous pour des problèmes de sécurité
(SQL injection, XSS, nonce manquant, capability check, secrets
en dur).

Contraintes :
- Signale tous les problèmes que tu trouves, même à severity basse :
  le filtre est appliqué par le script en aval
- Pour chaque finding : severity (critical/high/medium/low), ligne,
  explication, correction conseillée

Format de sortie : SEULEMENT du JSON, aucun texte avant ou après, schéma :

{
  "findings": [
    {
      "severity": "critical" | "high" | "medium" | "low",
      "line": <number>,
      "type": "<sql_injection | xss | missing_nonce | ...>",
      "description": "<string>",
      "suggested_fix": "<string>"
    }
  ],
  "summary": {
    "critical": <number>,
    "high": <number>,
    "medium": <number>,
    "low": <number>
  }
}
```

La première contrainte demande tous les problèmes, même mineurs. Avec « signale seulement les problèmes graves », le modèle en rapporterait moins. Le champ `severity` permet au script de filtrer ensuite (voir section 6.6).

### 6.8 Les anti-patterns courants

Voici les erreurs les plus fréquentes :

- **Hope Coding** : « écris-moi une description produit », « corrige ce bug », « refactore cette fonction ». Il manque le contexte, les contraintes et le format, donc le résultat est aléatoire.
- **Plusieurs tâches dans un prompt** : « refactore la fonction, écris les tests, mets à jour la documentation et commite ». Le modèle peut en négliger une et la qualité de chacune baisse. Mieux vaut une tâche à la fois.
- **S'en remettre au rôle comme raccourci** : « agis comme un senior engineer » complète un bon prompt, il ne le remplace pas.
- **Contexte trop long ou chaotique** : 50 fichiers chargés « par sécurité », 200 lignes de logs sans rapport, un projet entier quand une synthèse suffisait. Le modèle se dégrade (chapitre 8).
- **Ambiguïté dans les contraintes** : « pas trop long », « sur un ton adapté ». Écrivez des contraintes mesurables : « max 100 lignes », « ton proche comme dans les exemples ci-dessous ».
- **Instructions de vérification héritées** : « revérifie toujours la réponse », « vérifie deux fois avant de conclure ». Avec les modèles qui se contrôlent eux-mêmes, elles ne font qu'augmenter la consommation (section 6.6). Les contrôles exécutables, comme les tests à faire passer, restent valables.
- **Ne pas documenter les prompts qui fonctionnent** : les réécrire est du temps perdu (voir 6.9).

### 6.9 Promouvoir un prompt : quand il va dans CLAUDE.md ou dans une skill

Un prompt qui fonctionne peut avoir trois destinations :

- **Aucune** : vous le réécrivez quand il le faut. Cela convient aux tâches occasionnelles.
- **`CLAUDE.md`** (voir chapitre 7) : il est chargé à chaque session. C'est la place des règles qui valent toujours dans le projet, comme les conventions de code, les commandes de build et les interdictions.
- **Skill** dans `.claude/skills/` (voir [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) : c'est la place des workflows récurrents, que vous lancez avec une seule commande et qui ne servent pas dans chaque prompt.

Il y a deux règles pratiques. **Une correction s'enregistre à la deuxième fois** : elle coûte une ligne dans `CLAUDE.md` et évite une erreur. **Un prompt de travail devient une skill à la troisième**, parce qu'une skill doit être écrite et entretenue.

Les commandes slash personnalisées de `.claude/commands/` fonctionnent encore, mais elles ont été intégrées aux skills. Pour les différences et la migration, voir la [section 15.6](15-workflows-avances.md#156-les-commandes-slash-personnalisées).

### 6.10 Bibliothèque de prompts : archivage et versionnement

Les prompts qui fonctionnent méritent une archive. Quelques habitudes suffisent :

- **Un dossier** `prompts/` avec un fichier par prompt : `code-review-php.md`, `refactor-typescript.md`, etc. Un fichier Markdown unique ou Notion conviennent aussi.
- **Une fiche** pour chaque prompt : cas d'usage, texte, problèmes connus.
- **Les versions** : quand vous modifiez un prompt, conservez la version précédente avec un suffixe (`-v1.md`, `-v2.md`) et notez ce qui a changé et pourquoi.
- **Les échecs** : quand un prompt se trompe, notez le cas : il vous servira à l'améliorer.

Les prompts que vous utilisez le plus souvent dans Claude Code peuvent devenir des skills ([section 6.9](#69-promouvoir-un-prompt-quand-il-va-dans-claudemd-ou-dans-une-skill)).

---

> ← [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) | [Sommaire](README.md) | [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) →
