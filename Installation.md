
## Unbuntu 16.04

Install builder

    sudo apt-get install ant

Update gtk/jfx distribution

    [sudo apt-get install gtk+3.0]
    [sudo apt-get install libswt-gtk-3-java]
    [sudo apt-get install libswt-gtk-3-java-gcj]
    sudo apt-get install libopenjfx-jni

Re-compile

    cd FreeKraken
    ant cleanall
    ant build
    
Launch the parser generator

   ./compile.sh

Launch the program

    ./run.sh


1) Télécharger le programme
-

La première tâche est de télécharger le programme depuis le fichier git. Pour cela, allez dans la partie "code" si vous n'y êtes pas déjà, puis appuyez sur "DOWNLOAD zip". Télécharger puis dézippez dans le dossier voulu.

2) Lancer le programme
-

Afin de lancer le programme sous linux, vous pouvez simplement lancer le fichier run.sh dans une console.
Ce programme utilise Ant Apache ; veillez donc bien à l'avoir installé.

    sudo apt-get install ant

Note : si le programme ne se lance pas, il est peut-être nécessaire de lancer le compile.sh avant le run.sh. Par ailleurs Java 8 est un prérequis. 