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

|[Introducción](https://github.com/RDLL/Curso_algoritmos/wiki/Introducci%C3%B3n-al-lenguaje-Cpp)|[Funciones](https://github.com/RDLL/Curso_algoritmos/wiki/Funciones-cpp)|[Recursividad](https://github.com/RDLL/Curso_algoritmos/wiki/Recursividad-cpp)
|----|----|----|