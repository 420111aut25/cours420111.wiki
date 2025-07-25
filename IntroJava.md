JUSTE DES NOTES PAS FAITES ENCORE






\"


\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"









---

### 📌 Objectif général

Le programme affiche un **profil utilisateur formaté** en console, avec :

* le **nom complet**,
* l’**âge**,
* et la **ville**.

Le tout est affiché de façon alignée, avec une **mise en forme** propre grâce à `printf()`.

---

### 🧩 Fonctionnement de `printf()` dans ce code

```java
System.out.printf("""
    Nom complet  : %s    
    Âge          : %s    
    Ville        : %s    
    """,
    prenom.substring(0, 1).toUpperCase() + prenom.substring(1) + " " + nom.toUpperCase(),
    age,
    ville.substring(0, 1).toUpperCase() + ville.substring(1));
```

#### ✅ 1. **Usage de `printf` avec texte multilignes (`"""`)**

* On utilise une **chaîne de caractères multilignes** (texte entre `"""`) disponible depuis Java 15+ (`Text Blocks`).
* Cela rend le formatage **plus lisible**, surtout pour du texte structuré en colonnes.

#### ✅ 2. **Format `%s`**

* `%s` : **espace réservé** pour une **valeur de type String** (ou tout objet dont `toString()` est défini).
* Il est utilisé ici pour :

  * le nom complet (String),
  * l’âge (int, automatiquement converti en String),
  * la ville (String).

> ✏️ Même si `age` est un entier, `%s` fonctionne grâce à l’**autoboxing** de Java qui convertit les types primitifs en objets.

#### ✅ 3. **Mise en forme des données**

* `prenom.substring(0, 1).toUpperCase() + prenom.substring(1)`
  → met en **majuscule la première lettre** du prénom (`Julie`).

* `nom.toUpperCase()`
  → met le nom **entièrement en majuscules** (`MARTIN`).

* `ville.substring(0, 1).toUpperCase() + ville.substring(1)`
  → met en majuscule la **première lettre de la ville** (`Paris`).

---

### 📋 Résultat à l’écran

```
Nom complet  : Julie MARTIN    
Âge          : 28    
Ville        : Paris    
```

---

### ⚠️ Bonnes pratiques / remarques

* ✅ `printf()` permet d’**éviter les multiples `System.out.println()`** et de garder un affichage bien aligné.
* ⚠️ Si tu veux un **alignement rigoureux en console**, tu peux aussi utiliser les formats comme `%−15s`, `%5d`, etc. pour fixer la largeur.
* ❗ Le dernier espace dans chaque ligne (dans `"""`) peut entraîner un **décalage visuel** si ce n’est pas voulu.

---

Souhaites-tu une **version améliorée** avec `printf` plus précis (alignement fixe, largeur formatée) ?
