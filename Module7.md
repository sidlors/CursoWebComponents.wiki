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
		<name>exitoTransaccion</name>
		<tag-class>com.javacodegeeks.examples.jspcustomtagexample.tag.ExitoTransaccionTag</tag-class>
		<body-content>empty</body-content>
	</tag>
</taglib>
```


Las Tags se configuran en un **descriptor de la biblioteca** que deben tener la extensión .tld  y deben ser colocado en el directorio WEB-INF/ del archivo WAR o en algun subdirectorio del directorio INF-META

El archivo TLD contiene la definición de una única biblioteca de etiquetas y una o más definiciones de la etiqueta. Definición de etiqueta simple, encerrado dentro de un cuerpo de <tag> y debe contener el nombre de la etiqueta y de la clase de *handler*. 

La clase de *handler* **ExitoTransaccionTag.java:**

```java
package sl314.tag;

import java.io.IOException;

import javax.servlet.jsp.JspException;
import javax.servlet.jsp.JspWriter;
import javax.servlet.jsp.tagext.SimpleTagSupport;

public class ExitoTransaccionTag extends SimpleTagSupport {

	@Override
	public void doTag() throws JspException, IOException {
		final JspWriter out = getJspContext().getOut();
		out.println( "Tu operacion fue registrada con exito!" );
	}
}
```


La especificación JSP 2.0 introdujo clase SimpleTagSupport. La clase SimpleTagSupport implementa la interfaz Tag Simple y añade métodos de conveniencia adicionales, incluyendo métodos get para las propiedades en Tag simple. Para escribir una etiqueta personalizada, puede simplemente extender la clase SimpleTagSupport y reemplazar el método doTag (). SimpleTagSupport proporcionar un método getJspContext () a través del cual podemos tomar objeto JspWriter y escribir datos a la respuesta.


En la página JSP, declaramos la biblioteca de etiquetas poniendo Directiva "taglib" con un prefijo personalizado al principio del archivo JSP. La propiedad URI hace referencia a la ubicación de la biblioteca.

El cliente de la tag que creamos sera **success.jsp:**

```jsp
<%@ taglib prefix="jgc" uri="WEB-INF/custom.tld"%>

<?xml version="1.0" encoding="ISO-8859-1" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1" />
	<title>Jsp Custom Tag Example</title>
</head>
<body>
	<jgc:exitoTransaccion/>
</body>
</html>
```


