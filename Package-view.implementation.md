# Ce package contient le Main qui affiche la fenêtre javafx que vous aurez à l'écran. 

## Les éléments graphiques
Chaque éléments graphiques que vous pourrez voir dans la fenêtre de l'application est définis dans ce package.

**UnaryGraphiqueExpression:**  Ici on définis le format visuel d'une expression unaire (factoriel, racine carrée..).

L'on remarque que le constructeur de cette classe possède les paramètres _decoOpen_ et _decoClose_ respectivement la décoration préfixé à l'expression, la décoration suffixé à l'expression.
Par exemple: l'opération factoriel se représente seulement avec un ! à la fin. La représentation sera donc faite avec un decoOpen vide, et un decoClose contenant "!"

De plus le paramètre _orientation_ spécifie, comme le nom l'indique, l'orientation de l'expression. Une fraction sera représenté verticalement alors qu'une addition sera horizontal.

**PrimaryGraphiqueExpression:** Ici on définis le format visuel d'une expression primaire, c'est en quelque sorte un littéral ( 'a', 'bu'..).
Cette PrimaryGraphiqueExpression servira de "brique de base" à la construction d'autre expression plus complexe.

ex: `a + b` est une expression binaire formé de deux expressions primaire 'a' et 'b' séparée par l'opérateur '+' 
Par la suite une expression binaire pourra servir a construire d'autre expression binaire..

**BinaryGraphiqueExpression:** Ici on définis le format visuel d'une expression binaire (addition, soustraction..).

Le paramètre orientation d'une expression binaire à la même fonctionnalité que pour l'expression unaire. 
Une expression binaire est formée de deux expressions séparé par un opérateur, les expressions peuvent être primaire, unaire ou même binaire.

**ChoiceContextMenu:** Lorsque l'on veut cliquer ou drag'n'drop sur une expression, il se peut qu'il y ai trop d'opération possible pour tout gérer avec la souris seulement. On définis donc ici le menu "pop-up" afin qu'il affiche des expressions et qu'il effectue des actions lors d'un clic sur chaque bouton.

**Responsive:** Ce package contient également deux fichiers css nommée: cssSmall.fxml et cssLarge.fxml.
Ces deux fichiers contiennent simplement le css de l'application. En fonction de la taille de l'écran de l'utilisateur, ou redimensionnement de la fenêtre, la feuille css correspondante est chargée par la fonction: 

`primaryStage.widthProperty().addListener(e -> {`

           `if(primaryStage.getWidth() < 600) {`
            	`scene.getStylesheets().clear();`
            	`scene.getStylesheets().add(getClass().getResource("cssSmall.fxml").toExternalForm()); `
            `}else {`
            	`scene.getStylesheets().clear();`
            	`scene.getStylesheets().add(getClass().getResource("cssLarge.fxml").toExternalForm()); `
            `}`
        `});`

Cette fonction surveille constamment tout changement de taille de la fenêtre et ajuste le css si nécessaire.