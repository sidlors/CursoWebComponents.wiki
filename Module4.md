##Configuring Your Web Application

* [Describing the Purpose of Deployment Descriptors]()
* [Creating Servlet Mappings to Allow Invocation of a Servlet]()
* [Creating and Access Context and Init Parameters]()
* [Using the @WebServlet and @WebInitParam Annotations]()
* [Using the ServletContextListener Interface]()
* [Describing the Different Scopes in a Web Application]()
* [Handling Errors Using a Deployment Descriptor]()

Ciclo de vida del Servlet

Ciclo de vida de los Servlet y API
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