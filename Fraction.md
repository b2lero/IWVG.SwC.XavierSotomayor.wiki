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


* Incluir método `isPropria()` que devuelve un `boolean` que nos indica si el numerador es menor que le denominador.
* Incluir método `multiply()` que nos permite hacer la multiplicación de dos fracciones. Para ello, se multiplica el numerador de la primera fracción con el numerador de la segunda, y el denominador de la primera con el denominador de la segunda. 
* Incluir método `divide()` que nos permite hacer la division de dos fracciones. Se multiplica el numerador de la primera por el denominador de la segunda y el denominador de la primera por el numerador de segunda. 

 
