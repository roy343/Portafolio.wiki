**Búsqueda lineal**

La búsqueda lineal consiste en buscar un valor en una lista ordenada, esto lo hace empezando a comparar por el principio de la lista y comparando cada elemento de está con el elemento a buscar hasta que lo encuentre o se termine la lista. Dado que revisa cada uno de los elementos de la lista es el algoritmo que presenta peores tiempos de ejecución.

**Búsqueda binaria**

La búsqueda binaria busca un número en una lista ordenada comparando el elemento a buscar con el elemento del medio. Si el elemento es igual devuelve la posición en la que se encuentra el elemento. En caso del que elemento sea mayor, se descartan todos los elementos del lado izquierdo y si vuelve a repetir el proceso. En el caso de que sea menor se eliminan todos los elementos del lado derecho y se vuelve a repetir el proceso. Esto se repite recursivamente hasta terminar

**Código**

public class BinarySearch {

    int[] data = {20, 14, 54,90,99};
    int size = data.length;

    public boolean search(int key){
        int low = 0;
        int high = size - 1;
        while(high >= low) {
            int middle = (low + high) / 2;
            if(data[middle] == key) {
                return true;
            }
            if(data[middle] < key) {
                low = middle + 1;
            }
            if(data[middle] > key) {
                high = middle - 1;
            }
        }
        return false;
    }

    public static void main(String[] args){
        BinarySearch bs = new BinarySearch();
        int key = 99;
        System.out.println("El número " + key + " se encuentra en el array: " + bs.search(key));
    }
}

**Hashing**

Produce valores de hash para datos. Un valor hash es un numero generado de un string de texto. El hash es más pequeño que el el texto mismo y es generado por una formula de tal forma que es extremadamente imposible que otro texto produzca es exactamente el valor hash. Es un método de búsqueda rápido.

La función básica para números es la función identidad.

Se recomienda usar números primos

Desventajas: Las colisiones son prácticamente inevitables. 
             Dos o más keys con el mismo index. 
             Uso de la función equivocada.