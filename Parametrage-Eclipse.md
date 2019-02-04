# Workspace

# Tomcat
## Paramétrage de base
Dans Eclipse : window/preferences/server/Runtime Environnement
Ajouter un tomcatv8.0 et parcourir les dossiers pour retrouver le tomcat téléchargé.
Tout en sélectionnant la version de java précédemment mise en place (jdk1.8).

## Création du serveur
Dans l'onglet "Serveur" d'Eclipse, ajouter un nouveau serveur.
(basique : juste faire ajouter serveur, choisir le paramétrage déjà préparé et ok :) )

# Maven

Dans Eclipse : window/preferences/Maven/Installations ajouter le Maven téléchargé et cocher la case pour l'utiliser.
Appliquer le changement.

# Tester l'environnement

Dans l'onglet Server du Tomcat, ajouter la webapp volleyback.
Lancer le serveur tomcat et tester l'url suivante : http://localhost:8080/volleyback/