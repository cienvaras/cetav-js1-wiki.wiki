# Startswith
El startsWith() este método determina si una cadena **comienza** con los caracteres de una cadena especificada.
Este método devuelve true si la cadena comienza con los caracteres, y false si no.
**Nota:** El startsWith()método distingue entre mayúsculas y minúsculas.

# sintaxis
string.startsWith(searchvalue, start)

# Detalles técnicos
Valor de retorno: Un booleano. Devuelve true si la cadena termina con el valor; de lo contrario, devuelve false.
```
let ejemplo = 'Feliz día';
const prueba5 = ejemplo.startsWith('Feliz');
console.log = (prueba5);
```
![asdf](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.muyinteresante.es%2Fmascotas%2Ffotos%2Flas-15-cosas-mas-extranas-que-hace-tu-gato-tienen-explicacion&psig=AOvVaw1CETUSB6bofsgOlz4703iS&ust=1593019916848000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCICLrNG7mOoCFQAAAAAdAAAAABAD)
```
let ejemplo = 'Feliz día';
const prueba7 = ejemplo.startsWith('triste');
console.log = (prueba7);
```
![Starswith](/imagenes/startswith2.jpg)

# Endswith()
El endsWith() este método determina si una cadena **termina** con los caracteres de una cadena especificada.
Este método devuelve true si la cadena termina con los caracteres, y false si no.
**Nota:** El endsWith()método distingue entre mayúsculas y minúsculas.

# sintaxis 
string.endsWith(searchvalue, length)

# Detalles técnicos
Valor de retorno: Un booleano. Devuelve true si la cadena termina con el valor; de lo contrario, devuelve false.

# Ejemplos 

```
const texto = 'Muy pronto volveremos al CETAV';
const prueba1 = texto.endsWith('CETAV');
console.log(prueba)
```
![Endswith](/imagenes/endswith.jpg)
```
const texto4 = 'Muy pronto volveremos al CETAV';
const prueba4 = texto.endsWith('ASDFG');
console.log(prueba4)
```
![Endswith](/imagenes/endswith2.jpg)
 
# Referencias

https://www.w3schools.com/jsref/jsref_startswith.asp
https://www.w3schools.com/jsref/jsref_endswith.asp#:~:text=The%20endsWith()%20method%20determines,()%20method%20is%20case%20sensitive.

