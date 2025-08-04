
### 8. **Échappement de caractères spéciaux** :
   - Comme pour les chaînes de caractères, certains caractères spéciaux peuvent être échappés dans un `char` en utilisant des séquences d'échappement.

   Exemple :
   ```java
   char retourChariot = '\n';  // Nouvelle ligne
   char tabulation = '\t';     // Tabulation
   char guillemet = '\'';      // Guillemets simples
   ```

   enums


# Math.random

## `Math.random()` en Java

La méthode `Math.random()` est une méthode statique dans la classe `Math` qui génère un nombre réel (type `double`) aléatoire compris entre `0.0` (inclus) et `1.0` (exclus). Elle ne prend aucun argument et retourne donc une valeur dans cet intervalle.

## Utilisation pour générer des nombres dans un intervalle spécifique

Pour générer un nombre aléatoire dans un intervalle donné, on peut adapter le résultat de `Math.random()` en multipliant et en ajoutant des valeurs.

## Exemple 1 : Générer un nombre aléatoire entre 0 et 100

Pour obtenir un nombre entier entre `0` et `100`, il faut multiplier la valeur générée par `Math.random()` par la taille de l'intervalle (ici 100), puis convertir le résultat en un entier.

### Code :
```java
public class RandomExample {
    public static void main(String[] args) {
        // Générer un nombre aléatoire entre 0 et 100
        int randomNumber = (int) (Math.random() * 101); // 101 pour inclure 100
        System.out.println("Nombre aléatoire entre 0 et 100 : " + randomNumber);
    }
}
```

### Explication :
- `Math.random()` génère une valeur entre 0.0 et 1.0.
- En multipliant cette valeur par 101 (car l'intervalle inclut 100), on obtient une valeur comprise entre 0 (inclus) et 101 (exclus).
- Ensuite, on convertit cette valeur en entier avec `(int)` pour supprimer la partie décimale, obtenant ainsi un nombre entier entre 0 et 100 inclus.

## Exemple 2 : Générer un nombre aléatoire entre 54 et 867

Pour générer un nombre entier dans un autre intervalle, comme entre `54` et `867`, la méthode est similaire, mais il faut ajuster les bornes.

### Code :
```java
public class RandomExample {
    public static void main(String[] args) {
        // Générer un nombre aléatoire entre 54 et 867
        int randomNumber = 54 + (int) (Math.random() * (867 - 54 + 1)); // 867 - 54 + 1 pour inclure 867
        System.out.println("Nombre aléatoire entre 54 et 867 : " + randomNumber);
    }
}
```

### Explication :
- On commence par déterminer la taille de l'intervalle, qui est `867 - 54 + 1 = 814`.
- `Math.random()` génère une valeur entre `0.0` et `1.0`. En multipliant cette valeur par 814, on obtient un nombre entre `0` et `814` (exclus).
- En ajoutant 54 à ce résultat, on déplace l'intervalle de sorte qu'il commence à 54, et le résultat final sera donc un nombre entier entre `54` et `867` inclus.

## Résumé :
- **`Math.random()`** génère un nombre aléatoire entre `0.0` et `1.0`.
- Pour obtenir un nombre aléatoire dans un intervalle, vous pouvez multiplier le résultat de `Math.random()` par la taille de l'intervalle et ajouter la borne inférieure.

Avec ces exemples, vous pouvez facilement générer des nombres aléatoires dans n'importe quel intervalle en ajustant les paramètres.


hmmmmmmmmmmmmmm



# Exo_13

Niveau : 6 ⭐

**Exercice** :  

- Supprimer les doublons du tableau suivant en supposant que vous ne savez pas d'avance les valeur dans le tableau: `[5,1,2,2,1,4,5,6,6,7,8]`.
  - Algorithme :
    - Pour chaque élément du tableau vérifier s'il est déjà présent dans les indices précédents
    - S'il n'est pas présent ajouter le dans un nouveau tableau sans doublon
- Affichez le nouveau tableau
**Exemple de sortie attendue** :
```
[5,1,2,4,6,7,8]
```

---



19 - 20 - 33 38