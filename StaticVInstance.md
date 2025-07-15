
---

# ⚖️ Méthodes `static` vs non-`static` en Java

En Java, il existe **deux types de méthodes** :

* Les méthodes **`static`** (dites **de classe**)
* Les méthodes **non-`static`** (dites **d’instance**)

Comprendre la différence est **essentiel** pour bien structurer tes programmes orientés objet.

---

## 🧱 Méthode `static` (de classe)

Une méthode `static` **appartient à la classe elle-même**, pas à un objet.

### ✅ Tu peux l’appeler **sans créer d’objet**.

```java
public class Maths {
    public static int doubleValeur(int x) {
        return x * 2;
    }
}

// Utilisation :
int resultat = Maths.doubleValeur(4); // Pas besoin de créer un objet
```

---

## 🧱 Méthode non-`static` (d’instance)

Une méthode non-`static` **appartient à un objet**.
Tu dois **d’abord créer une instance (objet)** pour l’utiliser.

```java
public class Personne {
    String nom;

    public void direBonjour() {
        System.out.println("Bonjour, je m'appelle " + nom);
    }
}

// Utilisation :
Personne p = new Personne();
p.nom = "Alice";
p.direBonjour(); // Nécessite un objet
```

---

## 🧠 Résumé des différences

| Caractéristique      | `static`                         | non-`static` (instance)       |
| -------------------- | -------------------------------- | ----------------------------- |
| Appartient à         | La **classe**                    | Une **instance** (objet)      |
| Nécessite un objet ? | ❌ Non                            | ✅ Oui                         |
| Accès à `this`       | ❌ Impossible                     | ✅ Oui                         |
| Accès aux attributs  | Seulement les **`static`**       | Tous les attributs de l’objet |
| Utilisation typique  | Méthodes utilitaires, constantes | Comportement lié à un objet   |

---

## 🎯 Quand utiliser `static` ?

Utilise `static` quand :

✅ La méthode **ne dépend d’aucun état d’objet**
✅ Elle **ne modifie pas d’attribut d’instance**
✅ Tu veux une méthode **globale** ou **utilitaire**

Exemples : `Math.sqrt()`, `Integer.parseInt()`

---

## ⚠️ Attention : les limites des méthodes `static`

* Une méthode `static` **ne peut pas utiliser `this`**
* Elle **ne peut pas accéder directement aux variables d’instance**
* Elle est souvent **moins flexible** dans un contexte orienté objet

---

## 🧪 Exemple comparatif

```java
public class Compteur {
    int valeur = 0;

    public void incrementer() {      // non-static
        valeur++;
    }

    public static void afficherInfo() {  // static
        System.out.println("Ceci est une classe compteur.");
    }
}
```

```java
Compteur.afficherInfo();     // OK : méthode de classe
Compteur c = new Compteur();
c.incrementer();             // OK : méthode d'instance
```

---

## 💡 Bonnes pratiques

✅ Utilise `static` pour :

* Méthodes **outils** ou **générales**
* Accès rapide sans instanciation

✅ Utilise **non-static** pour :

* Méthodes qui **dépendent de l’état** d’un objet
* Respecter la **logique objet**

---

## 🧠 À retenir

* `static` = méthode **de classe**, appelable **sans objet**
* non-`static` = méthode **d’instance**, liée à **un objet**
* Choisis selon le **besoin d’accès aux attributs d’instance**

---

