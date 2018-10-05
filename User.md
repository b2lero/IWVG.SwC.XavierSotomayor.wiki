## Descripción
 Esta clase permite enregistrar 3 tipos de valores : el identificador `number`, el nombre `name` y el apellido `familyName`.
 
El constructor utiliza un método `format` que nos garantiza que el valor enregistrado respete nuestro formato para cada nombre y apellido. Es decir, la primera letra tiene que estar en mayusculas.
```java
public User(int number, String name, String familyName) {
     this.number = number;
     this.name = this.format(name);
     this.familyName = this.format(familyName);
}
``` 

### Los diferentes métodos que contiene la clase:
* `fullName()` : devuelve el nombre completo del usuario, concatenación de `name` + `familyName`.
* `initials()` : devuelve la primera letra de la valor `name` seguido de un `.`
* `getNumber()` : devuelve el `number` identificador asignado a un usuario.
* `getName()` : devuelve el nombre de el usuario.
* `getFamilyName ()` : devuelve el apellido de el usuario.

## 🚧 Ampliaciones 🚧 
* Hacer un método `getCode()` que me devuelva el numero, la primera del nombre y la primera letra del apellido concatenados. Por ejemplo: el usuario `Carlos Montoya` con identificador `1` me devuelve `1CM`.