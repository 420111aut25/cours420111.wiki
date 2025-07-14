## 🔁 Parcourir un tableau

### 🌀 Boucle `for` classique

```java
for (int i = 0; i < notes.length; i++) {
    System.out.println(notes[i]);
}
```

### 🧘 Boucle `for-each` (plus simple)

```java
for (int note : notes) {
    System.out.println(note);
}
```

💡 `note` prend successivement **chaque valeur du tableau**.

---

---

## 🔁 Parcourir un tableau 2D

### 🌀 Boucles `for` imbriquées

```java
for (int i = 0; i < matrice.length; i++) {
    for (int j = 0; j < matrice[i].length; j++) {
        System.out.print(matrice[i][j] + " ");
    }
    System.out.println();
}
```

💡 `matrice.length` donne le **nombre de lignes**
💡 `matrice[i].length` donne le **nombre de colonnes** de la ligne `i`

---

## 🧘 Boucle `for-each` (plus lisible)

```java
for (int[] ligne : matrice) {
    for (int valeur : ligne) {
        System.out.print(valeur + " ");
    }
    System.out.println();
}
```