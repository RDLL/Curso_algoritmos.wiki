# Estructuras de datos

```C++
#include <iostream>

using namespace std;

typedef struct coor{
    int x,y;
}COORD;

int main(){
    COORD Z;
    Z.x = 2;
    Z.y = 3;
    cout << "Coordenada x: " << Z.x;
    cout << "Coordenada y: " << Z.y;
    return 0;
}
```

Una estructura de datos es una agrupación de datos y/o funciones que nos ayudan a representar algunas cosas simples del mundo real, como por ejemplo el nombre de una persona o las coordenadas de un punto en el plano cartesiano.

Si lo vemos de otra manera son datos compuestos que hacen un dato grande, tomando de ejemplo el nombre de una persona, esta compuesto, por el nombre, apellido paterno y apellido materno.

|[Introducción][intro]|[Pilas][pl]|[Colas][cl]|[Listas][lt]|[Arboles][ar]|[Objetos][poo]|
|----|----|----|----|----|----|

[intro]: https://github.com/RDLL/Curso_algoritmos/wiki/Introducci%C3%B3n-al-lenguaje-Cpp
[pl]: https://github.com/RDLL/Curso_algoritmos/wiki/Apuntadores-a-funciones
[cl]: https://github.com/RDLL/Curso_algoritmos/wiki/Arreglos-de-apuntadores
[lt]: https://github.com/RDLL/Curso_algoritmos/wiki/Apuntadores
[ar]: https://github.com/RDLL/Curso_algoritmos/wiki/Apuntadores
[poo]: https://github.com/RDLL/Curso_algoritmos/wiki/Apuntadores