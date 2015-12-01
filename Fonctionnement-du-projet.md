Si vous souhaitez comprendre en détail le fonctionnement de Kraken-Free-Dragon, vous être sur la bonne page !

La première chose à savoir est que Kraken-Free-Dragon est en essence un noyau manipulant des expressions sous la forme d'arbres binaires et permettant la modification de ces expressions à partir d'un ensemble de règles.

Le programme complet disponible dans le répertoire git est en fait une implémentation du noyau permettant ces modifications. Nous vous présenteront sur cette page à la fois le fonctionnement du noyau et de son implémentation graphique.

Si vous savez déjà comment fonctionne le noyau et que vous voulez simplement savoir comment implémenter votre propre interface graphique, allez [ici](https://github.com/Demonagon/Kraken-Free-Dragon/wiki/Guide-de-d%C3%A9veloppement-d'une-impl%C3%A9mentation).

Le noyau
-

Le noyau a pour rôle de contenir et permettre la manipulation d'une formule sous la forme d'un arbre binaire.

Chaque nœud de cet arbre peut-être : 
- Une expression primaire : un chiffre, une lettre
- Une expression unaire : des parenthèses, un non logique
- Une expression binaire : un plus, une barre de division

Ce qui rend chacun de ces type d'expression unique est le nombre de sous expression que chacun contient. En effet : 
- Une expression primaire ne contient pas de sous arbre
- Une expression unaire contient un seul sous arbre
- Une expression binaire contient deux sous arbre

Ces différends types sont implémentés par les classes model.PrimaryExpression, model.UnaryExpression et model.BinaryExpression. Toutes ces classes implémentent la classe model.Expression.

Sur ce modèle, on peut facilement représenter des objets complexes comme des équations ( 2 + 3 * sqrt ( 9 / 3^5 ) par exemple ), mais aussi et pourquoi pas des plateaux pour jouer au morpion.

Afin de déterminer quelles expressions sont possible dans la durée de vie d'un programme, nous avons développé un outil permettant de lire des expressions sous le format texte. Pour cela, il est nécessaire de définir quels types d'opérateurs existe.