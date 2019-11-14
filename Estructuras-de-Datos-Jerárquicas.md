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

**Código**

public class BinaryTree<T extends Comparable<? super T>> {

    private BinaryNode<T> root;

    public BinaryTree() {
        this.root = null;
    }

    public boolean isEmpty() {
        return this.root == null;
    }

    public boolean contains(T element) {
        return this.contains(element, this.root);
    }

    private boolean contains(T element, BinaryNode<T> BNode) {
        if (BNode == null) {
            return false;
        } else {
            int compareResult = element.compareTo(BNode.element);

            if (compareResult < 0)
                return contains(element, BNode.left);
            else if (compareResult > 0)
                return contains(element, BNode.right);
            else
                return true;
        }
    }

    private BinaryNode<T> findMin(BinaryNode<T> BNode) {
        if (BNode == null)
            return null;
        else if (BNode.left == null)
            return BNode;
        else
            return findMin(BNode.left);
    }
    private BinaryNode<T> findMax(BinaryNode<T> BNode) {
        if (BNode!= null)
            while (BNode.right != null) {
                BNode = BNode.right;
            }
        return BNode;
    }

    public void insert(T element) {
        this.root = this.insert(element, this.root);
    }

    public BinaryNode<T> insert(T element, BinaryNode<T> current) {
        if (current == null)
            return new BinaryNode<T>(element, null, null);

        int compareResult = element.compareTo(current.element);

        if (compareResult < 0)
            current.left = this.insert(element, current.left);
        else if (compareResult > 0)
            current.right = this.insert(element, current.right);

        return current;
    }

    public void remove(T element) {
        this.root = this.remove(element, this.root);
    }

    public BinaryNode<T> remove(T element, BinaryNode<T> BNode) {
        if (BNode == null)
            return BNode;

        int compareResult = element.compareTo(BNode.element);

        if (compareResult < 0)
            BNode.left= remove(element, BNode.left);
        else if (compareResult > 0)
            BNode.right = remove(element, BNode.right);
        else if (BNode.left != null && BNode.right != null){
            BNode.element = findMin(BNode.right).element;
            BNode.right = remove(BNode.element, BNode.right);
        } else {
            BNode = BNode.left != null ? BNode.left : BNode.right;
        }
        return BNode;
    }

**AVL**

AVL significa Adelson-Velskii y Landis

Es un árbol de búsqueda binaria con una condición de balanceo. Esta condición es fácil de mantener asegurándose que la profundidad del árbol es O(logN), la altura de la derecha y la izquierda solo puede diferir por uno.

En AVL, la altura del árbol es el máximo nivel de un albor más uno. Un árbol nulo tiene altura cero.

Cada nodo de un árbol AVL tiene un factor de balanceo.

Insertar un nuevo nodo puede afectar la condición AVL. Si esto llegara a pasar entonces el árbol se debe restaurar usando una modificación, a esto se le llama rotación. Se sigue el mimo proceso que el árbol de búsqueda binaria. Un nuevo nodo se añade como hoja con un factor de balance 0. Se devuelve para recalcular el factor de balance. Solo los nodos en el camino de búsqueda pueden cambiar su valor.

Los árboles pueden llegar a ser des balanceados.

**Código**

public class AVLTree {

    AVLNode root = null;

    public int height(AVLNode node) {
        if (node == null)
            return 0;

        return node.getHeight();
    }

    public int max(int a, int b) {
        return (a > b) ? a : b;
    }

    public AVLNode rightRotate(AVLNode y) {
        AVLNode x = y.getLeft();
        AVLNode T2 = x.getRight();

        x.setRight(y);
        y.setLeft(T2);


        y.setHeight(max(height(y.getLeft()), height(y.getRight())) + 1);
        x.setHeight(max(height(x.getLeft()), height(x.getRight())) + 1);

        // Return new root
        return x;
    }


    public AVLNode leftRotate(AVLNode x) {
        AVLNode y = x.getRight();
        AVLNode T2 = y.getLeft();
        // Perform rotation
        y.setLeft(x);
        x.setRight(T2);


        x.setHeight(max(height(x.getLeft()), height(x.getRight())) + 1);
        y.setHeight(max(height(y.getLeft()), height(y.getRight())) + 1);


        return y;
    }

    public int getBalance(AVLNode node) {
        if (node == null)
            return 0;

        return height(node.getLeft()) - height(node.getRight());
    }

