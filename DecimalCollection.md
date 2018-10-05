## Descripción

Esta clase gestiona una colección de valores de tipo `double`
```java
private List<Double> collection;
```


### Los diferentes métodos de esta clase son:

* `add()` se ubica nuevos valores a la colección.
```java
public void add(double value) {
    this.collection.add(value);
}
```
* `size()` nos devuelve el tamaño de nuestra colección.
```java
public int size() {
    return this.collection.size();
}
```
* `sum()` efectúa una adición de todos los elementos de nuestra colección.
```java
public double sum() {
    assert collection != null;
    if (this.collection.isEmpty()) {
          throw new ArithmeticException("Empty collection");
    }
    return this.collection.stream().mapToDouble(Double::doubleValue).sum();
}
``` 

## Ampliaciones 🚧 

* Hacer un método `lower()` que me devuelva el menor elemento de la colección. **Respetar el formato** para la creación de métodos y no olvidar de **hacer un método test** en la clase DecimalCollectionTest. 

 