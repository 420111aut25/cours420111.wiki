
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

# Exo_71

Niveau : 4 ⭐

Créer un menu pour gérer un reçu avec des options pour ajouter ou retirer des items.

**Exercice** :
- Créez un tableau de `String` pour les noms des plats : `["Crevette", "Salade", "Frite", "Hamburger", "Gâteau"]`.
- Créez un tableau de `float` pour les prix des plats correspondants : `[8.99, 5.60, 6.40, 10.99, 7.99]`.
- Implémentez un menu interactif avec les options suivantes :
  1. Ajouter un item.
  2. Retirer un item.
  3. Afficher le reçu (afficher les plats ajoutés et le total).
  4. Terminer la transaction (Afficher le reçu, écrire un message d'adieu et arrête le programme).
- À chaque ajout d'item, le prix du plat sera ajouté au total de la facture.
- À chaque retrait d'item, le prix du plat sera soustrait du total de la facture.

**Exemple de sortie attendue** :

```
Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 0.00$

Entrez votre choix : 1
Choisissez un item à ajouter :
1. Crevette           8.99$
2. Salade             5.60$
3. Frite              6.40$
4. Hamburger         10.99$
5. Gâteau             7.99$


Entrez le numéro de l'item : 1
Plat ajouté : Crevette
Total de la facture actuelle : 8.99$

Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 8.99$

Entrez votre choix : 3
Reçu :

Crevette              8.99$
---------------------------
Total                 8.99$


Menu :
1. Ajouter un item
2. Retirer un item
3. Afficher le reçu
4. Terminer la transaction
Total de la facture actuelle : 8.99$

Entrez votre choix : 4

Crevette              8.99$
---------------------------
Total                 8.99$

Merci pour votre visite!

```

---


### Exo_55

Niveau : 3 ⭐

**Exercice** :

Vérification de l'année bissextile : Écrivez un programme qui demande à
l'utilisateur de saisir une année, puis affiche "Année bissextile" si l'année est
divisible par 4 et non divisible par 100, ou si elle est divisible par 400. Sinon,
affiche "Année non bissextile".

```
Entrez une année : 2025
Année non bissextile
```





hmmmmmmmmmmmmmm



# Exo_13

Niveau : 6 ⭐

**Exercice** :  

- Supprimer les doublons du tableau suivant en supposant que vous ne savez pas d'avance les valeur dans le tableau: `[5,1,2,2,1,4,5,6,6,7,8]`.
  - Algorithme :
    - Pour chaque élément du tableau vérifier s'il est déjà présent dans les indices précédents
    - S'il n'est pas présent ajouter le dans un nouveau tableau sans doublon
- Affichez le nouveau tableau
**Exemple de sortie attendue** :
```
[5,1,2,4,6,7,8]
```

---



19 - 20 - 33 38