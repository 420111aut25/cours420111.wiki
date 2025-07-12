Comparer deux chaînes :

```java
String mot1 = "chat";
String mot2 = "chien";

boolean sontEgaux = mot1.equals(mot2); // false
```

Attention : **Ne jamais utiliser `==` pour comparer deux chaînes**. Cela compare les références (emplacements en mémoire), pas le contenu.