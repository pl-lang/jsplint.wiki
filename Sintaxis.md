# Sintaxis
En este lenguaje todos los programas están divididos en módulos. Los módulos son porciones de código que solucionan una
parte del problema que queremos resolver. Dividir un programa en módulos facilita su lectura y comprensión. Todos los programas
tienen que tener un modulo principal donde inicie la ejecución:

```
variables
    // acá se declaran las variables
inicio
    // acá se escriben los enunciados del modulo
fin
```

**Nota: las lineas que empiezan con doble barra (//) representan comentarios. Los comentarios son completamente ignorados por el compilador. Sirven para anotar partes del programa para facilitar su lectura o aclarar su funcionamiento.**

El encabezado del modulo principal es, simplemente, la palabra `variables`. La declaración de variables es sencilla, solo hay que escribir
un tipo de datos, el nombre de la variable, y, si la variable es un arreglo, sus dimensiones. Los tipos de datos son: `entero`, `real`, `logico`,
y carácter. Los primeros dos representan números sin y con decimales, respectivamente, el tipo `logico` representa a los valores `verdadero` y 
`falso`, y el tipo `caracter ` representa a un carácter cualquiera. En una sola linea se puede declarar cualquier cantidad de variables e inclusive
se pueden declarar variables de tipos diferentes. 

#### Ejemplo:
```
variables
    entero a, b, c, real d
    logico bandera
    caracter cadena[10]
    entero vector[10], matriz[4, 4], arreglo[7, 8, 3]
inicio
...
```

Las variables `a`, `b`, `c` fueron declaradas con tipo `entero` y `d` fue declarada con tipo `real`. Esto significa que si vamos a declarar varias variables
del mismo tipo una tras otra no hace falta repetir el nombre del tipo. Para declarar un arreglo basta con escribir sus dimensiones, separadas por comas, entre
corchetes.

## Enunciados

Los enunciados que se pueden usar en un programa son de tres tipos:

* Asignación
* Llamada
* Estructura de control

### Como llamar a un modulo

Para llamar a un modulo solo basta con escribir su nombre y los argumentos que hay que pasarle entre paréntesis y separados por comas:

```
escribir("hola", "mundo")
leer(nombre, edad)
```

`escribir` y `leer` son dos módulos especiales provistos por el lenguaje. Son especiales en el sentido de que sus nombres están reservados (no pueden usarse
como nombres de variable o modulo). `escribir` toma una cantidad indefinida de valores o invocaciones de variable como argumentos y muestra sus valores en pantalla.
`leer` toma una cantidad indefinida de nombres de variable como argumento, luego pide que el usuario ingrese un dato por cada variable y lo guarda en ella.

### Asignación

Se asigna un valor a una variable de la siguiente manera:

```
mi_variable <- 78
```

Es decir, del lado izquierdo del operador de asignación `<-` va el nombre de la variable y del lado derecho el valor que se desea asignarle. La asignación de un valor a una
celda de un arreglo es similar:

```
vector[7] <- 78
matriz[1, 2] <- verdadero
arreglo[2, 3, 1] <- 2.78
```

La única diferencia es que, seguido del nombre del arreglo, hay que especificar en que posición hay que almacenar el dato utilizando una lista de indices entre corchetes. Se pueden
copiar los contenidos de un arreglo a otro siempre y cuando estos tengan el mismo tamaño. El siguiente programa ilustra qué es posible y qué no:

```
variables
    entero vector_A[10], vector_B[10], matriz_A[3, 10], matriz_B[3, 2], arreglo[3, 4, 5]
inicio
    // supongamos que cada uno de los arreglos declarados ahí arriba contiene datos...

    vector_A <- vector_B // OK: se copian los datos del vector B al A

    matriz_A[2] <- vector_A // OK: se copian los datos del vector A a la tercer fila de la matriz_A

    vector_B <- matriz_A[1] // OK: se copian los datos de la primer fila de la matriz_A al vector B

    matriz_A <- matriz_B // ERROR: la 2da dimensión de las matrices no coincide

    arreglo <- matriz_A // ERROR: arreglo tiene 3 dimensiones y matriz_A tiene 2, no se puede hacer la copia
fin
```

Otra condición para que la asignación se pueda realizar es que los tipos de la variable que recibe el valor y el tipo del valor sean compatibles. Una variable de tipo real puede tomar
números con y sin decimales, pero una variable de tipo entero solo acepta números sin decimales. Una variable de tipo `logico` no puede almacenar el número 42, un valor de tipo real o entero
(según como se lo mire). Por ultimo están las cadenas. Una cadena es un vector de caracteres. Las cadenas pueden aceptar una cadena de menor longitud si y solo si esta es una cadena literal.
Por ejemplo:

```
variables
    caracter mi_cadena[10], otra_cadena[99], tercer_cadena[4]
inicio
    mi_cadena <- "hola" // OK: se esta asignando una cadena 'literal' de 4 caracteres, no hay problema.
    mi_cadena <- otra_cadena // ERROR: otra_cadena es demasiado larga
    mi_cadena <- tercer_cadena // ERROR: tercer_cadena es demasiado corta
fin
```

Entonces lo único que hace diferente a una cadena de cualquier otro vector es que se le pueden asignar cadenas literales de una vez (en lugar de tener que almacenar letra a letra). A parte de eso
las reglas son las mismas que para cualquier otro vector: los tipos del vector del lado izquierdo y derecho deben ser compatibles y los vectores deben tener el mismo tamaño.

### Estructuras de control

Hay cuatro:
* si/si no
* para...hasta...
* mientras...
* repetir...hasta...

## si/si no

Sirve para realizar condicionalmente un grupo de enunciados, tiene la siguiente forma:

```
    si (condicion) entonces
        // enunciados
    finsi
```

La condición debe ser una expresión que se reduce a un valor de tipo `logico` y los enunciados se ejecutan si esta es verdadera.

Opcionalemente puede incluir un grupo de enunciados que se ejecuta si la condición resulta ser falsa.

```
    si (condicion) entonces
        // enunciados
    sino
        // otros enunciados
    finsi
```

## para...hasta...

Sirve para repetir una serie de enunciados un numero determinado de veces. Esta controlado por un contador entero que debe ser declarado en las variables del modulo:

```
variables
    entero i
inicio
    para i <- 1 hasta 10
        escribir("hola!")
    finpara
fin
```

El programa anterior va a escribir "hola!" 10 veces. Esta estructura es segura porque, siempre y cuando no se modifique a la variable contador (`i` en el caso anterior),
el bucle va a terminar. No hay posibilidad de que se convierta en un bucle infinito.

## mientras...

Esta estructura también es repetitiva y esta controlada por una condición cualquiera. Si la condición es verdadera sus enunciados se ejecutan y si no se los saltea.
La estructura repite sus enunciados hasta que la condición se evalue a `falso`, por lo cual es importante asegurarse de que el bucle terminará eventualmente.

```
    mientras (condicion)
        ...
    finmientras
```

# repetir...hasta

Cambien es una estructura repetitiva controlada por una condición. Sus enunciados se ejecutaran siempre y cuando la condición sea falsa. Cuando la condición se vuelve verdadera
la ejecución se sale de la estructura.

```
    repetir
        ...
    hasta que (condicion)
```

## Módulos

El lenguaje también permite que el programador defina sus propios módulos. Hay dos tipos de módulos: funciones y procedimientos. La principal diferencia entre ellos es que las funciones
devuelven un valor lo que significa que pueden utilizarse como parte de una expresión. Los procedimientos, por otro lado, no retornan ningún valor directamente, aunque si lo pueden hacer
a través de parámetros tomados por referencia. En general, las funciones se utilizan para hacer cálculos que retornen un valor y los procedimientos para encapsular una serie de operaciones.
Una función se utilizaría para representar a, valga la redundancia, una función matemática, y un procedimiento se usaría para encapsular la operación de ordenar un vector de números o letras.

Los módulos siempre se escriben luego del modulo principal, es decir, luego de la palabra `fin`. Tienen la siguiente sintaxis:

```
// Esto es una funcion
tipo funcion nombre(lista de parametros)
    // variables de este modulo
inicio
    // enunciados de este modulo
    retornar ...
finfuncion

// Esto es un procedimiento
procedimiento nombre(lista de parametros)
    // variables de este modulo
inicio
    // enunciados de este modulo
    retornar ...
finprocedimiento
```

Las funciones siempre deben devolver un valor, por lo cual debe aparecer, al menos una vez, el enunciado `retornar` seguido de una expresión. Durante la ejecución, una vez que se alcanza
el enunciado `retornar` la función devuelve el valor de su expresión y la ejecución vuelve al modulo que llamó a la función.