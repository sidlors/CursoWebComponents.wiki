#Manejo de datos de un formularios y HttpSession

1. [Usando formularios HTML para recolectar datos del usuario y enviarlos a un servlet]()
1. [Manejo de Sesiones en Java](Module3#manejo-de-sesiones-en-java)
   1. [Entendiendo el uso de HttpSession](Module3#httpsession)
   1. [Usar Cookies para el manejo de sesiones](Module3#uso-de-cookies-en-java)
   1. [Usar la rescritura de URL's para manejo de sesiones]()

###Formularios y Servlets

Tipicamente una aplicacion web requiere de formularios como input por parte del cliente y servlets que procesen dichas entradas, validar, aplicar logica de negocio, almacenar datos en BD, redireccionar salidas, etc..

![](http://www.codejava.net/images/articles/javaee/servlet/handling-form/form%20submit%20workflow.png)

El siguiente es un ejemplo de formulario en html

```jsp
 <form action="Procesa.do" method="POST">
            Name: <input type="text" name="name" /><br/>
            E-mail: <input type="text" name="email" /><br/>
            Website: <input type="text" name="website" /><br/>
            Comment: <textarea name="comment" rows="5" cols="40"></textarea><br/>
            Gender:
            <input type="radio" name="gender"  value="female"/>Female
            <input type="radio" name="gender"  value="male"/>Male<br/>
            <input type="submit" value="Enviar" />
 </form>
```

:eyes: 
Del codigo anterior nosotros podremos inferir varias cosas:

1. El metodo que atenderia la accion de dar click en el boton de enviar de este formulario seria POST
1. El servlet que debe implementar doPost es aquel que este mapeado a la urlPatter = "/Procesa.do"
1. En total se envian 7 **parametros** al servlet (no olvides que el boton enviar tambien es un parametro en el formulario)

Ahora este sería el codigo en el servlet ProcesaServlet.java:

```java
package servlets;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import model.CustomerVO;

public class ProcesaSevlet extends HttpServlet {

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        
        String nameParameter=request.getParameter("name");
        String emailParameter=request.getParameter("email");
        String websiteParameter=request.getParameter("website");
        String commentParameter=request.getParameter("comment");
        String genderParameter=request.getParameter("gender");
        boolean isAMan=true;
        
        CustomerVO customerVO=new CustomerVO(nameParameter, emailParameter, websiteParameter, commentParameter);
        if(genderParameter.equals("female")){
            isAMan=false;
        }
        request.setAttribute("customerVO",customerVO);
        request.setAttribute("isAMan", isAMan);
        request.getRequestDispatcher("guestBook.jsp").forward(request, response);
    }

}

```
_______________________________________________________________________________
##Manejo de Sesiones en Java

El protocolo HTTP sobre el que se basan las aplicaciones web **NO** mantienen estados entre solicitudes, por lo tanto la plataforma Java implementa mecanismos para solventar esta necesidad.

Como se vio en capitulos anteriores, cuando programamos un servlet el contenedor se encarga del ciclo de vida del servlet y que este pueda atender las diferentes solicitudes por parte del cliente, en particular **Una sola instancia del servlet es creada durante la vida de una aplicacion java web y los multiples request de los clientes son atendidos en hilos separados**

![](http://snag.gy/5z2Os.jpg)

En particular cada hilo tiene a su vez un HttpSession asociado con el cual podremos programaticamente manejar variables (En adelante Atributos) que se mantendrian como areas de memoria *thread-safe*

A este espacio de trabajo se le conoce como *Scope* pues literalmente esta a alcance del tipo de objeto que declaremos en nuestro codigo.

El nivel mas general es el de aplicacion (En adelante 'Contexto') que indica que cualquier componente dentro de nuestra aplicacion web puede acceder para leectura y escritura (getter y setter) de atributos.

No olvides que la aplicacion web es un ambiente concurrente y por tanto los atributos a nivel de Contexto deben de implementar mecanismo de sincronizacion en escritura para evitar inconcistencia de datos.

Con el 'Scope de Session' tenemos la garantia de que los atributos setteados son thread-safe pues cada session es asignada a un usuario particular y la concurrencia aqui no probocaria inconcistencia en los atributos 'setteados' en este scope.

![](http://snag.gy/ojnXZ.jpg)


###HttpSession

Un objeto HttpSession puede mantener el estado de conversación entre las distintas solicitudes del mismo cliente.

:eyes: 
![](http://snag.gy/NlRhJ.jpg)

* Lo podemos utilizar para almacenar todo lo que se le devuelve al cliente en todas las solitudes que hace el cliente durante una sesión.

![](http://snag.gy/LGTfL.jpg)

Programaticamente lo que tenemos que hacer es:

* Damos un getSession() al request para crear una sesión, y el contenedor inicia todo, y no te preocupas por:
  + Generan el identificador de sesión único.
  + Hacer el nuevo objeto Cookie.
  + Asociar el ID de sesión con la cookie.
  + Establece la cookie en la respuesta

Ejemplo:

```java
HttpSession session = request.getSession();
```



:eyes: Si lo que quieres es que no se cree la session recuerda ocupar el metodo con parametro booleano false.
**HttpSession session = request.getSession(false);**

```java
public void doGet(HttpServletRequest request, HttpServletResponse 
response)throws IOException, ServletException {
   response.setContentType(“text/html”);
   PrintWriter out = response.getWriter();
   out.println(“test sessions<br>”);
   HttpSession session = request.getSession(false);
   if (session==null) {
       out.println(“no session was available”);
       out.println(“making one...”);
       session = request.getSession();
   } else {
       out.println(“there was a session!”);
   }
} 
```
_____________________________________

La siguiente es una lista de los metodos mas interesantes e importantes que tiene la Interface HttpSession

![](http://snag.gy/2iE0m.jpg)


**Contenedor hace todo el trabajo de las Cookies!**   :neckbeard:

* le tienes que decir al contenedor que quieres crear o usar una sesión.
* El contenedor se encarga de generar el ID de sesión, y crear un nuevo objeto Cookie.
* Completa el ID de sesión en la cookie, y el establece la cookie como parte de la respuesta.
* Y en las solicitudes posteriores, el contenedor recibe el ID de sesión de la cookie. 

```java
HttpSession session = request.getSession();
```

Le preguntas a la solicitud por una sesión, y el contenedor inicia todo, y no te preocupas por:

* Generan el identificador de sesión único.
* Hacer el nuevo objeto Cookie.
* Asociar el ID de sesión con la cookie.
* Establece la cookie en la respuesta

El siguiente codigo es un tipico ejemplo de como saber si una session ya existe

```java
public void doGet(HttpServletRequest request, HttpServletResponse response)throws IOException, ServletException {
    response.setContentType("text/html");
    PrintWriter out = response.getWriter();
    out.println("Test session attributes<br>");
    HttpSession session = request.getSession();
    if (session.isNew()) {
          out.println("This is a new session.");
    } else {
          out.println("Welcome back!");
    }
}
```

###¿Qué pasa Si el cliente no acepta cookies?

* La mayoría de los navegadores tienen las cookies habilitadas
* Pero esto no es seguro.
* Si las cookies no están habilitadas, significa que el cliente nunca se unirá a la sesión. 
* En otras palabras, el método isNew() siempre devolverá true.
* Un cliente con las cookies desactivadas ignorara las cabeceras de respuesta "Set-Cookie“. 


###Tecnica de URL rewriting (encodeURL)

* Si el cliente tiene deshabilitadas las cookies, puedes usar URL rewriting para resolver el problema.
* Es correcto agregar al final de la URL el ID de sesión.

ESto haria que idsession se agregue a la url al final como un parametro adicional


* URL rewriting solo se activa si las cookies fallan y solo si le dices que la en la respuesta agregue el ID a la URL.

```jva
public void doGet(HttpServletRequest request, HttpServletResponse 
response)throws IOException {
    response.setContentType(“text/html”);
    PrintWriter out = response.getWriter();
    HttpSession session = request.getSession();
    out.println(“<html><body>”);
    out.println(“<a href=\”” + response.encodeURL(“/BeerTest.do”) + “\”>click me</a>”);
    out.println(“</body></html>”);
}
```

* Agrega el ID de sesión a la URL.
* Se puede hacer URL rewriting con JSP, pero no se preocupen por eso aun.

Finalmente

* Si se quiere redirigir la petición a una URL diferente,  y se desea seguir utilizando la sesión.
* El método para cumplir con este objetivo es:

```java
response.encodeRedirectURL(“/BeerTest.do”)
```

###¿Cómo sabe el contenedor cuándo es seguro destruir la sesión?

* Los objetos de sesiones ocupan recursos. 
* No se desea que las sesiones permanezcan más tiempo del necesario. 
* El protocolo HTTP no tiene ningún mecanismo para que el servidor pueda saber que el cliente se ha ido. 
* Se desea que el contenedor reconozca cuando una sesión ha estado inactiva durante demasiado tiempo, y destruirla. 

HttpSession interface

* Cuando se llama a getSession() se obtiene una instancia de una clase que implementa la interfaz HttpSession

![Htttp-Session interfaz](www.fail.com)

Tres maneras para terminar la sesión:

* Se agoto el tiempo.
* Invocando invalidate() en el objeto de HttpSession
* El servidor esta caido.


###Configurar session timeout 

En el DD tiene prácticamente el mismo efecto que llamar setMaxInactiveInterval() para cada sesión que se crea.

```xml
<web-app ...>
   <servlet>
      ...
   </servlet> 
   <session-config>
   <session-timeout>15</session-timeout>
   </session-config> 
</web-app>
```

* El "15" es en cuestión de minutos. Esta dice que si el cliente no hace ninguna solicitud en este período de tiempo la sesión termina.

Configuración tiempo de espera para una sesión específica:

* Si desea cambiar el valor del tiempo de espera de sesión para una instancia determinada (sin afectar la duración de tiempo de espera para otra sesión en la aplicación):

```java
// El argumento del método es en cuestión de segundos
session.setMaxInactiveInterval(20*60);
```
________________________________________________________________
###Cookies:

* Aunque las cookies fueron diseñadas originalmente para apoyar el estado de las sesiones, se pueden utilizar las cookies para otras cosas.
* El servidor envía la cookie al cliente y el cliente devuelve la cookie cuando el cliente realiza una nueva solicitud.
* El intercambio de cookies es automático.
* Una cookie no vive más tiempo que la sesión, una vez que el cliente renuncia al navegador, la cookie desaparece.

* Se puede utilizar las cookies para el intercambia valores String nombre/valor entre el servidor y el cliente.
* Las cookies de sesión desaparecen cuando el navegador del cliente se cierra, pero se le puede decir a una cookie que permanezca en el cliente, incluso después de que el navegador se cerró.

![Cookie interfaz](www.fail.com)


```java
//La creación de una nueva cookie 
Cookie cookie = new Cookie(“username”, name);
///Establecer cuánto tiempo va a vivir la cookie en el cliente
cookie.setMaxAge(30 * 60);
///El envío de la cookie al cliente
response.addCookie(cookie);
///Obtener la cookie (s) a partir de la petición del cliente
Cookie[] cookies = request.getCookies();
for (int i = 0; i < cookies.length; i++) {
          Cookie cookie = cookies[i];
          if (cookie.getName().equals(“username”)) {
                String userName = cookie.getValue();
                out.println(“Hello “ + userName);
                break;
          }
}
```
 
