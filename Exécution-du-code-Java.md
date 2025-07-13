# 🛠️ Exécution du code
D'abord, vous devez vous assurez que Java est bien installé sur votre ordinateur
* Ouvre une invite de commandes (cmd) sous Windows (Terminal sous Mac/Linux).
* Tape la commande `java -version`. Cette commande devrait vous dire la version de Java qui est installé sur votre ordinateur
* Tape aussi la commande `javac -version`. Cette commande devrait vous dire la version du compilateur de Java installé sur votre ordinateur
* _Note: Ces commandes fonctionnent seulement si Java et le compilateur de Java sont installés et que le chemin où le répertoire de Java se trouve est aussi mis dans le `PATH` des variables d'environnement (À expliquer en classe pour que ce soit plus clair)_

## Exécution du code dans le fichier Main.java
* Ouvre une invite de commandes (cmd) sous Windows (Terminal sous Mac/Linux).
* Navigue vers le dossier où se trouve votre fichier Main.java
* D'abord, exécute la commande `javac Main.java`. Ceci va générer un fichier Main.class
* Par la suite, exécute la commande `java Main`. Tu devrais voir le message `Hello World` dans l'invite de commandes.

_NB: Parfois, il est nécessaire de mettre `-cp .` quand on exécute le fichier Main.class pour spécifier le chemin de la classe à Java. _
_Exemple: `java -cp . Main`. On dit à Java que le chemin de la classe à exécuter est le dossier courant._

En utilisant l'ordinateur de l'école, Java et Javac devraient être se trouver sur le chemin, c'est-à-dire dans la variable `PATH `des variables d'environnement. Mais il se peut que pour certaines personnes, ce ne soit pas le cas. Malheureusement, on n'a pas l'autorisation pour modifier les variables d'environnement des ordinateurs de l'école. Dans ce cas, on va compiler avec le chemin complet où se trouve Java sur L'ordinateur.
Par exemple, si java se trouve dans `C:\Program Files\Java Development Kit\21\bin`.
* Pour compiler sur Windows, on peut écrire `"C:\Program Files\Java Development Kit\21\bin\javac.exe" Main.java `
* Ensuite pour exécuter le code: `"C:\Program Files\Java Development Kit\21\bin\java.exe" -cp . Main`