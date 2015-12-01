Si vous souhaitez comprendre en détail le fonctionnement de Kraken-Free-Dragon, vous être sur la bonne page !

La première chose à savoir est que Kraken-Free-Dragon est en essence un noyau manipulant des expressions sous la forme d'arbres binaires et permettant la modification de ces expressions à partir d'un ensemble de règles.

Le programme complet disponible dans le répertoire git est en fait une implémentation du noyau permettant ces modifications. Nous vous présenteront sur cette page à la fois le fonctionnement du noyau et de son implémentation graphique.

Si vous savez déjà comment fonctionne le noyau et que vous voulez simplement savoir comment implémenter votre propre interface graphique, allez [ici](https://github.com/Demonagon/Kraken-Free-Dragon/wiki/Guide-de-d%C3%A9veloppement-d'une-impl%C3%A9mentation).

Le noyau
-

Le noyau a pour rôle de contenir et permettre la manipulation d'une formule sour la forme d'un arbre binaire. Ces arbres binaire