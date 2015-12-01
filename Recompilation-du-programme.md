La compilation d'un programme est une action complexe que l'on exécute normalement qu'une seule fois avant de rendre disponible un logiciel.

Cependant, dans le cadre de Kraken-Free-Dragon, nous devons recompiler certaines parties du programme à chaque fois que le fichier des opérateurs (config/operators.cfg dans l'implémentation) est modifié.

Comment recompiler ?
-

Comme nous avons prévu que ce processus soit courant, nous avons simplifié le travail de l'utilisateur. Sous linux, il suffit de lancer le "compile.sh" disponible à la racine du projet (et non celui dans res/model/initialisation).

Une simple exécution suffit. Si le processus s'arrête anormalement, c'est qu'il existe une erreur dans votre fichier de configuration, ou bien que java ou javac soit mal/pas installé sur votre ordinateur.

Pourquoi recompiler ?
-

Afin de créer des parseurs puissants, nous utilisons la librairie JavaCC.

Celle-çi se contente de générer des fichiers .java correspondant au parseur.

étant donné que nous sommes obligés de regénérer un parseur à chaque fois que le fichier de configuration est modifié, nous sommes contraints de recompiler ces .java en .class pour pouvoir ensuite les utiliser.