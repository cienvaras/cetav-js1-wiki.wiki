Estos operadores hacen dos operaciones a la vez, dan un nuevo valor a una variable, a la vez que están operando con esa variable, es decir primero operan entre las dos variables, y el resultado se asigna a la primera variable. Esto lo veremos más claro con ejemplos:

![Imagen Operadores ](https://static.platzi.com/media/user_upload/assignmentOperations-640b146e-d816-4ed8-bed6-23001bf2ba6b.jpg)

Entre los operadores de asignación se encuentran:

## Operadores de adición:

El operador de asignación de suma agrega el valor del operando derecho a la variable y le asigna el resultado a la variable, los dos tipos de operandos determinan el comportamiento del operador de asignación de adición (este operador permite hace concatenaciones).

###  Ejemplo:

```javascript 
    let foo = "foo"
    let bar = 5 
    let baz = true 
    

    1- Number + Number -> Adición 
       bar += 2 // 7 

    2- Boolean + Number -> Adición 
       baz += 1 // 2 

    3- Boolean + Boolean -> Adición 
       baz += false // 1 

    4- Number + String -> concatenación 
       bar += "foo" // "5foo" 

    5- String + Boolean -> concatenación 
       foo += false // "foofalse" 

    6- String + String -> concatenación 
       foo += "bar" // "foobar"
```

***

## Operador de sustracción:

El operador de asignación de sustracción sustrae el valor del operador derecho desde la variable y asigna el resultado a la variable.

### Ejemplo:

```javascript  
      let bar = 5 

       bar -= 2 // 3 

       bar -= "foo" // NaN`
```

***

## Operador de multiplicación:

El operador de asignación de multiplicación multiplica la variable por el valor del operando derecho y asigna el resultado a la variable.

### Ejemplo:

   

```javascript 
            let bar = 5

            bar *= 2 // 10 

            bar *= "foo" // NaN
```

***

## Operador de división:

El operador de asignación de división divide la variable por el valor del operando derecho y asigna el resultado a la variable.

### Ejemplo:


```javascript 
            let bar = 5 
            bar /= 2 // 2.5 
            bar /= "foo" // NaN 
            bar /= 0 // Infinity
```

***

## Operador de resto:
El operador de asignación de resto divide la variable por el valor del operador derecho y asigna el resto a la variable. 

### Ejemplo:


```javascript
              let bar = 5 
              bar %= 2 // 1 
              bar %= "foo" // NaN 
              bar %= 0 // NaN
```

***

### Más ejemplos:


```javascript  
      num1 += num2;// igual que: num1 = num1+ num2

      texto1 = "hola ";             
      texto2 = "amigos.";
      texto1 += texto2;
      texto1 es ahora "hola amigos."

      num1 -= num2;// igual que: num1 = num1 - num2

      num1 *= num2;// igual que: num1 = num1 * num2

      num1 /= num2;// igual que: num1 = num1 / num2

      num1 %= num2;// igual que: num1 = num1 % num2
```

***

### Referencias:

https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Operadores/Assignment_Operators#:~:text=El%20operador%20de%20asignaci%C3%B3n%20basico,las%20siguientes%20definiciones%20y%20ejemplos.
https://aprende-web.net/javascript/js3_3.php