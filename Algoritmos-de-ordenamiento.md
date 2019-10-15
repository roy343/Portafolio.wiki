**Selection sort**

El selecting sort resulta ser bastante natural de comprender ya que es una forma en que las personas ordenan la cosas.

* Primero se toma el elemento más pequeños de la lista y se envía a la primera posición de la lista.
* Luego se toma el siguiente elemento más pequeño y se envía a la siguiente posición de la lista.
* Siguiendo estos pasos se continua ordenando hasta que se finaliza el algoritmo.

**Bubble Sort**

En el bubble sort se toman dos elementos al mismo tiempo y se comparan para ver cual es mayor.

* Se empieza del lado izquierdo de la lista en las posiciones 1 y 0.
* Luego se comparan ambos números y si el que esta a la izquierda es mayor, se intercambian los valores, en caso contrario 
  no hace nada. 
* Ambos indices se mueven una posición a la derecha y vuelve a comparara.
* Continua aplicando los pasos anteriores hasta llegar al final de la lista.
* Vuelve a empezar desde el principio de la lista realizando comparaciones.
* Se recorrerá la lista las veces que sea necesarias hasta que la lista este totalmente ordenada.

**Insertion Sort**

El insertion sort es un algoritmo que también resulta muy natural ya que también es una forma en que las personas ordenan las cosas.

* Se empieza recorriendo la lista verificando que los elementos estén en su lugar de acuerdo a su valor.
* Si detecta que un valor esta fuera de lugar envía el elemento a la posición a la que debe de estar directamente en relación a los elementos que ya reviso.
* Cuando se llegue al final de la lista, está ya estará ordenada.

**Shell Sort**

El shell Sort se puede ver como una versión mejorada del insertion sort, esto debido a que compara los los elementos a una cierta distancia en vez de entre los elementos adyacentes entre si.

* Primero se define la distancia que va a haber entre los elementos a comparar, esto generalmente se hace calculando el largo de la lista entre dos, el resultado sera la distancia que hay entre los elementos a comparar.
* Luego compara el primer grupo de elementos y si el que esta a la derecha es menor, se realizara un cambio, en caso contrario no se hace nada.
* Luego continua con los demás grupos hasta llegar al final de la lista. 
* Por último, se vuelve a revisar toda la lista, esto lo hará que la lista este ordenada.

**Merge Sort**

En el merge sort se basa en el "Divide y vencerás" ya que, se toma la lista y se divide en listas más pequeñas que se logran acomodar más rapido.

* Primero se toma la lista y se divide a la mitad en dos listas más pequeñas.
* Luego se vuelve a aplicar el algoritmo a cada sublista recursivamente para ordenarlas.
* Cuando todas las sublistas estén ordenadas se concatenan y se crea una nueva lista ordenada.

**Quick Sort**


**Radix Sort**

