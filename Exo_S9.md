

# 🔁 **Exercices – Boucles `for` en Java avec `args[]` et tableaux**

---

### 🧪 **Exercice 1 – Afficher chaque argument avec son index**

💡 Utilise une boucle `for` pour afficher tous les arguments passés à l'exécution.

> Exécution :

```bash
java Main Alice Bob Carla
```
 
### Objectif :

Afficher :

```
Argument 0 : Alice  
Argument 1 : Bob  
Argument 2 : Carla
```

---

### 🧪 **Exercice 2 – Somme des entiers d’un tableau**

```java
int[] nombres = {4, 7, 2, 9};
```

Utilise une boucle `for` pour calculer et afficher la somme des éléments.

### Sortie attendue

```
Somme des éléments : 22
```

---

### 🧪 **Exercice 3 – Compter les mots de longueur ≥ 5**

```java
String[] mots = {"Java", "Programmation", "Code", "Tableau", "if"};
```

Utilise une boucle `for` et `if` pour compter combien de mots ont une longueur ≥ 5.

### Sortie attendue

```
Mots de 5 lettres ou plus : 3
```

---

### 🧪 **Exercice 4 – Moyenne des nombres reçus en argument**

Exécution :

```bash
java Main 10 15 20
```

Convertis chaque argument en `int` et calcule la moyenne avec une boucle `for`.

### Sortie attendue

```
Nombres reçus : 10 15 20  
Moyenne : 15.0
```

---

### 🧪 **Exercice 5 – Afficher une grille 2D avec des boucles imbriquées**

```java
int[][] matrice = {
  {1, 2, 3},
  {4, 5, 6}
};
```

Utilise deux `for` pour afficher tous les éléments ligne par ligne.

### Sortie attendue

```
1 2 3  
4 5 6
```

---

# 🔁 **Exercices – Boucle `while` en Java**

---

### 🧪 **Exercice 1 – Afficher les 5 premiers entiers**

Utilise une boucle `while` pour afficher les entiers de 1 à 5.

### Sortie attendue

```
1
2
3
4
5
```

---

### 🧪 **Exercice 2 – Afficher chaque argument jusqu’à un mot donné**

Exécution :

```bash
java Main Bonjour stop Encore
```

Utilise `while` pour afficher chaque mot de `args[]` **jusqu'à** ce que le mot `"stop"` soit rencontré.

> Ne pas afficher `"stop"` lui-même.

### Sortie attendue

```
Argument 0 : Bonjour
```

---

### 🧪 **Exercice 3 – Afficher les éléments d’un tableau en `while`**

```java
int[] notes = {12, 15, 9};
```

Utilise `while` pour afficher chaque note.

### Sortie attendue

```
Note 0 : 12
Note 1 : 15
Note 2 : 9
```

---

### 🧪 **Exercice 4 – Compter les entiers pairs entre deux bornes**

```java
int a = 3;
int b = 10;
```

Utilise `while` pour compter et afficher les entiers **pairs uniquement** entre `a` et `b` inclus.

### Sortie attendue

```
Nombre pair : 4
Nombre pair : 6
Nombre pair : 8
Nombre pair : 10
```

---

### 🧪 **Exercice 5 – Somme d’arguments numériques**

Exécution :

```bash
java Main 2 4 6 8
```

Utilise `while` pour convertir chaque `args[i]` en `int` et calculer leur somme.

### Sortie attendue

```
Somme : 20
```

---


---

### 🧪 **Exercice 1 – Afficher les nombres de 1 à 5**

Utilise une boucle `do...while` pour afficher les entiers de 1 à 5.

### Sortie attendue

```
1
2
3
4
5
```

---

### 🧪 **Exercice 2 – Parcourir un tableau d’entiers**

```java
int[] nombres = {10, 20, 30};
```

Utilise une boucle `do...while` pour afficher tous les éléments du tableau.

### Sortie attendue

```
Élément 0 : 10  
Élément 1 : 20  
Élément 2 : 30
```

---

### 🧪 **Exercice 3 – Additionner les nombres passés en arguments**

Exécution :

```bash
java Main 3 6 9
```

Utilise `do...while` pour additionner tous les nombres dans `args[]` (après les avoir convertis avec `Integer.parseInt`).

### Sortie attendue

```
Somme : 18
```

---

### 🧪 **Exercice 4 – Afficher les lettres d’un mot une à une**

```java
String mot = "Java";
```

Utilise une boucle `do...while` et `charAt(i)` pour afficher chaque lettre du mot.

### Sortie attendue

```
Lettre 0 : J  
Lettre 1 : a  
Lettre 2 : v  
Lettre 3 : a
```

---

### 🧪 **Exercice 5 – Compter les chaînes de plus de 5 caractères**

