## Descripción

Clase que gestiona coordenadas. Un punto tiene dos valores de tipo int `x`,`y`.
El constructor puede recibir dos valores que cada uno los asigna a cada punto.
 ```java
private int x;
private int y;

public Point(int x, int y) {
    this.x = x;
    this.y = y;
}
```

Se puede también crear un punto a partir de un solo valor.
```java
public Point(int xy) {
    this(xy, xy);
}
```
Por defecto, crea los valores de un Punto séran de 0,0.
```java
public Point() {
    this(0, 0);
}
```

### Métodos

* `getX()` : devuelve el valor de `x`.
* `getY()` : devuelve el valor de `y`.

## 🚧 Ampliaciones 🚧 

* Incluir el método `modifyCoordinate()` que modifica la coordenada de un punto.

