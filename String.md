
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






