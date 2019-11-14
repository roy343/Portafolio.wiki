Antes de empezar a programar, es necesario crear un plan de acción para que sea más sencillo entender el problema a resolver y se cometan menos errores. También ayuda a que la división de tareas sea más sencilla en caso de que sea un trabajo grupal.

**UML**

Unified Modeling Language, es un lenguaje gráfico que se utiliza para especificar, construir y modelar un sistema, en este caso un programa. Estos son diagramas diseñados para que la planificación del sistema detrás de un proyecto sea más sencillo.

**Diagramas de clase**

Los diagramas de clase son diagramas de estructura estática, este toma la estructura de los objetos y los visualiza de una forma que sea fácil de entender a simple vista. El diagrama debe incluir todos los datos y las operaciones que estén relacionadas a los datos. No muestra ninguna información acerca del comportamiento dinámico o ejecución del programa.

Patrones de Diseño

Es una regularidad disernible 'Wikipedia'
Un diseñador experto no sabe resolver un problema a primeras.
Se basan en otras soluciones para encontrar la solucion a un problema.
No todas las soluciones aplican para todos los problemas.
Es una solucion 
Un patron contiene la descripcion de
Se considera una buena practica ya que es una solucion probada para un problema.
Es ampliamente conocido por programadores de todo el mundo.
El primer catalogo de patrones de diseño fue creado en 1994.
Los patrones se clasifican en dos criterios: Proposito y 
El proposito define 
Purpose 
Se asegura que tiene una instancia y que probe un punto global
Singleton se asegura que otra instancia de clase no pueda ser creada
Factory
Abstract factory
Las clases concretas tiene que tenr lso mismos metodos que la clase fabrica
23/08
Fachada
Es una interfaz unificada para una serie de interfacez de un subsitema. La fachadas definen un nivel de interfaz a más alto nivel para que su uso sea mas sencillo para el usuario.
Proporciona acceso mas sencillo a elementos más complejos del sistema.
Tiene una funcionalidad limitada comparada a trabajar directamente en el subsitema. Sin embargo, incluye unicamente caracteristicas que el cliente necesita.
Colaboraciones
•	Se comunica con el subsistema.
•	Los clientes que usen la aplicacion no tendran acceso al subsistema.
Adaptador
Convierte la interfaz de una clase a otra clase que espera el cliente. 
Permite que clases puedan trabajar juntas que en cualquier otro caso seria imposible debido a la incopatibilidad.
Usar cuando:
•	Quiera usar una clase existente y su interfax no concuerda con la que necesita.
•	Quiere crear una clase reutilizable que coopere con clases no relacionadas.

Consecuencias en la clase adaptador
•	No va a funcionar cuando se quiera para adapatar a una clase y todas sus subclases.
•	Sobreescrivir 
Consecuencias en objeto adaptador //

Observer
Define una o varias dependiencias entre objetos para que cuando un objeto cambie de estado, notifique y actualice a todos los dependientes.

Patrones de Arquitectura
Model View Controller (MVC)
Es uno de los patrones de arquitectura más usado.
Divide sistema en tres partes
Modelo, Vista Y Controlador

