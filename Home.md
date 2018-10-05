# Práctica de Software Colaborativo
## Descripción del proyecto
Ser parte de un proyecto desarrollado, pretender realizar una ampliación del mismo.

En la actualidad, el proyecto consta de cuatro clases:
* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection**, maneja una colección de valores decimales de tipo double
* **Fraction**, maneja fracciones matemáticas

A lo largo del proyecto, se realizara diversas modificaciones a cada una de estas clases. El arquitecto asignara a cada programador diferentes tickets con las tareas de ampliación al proyecto.

## Formato del código

* Utilizaremos el IDE Intellij y el formato que nos ofrece, para ello ir a **Code > Reformat Code** o también se puede utilizar el shortcut <kbd>CTRL+ALT+L</kbd> 

* Los nombres de métodos en estilo camelCase

```java
public String fullName() {
    return this.name + " " + this.familyName;
}
```

* Separar cada método por un doble espacio 

```java
public String fullName() {
    return this.name + " " + this.familyName;
}

public String initials() {
    return this.name.substring(0, 1) + ".";
}
```




