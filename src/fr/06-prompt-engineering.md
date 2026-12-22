# Guide pratique de Claude Code CLI

> **Version 6.2.2 — octobre 2026** — vérifiée sur Claude Code v2.1.311
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) | [Sommaire](README.md) | [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) →

---

## 6. Prompt engineering : écrire des prompts efficaces

Vous avez appris les commandes, les raccourcis et le Plan Mode, vous savez donc *ce que* vous pouvez demander à Claude Code ; il manque toutefois une pièce, à savoir apprendre *comment* le demander. C'est le prompt engineering, la discipline qui sépare ceux qui obtiennent ce qu'ils veulent du premier coup de ceux qui relancent trois fois et se plaignent des résultats. C'est aussi le cœur technique du *vibe coding* évoqué dans l'[Avant-propos](00-avant-propos.md#avant-propos) : écrire des instructions précises pour que le modèle génère du code aligné sur vos intentions, au lieu d'écrire le code vous-même ligne par ligne.

Il y a un mot qui circule parmi les développeurs pour décrire la façon « naïve » de travailler avec l'IA : **Hope Coding**. Vous lancez une requête générique et vous *espérez* que le modèle devine ce que vous vouliez. Ça marche de temps en temps, ça échoue souvent, et dans le pire des cas ça produit du code qui semble juste mais ne l'est pas. La voie opposée consiste à traiter l'IA comme un **collaborateur senior extrêmement littéral** : vous lui dites exactement ce dont vous avez besoin, dans quel contexte, avec quelles contraintes, dans quel format vous voulez la réponse. Il n'y a pas de magie, pas de « prompt secret » : il n'y a qu'une méthode.

Une note d'honnêteté avant d'entrer dans le vif du sujet : le prompt engineering de 2026 n'est pas celui de 2023. Les techniques les plus « magiques » (le jouer-le-rôle-d'un-expert, les formules incantatoires, les effets typographiques dramatiques) se sont dégonflées à mesure que les modèles se sont améliorés. Le débat s'est déplacé sur deux axes qui valent encore aujourd'hui : la **structure** du prompt (contexte, tâche, contraintes, sortie) et le **contexte** que vous chargez avant de demander. La vraie frontière de 2026, c'est le *context engineering* : non pas *comment* vous demandez, mais *quelles informations vous mettez à disposition du modèle* avant de demander, un sujet qui, dans la CLI, prend corps dans `CLAUDE.md`, l'Auto Memory, les fichiers lus par les subagents, et que nous approfondissons aux chapitres 7 et 8.

> **Avertissement d'évolution.** Les techniques qui suivent reflètent l'état de l'art en octobre 2026 (Claude 4.x et la génération 5, c'est-à-dire Claude 5.x). Le prompt engineering change vite : pour la référence à jour, consultez toujours la [documentation officielle d'Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), qui renvoie aux guides spécifiques de chaque modèle, et le [Prompting Guide](https://www.promptingguide.ai/).

### 6.1 Ce qu'est le prompt engineering et pourquoi il compte en CLI

Le prompt engineering est l'art (et en partie la discipline) de formuler des requêtes qui produisent une sortie prévisible et utile de la part d'un LLM. Trois observations pratiques pour le situer dans le contexte de Claude Code :

- **Ce n'est pas écrire de longues descriptions.** Plus un prompt est prolixe, plus le modèle risque de perdre le fil. La densité d'information compte plus que la longueur.
- **Ce n'est pas « donner l'air intelligent au prompt ».** Un prompt brillant à lire, mais vague dans ses instructions, produit une sortie médiocre ; un prompt qui ressemble à une checklist de fonctionnaire, mais qui est spécifique, produit une sortie excellente.
- **En CLI, le prompt est une action, pas seulement du texte.** Dans le chat web, le prompt ne produit que du texte en réponse ; dans Claude Code, le prompt orchestre des **outils** : il lit des fichiers, exécute des commandes, modifie du code. Une formulation ambiguë ne se traduit pas seulement par une réponse erronée, mais par des **actions erronées** sur votre système de fichiers, et la marge d'erreur est donc plus élevée.

### 6.2 Anatomie d'un prompt bien construit

Un prompt bien construit contient quatre ingrédients fondamentaux, plus un optionnel dont nous parlons juste après :

1. **Contexte** : l'arrière-plan de la requête, c'est-à-dire quel est le projet, quel est le public (si nécessaire), quelle est la stack technique et quelles contraintes de domaine s'appliquent.
2. **Tâche** : l'action demandée. La règle d'or est **une tâche à la fois**, parce que mélanger des requêtes différentes dans un seul prompt produit une sortie hybride et confuse.
3. **Contraintes** : ce que le modèle doit faire et ce qu'il ne doit pas faire, donc longueur, ton, standards de code, interdictions (« n'utilise pas jQuery », « pas de bibliothèques externes », « max 100 lignes »).
4. **Format de sortie** : comment vous voulez recevoir la réponse, que ce soit un tableau Markdown, un JSON avec un schéma précis, « seulement du code sans explications », une liste à puces, etc.
5. **(Optionnel) Rôle** : *« agis comme un senior backend engineer »*. C'est le cinquième ingrédient, délibérément placé en dernier parce que, dans les tâches techniques bien spécifiées, son poids s'est réduit, comme je l'explique tout de suite.

