###Practica 6 

###Custom Tags

Vamos a continuar con el proyecto Soccer que hemos venido trabajando

1.- Creamos nuestra TLD

***Soccer/web/WEB-INF/tlds/soccer.tld***

```xml
<?xml version="1.0" encoding="UTF-8"?>
<taglib version="2.1" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-jsptaglibrary_2_1.xsd">
    <tlib-version>1.0</tlib-version>
    <short-name>soccer</short-name>
    <uri>/WEB-INF/tlds/soccer</uri>
    <tag>
        <name>exitoTransaccion</name>
        <tag-class>sl314.tag.ExitoTransaccionTag</tag-class>
        <body-content>empty</body-content>
    </tag>
</taglib> 
```

2.- Nuestro manejador de la etiqueda

Soccer/src/java/sl314/tag/ExitoTransaccionTag.java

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
		out.println( "Se registro Correctamente, regresa al menu y consulta nuevamente" );
	}
}
```

3.- Finalmente el jsp que hara uso de esta etiqueta

Soccer/web/success.jsp

```jsp
<%@taglib prefix="soccer" uri="/WEB-INF/tlds/soccer.tld"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<?xml version="1.0" encoding="ISO-8859-1" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Successful!!</title>
    </head>
    <body>
        <h1>Successful</h1>
        
        <soccer:exitoTransaccion/>
        <a href="../index.jsp">Menu</a>
    </body>
</html>

```

Sigue el siguiente video:

[VER VIDEO](http://sidlors.x10host.com/practica6/practica6.htm)


