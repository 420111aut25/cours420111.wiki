
---

# 🔁 Les boucles `for` en Java

La **boucle `for`** est utilisée pour **répéter une série d’instructions** un certain nombre de fois. C’est un outil fondamental pour parcourir des suites de valeurs, des tableaux, ou exécuter du code un nombre précis de fois.

---

## 🧱 Structure d’une boucle `for`

```java
for (initialisation; condition; incrémentation) {
    // instructions à répéter
}
```

| Partie           | Rôle                                             |
| ---------------- | ------------------------------------------------ |
| `initialisation` | Déclare et initialise une variable de boucle     |
| `condition`      | Détermine si la boucle continue ou s’arrête      |
| `incrémentation` | Modifie la variable de boucle à chaque itération |

---

## 🔂 Exemple de base

```java
for (int i = 0; i < 5; i++) {
    System.out.println("i vaut : " + i);
}
```

🔎 Ce code va afficher :

```
i vaut : 0  
i vaut : 1  
i vaut : 2  
i vaut : 3  
i vaut : 4  
```

💡 Ici :

* `int i = 0;` → On commence à 0
* `i < 5;` → Tant que `i` est **strictement inférieur** à 5
* `i++` → On **incrémente** `i` de 1 à chaque tour

---

## 🎯 Quand utiliser une boucle `for` ?

Utilise `for` quand :

* Le **nombre d’itérations est connu à l’avance**
* Tu veux **parcourir** une suite de valeurs
* Tu veux **répéter une action** un nombre précis de fois

---

## 🔁 Boucles décroissantes

Tu peux faire une boucle **en sens inverse** :

```java
for (int i = 5; i > 0; i--) {
    System.out.println("Compte à rebours : " + i);
}
```

---

## 🔎 Exemples pratiques

### 🔢 Afficher les nombres de 1 à 10

```java
for (int i = 1; i <= 10; i++) {
    System.out.print(i + " ");
}
// Résultat : 1 2 3 4 5 6 7 8 9 10
```

### 🟰 Afficher uniquement les nombres pairs

```java
for (int i = 0; i <= 10; i += 2) {
    System.out.println(i);
}
```

---

## ⚠️ Attention aux pièges

* Si tu oublies de mettre à jour la variable de boucle (`i++`), tu risques une **boucle infinie**.
* La **condition** est évaluée à chaque tour. Dès qu’elle est fausse, la boucle s’arrête.

---

## 🧠 À retenir

* La boucle `for` est idéale pour les **répétitions contrôlées**.
* Elle comporte **3 parties** : initialisation, condition, incrémentation.
* Elle est souvent utilisée avec des **compteurs**, des **indices de tableaux**, ou pour **générer des suites**.

---
