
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









OLD NOTES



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

