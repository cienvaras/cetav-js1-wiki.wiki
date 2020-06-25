# substring()

Integrante: Kendoll Castro

## Definición:

El **substring()** método devuelve un subconjunto de un objeto String.

## Sintaxis

**cadena.substring(indiceA[, indiceB'])**

**indiceA**
* Un entero entre 0 y la longitud de la cadena menos 1.

**indiceB**
* (opcional) Un entero entre 0 y la longitud de la cadena.

## Descripción 
**substring** extrae caracteres desde **indiceA** hasta **indiceB** sin incluirlo. En particular:
* Si **indiceA** es igual a **indiceB**, **substring** devuelve una cadena vacía.
* Si se omite el **indiceB**, **substring** extrae caracteres hasta el final de la cadena.
* Si el argumento es menor que 0 o es **NaN**, se trata como si fuese 0.
* Si el argumento es mayor que **nombreCadena.length**, se trata como si fuese * nombreCadena.length.

## Ejemplos
El siguiente ejemplo usa **substring** para mostrar caracteres de la cadena "Mozilla":


```
// asume una función print ya definida
let cualquierCadena = "Mozilla";

// Muestra "Moz"
let(cualquierCadena.substring(0,3));
let(cualquierCadena.substring(3,0));

// Muestra "lla"
let(cualquierCadena.substring(4,7));
let(cualquierCadena.substring(7,4));

// Muestra "Mozill"
let(cualquierCadena.substring(0,6));
let(cualquierCadena.substring(6,0));

// Muestra "Mozilla"
let(cualquierCadena.substring(0,7));
let(cualquierCadena.substring(0,10));
```

Ejemplo: [w3school/ejemplo](https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_substring)

[https://repl.it/repls/ConfusedWiltedMethod#index.html](https://repl.it/repls/ConfusedWiltedMethod#index.html)


## Ejemplo: Reemplazar una subcadena dentro de una cadena

El siguiente ejemplo reemplaza una subcadena dentro de una cadena. Reemplazará tanto caracteres individuales como subcadenas. La llamada de la función al final del ejemplo cambia la cadena "**Bravo Nuevo Mundo**" por "** Bravo Nueva Web**".


```
function reemplazarCadena(cadenaVieja, cadenaNueva, cadenaCompleta) {
// Reemplaza cadenaVieja por cadenaNueva en cadenaCompleta

   for (let i = 0; i < cadenaCompleta.length; i++) {
      if (cadenaCompleta.substring(i, i + cadenaVieja.length) == cadenaVieja) {
         cadenaCompleta= cadenaCompleta.substring(0, i) + cadenaNueva + cadenaCompleta.substring(i + cadenaVieja.length, cadenaCompleta.length);
      }
   }
   return cadenaCompleta;
}

reemplazarCadena("Mundo", "Web", "Bravo Nuevo Mundo");
```


## Referencias

[developer.mozilla.org](developer.mozilla.org)


[W3shools.com](W3shools.com)