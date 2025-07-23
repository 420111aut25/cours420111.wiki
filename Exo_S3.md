
## 🧠 Objectif :

Apprendre à manipuler les chaînes de caractères de façon précise avec des **méthodes standard de `String`**.

---

## 💻 Exercices Java

---

### 🧪 **Exercice 1 `**

Déclare une chaîne de caractères :

```java
String phrase = "Programmation Java";
```

1. Affiche le nombre de caractères dans la chaîne.
2. Affiche :

   ```text
   "La phrase contient 19 caractères"
   ```

   *(sans compter manuellement !)*

---

### 🧪 **Exercice 2 

À partir de :

```java
String mot = "ordinateur";
```

1. Affiche le premier caractère
2. Affiche le dernier caractère 
3. Affiche le caractère à la position 3

---

### 🧪 **Exercice 3

Déclare :

```java
String phrase = "Bienvenue dans le monde Java";
```

1. Extrais et affiche "Bienvenue"
2. Extrais et affiche "monde Java"
3. Extrais les 5 premiers caractères de la phrase et affiche-les

---

### 🧪 **Exercice 4 – `toLowerCase()` et `toUpperCase()`**

Déclare :

```java
String texte = "Bonjour Le Monde";
```

1. Affiche le texte entièrement en majuscules
2. Affiche le texte entièrement en minuscules
3. Transforme et affiche uniquement la première lettre du mot `"Bonjour"` en minuscule (résultat attendu : `"bonjour"`)

---

### 🧪 **Exercice 5 – Utilisation de `String.format()`**

Crée les variables suivantes :

```java
String nom = "Léa";
int age = 23;
```

Utilise `String.format()` pour générer cette phrase (sans utiliser `+`) :

```text
"Léa a 23 ans."
```

Puis affiche-la.

---

### 🧪 **Exercice 6 – Bonus : Formatage avec décimales**

Déclare :

```java
String produit = "Disque dur";
double prix = 129.995678;
```

Utilise `String.format()` pour afficher :

```text
"Le produit Disque dur coûte 130.00€"
```

> ⚠️ Arrondir à **2 chiffres après la virgule**.

Très bien ! Voici **5 exercices plus complexes** autour des chaînes de caractères en Java, qui :

* combinent plusieurs méthodes : `String.format()`, `length()`, `charAt()`, `substring()`, `toUpperCase()`, `toLowerCase()`
* exigent réflexion et manipulation
* sont adaptés pour un niveau **intermédiaire à avancé**
* mettent **l’accent sur `String.format()`** comme demandé

---

## 💻 **Exercices complexes sur les Strings en Java**

---

### 🧪 **Exercice 7 – Formatage d’un résumé utilisateur**

Crée un programme qui demande les informations suivantes à l’utilisateur (ou simule-les par des variables) :

```java
String prenom = "julie";
String nom = "martin";
int age = 28;
String ville = "paris";
```

Affiche le message suivant, avec formatage correct :

```text
Nom complet : Julie MARTIN
Âge         : 28 ans
Ville       : Paris
```

> Contraintes :

* Première lettre du prénom en majuscule, le reste en minuscule
* Nom en majuscules
* Ville avec première lettre en majuscule
* Utilise **`String.format()`** pour aligner le tout

---

### 🧪 **Exercice 8 – Masquer une adresse email**

À partir de l’adresse suivante :

```java
String email = "alexandre.durand@example.com";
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

---

### 🧪 **Exercice 9 – Génération d’un identifiant normalisé**

À partir des données suivantes :

```java
String prenom = "Harry";
String nom = "Moreau";
int anneeNaissance = 1995;
```

Génère un identifiant unique sous cette forme :

```text
Identifiant généré : MOREAU_harry95
```

> Contraintes :

* Nom en majuscules
* Prénom en minuscules
* Les **deux derniers chiffres** de l’année de naissance
* Utilise **`String.format()`**, `substring()`, `toUpperCase()` et `toLowerCase()`

---

### 🧪 **Exercice 10 – Formater une facture**

Déclare les variables suivantes :

```java
String client = "Nora";
String produit = "Casque audio";
int quantite = 2;
double prixUnitaire = 59.99;
```

Affiche une facture formatée :

```
Facture
Client   : Nora
Produit  : Casque audio
Quantité : 2
Prix unitaire : 59.99 €
Total HT     : 119.98 €
```

> Contraintes :

* Utilise **`String.format()`** pour aligner proprement les colonnes
* Calcule le total avec `quantite * prixUnitaire`
* Affiche le total avec **2 décimales seulement**

