
---

# Les chaînes de caractères

🍥 [Lien vers la classe String de l'API Java](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/lang/String.html)

---

## Les Strings c’est quoi?

En Java, une **chaîne de caractères** (ou *String*) est un objet qui représente une **séquence de caractères**.
Contrairement à certains langages où les chaînes sont simplement des tableaux de caractères (`char[]`), en Java, elles sont des **objets** de la classe `String`.

Exemple :

```java
String message = "Bonjour !";
```
---

## Utilisation simple

Créer une chaîne :

```java
String nom = "Alice";

//Afficher une chaîne :

System.out.println(nom);
```

Connaître la longueur :

```java
int longueur = nom.length(); // renvoie 5
```

---

## Concaténation

La **concaténation** permet de **combiner plusieurs chaînes** en une seule.

### Utilisation de l’opérateur `+` :

```java
String prenom = "Alice";
String message = "Bonjour, " + prenom + " !";
System.out.println(message); // Bonjour, Alice !
```

### Concaténation avec des nombres :

```java
int age = 20;
String info = "Elle a " + age + " ans.";
System.out.println(info); // Elle a 20 ans.
```

Voici un exercice adapté à ton cours sur les chaînes de caractères en Java :

---

### 🧠 **Exercice – Manipulation de chaînes de caractères**

#### 🎯 Objectif :

Utiliser les notions de création de chaînes, longueur, concaténation, et affichage en Java.

---

#### 📝 Consigne :

Écris un programme Java qui fait les étapes suivantes :

1. Crée deux variables `String` : une pour un prénom et une pour un nom de famille (par exemple : `"Alice"` et `"Durand"`).
2. Concatène ces deux chaînes pour former le **nom complet**, séparé par un espace.
3. Affiche le message :
   `"Bonjour, [nom complet] !"`,
   en utilisant la concaténation.
4. Affiche ensuite la **longueur du nom complet** (en incluant l’espace).
5. Affiche enfin cette phrase :
   `"Votre nom complet contient [X] caractères."`
   (où `X` est le nombre de caractères).

---

#### 🧪 Exemple attendu (si `prenom = "Alice"` et `nom = "Durand"`) :

```
Bonjour, Alice Durand !
Votre nom complet contient 12 caractères.
```

---

#### 🧩 Astuces :

* Utilise `+` pour concaténer.
* La méthode `.length()` fonctionne sur les objets de type `String`.

---


