###Etiquetas personalizadas (Custom Tags)


Describiermos las tareas involucradas en la definición de etiquetas simples. las tareas utilizando extractos de la versión JSP de aplicación de librería de Duke reescrito para aprovechar varias etiquetas personalizadas:

Una etiqueta de catálogo para la prestación del catálogo de libros etiqueta A fecha Envio para la prestación de la fecha de envío de un ordenar una biblioteca de plantillas para asegurar una apariencia común entre todas las pantallas y componer pantallas de trozos de contenido La biblioteca de etiquetas tutorial plantilla define un conjunto de etiquetas para la creación de una plantilla de aplicación.

La plantilla es una página JSP que tiene marcadores de posición para las partes que tienen que cambiar con cada pantalla. Cada uno de estos marcadores de posición se conoce como un parámetro de la plantilla. Por ejemplo, una simple plantilla podría incluir un parámetro de título para la parte superior de la pantalla generado y un parámetro de cuerpo para hacer referencia a una página JSP para el contenido personalizado de la pantalla. La plantilla se ha creado usando un conjunto de etiquetas anidadas (definición, pantalla y parámetros) que se utilizan para construir una tabla de definiciones de pantalla para la librería de Duke. Una etiqueta de inserción para insertar los parámetros de la tabla en la pantalla. 

Aqui se muestra el flujo de una solicitud a través de los siguientes componentes Web de Duke Librería: 

![](http://docs.oracle.com/javaee/5/tutorial/doc/figures/web-bookstoreRequestFlow.gif)

tut-install / javaeetutorial5 / examples / web / bookstore3 / web / template / template.jsp, que determina la estructura de cada pantalla. Se utiliza la etiqueta de inserción para componer una pantalla de subcomponentes. tut-install / javaeetutorial5 / examples / web / bookstore3 / web / template / screendefinitions.jspf, que define los subcomponentes utilizados por cada pantalla. Todas las pantallas tienen la misma bandera pero diferente título y el cuerpo de contenido (especificado por la columna de páginas JSP en la Figura 5-1). tut-install/javaeetutorial5/examples/web/bookstore3/src/java/com/sun/bookstore3/dispatcher/Dispatcher.java, un servlet, que procesa las solicitudes y contratos a plazo a template.jsp.
