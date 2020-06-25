### **Funciones:**

*  Se utiliza para hacer diferentes acciones basadas en diferentes condiciones.
*  La condición se evalúa una única vez.
*  Si hay alguna coincidencia con alguna coincidencia con algún valor se ejecuta el bloque de código correspondiente.

### **Expresión**
Es una expresión que es comparada con el valor de cada instancia case.
case valorN
Una instancia case valorN es usada para ser comparada con la expresión. Si la
expresión coincide con el valorN, las declaraciones dentro de la instancia case se
ejecutan hasta que se encuentre el final de la declaración switch o hasta encontrar
una interrupción break.
default
Una instancia default, cuando es declarada, es ejecutada si el valor de la expresión
no coincide con cualquiera de las otras instancias case valorN.

### **Descripción**
Si ocurre una coincidencia, el programa ejecuta las declaraciones asociadas
correspondientes. Si la expresión coincide con múltiples entradas, la primera será la
seleccionada, incluso si las mayúsculas son tenidas en cuenta.
El programa primero busca la primer instancia case cuya expresión se evalúa con el
mismo valor de la expresión de entrada (usando comparación estricta, ===) y luego
transfiere el control a esa cláusula, ejecutando las declaraciones asociadas. Si no se
encuentra una cláusula de case coincidente, el programa busca la cláusula default
opcional, y si se encuentra, transfiere el control a esa instancia, ejecutando las
declaraciones asociadas. Si no se encuentra una instancia default el programa
continúa la ejecución en la instrucción siguiente al final del switch. Por convención,
la instancia default es la última cláusula, pero no tiene que ser así.

La declaración break es opcional y está asociada con cada etiqueta de case y
asegura que el programa salga del switch una vez que se ejecute la instrucción
coincidente y continúe la ejecución en la instrucción siguiente. Si se omite el break
el programa continúa la ejecución en la siguiente instrucción en la declaración de
switch .

### **Ejemplo 1**

En el siguiente ejemplo, si expresión se resuelve a "Banana", el algoritmo compara
el valor con el case "Banana" y ejecuta la declaración asociada. Cuando se
encuentra un break, el programa sale del condicional switch y ejecuta la declaración
que lo procede. Si se omite el break, el case "Cereza" también es ejecutado.

`switch (expr) {`
    `case 'Naranja':
`
    `console.log('El kilogramo de Naranjas cuesta .59.');
`
    `break;
`
    `case 'Manzana':
`
    `console.log('El kilogramo de Manzanas cuesta .32.');
`
    `break;
`
    `case 'Banana':
`
    `console.log('El kilogramo de Bananas cuesta .48.');
`
    `break;
`
    `case 'Cereza':
`
    `console.log('El kilogramo de Cerezas cuesta .00.');
`
    `break;
`
    `case 'Mango':
`
    `case 'Papaya':
`
    `console.log('El kilogramo de Mangos y Papayas cuesta .79.');
`
    `break;
`
    `default:
`
    `console.log('Lo lamentamos, por el momento no disponemos de ' + expr + '.');
`
    `}`



[Ayuda extra](https://www.youtube.com/watch?v=joLH5qG7y-0) 