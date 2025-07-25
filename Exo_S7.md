
---

# 🔀 **Exercices – Structures de contrôle conditionnelles (if/else) en Java**

---

### 🧪 **Exercice 1 – Nombre positif ou négatif**

Déclare un entier `int x = -3;`
Affiche s’il est positif ou négatif.

### Sortie attendue

```
Le nombre est négatif.
```

---

### 🧪 **Exercice 2 – Nombre pair ou impair**

Déclare `int n = 7;`
Affiche si le nombre est pair ou impair.

### Sortie attendue

```
Le nombre 7 est impair.
```

---

### 🧪 **Exercice 3 – Comparaison de deux entiers**

Déclare :

```java
int a = 12;
int b = 20;
```

Affiche lequel est le plus grand.

### Sortie attendue

```
b est plus grand que a.
```

---

### 🧪 **Exercice 4 – Vérification d’un âge**

Déclare : `int age = 18;`
Affiche :

* "Majeur" si `age >= 18`
* "Mineur" sinon

### Sortie attendue

```
Majeur
```

---

### 🧪 **Exercice 5 – Mot de passe correct**

Déclare une variable `String mdp = "java123";`
Si le mot de passe est `"java123"`, affiche "Accès autorisé", sinon "Accès refusé".

> 🧩 Utilise `.equals(...)`

### Sortie attendue

```
Accès autorisé
```

---

### 🧪 **Exercice 6 – Test d’une note**

Déclare `int note = 16;`
Affiche :

* "Excellent" si `note >= 16`
* "Bien" si `note >= 12`
* "Passable" si `note >= 10`
* "Échec" sinon

### Sortie attendue

```
Excellent
```

---

### 🧪 **Exercice 7 – Connexion d’un utilisateur**

Déclare :

```java
String user = "admin";
String pass = "1234";
```

Si le nom est `"admin"` et le mot de passe est `"1234"`, affiche "Bienvenue admin", sinon "Identifiants incorrects".

### Sortie attendue

```
Bienvenue admin
```

---

### 🧪 **Exercice 8 – Vérification d’une année bissextile (simplifiée)**

Déclare :

```java
int annee = 2024;
```

Affiche si l’année est divisible par 4 :
"Bissextile" ou "Non bissextile"

> (Pas besoin de tester 100/400 ici)

### Sortie attendue

```
L'année est bissextile.
```

---

### 🧪 **Exercice 9 – Catégorie selon l’âge**

Déclare `int age = 9;`
Affiche :

* "Enfant" si `< 12`
* "Adolescent" si `< 18`
* "Adulte" sinon

### Sortie attendue

```
Enfant
```

---

### 🧪 **Exercice 10 – Vérifier 2 notes et valider**

Déclare :

```java
int note1 = 12;
int note2 = 15;
```

Si les deux notes sont supérieures ou égales à 10, affiche "Validé", sinon "Non validé".

### Sortie attendue

```
Validé
```

---


# 🔀 **Exercices – Conditions avec arguments et tableaux (sans boucle)**

---

### 🧪 **Exercice 1 – Vérifier un argument entier (majeur ou non)**

Le programme reçoit un argument : l'âge d'une personne.
Exemple d’exécution :

```bash
java Main 17
```

### Objectif :

Afficher "Majeur" si l’âge est ≥ 18, sinon "Mineur".

### Sortie attendue (pour `17`)

```
Âge reçu : 17
Mineur
```

---

### 🧪 **Exercice 2 – Mot de passe en argument**

Exécution :

```bash
java Main java123
```

Si le mot de passe reçu (`args[0]`) est `"java123"`, affiche "Accès autorisé", sinon "Refusé".

### Sortie attendue

```
Mot de passe reçu : java123
Accès autorisé
```

---

### 🧪 **Exercice 3 – Vérifier si 2 arguments sont égaux**

Exécution :

```bash
java Main bonjour bonjour
```

Compare les deux arguments (`args[0]` et `args[1]`) et affiche s’ils sont identiques.

### Sortie attendue

```
bonjour et bonjour sont identiques : true
```

---

### 🧪 **Exercice 4 – Tableau de températures**

```java
int[] temperatures = {21, 17, 30};
```

Affiche :

* Si la température 0 est supérieure à 20
* Si la température 1 est inférieure ou égale à 17
* Si la température 2 est ≥ 30

### Sortie attendue

```
Température 0 supérieure à 20 : true
Température 1 ≤ 17 : true
Température 2 est élevée (≥ 30) : true
```

