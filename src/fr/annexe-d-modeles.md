# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> ← [Annexe C — Notes de version](annexe-c-notes-de-version.md) | [Sommaire](README.md) | [À propos de l'auteur](a-propos-de-l-auteur.md) →

---

## Annexe D — Chronologie des modèles

De novembre 2025 à décembre 2026, Anthropic a publié un nouveau modèle presque chaque mois. Vous trouverez ici ce qui a changé à chaque sortie et l'effet que cela a eu sur Claude Code. Les modèles dépassés ont quelques lignes, ceux que l'on utilise aujourd'hui une fiche complète.

Les données sont à jour au 22 décembre 2026 et viennent des sources officielles listées dans l'[Annexe B](annexe-b-sources.md#annexe-b--sources). Les prix sont en dollars par million de tokens, en entrée et en sortie. Le tableau avec tous les prix et les alias est dans la [section 1.5](01-claude-code.md#15-la-chronologie-des-modèles-claude).

<figure class="timeline">
<img src="../assets/timeline-modelli.svg" alt="Chronologie des modèles Claude de novembre 2025 à décembre 2026, divisée en quatre lignes : Fable, Opus, Sonnet et Haiku">
<figcaption>Les sorties d'Opus 4.5 à Sonnet 5.6. Les cercles pleins sont les modèles qui répondent aujourd'hui aux alias <code>fable</code>, <code>opus</code>, <code>sonnet</code> et <code>haiku</code>.</figcaption>
</figure>

### La génération 4 (novembre 2025 - mai 2026)

**Opus 4.5** (24 novembre 2025, 5/25). Le prix d'Opus descend à un tiers et le paramètre effort voit le jour. Il est déprécié : il sera retiré le 22 janvier 2027.

**Opus 4.6** (5 février 2026, 5/25). C'est le premier Opus avec la fenêtre d'un million de tokens. Dans Claude Code, il fait ses débuts avec les Agent Teams (v2.1.32).

**Sonnet 4.6** (17 février 2026, 3/15). Il apporte la fenêtre d'un million dans la gamme intermédiaire (v2.1.45). Dans Claude Code, ce modèle et Opus 4.6 ne l'utilisent qu'avec le suffixe `[1m]`.

**Opus 4.7** (16 avril 2026, 5/25). Il suit les instructions à la lettre, et les prompts doivent être écrits en conséquence (chapitre 6). Il introduit l'effort `xhigh` (v2.1.111) et un nouveau tokenizer. Le même texte produit environ 30 % de tokens en plus.

**Opus 4.8** (28 mai 2026, 5/25). Quand il n'est pas sûr, il le dit au lieu d'inventer. Il arrive avec les workflows dynamiques (v2.1.154). Aujourd'hui, il reçoit les requêtes de cybersécurité bloquées sur Fable et Opus.

### La génération 5 (juin - juillet 2026)

**Fable 5 et Mythos 5** (9 juin 2026, 10/50). Ils inaugurent une classe au-dessus d'Opus, pensée pour le travail autonome très long (v2.1.170). C'est le même modèle. Fable a en plus des filtres de sécurité et est ouvert à tous, Mythos est réservé aux organisations approuvées.

**Sonnet 5** (30 juin 2026, 2/10). Il coûte moins cher que Sonnet 4.6 et contrôle son propre travail de lui-même (v2.1.197). Il reste le classificateur par défaut de l'auto mode.

**Opus 5** (24 juillet 2026, 5/25). Il vérifie sans que vous le lui demandiez et délègue volontiers aux subagents (v2.1.219). C'est pourquoi les instructions « revérifie tout » dans les anciens `CLAUDE.md` ne font que dépenser des tokens.

### L'automne 2026 : des coûts plus bas

**Fable 5.1 et Mythos 5.1** (1er septembre 2026, 10/50). Le tarif ne change pas, mais relire le cache coûte 75 % de moins. Selon Anthropic, une session typique coûte environ un quart de moins (v2.1.257).

**Opus 5.5** (22 septembre 2026, 4/20). C'est le premier Opus de la génération 5 à baisser de prix, et il devient le modèle par défaut de tous les forfaits payants (v2.1.280). Le thinking est toujours actif et l'effort part de `medium`. Il reste le modèle par défaut du forfait Enterprise.

**Sonnet 5.5** (28 septembre 2026, 2/10). Il a le même tarif que Sonnet 5, mais il utilise moins de tokens et répond plus vite (v2.1.284). Relire le cache coûte moitié moins.

**Haiku 5.5** (7 octobre 2026, 0,10/0,50). C'est encore le modèle derrière l'alias `haiku` sur l'API Anthropic (v2.1.293). Il apporte dans la gamme économique la fenêtre d'un million de tokens et le thinking adaptatif. Attention au prix : au-delà de 100 000 tokens de prompt, il monte à 0,50/2,50. Utilisez-le pour les travaux répétitifs et pour les subagents d'exploration.

### Fable 5.2 et Mythos 5.2 (9 novembre 2026)

Fable 5.2 coûte **8/40**, soit 20 % de moins que Fable 5.1, et écrit jusqu'à 30 % plus vite. Relire le cache coûte 0,20 dollar. Pour la première fois, la classe Fable a un fast mode, qui coûte le double et qui, avec un abonnement, ne consomme que des crédits d'utilisation. Mythos 5.2 est le même modèle, réservé aux organisations vérifiées.

