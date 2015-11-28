Notre projet comporte des fichiers de configurations permettant de créer ses propres opérateurs et règles.
Ces fichiers se trouvent dans le répertoire config.

### Comment remplir operators.cfg :
Vous devez donner un nom à votre opérateur (en majuscules et composé de plus d'une lettre) puis, séparé par un espace, vous devez donner son type (primaire, unaire ou binaire, écrit comme cela).

Si vous donnez le type primaire vous devez le faire suivre d'une expression regulière commençant par un $.

LITTERAL      primaire    $(["a"-"z"])+	

Si vous donnez le type unaire vous devez le faire suivre d'un symbole gauche (si il existe) et d'un symbole droit (si il existe) écrit entre guillemets. Si le symbole est inexistant, écrire "". 

SQRT      unaire    "sqrt"    ""

Si vous donnez le type binaire vous devez le faire suivre d'un unique symbole, toujours entre guillemets, puis d'un nombre qui determinera la priorité de l'opérateur.  

PLUS      binaire    "+"     3

### Comment remplir rules.cfg
Le fichier rules.cfg comporte une règle par ligne.
Une règle se définie par une expression qui se transforme en une autre expression par le biais d'une "action".
Une expression générique peut s'écrire avec une lettre majuscule.
A =(§left_click)=> A + 1  