```java
String[] mots = {"Code", "Programmation", "if", "variable"};
```

Utilise `do...while` pour compter les chaînes dont la longueur est > 5.

### Sortie attendue

```
Nombre de mots > 5 caractères : 2
```

---


# 🔁 **Exercices – Boucles `for-each` en Java**

---

### 🧪 **Exercice 1 – Afficher tous les arguments passés**

Exécution :

```bash
java Main ChatGPT OpenAI Java
```

Affiche tous les arguments avec une boucle `for-each`.

### Sortie attendue

```
Argument : ChatGPT
Argument : OpenAI
Argument : Java
```

---

### 🧪 **Exercice 2 – Somme des éléments d’un tableau**

```java
int[] nombres = {3, 6, 9, 12};
```

Utilise `for-each` pour calculer et afficher la somme.

### Sortie attendue

```
Somme des éléments : 30
```

---

### 🧪 **Exercice 3 – Afficher les lettres d’un mot**

```java
String mot = "Hello";
```

Utilise une boucle `for-each` (sur un tableau de `char`) pour afficher chaque lettre.

### Sortie attendue

```
H
e
l
l
o
```

---

### 🧪 **Exercice 4 – Compter les mots courts**

```java
String[] mots = {"Java", "Code", "Programmation", "if", "var"};
```

Utilise `for-each` pour compter les mots de moins de 5 lettres.

### Sortie attendue

```
Nombre de mots courts (<5) : 4
```

---

### 🧪 **Exercice 5 – Afficher les arguments en majuscule**

Exécution :

```bash
java Main java python ruby
```

Affiche chaque argument en majuscule avec `for-each` et `toUpperCase()`.

### Sortie attendue

```
JAVA
PYTHON
RUBY
```

---

# 🔁 **Exercices – Boucles imbriquées en Java**

---

### 🧪 **Exercice 1 – Afficher un tableau 2D**

```java
int[][] matrice = {
  {1, 2},
  {3, 4},
  {5, 6}
};
```

Utilise deux boucles `for` imbriquées pour afficher tous les éléments, ligne par ligne.

### Sortie attendue

```
1 2 
3 4 
5 6 
```

---

### 🧪 **Exercice 2 – Table de multiplication**

Affiche la table de multiplication de 1 à 5.

Utilise deux boucles `for` imbriquées.

### Sortie attendue

```
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3
1 x 4 = 4
1 x 5 = 5
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
2 x 4 = 8
2 x 5 = 10
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
3 x 5 = 15
4 x 1 = 4
4 x 2 = 8
4 x 3 = 12
4 x 4 = 16
4 x 5 = 20
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
```

---

### 🧪 **Exercice 3 – Motif carré d’étoiles**

Affiche un carré 4x4 d’étoiles (`*`).

Utilise des boucles imbriquées.

### Sortie attendue

```
****
****
****
****
```

---

### 🧪 **Exercice 4 – Addition de deux matrices 2D**

```java
int[][] A = {
  {1, 2},
  {3, 4}
};
int[][] B = {
  {5, 6},
  {7, 8}
};
```

Utilise des boucles imbriquées pour additionner A et B élément par élément, puis affiche la matrice résultat.

### Sortie attendue

```
6 8 
10 12 
```

---

### 🧪 **Exercice 5 – Afficher les arguments en grille**

Suppose que `args[]` contient 6 mots.

Affiche les mots en **grille 2 lignes x 3 colonnes**.

Exécution :

```bash
java Main un deux trois quatre cinq six
```

### Sortie attendue

```
un deux trois 
quatre cinq six 
```

---

# 🔁 **Exercices – Utilisation de `break` et `continue` en Java**

---

### 🧪 **Exercice 1 – Afficher les nombres de 1 à 10, mais s’arrêter à 6**

Utilise une boucle `for` et un `break` pour afficher les nombres de 1 à 10, mais arrête la boucle dès que le nombre atteint 6.

### Sortie attendue

```
1
2
3
4
5
6
```

---

### 🧪 **Exercice 2 – Afficher les nombres de 1 à 10 en sautant le 5**

Utilise une boucle `for` et un `continue` pour afficher les nombres de 1 à 10, mais saute le nombre 5 (ne l’affiche pas).

### Sortie attendue

```
1
2
3
4
6
7
8
9
10
```

---

### 🧪 **Exercice 3 – Trouver la première chaîne vide dans un tableau**

```java
String[] mots = {"chat", "chien", "", "oiseau"};
```

Parcours le tableau avec une boucle `for`. Affiche la position du premier mot vide (`""`) et arrête la boucle grâce à `break`.

### Sortie attendue

```
Première chaîne vide à l’indice : 2
```

---

