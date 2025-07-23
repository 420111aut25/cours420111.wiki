
---

# 🧮 **Exercices – Tableaux en Java (sans boucle) avec sorties attendues**

---

### 🧪 **Exercice 1 – Création et accès**

Crée un tableau de 3 entiers :

```java
int[] nombres = {10, 20, 30};
```

Affiche le premier et le dernier élément.

### Sortie attendue

```
Premier élément : 10
Dernier élément : 30
```

---

### 🧪 **Exercice 2 – Longueur d’un tableau**

Crée un tableau de chaînes :

```java
String[] prenoms = {"Alice", "Bob", "Carla", "Dan"};
```

Affiche la longueur du tableau.

### Sortie attendue

```
Nombre de prénoms : 4
```

---

### 🧪 **Exercice 3 – Concaténation de plusieurs éléments**

Crée :

```java
String[] animaux = {"Chien", "Chat", "Lapin"};
```

Concatène les 3 éléments dans une phrase.

### Sortie attendue

```
Chien, Chat et Lapin
```

---

### 🧪 **Exercice 4 – Somme manuelle**

Crée :

```java
int[] notes = {14, 16, 12};
```

Calcule et affiche la somme des notes.

### Sortie attendue

```
Somme des notes : 42
```

---

### 🧪 **Exercice 5 – Moyenne sans boucle**

Toujours avec :

```java
int[] notes = {14, 16, 12};
```

Calcule la moyenne en `double`.

### Sortie attendue

```
La moyenne est de : 14.0
```

---

### 🧪 **Exercice 6 – Accès avec opérations**

Crée :

```java
int[] valeurs = {4, 8, 2, 10};
```

Affiche la somme du 1er et du dernier élément, multipliée par 2.

### Sortie attendue

```
(4 + 10) * 2 = 28
```

---

### 🧪 **Exercice 7 – Conversion de `String[]` en int**

Crée :

```java
String[] nombresTextes = {"5", "8", "3"};
```

Convertis et additionne les éléments.

### Sortie attendue

```
Somme convertie : 16
```

---

### 🧪 **Exercice 8 – Tableaux et `String.format()`**

À partir de :

```java
String[] user = {"Lucie", "Durand", "Toulouse"};
```

Utilise `String.format(...)` pour produire l'affichage suivant :

### Sortie attendue

```
Nom : Durand
Prénom : Lucie
Ville : Toulouse
```

---

### 🧪 **Exercice 9 – Longueur des mots**

Crée :

```java
String[] mots = {"Bonjour", "à", "tous"};
```

Affiche la longueur de chaque mot.

### Sortie attendue

```
"Bonjour" contient 7 lettres
"à" contient 1 lettre
"tous" contient 4 lettres
```

---

### 🧪 **Exercice 10 – `args[]` et calcul**

Crée un programme qui reçoit 2 arguments depuis la ligne de commande :
Par exemple :

```bash
java MonProgramme 25 30
```

Additionne les 2 valeurs.

### Sortie attendue

```
Arguments reçus : 25 et 30
Somme : 55
```

---

# 🧮 **Exercices – Tableaux 2D en Java (sans boucle) avec sorties attendues**

> ✅ Autorisé : Accès manuel aux éléments, opérations, concaténation, String.format, etc.
> 🚫 Interdit : `for`, `while`, `do while`

---

### 🧪 **Exercice 1 – Création et accès simple**

Crée un tableau 2D :

```java
int[][] matrice = {
  {1, 2},
  {3, 4}
};
```

Affiche la première ligne et la deuxième colonne.

### Sortie attendue

```
Premier élément de la première ligne : 1
Deuxième élément de la deuxième ligne : 4
```

---

### 🧪 **Exercice 2 – Affichage d'une ligne entière**

Crée :

```java
String[][] tableau = {
  {"Alice", "Bob"},
  {"Carla", "Dan"}
};
```

Affiche la **deuxième ligne** complète.

### Sortie attendue

```
Carla Dan
```

---

### 🧪 **Exercice 3 – Concaténation verticale**

Crée :

```java
String[][] prenoms = {
  {"Jean", "Luc"},
  {"Sophie", "Marie"}
};
```

Affiche une phrase pour chaque prénom :
`Bonjour, [prenom] !`

### Sortie attendue

```
Bonjour, Jean !
Bonjour, Luc !
Bonjour, Sophie !
Bonjour, Marie !
```

---

### 🧪 **Exercice 4 – Somme manuelle dans une grille**

Crée :

```java
int[][] points = {
  {5, 7},
  {4, 9}
};
```

Affiche la **somme totale** des éléments.

### Sortie attendue

```
Somme totale : 25
```

---

### 🧪 **Exercice 5 – Moyenne de 4 valeurs**

Avec :

```java
double[][] notes = {
  {12.5, 13.5},
  {14.0, 10.0}
};
```

Calcule la moyenne des 4 valeurs (en `double`, précision 1 chiffre).

### Sortie attendue

```
Moyenne : 12.5
```

---

### 🧪 **Exercice 6 – Accès et opérations combinées**

Crée :

```java
int[][] tab = {
  {2, 4, 6},
  {1, 3, 5}
};
```

Additionne la première valeur de la première ligne avec la dernière valeur de la deuxième ligne.

### Sortie attendue

```
2 + 5 = 7
```

---

### 🧪 **Exercice 7 – Conversion d’un tableau de chaînes en entiers**

Crée :

```java
String[][] nombres = {
  {"5", "3"},
  {"8", "4"}
};
```

Convertis tous les éléments en int et affiche la somme.

> 🧩 Utilise `Integer.parseInt()`

### Sortie attendue

```
Somme totale : 20
```

---

### 🧪 **Exercice 8 – Utilisation de String.format()**

Crée :

```java
String[][] contact = {
  {"Alice", "Durand"},
  {"Bob", "Martin"}
};
```

Affiche les identités au format :
`Nom : [nom], Prénom : [prénom]`

### Sortie attendue

```
Nom : Durand, Prénom : Alice
Nom : Martin, Prénom : Bob
```

---

### 🧪 **Exercice 9 – Longueur des chaînes 2D**

Crée :

```java
String[][] mots = {
  {"Bonjour", "à"},
  {"tous", "!"}
};
```

Affiche le mot et sa longueur pour chaque case.

### Sortie attendue

```
"Bonjour" contient 7 lettres
"à" contient 1 lettre
"tous" contient 4 lettres
"!" contient 1 lettre
```

---

### 🧪 **Exercice 10 – Utilisation des arguments pour remplir une matrice**

À partir d’un programme exécuté comme :

```bash
java MonProgramme 10 20 30 40
```

Utilise les 4 arguments pour remplir une matrice `int[2][2]`, puis affiche la somme de tous les éléments.

> 🧩 Conversion via `Integer.parseInt(args[i])`

### Sortie attendue (si les args sont 10 20 30 40)

```
Éléments reçus : 10, 20, 30, 40
Somme totale : 100
```

---

