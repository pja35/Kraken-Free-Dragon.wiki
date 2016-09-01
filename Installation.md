# Install for Ubuntu 16.04 LTS

## Install git

    sudo apt-get install git  
    mkdir git  
    git config --global user.name “alice”  
    git config --global user.email alice@mail.com  
    git config --global core.editor gedit  
    git config --global merge.tool kdiff3  
    git config --global credential.helper cache  
    git config --global push.default simple  
    git config --list  

## Clone SXP

    git clone https://github.com/pja35/Kraken-Free-Dragon.git  

## Install compiler tools

    sudo apt-get install ant


## Possibly: update gtk/jfx distribution

    [sudo apt-get install gtk+3.0]
    [sudo apt-get install libswt-gtk-3-java]
    [sudo apt-get install libswt-gtk-3-java-gcj]
    sudo apt-get install libopenjfx-jni

## Compile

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