### 🧪 **Exercice 4 – Afficher uniquement les mots commençant par 'a'**

```java
String[] mots = {"arbre", "chat", "animal", "chien"};
```

Utilise `continue` dans une boucle `for` pour n’afficher que les mots qui commencent par la lettre `'a'`.

### Sortie attendue

```
arbre
animal
```

---

### 🧪 **Exercice 5 – Boucle infinie avec `break` à 10**

Écris une boucle `while(true)` qui affiche les nombres de 1 à 15, mais s’arrête dès que le nombre atteint 10, grâce à un `break`.

### Sortie attendue

```
1
2
3
4
5
6
7
8
9
10
```

---

# 🔀 **Exercices mixtes – Concepts combinés en Java**

---

### 🧪 **Exercice 1 – Arguments en majuscule**

Utilise `args[]` et une boucle `for-each` pour afficher chaque argument en majuscule.

---

### 🧪 **Exercice 2 – Somme d’un tableau d’entiers**

Déclare un tableau `int[]` avec les valeurs `{2, 4, 6, 8}`.
Calcule la somme de ses éléments avec une boucle `while`.
Affiche la somme.

### Sortie attendue

```
Somme : 20
```

---

### 🧪 **Exercice 3 – Première chaîne vide**

Déclare un tableau de chaînes :

```java
String[] mots = {"chien", "chat", "", "oiseau"};
```

Parcours ce tableau avec une boucle `for`.
Affiche l’indice de la première chaîne vide et arrête la boucle avec `break`.

### Sortie attendue

```
Première chaîne vide à l’indice : 2
```

---

### 🧪 **Exercice 4 – Afficher les nombres pairs**

Utilise une boucle `for` pour afficher les nombres pairs de 1 à 20.
Utilise `continue` pour sauter les nombres impairs.

### Sortie attendue

```
2
4
6
8
10
12
14
16
18
20
```

---

### 🧪 **Exercice 5 – Moyenne arrondie**

Déclare un tableau `double[]` : `{12.5, 15.0, 14.25, 18.75}`.
Calcule la moyenne avec une boucle `for-each`.
Affiche la moyenne arrondie à 2 décimales avec `String.format`.

### Sortie attendue

```
Moyenne : 15.13
```

---

### 🧪 **Exercice 6 – Afficher arguments jusqu’à “stop”**

Parcours `args[]` avec une boucle `for`.
Affiche chaque argument jusqu’à rencontrer la chaîne `"stop"`.
Utilise `break` pour arrêter la boucle.

---

### 🧪 **Exercice 7 – Table de multiplication inversée**

Avec deux boucles `for` imbriquées, affiche la table de multiplication de 5 à 1, dans l’ordre décroissant.

### Sortie attendue

```
5 x 5 = 25
5 x 4 = 20
5 x 3 = 15
5 x 2 = 10
5 x 1 = 5
4 x 5 = 20
4 x 4 = 16
4 x 3 = 12
4 x 2 = 8
4 x 1 = 4
3 x 5 = 15
3 x 4 = 12
3 x 3 = 9
3 x 2 = 6
3 x 1 = 3
2 x 5 = 10
2 x 4 = 8
2 x 3 = 6
2 x 2 = 4
2 x 1 = 2
1 x 5 = 5
1 x 4 = 4
1 x 3 = 3
1 x 2 = 2
1 x 1 = 1
```

---

### 🧪 **Exercice 8 – Sous-chaînes d’un mot**

Déclare une chaîne `String mot = "programmation";`.
Affiche les 3 premiers caractères puis les 3 derniers avec `substring`.

### Sortie attendue

```
3 premiers caractères : pro
3 derniers caractères : ion
```

---

### 🧪 **Exercice 9 – Compter mots de longueur paire**

Déclare un tableau `String[] mots = {"java", "code", "hello", "world", "AI"}`.
Compte combien de mots ont un nombre de caractères pair.
Affiche le résultat.

### Sortie attendue

```
Nombre de mots avec longueur paire : 4
```

---

### 🧪 **Exercice 10 – Somme avec seuil**

Avec `args[]` contenant des nombres entiers, utilise une boucle `while` pour additionner ces nombres.
Arrête-toi dès que la somme dépasse 100.
Affiche la somme finale.

---


### 🧪 **Exercice A – Masquer une adresse email**

À partir de l’adresse suivante :

```java
String email = "alexandre.durand@example.com"
```

Affiche une version "masquée" :

```text
a*********@example.com
```

> Contraintes :

* Garde la **première lettre** du nom d’utilisateur
* Remplace le reste avant le `@` par des `*`
* Ne pas utiliser de boucle
* Utilise `substring()`, `charAt()`, `length()` et `String.format()` pour le rendu final