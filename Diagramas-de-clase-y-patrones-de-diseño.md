Antes de empezar a programar, es necesario crear un plan de acción para que sea más sencillo entender el problema a resolver y se cometan menos errores. También ayuda a que la división de tareas sea más sencilla en caso de que sea un trabajo grupal.

**UML**

Unified Modeling Language, es un lenguaje gráfico que se utiliza para especificar, construir y modelar un sistema, en este caso un programa. Estos son diagramas diseñados para que la planificación del sistema detrás de un proyecto sea más sencillo.

**Diagramas de clase**

Los diagramas de clase son diagramas de estructura estática, este toma la estructura de los objetos y los visualiza de una forma que sea fácil de entender a simple vista. El diagrama debe incluir todos los datos y las operaciones que estén relacionadas a los datos. No muestra ninguna información acerca del comportamiento dinámico o ejecución del programa.

**Patrones de Diseño**

Es una regularidad discernible. Un diseñador experto no sabe resolver un problema a primeras, puede intentar resolver el problema ellos mismo pero también se pueden basar en otras soluciones para encontrar la solución a un problema.Sin embargo, no todas las soluciones aplican para todos los problemas.

Se considera una buena practica ya que es una solución probada para un problema. Es amplia mente conocido por programadores de todo el mundo.
El primer catalogo de patrones de diseño fue creado en 1994.

**Singleton**

Se asegura que otra instancia de una clase ya existente no pueda ser creada y que pose un punto global.


**Abstract factory**

Crea clases abstractas cuando se necesita tener más de una instancias diferentes de la misma clase.

**Código**

public class AbstractFactoryPatternDemo {

	   public static void main(String[] args) {

	      AbstractFactory shapeFactory = FactoryProducer.getFactory("SHAPE");


	      Shape shape1 = shapeFactory.getShape("CIRCLE");

	      shape1.draw();

	      Shape shape2 = shapeFactory.getShape("RECTANGLE");

	      shape2.draw();
	      
	      Shape shape3 = shapeFactory.getShape("SQUARE");

	      shape3.draw();

	      AbstractFactory colorFactory = FactoryProducer.getFactory("COLOR");

	      Color color1 = colorFactory.getColor("RED");

	      color1.fill(shape2);

	      Color color2 = colorFactory.getColor("Green");

	      color2.fill(shape3);

	   }
}

**Fachada**

Es una interfaz unificada para una serie de interfaces de un sub sitema. La fachadas definen un nivel de interfaz a más alto nivel para que su uso sea mas sencillo para el usuario.
Proporciona acceso mas sencillo a elementos más complejos del sistema.
Tiene una funcionalidad limitada comparada a trabajar directamente en el sub sistema. Sin embargo, incluye únicamente características que el cliente necesita.

**Código**

public class FacadePatternDemo {

	   public static void main(String[] args) {

	      ShapeMaker shapeMaker = new ShapeMaker();


	      shapeMaker.drawCircle();

	      shapeMaker.drawRectangle();

	      shapeMaker.drawSquare();	
	
	   }
	}

**Adaptador**

Convierte la interfaz de una clase a otra clase que espera el cliente. 
Permite que clases puedan trabajar juntas que en cualquier otro caso seria imposible debido a la incopatibilidad.
Usar cuando:
* Quiera usar una clase existente y su interfaz no concuerda con la que necesita.
* Quiere crear una clase re utilizable que coopere con clases no relacionadas.

Consecuencias en la clase adaptador
* No va a funcionar cuando se quiera para adaptar a una clase y todas sus subclases.
* Sobrescribir 

**Código**

public class AdapterDemo {

    public static void main(String[] args) {

        Shape[] shapes = {new RectangleAdapter(new Rectangle()),

                          new LineAdapter(new Line())};

        int x1 = 10, y1 = 20;

        int x2 = 30, y2 = 60;

        for (Shape shape : shapes) {

            shape.draw(x1, y1, x2, y2);

        }
    }
}

**Observer**

Define una o varias dependiencias entre objetos para que cuando un objeto cambie de estado, notifique y actualice a todos los dependientes.

**Código**

public class ObserverDemo {

    public static void main( String[] args ) {

        Sujeto sub = new Sujeto();

        new HexObserver(sub);

        new OctObserver(sub);

        new BinObserver(sub);

        Scanner scan = new Scanner(System.in);

        for (int i = 0; i < 5; i++) {

            System.out.print("\nEnter a number: ");

            sub.setState(scan.nextInt());

        }
    }
}

**Patrones de Arquitectura**

Model View Controller (MVC)
Es uno de los patrones de arquitectura más usado.
Divide sistema en tres partes:

* **Modelo:** Consiste en los datos y la lógica del sistema.
* **Vista:** Es la interfaz donde el usuario puede interactuar con el sistema, ocultando la lógica y el código.
* **Controlador:** Es el encargado de comunicar el modelo con la vista, ya que maneja el flujo de información entre estos.

