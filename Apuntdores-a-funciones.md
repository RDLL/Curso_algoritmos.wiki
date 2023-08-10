# Apuntadores a funciones

```C++
#include <iostream>

using namespace std;

void hola();

// Lo que esta en comentarios es otra forma

int main(){
    void (*ptr)(void) = hola; //void (*ptr)(void)
    //ptr = hola;
    ptr(); 
    return 0;
}

void hola(){
    cout << "Hola mundo" << endl;
}
```

Otra ventaja importante de los punteros es que pueden apuntar a funciones, por lo que en vez de llamar a una función podemos llamar a un puntero en vez de a la función, tal vez sea mas fácil llamar directamente a la función, sin embargo cuando dependemos de un resultado para llamar a una función, podemos utilizar punteros.

Aunque parezca complicado es más sencillo de lo que parece.

Veamos la sintáxis

```C++
tipo de función (*apuntador)(parámetros) = nombre de la función
```

**La sintáxis cambia según los datos que se trabajen**

### Puntero a función sin parámetros

```C++
void (*fptr)(); // Apuntador a funcion que devuelve void
int (*fptr)(); // Apuntador a funcion que devuelve int 
float (*fptr)(); // Apuntador a funcion que devuelve float 
double (*fptr)(); // Apuntador a funcion que devuelve double 
char (*fptr)(); // Apuntador a funcion que devuelve char 
bool (*fptr)(); // Apuntador a funcion que devuelve bool 
```

### Puntero a función con parámetros

```C++
void (*fptr)(float,int); // Apuntador a funcion que devuelve void
void (*fptr)(float,int); // Apuntador a funcion que devuelve int 
int (*fptr)(double,int,char); // Apuntador a funcion de tipo int 
float (*fptr)(double); // Apuntador a funcion que devuelve float
double (*fptr)(char); // Apuntador a funcion que devuelve double 
char (*fptr)(bool,int); // Apuntador a funcion que devuelve char 
bool (*fptr)(float); // Apuntador a funcion que devuelve bool 
```

**No importa la cantidad de parámetros, pero al invocar al puntero, deben ir en el orden definido**

### Puntero a función que devuelve un apuntador

```C++
void* (*fptr)(float,int); // Apuntador a funcion que devuelve un apuntador a void
int* (*fptr)(double,int,char); // Apuntador a funcion que devuelve un apuntador a int
float* (*fptr)(); // Apuntador a funcion que devuelve un apuntador a float 
double* (*fptr)(char); // Apuntador a funcion que devuelve un apuntador a double
char* (*fptr)(bool,int); // Apuntador a funcion que devuelve un apuntador a char
bool* (*fptr)(float); // Apuntador a funcion que devuelve un apuntador a bool
```

### Puntero a función que devuelve un apuntador a constante

```C++
void const* (*fptr)(float &,int); // Apuntador a funcion que devuelve un apuntador a void constante
int const* (*fptr)(double &,int,char); // Apuntador a funcion que devuelve un apuntador a int constante
float const* (*fptr)(); // Apuntador a funcion que devuelve un apuntador a float constante
double const* (*fptr)(char); // Apuntador a funcion que devuelve un apuntador a double constante
char const* (*fptr)(bool,int); // Apuntador a funcion que devuelve un apuntador a char constante
bool const* (*fptr)(float &); // Apuntador a funcion que devuelve un apuntador a bool constante
```

**Los parámetros también pueden ser referenciados**

### Puntero a función que devuelve un puntero a función

```C++
void (*(*fptr)(char))(int); // Apuntador a funcion que recibe char y devuelve un puntero a funcion que recibe int y devuelve void
int (*(*fptr)(float))(double); // Apuntador a funcion que recibe float y devuelve un puntero a funcion que recibe double y devuelve int
float (*(*fptr)(int))(int); // Apuntador a funcion que recibe int y devuelve un puntero a funcion que recibe int y devuelve float
double (*(*fptr)(char))(bool); // Apuntador a funcion que recibe char y devuelve un puntero a funcion que recibe bool y devuelve double
char (*(*fptr)(float,int))(double,bool); // Apuntador a funcion que recibe float e int y devuelve un puntero a funcion que recibe double y bool y devuelve char
bool (*(*fptr)(char))(int); // Apuntador a funcion que recibe char y devuelve un puntero a funcion que recibe int y devuelve bool
```

### Puntero a función que devuelve un puntero a arreglo de apuntadores

```C++
void *(*(*fptr)(int))[5]; //Apuntador a funcion que recibe int y devuelve un puntero a un arreglo de 5 punteros a void
int *(*(*fptr)(char))[7]; // Apuntador a funcion que recibe char y devuelve un puntero a un arreglo de 7 punteros a int
float *(*(*fptr)(float, char))[2]; // Apuntador a funcion que recibe float y char, y devuelve un puntero a un arreglo de 2 punteros a float
double *(*(*fptr)())[4]; // Apuntador a funcion que no recibe parámetros y devuelve un puntero a un arreglo de 4 punteros a double
char *(*(*fptr)(float))[10]; // Apuntador a funcion que recibe float y devuelve un puntero a un arreglo de 10 punteros a char
bool *(*(*fptr)(double))[5]; // Apuntador a funcion que recibe double y devuelve un puntero a un arreglo de 5 punteros a bool
```
