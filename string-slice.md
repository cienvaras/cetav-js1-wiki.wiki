# String Slice ()

Por:

* Fabián Barquero Zuñiga
* María José Conejo Leiva

El método slice () extrae una sección de una cadena y la devuelve como una nueva cadena, sin modificar la cadena original.
``` javascript
// Ejemplo 1 slice()
let nombres = ['Rita', 'Pedro', 'Miguel', 'Ana', 'Vanesa'];
let masculinos = nombres.slice(1, 3);
console.log(musculinos);
// salida esperada: ['Pedro','Miguel']
```
[Demostración Ejemplo 1 Slice](https://repl.it/@MariaConejoL/Ejemplo-1-Slice#index.js)

## Sintaxis
``` javascript
array.slice(inicio, fin);
```
### Parámetros
#### Inicio

La cadena comienza desde  cero en el cual, empieza la extracción.  Si es negativo, se trata como **longCadena** + **inicio** donde **longCadena** es la longitud de la cadena (por ejemplo, si **inicio** es **-3** se trata como **longCadena - 3**).

#### Fin

El índice basado en cero en el que termina la extracción. Si se omite, slice extrae hasta el final de la cadena.  Si es negativo, se trata como **longCadena** + **fin** donde **longCadena** es la longitud de la cadena (por ejemplo, si **fin** es **-3** se trata como **longCadena - 3**).

``` javascript
 // Ejemplo 2 slice()
 let frutas = ["Banana", "Naranja", "Limon", "Manzana", "Mango"];
 let citricos = frutas.slice(1, 3);
 console.log(citricos);
 // salida esperada: [ 'Naranja', 'Limon' ]
```
[Demostración Ejemplo 2 Slice](https://repl.it/@MariaConejoL/Ejemplo-2-Slice#index.js)

``` javascript
 // Ejemplo 3 slice()
 let frutas = ["Banana", "Naranja", "Limon", "Manzana", "Mango"];
 let jugo = frutas.slice(-5, -3);
 console.log(jugo);
 // salida esperada: [ 'Banana', 'Naranja' ]
```
[Demostración Ejemplo 3 Slice](https://repl.it/@MariaConejoL/Ejemplo-3-Slice#index.js)

## Valor retornado

Una nueva cadena que contiene la sección de la cadena.

## Descripción

* **slice()** extrae el texto de una cadena y devuelve una nueva cadena. Los cambios en el texto de una cadena no afectan a la otra cadena.

* **slice()** extrae hasta, pero sin incluir **fin**. **string.slice(1,4)** extrae del segundo carácter hasta el cuarto carácter (caracteres con índice 1, 2 y 3).

* Si se usa un índice negativo, **fin** indica el punto desde el final de la **cadena.string.slice(2, -1)** extrae desde tercer carácter hasta el último carácter de la cadena.

## Ejemplos

```javascript
 // Ejemplo 4 slice()
 const str = 'El rápido zorro marrón salta sobre el perro perezoso.';

 console.log(str.slice(29));
 // salida esperada : "sobre el perro perezoso."

 console.log(str.slice(3, 22));
 // salida esperada: "rápido zorro marron"

 console.log(str.slice(-15,-9));
 // salida esperada: "perro."

 console.log(str.slice(-9, -1));
 // salida esperada: "perezoso"
```
[Demostración Ejemplo 4 Slice](https://repl.it/@MariaConejoL/Ejemplo-4-Slice#index.js)

```javascript
 // Ejemplo 5 slice()
 let x = ["a", "b", "c"];
 let y = x.slice(1, 2);
 console.log(x);
 // salida esperada: [ 'a', 'b', 'c' ]
 console.log(y);
 // salida esperada:  ['b']
```
[Demostración Ejemplo 5 Slice](https://repl.it/@MariaConejoL/Ejemplo-5-Slice#index.js)

```javascript
 // Ejemplo 6 slice()
 let meses = ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun', 'Juli', 'Ago', 'Sep', 'Oct', 'Nov', 'Dec'];
 let cuatrimestre = meses.slice(4, 8);
 console.log(cuatrimestre);
 // salida esperada: [ 'May', 'Jun', 'Juli', 'Ago' ]
```
[Demostración Ejemplo 6 Slice](https://repl.it/@MariaConejoL/Ejemplo-6-Slice#index.js)

## Compatibilidad con navegadores
### Navegadores web
* Chrome: 1
* Edge: 12
* Firefox: 1
* Opera: 4
* Safari: 1
### Navegadores móviles
* Android webview: 1
* Chrome para Android: 18
* Firefox para Android: 4
* Opera para Android: 10.1
* Safari para ios: 1
* Samsung internet: 1.0

## Referencias
* [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice)
* [W3shools.com](https://www.w3schools.com/jsref/jsref_slice_array.asp)
* [Appdividend.com](https://appdividend.com/2018/12/18/javascript-array-slice-example-tutorial/)
* [Programacionnerd.blog](http://programacionnerd.blogspot.com/2019/01/como-funciona-slice-y-splice-en.html)

