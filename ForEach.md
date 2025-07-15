
---

# 🔁 La boucle `for-each` en Java

La boucle **`for-each`** (ou **boucle améliorée `for`**) permet de **parcourir facilement les éléments d’un tableau ou d’une collection**, **sans se soucier des indices**.

Elle est plus **lisible** et **plus sûre** que la boucle `for` classique quand tu n’as pas besoin de manipuler les indices manuellement.

---

## 🧱 Structure d’une boucle `for-each`

```java
for (Type element : collection) {
    // instructions à exécuter pour chaque élément
}
```

| Élément      | Rôle                                                  |
| ------------ | ----------------------------------------------------- |
| `Type`       | Le type des éléments (ex : `int`, `String`)           |
| `element`    | Une variable temporaire pour chaque valeur            |
| `collection` | Un tableau (`array`) ou une collection (`List`, etc.) |

---

## 🔂 Exemple simple avec un tableau

```java
int[] notes = {12, 15, 8, 17};

for (int note : notes) {
    System.out.println("Note : " + note);
}
```

🔎 Ce code affiche :

```
Note : 12  
Note : 15  
Note : 8  
Note : 17
```

💡 À chaque tour, la variable `note` prend la **valeur d’un élément du tableau**, dans l’ordre.

---

## 🧑‍🏫 Exemple avec des chaînes de caractères

```java
String[] prenoms = {"Alice", "Bob", "Claire"};

for (String nom : prenoms) {
    System.out.println("Bonjour " + nom + " !");
}
```

---

## 🎯 Quand utiliser `for-each` ?

Utilise `for-each` quand :

* Tu veux **parcourir tous les éléments d’un tableau ou d’une liste**
* Tu **n’as pas besoin de connaître l’indice** actuel
* Tu veux du code **plus clair** et **moins sujet aux erreurs**

---

## ⚠️ Limitations

* Tu **ne peux pas modifier les éléments d’un tableau** directement avec `for-each`.
* Tu **n’as pas accès à l’indice** (`i`) de l’élément courant.
* Pas adapté si tu as besoin de **parcourir partiellement** une structure ou de **sauter des éléments**.

---

## 🔁 Comparaison avec la boucle `for` classique

```java
// Boucle for classique
for (int i = 0; i < notes.length; i++) {
    System.out.println(notes[i]);
}

// Boucle for-each
for (int note : notes) {
    System.out.println(note);
}
```

✅ Même résultat, mais **code plus lisible avec for-each** (s’il n’y a pas besoin de `i`).

---

## 🧠 À retenir

* La boucle `for-each` est **idéale pour lire** les éléments d’un tableau ou d’une collection.
* Elle est **plus concise et plus sûre** qu’une boucle `for` classique.
* À éviter si tu as besoin de **l’indice** ou de **modifier** les éléments.

---
