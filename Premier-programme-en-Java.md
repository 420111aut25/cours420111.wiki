# ☕ Premier programme en Java
Bien avant de créer notre premier programme. Il est important de comprendre que le code Java doit se trouver dans un fichier dont le nom de termine par .java. On dit donc que l'extension du fichier est `.java`.
* Crée un fichier java et nomme-le `Main.java` en utilisant notepad++ ou Visual Studio Code
* Ensuite, tape le code suivant dans le fichier `Main.java`
_Suggestion: Veuillez prendre le temps de taper le code au lieu de juste le copier_
```java 
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```
---
### 🧩 Classe
* En Java, chaque ligne de code qui s’exécute doit se trouver à l’intérieur d’une classe.
    + _On reviendra sur la notion de classe un peu plus tard. Pour l'instant, il faut se rappeler qu'on doit toujours avoir une classe en Java pour exécuter notre code_
    + C'est ce qu'on fait à la première ligne en écrivant: `public class Main`
    + Le nom de la classe doit toujours commencer par une lettre majuscule (selon les standards), mais ce n'est pas obligatoire pour faire fonctionner le code. Dans l’exemple qu’on utilise souvent pour commencer, la classe s’appelle Main.
    + Quand tu enregistres ton fichier, le nom du fichier doit être exactement le même que le nom de la classe, avec `.java` à la fin. Donc si ta classe s'appelle Main, ton fichier doit s'appeler Main.java.
    + `public` est un modificateur d'accès qui veut tout simplement dire que ta classe peut être accédée à partir de n'importe quelle autre classe. _Cette notion sera couverte plus tard dans le cours ou dans votre 2e cours de Java_
---
## 🏁 La méthode main
* La méthode main() est obligatoire et tu la verras dans chaque programme Java. C’est le point de départ du programme.
* Tout le code placé à l’intérieur de la méthode `main()` sera exécuté quand tu lances le programme.
_NB: Pour l'instant, ne t'inquiète pas encore pour les autres mots clés se trouvant avant et après la méthode `main()`_
---
## 🖨️ System.out.println()
* À l’intérieur de la méthode `main()`, on peut utiliser la méthode `println()` pour afficher une ligne de texte à l’écran.
* Cela permet d’écrire un message dans la console quand le programme s’exécute.
* Ne t’inquiète pas trop pour le moment de comment fonctionnent exactement `System`, `out `et `println()`. Pour l’instant, retiens simplement que tu dois les utiliser ensemble séparés par un point `System.out.println()` pour afficher un message à l’écran.
* Le message doit se trouver à l'intérieur des parenthèses de `println()` et le message doit aussi être entouré des guillements doubles: `"Hello World"`
---
# 📌 Remarques importantes sur la syntaxe en Java
* 🧩 Les accolades `{}` servent à délimiter un bloc de code. Par exemple, elles indiquent où une classe ou une méthode commence et où elle se termine.
* 🔚 Chaque instruction (ligne de code) doit se terminer par un point-virgule `;`. C’est obligatoire, sinon tu auras une erreur lors de la compilation.
