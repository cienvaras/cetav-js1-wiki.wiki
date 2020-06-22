# Métodos de los string: 
## trim(), trimStart(), trimEnd() 

### trim()
> El *método trim( )* elimina los espacios en blanco en ambos extremos del string. Los espacios en blanco en este contexto, son todos los caracteres sin contenido (espacio, tabulación, etc.). Este método lo que hace es que devuelve la cadena de texto despojada de los espacios en blanco en ambos extremos.
```javascript
let str = "     Hello World!     ";
alert(str.trim());


let str = "       Just do it         ";
alert(str.trim());
```
***
### trimStart()
> El *metodo trimStart( )* elimina los espacios en blanco desde el comienzo de una cadena.
```javascript
const greeting = '   Hello world!   ';
console.log(greeting);
console.log(greeting.trimStart());


let str = '   Just do it   ';
console.log(str.length);
str = str.trimEnd();
console.log(str.length);
console.log(str);
```
***
### trimEnd()
> El *método trimEnd ( )* se usa para eliminar las ocurrencias de un conjunto de caracteres especificados en una matriz desde el final del objeto String actual.
```javascript
const greeting = '   Hello world!   ';
console.log(greeting);
console.log(greeting.trimEnd());


let str = '   Just do it   ';
console.log(str.length);
str = str.trimEnd();
console.log(str.length);
console.log(str);
```


https://www.geeksforgeeks.org/c-sharp-trimstart-and-trimend-method/
https://www.w3schools.com/jsref/jsref_trim_string.asp
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trimStart
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trimEnd