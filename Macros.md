```C++
#include <iostream>

#define SUMA(a,b) (a+b)

using namespace std;

int main(){
    int a,b,r;
    a = 10;
    b = 42;
    r = SUMA(a,b);
    cout << "La suma es :" << r << endl;
    return 0;
}
```

Las macros no es mas que otra forma de definir código, la diferencia es que este se genera en preproceso y el código será reemplazado por el valor de la macro en el programa.

Por ejemplo en el programa de arriba, definimos la macro `SUMA` que recibe dos parámetros y regresa la suma entre dichos parámetros, así que cuando hagamos uso de la macro, será reemplazado por la definición de la macro.

Lo podemos ver así
```C++
r = a+b;
```
