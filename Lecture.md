
---

# 📂 Lire un fichier texte avec `Scanner` en Java

La classe **`Scanner`** permet aussi de **lire le contenu d’un fichier texte** très facilement, ligne par ligne.

---

## 🧱 Importer les classes nécessaires

```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;
```

---

## 📄 Exemple simple de lecture d’un fichier

```java
public class LectureFichier {
    public static void main(String[] args) {
        try {
            File fichier = new File("donnees.txt");
            Scanner sc = new Scanner(fichier);

            while (sc.hasNextLine()) {
                String ligne = sc.nextLine();
                System.out.println(ligne);
            }

            sc.close();
        } catch (FileNotFoundException e) {
            System.out.println("Fichier introuvable !");
        }
    }
}
```

---

## 🔍 Explications

| Instruction                               | Rôle                                 |
| ----------------------------------------- | ------------------------------------ |
| `File fichier = new File("donnees.txt");` | Crée une référence vers le fichier   |
| `Scanner sc = new Scanner(fichier);`      | Ouvre le fichier pour lecture        |
| `sc.hasNextLine()`                        | Vérifie s’il reste une ligne         |
| `sc.nextLine()`                           | Lit la ligne suivante                |
| `sc.close()`                              | Ferme le scanner (libère ressources) |
| `catch (FileNotFoundException e)`         | Gère le cas où le fichier est absent |

---

## ⚠️ Points importants

* **Toujours gérer l’exception** `FileNotFoundException` quand tu ouvres un fichier.
* **Pense à fermer** le scanner avec `sc.close()` pour libérer les ressources.
* La méthode `nextLine()` lit une **ligne complète** du fichier.

---

## 🧠 À retenir

* `Scanner` est simple à utiliser pour lire un fichier texte.
* Utilise une boucle `while (sc.hasNextLine())` pour lire toutes les lignes.
* Gère toujours les erreurs avec un `try-catch`.
* Ferme le scanner après utilisation.

---