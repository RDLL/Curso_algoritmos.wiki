```C++
#include <iostream>

using namespace std;

int main() {
    int b = 10;
    int c = 100;
    auto f = [&](int& a) -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f(a) << '\n';
    cout << b << '\n';
    cout << c << '\n';
    return 0;
}
```

Son pequeños fragmentos de código que se definen justo en la ubicación donde se invocan o se pasa como argumento de una función.

## Síntaxis

```C++
[cláusula](parámetros) especificador requerimientos -> retorno {cuerpo}
```

### Cláusula
Nos indica como se va a capturar el scope, por referencia `&` o por valor `=` o sin acceso `[]`, así como si se capturara todo o solo lo que se especifique.

```C++
    int b = 10;
    int c = 100;
auto f = [&](int& a) -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f(a) << '\n';
```

Aquí se captura todo el scope, por lo que la función puede tener acceso tanto a `a` como `b`, si lo definieramos de la siguiente manera, tendríamos un error al compilar ya que `c` no fue capturada.

```C++
    int b = 10;
    int c = 100;
auto f = [&b](int& a) -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f(a) << '\n';
```

De igual manera si no definimos nada, también nos marcara un error al compilar, porque no se captura nada del scope.

```C++
    int b = 10;
    int c = 100;
auto f = [](int& a) -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f(a) << '\n';
```

En el caso de mandar todo por valor, también tendríamos un error de compilación ya que `b` y `c`, son variables de solo lectura.
```C++
    int b = 10;
    int c = 100;
auto f = [=](int& a) -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f(a) << '\n';
```

### Parámetros

Al igual que cualquier función también tiene sus parámetros, recordar que el scope es todo lo que se encuentra antes de la declaración de la función, por lo que si hay algo que se encuentre fuera del scope y quisieramos usarlo, lo tendríamos que mandar como parámetro.

Por ejemplo si no ponemos `a` como parámetro tendremos un error de compilación tanto si la mandamos como si no la mandamos.

```C++
    int b = 10;
    int c = 100;
    auto f = []() -> int {
        b += 1;
        c +=1;
        return a + b + c;
    };
    int a = 10;
    cout << f() << '\n';
```

### Especificador



|[Introducción](https://github.com/RDLL/Curso_algoritmos/wiki/Introducci%C3%B3n-al-lenguaje-Cpp)|[Funciones](https://github.com/RDLL/Curso_algoritmos/wiki/Funciones-cpp)|[Recursividad](https://github.com/RDLL/Curso_algoritmos/wiki/Recursividad-cpp)
|----|----|----|