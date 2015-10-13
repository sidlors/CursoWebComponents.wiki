##Configurar nuestra apliacion web

* [Describir el proposito del Deployment Descriptors (DD)](Module4#proposito-del-deployment-descriptor-dd)
* [Configurar los mapeos de los Servlet]()
* [Crear un acceso al Contexto Init Parameters]()
* [Anotaciones @WebServlet & @WebInitParam]()
* [Usar the ServletContextListener Interface](Module4#definamos-las-clases-listeners)
* [Explicacion de los Diferentes Scopes en una aplicacion Web]()
* [Manejo de Errors usando el DD]()

###Proposito del Deployment Descriptor (DD)

El descriptor de despliegue (web.xml) de las aplicacionse Java web utilizan este archivo descriptor de despliegue **para determinar la URL se asignan a los servlets**, **que URLs requieren autenticación**, y muchas otras configuraciones para una aplicacion. Este archivo se denomina web.xml, y reside en el .WAR de la aplicación en el directorio /WEB-INF. web.xml es parte del estándar de servlets para aplicaciones web.

El descriptor de despliegue de una aplicación web describe las clases, los recursos y la configuración de la aplicación y la forma en que el servidor web los utiliza para servir las peticiones web. Cuando el servidor web recibe una solicitud para la aplicación, que utiliza el descriptor de despliegue para asignar la dirección URL de la solicitud para el código que debe manejar la petición.

He aquí un ejemplo web.xml simple que mapea todas las rutas de URL (/ *) a la mysite.server.ComingSoonServlet clase servlet:
```xml
<xmlns web-app = "http://java.sun.com/xml/ns/javaee" version = "2.5">
     <servlet>
         <servlet-name>comingsoon</servlet-name>
         <servlet-class>mysite.server.ComingSoonServlet </servlet-class>
     </servlet>
     <servlet-mapping>
         <servlet-name>comingsoon</servlet-name>
         <url-pattern>/*</url-pattern>
     </servlet-mapping>
</web-app>
```


###Definamos las clases Listeners

Existen clases( o mejor dicho interfaces) muy poderosas con la que podremos realizar tareas de tipo *auditoria* de eventos a nivel aplicacion web, son llamados **Listeners** pues estan a la escucha de eventos importantes de los componentes web como la HttpSession, HttpContext y la HttpRequest, cuando setteados un atributo a alguno de estos contexto nos puede llegar a interesar tomar el control a ese evento y realizar alguna lógica en particular.

Programaticamente basta con implementar alguna de las interfaces de la siguiente [Tabla]() para tener disposicion de metodos que nos ayuden a estas tareas particulares.


|  Object |  Event | Listener Interface and Event Class  | 
|---|---|--:|
|Web context| Initialization and destruction  |javax.servlet.ServletContextListener and ServletContextEvent|
|Web context| attribute added, removed, or replaced|javax.servlet.ServletContextAttributeListener and ServletContextAttributeEvent   |
|Session|Creation, invalidation, activation, passivation, and timeout|javax.servlet.http.HttpSessionListener, javax.servlet.http.HttpSessionActivationListener, and HttpSessionEvent|
|Session|Attribute added, removed, or replaced|javax.servlet.http.HttpSessionAttributeListener and HttpSessionBindingEvent|
|Request|A servlet request has started being processed by web components|javax.servlet.ServletRequestListener and ServletRequestEvent|
|Request|Attribute added, removed, or replaced|javax.servlet.ServletRequestAttributeListener and ServletRequestAttributeEvent|

**ServletContextListener** Con esta interface podemos realizar auditoria al inicio y destruccion del contexto
de la aplicacion

```java
package sl314.listeners;
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

public class SoccerServletContextListener implements ServletContextListener {

    @Override
    public void contextDestroyed(ServletContextEvent arg0) {
        System.out.println("ServletContextListener Destruido");
    }

    //Run this before web application is started
    @Override
    public void contextInitialized(ServletContextEvent arg0) {
        String sessionsInitParameter=arg0.getServletContext().getInitParameter("Sessions");
        String[] sessions=sessionsInitParameter.split(",");
        arg0.getServletContext().setAttribute("sessionsArray", sessions);
        System.out.println("ServletContextListener Arriba");
    }
}
```

**ServletContextAttributeListener** Con esta interface podemos realizar auditoria del atributo que se setteo o remueve del contexto

```java
package sl314.listeners;
import javax.servlet.ServletContextAttributeEvent;
import javax.servlet.ServletContextAttributeListener;


public class SoccerServletContextAttributeListener implements ServletContextAttributeListener {

    @Override
    public void attributeAdded(ServletContextAttributeEvent event) {
        System.out.println("An attribute was added to the ServletContext object");
    }

    @Override
    public void attributeRemoved(ServletContextAttributeEvent event) {
        System.out.println("An attribute was removed from the ServletContext object");
    }

    @Override
    public void attributeReplaced(ServletContextAttributeEvent arg0) {
        System.out.println("An attribute was replaced in the ServletContext object");
    }
}
```

**HttpSessionListener** Con esta interface podemos realizar auditoria del atributo que se setteo o remueve de una sesion

```java
package sl314.listeners;
import javax.servlet.http.HttpSessionEvent;
import javax.servlet.http.HttpSessionListener;

public class SoccerSessionListener implements HttpSessionListener {

    private static int totalActiveSessions;

    public static int getTotalActiveSession() {
        return totalActiveSessions;
    }

    @Override
    public void sessionCreated(HttpSessionEvent arg0) {
        totalActiveSessions++;
        System.out.println("sessionCreated - add one session into counter");
    }

    @Override
    public void sessionDestroyed(HttpSessionEvent arg0) {
        totalActiveSessions--;
        System.out.println("sessionDestroyed - deduct one session from counter");
    }
}
```
**HttpSessionActivationListener** Con esta interface se utiliza para responder a los eventos cuando una sesion migra desde una máquina virtual a otro. :memo: esta interface solo tiene relevancia cuando una sesión es parte de una aplicación web en un entorno distribuido. Cuando se activa una sesión, la notificación de que la sesión solo se ha activado será recibido por el método *SessionDidActivate* y cuando la sesión está a punto de ser destruida se invoca el método *sessionWillPassivate*

```java
public class SoccerHttpSessionActivationListener implements HttpSessionActivationListener {
  ...
  public void sessionWillPassivate(HttpSessionEvent se) {
    System.out.println("session is about to be passivated");
    ... //you can cleanup and store something into persistent storage
  }

  public void sessionDidActivate(HttpSessionEvent se) {
    System.out.println("session has just been activated");
    ... //you can init and revtrive something from persistent storage
  }
}
```

usamos @WebListener  para definir un listener que trae los eventos de varias operaciones en un contexto de aplicacion particular. :eyes: Las clases anotadas con @WebListener deben implementar una de las sigueitnes interfaces:

```java

@WebListener()
public class SimpleServletListener implements ServletContextListener,
        ServletContextAttributeListener {
    ...
```
###Init Parameters (A nivel Contexto y a nivel Servlet)

* Los Servlets pueden tener parámetros de inicialización dentro del DD o bien en la anotacion de 

DD:
```xml
  <servlet>
        <servlet-name>MyServlet</servlet-name>
        <servlet-class>servlets.MyServlet</servlet-class>
        <init-param>
           <param-name>email</param-name>
           <param-value>sidlors@gmail.com</param-value>
        </init-param>
  </servlet>
  <servlet-mapping>
        <servlet-name>MyServlet</servlet-name>
        <url-pattern>/MyServlet</url-pattern>
   </servlet-mapping>
```

La version en anotacion seria la siguiente:
:eyes:

```java
@WebServlet(name = "MyServlet", urlPatterns = {"/MyServlet"}, 
            initParams = {@WebInitParam(name = "email", value = "sidlors@gmail.com")})
public class MyServlet extends HttpServlet {
    ...
}
```

Codigo del Servlet:

```java
out.println(getServletConfig().getInitParameter(“adminEmail”));
```

Init Parameters:

* Una vez que tu tienes una referencia a ServletConfig, tu podrás llamar a getInitParameter().
* Cuidado, tu no podrás llamarlo dentro del constructor recuerda el ciclo de vida del Servlet
![](http://snag.gy/ge2z3.jpg)

* La inicialización se completa hasta que el contenedor llama a init()en el ciclo de vida del Servlet.
* Cuando el contenedor inicializa el Servlet, hace una única referencia de ServletConfig para el Servlet.
* El contenedor "lee" los parámetros de inicio del Servlet en el DD y los pasa a ServletConfig.
* Los Servlet init parameters son leídos únicamente cuando el Contenedor inicializa el Servlet
* Este los lee del DD y crea el par de valores name/value para el ServletConfig.
* El Contenedor nunca vuelve a leer los init parameters otra vez!
* Una vez que los parámetros están en el ServletConfig, hasta que no se redeploy el Servlet.
* Los contenedores te permiten hacer un hot-redeploy , lo cual significa que no tienes que reiniciar el servidor.
* Tomcat incluye un manager tool que te permite deploy, undeploy, and redeploy las entradas de las apps web, sin reiniciar Tomcat.

ejemplo:

```xml
<web-app>
<servlet>
<servlet-name>BeerParamTests</servlet-name>
<servlet-class>com.example.TestInitParams</servlet-class>
<init-param>
<param-name>adminEmail</param-name>
<param-value>likewecare@wickedlysmart.com</param-value>
</init-param>
<init-param>
<param-name>mainEmail</param-name>
<param-value>blooper@wickedlysmart.com</param-value>
</init-param>
</servlet> 
<servlet-mapping>
<servlet-name>BeerParamTests</servlet-name>
<url-pattern>/Tester.do</url-pattern>
</servlet-mapping> 
</web-app> 
```
Programaticamente en Java lo llamariamos asi:

```java
public class TestInitParams extends HttpServlet {
    public void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException { 
         response.setContentType(“text/html”);
         PrintWriter out = response.getWriter();
         out.println(“test init parameters<br>”);
         java.util.Enumeration e = getServletConfig().getInitParameterNames();
         while(e.hasMoreElements()) {
            out.println(“<br>param name = “ + e.nextElement() + “<br>”);
         } 
         out.println(“main email is “ + getServletConfig().getInitParameter(“mainEmail”));
         out.println(“<br>”);
    }
}
```

###*Filters*, Filtrado de solicitudes y respuestas


Un filtro es un objeto que puede transformar el header y/o el contenido de un request o response. los filtros difieren de los otros componentes web en que por sí mismas(generalmente) no crean una respuesta. En su lugar, un filtro proporciona una funcionalidad que puede ser "encadenado" a cualquier tipo de recurso web. 

En consecuencia, un filtro no debe tener ninguna dependencia de un recurso web para el que está actuando como un filtro; de esta manera, puede estar compuesto con más de un tipo de recurso web. 

Las principales tareas que un filtro puede realizar son las siguientes: 

* Consultar la solicitud y actuar en consecuencia. 
* Bloquee el par de peticiones y respuesta de pasar más allá. 
* Modifique los encabezados de solicitud y datos. 

Para ello, proporcionar una versión personalizada de la solicitud. Modificar las cabeceras de respuesta y datos. Para ello, proporcionar una versión personalizada de la respuesta. Interactuar con recursos externos. 

Las aplicaciones de filtros incluyen la autenticación, registro, conversión de la imagen, la compresión de datos, encriptación, corrientes tokenizing, transformaciones XML, y así sucesivamente. Puede configurar un recurso web para ser filtrada por una cadena de cero, uno o más filtros en un orden específico. Se especifica esta cadena cuando se despliega la aplicación web que contiene el componente y se crea una instancia cuando un contenedor Web carga el componente.