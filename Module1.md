##Module 1 Web Application Essentials

1. [Las bases para desarrollar aplicaciones web]()
     + [http & http methods](http)
     + [html](html)
     + [Cookies](cookies)
     + [La solución de Java para la web](java-web)
1. [Describing Java Servlet Technology]()
1. [Describing JavaServer Pages Technology]()
1. [Understanting the Model-View-Controller (MVC) Architecture]()
1. [Explaining Java EE Containers and Java Application Servers]()
1. [Describing the Web Application Development Process]()
1. [Identifying the Essential Structure of a WAR File]()
_________________________________________________________________

###HTTP & HTML


The Hypertext Transfer Protocol (HTTP) is an application protocol for distributed, collaborative, hypermedia information systems. HTTP is the foundation of data communication for the World Wide Web.

Hypertext is a multi-linear set of objects, building a network by using logical links (the so-called hyperlinks) between the nodes (e.g. text or words). HTTP is the protocol to exchange or transfer hypertext.

###Protocolo HTTP

* La mayor parte de las conversaciones mantenidas en la web entre clientes y servidores se llevan a cabo utilizando el protocolo HTTP.
* Permite una simple conversación solicitud/respuesta, request/response.
* Permite recuperar archivos del servidor.
* El cliente envía una petición HTTP y el servidor responde con una respuesta HTTP. 
* La combinación del protocolo HTTP y el lenguaje HTML son las tecnologías base de la World Wide Web.
* HTTP se ejecuta bajo TCP / IP.
* TCP es responsable de asegurar que un archivo enviado por un nodo a otro en la red, llegue completo a su destino.
* IP es el protocolo subyacente que transmite paquetes de un host a otro.
* HTTP, entonces, es otro protocolo de red basado en la Web, que depende de TCP / IP para obtener la solicitud completa y la respuesta de un lugar a otro.

![](http://snag.gy/Ya9Ce.jpg)
_________________________________________________________________
El protocolo HTTP tiene varios métodos, los mas utilizados son GET(Obtener) y POST (Enviar).


Request Methods

HTTP define los métodos (a veces denominados "verbos") para indicar la acción deseada a realizar en el recurso identificado. Lo que este recurso representa, ya sea de datos o datos preexistentes que se genera dinámicamente, depende de la aplicación del servidor. A menudo, el recurso corresponde a un archivo o la salida de un ejecutable que reside en el servidor. La especificación HTTP / 1.0: Sección 8 define los métodos GET, POST y HEAD y la especificación **HTTP / 1.1** Sección 9 añadido 5 nuevos métodos: OPTIONS, PUT, DELETE, TRACE y CONNECT. 

Al estar especificado en estos documentos su semántica son conocidos y se puede depender. Cualquier cliente puede utilizar cualquier método que ellos quieren y el servidor puede optar por apoyar a cualquier método que quiere. Si un método es desconocido para un compuesto intermedio será tratado como un método de-un seguro y no idempotente. No hay límite para el número de métodos que se pueden definir y esto permite métodos futuras para ser especificado sin romper la infraestructura existente. Por ejemplo WebDAV (RFC5789) define 7 nuevos métodos y RFC5789 especifica el método de conexión.

HTTP defines methods (sometimes referred to as “verbs”) to indicate the desired action to be performed on the identified resource. What this resource represents, whether pre-existing data or data that is generated
dynamically, depends on the implementation of the server. Often, the resource corresponds to a file or the output of an executable residing on the server.

The HTTP/1.0 specification: section 8 defined the GET, POST and HEAD methods and the HTTP/1.1 specification: section 9 added 5 new methods: OPTIONS, PUT, DELETE, TRACE and CONNECT. By being specified in these
documents their semantics are known and can be depended upon. Any client can use any method that they want and the server can choose to support any method it wants. If a method is unknown to an intermediate
it will be treated as an un-safe and non-idempotent method. There is no limit to the number of methods that can be defined and this allows for future methods to be specified without breaking existing infrastructure.
For example WebDAV (RFC5789) defined 7 new methods and RFC5789 specified the PATCH method.

![](http://snag.gy/yokgp.jpg)

_________________________________________________________________
Introducción a tecnologías de aplicaciones web:

Para construir una aplicación web verdaderamente poderosa, necesitamos Java. Los usuarios de la actualidad esperan sitios que sean:

* Dinámicos
* Interactivos
* Seguros
* Y a la medida

Para obtener Aplicaciones web flexibles y con una arquitectura escalable necesitamos utilizar Servlets y JSPs.

La web consiste de millones de clientes (que utilizan navegadores como Internet Explorer, Mozilla) y servidores (como Apache, nginx, etc..) conectados entre si.

![](http://snag.gy/A2m4Z.jpg)

El servidor web es el responsable de atender y responder (response) a las diferentes peticiones (request) realizada por el cliente.

![](http://snag.gy/Yqzrq.jpg)

El cliente web permite al usuario solicitar (request) algo en el servidor, y mostrar al usuario el resultado de la solicitud. El navegador interpreta el código [HTML]() para construir la página web y mostrársela al usuario.

![](http://snag.gy/xJVFn.jpg)

###HTML 

HTML es un lenguaje de la visualización de documentos que permite a los usuarios crear documentos visualmente agradables y enlaces de un documento a otro.

* En la web, los clientes y servidores deben hablar el mismo lenguaje HTTP y lo navegadores deben conocer HTML
* HTML le dice al navegador como mostrar el contenido al usuario (imágenes, objetos multimedia)



###What Is a Servlet?

A servlet is a Java programming language class used to extend the capabilities of servers that host applications accessed by means of a **request-response programming model**. Although servlets can respond to any type of request, they are commonly used to extend the applications hosted by web servers. For such applications, Java Servlet technology defines HTTP-specific servlet classes.

The javax.servlet and javax.servlet.http packages provide interfaces and classes for writing servlets. **All servlets must implement the Servlet interface**, which defines lifecycle methods. When implementing a generic service, **you can use or extend the GenericServlet class provided with the Java Servlet API**. 

**The HttpServlet class provides methods, such as doGet and doPost, for handling HTTP-specific services.**


![](http://snag.gy/9qMJo.jpg)