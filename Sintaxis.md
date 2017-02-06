# Sintaxis
En este lenguaje todos los programas estan divididos en modulos. Los modulos son porciones de codigo que solucionan una
parte del problema que queremos resolver. Dividir un programa en modulos facilita su lectura y comprension. Todos los programas
tienen que tener un modulo principal donde inicie la ejecucion:

```
variables
    // aca se declaran las variables
inicio
    // aca se escriben los enunciados del modulo
fin
```

El encabezado del modulo principal es, simplemente, la palabra `variables`. La declaracion de variables es sencilla, solo hay que escribir
un tipo de datos, el nombre de la variable, y, si la variable es un arreglo, sus dimensiones. Los tipos de datos son: entero, real, logico,
y caracter. Los primeros dos representan numeros sin y con decimales, respectivamente, el tipo logico representa a los valores `verdadero` y 
`falso`, y el tipo caracter representa a un caracter cualquiera. En una sola linea se puede declarar cualquier cantidad de variables e inclusive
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

* Asignacion
* Llamada
* Estructura de control

### Como llamar a un modulo

Para llamar a un modulo solo basta con escribir su nombre y los argumentos que hay que pasarle entre parentesis y separados por comas:

```
escribir("hola", "mundo")
leer(nombre, edad)
```

`escribir` y `leer` son dos modulos especiales provistos por el lenguaje. Son especiales en el sentido de que sus nombres estan reservados (no pueden usarse
como nombres de variable o modulo). `escribir` toma una cantidad indefinida de valores o invocaciones de variable como argumentos y muestra sus valores en pantalla.
`leer` toma una cantidad indefinida de nombres de variable como argumento, luego pide que el usuario ingrese un dato por cada variable y lo guarda en ella.

### Asignacion

Se asigna un valor a una variable de la siguiente manera:

```
mi_variable <- 78
```

Es decir, del lado izquierdo del operador de asignacion `<-` va el nombre de la variable y del lado derecho el valor que se desea asignarle. La asignacion de un valor a una
celda de un arreglo es similar:

```
vector[7] <- 78
matriz[1, 2] <- verdadero
arreglo[2, 3, 1] <- 2.78
```

La unica diferencia es que, seguido del nombre del arreglo, hay que especificar en que posicion hay que almacenar el dato utilizando una lista de indices entre corchetes. Se pueden
copiar los contenidos de un arreglo a otro siempre y cuando estos tengan el mismo tamaño. El siguiente programa ilustra qué es posible y qué no:

```
variables
    entero vector_A[10], vector_B[10], matriz_A[3, 10], matriz_B[3, 2], arreglo[3, 4, 5]
inicio
    // supongamos que cada uno de los arreglos declarados ahí arriba contiene datos...

    vector_A <- vector_B // OK: se copian los datos del vector B al A

    matriz_A[2] <- vector_A // OK: se copian los datos del vector A a la tercer fila de la matriz_A

    vector_B <- matriz_A[1] // OK: se copian los datos de la primer fila de la matriz_A al vector B

    matriz_A <- matriz_B // ERROR: la 2 dimension de las matrices no coincide

    arreglo <- matriz_A // ERROR: arreglo tiene 3 dimensiones y matriz_A tiene 2, no se puede hacer la copia
fin
```

Otra condicion para que la asignacion se pueda realizar es que los tipos de la variable que recibe el valor y el tipo del valor sean compatibles. Una variable de tipo real puede tomar
numeros con y sin decimales, pero una variable de tipo entero solo acepta numeros sin decimales. Una variable de tipo logico no puede almacenar el numero 42, un valor de tipo real o entero
(segun como se lo mire). Por ultimo estan las cadenas. Una cadena es un vector de caracteres. Las cadenas pueden aceptar una cadena de menor longitud si y solo si esta es una cadena literal.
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

Entonces lo unico que hace diferente a una cadena de cualquier otro vector es que se le pueden asignar cadenas literales de una vez (en lugar de tener que almacenar letra a letra). A parte de eso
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

La condicion debe ser una expresion que se reduce a un valor de tipo logico y los enunciados se ejecutan si esta es verdadera.

Opcionalemente puede incluir un grupo de enunciados que se ejecuta si la condicion resulta ser falsa.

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

Esta estructura tambien es repetitiva y esta controlada por una condicion cualquiera. Si la condicion es verdadera sus enunciados se ejecutan y si no se los saltea.
La estructura repite sus enunciados hasta que la condicion se evalue a `falso`, por lo cual es importante asegurarse de que el bucle terminará eventualmente.

```
    mientras (condicion)
        ...
    finmientras
```

# repetir...hasta

Tambien es una estructura repetitiva controlada por una condicion. Sus enunciados se ejecutaran siempre y cuando la condicion sea falsa. Cuando la condicion se vuelve verdadera
la ejecucion se sale de la estructura.

```
    repetir
        ...
    hasta que (condicion)
```

## Modulos

El lenguaje tambien permite que el programador defina sus propios modulos. Hay dos tipos de modulos: funciones y procedimientos. La principal diferencia entre ellos es que las funciones
devuelven un valor lo que significa que pueden utilizarse como parte de una expresion. Los procedimientos, por otro lado, no retornan ningun valor directamente, aunque si lo pueden hacer
a traves de parametros tomados por referencia. En general, las funciones se utilizan para hacer calculos que retornen un valor y los procedimientos para encapsular una serie de operaciones.
Una funcion se utilizaria para representar a, valga la redundancia, una funcion matematica, y un procedimiento se usaria para encapsular la operacion de ornar un vector de numeros o letras.

Los modulos siempre se escriben luego del modulo principal, es decir, luego de la palabra `fin`. Tienen la siguiente sintaxis:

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

Las funciones siempre deben devolver un valor, por lo cual debe aparecer, al menos una vez, el enunciado `retornar` seguido de una expresion. Durante la ejecucion, una vez que se alcanza
el enunciado `retornar` la funcion devuelve el valor de su expresion y la ejecucion vuelve al modulo que llamó a la funcion.