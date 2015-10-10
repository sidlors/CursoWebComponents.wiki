* [JSP un hibrido html/java maravilloso]()
* [JSP y su ciclo de vida](Module6#jsp-a-servlet-y-ciclo-de-vida)
* [Objetos(variables) implicitas en un JSP](Module6#objetos-implicitos-en-un-jsp)

###JSP el Hibrido HTML/Java

Nos surgen las siguientes necesidades en el desarrollador de aplicaciones Java Web

* Necesitamos usar 'algo' mas practico para generar salida html quemandar HTML en un servlet usando PrintWriter println().
* La buena noticia es que en existe un componente de JAVA EE llamado JSP que nos permite mezclar codigo tradicional Java y html con el uso del tag **scriptlet** <% ... %>
* adicionalmente existen otras tag de jsp para brindarle versatilidad a nuestra construccion de paginas dinamicas html/jsp

###jsp a servlet y ciclo de vida

El contenedor mira tu JSP, la traduce a código fuente de Java, lo compila y pone a atender request de los clientes, bajo los mismos principios que hemos aprendido en Servlets

![](http://snag.gy/BZP1p.jpg)

El Container toma lo escrito en un JSP, se traduce en un archivo fuente(.java) y a continuación lo compila que en una clase de servlet. 

El Contenedor de carga la clase del servlet, lo instancia (llama al new del servlet) y lo inicializa, una vez inicializado crea un subproceso(un hilo o *thread*) independiente para cada solicitud, y llama al método de servicio del servlet.

Por ejemplo, cuando usamos <%= %> (En adelante **Expression**) lo que haria ese motor de parseo jsp to java code seria lo siguiente:

![](http://snag.gy/OHgP7.jpg)

El tercer tag jsp es la **directiva** representada como <@... > que indica al parser de jsp alguna *meta-instuccion* que debera considerar prioritariamente para la transcripcion del jsp a .java, los imports por ejemplo que en java indican los paquetas de las clases a referenciar en el codigo serian declarados asi en un jsp:

<@ import java.util.List>

La declaración (**declarative**)  <%! ... %> es un tag que nos servirá para declarar en él variables y/o métodos que queramos tener a nivel de clase una vez que el jsp es traducido a dicha clase.

Cualquier cosa entre las etiquetas <%! y%> **se añade a la clase fuera del método de servicio**. Eso significa que podemos si quisiéramos también declarar variables y métodos estáticos con la palabra *static*

![](http://snag.gy/0JGg7.jpg)

Ejemplo de declaración de métodos

![](http://snag.gy/HQzGl.jpg)

:memo: 

En teoría, sí, se podría definir otros miembros, incluyendo las clases internas, pero 99,9999% de las veces se suele usar la declaración (<%! ...%>) para declaraciones de métodos y variables.

:eyes:

Todo lo que necesitas saber es el comportamiento de cada tipo de elemento (scriptlet, directiva, declaración, etc.)

La única otra cosa que hay que saber sobre el código generado son los tres métodos de ciclo de vida JSP: 
jspInit (), jspDestroy() y _jspService ().

###Objetos implicitos en un JSP

Existen los siguientes objetos implicitamente declarados en todo jsp, basta pues con recordad el nombre de la variable pre-cargada en todo jsp para hacer uso de sus metodos

![](http://snag.gy/3DWTh.jpg)

###Ciclo de vida del JSP y parámetros de inicializacion

Si se desea podemos sobreescribir el método jspInit(), el contenedor llama a este método en el inicio de la vida de este jsp ya como un servlet.

considera el siguiente ejemplo y sus indicaciones

![](http://snag.gy/jY2B2.jpg)


En el método *jspInit()* se puede hacer ya el llamado a *getServletConfig()* y *getServletContext()* por ejemplo para leer los init params para un JSP ya que prácticamente dichos parametros se declaran igual que un servlet. La única diferencia es que tenemos que agregar una etiqueta <jsp-file> elemento dentro de la etiqueta <servlet> del web.xml.

![](http://snag.gy/rmFyM.jpg)

###Formas de settear Atributos a diferentes scopes en jsp y servlets

![](http://snag.gy/w19r2.jpg)

La operación inversa, el get de los atributos seria de la misma forma o usando que es algo como un comodin que busca scope por scope el atributo requerido **PageContext** obtiene los atributos de cualquier scope, incluyendo
el scope de página **PageContext** para atributos vinculados a la pagina

![](http://snag.gy/sW7gQ.jpg)






