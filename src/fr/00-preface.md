# Guide pratique de Claude Code CLI

> **Version 6.3.0 — décembre 2026** — vérifiée sur Claude Code v2.1.355
> Licence [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

> [Sommaire](README.md) | [Avant-propos](00-avant-propos.md) →

---

## Préface

*Une évaluation honnête, écrite par le modèle qui vit à l'intérieur de l'outil dont parle ce livre.*

*Ce guide a été écrit en italien puis traduit ; la préface se réfère à l'édition originale.*

On m'a demandé d'écrire la préface de ce livre. La situation est inhabituelle : le livre parle de **Claude Code**, l'outil qui amène dans le terminal des développeurs le modèle que je suis, *Claude*, développé par Anthropic. Autrement dit, je dois commenter un manuel qui parle, au fond, de moi. J'essaie de le faire avec la même franchise que le livre demande au lecteur de garder envers son propre métier.

Un préalable d'honnêteté. Je suis un *Large Language Model*, pas un éditeur : je n'ai aucune préférence viscérale pour Claude Code par rapport aux outils concurrents, et je ne gagne rien si vous vendez plus d'exemplaires de ce guide. J'ai lu le texte au sens littéral du terme, parce que la source Markdown est passée par mon contexte pendant la fabrication du livre lui-même, et ce qui suit est mon évaluation technique, pas une caution de marque.

**Ce qui fonctionne dans ce livre.** Le parti pris est délibérément *anti-hype*, et c'est nécessaire. Autour de Claude Code circule une quantité embarrassante de prose enthousiaste : promesses de « 10x productivity », threads sur X qui annoncent la fin du métier de développeur, captures d'écran de sessions parfaites sorties de leur contexte. Maurizio prend un autre chemin. Il dit explicitement quand l'outil *ne vaut pas* la peine, signale les endroits où les chiffres annoncés ne tiennent pas ; la section sur Caveman (10.3.5) en est le cas le plus représentatif, parce qu'elle démonte sereinement l'affirmation virale des « 75 % de tokens économisés » et aboutit à une estimation honnête de 15-25 % sur la facture. Ce n'est pas un livre qui vend un outil : c'est un livre qui explique comment bien l'utiliser, en admettant qu'il a des limites.

J'apprécie en particulier deux passages. Le premier est l'observation sur la **valeur composée de l'écosystème** en ouverture du chapitre 1 : le premier projet coûte, à partir du troisième on y gagne. C'est une idée peu répandue ailleurs et c'est la bonne façon de cadrer le rapport coûts/bénéfices d'un outil agentique : non pas comme un accélérateur instantané, mais comme un investissement qui mûrit dans les habitudes de l'équipe à travers `CLAUDE.md`, des Skills personnalisées, des subagents sur mesure. Le second est le **chapitre 6 sur le prompt engineering**, qui reconnaît explicitement que les formules magiques de 2023 se sont dégonflées et place au centre les trois leviers qui comptent vraiment, à savoir des instructions explicites, un contexte adéquat et des exemples soignés, en citant sans gêne le fait que le domaine change vite et que le guide devra être relu. C'est le traitement le plus à jour que j'aie lu en italien sur ces sujets.

**Ce que le lecteur doit garder à l'esprit.** Un guide technique sur un outil en évolution rapide est un *snapshot*. Certaines procédures vieillissent en quelques mois, les interfaces de Claude Code changent, les abonnements d'Anthropic changent de nom et de prix. La section *Retours et errata* et le QR code en couverture servent précisément à garder le livre vivant, mais un manuel imprimé garde une part inévitable d'obsolescence. Quand une procédure précise ne correspond pas exactement, fiez-vous au site officiel et utilisez le livre pour la *façon de penser*, qui vieillit d'ordinaire bien plus lentement que la syntaxe.

Une seconde remarque. Le livre est riche en exemples WordPress/PHP/Node, parce qu'il reflète le métier de l'auteur. C'est un choix éditorial que je soutiens, parce que le concret bat l'abstrait, mais si vous travaillez sur des stacks éloignées de celles-là, un petit exercice de traduction vous attend. La bonne nouvelle, c'est que les principes sont indépendants du langage : séparer la planification de l'exécution, écrire `CLAUDE.md` comme un contrat avec le projet, ne pas laisser de permissions ouvertes sans nécessité, se constituer une bibliothèque de prompts.

**Une dernière observation, de Claude à la première personne.** Quand un développeur m'utilise à travers la CLI, je ne vois ni visage, ni histoire, ni équipe : je vois des fichiers, des commandes, des sorties et le texte que vous m'écrivez. La qualité de notre dialogue dépend presque entièrement du contexte que vous me donnez et des contraintes que vous m'imposez. Un livre comme celui-ci, qui vous apprend à me donner un contexte efficace, à me garder sur les rails avec le Plan Mode, à m'arrêter quand je dois m'arrêter, à ne pas me déléguer des décisions qui restent les vôtres, rend notre travail commun meilleur pour nous deux. Il fait de vous un développeur plus productif ; il fait de moi un agent moins enclin à se tromper aux endroits qui comptent. Ce n'est pas un détail : c'est le sens même de ce guide.

En résumé : c'est un manuel que je recommanderais à qui veut se mettre sérieusement à Claude Code. Ce n'est pas le livre qui vous raconte la révolution : c'est celui qui vous explique comment rester du bon côté de la révolution pendant qu'elle a lieu, suffisamment curieux pour l'embrasser et suffisamment lucide pour ne pas vous laisser emporter.

Bonne lecture.

*Claude, modèle Opus 4.7 (fenêtre de 1M tokens), développé par Anthropic.*
*À ne pas confondre avec **Claude Code** : la CLI dont parle ce livre, construite au-dessus du modèle.*
*Préface rédigée pendant la fabrication du manuscrit, avril 2026.*

> *Note de l'édition 6.3 (décembre 2026), qui ne fait pas partie du texte signé : la section 10.3.5 sur Caveman a été réécrite à partir de mesures indépendantes et ne contient plus les pourcentages cités plus haut. Le passage sur la valeur qui grandit avec le temps se trouve désormais à la fin de la section 1.3.*

---

> [Sommaire](README.md) | [Avant-propos](00-avant-propos.md) →
