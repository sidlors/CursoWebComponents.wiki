###Implementing an MVC Design

* [Patrones de diseño j2ee]()
* [Conectando  model, View, y Controller en una solución MVC]()

###Design Patterns J2EE

En el mundo real, las aplicaciones web pueden llegar a servcomplejas. Un sitio web popular puede llegar a cientos de miles de visitas por día. Para hacer frente a este tipo de volumen, la mayoría de los sitios web grandes crean arquitecturas de hardware complejas en las que el software y los datos se distribuyen a través de muchas máquinas.
es decir ambientes distribuidos

Una arquitectura común ya está probablemente ya estemos muy familiarizados es hardware en capas o "niveles" de funcionalidad. Agregar más equipos(nodos) a un nivel que se conoce como la escala horizontal, y se considera una de las mejores maneras de aumentar el rendimiento.

![](http://snag.gy/BW9nh.jpg)

Como hemos visto, es muy común para una aplicación web que se compone de muchos tipos diferentes de componentes de software. La capa web con frecuencia contiene páginas HTML, JSP, servlets, controladores, componentes del modelo,
imágenes, y así sucesivamente. 

La capa de negocio puede contener EJB, aplicaciones legadas, registros de búsqueda JNDI, y en la mayoría de los casos los jdbc's de bases de datos.

por lo tanto surge una necesidad:

![](http://snag.gy/Cx7Yq.jpg)


 * Intercepting Filter
 * Model-View-Controller
 * Front Controller
 * Service Locator 
 * Business Delegate
 * Transfer Object.


###El modelo MVC

MVC es un patrón de diseño, que se ubica en la categoría de patrones arquitectónicos; este patrón se especifica bajo la proposición de dividir la aplicación en tres tipos de elementos, el modelo, las vistas (GUIs) y controladores. Estos elementos están separados por límites abstractos lo que convierte a MVC más paradigma que patrón, ya que la comunicación entre sí a través de esos límites no se especifica más. La manera en que los elementos dentro de MVC se comunican difieren y no sólo lo diferencia el tipo de aplicación que se está describiendo (Desktop, WEB),  sino también por la parte de la aplicación que actualmente está mirando (frontend, backend).

![](https://ingeniods.files.wordpress.com/2013/10/2013-10-02_12h23_58.png?w=655)

Sin embargo, en el centro de cada arquitectura MVC se encuentran presentaciones separadas lo que declara una división especifica entre los objetos de dominio que modelan nuestra percepción del mundo real (modelo de objetos), y la presentación de dichos objetos que son los elementos de la GUI que vemos en la pantalla (objetos de vista).

MVC define la separación de estos tres tipos de elementos:

Modelo: elementos (objetos) que contienen los datos y definen la lógica para manipular dichos datos. A menudo los objetos tienen una naturaleza reutilizable, distribuida, persistente y portátil para una variedad de plataformas.

Vista: hace referencia a los elementos que representan algo visible en la interfaz de usuario, por ejemplo, un panel o botones. Con el fin de mostrar datos de los objetos de modelo es posible que desee crear sus propios objetos personalizados, como un gráfico, por ejemplo.

Controlador: actúa como un mediador entre los objetos del modelo y la vista . Un objeto Controller comunica datos de ida y vuelta entre los objetos del modelo y de la vista. Un controlador también realiza todas las tareas específicas de la aplicación, tales como la entrada del usuario o la carga de procesamiento de datos de configuración. Por lo general un se puede ver un controlador por aplicación o ventana, en muchas aplicaciones, el controlador está estrechamente acoplado a la vista. Dado que los controladores son específicos de aplicaciones por lo general es muy difícil encontrar reutilización en otras aplicaciones.
