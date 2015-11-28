# Ce package contient le Main qui affiche la fenêtre javafx que vous aurez à l'écran. 

## Les éléments graphiques
Chaque éléments graphiques que vous pourrez voir dans la fenêtre de l'application est définis dans ce package.

**UnaryGraphiqueExpression:** Ici on définis le format visuel d'une expression unaire (factoriel, racine carrée..).
`public UnaryGraphicExpression(Expression model,
									GraphicExpression expression, 
									Node decoOpen,
									Node decoClose,
									Orientation orientation,
									ControlTower tower) {
		this(model, expression, decoOpen, decoClose, orientation, tower, true);
	}`

L'on remarque que le constructeur de cette classe possède les paramètres _decoOpen_ et _decoClose_ respectivement la décoration préfixé à l'expression, la décoration suffixé à l'expression.
Par exemple: l'opération factoriel se représente seulement avec un ! à la fin. La représentation sera donc faite avec un decoOpen vide, et un decoClose contenant "!"

De plus le paramètre _orientation_ spécifie, comme le nom l'indique, l'orientation de l'expression. Une fraction sera représenté verticalement alors qu'une addition sera horizontal.

**BinaryGraphiqueExpression:**