Dans les données de l'annonce, le saut le plus net concerne le travail technique long. Sur FrontierCode 2.0, il passe de 32,4 % à 49,1 %.

Dans Claude Code, c'est le modèle de l'alias `fable` depuis la v2.1.321. Il part de l'effort `medium`, alors que sur l'API la valeur par défaut est `high`. Aucun forfait ne l'utilise comme modèle de départ : c'est donc à vous de le choisir avec `/model fable`.

Le guide officiel des prompts donne trois conseils utiles aussi dans la CLI :

- **Élaguez le `CLAUDE.md`.** Fable 5.2 suit à la lettre chaque ancienne précaution. À la place de « jamais », écrivez quand la règle s'applique et pourquoi.
- **Dites ce qui reste à faire.** À effort bas, il peut s'arrêter avant la fin, et « continue » est trop vague.
- **Surveillez les délégations.** Il utilise volontiers les subagents, qui peuvent peser lourd sur la facture.

Utilisez-le pour les migrations énormes et les problèmes ouverts, après avoir essayé Opus 5.6.

### Opus 5.6 (21 décembre 2026)

Opus 5.6 coûte **4/20**, comme Opus 5.5, et le remplace comme point de départ. Depuis la v2.1.354, c'est le modèle par défaut des forfaits Pro, Max, Ultra et Team et de l'API. Sur le forfait Enterprise, le modèle par défaut reste Opus 5.5, et les modèles 5.6 ne peuvent être choisis qu'une fois activés par un administrateur.

Le gain se voit surtout à l'effort `medium`, qui est la valeur par défaut. Sur FrontierCode 2.0, à ce niveau, il passe des 31 % d'Opus 5.5 à 56 %, avec un coût par exécution plus bas. Dans le tableau de l'annonce, il devance aussi Fable 5.2 dans presque toutes les épreuves, à moitié prix. Ce sont des chiffres d'Anthropic : avant de changer vos habitudes, faites un essai sur votre code.

Quand vous quittez Opus 5.5, contrôlez quatre choses :

- **Effort.** Le niveau que vous aviez enregistré n'est pas repris. Repartez de `medium` et essayez aussi `low`.
- **Prompts.** Ceux que vous avez écrits pour Opus 5.5 conviennent tels quels. Ne corrigez que ce que vous voyez mal tourner.
- **Fast mode.** Pour l'instant, il ne fonctionne que sur Google Cloud. Ailleurs, pour aller vite, restez sur Opus 5.5.
- **Conservation des données.** Anthropic conserve les données pendant 30 jours, sauf accord spécifique. Opus 5.5 n'avait pas cette contrainte : si vous travaillez pour des clients aux règles strictes, vérifiez ce point d'abord.

Pour revenir en arrière, il suffit de `/model claude-opus-5-5`.

### Sonnet 5.6 (21 décembre 2026)

Sonnet 5.6 coûte **2/10**, comme Sonnet 5.5. C'est le modèle de l'alias `sonnet` depuis la v2.1.354 et celui qui exécute les plans d'`opusplan`. Sur FrontierCode 2.0, à l'effort le plus élevé, il monte de 42,2 % à 52,1 %. Sur Terminal-Bench 4.1, en revanche, il baisse un peu, de 68,8 % à 67,9 %.

Le tarif est le même, la facture non. Avec les paramètres de Claude Code, il coûte environ 10 % de plus que Sonnet 5.5, parce qu'il charge plus d'outils dans le contexte. Si le coût compte, essayez l'effort `low` : selon Anthropic, il coûte moins cher qu'à `medium` et donne souvent de meilleurs résultats que Sonnet 5.5.

Là aussi, trois conseils tirés du guide des prompts :

- **Délimitez le travail.** Il peut faire des modifications que vous n'avez pas demandées. Écrivez « fais la plus petite modification qui résout le problème ».
- **Demandez un rapport complet.** À la fin, il peut taire quelques détails. Faites-vous lister les modifications, les erreurs et ce qui n'a pas été vérifié.
- **Protégez les chemins des fichiers.** Quand il compacte la conversation, il peut les perdre. Donnez à `/compact` l'instruction de les conserver.

Utilisez-le pour exécuter un plan déjà écrit et pour les subagents de difficulté moyenne.

### Quand un filtre bloque la requête

Les modèles récents ont des filtres de sécurité dans quatre domaines. Si un filtre se déclenche, Claude Code répète la requête sur un autre modèle. Cela peut arriver même avec du code inoffensif, par exemple dans un test de sécurité sur votre propre site.

| Modèle | Cybersécurité | Biologie | Cryptanalyse | Recherche LLM |
|----------|----------|----------|----------|----------|
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |

Haiku 5.5 n'a pas de remplaçant : la requête se termine par un refus. Le changement de modèle pour la cryptanalyse demande la v2.1.345. Pour désactiver le changement automatique, ouvrez `/config` et, à l'entrée « Switch models when a message is flagged », choisissez « Ask each time ».

---

<section class="interior-blank"></section>

---

> ← [Annexe C — Notes de version](annexe-c-notes-de-version.md) | [Sommaire](README.md) | [À propos de l'auteur](a-propos-de-l-auteur.md) →
