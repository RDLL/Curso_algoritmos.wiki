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

## Inicialización

Al igual que otras variables los punteros tienen tipo por lo que la variable a la que apunten deben tener el mismo tipo, excepto el apuntador de tipo vacío o apuntador genérico que veremos mas adelante.

```C++
int *ptrInt;
float *ptrFloat;
double *ptrDouble;
char *ptrChar;
```
Solo hacemos uso del operador de indirección `*`, aunque sea el mismo operador que el de multiplicación, si se trabaja con punteros cambia su funcionamiento.




