# Pilas

Son una estructura líneal que puede ser dinámica o estática, para que sea dinámica se requiere de otra estrucuta llamada lista.

Tiene la carácteristica de que el primer elemento que entra es el primer elemento que sale, como en una pila de platos, donde los vamos sacando de arriba hacia abajo.

```C++
#include <iostream>

using namespace std;

const int n = 10;

typedef struct pil{
    int tope = 0;    
    int datos[n];
    void push(int a){
        if(tope < n){
            datos[tope] = a;
            ++tope;
            cout << a << " insertado en la pila";
        }else{
            cout << "No se puede insertar " << a << " ,pila llena";
        }
        cout << endl;
    }
    void pop(){
        int a;
        if (tope == n)
            --tope;
        if(tope >= 0){
            a = datos[tope];
            --tope;
            cout << a << " eliminado de la pila";
        }else{
            cout << "No se pueden eliminar elementos, pila vacia";
        }
        cout << endl;
    }
    void llena(){
        if(tope == n)
            cout << "Pila llena";
        else
            cout << "Pila con " << tope + 1 << " elementos vacios";
        cout << endl;
    }
    void vacia(){
        if(tope < 0)
            cout << "Pila vacia";
        else
            cout << "Pila con " << tope + 1 << " elementos";
        cout << endl;
    }
}PILA;

int main(){
    PILA pila;
    for(int i = 0; i < n; i++)
        pila.push(i+1);
    pila.llena();
    for(int i = 0; i < n; i++)
        pila.pop();
    pila.vacia();
    cout << endl;
    return 0;
}

```