---

### 🧪 **Exercice 5 – Vérifier si un tableau contient un "mot interdit"**

```java
String[] mots = {"bonjour", "test", "interdit"};
```

Si un des éléments du tableau est `"interdit"`, affiche "Attention : mot interdit détecté."

> (Utilise `if (mots[0].equals(...) || ...)`)

### Sortie attendue

```
Attention : mot interdit détecté.
```

---

### 🧪 **Exercice 6 – `args[]` pour valider une connexion**

Exécution :

```bash
java Main admin secret
```

Compare `args[0]` à `"admin"` et `args[1]` à `"secret"`.
Si les deux sont bons, affiche "Connexion réussie", sinon "Erreur d'identifiants".

### Sortie attendue

```
Connexion réussie
```

---

### 🧪 **Exercice 7 – Comparer deux lignes d’un tableau 2D**

```java
String[][] noms = {
  {"Alice", "Durand"},
  {"Alice", "Martin"}
};
```

Compare si les prénoms (`noms[0][0]` et `noms[1][0]`) sont égaux.
Affiche : "Même prénom" ou "Prénoms différents"

### Sortie attendue

```
Même prénom
```

---

### 🧪 **Exercice 8 – Note reçue dans `args[]` et validation**

Exécution :

```bash
java Main 13
```

Convertis l’argument en `int`.
Affiche "Réussi" si la note ≥ 10, sinon "Échec".

### Sortie attendue

```
Note reçue : 13
Résultat : Réussi
```

---

### 🧪 **Exercice 9 – Tableau de 2 notes et validation double**

```java
int[] notes = {11, 9};
```

Si les deux sont ≥ 10 : "Validé"
Sinon : "Non validé"

### Sortie attendue

```
Notes : 11 et 9
Validé : false
```

---

### 🧪 **Exercice 10 – Condition complexe sur un tableau 2D**

```java
int[][] scores = {
  {14, 12},
  {9, 8}
};
```

Si la moyenne des 2 premières valeurs (ligne 0) est ≥ 13 :
"Bon niveau", sinon "À améliorer"

### Sortie attendue

```
Moyenne de la ligne 0 : 13.0
Bon niveau
```

---

# 🧠 **Exercices Java – `if`, `else if`, `else` obligatoires**

---

### 🧪 **Exercice 1 – Classification d’âge**

Reçois un âge dans `args[0]` (converti en `int`)
Affiche :

* "Enfant" si < 12
* "Adolescent" si < 18
* "Adulte" sinon

### Sortie attendue (`args[0] = 15`)

```
Âge reçu : 15
Catégorie : Adolescent
```

---

### 🧪 **Exercice 2 – Évaluation d’une note**

```java
int note = 16;
```

Affiche :

* "Excellent" si ≥ 16
* "Bien" si ≥ 12
* "Passable" si ≥ 10
* "Échec" sinon

> ✅ Oblige au moins 3 `else if`

### Sortie attendue

```
Note : 16
Appréciation : Excellent
```

---

### 🧪 **Exercice 3 – Analyse d’un mot**

```java
String mot = "Bonjour";
```

Utilise `mot.length()` et affiche :

* "Mot court" si < 5
* "Mot moyen" si ≤ 7
* "Mot long" sinon

### Sortie attendue

```
Mot : Bonjour
Longueur : 7
Mot moyen
```

---

### 🧪 **Exercice 4 – Connexion par arguments**

Exécution :

```bash
java Main alice secret
```

Si :

* utilisateur = `"alice"` ET mot de passe = `"secret"` → "Connexion réussie"
* utilisateur correct mais mot de passe faux → "Mot de passe incorrect"
* utilisateur faux → "Utilisateur inconnu"

> ✅ Forcer au moins 2 `else if`

### Sortie attendue

```
Connexion réussie
```

---

### 🧪 **Exercice 5 – Type de triangle (simplifié)**

```java
int a = 5;
int b = 5;
int c = 5;
```

Affiche :

* "Équilatéral" si les 3 côtés sont égaux
* "Isocèle" si 2 côtés sont égaux
* "Scalène" sinon

> ✅ Forcer des `if`, `else if`, `else`

### Sortie attendue

```
Triangle équilatéral
```

---

### 🧪 **Exercice 6 – Température d’un jour (tableau)**

```java
int[] t = {32};
```

Avec `t[0]` :

* "Canicule" si ≥ 35
* "Chaud" si ≥ 25
* "Douce" si ≥ 15
* "Froid" sinon

