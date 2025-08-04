
*** 
![alt text](image.png)
![alt text](image-1.png)
<!-- Semaine 1-A -->



## Qu'est-ce que Java ?

**Java** est un langage de programmation **orienté objet** et **indépendant de la plateforme**, ce qui signifie que vous pouvez écrire du code Java sur un système d'exploitation (par exemple Windows) et l'exécuter sur n'importe quel autre système (par exemple Linux, Mac) sans modification. Java suit le principe du **"write once, run anywhere"** .

# Introduction_à_l’environnement_Java

${\textbf{\textsf{\color{red}POUR LINUX}}}$

```sh
wget https://www.oracle.com/java/technologies/downloads/?er=221886
sudo dpkg -i Downloads/jdk-23_linux-x64_bin.deb 
```
OR

sudo apt update
sudo apt install openjdk-11-jdk
---
${\textbf{\textsf{\color{red}POUR WINDOWS}}}$

Aller sur le site officiel de [oracle](https://www.oracle.com/java/technologies/downloads/?er=221886#jdk23-windows)


# Notepad++

Jusqu'à nouvel ordre vous ne pourrez coder exclusivement qu'avec Notepad++ dans mon cours.

Vous pouvez changer les couleurs dans la section suivante :
[config notepad](annexe/basic/configNotepad.png)

Je suggère **DansLeRush-Dark**, mais vous pouvez le personnaliser comme vous voulez.


## Concepts de base de Java

1. **Syntaxe Java** :
   Java a une syntaxe qui ressemble à d'autres langages comme C, C++, et C#. Si vous avez déjà utilisé l'un de ces langages, vous vous retrouverez rapidement avec Java.

   Exemple d'un programme simple en Java :

   ```java
   public class HelloWorld {
       public static void main(String[] args) {
           System.out.println("Hello, world!");
       }
   }
   ```

   **Explication** :
   - **public class HelloWorld** : Déclare une classe publique appelée `HelloWorld`. Le nom devra représenter l'utilité du code contenu dans cette classe. 
   - **public static void main(String[] args)** : C'est le point d'entrée de tout programme Java. La méthode `main` est ce qui est exécuté lorsque vous exécutez le programme.
   - **System.out.println("Hello, world!")** : Affiche la chaîne "Hello, world!" dans la console.

## Compilation et Exécution en Java

- **Compilation** : En Java, vous devez d'abord compiler le fichier source `.java` en bytecode `.class` avant de pouvoir l'exécuter.
  Commande de compilation :
  ```bash
  javac HelloWorld.java
  ```

- **Exécution** : Après avoir compilé le fichier `.java`, vous pouvez exécuter le programme en utilisant la commande `java` :
  ```bash
  java HelloWorld
  ```
---

### 🖨️ `System.out.print` et `System.out.println` – Java

#### 📌 1. Qu’est-ce que `System.out` ?

* `System` : classe prédéfinie dans `java.lang`.
* `out` : flux de sortie standard (normalement la console).
* `System.out` est donc utilisé pour afficher du texte à l'écran.

---

#### 🧩 2. `print()` vs `println()`

| Méthode     | Description                                           |
| ----------- | ----------------------------------------------------- |
| `print()`   | Affiche du texte **sans** retour à la ligne après.    |
| `println()` | Affiche du texte **avec** retour à la ligne à la fin. |

---

#### 🧪 3. Exemples de base :

```java
System.out.print("Bonjour ");
System.out.print("tout le monde !");
```

🖥️ **Sortie :**

```
Bonjour tout le monde !
```

---

```java
System.out.println("Bonjour");
System.out.println("tout le monde !");
```

🖥️ **Sortie :**

```
Bonjour
tout le monde !
```

---


#### 🔄 4. Combinaison avec `\n` (saut de ligne manuel)

```java
System.out.print("Ligne 1\nLigne 2");
```

🖥️ **Sortie :**

```
Ligne 1
Ligne 2
```

---

### ✅ En résumé :

* `print()` : reste sur la **même ligne**.
* `println()` : ajoute un **retour à la ligne** automatiquement.
* Utilisés pour **afficher du texte**, des **valeurs de variables**, ou **déboguer**.





***

---

## 🟨 Règles de base en Java

🔤 **Sensibilité à la casse**
→ Java distingue **majuscules et minuscules**.
`nom` ≠ `Nom` ≠ `NOM`.

🧱 **Délimitation des blocs**
→ Tout bloc de code (classe, méthode, boucle, condition, etc.) est entouré par **accolades `{}`**.

🔚 **Fin des instructions**
→ Chaque ligne d’instruction se termine par un **point-virgule `;`**.

💬 **Commentaires dans le code :**

| Type                    | Syntaxe     | Usage                          |
| ----------------------- | ----------- | ------------------------------ |
| Commentaire une ligne   | `//`        | Pour un commentaire bref       |
| Commentaire multi-ligne | `/* ... */` | Pour expliquer un bloc de code |

```java
// Ceci est un commentaire simple

/* Ceci est
   un commentaire
   sur plusieurs lignes */
```

---

## 🟦 Nomenclature Java

* ✅ Une **fonction dans une classe** = une **méthode**.
* Elle appartient à **la classe dans laquelle elle est définie**.

---

## 🟩 Conventions de nommage (cours)

| Élément                    | Convention         | Exemple                     | Technique utilisée |
| -------------------------- | ------------------ | --------------------------- | ------------------ |
| **Classe**                 | Majuscule initiale | `Animal`, `VoitureBleue`    | PascalCase         |
| **Méthode**                | Minuscule initiale | `afficherNom()`             | camelCase          |
| **Variable**               | Minuscule initiale | `nomClient`, `ageMoyen`     | camelCase          |
| **Constante**              | MAJUSCULE + `_`    | `TAUX_DE_TAXE`              | SNAKE\_CASE        |
| **Variable locale simple** | Lettre courte      | `i`, `j` (dans les boucles) | — |


Les variables à une seule lettre sont permises uniquement pour un usage local (dans une boucle for, par exemple) par exemple i ou j. Toutes les autres variables doivent avoir un nom significatif. Les tableau doivent avoir un nom qui sous-entend la pluralité.

---

## 🟧 Indentation et lisibilité

✏️ L’indentation ne change pas le comportement du code, mais elle :

* rend le code **plus lisible**,
* montre la **structure logique** du programme.

### 📌 Règles :

1. **Indentation = tabulation** (ou 4 espaces selon le style).
2. Chaque bloc (`{}`) **augmente** le niveau d’indentation.
3. Respecter la **cohérence** : ne pas mélanger tabulations et espaces.
4. Bien **aligner les blocs imbriqués** : boucles, conditions, classes, etc.

#### Exemple :

```java
public class Exemple {

    public static void main(String[] args) {
        int age = 18;

        if (age >= 18) {
            System.out.println("Majeur");
        } else {
            System.out.println("Mineur");
        }
    }

}
```

---

### ✅ Résumé

| Élément           | Exemple             | Rappel           |
| ----------------- | ------------------- | ---------------- |
| Classe            | `MaClasse`          | PascalCase       |
| Méthode           | `afficherProfil()`  | camelCase        |
| Variable          | `ageUtilisateur`    | camelCase        |
| Constante         | `TAUX_DE_TVA`       | MAJUSCULES + `_` |
| Commentaire       | `//` ou `/* ... */` | pour documenter  |
| Bloc de code      | `{ ... }`           | avec indentation |
| Fin d'instruction | `;`                 | obligatoire      |

---

Très bonne idée ! Voici les **conventions d’espacement en Java**, ajoutées clairement à la suite de tes règles. Elles complètent les conventions de nommage et d’indentation, pour un **code propre, lisible et standardisé**.

---

## 🟨 Conventions d’espacement en Java

Les **espaces** sont essentiels pour la **lisibilité du code**, mais doivent être utilisés de manière **cohérente**.

---

### 📌 1. Autour des opérateurs

✅ Toujours mettre **un espace** **avant et après** les opérateurs :

```java
int total = a + b - c * 2;
```

🚫 Mauvais :

```java
int total=a+b-c*2;
```

---

### 📌 2. Après les virgules

✅ Un espace **après chaque virgule**, pas avant :

```java
System.out.println(nom, age, ville);
```

🚫 Mauvais :

```java
System.out.println(nom,age,ville);
```

---

### 📌 3. Après les mots-clés (`if`, `for`, `while`, etc.)

✅ Mettre **un espace** entre le mot-clé et la parenthèse ouvrante :

```java
if (age >= 18) {
    System.out.println("Majeur");
}
```

🚫 Mauvais :

```java
if(age>=18){
```

---

### 📌 4. Entre les parenthèses et le contenu

✅ **Aucun espace** juste après `(` ou juste avant `)` :

```java
System.out.println(nom);
```

🚫 Mauvais :

```java
System.out.println( nom );
```

---

### 📌 5. Autour des accolades `{ }`

✅ L’accolade ouvrante est généralement **placée à la fin de la ligne de déclaration**, puis le bloc est indenté :

```java
public class Exemple {
    public static void main(String[] args) {
        if (x > 0) {
            System.out.println("Positif");
        }
    }
}
```

🚫 Mauvais :

```java
public class Exemple
{
    public static void main(String[] args)
    {
        if(x>0)
        {
            System.out.println("Positif");
        }
    }
}
```

*Note : Certaines équipes préfèrent les accolades sur une ligne séparée, mais **l’important est d’être cohérent dans tout le projet**.*

---

### 📌 6. Pas d’espace avant un point `.`

✅ Éviter tout espace avant ou après un point utilisé pour accéder aux membres :

```java
utilisateur.getNom();
```

🚫 Mauvais :

```java
utilisateur . getNom ();
```

---

## ✅ Résumé des règles d’espacement

| Cas                           | Bonne pratique               |
| ----------------------------- | ---------------------------- |
| Opérateurs                    | `a + b`, `x == y`, etc.      |
| Après une virgule             | `f(x, y)`                    |
| Mots-clés (`if`, `for`, etc.) | `if (` et non `if(`          |
| Parenthèses                   | `(x + 1)` et non `( x + 1 )` |
| Accès à un membre (`.`)       | `objet.methode()`            |
| Accolade ouvrante `{`         | Sur la **même ligne**        |

---



