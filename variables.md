***
* 📚 [Variable](#Variable)

* 📚 [Les_types_primitifs](#Les_types_primitifs)
*** 

# Variable

Une variable, c'est un contenant. Elle sert à contenir du contenu. Chaque variable possède un type, un nom et une valeur, toujours écris dans cet ordre `type nom = valeur`.

Ex:

```java
int var1 = 42;
```

La partie à gauche de l'égalité s'appelle la **déclaration** de la variable alors que la partie de droite s'appelle l'instanciation. 

L'affichage d'une variable se fait comme si la donnée était entrée normalement:

```java
int var1 = 42;
System.out.println(var1);
```
Résultat:
```
42
```

La déclaration d'une variable peut être faites sans l'instanciation immédiate :

```java
int var1;

var1 = 3;

System.out.println(var1);
```
Résultat:
```
42
```
Par contre,faites attention, si vous essayer d'utiliser une variable déclaré, mais non instancié, vous aurez une erreur:

```java
int var1;

System.out.println(var1);
```

Résultat:
```
error: variable a might not have been initialized
        System.out.println(a);
                           ^
1 error
error: compilation failed
```
![alt text](annexe/img/variables/dimType.png)

# Les_types_primitifs 

Les types sont généralement divisé en 2 catégories, les types primitifs et les autres. 


## La liste des types primitifs 

<img src="annexe/img/variables/listeDesTypes.png">


Les types primitifs de Java se répartissent en quatre grandes catégories selon la nature des
informations qu’ils permettent de représenter :


1. **Nombres entiers** :

   * `byte`, `short`, `int`, `long`

2. **Nombres à virgule flottante** :

   * `float`, `double`

3. **Caractères** :

   * `char` (représente un caractère Unicode sur 16 bits)

4. **Booléens** :

   * `boolean` (valeurs `true` ou `false`)




### Les_types_entiers
---

Ils servent à représenter des nombres entiers.

## Cas d’un nombre positif
Voici quelques exemples de codages de nombres positifs. À gauche, le nombre en décimale ; au centre, le codage binaire correspondant ; à droite, le même codage exprimé en hexadécimal :
|  Décimal   |       Binaire            | héxadécimal |
|------------|--------------------------|-------------|
|     1      |     00000000 00000001    |     0001    |
|     2      |     00000000 00000010    |     0002    |
|     3      |     00000000 00000011    |     0003    |
|     16     |     00000000 00010000    |     00F0    |
|     127    |     00000000 01111111    |     007F    |
|     255    |     00000000 11111111    |     00FF    |

##	Les différents types d’entiers
Java dispose de quatre types entiers, correspondant chacun à des emplacements mémoires de taille différente, donc à des limitations différentes.
Le tableau suivant en récapitule leurs caractéristiques. Notez l’existence de constantes
prédéfinies de la forme « Integer.MAX_VALUE » qui fournissent les différentes limites.

|     Type     |     Taille (octets)    |     Valeur minimale                                    |     Valeur maximale                                   |
|--------------|------------------------|--------------------------------------------------------|-------------------------------------------------------|
|     byte     |     1                  |     -128 (Byte.MIN_VALUE)                              |     127 (Byte.MAX_VALUE)                              |
|     short    |     2                  |     -32   768 (Short.MIN_VALUE)                        |     32   767 (Short.MAX_VALUE)                        |
|     int      |     4                  |     -2 147 483   648     (Integer.MIN_VALUE)           |     2 147 483 647     (Integer.MAX_VALUE)             |
|     long     |     8                  |     -9 223 372   036 854 775 808   (Long.MIN_VALUE)    |     9 223 372   036 854 775 807   (Long.MAX_VALUE)    |


##	Les_types_flottants
Java possède deux types de flottant correspondant chacun à des emplacements mémoires de tailles différentes : float et double.
Le tableau suivant en récapitule leurs caractéristiques. Notez l’existence de constantes prédéfinies de la forme « Float.MAX_VALUE » et « Double.MAX_VALUE » qui fournissent les différentes limites

|     Type      |     Taille (octets)    |     Valeur minimale absolue                           |     Valeur maximale absolue                         |
|---------------|------------------------|-------------------------------------------------------|-----------------------------------------------------|
|     float     |     4                  |     -1.40239846E-45 (Float.MIN_VALUE)                 |     3.40282347E38 (Float.MAX_VALUE)                 |
|     double    |     8                  |     4.9406564584124654E-324     (Double.MIN_VALUE)    |     1.797693134862316E308     (Double.MAX_VALUE)    |



##	Les types booléens
Les types de données booléens sont utilisés pour représenter quelque chose qui n'a que deux réponses possibles, par exemple une question Oui/Non.
Booléen est utilisé pour représenter les valeurs vraies et fausses. Ainsi, le type de données booléen n'a que deux littéraux qui sont vrais et faux.

***

# Les_énumérations

Les énumérations, abrégées "enums", sont des structures de données dans de nombreux langages de programmation qui permettent de définir un ensemble fixe de valeurs nommées. Elles sont particulièrement utiles lorsque vous avez un petit nombre de valeurs distinctes qui sont liées d'une manière ou d'une autre.

## Ça sert à quoi?

Les enums servent à : 

- Réduire le nombre d'erreur dans le code
- Faciliter l'écriture du code. 
- Augmenter la lisibilité et la clarté du code

## Exemple

```java
// Définition d'une énumération en Java
public enum JourDeLaSemaine {
    LUNDI,
    MARDI,
    MERCREDI,
    JEUDI,
    VENDREDI,
    SAMEDI,
    DIMANCHE
}

// Utilisation de l'énumération
public class Main {
    public static void imprimerMessage(JourDeLaSemaine jour) {
        switch (jour) {
            case LUNDI:
                System.out.println("C'est Lundi!");
                break;
            case MARDI:
                System.out.println("C'est Mardi!");
                break;
            case MERCREDI:
                System.out.println("C'est Mercredi!");
                break;
            case JEUDI:
                System.out.println("C'est Jeudi!");
                break;
            case VENDREDI:
                System.out.println("C'est Vendredi!");
                break;
            case SAMEDI:
                System.out.println("C'est Samedi!");
                break;
            case DIMANCHE:
                System.out.println("C'est Dimanche!");
                break;
            default:
                System.out.println("Jour non valide!");
        }
    }

    public static void main(String[] args) {
        // Appel de la fonction avec une valeur d'énumération
        imprimerMessage(JourDeLaSemaine.MERCREDI);
    }
}

```

## Exercices

Faites l'exercice [Exo_3](exercices_1#exo_13)

***