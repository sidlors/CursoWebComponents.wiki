##Desarrollar un Servlet

1. [Endendamos el ciclo de vida de un Servlet](Module2#vamos-a-entender-el-ciclo-de-vida-de-un-servlet)
1. [Inyeccion de Listeners y metodos del ciclo de vida]()
1. [Entendamos el modelo de Hilos de los servlet]()

###Vamos a entender el ciclo de vida de un Servlet

Utilizamos la anotación **@WebServlet** para definir un componente servlet en una aplicación web. Esta anotación se especifica en una clase y contiene metadatos sobre el servlet donde está declarando. El servlet anotada debe especificar al menos el patrón de URL. Esto se hace mediante el atributo **urlpatterns**. 

Todos los demás atributos son opcionales, con la configuración predeterminada. Utilice el atributo de valor cuando el único atributo de la anotación es el patrón de URL; de lo contrario utilizar el atributo patrones de URL cuando se utilizan también otros atributos. 

Las Clases anotadas con @WebServlet deben extender la clase **javax.servlet.http.HttpServlet** 

Por ejemplo, el siguiente fragmento de código define un servlet con el patrón de URL /report:

```java
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;

@WebServlet("/report")
public class MoodServlet extends HttpServlet {
    ...
```

El contenedor Web inicializa un servlet después de cargar y crear instancias de la clase servlet y antes de la llegada de alguna solicitud por parte del cliente. 

Para personalizar este proceso y permitir que el servlet lea los datos de configuración persistentes(Scope de Application Context), inicialice recursos (jdbc connection por ejemplo) y realizar otras actividades de una sola vez, puede reemplazar el método init de la interfaz Servlet o especificar el atributo initParams de la anotación @WebServlet. 

**El atributo initParams contiene una anotación WebInitParam**. Si no puede completar su proceso de inicialización, un servlet lanza una **vailableException**. Utilice un parámetro de inicialización para proporcionar los datos necesarios para un servlet particular. Por el contrario, un parámetro de contexto proporciona datos que está disponible para todos los componentes de una aplicación web.

###Ciclo de Vida Servlet :eyes:

El ciclo de vida de un servlet es controlado por el contenedor en el que el servlet se ha desplegado. Cuando un request se asigna a un servlet, el contenedor realiza los siguientes pasos.

 1. Si no existe una instancia del servlet, el contenedor web Carga la clase de nuestro servlet, es decir Crea una instancia (un new()) de nuestra clase servlet. 
 1. Inicializa la instancia del servlet llamando al método **init()** (este método podemos sobreescribirlo) La inicialización crea e inicializa nuestro Servlet. 
 1. Invoca el método de servicio(doGet, doPost, doHead, doPut. etc...), pasando los objetos HttpRequest y HtttpResponse. es nuestra labor como programadores sobre escribir estos métodos
 1. Si tiene que quitar el servlet, el contenedor finaliza el servlet llamando al método destroy() (Que tambien podemos sobreescribir) del servlet. Para obtener más información, vea Finalización de un servlet. Gestión de eventos del ciclo de vida del servlet Usted puede monitorear y reaccionar a los eventos del ciclo de vida de un servlet mediante la definición de objetos detectores cuyos métodos conseguir invocado cuando se producen eventos del ciclo de vida. Para utilizar estos objetos detectores, debe definir y especificar la clase de oyente.



###Ciclo de vida de los Servlet y API

* El contenedor inicializa el Servlet cuando se carga la clase, invoca al constructor sin argumentos, y llama al método init() del Servlet.
* El método init() (que el desarrollador puede sobrescribir) se llama una sola vez en la vida del Servlet, y siempre antes de que el Servlet puede dar servicio a las peticiones del cliente. 
* El método init () da acceso a los objetos ServletConfig y ServletContext, que necesita el Servlet para obtener información sobre la configuración de Servlet y la aplicación web.
* El contenedor termina la vida de un Servlet llamando a su método destroy ().
* La mayor parte de la vida de un Servlet se gasta ejecutando un método service () de la petición de cliente.
* Cada petición del Servlet se ejecuta en un subproceso independiente Sólo hay una instancia de la clase Servlet.
* Un Servlet extiende javax.servlet.http.HttpServlet, de la cual hereda una implementación del método service () que toma un HttpServletRequest
y un HttpServletResponse como argumento.
* HttpServlet extiende de javax.servlet.GenericServlet una clase abstracta que implementa la mayoría de los métodos Servlet básicos
* GenericServlet implementa la interfaz Servlet y ServletConfig.
* Clases Servlet (excepto las relacionadas con JSP) están en uno de los dos paquetes: javax.servlet o javax.servlet.http.
* Puede sobrescribir el método init (), y se debe sobrescribir por lo menos un método de servicio (doGet (), doPost (), etc.)


![](http://snag.gy/WbuW0.jpg)

###Definamos las clases Listeners

Se define una clase **Listener** como una implementación de una interfaz. [Tabla]() se enumeran los eventos que pueden ser monitoreados y la interfaz correspondiente que debe implementarse. Cuando se invoca un método oyente que se transmite de un evento que contiene información apropiada para el evento. Por ejemplo, los métodos de la interfaz *HttpSessionListener* se pasan un *HttpSessionEvent*, que contiene una HttpSession.


|  Object |  Event | Listener Interface and Event Class  | 
|---|---|--:|
|Web context| Initialization and destruction  |javax.servlet.ServletContextListener and ServletContextEvent|
|Web context| attribute added, removed, or replaced|javax.servlet.ServletContextAttributeListener and ServletContextAttributeEvent   |
|Session|Creation, invalidation, activation, passivation, and timeout|javax.servlet.http.HttpSessionListener, javax.servlet.http.HttpSessionActivationListener, and HttpSessionEvent|
|Session|Attribute added, removed, or replaced|javax.servlet.http.HttpSessionAttributeListener and HttpSessionBindingEvent|
|Request|A servlet request has started being processed by web components|javax.servlet.ServletRequestListener and ServletRequestEvent|
|Request|Attribute added, removed, or replaced|javax.servlet.ServletRequestAttributeListener and ServletRequestAttributeEvent|


Usaremos la anotacion @WebListener  para definir un listener que trae los eventos de varias operaciones en un contexto de aplicacion particular. :eyes: Las clases anotadas con @WebListener deben implementar una de las sigueitnes interfaces:

```java
javax.servlet.ServletContextListener
javax.servlet.ServletContextAttributeListener
javax.servlet.ServletRequestListener
javax.servlet.ServletRequestAttributeListener
javax.servlet..http.HttpSessionListener
javax.servlet..http.HttpSessionAttributeListener
For example, the following code snippet defines a listener that implements two of these interfaces:

import javax.servlet.ServletContextAttributeListener;
import javax.servlet.ServletContextListener;
import javax.servlet.annotation.WebListener;

@WebListener()
public class SimpleServletListener implements ServletContextListener,
        ServletContextAttributeListener {
    ...
```

###Manejor de Errores en los Servlet

Cualquier número de excepciones puede ocurrir cuando un servlet se ejecuta. Cuando se produce una excepción, el contenedor web genera una página <<predeterminada>> que contiene el siguiente mensaje:

Una excepción de servlets ha producido 

Pero también se puede especificar que el contenedor debe devolver una página de error específico para una excepción dada.

###Anotaciones Importantes


The @MultipartConfig annotation is used to annotate a servlet class in order to handle multipart/form-data requests and configure various upload settings. When a servlet is annotated by this annotation, we can access all parts via the methods getParts() and an individual part via the method getPart(name) of the HttpServletRequest object, and write the upload file to disk via the method write(fileName) of the Part object.

Use this annotation if you want to handle file upload through servlet (See the tutorial: How to write upload file servlet with Servlet 3.0 API).

```java
@MultipartConfig(
        fileSizeThreshold   = <size in bytes>,
        maxFileSize         = <size in bytes>,
        maxRequestSize      = <size in bytes>,
        location            = <save location>
)

``` 
Atributos


|Name|Type|Required|Description|
|---|---|---|---|
|fileSizeThreshold|int|Optional|Specify size threshold when saving the upload file temporarily. If the upload file’s size is greater than this threshold, it will be stored in disk. Otherwise the file is stored in memory. Size in bytes|
|location|String|Optional|Specify directory where upload files are stored|
|maxFileSize|long|Optional|Specify maximum size of an upload file. Size in bytes.|
|maxRequestSize|long|Optional|Specify maximum size of a request (including both upload files and other form data). Size in bytes.|

Ejemplo :eyes: 

El siguiente ejemplo ilustra cómo configurar un servlet para manejar la carga de archivos utilizando la anotacion @MultipartConfig:

```java
import java.io.IOException;
 
import javax.servlet.annotation.MultipartConfig;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
 
@WebServlet("/uploadFiles")
@MultipartConfig(
        fileSizeThreshold   = 1024 * 1024 * 1,  // 1 MB
        maxFileSize         = 1024 * 1024 * 10, // 10 MB
        maxRequestSize      = 1024 * 1024 * 15, // 15 MB
        location            = "D:/Uploads"
)
public class FileUploadServlet extends HttpServlet {
 
    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws IOException {
        // handles file upload...
    }
}
```