##Configuring Your Web Application

* [Describir el proposito del Deployment Descriptors (DD)]()
* [Configurar los mapeos de los Servlet]()
* [Crear un acceso al Contexto Init Parameters]()
* [Anotaciones @WebServlet & @WebInitParam]()
* [Usar the ServletContextListener Interface]()
* [Esplicacion de los Diferentes Scopes en una aplicacion Web]()
* [Manejo de Errors usando el DD]()

Init Parameters:

* Los Servlets pueden tener parámetros de inicialización dentro del DD.

DD:
```xml
<servlet>
…
<init-param>
<param-name>adminEmail</param-name>
<param-value>likewecare@wickedlysmart.com</param-value>
</init-param>
</servlet>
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

