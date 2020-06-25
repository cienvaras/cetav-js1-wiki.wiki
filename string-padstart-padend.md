# **String.prototype.padStart()**


El método **padStart()** rellena un string con otro, hasta alcanzar una cierta longitud de caracteres ya declarados, se empieza a sumar desde el primer string  y devuelve un string hasta llegar a la longitud requerida. 

El método **padStart()** toma dos parámetros:

1. **padLength** es la longitud del string resultante una vez que se imprima. 
Si la longitud del **padLength** es menor que la longitud del string, el string se devuelve tal cual sin relleno.
2. **padString** es un argumento opcional que se usa para rellenar el string. El valor por defecto de este parámetro es ' '. Si el **padString** es mayor que **padLength**, el **padString** se cortara de ser necesario y rellenará el inicio del stirng.

A continuación se ilustra el método padStart():     

<a href="https://imgbb.com/"><img src="https://i.ibb.co/H2JTnyT/Screenshot-1.png" alt="Screenshot-1" border="0"></a>

***

### Ejemplos de String.prototype.padStart()

Supongamos que se quiere un string numérico de 8 caracteres. Para la cadena cuya longitud sea menor de 8, se rellenará con ceros (0).

<a href="https://imgbb.com/"><img src="https://i.ibb.co/2gvf2nv/Screenshot-2.png" alt="Screenshot-2" border="0"></a>

El siguiente ejemplo rellena un string por espacios porque no declaramos el **padString** 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/D4XKLfW/Screenshot-3.png" alt="Screenshot-3" border="0"></a>

***


# **String.prototype.padEnd()**


Similar al método **padStart()**, el método **padEnd()** rellena un string de cierta longitud con string. Sin embargo, el método **padEnd()** rellena desde el final de la cadena. A continuación se muestra la sintaxis del método **padEnd():**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Lp0ytvh/Screenshot-4.png" alt="Screenshot-4" border="0"></a>


***


### Ejemplos de String.prototype.padEnd()

<a href="https://imgbb.com/"><img src="https://i.ibb.co/TrB7c06/Screenshot-5.png" alt="Screenshot-5" border="0"></a>

En este ejemplo, debido a que no proporcionamos el segundo argumento, el método **padEnd()** utiliza el espacio ' ' para rellenar el string 'abc':

<a href="https://imgbb.com/"><img src="https://i.ibb.co/ynztf3M/Screenshot-6.png" alt="Screenshot-6" border="0"></a>

En este ejemplo, la longitud del string resultante debe ser 5, por lo tanto, el **padString** fue cortado ("f") y sólo su parte ("de") se imprimió en el string


***

Créditos a https://www.javascripttutorial.net/