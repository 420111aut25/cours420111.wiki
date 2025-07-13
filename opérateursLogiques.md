
---

# ⚙️ Les opérateurs logiques en Java

Les **opérateurs logiques** permettent de **combiner des conditions**. Ils sont essentiels pour construire des expressions **complexes** dans les structures comme `if`, `while`, etc.

Ils s’appliquent **sur des booléens** (`true` ou `false`) et **renvoient eux-mêmes un booléen**.

---

## 🧪 Les 3 opérateurs logiques principaux

| Opérateur | Nom         | Fonction principale                                      | Exemple        | Résultat                                     |        |   |         |        |
| --------- | ----------- | -------------------------------------------------------- | -------------- | -------------------------------------------- | ------ | - | ------- | ------ |
| `&&`      | ET logique  | Vrai **seulement si les deux conditions sont vraies**    | `true && true` | `true`                                       |        |   |         |        |
| `\|\|` | OU logique     | Vrai **si au moins une condition est vraie** | `true \|\| false` | `true` |
| `!`    | NON logique | **Inverse** la valeur (vrai devient faux, et vice-versa) | `!true`        | `false`                                      |        |   |         |        |

---

### 🧠 Tableau de vérité

#### 1. `&&` (ET logique)

| A     | B     | A && B |
| ----- | ----- | ------ |
| true  | true  | true   |
| true  | false | false  |
| false | true  | false  |
| false | false | false  |

#### 2. `||` (OU logique)

| A     | B     | A \|\| B |
| ----- | ----- | -------- |
| true  | true  | true     |
| true  | false | true     |
| false | true  | true     |
| false | false | false    |

#### 3. `!` (NON logique)

| A     | !A    |
| ----- | ----- |
| true  | false |
| false | true  |

---

## 💬 Exemples simples

```java
int age = 20;
boolean citoyen = true;

// Vrai seulement si les deux conditions sont vraies
if (age >= 18 && citoyen) {
    System.out.println("Tu peux voter !");
}
```

```java
boolean pluie = true;
boolean parapluie = false;

if (pluie && !parapluie) {
    System.out.println("Tu vas être mouillé !");
}
```

---

## ⚠️ Attention à la priorité des opérateurs

| Priorité (ordre d’évaluation) | Opérateur |
| ----------------------------- | --------- |
| Haute                         | `!`       |
| Moyenne                       | `&&`      |
| Basse                         | `\|\|`    |

Tu peux utiliser des **parenthèses** pour forcer l’ordre :

```java
if ((age > 18 || citoyen) && !malade) {
    // ...
}
```

---

## 📦 Utilisation typique : combiner plusieurs conditions

Exemple :

```java
int note = 85;

if (note >= 60 && note <= 100) {
    System.out.println("Réussi !");
}
```

---

## 🔍 Résumé visuel

| Symbole | Nom | Utilité principale                        |    |                                     |
| ------- | --- | ----------------------------------------- | -- | ----------------------------------- |
| `&&`    | ET  | Toutes les conditions doivent être vraies |    |                                     |
| `\|\|`  | OU | Une seule condition doit être vraie |
| `!`     | NON | Inverse une condition                     |    |                                     |

---

## 🎯 Astuce logique

Tu peux **combiner plusieurs opérateurs** :

```java
if ((age >= 18 && citoyen) || estMajeurEmancipe) {
    System.out.println("Tu es légalement un adulte.");
}
```

---

## 🧪 Mini quiz (mental)

```java
boolean a = true;
boolean b = false;

System.out.println(a && b);   // ?
System.out.println(a || b);   // ?
System.out.println(!a);       // ?
```

<details>
<summary>Réponses</summary>

```
false
true
false
```

</details>

---
