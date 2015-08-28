##Module 1 Web Application Essentials

1. [Describing Java Servlet Technology]()
1. [Describing JavaServer Pages Technology]()
1. [Understanting the Model-View-Controller (MVC) Architecture]()
1. [Explaining Java EE Containers and Java Application Servers]()
1. [Describing the Web Application Development Process]()
1. [Identifying the Essential Structure of a WAR File]()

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

El protocolo HTTP tiene varios métodos, los mas utilizados son GET(Obtener) y POST (Enviar).


###What Is a Servlet?

A servlet is a Java programming language class used to extend the capabilities of servers that host applications accessed by means of a **request-response programming model**. Although servlets can respond to any type of request, they are commonly used to extend the applications hosted by web servers. For such applications, Java Servlet technology defines HTTP-specific servlet classes.

The javax.servlet and javax.servlet.http packages provide interfaces and classes for writing servlets. **All servlets must implement the Servlet interface**, which defines lifecycle methods. When implementing a generic service, **you can use or extend the GenericServlet class provided with the Java Servlet API**. 

**The HttpServlet class provides methods, such as doGet and doPost, for handling HTTP-specific services.**


![](https://drive.google.com/drive/folders/0B1ZDulbxrdz6dWJXYkpSc0w4V00)