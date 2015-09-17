Developing a Servlet

1. [Describing the HTTP Headers and Their Function]()
1. [Explaining the Request and Response Processes]()
1. [Understanding the Life Cycle of a Servlet](#understanding-the-life-cycle-of-a-servlet)
1. [Listing Injection and Lifecycle Method Annotations]()
1. [Understanding the Threading Model of a Servlet]()
1. [Developing a Servlet to Respond to Requests from the Client Browser]()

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

###Servlet Lifecycle

The lifecycle of a servlet is controlled by the container in which the servlet has been deployed. When a request is mapped to a servlet, the container performs the following steps.

If an instance of the servlet does not exist, the web container Loads the servlet class.

Creates an instance of the servlet class.

Initializes the servlet instance by calling the init method. Initialization is covered in Creating and Initializing a Servlet.

Invokes the service method, passing request and response objects. Service methods are discussed in Writing Service Methods.

If it needs to remove the servlet, the container finalizes the servlet by calling the servlet’s destroy method. For more information, see Finalizing a Servlet.

Handling Servlet Lifecycle Events
You can monitor and react to events in a servlet’s lifecycle by defining listener objects whose methods get invoked when lifecycle events occur. To use these listener objects, you must define and specify the listener class.

###Defining the Listener Class

You define a listener class as an implementation of a listener interface. [Table]() lists the events that can be monitored and the corresponding interface that must be implemented. When a listener method is invoked, it is passed an event that contains information appropriate to the event. For example, the methods in the HttpSessionListener interface are passed an HttpSessionEvent, which contains an HttpSession.


|  Object |  Event | Listener Interface and Event Class  | 
|---|---|--:|
|Web context| Initialization and destruction  |javax.servlet.ServletContextListener and ServletContextEvent|
|Web context| attribute added, removed, or replaced|javax.servlet.ServletContextAttributeListener and ServletContextAttributeEvent   |
|Session|Creation, invalidation, activation, passivation, and timeout|javax.servlet.http.HttpSessionListener, javax.servlet.http.HttpSessionActivationListener, and HttpSessionEvent|
|Session|Attribute added, removed, or replaced|javax.servlet.http.HttpSessionAttributeListener and HttpSessionBindingEvent|
|Request|A servlet request has started being processed by web components|javax.servlet.ServletRequestListener and ServletRequestEvent|
|Request|Attribute added, removed, or replaced|javax.servlet.ServletRequestAttributeListener and ServletRequestAttributeEvent|


Use the @WebListener annotation to define a listener to get events for various operations on the particular web application context. Classes annotated with @WebListener must implement one of the following interfaces:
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

###Handling Servlet Errors

Any number of exceptions can occur when a servlet executes. When an exception occurs, the web container generates a default page containing the following message:

A Servlet Exception Has Occurred
But you can also specify that the container should return a specific error page for a given exception