### Sortie attendue

```
Température : 32°C
Sensation : Chaud
```

---

### 🧪 **Exercice 7 – Note via `args[]`**

Exécution :

```bash
java Main 9
```

Convertis l’argument en `int`.
Affiche :

* "Mention TB" ≥ 16
* "Mention B" ≥ 14
* "Mention AB" ≥ 12
* "Passable" ≥ 10
* "Ajourné" sinon

### Sortie attendue

```
Note reçue : 9
Résultat : Ajourné
```

---

### 🧪 **Exercice 8 – Nom de ville (tableau 2D)**

```java
String[][] villes = {
  {"Paris", "Toulouse"},
  {"Lyon", "Nice"}
};
```

Si la ville en \[1]\[1] est :

* `"Nice"` → "Sud"
* `"Paris"` → "Nord"
* Sinon → "Centre"

### Sortie attendue

```
Ville sélectionnée : Nice
Région estimée : Sud
```

---

### 🧪 **Exercice 9 – Couleur selon code**

```java
String code = "G";
```

Utilise `if-else if` pour :

* `"R"` → Rouge
* `"G"` → Vert
* `"B"` → Bleu
* Autre → Inconnu

> 🧩 `.equals(...)` obligatoire

### Sortie attendue

```
Code : G
Couleur : Vert
```

---

### 🧪 **Exercice 10 – Qualité selon deux scores**

```java
int score1 = 14;
int score2 = 18;
```

Affiche :

* "Très bon" si les deux ≥ 15
* "Correct" si un seul ≥ 15
* "Insuffisant" sinon

### Sortie attendue

```
Scores : 14 et 18
Évaluation : Correct
```


---

# 🎯 **Exercices – `if` ternaire (`?:`) en Java**

---

### 🧪 **Exercice 1 – Pair ou impair (ternaire)**

```java
int n = 7;
String resultat = (n % 2 == 0) ? "pair" : "impair";
```

### Sortie attendue

```
Le nombre 7 est impair
```

---

### 🧪 **Exercice 2 – Majeur ou mineur (ternaire)**

```java
int age = 17;
String statut = (age >= 18) ? "Majeur" : "Mineur";
```

### Sortie attendue

```
Mineur
```

---

### 🧪 **Exercice 3 – Mot long ou court (ternaire + .length())**

```java
String mot = "Bonjour";
String type = (mot.length() >= 6) ? "long" : "court";
```

### Sortie attendue

```
Le mot "Bonjour" est long
```

---

### 🧪 **Exercice 4 – Résultat d’un test (note)**

```java
int note = 10;
String verdict = (note >= 10) ? "Réussi" : "Échec";
```

### Sortie attendue

```
Résultat : Réussi
```

---

### 🧪 **Exercice 5 – Présence d’un argument**

```java
String utilisateur = (args.length > 0) ? args[0] : "Invité";
```

### Sortie attendue (si aucun argument passé)

```
Bienvenue Invité
```

---

# 🧠 **Exercices – `switch` en Java**

---

### 🧪 **Exercice 1 – Jour de la semaine**

```java
int jour = 3;
```

Utilise `switch` pour afficher :

* 1 → Lundi
* 2 → Mardi
* 3 → Mercredi
* Sinon → Inconnu

### Sortie attendue

```
Mercredi
```

---

### 🧪 **Exercice 2 – Menu utilisateur**

```java
String choix = "B";
```

Affiche selon :

* "A" → Accueil
* "B" → Profil
* "C" → Déconnexion
* Sinon → Option inconnue

### Sortie attendue

```
Profil
```

---

### 🧪 **Exercice 3 – Conversion de mois en texte**

```java
int mois = 12;
```

Affiche :

* 12 → Décembre
* 1 → Janvier
* 2 → Février
* Sinon → Mois inconnu

### Sortie attendue

```
Décembre
```

---

### 🧪 **Exercice 4 – Lettre d’évaluation**

```java
char note = 'B';
```

Affiche :

* 'A' → Excellent
* 'B' → Bien
* 'C' → Passable
* Sinon → Invalide

### Sortie attendue

```
Bien
```

---

### 🧪 **Exercice 5 – Commande depuis les arguments**

Exécution :

```bash
java Main start
```

```java
String commande = args[0];
```
 
Utilise `switch` pour :

* "start" → Lancement du programme
* "stop" → Arrêt demandé
* "reset" → Réinitialisation
* Sinon → Commande inconnue

### Sortie attendue

```
Lancement du programme
```

---
=