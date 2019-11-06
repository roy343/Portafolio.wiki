**Arboles**

Es una de las estructuras de datos fundamentales utilizadas en la programación. Combina las ventajas de las listas enlazadas y los arrays (Búsqueda rápida, inserción y borrado rápido).

Un árbol esta compuestos de nodos y aristas. Los nodos se representas como círculos y las aristas como lineas.

Los nodos están compuestos de datos y referencias(aristas) a otros nodos.

Dado que los arboles son entidades matemáticas, hay mucho conocimiento teórica acerca de los arboles.

Un árbol es una especialización de un grafo.

Los arboles son pequeños al inicio y grandes al final. Como un árbol real invertido.

Hay muchos tipos de arboles:

* Arboles binarios
* Arboles heap
* AVL
* Splay
* B,B+,B*
* Arboles de expresión
* Arboles N-arios

**Aplicaciones**

Sistemas de carpetas.

Datos organizados que necesitan ser buscadas.

En bases de datos, los datos se guardan como arboles B o cualquiera de sus variantes.

Algoritmos de compresión.

Los compiladores usan arboles para representar expresiones sintácticas.

**Terminología de arboles**

Caminar: Recorrer el árbol en una secuencia de nodos, a esto se le llama path

Raíz: Nodo en la cima del árbol, solo hay una raíz

Cada nodo(excepto por la raíz) tiene exactamente una arista yendo hacia 

Cualquier nodo puede tener dos o más lineas hacia abajo.

Un nodo sin hijos se conoce como hoja

Un nodo se puede considerar como la raíz de un subarbol. Un subarbol contiene todos los descendientes del nodo.

Los nodos que tiene el mismo padre se conocen como hermanos.

EL largo de un camino es el numero de aristas en el camino. Hay un camino de longitud 0 para cada nodo hacia si mismo.

La profundidad de un nodo es la longitud del camino único de la raíz al nodo.

La raíz tiene una profundidad de 0.

La altura de un nodo el largo del camino más largo del nodo a la hoja.


**Arboles binarios**

Son arboles en el que cada nodo tiene un máximo de 2 hijos. Los cuales se les llama hijo izquierdo e hijo derecho. Si el valor del hijo izquierdo es más pequeños que el otro y el hijo derecho es más grande o igual entonces se le llama árbol de búsqueda binario.

Cuando se ocupa borrar un nodo y el nodo es una hoja simplemente se borrar el nodo. Si el nodo tiene un hijo, el padre tiene que ajustar su enlace para que su padre apunte a su hijo. En el caso de que el nodo tenga dos hijo la estrategia es sustituir los datos.

**AVL**

AVL significa Adelson-Velskii y Landis

Es un árbol de búsqueda binaria con una condición de balanceo. Esta condición es fácil de mantener asegurándose que la profundidad del árbol es O(logN), la altura de la derecha y la izquierda solo puede diferir por uno.

En AVL, la altura del árbol es el máximo nivel de un albor más uno. Un árbol nulo tiene altura cero.

Cada nodo de un árbol AVL tiene un factor de balanceo.

Insertar un nuevo nodo puede afectar la condición AVL. Si esto llegara a pasar entonces el árbol se debe restaurar usando una modificación, a esto se le llama rotación. Se sigue el mimo proceso que el árbol de búsqueda binaria. Un nuevo nodo se añade como hoja con un factor de balance 0. Se devuelve para recalcular el factor de balance. Solo los nodos en el camino de búsqueda pueden cambiar su valor.

Los árboles pueden llegar a ser des balanceados.

**Splay tree**

Es una implementación eficiente de un árbol de búsqueda binaria que toma ventaja de la locación.
* Si se accede un nodo, es probable que sea use frecuentemente.



 Cuando un nodo se busca en un árbol, el splay tree se reorganiza para mover ese elemento a la raíz del árbol.

Hay tres tipos de rotación:

* Zig o rotación simple: Se mueve el nodo hasta arriba para que quede como la raíz.
* Zig-Zag: Es el hijo derecho de un hijo izquierdo, o a la inversa.
* Zig-Zig: El nodo es el el hijo izquierdo de un hijo izquierdo.
* zag-zag: El nodo es el hijo derecho de un hijo derecho. Siempre genera un árbol mejor balanceado que el original.

Operaciones:

* Inserción: Cuando se inserta un item, se realiza un splay. El nuevo item se vuelve la raíz del árbol.
* Buscar: El ultimo nodo en sera accesado durante la búsqueda se hace splay. Si la búsqueda es exitosa, el nodo encontrado es splayed. En caso contrario el último nodo comparado es splated.
* FindMin and FindMax: realiza un splay despues de tener exito.

* Remover: Accesa al nodo a ser borrado y lo trae a la raíz. Borra el nodo dejando dos sub árboles, derecha e izquierda,

**Heap**

Anteriormente aprendimos sobre colas de prioridad. Genere-lamente una cola de prioridad se usan en listas o arrays.

Ventajas:

* Es más rápido que un array
* Es completo



**B-trees**

Hasta el momento los arboles que hemos visto se asume que todo los datos se almacenan en la memoria principal. Cuando los datos son muy grandes se pasa una parte al disco duro. 

Ahora hay encargarse con la latencia asociada al disco duro. Las estructuras de datos deben se optimizadas para reducir el tiempo
Los B-trees tienen las siguientes propiedades:


Un B-tree siempre este perfectamente balanceado

Usualmente a los nodos se les llama paginas.

El propósito de un B-tree es reducir la profundidad del árbol, reduciendo el acceso al disco

Encontrar un nodo implica:

* Separar el nodo en mitades en el mismo nivel
* Mid keys van arriaba en el camino repitiendo el proceso de inserción en el nodo precedente.


El borrado es análogo a la inserción pero un poco mas complicado. Debe asegurarse que un nodo no es muy pequeño. Hay tres casos de borrado:

2. EL nodo no es una hoja

Se borra el nodo y se remplaza por uno de los hijos.

3. 


Variaciones B-tree

B+ tree*

B* tree*

**Arboles de expresión**

Es una aplicación de arboles binarios. Es una secuencia de tokens, que siguen reglas especificas. Vea los tokens como un operador dentro de un lenguaje de programación. Cada hoja es un operando, la raíz  y nodos internos son operadores. Cada sub-árbol es una sub expresión cuya raíz es un operador. Se usa en compiladores para representar las expresiones del lenguaje ne la memoria.



