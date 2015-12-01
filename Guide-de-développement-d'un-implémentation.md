Cette page contient toutes les informations qu'il vous faut pour développer vous même votre propre programme Java à partir du noyau de Kraken-Free-Dragon.

1) Import du projet
-

Votre première tâche est d'importer le projet depuis git sur votre IDE favori.

Si vous souhaiter abandonner toute l'implémentation qui a été faite par notre équipe avec javaFx, supprimez les packages : 
- view.implementation (mais pas view)
- controller

Ces packages contienne un code d'exemple d'implémentation qui pourra vous être utile. Cependant, si vous souhaiter développer votre propre implémentation, il est nécessaire de les mettre de coté pour éviter tout conflit et alléger votre projet.

2) Implémenter une view.GraphicExpressionFactory
-

Cette interface décrit une factory qui génère les équivalents graphiques des expression Unaires, Primaires et Binaires. Si vous ne reconnaissez pas ces termes, je vous recommande la lecture de la page explicative du fonctionnement global du programme.
En résumé, implémenter cette interface dans une classe qui sera capable de construire morceau par morceau la représentation graphique de la formule (dans notre implémentation, par le biais de Group de JavaFx).

Voici les fonctions de l'interface : 

public Object generateBinaryExpression(Expression expression, String type, Object first, Object second);
	
public Object generateUnaryExpression(Expression expression, String type, Object sub);
	
public Object generatePrimaryExpression(Expression expression, String type, String name);

Ces trois fonctions çi-dessus vous permettrons de générer les équivalents graphiques des différents types de noeuds présents dans l'arbre de la formule.

public Object generateRuleExpression(Rule rule);

Cette fonction permet de générer un type graphique particulier, celui qui correspond à une règle. Cette fonction peut ne pas vous être utile en fonction de la nature de votre implémentation. Voir plus bas.

public void init();

Cette fonction est automatiquement appelée lors de l'étape 3 et vous fournit une occasion d'initialiser les ressources éventuelles de votre factory.

3) Initialiser le moteur Kraken-Free-Dragon
-

Il est nécessaire d'initialiser le moteur au début de la durée de vie de votre programme (par exemple, au début du main).
Pour cela, créez un objet de classe model.KrakenTree. Il s'agit la classe contenant et manipulant la formule.
En appelant le constructeur KrakenTree(GraphicExpressionFactory factory) en donnant en argument la classe créée en 2), le moteur sera initialisé correctement.

Il est important de ne garder qu'une seule instance de l'objet KrakenTree, celui-çi contenant l'arbre de la formule.

4) Initialiser les règles et la formule de base
-

Si vous avez lu la page expliquant le fonctionnement du programme, vous savez qu'il est important que le noyau dispose d'un ensemble de règles.
Pour ce faire, soyez assuré d'avoir utilisé l'un des fichiers scripts dans res/model/initialisation/
Afin que la classe G2 soit bien compilée. Afin de lire les règles à partir d'un fichier texte, utiliser la fonction : 

G2.readRules(new FileInputStream(new File("mesRègles.txt")));

En remplaçant bien sûr le nom par le plus adéquat dans votre situation.

Enfin, il vous faut initialiser l'état de la formule sous traitement contenue dans votre instance de l'objet KrakenTree. Pour se faire, utilisez la fonction : 

public void setRoot(Expression root);

Vous pouvez utiliser un objet expression pré-initialisé, où par exemple (et c'est le cas dans notre implémentation) la lire depuis un autre fichier texte afin d'en laissez le soin à l'utilisateur. POur se faire, il faut réutiliser la classe G2 de la sorte : 

Expression expr = G2.readExpression(new FileInputStream(new File("maFormule.txt")));

Cette expression peut directement être placée à la racine du KrakenTree.

5) Intéragir avec la formule
-

Si vousavez lu la page decrivant le fonctionnement du programme, vous saurez que l'on interagit avec la formule du Kraken-Free-Dragon grâce à des inputs prédéfinis.
Ces inputs sont prédéfinis par l'implémentation et non par le moteur. Ce qui vous permet de définir autant de types d'inputs que vous voudrez.
Ces types doivent cependant être consistants, puisqu'ils doivent être définis proprement dans les règles (voir la page décrivant la configuration des règles).

Afin d'effectuer une action sur l'arbre, il faut d'abord savoir quelle liste de règles est applicable. Pour cela, utiliser l'une de ces fonctions : 

public static Pair<Expression, List<Rule>> processInput(String input_type, Expression expr);
public static Pair<Expression, List<Rule>> processInput(String input_type, List<Expression> exprs);

Contenues dans KrakenTree. Ces fonctions sont statiques et ne nécessitent donc pas de référence à l'objet KrakenTree.

Ces fonctions prennent en paramètres : 
- d