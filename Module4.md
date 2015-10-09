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

