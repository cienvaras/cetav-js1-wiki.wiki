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
#### Inicio

La cadena comienza desde  cero en el cual, empieza la extracción.  Si es negativo, se trata como **longCadena** + **inicio** donde **longCadena** es la longitud de la cadena (por ejemplo, si **inicio** es **-3** se trata como **longCadena - 3**).

#### Fin

El índice basado en cero en el que termina la extracción. Si se omite, slice extrae hasta el final de la cadena.  Si es negativo, se trata como **longCadena** + **fin** donde **longCadena** es la longitud de la cadena (por ejemplo, si **fin** es **-3** se trata como **longCadena - 3**).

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

## Valor retornado

Una nueva cadena que contiene la sección de la cadena.

## Descripción

* **slice()** extrae el texto de una cadena y devuelve una nueva cadena. Los cambios en el texto de una cadena no afectan a la otra cadena.

* **slice()** extrae hasta, pero sin incluir **fin**. **string.slice(1,4)** extrae del segundo carácter hasta el cuarto carácter (caracteres con índice 1, 2 y 3).

* Si se usa un índice negativo, **fin** indica el punto desde el final de la **cadena.string.slice(2, -1)** extrae desde tercer carácter hasta el último carácter de la cadena.

