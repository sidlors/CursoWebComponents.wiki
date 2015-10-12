###Design Patterns J2EE

* [Patrones de diseño j2ee]()
* [MVC]()
* [Bibliografia]()

En el mundo real, las aplicaciones web pueden llegar a ser complejas. Un sitio web popular puede llegar a cientos de miles de visitas por día. Para hacer frente a este tipo de volumen, la mayoría de los sitios web grandes crean arquitecturas de hardware complejas en las que el software y los datos se distribuyen a través de muchas máquinas.
es decir ambientes distribuidos

Una arquitectura común ya está probablemente ya estemos muy familiarizados es hardware en capas o "niveles" de funcionalidad. Agregar más equipos(nodos) a un nivel que se conoce como la escala horizontal, y se considera una de las mejores maneras de aumentar el rendimiento.

![](http://snag.gy/BW9nh.jpg)

Como hemos visto, es muy común para una aplicación web que se compone de muchos tipos diferentes de componentes de software. La capa web con frecuencia contiene páginas HTML, JSP, servlets, controladores, componentes del modelo,
imágenes, y así sucesivamente. 

La capa de negocio puede contener EJB, aplicaciones legadas, registros de búsqueda JNDI, y en la mayoría de los casos los jdbc's de bases de datos.

Por lo tanto surge una necesidad:

![](http://snag.gy/Cx7Yq.jpg)


La buena noticia es que un montón de gente ha estado utilizando contenedores J2EE para resolver los mismos problemas que es probable nosotros encontraremos. 

la gente encontro "issues" recurrentes y llegaron a soluciones reutilizables para estos problemas(Patrones de Diseño). 

Estos patrones de diseño se han utilizado, probado y perfeccionado por otros desarrolladores, por lo que no tiene tenemos que reinventar la rueda.

 * Intercepting Filter
 * Model-View-Controller
 * Front Controller
 * Service Locator 
 * Business Delegate
 * Transfer Object.

###Obligaciones Comunes

El trabajo más importante para una aplicación web es proporcionar al usuario final una experiencia fiable, útil y correcta. En otras palabras, el programa debe satisfacer los requisitos funcionales, tales como "seleccionar un estilo de cerveza" o "añadir una cerveza a mi carrito". Una vez que se haya asegurado que el sistema es compatible con los casos de uso, lo más probable es que se tenga que hacer frente a otro conjunto de requisitos de los que suceden detras de escenas, es decir, **los requisitos no funcionales**

Aquí están tres de los más importantes requisitos no funcionales:

###Performance

Si nuestro sitio web es demasiado lento, podriamos(obviamente) perder usuarios. En este capítulo, vamos a ver cómo los patrones nos pueden ayudar a mejorar la experiencia de usuario y tener un rápido tiempo de respuesta, y cómo
los patrones pueden ayudar a nuestro sistema a admir un número mayor de usuarios simultáneos (rendimiento). 
(Más sobre esto cuando discutimos el Transfer Object.)

###Modularidad

Para que las diferentes piezas de nuestra aplicación se ejecuten en diferentes "cajas" al mismo tiempo, nuestro software va a tener que ser modular ... y lo modular en java es siempre un camino correcto.

###Flexibilidad, mantenibilidad y extensibilidad

Flexibilidad: necesitamos cambiar un sistema sin pasar por ciclos de desarrollo grandes. necesitamos
realizar "switchear" a modo "oferta por tiempo limitado" en un escenario de "venta del buen fin" :expressionless: 

O bien podemos encontrar un error en el nuevo componente y tener la necesidad de "switchear" al viejo componente temporalmente(muy comun entre cambios de ambientes :sweat_smile:).
***por tanto necesitamos que nuestra aplicacion sea flexible.***

Mantenibilidad: Es posible que tengamos que cambiar de base de datos, y actualizar la aplicacion rápidamente. talvez encontramos bugs y la necesitamos depurarlos lo antes posible. 
Los administradores pueden decidir reestructurar el nombrando de servicio, y tendriamos que ajustar, ya!
***Necesitamos que nuestra aplicación sea fácil de mantener.***

Extensibilidad: Los chicos de marketing podrían necesitar una nueva característica para ñps cliente. nuestros usuarios podrían demandar apoya para una nueva característica en su navegadores. 
***el sistema necesita que sea extensible!***

Los patrones de diseño J2EE se basan fuertemente en los principios comunes que ya deberiamos conocer o al menos entender:

1. Codificar interfaces 
2. Separación de labores y cohesión
3. Esconder complejidad
4. Bajo acoplamiento
5. Aumentar el control declarativo (DD web.xml)


###El modelo MVC

MVC es un patrón de diseño, que se ubica en la categoría de patrones arquitectónicos; este patrón se especifica bajo la proposición de dividir la aplicación en tres tipos de elementos, el modelo, las vistas (GUIs) y controladores. Estos elementos están separados por límites abstractos lo que convierte a MVC más paradigma que patrón, ya que la comunicación entre sí a través de esos límites no se especifica más. 

![](https://ingeniods.files.wordpress.com/2013/10/2013-10-02_12h23_58.png?w=655)


MVC define la separación de estos tres tipos de elementos:

Modelo: elementos (objetos) que contienen los datos y definen la lógica para manipular dichos datos. A menudo los objetos tienen una naturaleza reutilizable, distribuida, persistente y portátil para una variedad de plataformas.

Vista: hace referencia a los elementos que representan algo visible en la interfaz de usuario, por ejemplo, un panel o botones. Con el fin de mostrar datos de los objetos de modelo es posible que desee crear sus propios objetos personalizados, como un gráfico, por ejemplo.

Controlador: actúa como un mediador entre los objetos del modelo y la vista . Un objeto Controller comunica datos de ida y vuelta entre los objetos del modelo y de la vista. Un controlador también realiza todas las tareas específicas de la aplicación, tales como la entrada del usuario o la carga de procesamiento de datos de configuración. Por lo general un se puede ver un controlador por aplicación o ventana, en muchas aplicaciones, el controlador está estrechamente acoplado a la vista. Dado que los controladores son específicos de aplicaciones por lo general es muy difícil encontrar reutilización en otras aplicaciones.

![](http://snag.gy/FCXuz.jpg)

##Aplicaciones Empresariales

> 
"Muchas personas escriben software, y a todos nos llaman desarrolladores de software. Sin embargo, hay
tipos distintos de software, cada uno de los cuales tiene sus propios desafíos y complejidades. Esto sale cuando hablo con algunos de mis amigos en el campo de las telecomunicaciones. En cierto modo, las aplicaciones empresariales son mucho más fácil que las telecomunicaciones en software no tenemos problemasmuy duros cd multithreading, y no tenemos hardware y software de integración. Pero en otros aspectos es mucho más dificil. Las aplicaciones empresariales a menudo tienen datos y un montón de datps complejos a trabajar, junto con las reglas de negocio que no todas son de razonamiento lógico.
> 
Aunque algunas de las técnicas y los patrones son relevantes para todo tipo de software, muchos de ellos son relevantes para una sola rama en particular.
> 
En mi carrera me he concentrado en las aplicaciones empresariales, por lo que mis patrones [aquí]() son todos acerca de eso. (Otros términos para aplicaciones empresariales incluyen "sistemas de información" o, para aquellos con una larga memoria, "procesamiento de datos".) Pero lo que quiero decir con el término ***aplicación empresarial*** 
> 
No puedo dar una definición precisa, pero yo puede dar una idea de lo que quiero decir.
> 
Voy a empezar con ejemplos. Las aplicaciones empresariales incluyen nómina, registros de pacientes, seguimiento del envío, análisis de costo, la puntuación de crédito, seguros, cadena de suministro, contabilidad, servicio al cliente, divisas.etc...
> 
Las aplicaciones empresariales no incluyen la inyección de combustible autotriz, procesadores de texto, los controladores de ascensores, controladores químicos de plantas, centrales telefónicas, sistemas operativos, compiladores, o juegos. 
> 
Los datos son en si la parte mas importante de este tipo de software, Incluso si hay un cambio fundamental en la empresa que instala una nueva aplicación para manejar un trabajo, los datos tienen que migrar a la nueva aplicación"

[Martin Fowler Patterns of Enterprise Application Architecture](Module5#bibliografia-del-capitulo)

Siguiendo con esta escueta pero interesante precision del autor podremos imaginar que a su vez la plataforma Java EE 6 nos sumerge a teconologias como RMI, JNDI, Objetos reomotos, que una vez aplicados, pueden llegar a ser un poco complejos de implementar, por lo cual el enfoque de los patrones de diseño para J2EE a su vez requieren que entendamos los siguientes conceptos

###¿Cómo se  manejan los objetos remotos?

Las cosas son bastante simple cuando todos los componentes de aplicaciones web (modelo, vista, controlador) están en el mismo servidor, se ejecuta enla misma JVM. Es simplemente un pojo obtener una referencia, llame a unmétodo. Pero Kim y Rachel ahora tienen que averiguar qué hacen cuando sus componentes del modelo son remotas a la aplicación web

###JNDI y RMI, una visión general rápida

Java y J2EE proporcionan mecanismos que manejan dos de los la mayoría de las dificultades comunes que surgen cuando los objetos tienen que comunicarse a través de una red de localización de objetos remotos,
y gastos de toda la red de bajo nivel de comunicación / IO entre los objetos locales y remotos. (En otras palabras, la forma de encontrar objetos remotos y cómo invocar sus métodos.)

###JNDI en pocas palabras

JNDI significa java name directory interface, y es una API para el acceso por nomenclatura a servicios de un directorio. JNDI brinda una red de una ubicación centralizada para encontrar cosas. Si tienes objetos que desee otra los programas de la red para encontrar y acceso, registrar sus objetos con JNDI. Cuando alguna otra programa quiere usar sus objetos, que programa utiliza JNDI para mirar hacia arriba.

JNDI fabrica componentes re ubicación de la red Más fácil. Una vez que haya reubicado un componente, todo lo que necesita que hacer es decirle a JNDI la nueva ubicación. De esta manera, otra componente cliente sólo necesita saber cómo encontrar JNDI, sin saber a dónde los objetos registrados en JNDI se encuentra realmente.

Por lo tanto, tenemos que mover algunos de nuestros componentes del modelo de descuento
del hardware del servidor web y a los servidores de nivel empresarial.

sabemos que no será la ultima vez... :sunglasses: 

###RMI en pocas palabras

RMI significa Invocación Remote Method, un mecanismo que simplifica enormemente el proceso de obtención de
objetos que se comunican a través de una red. Pasar la pagina y haremos una actualización rápida, en caso de que usted es un poco oxidado. ¿Por qué pensar en RMI aquí? Porque va a ayudar a hacer dos de los patrones de diseño J2EE más fácil de entender y apreciar.

RMI hace la vida más fácil

queremos que los objetos se comuniquen a través de la red. En otras palabras, queremos que un objeto en
una JVM haga una invocación de método a un objecto remoto (es decir, un objeto en una diferente JVM), pero
desea pretender que se está invocando al método en un objecto local comun y corriente. Eso es lo RMI nos da
la capacidad de fingir (casi) que estamos haciendo una llamada al método local de un java tradicional.

Expectativa:

![](http://snag.gy/fooS3.jpg)

Realidad:


###Bibliografia del capitulo

[Patterns of Enterprise Application Architecture](Bibliografia#patterns-of-enterprise-application-architecturegratis)

por Martin Fowler, David Rice, Matthew Foemmel, Edward Hieatt, Robert Mee,

Editorial Randy Stafford Addison Wesley November 05, 2002

ISBN : 0-321-12742-0

