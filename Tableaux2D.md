
---

# 🧮 Les tableaux 2D en Java

Un **tableau 2D** permet de stocker des **valeurs dans un tableau de tableaux** — comme un **tableau à double entrée**, ou **matrice**.

C’est très utile pour représenter des **grilles**, **tableaux de données**, **plateaux de jeu**, etc.

---

## 🏗️ Déclaration et création

### ✏️ Déclarer un tableau 2D

```java
int[][] matrice;
```

### 🛠️ Créer un tableau 2D

```java
matrice = new int[3][4];  // 3 lignes, 4 colonnes
```

Ou tout en une ligne :

```java
int[][] matrice = new int[3][4];
```

💡 Tous les éléments sont initialisés à 0 (ou à la valeur par défaut du type).

---

## 🧊 Accès aux éléments

On accède à un élément avec **2 indices** : `[ligne][colonne]`

```java
matrice[0][2] = 7;                   // Affecte 7 à la ligne 0, colonne 2
System.out.println(matrice[0][2]);  // Affiche 7
```

❌ Hors limites ? → `ArrayIndexOutOfBoundsException`

---

## 🪞 Initialisation rapide

On peut remplir un tableau 2D directement :

```java
int[][] matrice = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

---

## 📏 Taille d’un tableau 2D

| Expression          | Signification                    |
| ------------------- | -------------------------------- |
| `matrice.length`    | Nombre de **lignes**             |
| `matrice[0].length` | Nombre de **colonnes** (ligne 0) |

⚠️ Les tableaux 2D peuvent être **irréguliers** (pas le même nombre de colonnes partout).

---

## 🧪 Exemples simples

```java
int[][] grille = new int[2][3];

grille[0][0] = 1;
grille[1][2] = 9;

System.out.println(grille[1][2]);   // 9
System.out.println(grille.length); // 2 lignes
System.out.println(grille[0].length); // 3 colonnes
```

---

## 🔥 À retenir

* Un tableau 2D est un **tableau de tableaux**.
* On accède à une case avec **\[ligne]\[colonne]**.
* `.length` fonctionne à chaque niveau (`matrice.length`, `matrice[i].length`).
* Attention aux **indices hors limites** et aux **lignes irrégulières**.

---