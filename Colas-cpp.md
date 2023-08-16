# Colas

Son una estructura líneal que puede ser dinámica o estática, para que sea dinámica se requiere de otra estructura llamada lista.

Tiene la carácteristica de que el primer elemento que entra es el primer elemento que sale (FIFO), como las colas en el supermercado.

Son muy parecidas a las pilas, solo que las operaciones se llaman `queue` y `dequeue`.

archivo main.cpp
```C++
#include <iostream>
#include "cola.hpp"
#include <cstdlib>
#include <ctime>

using namespace std;

int main(){
    srand(time(NULL)); 
    COLA col;
    float num,den;
    for(int i = 0; i < tam; i++){
        num = rand() % tam;
        den = rand() % tam;
        while(den == 0)
            den = rand() % tam;
        col.queue(num/den);
    }
    for(int i = 0; i < tam; i++)
        col.dequeue();
    cout << endl;
    return 0;
}

```

archivo cola.hpp
```C++
#ifndef COLA_HPP
#define COLA_HPP

#include <iostream>

using namespace std;

const int tam = 10;

typedef struct cola{
    int frente = 0;
    int fin = 0;
    float arr[tam];
    void queue(float dato);
    void dequeue();
    bool llena();
    bool vacia();
}COLA;

#endif
```

archivo cola.cpp
```C++
#include "cola.hpp"

void COLA::queue(float dato){
    if(llena())
        cout << "Cola llena\n";
    else{
        arr[fin] = dato;
        cout << arr[fin] << " insertado en " << fin;
        ++fin;
        cout << "\nNueva posicion: " << fin << '\n';
    }
}

void COLA::dequeue(){
    if(vacia())
        cout << "Pila vacia\n";
    else{
        int a = arr[frente];
        cout << arr[frente] << " eliminado\n";
        ++frente;
    }
}

bool COLA::llena(){
    if(fin >= tam){
        cout << "cola llena, posicion actual: " << fin << '\n';
        return true;
    }
    else{
        cout << "cola vacia, posicion actual: " << fin << '\n';
        return false;
    }
}

bool COLA::vacia(){
    if(frente == fin)
        return true;
    else 
        return false;
}

```
