```C++
#include <iostream>

using namespace std;

int main(){
    int a;
    int *ptr=&a;
    cout << "El valor de a es: " << a << '\n';
    cout << "Su direccion es: " ptr << endl;
    return 0;
}
```

Los apuntadores son una variable especial que apuntan a otras variables, es decir guardan direcciones de memoria, y es una de las herramientas mas útiles a la hora de hacer programas, ya que nos permiten manejar memoria dinámica aunque eso también tiene sus riesgos, ya que sin querer podrías acceder a espacios de memoria del sistema, aunque C++ tiene una medida de protección contra esto.

## Declaración

Al igual que otras variables los punteros tienen tipo por lo que la variable a la que apunten deben tener el mismo tipo, excepto el apuntador de tipo vacío o apuntador genérico que veremos mas adelante.

```C++
int *ptrInt;
float *ptrFloat;
double *ptrDouble;
char *ptrChar;
```

Solo hacemos uso del operador de indirección `*`, aunque sea el mismo operador que el de multiplicación, si se trabaja con punteros cambia su funcionamiento.

## Inicializar

```C++
int a;
float b;
double c;
char d;
int *ptrInt = &a;
float *ptrFloat = &b;
double *ptrDouble = &c;
char *ptrChar = &d;
```

Para inicializar un puntero, simplemente usamos el operador de dirección `&` delante de la variable a la que queremos que apunte.

## Aritmética de apuntadores

Como con otras variables en los apuntadores es posible hacer las operaciones de suma y resta, sin embargo en realidad lo que hace es cambiar la dirección de memoria, ya sea a una posición mas grande o más chica según la operación que se realice.