# Investigación 1

Por:  
* Diego Céspedes Venegas
* James Solis Fernandez

## Metodos de strings

### Repeat()

El método repeat() construye y devuelve una nueva cadena que contiene el número especificado de copias de la cadena en la cual fue llamada, concatenados.

Ejemplos:
```
var str = "Hello world!";
document.getElementById("demo").innerHTML = str.repeat(2);
```
```
var totn_string = 'TechOnTheNet';

console.log(totn_string.repeat(0));
console.log(totn_string.repeat(1));
console.log(totn_string.repeat(2));
console.log(totn_string.repeat(3));
```
```
var totn_string = 'TechOnTheNet'

console.log(totn_string.repeat(0));
console.log(totn_string.repeat(1));
console.log(totn_string.repeat(2));
console.log(totn_string.repeat(3));
```
### Sintaxis
```
str.repeat(count)
```
### Parámetros
Aquí el parámetro "a" es un valor entero que muestra la cantidad de veces que se repite la cadena dada. El rango del número entero "a" es de cero (0) a infinito.

### Valores devueltos
Devuelve una nueva cadena que contiene el número especificado de copias de la cadena.

Code #1:
```
<script>
     // Taking a string "gfg"
    A = "gfg";
    // Repeating the string multiple times
    a = A.repeat(5);
    document.write(a);
</script
```
### Valor devuelto
Un nuevo string que contiene el número especificado de copias del string original.
Excepciones
* RangeError: El número de repeticiones no debe ser negativo.
* RangeError: El número de repeticiones debe ser menor que infinito y no desbordar el tamaño máximo para un string.

### Polyfill
Este método ha sido añadido a la especificación ECMAScript 6 y tal vez aún no se encuentre disponible en todas las implementaciones de JavaScript. Sin embargo, usted puede establecer String.prototype.repeat() con el siguiente fragmento de código:
```
if (!String.prototype.repeat) {
String.prototype.repeat = function(count) {
'use strict';
if (this == null) {
throw new TypeError('can\'t convert ' + this + ' to object');
}
var str = '' + this;
count = +count;
if (count != count) {
count = 0;
}
if (count < 0) {
throw new RangeError('repeat count must be non-negative');
}
if (count == Infinity) {
throw new RangeError('repeat count must be less than infinity');
}
count = Math.floor(count);
if (str.length == 0 || count == 0) {
return '';
}
// Ensuring count is a 31-bit integer allows us to heavily optimize the
// main part. But anyway, most current (August 2014) browsers can't handle
// strings 1 << 28 chars or longer, so:
if (str.length * count >= 1 << 28) {
throw new RangeError('repeat count must not overflow maximum string size');
}
var rpt = '';
for (;;) {
if ((count & 1) == 1) {
rpt += str;
}
count >>>= 1;
if (count == 0) {
break;
}
str += str;
}
return rpt;
}
}
```
### Compatibilidad con Navegadores y Soporte completo
* Chrome: 41
* Firefox: 24
* Opera: 28
* Safari: 9
* Chrome Android: 36
* Firefox Android: 24
* Safari IOS: 9 
* Samsung Internet Android: 3.0
* nodejs: 4.0.0.
