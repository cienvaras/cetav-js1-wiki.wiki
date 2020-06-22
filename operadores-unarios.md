# Operadores Unarios (++) (--)

Los operadores unarios son operadores aritméticos que realizan una acción sobre un solo operando. 
Los operadores unarios pueden utilizar dos tipos de notaciones:
1. La notación prefijada en la que el operador se sitúa antes del operando.
1. La notación sufijada en la que el operador se sitúa después del operando.

* ++ Incremento
* -- Decremento

Estos dos operadores solamente son válidos para las variables numéricas y se utilizan para incrementar o decrementar en una unidad el valor de una variable.

Ejemplo:

```javascript
let numero = 5;
++numero;
console.log(numero);  // numero = 6
```

El operador de incremento se indica mediante el prefijo ```++``` en el nombre de la variable. El resultado es que el valor de esa variable se incrementa en una unidad. Por tanto, el anterior ejemplo es equivalente a:

```javascript
let numero = 5;
numero = numero + 1;
console.log(numero);  // numero = 6
```

De forma equivalente, el operador decremento (indicado como un prefijo ```--``` en el nombre de la variable) se utiliza para decrementar el valor de la variable:

```javascript
let numero = 5;
--numero;
console.log(numero);  // numero = 4
```

El anterior ejemplo es equivalente a:

```javascript
let numero = 5;
numero = numero - 1;
console.log(numero);  // numero = 4
```

Los operadores de incremento y decremento no solamente se pueden indicar como prefijo del nombre de la variable, sino que también es posible utilizarlos como sufijo. En este caso, su comportamiento es similar pero muy diferente. En el siguiente ejemplo:

```javascript
let numero = 5;
numero++;
console.log(numero);  // numero = 6
```

El resultado de ejecutar el script anterior es el mismo que cuando se utiliza el operador ```++numero```, por lo que puede parecer que es equivalente indicar el operador ```++``` delante o detrás del identificador de la variable. Sin embargo, el siguiente ejemplo muestra sus diferencias:

```javascript
let numero1 = 5;
let numero2 = 2;
numero3 = numero1++ + numero2;
// numero3 = 7, numero1 = 6

let numero1 = 5;
let numero2 = 2;
numero3 = ++numero1 + numero2;
// numero3 = 8, numero1 = 6
```
Si el operador ```++``` se indica como prefijo del identificador de la variable, su valor se incrementa antes de realizar cualquier otra operación. Si el operador ```++``` se indica como sufijo del identificador de la variable, su valor se incrementa después de ejecutar la sentencia en la que aparece.

Por tanto, en la instrucción ```numero3 = numero1++ + numero2;```, el valor de ```numero1``` se incrementa después de realizar la operación (primero se suma y ```numero3``` vale ```7```, después se incrementa el valor de ```numero1``` y vale ```6```). Sin embargo, en la instrucción ```numero3 = ++numero1 + numero2;```, en primer lugar se incrementa el valor de ```numero1``` y después se realiza la suma (primero se incrementa ```numero1``` y vale ```6```, después se realiza la suma y ```numero3``` vale ```8```).

## Referencias
[Operadores Unarios](https://uniwebsidad.com/libros/javascript/capitulo-3/operadores)
