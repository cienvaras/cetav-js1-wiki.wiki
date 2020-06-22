# indexOf # 
### 
El método indexOf() retorna el primer índice en el que se puede encontrar un elemento dado en el array, o retorna -1 si el elemento no esta presente.
Es decir que si tenemos un array podemos buscar la información guardada según el lugar o el puesto en el que se haya ubicado, si la información solicitada no existe el indexOf() devolverá como resultado '-1'.

Si la información si existe se puede pedir formas:
La forma de pedirlo es poner la información pedida en el indexOf y este devolverá el puesto en el que se encuentra guardada esa. 

Como en el siguiente ejemplo:
### 
```
let emojis ='Antes de que el mundo se acabe'; 

let usuario = prompt('Antes de que el mundo se acabe, Digite una de las letras de la frase anterior');

console.log(emojis.indexOf(usuario));
```

También se puede implementar en los array.

```
let emojis = ['😀','😂','😅','😭']; 

let usuario = prompt('Digite un emoji');

console.log(emojis.indexOf(usuario));
```

