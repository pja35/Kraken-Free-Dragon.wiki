Cette page contient toutes les informations qu'il vous faut pour développer vous même votre propre programme Java à partir du noyau de Kraken-Free-Dragon.

1) Import du projet

Votre première tâche est d'importer le projet depuis git sur votre IDE favori.

Si vous souhaiter abandonner toute l'implémentation qui a été faite par notre équipe avec javaFx, supprimez les packages : 
- view.implementation (mais pas view)
- controller

Ces packages contienne un code d'exemple d'implémentation qui pourra vous être utile. Cependant, si vous souhaiter développer votre propre implémentation, il est nécessaire de les mettre de coté pour éviter tout conflit et alléger votre projet.

2) Implémenter une view.GraphicExpressionFactory

Cette interface décrit une factory qui génère les équivalents graphiques des expression Unaires, Primaires et Binaires. Si vous ne reconnaissez pas ces termes, je vous recommande la lecture de la page explicative du fonctionnement global du programme.