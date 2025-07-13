
---

# 🧭 Ordre de priorité des opérations en Java

En Java, comme en mathématiques, certaines opérations sont effectuées **avant d’autres**. C’est ce qu’on appelle la **priorité des opérateurs**.

---

## 🪜 Diagramme de priorité (du plus fort au plus faible)


```text
╔════════════════════════════════════╗
║ ()                                 ║ ➤ Parenthèses : forcent la priorité
╠════════════════════════════════════╣
║ ++  --  !  +  -                    ║ ➤ Incrément, décrément, NON logique, plus/moins 
╠════════════════════════════════════╣
║ *   /   %                          ║ ➤ Multiplication, division, modulo
╠════════════════════════════════════╣
║ +   -                              ║ ➤ Addition, soustraction
╠════════════════════════════════════╣
║ <   <=  >   >=                     ║ ➤ Comparaisons
╠════════════════════════════════════╣
║ ==  !=                             ║ ➤ Égalité / inégalité
╠════════════════════════════════════╣
║ &&                                 ║ ➤ ET logique (et court-circuité)
╠════════════════════════════════════╣
║ \|\|                               ║ ➤ OU logique (et court-circuité)
╠════════════════════════════════════╣
║ =  +=  -=  *=  /=  %=              ║ ➤ Affectations simples et composées
╚════════════════════════════════════╝
```

---

## 🎓 Exemple d’analyse : sans parenthèses

```java
boolean resultat = 4 + 2 * 3 > 10 || !false;
```

🔍 Étapes d’évaluation :

1. `2 * 3` → `6`
2. `4 + 6` → `10`
3. `10 > 10` → `false`
4. `!false` → `true`
5. `false || true` → `true`

✅ Résultat final : `true`

---

## 🧪 À retenir

* Java suit **un ordre strict de priorité**, mais **ne lit pas toujours de gauche à droite**.
* Les opérateurs comme `*`, `/`, `%` sont **évalués avant** les `+` et `-`.
* Les opérateurs logiques `&&` et `\|\|` viennent **après** les comparateurs (`<`, `>`, `==`, etc.).
* L’opérateur `!` (NON logique) a **une priorité très élevée**, il est évalué rapidement.
* Les **affectations** (`=`, `+=`, etc.) sont **toujours faites en dernier**.

---

## 🧩 Exemple 1 : Opérations arithmétiques + comparaisons + logique

```java
boolean res1 = 10 + 2 * 5 < 30 && (4 + 3 * 2 == 10 || false);
```

### ✳️ Étapes d’évaluation :

1. **Multiplications** :
   `2 * 5` → `10`
   `3 * 2` → `6`

2. **Additions** :
   `10 + 10` → `20`
   `4 + 6` → `10`

3. **Comparaisons** :
   `20 < 30` → `true`
   `10 == 10` → `true`

4. **OU logique** :
   `true || false` → `true`

5. **ET logique** :
   `true && true` → `true`

✅ Résultat final :

```java
res1 = true;
```

---

## 🧠 Exemple 2 : Avec modulos, NON logique, ET / OU

```java
boolean res2 = !(15 % 4 == 3) || (8 / 2 + 1 > 4 && true);
```

### ✳️ Étapes d’évaluation :

1. **Modulo** :
   `15 % 4` → `3`

2. **Comparaison** :
   `3 == 3` → `true`

3. **NON logique** :
   `!(true)` → `false`

4. **Division & addition** :
   `8 / 2` → `4`
   `4 + 1` → `5`

5. **Comparaison** :
   `5 > 4` → `true`

6. **ET logique** :
   `true && true` → `true`

7. **OU logique** :
   `false || true` → `true`

✅ Résultat final :

```java
res2 = true;
```

---

## 💡 Astuce

Même si Java respecte cet ordre, écrire avec **des parenthèses explicites** améliore grandement la **lisibilité** et **réduit les erreurs** :

```java
boolean res2 = (!(15 % 4 == 3)) || ((8 / 2 + 1 > 4) && true);
```
