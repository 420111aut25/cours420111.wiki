
---

# ❓ L’opérateur ternaire en Java

L’opérateur **ternaire** est une **forme abrégée du `if...else`**, qui permet d’**écrire des conditions simples en une seule ligne**.

Il est souvent utilisé pour **rendre le code plus concis**, surtout lorsqu’on veut **affecter une valeur selon une condition**.

---

## 🧰 Syntaxe de base

```java
(condition) ? valeurSiVrai : valeurSiFaux;
```

C’est comme dire :
**"Si la condition est vraie, retourne ceci ; sinon, retourne cela."**

---

## 📦 Exemple simple

```java
int âge = 20;
String statut = (âge >= 18) ? "Majeur" : "Mineur";

System.out.println(statut);  // Affiche : Majeur
```

✳️ C’est équivalent à :

```java
String statut;
if (âge >= 18) {
    statut = "Majeur";
} else {
    statut = "Mineur";
}
```

---

## ⚙️ Utilisation typique

L’opérateur ternaire est **très utilisé pour affecter une valeur** selon une condition :

```java
double note = 85;
String résultat = (note >= 60) ? "Réussi" : "Échoué";
```

On peut aussi l’utiliser directement dans un `System.out.println()` :

```java
System.out.println((note >= 90) ? "Excellent" : "À améliorer");
```

---

## 🛑 À éviter pour les cas complexes

Même si l'opérateur ternaire est pratique, il **devient illisible si la condition ou les valeurs sont longues** :

```java
// Trop compliqué !
String grade = (score >= 90) ? "A" : (score >= 75) ? "B" : "C";
// 🤯 Difficile à lire et à maintenir
```

➡️ Dans ces cas-là, préfère une structure `if...else` classique.

---

## 🔥 À retenir

* L’opérateur ternaire est une **forme courte de `if...else`**.
* Il s’écrit : `(condition) ? valeurSiVrai : valeurSiFaux;`
* Très utile pour **initialiser une variable** selon une condition.
* À **éviter** si la logique devient trop complexe ou trop imbriquée.
* Rends le code **plus compact**, mais pas toujours plus clair.

---