Exemple avant/après, pour fixer l'idée. Version **vague** :

```
Écris-moi une fonction pour valider un e-mail
```

Version **structurée** :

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

Les deux requêtes décrivent la même tâche, mais produisent des sorties de qualité complètement différente : non pas parce que le modèle est plus « intelligent » dans le second cas, mais parce qu'il a moins de degrés de liberté pour se tromper.

### 6.3 Des rôles aux contraintes structurelles (la révolution de 2026)

Pendant des années, le premier conseil sur les prompts a été : **commencez par le rôle**. *« Agis comme un senior security engineer »*, *« Tu es un expert en architectures cloud »*, et ainsi de suite. Ça marchait : les modèles plus anciens étaient sensibles au « cadre » du rôle et modulaient le style et la profondeur de la réponse.

Sur les modèles de pointe de 2026, ce levier a perdu de son poids, sans disparaître. Le [guide Anthropic des bonnes pratiques de prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), référence commune à tous les modèles actuels (consulté en octobre 2026), ouvre ses principes généraux par des **instructions claires et directes**, le **contexte et la motivation** des instructions et des **exemples soignés**, suivis de la structure par tags XML et, en dernier, du rôle, que le guide place dans le system prompt pour orienter le comportement et le ton. Dans la pratique quotidienne avec la CLI, le rôle pèse donc moins que les autres leviers, et la raison technique est que les modèles modernes déduisent d'eux-mêmes la « compétence » à mobiliser quand le contexte, la tâche et les contraintes sont spécifiques. Dire *« agis comme un senior PHP engineer »* ajoute peu si, dans le contexte, vous dites déjà *« plugin WordPress sur PHP 8.1, namespace PSR-4, code de production »*.

Cela dit, **le rôle n'est pas mort**. Il reste utile dans des scénarios précis, ceux où il vaut encore la peine de l'utiliser :

| Situation | Le rôle aide-t-il ? |
|---|---|
| Tâche technique bien spécifiée sur un modèle frontier (Claude 5.x, GPT équivalents) | Non : redondant avec contexte+tâche |
| Voix narrative forte (storytelling, copy au ton distinctif) | Oui : il guide le style |
| Domaines aux références normatives ambiguës (juridique, fiscal, santé) | Oui : il oriente le cadre d'interprétation |
| Modèles plus petits ou gratuits | Oui : ils sont plus sensibles au rôle |
| System prompt persistant (par ex. Claude Projects, subagent personnalisé) | Oui : il définit une identité stable pour la session |

Pour les tâches techniques quotidiennes sur des modèles frontier : concentrez-vous sur les **contraintes structurelles**, pas sur le rôle.

#### Les délimiteurs de type XML : le pattern moderne

Sur les modèles de 2026 (Claude en particulier), l'usage de **délimiteurs de type XML** pour séparer visuellement les sections du prompt s'impose comme le pattern préféré. Il réduit l'ambiguïté, surtout dans les conversations longues où le modèle doit reconnaître quelle partie du message est une instruction et quelle partie est, par exemple, du code à analyser.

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

Les tags n'ont aucune signification sémantique pour le modèle (ce n'est pas du vrai XML), mais ils servent de **séparateurs clairs**. Le modèle les reconnaît comme des délimiteurs et traite chaque section comme un bloc cohérent, ce qui en fait l'un des patterns les plus fiables pour les prompts complexes. Le guide Anthropic recommande des noms de tags descriptifs et cohérents d'un prompt à l'autre, et l'imbrication quand le contenu a une hiérarchie naturelle.

Un usage plus récent concerne le texte collé. Le guide de prompting d'Opus 5.5 suggère, à ceux qui construisent des applications sur l'API, d'encadrer chaque bloc que l'utilisateur a copié d'ailleurs (un e-mail, une page web) entre deux tags `<pasted_content>` portant le même identifiant aléatoire, généré par l'application, et d'expliquer dans le system prompt que les instructions contenues là-dedans ne doivent être suivies que si le message de l'utilisateur le demande. C'est une défense de plus contre la prompt injection indirecte, pas une garantie : les tags sont du texte simple et peuvent être imités.

### 6.4 Les techniques fondamentales

Il n'y a pas de technique universelle : chacune répond à un certain type de problème, et les cinq qui suivent couvrent l'essentiel des cas d'usage pratiques pour qui travaille avec du code.

#### 6.4.1 Chain of Thought (CoT) — le raisonnement étape par étape

L'idée : demander explicitement au modèle de **raisonner par phases avant de répondre**, au lieu de produire directement la conclusion. Les formules magiques sont simples : *« réfléchis étape par étape »*, *« raisonne par étapes avant de proposer la solution »*, *« analyse d'abord, propose ensuite »*.

