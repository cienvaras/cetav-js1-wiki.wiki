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
// masculinos contiene ['Pedro','Miguel']
```
[Demostración Ejemplo 1 Slice](https://repl.it/@MariaConejoL/Ejemplo-1-Slice)

## Sintaxis
``` javascript
array.slice(inicio, fin);
```
### Parámetros
#### inicio

La cadena comienza desde  cero en el cual, empieza la extracción.  Si es negativo, se trata como **longCadena** + **inicio** donde **longCadena** es la longitud de la cadena (por ejemplo, si **inicio** es **-3** se trata como **longCadena - 3**)

``` javascript
 // Ejemplo 2 slice()
 let frutas = ["Banana", "Naranja", "Limon", "Manzana", "Mango"];
 let citricos = frutas.slice(1, 3);
 console.log(citricos);
 // cítricos contiene [ 'Naranja', 'Limon' ]
```
[Demostración Ejemplo 2 Slice](https://repl.it/@MariaConejoL/Ejemplo-2-Slice)

``` javascript
 // Ejemplo 3 slice()
 let frutas = ["Banana", "Naranja", "Limon", "Manzana", "Mango"];
 let jugo = frutas.slice(-5, -3);
 console.log(jugo);
 // jugo contiene [ 'Banana', 'Naranja' ]
```
[Demostración Ejemplo 3 Slice](https://repl.it/@MariaConejoL/Ejemplo-3-Slice#index.js)





