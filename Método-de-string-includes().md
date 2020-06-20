# Includes()

El *método includes()* determina si una cadena de texto está dentro de la otra, la cual retorna `true` o `false` según corresponda.
```javascript 
let grupo = 'DDW'
console.log(grupo.includes('DDW'))
//retorno true
```

El método includes() es *"case sensitive"* (tiene en cuenta mayúsculas y minúsculas). Por ejemplo, la siguiente expresión devolverá `false`.

```javascript
let hola = 'Hello Space';
console.log(hola.includes('space'));
//retorno false 
```

#### Más ejemplos:
```javascript
let info = 'El grupo de la investigación de JavaScript Vieyra y Jean Carlo';
console.log(info.includes('El grupo')); //retorna true
console.log(info.includes('Investigacion'));//retorna false
console.log(info.includes('JavaScript', 1));//retorna false
console.log(info.includes('Vieyra y Jean Carlo'));//retorna true
```



## Referencias
https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/String/includes -automatic!
[MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/String/includes)

https://www.w3schools.com/jsref/jsref_includes.asp -automatic!
[W3Schools](https://www.w3schools.com/jsref/jsref_includes.asp)