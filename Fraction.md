## Descripción

Clase que gestiona fracciones con numeradores y denominadores. Cada uno son de tipo `int`, el constructor las hace de esta manera:
```java
public Fraction(int numerator, int denominator) {
    this.numerator = numerator;
    this.denominator = denominator;
}
```
Si no se especifica el `numerator` y `denominator`, la fracción pondrá como valor `1` a cada uno por defecto.
```java
public Fraction() {
    this(1, 1);
}
```

### Métodos 

* `decimal()`:  devuelve el resultado de la fracción haciendo la division de entre el `numerator` y el `denominator`.
* `getNumerator()` : devuelve el `numerator` de la fracción.
* `getDenominator()` : devuelve el `denominator` de la fracción.

***

## 🚧 Ampliaciones 🚧 


* Incluir método isPropria