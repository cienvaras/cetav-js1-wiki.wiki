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