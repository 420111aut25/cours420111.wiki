
---

# 🔄 Conversion implicite vs explicite en Java

La conversion permet de changer le type d’une donnée pour l’adapter à une autre variable ou expression.

---

## 1. Conversion implicite (promotion automatique)

* Java effectue **automatiquement** la conversion quand il n’y a **pas de risque de perte de données**.
* Se produit souvent quand on passe d’un type **plus petit** à un type **plus grand**.

### Exemples classiques :

| De     | Vers     | Exemple         |
| ------ | -------- | --------------- |
| `int`  | `double` | `double d = 5;` |
| `byte` | `int`    | `int x = 10;`   |

```java
int a = 10;
double b = a;  // Conversion implicite
```

---

## 2. Conversion explicite (casting)

* Nécessaire quand il y a un **risque de perte de données** ou **incompatibilité**.
* Le programmeur doit forcer la conversion avec un **cast** `(type)`.

### Exemples classiques :

| De       | Vers  | Exemple                  |
| -------- | ----- | ------------------------ |
| `double` | `int` | `int x = (int) 9.99;`    |
| `long`   | `int` | `int y = (int) 100000L;` |

```java
double x = 9.99;
int y = (int) x;  // Conversion explicite, décimale perdue
```

---

## 3. Différences clés

| Aspect                 | Conversion implicite        | Conversion explicite           |
| ---------------------- | --------------------------- | ------------------------------ |
| Nécessite une action ? | Non, automatique            | Oui, cast obligatoire `(type)` |
| Risque de perte        | Non                         | Oui                            |
| Sens                   | Du plus petit au plus grand | Du plus grand au plus petit    |
| Exemples               | `int` → `double`            | `double` → `int`               |

---

## 4. En résumé

* **Conversion implicite** = sûre, automatique, du type petit vers grand.
* **Conversion explicite** = risquée, forcée, du type grand vers petit.
* Utilise toujours le casting explicite pour éviter les erreurs de compilation.

---

## 🧠 À retenir

* Java convertit **tout seul** quand c’est sûr.
* Pour tout ce qui peut perdre des infos, il faut **caster** manuellement.
* Sois vigilant avec les conversions explicites, elles peuvent tronquer ou modifier la valeur.




# Conversion_des_types

Le terme le plus utilisé pour la technique de conversion est « Casting ».


#### Cas 1

##### Conversion 1 : String vers les numériques
<img src="annexe/img/rencontre4/1.png">

##### Conversion 2 : Les numériques vers une String en utilisant la méthode valueOf()
<img src="annexe/img/rencontre4/2.png">

##### Conversion 3 : Les numériques vers une String en utilisant la méthode toString()
<img src="annexe/img/rencontre4/3.png">

##### Conversion 4 : String vers les primitifs
<img src="annexe/img/rencontre4/4.png">

##### Conversion 5 : Primitifs vers String
<img src="annexe/img/rencontre4/5.png">

##### Conversion 6 : Les primitifs vers une String en utilisant la méthode valueOf()
<img src="annexe/img/rencontre4/6.png">





### Automatique vs manuelle

Conversion automatique : il s’agit d’une conversion d'un type plus petit en un type plus grand

byte -> short -> char -> int -> long -> float -> double

<img src="annexe/img/rencontre4/7.png">

#### Cas 2

Conversion manuelle : 

il s’agit de la conversion d'un type plus grand en un type de taille plus petite. Il suffit de rajouter le casting du type voulu à droite.

double -> float -> long -> int -> char -> short -> byte
double d = 2000.23;
float f = (float)d;
long l = (long) f;

Quand on diminue la taille il y a parfois une perte d'information comme si l'on passe de float à int:
```java
    float a = 4.53F;
    System.out.println((int) a);
        
    //4
```
### Pour résumer : 

- Dans le cas d’une conversion de petit vers grand ➔ on ne fait rien.
- Dans le cas d’une conversion d’un grand vers un petit ➔ il faut « Caster » la partie droite en type du petit.


---

### 🧪 **Exercice 1 : Fusion de types**

**Objectif :** Comprendre la promotion automatique des types.

🧾 **Consignes :**

* Crée une variable `byte` avec une valeur (ex. `byte b = 10;`)
* Crée une variable `int` et affecte-lui la valeur de `b` (sans cast)
* Affiche la valeur de l’int
* Explique dans un commentaire pourquoi ça fonctionne sans cast

🔧 Concepts : conversion **implicite** `byte → int`

---

### ✂️ **Exercice 2 : Tronquage d’un flottant**

**Objectif :** Observer la perte de données lors d’un cast.

🧾 **Consignes :**

* Déclare une variable `double` avec une valeur décimale (ex. `double d = 123.456;`)
* Caste-la en `int` et stocke le résultat dans une nouvelle variable
* Affiche les deux valeurs
* Constate la perte des décimales

🔧 Concepts : conversion **explicite** `double → int`

---

### 🔁 **Exercice 3 : Enchaînement de cast**

**Objectif :** Appliquer plusieurs conversions manuelles successives.

🧾 **Consignes :**

* Déclare une variable `double` avec une valeur (ex. `double x = 1000.99;`)
* Convertis-la en `float`, puis en `long`, puis en `int`
* Affiche chaque étape
* Observe l’évolution de la donnée à chaque cast

🔧 Concepts : conversion **explicite** en chaîne : `double → float → long → int`

---

