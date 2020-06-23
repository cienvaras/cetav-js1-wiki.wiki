# StartsWith
El startsWith() este método determina si una cadena **comienza** con los caracteres de una cadena especificada.
Este método devuelve true si la cadena comienza con los caracteres, y false si no.
**Nota:** El startsWith()método distingue entre mayúsculas y minúsculas.

# sintaxis
string.startsWith(searchvalue, start)

# Detalles técnicos
Valor de retorno: Un booleano. Devuelve true si la cadena termina con el valor; de lo contrario, devuelve false.
```
# Ejemplos
let ejemplo = 'Feliz día';
const prueba5 = ejemplo.startsWith('Feliz');
console.log = (prueba5);
```
<a href="https://ibb.co/xFBGBh5"><img src="https://i.ibb.co/bbCLC1d/starswith.jpg" alt="starswith" border="0"></a>
```
let ejemplo = 'Feliz día';
const prueba7 = ejemplo.startsWith('triste');
console.log = (prueba7);
```
<a href="https://ibb.co/TbnVc6s"><img src="https://i.ibb.co/wwb9yVf/starswith2.jpg" alt="starswith2" border="0"></a>+
# EndsWith()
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
<a href="https://ibb.co/WfjMzWv"><img src="https://i.ibb.co/hVw4dRF/endswith.jpg" alt="endswith" border="0"></a>
```
const texto4 = 'Muy pronto volveremos al CETAV';
const prueba4 = texto.endsWith('ASDFG');
console.log(prueba4)
```
<a href="https://ibb.co/Hq3MC2F"><img src="https://i.ibb.co/0rvWKXD/endswith2.jpg" alt="endswith2" border="0"></a>
# Referencias

https://www.w3schools.com/jsref/jsref_startswith.asp
https://www.w3schools.com/jsref/jsref_endswith.asp#:~:text=The%20endsWith()%20method%20determines,()%20method%20is%20case%20sensitive.