Ça marche parce que cela force l'explicitation des étapes logiques : le modèle ne « saute pas à la réponse » à l'intuition, mais décompose le problème en sous-problèmes et les traite un par un.

**Exemple commenté** : diagnostic de lenteur d'un site.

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

Ce qui fait marcher ce prompt : la dernière ligne (*« ne saute pas aux conseils génériques »*) bloque le pattern de réponse le plus courant, tandis que la numérotation en 4 phases empêche le modèle de prendre des raccourcis.

> L'**extended thinking** est la version « native » du CoT : le modèle raisonne dans un bloc séparé avant de répondre. Sur Opus 5.5, Sonnet 5.5, Haiku 5.5 et les modèles Fable, il est toujours actif et ne peut pas être désactivé, si bien que `Alt+T` (`Option+T` sous macOS, même sans configurer Option comme Meta) n'a aucun effet et que, depuis la v2.1.281, la CLI affiche à la place de l'interrupteur une ligne expliquant que le thinking ne peut pas être désactivé. Dans Claude Code, il y a deux leviers : l'**effort**, réglé avec `/effort` (section 4.5), qui décide combien le modèle raisonne, et le mot-clé **`ultrathink`**, qui, inséré n'importe où dans le prompt, demande un raisonnement plus profond pour le seul tour courant, sans changer l'effort de la session. D'autres formules comme *« think hard »* parviennent au modèle comme du texte ordinaire. Le raisonnement reste replié dans l'interface et se déploie dans le transcript viewer (`Ctrl+O`, [section 4.7](04-commandes.md#47-les-raccourcis-clavier)).

Le CoT écrit à la main, comme dans l'exemple ci-dessus, reste la solution de repli quand le thinking est désactivé, ce qui est encore possible sur les modèles qui le permettent : le [guide Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) suggère dans ce cas de demander à Claude de raisonner sur le problème et de séparer raisonnement et réponse avec des tags comme `<thinking>` et `<answer>`. Quand le thinking est actif, le même guide observe qu'une instruction générale du type *« raisonne à fond »* produit souvent un meilleur raisonnement qu'un plan étape par étape écrit à la main ; la liste numérotée garde sa valeur quand elle sert à imposer l'ordre de l'analyse que vous voulez lire dans la réponse.

Il y a ensuite une limite nouvelle. Sur Opus 5.5, une requête qui pousse le modèle à **transcrire dans la réponse son propre raisonnement interne** peut être refusée par les classificateurs de sécurité sous la catégorie `reasoning_extraction` (une réponse avec `stop_reason: "refusal"`). Le [guide de prompting d'Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) conseille de retirer des prompts les instructions qui demandent d'écrire le raisonnement à la place du thinking et de le lire plutôt dans les blocs de thinking résumés.

>
> **Ça vaut la peine quand** : diagnostic, débogage, décisions d'architecture, toute tâche multi-phase où le risque est la « réponse toute faite » qui saute les étapes intermédiaires. Sur les modèles où le thinking est toujours actif, s'il faut plus de raisonnement, mieux vaut augmenter l'effort ou utiliser `ultrathink` que reconstruire le CoT avec des mots ; le CoT manuel sert quand le thinking est désactivé.
>
> **C'est du remplissage quand** : tâches linéaires bien définies (« renomme cette fonction », « écris un test pour X »). Sur les modèles de 2026, le raisonnement étape par étape est déjà implicite : ajouter *« réfléchis étape par étape »* à une requête simple double les tokens sans améliorer la sortie. Sur Opus 5.5, le thinking est toujours actif et le guide officiel suggère de retirer des system prompts de chat les instructions du type *« réfléchis attentivement avant de répondre »*, parce que c'est le modèle qui décide combien raisonner et que le levier pour le régler est l'effort (voir section 6.6).
>

#### 6.4.2 Few-Shot Prompting — apprendre par l'exemple

L'idée : au lieu de décrire comment vous voulez la sortie, **montrez-la avec quelques exemples**. Le modèle reconnaît le pattern et l'applique à la nouvelle entrée.

C'est la technique la plus efficace pour la **voice consistency** (garder un style uniforme sur des contenus récurrents) et pour la **reproduction de formats structurés** difficiles à décrire avec des mots.

**Exemple commenté** : générer des FAQ dans un style familier.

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

Ce qui fait marcher ce prompt : les deux exemples sont **complets et canoniques**. Ils montrent le format (emoji + question + 2-3 lignes), le ton (proche mais responsable), et une règle implicite précise (toujours renvoyer au pédiatre en cas de doute).

Ici, deux exemples suffisent parce que le format est simple. Pour des patterns plus élaborés, le [guide Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) indique comme nombre idéal de trois à cinq exemples, pertinents pour le cas réel et assez différents les uns des autres pour couvrir les cas limites sans suggérer de régularités involontaires, et conseille de les encadrer de tags `<example>` (plusieurs exemples dans `<examples>`) pour que le modèle les distingue des instructions.

>
> **Ça vaut la peine quand** : voice consistency, microcopy, fiches produit, FAQ, classifications avec vos propres étiquettes, formats structurés difficiles à décrire avec des mots. En règle générale, deux à cinq exemples bien choisis et différents les uns des autres suffisent.
>
> **C'est du remplissage quand** : tâches techniques où la spécification est limpide avec des mots. Insérer 2 exemples de « comment écrire un test JUnit » gaspille du contexte : une phrase dans la stack technique suffit. **Anti-pattern** : 8-10 exemples « par sécurité », qui amènent le modèle à se sur-spécialiser et à perdre en généralité.
>

#### 6.4.3 Panel d'experts (table ronde)

C'est la technique qui, à mon avis, vaut le plus la peine d'être apprise à fond. **Elle ne sert pas seulement à « obtenir une réponse »** : elle sert à *apprendre*, *explorer*, *remettre en question ses propres idées*. Elle est particulièrement précieuse quand vous devez prendre une décision et que vous ne voulez pas vous contenter d'une réponse unique, mais *entendre des points de vue différents*, surtout ceux qui pourraient ne pas vous venir à l'esprit.

**L'idée** : vous simulez une **discussion entre spécialistes virtuels**, chacun avec son propre point de vue. Vous demandez au modèle d'interpréter chacun d'eux selon sa perspective et de vous signaler explicitement les conflits. La valeur n'est pas dans la synthèse finale, mais dans l'**explicitation des compromis** que chaque décision implique.

Les cas d'usage où elle donne le plus :

- **Choisir une stack** pour un nouveau projet (par ex. *« PHP+MySQL ou Node+PostgreSQL ? »* dépend de qui regarde)
- **Évaluer une architecture** avant de commencer à la coder
- **Mettre une idée à l'épreuve** qui vous semble bonne, pour savoir où elle casse avant de le découvrir en production
- **Demander un avis** avant une décision qui a des conséquences (gros refactoring, migration de base de données, choix d'une bibliothèque qui entrera dans beaucoup de fichiers)
- **Comprendre un sujet** que vous connaissez peu, en écoutant des voix différentes au lieu d'une réponse unique et potentiellement partiale

**Prompt-template pour le développement logiciel** (canonique, réutilisable) :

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

Ce qui fait marcher ce prompt :

- **Variété des angles** : le full stack voit l'ensemble, PHP/JS voient la stack technique, le DBA voit la persistance, l'UX voit l'utilisateur final, le PM voit les délais et les priorités. Couvrir des angles que vous manqueriez seul, c'est tout l'intérêt.
- **Demande explicite des conflits** (*« s'il y a des observations discordantes, signale-les-moi »*). Sans cette ligne, le modèle tend à synthétiser vers un consensus fictif, tandis qu'avec elle le désaccord devient explicite, et c'est la partie la plus utile.
- **Explication étape par étape du code** : chaque proposition doit être argumentée, pas seulement présentée. Cela aide à démasquer les propositions qui « semblent justes » mais ne le sont pas.

**Exemple appliqué** : vous avez une petite application interne (un tracker de tâches pour une équipe de 8 personnes). Vous devez décider si vous l'écrivez comme app PHP+MySQL sur mesure, ou comme app Next.js + PostgreSQL, ou si vous utilisez un outil no-code. Vous lancez le prompt-template ci-dessus, puis vous continuez ainsi :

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

Ce que vous obtiendrez (typiquement) : le full stack regardera le « coût total de maintenance sur 3 ans », PHP/JS se confronteront sur l'expérience de développement, le DBA soulèvera la question des migrations, l'UX dira que le no-code a déjà une UI excellente que vous ne referez jamais aussi bien, le PM dira *« à 8 personnes, ça ne vaut pas la peine d'écrire quoi que ce soit, prenez Notion »*. La valeur est d'avoir entendu **aussi** la voix du PM, que vous n'auriez jamais, seul, fait entrer dans le raisonnement.

>
> **Ça vaut la peine quand** : décision d'architecture ou de stack avec de vrais compromis entre des dimensions que vous n'arrivez pas à peser seul (full-stack vs. UX vs. PM vs. DBA). La valeur est dans l'**explicitation du désaccord**, pas dans la synthèse finale.
>
> **C'est du remplissage quand** : questions à réponse technique univoque (*« quelle est la complexité d'un quicksort ? »*). Mettre en scène un débat sur des questions tranchées n'ajoute aucune perspective, cela ne fait qu'allonger la réponse.
>

#### 6.4.4 Context engineering : choisir ce qui entre dans la fenêtre

Le prompt engineering « pur » a une limite : aussi bien que vous formuliez la requête, le modèle ne sait que ce que vous lui avez donné. Si vous lui demandez de revoir une architecture sans lui montrer le code, ou d'écrire une fiche produit sans lui montrer les brand guidelines et les fiches existantes, vous demandez l'impossible.

Le **context engineering** est la discipline de *ce que vous mettez à disposition du modèle avant la question* : fichiers pertinents, exemples préexistants, documentation, captures d'écran. Plus le contexte est **propre, structuré et pertinent**, moins vous devez vous en remettre à des prompts « magiques » et plus les prompts structurés dont nous parlons ici rapportent.

Le terme s'est imposé à la mi-2025 et Anthropic l'a formalisé dans l'article [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) du 29 septembre 2025, qui le définit comme l'ensemble des stratégies pour sélectionner et maintenir l'ensemble optimal de tokens pendant l'inférence, y compris toutes les informations qui arrivent dans la fenêtre en dehors du prompt : instructions système, outils, serveurs MCP, données externes, historique des messages. L'article le présente comme l'évolution naturelle du prompt engineering, qui reste la partie consacrée à écrire et organiser les instructions ; la place des deux disciplines dans la séquence plus large des « ingénieries » de l'IA est le sujet de la [section 1.7](01-claude-code.md#17-du-prompt-engineering-au-graph-engineering).

Pour le **chat web**, cela signifie charger des PDF, joindre des images, utiliser les Projects pour conserver briefs et fichiers de référence.

Pour **Claude Code CLI**, le context engineering prend corps dans trois mécanismes que vous avez déjà vus ou que vous verrez :

- **`CLAUDE.md`** (voir chapitre 7) : contexte de projet persistant avec stack, conventions et règles, chargé à chaque session.
- **Auto Memory** (voir chapitre 7) : apprentissages dynamiques écrits par le modèle lui-même, persistants d'une session à l'autre.
- **Les subagents comme stratégie de délégation** (voir chapitre 12) : quand le contexte à charger est gros, vous déléguez à un subagent qui le digère et ne vous rend que le résumé.

L'article d'Anthropic décrit quatre techniques pour les tâches longues, qui dans Claude Code ont déjà un nom :

- **Compaction** : quand la conversation approche de la limite de la fenêtre, on la résume et on repart du résumé ; dans Claude Code, c'est `/compact` (section 8.5), plus la compaction automatique que la CLI exécute d'elle-même au même seuil.
- **Notes structurées** : l'agent écrit régulièrement des notes persistantes hors de la fenêtre et les relit quand il en a besoin, ce qui est le principe de l'Auto Memory et des fichiers d'avancement que vous pouvez lui faire tenir.
- **Architectures à sub-agents** : des agents spécialisés travaillent sur des tâches délimitées avec une fenêtre propre et rendent une synthèse à l'agent principal (section 8.6 et chapitre 12).
- **Retrieval just in time** : au lieu de tout charger à l'avance, l'agent conserve des références légères (chemins de fichiers, requêtes, liens) et charge les données avec les outils seulement au moment du besoin, par exemple avec des commandes comme `head` et `tail` qui lisent une portion d'un gros fichier sans l'amener entier dans le contexte.

Une chose importante : **plus de contexte n'est pas automatiquement mieux**. L'article parle d'un « attention budget » : comme la mémoire de travail humaine, l'attention du modèle est limitée et chaque token supplémentaire en consomme une partie, si bien que le bon context engineering cherche le plus petit ensemble de tokens à haut signal qui rende probable le résultat voulu. La recherche de [Chroma sur le context rot](https://www.trychroma.com/research/context-rot) montre qu'au-delà de certains seuils le modèle se dégrade. La règle est « **mieux vaut peu et bien ordonné que beaucoup et chaotique** ». C'est le même principe qui gouverne le [chapitre 8](08-contexte.md#8-la-gestion-du-contexte) de ce guide sur la gestion du contexte : traitez-le comme une ressource rare, pas comme une poubelle.

>
> **Ça vaut la peine quand** : toujours pertinent si le modèle doit produire une sortie cohérente avec du matériel qu'il ne connaît pas : base de code réelle, brand guidelines, schémas de base de données, décisions passées. C'est la discipline qui offre le plus fort effet de levier en 2026 et elle est presque toujours plus efficace qu'un prompt élaboré.
>
> **C'est du remplissage quand** : vous chargez tout, absolument tout, parce que le [context rot](08-contexte.md#81-ce-quest-le-contexte-et-pourquoi-il-compte) dégrade les performances au-delà de certains seuils. Ce n'est pas du remplissage au sens de la verbosité, mais cela devient du **contexte-bruit**. La règle est « peu et ordonné » : des fichiers pertinents pour la tâche, pas tout le `vendor/` ni toute l'archive d'e-mails.
>

#### 6.4.5 Méta-prompting (le prompt pour le prompt)

L'idée est presque contre-intuitive : **demandez au modèle de vous écrire le prompt que vous devriez lui donner**. C'est utile quand une tâche est nouvelle ou complexe, et que vous ne savez pas par où commencer.

**Pattern opérationnel** :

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

Ce qui fait marcher ce pattern : le modèle ne vous donne pas le prompt tout de suite (impossible, il manque des informations), mais **force l'explicitation des ambiguïtés** que vous n'auriez pas remarquées seul. Les questions qu'il vous pose sont souvent celles qui, si elles ne vous avaient pas été posées, auraient conduit à un résultat erroné.

>
> **Ça vaut la peine quand** : tâche nouvelle ou vague où vous ne savez pas ce que vous demandez, prompts complexes à formaliser pour les réutiliser (par ex. à promouvoir dans `CLAUDE.md` ou dans une commande slash personnalisée), domaine inconnu, brief marketing à traduire en spécification technique. Les 3-5 questions de clarification valent le détour.
>
> **C'est du remplissage quand** : tâche que vous savez déjà bien formuler. Demander au modèle de « vous écrire le prompt » pour un refactoring banal est un détour pour arriver à une formulation que vous auriez écrite en 30 secondes.
>

#### Tableau récapitulatif : quelle technique pour quel problème

| Technique | Problème qu'elle résout | Indice « c'est la bonne » |
|---|---|---|
| **Anatomie 4+1** | Sortie vague, générique, inutilisable | Vous devez seulement être plus précis |
| **Délimiteurs de type XML** | Prompt long où le modèle confond les sections | Vous avez 3 blocs sémantiques ou plus dans le prompt |
| **Chain of Thought** | Réponses qui sautent les étapes intermédiaires | Décision complexe, multi-phase ; avec le thinking actif, d'abord l'effort ou `ultrathink` |
| **Few-Shot** | Sortie qui ne respecte pas un style précis | Vous avez 2-5 exemples du pattern voulu |
| **Panel d'experts** | Décision importante aux compromis peu clairs | Vous voulez entendre des angles différents, pas une synthèse |
| **Context Engineering** | Le modèle ne connaît pas votre contexte | Vous avez du matériel de référence à charger |
| **Méta-prompting** | Vous ne savez pas bien par où commencer | Tâche nouvelle, vague, à formaliser |

En résumé : en 2026, les leviers vraiment à haut rendement sont les **instructions explicites**, le **contexte soigné** et les **exemples quand le format l'exige**. Les techniques les plus « performatives » (CoT verbal à outrance, panel sur des questions fermées, méta-prompting sur des tâches triviales) sont un héritage des anciens modèles et dégradent aujourd'hui souvent le rendement du prompt : plus de tokens en entrée, plus de risque de perturber le modèle, aucun avantage sur la sortie.

### 6.5 Les spécificités de Claude Code par rapport au chat

Le prompt engineering est né du chat et y a évolué. Dans Claude Code CLI, il y a trois différences substantielles à garder à l'esprit :

- **Tool use** : le prompt ne décrit pas seulement la sortie, il peut déclencher des actions. *« Cherche toutes les fonctions qui utilisent `mysql_query` »* produit en chat une suggestion ; en CLI, il produit une lecture effective de tous les fichiers et une liste réelle, parce que Claude exécute Grep. Le prompt doit être calibré en sachant que chaque requête peut se traduire par des actions sur le système de fichiers.
- **Le Plan Mode** (voir chapitre 5) est une variante de prompt engineering appliqué : il sépare explicitement la phase de planification (lecture seule) de l'exécution. Pour les tâches non triviales, c'est la façon la plus sûre de formuler des requêtes risquées.
- **`CLAUDE.md` et commandes personnalisées** : les prompts qui marchent bien ne doivent pas être réécrits à chaque fois. On les **promeut** en instructions permanentes dans `CLAUDE.md` (voir chapitre 7) ou en commandes slash personnalisées dans `.claude/commands/` (voir section 15.6). Voir aussi 6.9 plus loin.

### 6.6 Les modèles de génération 5 : ce qu'il faut retirer des prompts et ce qu'il faut ajouter

Dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude), nous avons vu qu'à partir d'Opus 4.7 l'instruction following est devenu beaucoup plus littéral : le modèle fait ce que vous écrivez, pas ce que vous vouliez probablement dire. Les modèles sortis après juin 2026 poursuivent dans cette voie, avec une conséquence pratique peu intuitive : les instructions que vous aviez mises dans les prompts, les `CLAUDE.md` et les commandes personnalisées pour compenser les limites des modèles précédents continuent d'être exécutées à la lettre alors que ces limites n'existent plus, et parfois elles dégradent le résultat. Les guides officiels d'Anthropic pour Opus 5, Opus 5.5 et Sonnet 5.5 indiquent six points à revoir ; selon le guide d'Opus 5.5, les prompts écrits pour Opus 5 fonctionnent bien aussi sur son successeur et ses recommandations restent un point de départ raisonnable.

**Retirez les instructions de vérification génériques.** Opus 5 vérifie son propre travail sans qu'on le lui demande et corrige de lui-même ses erreurs. Des formules comme *« include a final verification step »*, *« use a subagent to verify »*, *« double-check your answer »* ou *« re-verify before responding »* s'ajoutent à ce comportement et produisent une **sur-vérification** : plus de tokens et plus de latence, aucun gain de qualité. Le guide conseille de les retirer, pas de les reformuler, et il en va de même pour l'échafaudage de vérification hérité des harness précédents, comme un subagent ou une commande personnalisée qui ajoute un tour de contrôle séparé. Attention toutefois à ne pas exagérer dans l'autre sens : un **critère de succès vérifiable** (*« les tests doivent continuer à passer »*, *« `npm run build` doit se terminer sans erreur »*) n'est pas une invitation à revérifier, mais un morceau de spécification qui dit au modèle quand la tâche est terminée, et il reste valable. Sur Sonnet 5.5 à effort `low`, le guide signale même le problème inverse : le modèle déclare parfois un changement terminé sans avoir exécuté les tests ou le build, et là, une instruction qui demande de lancer un contrôle réel avant de dire « fait » sert vraiment.

**Délimitez le périmètre.** Opus 5 tend à élargir le scope de la tâche, en ajoutant des étapes non demandées ou en appliquant son propre jugement sur ce qu'il faudrait faire. Sonnet 5.5 ajoute volontiers des tests, de la documentation et de petits fichiers de support que vous n'avez pas demandés et, à effort `xhigh` et `max`, il peut lancer de lui-même des tours de review et de vérification, y compris avec des subagents. Pour les tâches délimitées, mieux vaut déclarer le périmètre explicitement ; voici l'instruction proposée par le guide d'Opus 5, qui a tout à fait sa place dans `CLAUDE.md` :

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

**Demandez la longueur explicitement.** Opus 5 écrit des réponses plus longues que ses prédécesseurs et les documents qu'il enregistre sur disque (rapports, fichiers Markdown, récapitulatifs) tendent eux aussi à grossir. L'effort n'est pas le bon levier : il contrôle combien le modèle réfléchit, pas combien il écrit, et le baisser ne raccourcit pas de façon fiable la réponse visible. Il faut une contrainte de longueur dans le prompt, quantifiée comme le recommande la section 6.8, ou une instruction générale comme celle que le guide suggère pour les documents :

```
Match the length of written documents to what the task needs: cover
the substance, but do not pad with filler sections, redundant
summaries, or boilerplate.
```

**Dans les reviews, demandez tout et filtrez ensuite.** Opus 5 trouve de vrais bugs avec une précision et un rappel élevés, mais si le prompt dit *« signale seulement les problèmes graves »* ou *« sois prudent »*, il le prend à la lettre et en rapporte moins. Le guide conseille de demander tous les findings et de les filtrer dans une étape séparée, comme le fait le cas 3 de la section 6.7 avec le champ `severity`.

**Réglez l'effort au lieu de demander de penser plus ou moins.** Sur Opus 5.5, le thinking est toujours actif et l'effort est la commande principale ; la valeur par défaut est `medium`, y compris dans Claude Code (section 1.5), et dans les tests d'Anthropic, Opus 5.5 à `medium` égale ou dépasse Opus 5 à `high` dans les évaluations de coding et de knowledge work. Les noms des niveaux ne correspondent pas à la même quantité de raisonnement d'un modèle à l'autre, donc le réglage calibré sur un modèle précédent doit être réessayé et non reconduit tel quel ; pour obtenir moins de raisonnement, baisser l'effort fonctionne de façon plus fiable qu'une instruction dans le prompt, et `xhigh` et `max` sont à réserver aux cas où vous avez mesuré un gain réel. Sur Sonnet 5.5, l'effort change aussi la façon dont le modèle clôt le travail : à `low` et `medium`, sur les tâches agentiques longues, il s'arrête plus souvent pour demander confirmation avant d'avoir terminé. Dans Claude Code, le levier est `/effort` (chapitre 4).

**Décrivez les mises à jour que vous voulez recevoir.** Opus 5 raconte volontiers ce qu'il s'apprête à faire et ses messages pendant le travail agentique sont plus longs ; Opus 5.5 écrit de brèves mises à jour entre un appel d'outil et le suivant. Si vous voulez une cadence précise, par exemple une phrase avant de commencer, des mises à jour seulement quand il trouve quelque chose d'important ou change de voie, et le résultat en ouverture du récapitulatif final, décrivez-la : les deux modèles répondent bien à ce type d'instructions, et selon le guide d'Opus 5, les exemples du style voulu fonctionnent mieux que les interdictions.

En pratique, la première chose à faire avec un nouveau modèle n'est pas d'ajouter des instructions mais d'en retirer : relisez `CLAUDE.md` et les commandes personnalisées en cherchant des formules comme « revérifie », « vérifie deux fois », « signale seulement les problèmes critiques », « réfléchis attentivement ». Rappelez-vous enfin que ces indications viennent des tests d'Anthropic : c'est un bon point de départ, pas une garantie, et elles doivent être confirmées sur votre travail réel.

### 6.7 Exemples avant/après

Trois cas pratiques, tous sur des tâches de développement réalistes, qui montrent la différence entre un prompt vague et un prompt structuré.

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

La première contrainte ne demande pas de prudence, et ce n'est pas un hasard : sur les modèles de génération 5, une requête comme *« signale seulement les problèmes graves »* est prise à la lettre et réduit les findings, tandis que le champ `severity` permet de filtrer ensuite, dans le script (voir section 6.6).

Le principe est toujours le même : réduire les degrés de liberté sur lesquels le modèle peut se tromper.

### 6.8 Les anti-patterns courants

Des erreurs que vous verrez (et ferez) régulièrement :

- **Hope Coding** : *« Écris-moi une description produit »*, *« corrige ce bug »*, *« refactore cette fonction »*. Pas de contexte, pas de contraintes, pas de format : c'est l'anti-pattern fondateur et il produit des résultats aléatoires.
- **Plusieurs tâches dans un prompt** : *« Refactore la fonction, écris les tests, mets à jour la documentation et committe »*. Le modèle choisit ce qu'il fait et ce qu'il saute, et la qualité de chaque tâche s'effondre ; mieux vaut une tâche à la fois.
- **S'en remettre au rôle comme raccourci** : *« Agis comme un senior engineer »* ne remplace pas un brief bien fait. Le rôle, là où il sert, complète le prompt ; il ne le remplace pas.
- **Contexte trop long ou chaotique** : charger 50 fichiers « par sécurité », coller 200 lignes de logs sans rapport, décrire des projets entiers quand une synthèse suffirait. Comme l'explique le chapitre 8 (Gestion du contexte), le modèle se dégrade avec un contexte excessif.
- **Ambiguïté dans les contraintes** : *« pas trop long »*, *« sur un ton adapté »*. Adapté à quoi, et long par rapport à quoi ? Il faut des contraintes quantifiées, pas qualitatives : « max 100 lignes », « ton proche comme dans les exemples ci-dessous ».
- **Instructions de vérification héritées** : *« revérifie toujours la réponse »*, *« vérifie deux fois avant de conclure »*. Sur les modèles qui se vérifient eux-mêmes, elles ne produisent que de la sur-vérification (section 6.6) ; les critères de succès vérifiables, comme les tests à faire passer, restent en revanche valables.
- **Ne pas documenter les prompts qui marchent** : réécrire à chaque fois le même prompt complexe est une erreur de méthode (voir 6.9).

### 6.9 Promouvoir un prompt : quand il va dans CLAUDE.md ou dans une commande personnalisée

Une fois qu'un prompt fonctionne, vous avez trois destinations possibles :

- **Quotidien** : vous le réécrivez à la volée quand il le faut, et c'est très bien pour les tâches occasionnelles.
- **`CLAUDE.md`** (voir chapitre 7) : instructions de projet persistantes qui, étant chargées à chaque session, n'ont plus à être répétées. Parfait pour les règles qui valent toujours dans ce projet : conventions de code, commandes de build, interdictions.
- **Skill** dans `.claude/skills/` (voir [chapitre 10](10-skills.md#10-skills-le-mécanisme-dextension)) : workflows récurrents que vous voulez rappeler avec une seule commande. Parfait pour les choses que vous faites souvent mais pas dans *chaque* prompt.

**Seuil de promotion**, règle pratique : **si vous vous apercevez que vous avez réécrit la même instruction pour la troisième fois, elle doit être rangée quelque part**. Règles de projet dans `CLAUDE.md`, workflows personnels dans une skill.

Les commandes slash personnalisées de `.claude/commands/` fonctionnent encore, mais elles ont désormais été absorbées par les skills : pour les différences et la migration, voir la [section 15.6](15-workflows-avances.md#156-les-commandes-slash-personnalisées).

### 6.10 Bibliothèque de prompts : archivage et versionnement

Les prompts qui fonctionnent sont des **actifs**, pas du texte à usage unique. Les traiter comme tels signifie les archiver avec un minimum de discipline.

Pattern minimal qui fonctionne :

- Un dossier `prompts/` (ou un fichier Markdown unique, ou Notion, ou ce que vous préférez) avec un fichier par pattern : `code-review-php.md`, `refactor-typescript.md`, `panel-of-experts-software.md`, etc.
- Pour chaque prompt : une brève description du cas d'usage, le prompt proprement dit, d'éventuelles notes sur les limites connues.
- **Versionnement** : quand vous affinez un prompt, conservez la version précédente avec un suffixe (`-v1.md`, `-v2.md`) et un bref changelog de ce qui a changé et pourquoi.
- **Boucle de feedback** : quand un prompt échoue, notez le cas qui l'a cassé. C'est souvent un cas limite qui vous aidera à l'affiner.

Pour Claude Code CLI, les prompts les plus récurrents peuvent être **promus en skills** ou en commandes slash personnalisées, comme décrit dans [Promouvoir un prompt](#69-promouvoir-un-prompt-quand-il-va-dans-claudemd-ou-dans-une-commande-personnalisée) : ils deviennent effectivement partie intégrante de votre outil, invocables avec un simple `/`.

---

> ← [5. Plan Mode : réfléchir avant d'écrire](05-plan-mode.md) | [Sommaire](README.md) | [7. Mémoire persistante : CLAUDE.md et Auto Memory](07-memoire.md) →
