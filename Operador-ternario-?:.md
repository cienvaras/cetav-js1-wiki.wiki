# Operador ternario: ?:

El operador ternario es un operador **condicional**, que permite elegir valores
a partir del resultado de evaluar una expresión condicional. Permite sustituir 
a la estructura de control `if` en casos en los que la expresión condicional es 
sencilla y lo único que se quiere hacer es obtener un valor:

```javascript
let numero = parseFloat(prompt('Ingrese un número'));
let signo;
if (numero < 0) {
  signo = 'negativo';
} else {
  signo = 'positivo';
}
```

Puede escribirse con el operador ternario de la siguiente forma:

```javascript
let numero = parseFloat(prompt('Ingrese un número'));

let signo = numero < 0 ? 'negativo' : 'positivo';
```
