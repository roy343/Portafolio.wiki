**Datos abstractos (ADTs)**
 Los datos abstractos son un conjunto de objetos juntos a un conjunto de operaciones. Son abstracciones matemáticas, en su definición no se incluye ninguna forma de implementar operaciones.

Entre los datos abstractos se tienen:
* Integers
* Reals
* Booleans


**Arrays**

Los arrays son estructuras de datos que tienen un tamaño fijo por lo cual son muy limitados, si se quisiera aumentar su tamaño primero seria necesario crear un array más grande y pasar los datos de array original. Los datos de una array están juntos secuencial dentro de la memoria, por lo cual si se quisiera insertar un dato en medio seria necesario mover todo el array.

**Matriz**

Una matriz es simplemente un array de dos dimensiones o array de arrays. Esto quiere decir que se tiene un array cuyos componentes son otros arrays.

**Lista enlazada**

Es una estructura de datos donde cada elemento (al cual se le dice nodo) es un objeto independiente y que no tiene que estar adyacente a los demás nodos de la lista.Para enlazar los nodos, cada nodo contiene datos que referencia a otro nodo, el cual seria el siguiente nodo en la lista. El ultimo nodo siempre apunta a null, así se sabe que ya se termino de recorrer la lista. Las listas enlazadas solo se pueden recorren en una dirección.

**Lista doblemente enlazada**

Las listas doblemente enlazadas son en esencia una lista enlazada, pero, con un puntero que apunta al nodo anterior. Esto permite que la lista se pueda recorrer en ambas direcciones por lo cual es más eficiente a la hora de buscar un dato. Sin embargo, dado que el nodo tiene dos enlaces, es más complicado borrarlo.

**Listas circulares**

Es como una lista enlazada normal pero el ultimo nodo no apunta a null, si no que, este apunta al primer elemento de la lista, por lo cual cada nodo siempre le esta apuntando a otro nodo. Es posible combinar este tipo e listas con listas doblemente enlazadas. Este tipo de estructuras de datos es útil cuando se necesita accesar ambos lados de la lista.

**Pilas**

En una pila solo se puede acceder a un dato al mismo tiempo, el cual es le ultimo en ser agregado. Para poder acceder a un elemento es necesario eliminar todos los elementos antes que este.

Tiene 3 métodos principales:

* Pop: Remueve el elemento de la punta de la pila, o el ultimo en ser agregado.
* Push: Agrega un elemento a la punta.
* Peek: Obtiene los datos del elemento en la punta sin eliminarlo.

**Colas**

En las colas, a diferencia de las pilas, solo se puede accesar al primer elemento de la cola, el cual es el primer elemento en ser agregado. Para que poder llegar a un elemento de la cola primero es necesario elimiar todos los elementos antes que el.

Enqueue: Agrega un elemento al final de la cola
Dequeue: Remueve le primer elemento de la cola
Peek: Obtiene los datos del primer elemento de la cola sin eliminarlo

