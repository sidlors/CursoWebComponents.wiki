###Etiquetas personalizadas (Custom Tags)

Las *standar action* de JSP  como *<jsp: useBean>* y *<jsp: getProperty>* acciones y las bibliotecas JSTL (Tag Library JSP Standard) son elementos ***tipo HTML*** para las operaciones comúnmente necesarios en una página JSP como ejecutar algunas funciones, acceder a los datos, el formato texto e incluir otras páginas JSP. 

Sin embargo, para una aplicación compleja, estas acciones genéricas pueden no ser suficientes. Tal vez lo que queremos es desarrollar acciones específicas de la aplicación. 

Afortunadamente, JSP es extensible y podemos crear nuestras propias etiquetas personalizadas para realizar ciertas operaciones. En este ejemplo, vamos a mostrar cómo crear y utilizar etiquetas personalizadas JSP.

Aqui se muestra el flujo de una solicitud a través de los siguientes componentes Web de Duke Librería: 

![](http://docs.oracle.com/javaee/5/tutorial/doc/figures/web-bookstoreRequestFlow.gif)


A diferencia de las etiquetas HTML que son interpretados por el navegador web, etiquetas JSP se interpretan en el lado del servidor en el servidor de aplicaciones (Tomcat, WebLogic, etc.) Cuando el motor JSP se encuentra con una etiqueta personalizada, ejecuta código Java que se ha especificado ir con esa etiqueta. JSP etiquetas mejora la separación de la lógica del programa y la lógica de presentación; en concreto, a la sintaxis de Java abstracción de HTML. Scriptlets que están escritos en Java y requieren el autor que esté familiarizado con la sintaxis de Java, mientras que las etiquetas son al estilo HTML no requieren conocimientos de Java. 

Por lo tanto, las etiquetas JSP son más convenientes para los desarrolladores de contenidos (diseñadores de arte, desarrolladores de HTML, y similares). La creación de etiquetas debe especificar cómo van a ser utilizados por el contenedor JSP. Para que funcione correctamente con una etiqueta, el tiempo de ejecución debe saber varias cosas sobre él, como lo que (si los hay) atributos tiene, y si tiene o no tiene un cuerpo. Esta información se pondrá a disposición del motor de tiempo de ejecución a través de un archivo XML estándar llamado un descriptor de biblioteca de etiquetas (TLD).

En este nuestro primer ejemplo es una aplicación soccer Trataremos de crear una etiqueta que de salida a un simple mensaje a la página("hello world".). El archivo TLD creado para la etiqueta HelloWorld se presenta a continuación:

**soccer.tld**

```xml
<taglib>	
	<tlib-version>1.0</tlib-version>
	<jsp-version>2.0</jsp-version>
	<short-name>Example TLD</short-name>
	<tag>
		<name>HelloWorld</name>
		<tag-class>com.javacodegeeks.examples.jspcustomtagexample.tag.HelloWorldTag</tag-class>
		<body-content>empty</body-content>
	</tag>
</taglib>
```