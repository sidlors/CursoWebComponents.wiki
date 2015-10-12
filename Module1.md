##Module 1 Fundamentos de aplicaciones Web

1. [Las bases para desarrollar aplicaciones web]()
     + [http](Module1#http--html)
     + [Mensajes http GET y POST](Module1#anatom%C3%ADa-de-los-serivcios-http)
1. [Introducción a tecnologías de aplicaciones web](Module1#introducci%C3%B3n-a-tecnolog%C3%ADas-de-aplicaciones-web)
    +  [HTML](Module1#html)
    +  [Java Servlet Technology](Module1#que-es-un-servlet)
    +  [Java Server Pages Technology](Module1#que-es-un-jsp)
1. [La arquitectura de una aplicacion java web (.war)](Module1#una-aplicacion-web-deployadawar)

_________________________________________________________________

###HTTP


El Protocolo de transferencia de hipertexto (HTTP) es un protocolo de aplicación para los sistemas de información distribuidos de colaboración, hipermedia. 

HTTP es la base de la comunicación de datos para la World Wide Web. El hipertexto es un conjunto multi-lineal de objetos, la construcción de una red mediante el uso de enlaces lógicos (los denominados hipervínculos) entre los nodos (por ejemplo, texto o palabras). HTTP es el protocolo para el intercambio o transferencia de hipertexto (que no es mas que un archivo plano con etiquetas html)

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

###Request Methods

HTTP define los métodos (a veces denominados "verbos") para indicar la acción deseada a realizar en el recurso identificado. Lo que este recurso representa, ya sea de datos o datos preexistentes que se genera dinámicamente, depende de la aplicación del servidor. A menudo, el recurso corresponde a un archivo o la salida de un ejecutable que reside en el servidor. La especificación HTTP / 1.0: Sección 8 define los métodos GET, POST y HEAD y la especificación **HTTP / 1.1** Sección 9 añadido 5 nuevos métodos: OPTIONS, PUT, DELETE, TRACE y CONNECT. 

:eyes:
![](http://snag.gy/yokgp.jpg)

:eyes:
 1. El metodo por default cuando hacemos una peticion desde el browser es GET
 1. El metodo por default cuando llenamos un formulario html es GET
 1. El metodo GET muestra en la url los parametros enviados, se limita a 256 maximos, POST no tiene esa limitante
 1. PUT es normalmente usado para cargar archivos en el servidor y DELETE para removerlos
 1. Si lo que vamos a hacer en llenar un formulario con datos sensibles (cuentas bancarias) que se asociaran a transacciones del lado del servidor, deberemos optar por el metodo POST

_________________________________________________________________

###Anatomía de los servicios http

Todo mensaje http es enviado en paquetes, dichos paquetes se conforman por una cebera (header) donde se envian informacion relacionada con el mensaje mismo y un cuerpo(body) que es el contenido del mensaje

en el caso de utilizar GET el mensaje seria como el siguiente

![](http://snag.gy/ais6J.jpg)

Las peticiones HTTP POST están diseñados para ser utilizados por el navegador y realizar solicitudes complejas en el servidor. Por ejemplo, si un usuario acaba de completar un formulario largo, la aplicación podría querer todos los datos del formulario que se añaden a una base de datos. Los datos que se envían al servidor se conoce como el "cuerpo del mensaje" pueden ser bastante grandes

![](http://snag.gy/Gif6O.jpg)

:eyes:
Generalmente es usuario por medio del header configura el tipo de formato de una pagina mediante el request header

Algo interesante que podemos hacer en java es hacer **Getters al header**, programaticamente esto nos ayudaria en muchos escenarios, para ello usaremos los mentodos del API de HttpResquest que es "injectado" como parametro en las llamadas del doget o dopost, (memorise muy bien la firma de estos metodos)

Ejemplo: :eyes:

```java
request.getHeader("X-Retries");
request.getIntHeader("X-Retries");
```
____________________________________________________________________

###Introducción a tecnologías de aplicaciones web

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

[Referencia](http://www.w3schools.com/tags/default.asp)

###Que es un Servlet?


Un servlet es una clase Java utilizado para ampliar las capacidades de los servidores que las aplicaciones host acceder por medio de un modelo de programación de **request-response**. Aunque servlets pueden responder a cualquier tipo de solicitud, que se utilizan comúnmente para extender las aplicaciones alojadas por los servidores web. Para tales aplicaciones, la tecnología Java Servlet define clases de servlets HTTP específicos.

The javax.servlet and javax.servlet.http packages provee de interfaces y clases para escribir servlets. **Todo servlets debe implementar la interface Servlet**, el cual define metodos del ciclo de vida del servlets. cuando implementamos a servicio generico, **puedes usar o extender GenericServlet proveida con la API de Servlet**. 

**La clase HttpServlet proporciona métodos, como doGet y doPost, para el manejo de los servicios HTTP específicos.**


![](http://snag.gy/asSi9.jpg)


###Que es un JSP?

JSP es un acrónimo de Java Server Pages, que en castellano vendría a decir algo como Páginas de Servidor Java. Es, pues, una tecnología orientada a crear páginas web con programación en Java. 

Una manera practica de recordar que es JSP es decir que es un hibrido entre html(etiquetas) y codigo java embebido en dicho codigo.

La manera de embeber codigo java en un jsp es por medio de las etiquetas, ¿Que opciones tenemos?

* <% %>  -> Scriptlet
* <%= %> -> Es lo equivalente a un System.out.println(); en una aplicacion web
* <%@ %> -> Directivas que indican al parseador de jsp alguna meta-Instruccion (Como puede ser importar otro jsp, hacer un import de una clase, etc, ya lo veremos a detalle)
* E.L. -> Expression Language, es un tipo de lenguaje script que simplifica la salida de datos, ya veremos unos ejemplos mas adelante


El motor de las páginas JSP está basado en los servlets de Java -que no es otra cosa que un motor que permite correr codigo en Java a ejecutarse del lado del servidor,

En JSP creamos páginas de manera parecida a crear HTML, generamos archivos con extensión .jsp que incluyen, dentro de la estructura de etiquetas HTML, las sentencias Java a ejecutar en el servidor. Antes de que sean funcionales los archivos, 

**El motor JSP lleva a cabo una fase de traducción de esa página en un servlet**, implementado en un archivo class (Byte codes de Java). **Esta fase de traducción se lleva a cabo habitualmente cuando se recibe la primera solicitud de la página .jsp** aunque existe la opción de precompilar en código para evitar ese tiempo de espera la primera vez que un cliente solicita la página.


Ejemplo de página JSP

En la imagen siguiente se puede ver un ejemplo extremadamente simple de una página JSP y el esquema de conversión de esa página en un servlet. 

![](http://www.desarrolloweb.com/articulos/images/dia-jsp.gif)


###Una Aplicacion Web Deployada(.WAR)

Cuando desarrollamos una apliacion web, comunmente usamos algun IDE, como NetBeans, Eclipse, IntelliJ, JDeveloper,etc.. lo que sucede tras bambalinas cuando corremos la aplicacion desde IDE es que nuestro proyecto es compilado (se generan los .class), sus dependencias (archivos .jar) son  empaquetados dentro de un archivo con extencion .war para finalmente ser colocadas en el servidor("deployar") para que nuestro sitio cobre vida.

Cuando una aplicacion web es "Deployada" en algun servidor de aplicaciones como Tomcat, Glassfish, Weblogic. etc. la siguiente estructura del war es ubica como el resultado de mapear todo lo programado en el IDE(archivos fuente, .java, .class .html) al contenedor.

Adicionalmente los componentes jsp, los servlet y algunas otras clases son ahora manejado por el contenedor web.

Dicho en otras palabras, el ciclo de vida de dichos componentes son ahora manejados por el contenedor y el corazon de como seran manejados vienen de lo configurado por **anotaciones** y/o etiquetas en el archivo **WEB-INF/web.xml**

![](http://www.ibm.com/developerworks/aix/tutorials/au-expandtomcat/web-module.gif)

:eyes: 

Las carpetas META-INF y WEB-INF son carpetas donde **ningun request por parte del cliente podran acceder**, por ello algunos archivos de configuracion de nuestra aplicacion son tipicamente ahi almacenados, por ejemplo archivos .properties, web.xml, archivos de seguridad, etc..

La carpeta lib almacena los .jar que requiere nuestra aplicacion web, por ejemplo el jdbc-driver de la base de datos a la que nuestra aplicacion se conecta, .jar con la libreria de utilerias que desarrollamos de algun otro proyecto, etc..

La carpeta tags almacena los "custom-tags" que nosotros programemos para nuestros sitios y que son un medio de reutilizacion de codigo en jsp's, veremos mas adelante este tema.

la carpeta classes almacena los .class de nuestra aplicacion generando las carpetas de acuerdo a los packages donde logicamente programamos nuestras clases, los servlets compilados iran a parar a esta carpeta.

el resto de las carpetas seran almacenadas identicamente como nuestro proyecto en el IDE fue creado, es decir, si tenemos una carpeta "images", "js" estas apareceran identicamente mapeadas en el .war

finalmente observa como web.xml (si es que existe pues **es opcional**) es almacenado dentro de WEB-INF.


##Bibliografia del capitulo

[Head First Servlets and JSP: Passing the Sun Certified Web Component Developer Exam]()
* Series: Head First
* Publisher: O'Reilly Media; Second Edition edition (April 4, 2008)



