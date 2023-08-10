# Introducción al lenguaje C++

```C++
//Llamada a librería
#include <iostream>

//Función principal
int main(){
    std::cout << "¡Hola Mundo!" << std::endl;
    return 0; 
}

//Esto es un comentario
```

El códgio anterior es el ejemplo más sencillo de programación, nos imprimirá en la terminal el mensaje `¡Hola Mundo!`.

## Llamadas a biblioteca

```C++
#include <iostream>
```
En esta parte usamos la instrucción del preprocesador `#include` que nos sirve para incluir o añadir un archivo a nuestro código.

Seguido de esto tenemos la cabecera a incluir, que es `<iostream>`, esta cabecera nos ayuda para poder hacer uso de los flujos de entrada y salida. 

Existen dos maneras de incluir bibliotecas en C++, con `<>` y `""`, con el primero se busca en los directorios o entornos ya definidos por `INCLUDE` y la otra busca en el directorio en el que se esta trabajando

## Funcion main

```C++
int main(){
    ...
    ...
    return 0;
}
```
Es la función principal y base de nuestro programa, desde aquí se declararan las variables y se harán las llamadas a otras funciones.

En resumidas cuentas, una función es una porción de código para realizar una acción especifica.

Se declara como tipo `int`, que es un tipo de dato númerico entero, se recomienda siempre definir la función principal como entero ya que por cuestiones del manejo de errores de la consola podremos saber si el programa tuvo algún problema.

`return 0;` manda un 0 a la terminal para indicar que el programa termino sin errores, siempre es necesario incluirlo para el manejo de errores de la terminal.

## Flujos

En C++ la entrada y salida de datos se ven como un flujo de datos, en términos sencillos es una secuencia lineal de bytes. Una de las ventajas o desventaja tal vez, es que los bytes de entrada pueden venir no solo del teclado sino también de algún fichero o un dispostivo de almacenamiento. De igual manera los flujos de salida pueden ir hacia cualquier dispositivo de salida, como la pantalla, una impresora, un fichero, u otro programa.
```C++
std::cout << "¡Hola Mundo!" << std::endl;
```

Aquí estamos llamando al objeto `std::cout` que representa al flujo estándar de salida, seguido del operador de inserción `<<` que inserta la frase `¡Hola Mundo!` al flujo de salida, seguido de la función `std::endl`, cabe mencionar que la función `std::endl` borra el flujo de salida, lo podemos ver como si de borrar un pizarrón se tratara.

## Espacio de nombres

Un espacio de nombres es un conjunto de funciones, clases o estructuras que están dentro de un nombre. Es algo parecido a tener categorías.
Entonces `std` es un espacio de nombre que contiene funciones, objetos y estructuras de entrada y salida.
Podemos hacer uso del espacio de nombre con la palabra reservada `using` para evitar estar declarandola a cada rato sin embargo si usamos muchas bibliotecas debemos tener cuidado que las bibliotecas no tengan espacios de nombre iguales.

## Operador de resolución de ámbito

El operador `::` nos ayuda a acceder al objeto `cout` del espacio de nombre, de ahí el nombre de este operador.

Si hacemos uso del espacio de nombre, el código quedaría así:

```C++
#include <iostream>

using namespace std;

int main(){
    cout << "¡Hola Mundo!" << endl;
    return 0; 
}
```

Y se ve un poco más entendible

## Comentarios

Los comentarios son una forma de decir que es lo que hace nuestro código o de ignorar partes del código que no funcionan o que simplemente no queremos, existen dos tipos de comentarios, los simples o de una sola línea y los multilínea o extensos.
Los comentarios son ignorados por el compilador, es por esto que son útiles para el próposito anteriormente mencionado.

Para definir un comentario simple se utiliza `//`, es útil cuando no hay mucho que explicar o para comentar una línea de código que no sirva o no nos guste.

Para comentarios extensos se utiliza `/*` para abrir el comentario y `*/` para cerrar el comentario, todo lo que esté encerrado dentro de esto se tomara como un comentario, se pueden utilizar para incluir una breve introducción de lo que hace el código o por quien fue creado o para explicar un poco más detalle partes del código.

|[Home](https://github.com/RDLL/Curso_algoritmos/wiki)|[Variables](https://github.com/RDLL/Curso_algoritmos/wiki/Variables-cpp)|[Operaciones](https://github.com/RDLL/Curso_algoritmos/wiki/Operaciones-cpp)|[Condicionales](https://github.com/RDLL/Curso_algoritmos/wiki/Condicionales-cpp)|[Ciclos](https://github.com/RDLL/Curso_algoritmos/wiki/Ciclos-cpp)|
|----|----|----|----|----|