##Manejo de datos de un formularios y HttpSession

1. [Usando formularios HTML para recolectar datos del usuario y enviarlos a un servlet]()
1. [Como se envian los datos a un servlet]()
1. [Como programaticamente se reciben los parametros]()
1. [Entendiendo el uso de HttpSession]()
1. [Usar Cookies para el manejo de sesiones]()
1. [Usar la rescritura de URL's para manejo de sesiones]()


###HttpSession

Un objeto HttpSession puede mantener el estado de conversación entre las distintas solicitudes del mismo cliente.

* Lo podemos utilizar para almacenar todo lo que se le devuelve al cliente en todas las solitudes que hace el cliente durante una sesión.

![](http://snag.gy/LGTfL.jpg)

Solo recuerda que el uso de HttpSession implica lo siguiente:

* Le tienes que decir al contenedor que quieres crear o usar una sesión. (HttpSesion session = new HttpSession())
* El contenedor se encarga de generar el ID de sesión, y crear un nuevo objeto Cookie.
* Completa el ID de sesión en la cookie, y el establece la cookie como parte de la respuesta.
* Y en las solicitudes posteriores, el contenedor recibe el ID de sesión de la cookie


