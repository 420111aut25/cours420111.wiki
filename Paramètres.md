
---

# 📦 Les **paramètres** & le passage **par valeur** / **par référence** en Java

Quand tu appelles une **méthode**, tu peux lui **transmettre des informations** : ce sont les **paramètres**.

Mais comment sont-ils transmis ? Est-ce que la méthode peut **modifier les variables d’origine** ? C’est là qu’interviennent les notions de **passage par valeur** et **passage par référence**.

---

## 🎁 Définir et utiliser des paramètres

Une méthode peut recevoir **un ou plusieurs paramètres** :

```java
public static void direBonjour(String nom) {
    System.out.println("Bonjour, " + nom + " !");
}
```

🧪 Utilisation :

```java
direBonjour("Alice"); // Bonjour, Alice !
```

---

## 🔁 Passage de paramètres : **par valeur**

En **Java**, les **paramètres sont toujours passés par valeur**.
Mais attention : cela ne signifie **pas toujours** la même chose selon le **type** de la donnée.

---

### 1. 📌 Types **primitifs** (int, double, boolean, etc.)

✅ Le **contenu** de la variable est copié.
⛔ La méthode ne peut **pas modifier la variable d’origine**.

```java
public static void doubler(int x) {
    x = x * 2;
}

int a = 5;
doubler(a);
System.out.println(a); // Affiche 5 (pas 10)
```

➡️ `x` est une **copie** de `a`. Modifier `x` **n’affecte pas** `a`.

---

### 2. 📦 Objets (tableaux, String\[], ArrayList, classes…)

✅ La **référence vers l’objet** est copiée.
⚠️ Donc la méthode peut **modifier le contenu de l’objet**, mais pas **changer l’objet lui-même**.

```java
public static void changerPremier(int[] t) {
    t[0] = 99;
}

int[] tableau = {1, 2, 3};
changerPremier(tableau);
System.out.println(tableau[0]); // Affiche 99
```

➡️ On a **modifié l’objet pointé**, mais pas remplacé `tableau`.

---

### ❌ Remplacer un objet (impossible)

```java
public static void remplacer(int[] t) {
    t = new int[]{9, 9, 9};
}

int[] monTab = {1, 2, 3};
remplacer(monTab);
System.out.println(monTab[0]); // Toujours 1
```

➡️ `t` reçoit une **nouvelle référence**, mais **monTab ne change pas**.

---

## 🧠 Résumé : valeur ou référence ?

| Type                         | Passage par…       | Peut modifier l’original ?         |
| ---------------------------- | ------------------ | ---------------------------------- |
| `int`, `double`…             | Valeur             | ❌ Non                              |
| `String[]`, `int[]`, `List`… | Référence (copiée) | ✅ Oui (contenu), ❌ Non (référence) |

---

## 💬 Astuce avec `String`

Même si `String` est un **objet**, il est **immuable (immutable)**.
Tu ne peux **pas le modifier**, seulement **le remplacer**.

```java
public static void modifier(String s) {
    s = s + " modifié";
}

String texte = "Bonjour";
modifier(texte);
System.out.println(texte); // Affiche "Bonjour"
```

➡️ `s` est une copie de la référence. Le contenu n’est **pas modifié** dans l’objet d’origine.

---

## 🔥 À retenir

* En Java, **tout est passé par valeur** (même les objets).
* Pour les types primitifs : **la valeur est copiée** → aucun effet sur l’original.
* Pour les objets : **la référence est copiée** → on peut modifier le **contenu**, mais pas la **référence**.

---