    public AVLNode insert(AVLNode node, int key) {

        /* 1. Perform the normal BST insertion */
        if (node == null)
            return (new AVLNode(key));

        if (key < node.getKey())
            node.setLeft(insert(node.getLeft(), key));
        else if (key > node.getKey())
            node.setRight(insert(node.getRight(), key));
        else // Duplicate keys not allowed
            return node;


        node.setHeight(1 + max(height(node.getLeft()), height(node.getRight())));

        int balance = getBalance(node);


        if (balance > 1 && key < node.getLeft().getKey())
            return rightRotate(node);


        if (balance < -1 && key > node.getRight().getKey())
            return leftRotate(node);


        if (balance > 1 && key > node.getLeft().getKey()) {
            node.setLeft(leftRotate(node.getLeft()));
            return rightRotate(node);
        }


        if (balance < -1 && key < node.getRight().getKey()) {
            node.setRight(rightRotate(node.getRight()));
            return leftRotate(node);
        }

        /* return the (unchanged) BNode pointer */
        return node;
    }


    void preOrder(AVLNode node) {
        if (node != null) {
            System.out.print(node.getKey() + " ");
            preOrder(node.getLeft());
            preOrder(node.getRight());
        }
    }

    public static void main(String[] args) {
        AVLTree tree = new AVLTree();

 
        tree.root = tree.insert(tree.root, 5);
        tree.root = tree.insert(tree.root, 3);
        tree.root = tree.insert(tree.root, 4);


        System.out.println("Preorder traversal" + " of constructed tree is : ");
        tree.preOrder(tree.root);
    }
}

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

1. El nodo es una hoja

Se borra el nodo del nodo raíz.

2. EL nodo no es una hoja

Se borra el nodo y se remplaza por uno de los hijos.

3. 


Variaciones B-tree

B+ tree*

B* tree*

**Código**

public final class BTree<E extends Comparable<? super E>>
        extends AbstractSet<E> implements SortedSet<E> {



    private BNode<E> root;  // Not null
    private int size;  // Non-negative

    private final int minKeys;  // At least 1, equal to degree-1
    private final int maxKeys;  // At least 3, odd number, equal to minKeys*2+1




    public BTree(int degree) {
        if (degree < 2)
            throw new IllegalArgumentException("Degree must be at least 2");
        if (degree * 2L > Integer.MAX_VALUE)  // In other words, need maxChildren <= INT_MAX
            throw new IllegalArgumentException("Degree too large");
        minKeys = degree - 1;
        maxKeys = degree * 2 - 1;
        clear();
    }


    public BTree(int degree, Collection<E> coll) {
        this(degree);
        addAll(coll);
    }


    public int size() {
        return size;
    }

    public void clear() {
        root = new BNode<>(maxKeys, true);
        size = 0;
    }

    public boolean contains(Object obj) {
        Objects.requireNonNull(obj);
        @SuppressWarnings("unchecked")
        E key = (E)obj;


        BNode<E> node = root;
        while (true) {
            int index = node.search(key);
            if (index >= 0)
                return true;
            else if (node.isLeaf())
                return false;
            else  // Internal node
                node = node.children[~index];
        }
    }

    public boolean add(E obj) {
        Objects.requireNonNull(obj);

        if (root.numKeys == maxKeys) {
            BNode<E> child = root;
            root = new BNode<>(maxKeys, false);  
            root.children[0] = child;
            root.splitChild(0);
        }


        BNode<E> node = root;
        while (true) {
            // Search for index in current node
            assert node.numKeys < maxKeys;
            assert node == root || node.numKeys >= minKeys;
            int index = node.search(obj);
            if (index >= 0)
                return false; 
            index = ~index;
            assert index >= 0;

            if (node.isLeaf()) { 
                if (size == Integer.MAX_VALUE)
                    throw new IllegalStateException("Maximum size reached");
                node.insertKeyAndChild(index, obj, -1, null);
                size++;
                return true;

            } else {
                BNode<E> child = node.children[index];
                if (child.numKeys == maxKeys) { 
                    node.splitChild(index);
                    int cmp = obj.compareTo(node.keys[index]);
                    if (cmp == 0)
                        return false; 
                    else if (cmp > 0)
                        child = node.children[index + 1];
                }
                node = child;
            }
        }
    }

    public boolean remove(Object obj) {
        Objects.requireNonNull(obj);
        @SuppressWarnings("unchecked")
        E key = (E)obj;

        int index = root.search(key);
        BNode<E> node = root;
        while (true) {
            assert node.numKeys <= maxKeys;
            assert node == root || node.numKeys > minKeys;
            if (node.isLeaf()) {
                if (index >= 0) {  // Simple removal from leaf
                    node.removeKeyAndChild(index, -1);
                    assert size > 0;
                    size--;
                    return true;
                } else
                    return false;

            } else {  // Internal node
                if (index >= 0) {  // Key is stored at current node
                    BNode<E> left  = node.children[index + 0];
                    BNode<E> right = node.children[index + 1];
                    assert left != null && right != null;
                    if (left.numKeys > minKeys) { 
                        node.keys[index] = left.removeMax();
                        assert size > 0;
                        size--;
                        return true;
                    } else if (right.numKeys > minKeys) { 
                        node.keys[index] = right.removeMin();
                        assert size > 0;
                        size--;
                        return true;
                    } else {  // Merge key and right node into left node, then recurse
                        node.mergeChildren(index);
                        if (node == root && root.numKeys == 0) {
                            root = root.children[0]; 
                            assert root != null;
                        }
                        node = left;
                        index = minKeys;  
                    }

                } else {  
                    BNode<E> child = node.ensureChildRemove(~index);
                    if (node == root && root.numKeys == 0) {
                        root = root.children[0];  // Decrement tree height
                        assert root != null;
                    }
                    node = child;
                    index = node.search(key);
                }
            }
        }
    }

    public E first() {
        if (size == 0)
            throw new NoSuchElementException();
        BNode<E> node = root;
        while (!node.isLeaf())
            node = node.children[0];
        return node.keys[0];
    }

    public E last() {
        if (size == 0)
            throw new NoSuchElementException();
        BNode<E> node = root;
        while (!node.isLeaf())
            node = node.children[node.numKeys];
        return node.keys[node.numKeys - 1];
    }

    public Iterator<E> iterator() {
        return new Iter();
    }

    public Comparator<? super E> comparator() {
        return new Comparator<E>() {  // Natural ordering
            public int compare(E x, E y) {
                return x.compareTo(y);
            }
        };
    }

    public SortedSet<E> subSet(E fromElement, E toElement) {
        throw new UnsupportedOperationException();
    }

    public SortedSet<E> headSet(E toElement) {
        throw new UnsupportedOperationException();
    }

    public SortedSet<E> tailSet(E fromElement) {
        throw new UnsupportedOperationException();
    }
   public void checkStructure() {
        // Check size and root node properties
        if (root == null || size < 0 || size > maxKeys && root.isLeaf()
                || size <= minKeys * 2 && (!root.isLeaf() || root.numKeys != size))
            throw new AssertionError("Invalid size or root type");


        int height = 0;
        for (BNode<E> node = root; !node.isLeaf(); node = node.children[0])
            height++;


        if (root.checkStructure(true, height, null, null) != size)
            throw new AssertionError("Size mismatch");
    }

    private final class Iter implements Iterator<E> {

        private Stack<BNode<E>> nodeStack;
        private Stack<Integer> indexStack;

        public Iter() {
            nodeStack  = new Stack<>();
            indexStack = new Stack<>();
            if (root.numKeys > 0)
                pushLeftPath(root);
        }



        public boolean hasNext() {
            return !nodeStack.isEmpty();
        }


        public E next() {
            if (!hasNext())
                throw new NoSuchElementException();

            BNode<E> node = nodeStack.peek();
            int index = indexStack.pop();
            E result = node.keys[index];
            index++;
            if (index < node.numKeys)
                indexStack.push(index);
            else
                nodeStack.pop();
            if (!node.isLeaf())
                pushLeftPath(node.children[index]);
            return result;
        }


        public void remove() {
            throw new UnsupportedOperationException();
        }

        private void pushLeftPath(BNode<E> node) {
            while (true) {
                nodeStack.push(node);
                indexStack.push(0);
                if (node.isLeaf())
                    break;
                node = node.children[0];
            }
        }

    }

}


**Arboles de expresión**

Es una aplicación de arboles binarios. Es una secuencia de tokens, que siguen reglas especificas. Vea los tokens como un operador dentro de un lenguaje de programación. Cada hoja es un operando, la raíz  y nodos internos son operadores. Cada sub-árbol es una sub expresión cuya raíz es un operador. Se usa en compiladores para representar las expresiones del lenguaje ne la memoria.

**Arboles n-Arios**

Un árbol n-ario es un árbol no tiene más de n hijos. Es decir puede tener más de 2 hijos. Un árbol binario es un árbol n-ario con n=2.

