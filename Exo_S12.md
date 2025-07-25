
---

# 📥 **Exercices – Entrées utilisateur en Java**

---

### 🧪 **Exercice 1 – Lire un prénom**

Demande à l’utilisateur de saisir son prénom (chaine de caractères) et affiche :
`Bonjour, [prénom] !`

---
 
### 🧪 **Exercice 2 – Lire un entier et afficher son double**

Demande à l’utilisateur de saisir un entier, puis affiche son double.

---

### 🧪 **Exercice 3 – Lire deux entiers et afficher leur somme**

Demande à l’utilisateur de saisir deux entiers, puis affiche la somme.

---

### 🧪 **Exercice 4 – Lire un nombre à virgule**

Demande à l’utilisateur de saisir un nombre à virgule (double) et affiche ce nombre arrondi à 2 décimales.

---

### 🧪 **Exercice 5 – Lire un caractère**

Demande à l’utilisateur de saisir un caractère (la première lettre d’un mot) et affiche ce caractère.

---

### 🧪 **Exercice 6 – Lire une phrase complète**

Demande à l’utilisateur de saisir une phrase complète (avec espaces), puis affiche-la.

---

### 🧪 **Exercice 7 – Calculer la moyenne de 3 notes**

Demande à l’utilisateur de saisir 3 notes (double), calcule la moyenne et affiche-la arrondie à 2 décimales.

---

### 🧪 **Exercice 8 – Vérifier si un nombre est pair**

Demande un entier, puis affiche `"Pair"` si le nombre est pair, sinon `"Impair"`.

---

### 🧪 **Exercice 9 – Lire un tableau de 5 entiers**

Demande à l’utilisateur de saisir 5 entiers, stocke-les dans un tableau, puis affiche la somme.

---

### 🧪 **Exercice 10 – Lire une chaîne et afficher sa longueur**

Demande à l’utilisateur de saisir une chaîne, puis affiche le nombre de caractères qu’elle contient.


---

# 📋 **Exercices – Menus interactifs en Java**

---

### 🧪 **Exercice 1 – Menu simple de salutation**

Affiche ce menu :

```
1. Dire bonjour  
2. Dire au revoir  
3. Quitter  
```

Lis le choix de l’utilisateur (entier).
Affiche :

* `"Bonjour !"` si choix = 1
* `"Au revoir !"` si choix = 2
* `"Fin du programme."` si choix = 3

---

### 🧪 **Exercice 2 – Menu calculatrice simple**

Affiche ce menu :

```
1. Addition  
2. Soustraction  
3. Multiplication  
4. Division  
5. Quitter  
```

Lis le choix, puis demande deux nombres (entiers).
Effectue l’opération choisie et affiche le résultat.
Si division par zéro, affiche un message d’erreur.

---

### 🧪 **Exercice 3 – Menu conversion de températures**

Affiche ce menu :

```
1. Celsius en Fahrenheit  
2. Fahrenheit en Celsius  
3. Quitter  
```

Lis le choix, puis demande la température (double).
Affiche la conversion correspondante.

Formules :

* C → F : `F = C * 9/5 + 32`
* F → C : `C = (F - 32) * 5/9`

---

### 🧪 **Exercice 4 – Menu gestion de tableau**

Déclare un tableau d’entiers vide de taille 5.
Propose ce menu en boucle jusqu’à ce que l’utilisateur choisisse de quitter :

```
1. Ajouter un nombre au tableau  
2. Afficher le tableau  
3. Quitter  
```

* Si 1 : demande un entier et ajoute-le dans la première case libre du tableau (si possible).
* Si 2 : affiche le contenu du tableau.
* Si 3 : termine le programme.

---

### 🧪 **Exercice 5 – Menu texte avec transformation**

Propose ce menu :

```
1. Saisir un texte  
2. Afficher le texte en majuscules  
3. Afficher le texte en minuscules  
4. Afficher la longueur du texte  
5. Quitter  
```

* L’utilisateur doit d’abord saisir un texte avec le choix 1.
* Les choix 2 à 4 affichent respectivement la version en majuscule, minuscule, ou la longueur.
* Si le texte n’est pas encore saisi, affiche un message d’erreur.

---

