##Manejo de datos de un formularios y HttpSession

1. [Usando formularios HTML para recolectar datos del usuario y enviarlos a un servlet]()
1. [Como se envian los datos a un servlet]()
1. [Como programaticamente se reciben los parametros]()
1. [Entendiendo el uso de HttpSession]()
1. [Usar Cookies para el manejo de sesiones]()
1. [Usar la rescritura de URL's para manejo de sesiones]()

###Formularios y Servlets

Tipicamente una aplicacion web requiere de formularios como input por parte del cliente y servlets que procesen dichas entradas, validar, aplicar logica de negocio, almacenar datos en BD, redireccionar salidas, etc..

![](http://www.codejava.net/images/articles/javaee/servlet/handling-form/form%20submit%20workflow.png)

El siguiente es un ejemplo de formulario en html

```html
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

La siguiente es una lista de los metodos mas interesantes e importantes que tiene la Interface HttpSession

![](http://snag.gy/2iE0m.jpg)
