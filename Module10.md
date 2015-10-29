#Seguridad en JAVA EE

###Objetivos 

* Describir las fallas comunes en materia de seguridad 
* Obligar al usuario a que inicie sesión antes de acceder a páginas específicas en la aplicación web 
* Describir el modelo de seguridad de Java EE 
* Requerir SSL comunicación cifrada para ciertas URLs o servlets

Si nuestra aplicación utiliza datos que son privados de la empresa o de nuestros usuarios, ¿Cómo podriamos estar seguros de que los usuarios malintencionados no pueden acceder de manera inapropiada o modificar esos datos?
__________________________________________________
###Consideraciones de seguridad

* Garantizar la No injeccion de código y datos
* El cifrado de datos en tránsito por la red
* Autenticación y autorización de usuarios

###Características de seguridad de Java EE

* Portátil, sin referencia directa al ambiente
* Declarativo, puede ser manejado programáticamente
* Basado en la api de [JAAS](http://www.javaworld.com/article/2074873/java-web-development/all-that-jaas.html)
* Usa JAAS para la interoperabilidad de tecnoligias java
* El modelo de seguridad es de punto a punto haciendo uso de credenciales donde sea necesario

_________________________________________________________

###Conceptos de Seguridad

La seguridad de Java EE da soporte a conjunto de funcionalidades de tipo seguridad a una aplicacion JEE.

Estas capacidades incluyen la **autenticación**, **autorización**, **integridad de datos** y **seguridad del transporte**. 

Debemos conocer los siguientes términos:

**usuario** es una identidad individual, que se define en el almacenamiento identidad. El almacenamiento que puede ser un RDBMS, archivo plano o un servidor LDAP. Contiene atributos de usuario como nombre de usuario y contraseña. 

**Grupo** es un conjunto de usuarios clasificados con un conjunto de características comunes que por lo general conducen a un conjunto de permisos comunes y niveles de acceso. 

**Realm** (Reino de Seguridad) es el canal de acceso para el servidor al almacenamiento que contiene la autenticación del usuario y agrupacion de la información de este. 

**Rol** es un concepto Java EE para definir niveles de acceso. Un desarrollador de aplicaciones Java EE especifica qué funciones pueden acceder a qué conjunto de las funcionalidades de la aplicación. Estos roles son entonces asignados a usuarios y grupos. **los archivos de configuración de roles son específicos en cada application server**

**Principal** es una identidad con credenciales conocidos que se pueden autenticar usando un protocolo de autenticación. JAAS  autentica usuarios y empaqueta las credenciales como Principal, dicho de otra manera resultado de manear la fuente de usuarios a Java

Una **credencial** contiene o información de referencias utilizado para autenticar a un director de servicios de productos de Java EE. Contraseña es una credencial simple que se usa para la autenticación. Diferentes servidores de aplicaciones utilizan diferentes métodos para asignar usuarios, grupos y roles entre sí.

![](http://snag.gy/uWdd8.jpg)


##Autenticación y autorización en el módulo Web

En el módulo Web podemos aplicar la autenticación, autorización y encriptación de nivel de transporte utilizando las anotaciones y con el descriptor de despliegue.

:eyes: Ejemplo: 

El siguiente fragmento indica al servidor de aplicaciones para que sólo se administre acceder a recursos que *matchen* con una url /mgr/* en nuestra aplicación web URL.

```xml
<security-constraint>
    <display-name>mgr resources</display-name>
    <web-resource-collection>
        <web-resource-name>managers</web-resource-name>
        <description/>
        <url-pattern>/mgr/*</url-pattern>
        <http-method>GET</http-method>
        <http-method>PUT</http-method>
        <http-method>POST</http-method>
    </web-resource-collection>
    <auth-constraint>
       <description/>
       <role-name>manager</role-name>
    </auth-constraint>
</security-constraint>
<security-role> 
     <description>All Manager</description> 
     <role-name>manager</role-name> 
</security-role>
```

Con estas lineas en el DD hemos definido un constraint de seguridad, definimos un conjunto de recursos  
potegidos con la url  '/mgr/* y además se define una restricción sobre los métodos GET, PUT, y POST. Luego dimos el rol de manager para acceder dichos recursos. 

En el URL pattern puede especificar cualquier cosa, desde un Servlet hasta un conjunto de archivos JSP. ademas podemos incluir tantos roles en el  elemento *auth-constraint* como  necesitemos.

Cualquier rol de seguridad referenciado en la etiqueta *<auth-constraint>* debe definirse utilizando una etiqueta *</security-role>*  como lo hicimos para el rol *manager*.


###Autenticación del caller

Hasta ahora hemos dicho qué rol tiene acceso al a un recurso protegido, pero todavía es necesario que el servidor de aplicaciones sepa cómo autenticar los usuarios y más tarde cómo determinar que rol tiene el usuario asociado.

Los contenedores Java EE proporcionan algunos mecanismos de autenticación estándar para usar en los módulos web. Estos métodos con su especificación nombres son los siguientes

* BASIC 
   + No implementa logout
   + No hay control sobre ventana de inicio de sesion
   + Requiere HTTPS para proteger la contraseña
* DIGEST
    + No implementa logout
    + No hay control sobre la ventana de inicio de sesion
    + Protege contraseña en el medio, pero no en el servidor 
* FOMUMARIO (FORM)
    + Soporta mecanismos de logout 
    + Control completo sobre ventana de login
    + Requiere HTTPS para proteger la contraseña 
* CLIENTE (CLIENT-CERT)
    + Requiere que el cliente tenga un certificado de clave pública 
    + Puede ser muy seguro
    + Por lo general sólo se utiliza para business-to-business


###Basic & Digest

Los  Basic & Digest inician una autenticación básica HTTP  por lo general el cliente Web (Navegador) muestra el diálogo estándar para recoger el nombre de usuario y la contraseña. La única diferencia es que cuando
utilizando DIGEST, el cliente envía un resumen(ofuscacion) de la contraseña en lugar de enviar en texto plano. 

Para utilizar cualquiera de estos métodos sólo tenemos que incluir la siguiente fragmento en el web.xml

```xml
<login-config>
    <auth-method>BASIC</auth-method>
    <realm-name>file-realm</realm-name>
</login-config>
```

###Client-Cert (Certificado del cliente)

En el método CLIENTE-CERT, los clientes autentican el servidor preguntando al servidor por su certificado digital y el servidor también pide al cliente que proporcione su certificado digital para autenticar su identidad. En este modo no se requiere nada, excepto que el cliente y el servidor debe tener un certificado expedido por una autoridad de certificación de confianza para el otro lado.

###Método FORM

Finalmente el método FORM permite que al desarrollador tener más control sobre autenticación, deja que les proporcionan sus propias credenciales recoger páginas. Así que, básicamente, crear una página de inicio de sesión y de inicio de sesión-err y dejamos que el servidor de aplicaciones utilizar estas páginas para recoger las credenciales de usuario y verificarlas. Para usar este método se debe incluir el siguiente fragmento de código en el archivo web.xml


```xml
<login-config>
    <auth-method>FORM</auth-method>
    <realm-name>file-realm</realm-name>
    <form-login-config>
       <form-login-page>auth/login.jsp</form-login-page>
       <form-error-page>auth/login-error.jsp</form-error-page>
    </form-login-config>
</login-config>
```

El contenido mas simple para dicho formulario mapeado en nuestro ejemplo a "auth/login.jsp" sería:

```jsp
<form action=”j_security_check” method=”POST”>
   <input type=”hidden” name=”A” value=”1”>
   <input type=”hidden” name=”B” value=”2”>
</form>
```

La página de login-error.jsp puede contener cualquier tipo de información que considere necesaria para que los usuarios entiendan que siempre equivocada credenciales y pueden probablemente recuperar la contraseña y así sucesivamente.


###Descriptor de Despliegue Especifico

Hasta ahora hemos dicho como configurar roles que tengan acceso al recurso protegido, pero todavía **necesitamos que el servidor de aplicaciones sepa cómo autenticar los usuarios y con ellos sepa qué roles tiene el usuario.**

Ahora es el momento de dejar que el servidor de aplicaciones sepa donde los usuarios y sus credenciales se almacenan para hacer el match que  autenticaría las credenciales recibidas y decidir si el usuario es auténtico o no. Aqui es es donde descriptor de despliegue específico del proveedor entra en juego. 

Básicamente tenemos que asignar los papeles que utilizamos en la implementación estándar descriptor de usuarios y grupos (en algunos casos de usuarios y roles definidos) en el **REALM**. 

Cada proveedores utiliza diferentes elementos de configuración para asignar roles a usuarios individuales y a  grupos de usuarios en el REALM. 

Los siguientes fragmentos de codigo muestra cómo un rol se puede asignar a los usuarios y/o grupos en diferentes application servers


GlassFish: (sun-web.xml)

```xml
<security-role-mapping>
<role-name>manager</role-name>
<principal-name>JoneDoe</principal-name>
<group-name>managers</group-name>
</security-role-mapping>
```

Geronimo: (geronimo-web.xml)

```xml
<security-realm-name>file-realm</security-realm-name>
<security>
 <role-mapping>
  <role role-name=”manager”>
    <principal class=”org.apache.geronimo.security.realm.providers.GeronimoUserPrincipal” name=”JohnDoe” /> 
    <principal class=”org.apache.geronimo.security.realm.providers.GeronimoGroupPrincipal” name=”managers” /> 
  </role> 
 </role-mapping> 
</security> 
```

El reino necesita ser creado a nivel superior mediante la consola de administración del servidor de aplicaciones o puede ser añadido a la aplicación web como un módulo de despliegue. El uso de la segunda manera, el reino de seguridad se aplicaría en el deploy y será borraria cuando se haga undeploy la aplicación.

JBoss: jboss-web.xml

En el caso de  Jboss es diferente porque JBoss utiliza el concepto de "dominio de seguridad" que se define en un archivo jboss-web.xml  independiente y se encuentra en el directorio **conf** de instancia de servidor. Siguiendo elemento se utiliza para especificar el dominio de seguridad.


```xml
<security-domain>java:/jaas/jboss-sec-domain</security-domain>
```


Para el servidor de aplicaciones JBoss algunos de la declaración que especificamos en *-web.xml son trasladas al login-config.xml que incluye tanto las asignaciones de roles y definición del reino de seguridad. 

Un dominio de seguridad se puede implementar con la aplicación en sí misma o puede ser definido en el archivo de inicio de sesión-conf.xml global. Una definición de dominio de seguridad de la muestra se muestra [aquí]


```xml
<application-policy name=”jboss-sec-domain”> 
<authentication> 
<login-module code=”org.jboss.security.auth.spi.DatabaseServerLoginModule” flag=”required”> 
  <module-option name=”dsJndiName”>java:/user-data-source</module-option> 
  <module-option name=”principalsQuery”>select passwd from users where userid=?</module-option> 
  <module-option name=”rolesQuery”>select roleid, ‘Roles’ from roles where userid=?</module-option> 
</login-module> 
</authentication> 
</application-policy>
```

Este ejemplo especifica que el tipo de dominio almacena en una base de datos la información del usuario que es accedida por un datasource llamado *user-data-source* los otros dos elementos especifican cómo un nombre de usuario se puede buscar en la tabla de usuarios y cómo los roles asociados se pueden extraer de la tabla de roles.

Hasta ahora hemos especificado cómo podemos realizar la autenticación utilizando las características del contenedor proporcionado. Ahora necesitamos llevar a cabo el control de acceso o autorización.


##Enforcing Encrypted Transport

La seguridad del transporte asegura que nadie puede manipular los datos que se envían a un cliente o los datos que recibimos de un cliente. Especificación Java EE nos permite cumplir la seguridad del transporte en dos niveles.


* CONFIDENCIAL: Mediante el uso de SSL, este nivel garantiza que nuestros datos se cifran de modo que no puede ser descifrado por terceros y los datos permanecen confidenciales. 
* INTEGRAL: Mediante el uso de SSL, este nivel garantiza que los datos no serán modificados en tránsito por terceros. 
* NONE: Este nivel no se aplica SSL, y permite que el transporte de datos suceda como de costumbre.


Podemos reforzar la seguridad del transporte en el DD (web.xml) utilizando el elemento ***user-dataconstraint*** que debemos colocar dentro de la etiqueta ***security-constrain*** que contiene el recurso que necesitan transportar con protección. Por ejemplo, podemos añadir el siguiente fragmento dentro del DD para hacer cumplir el uso de SSL cuando el usuario accede a administrar los recursos

```xml
<user-data-constraint>
<transport-guarantee>CONFIDENTIAL</transport-guarantee>
</user-data-constraint>
```

Cuando especificamos CONFIDENCIAL o INTEGRAL  en el nivel de transporte , el servidor de aplicaciones utilizará su listener HTTPS (HTTP SSL activado) para comunicarse con el cliente. Diferente servidores de aplicación utilizan una variedad de formas de definir y configurar su HTTPS listener. Cada listener tendrá un puerto dedicado, en glassfish 8080 para HTTP y 8181 para HTTPS.

###Otros elementos de seguridad de aplicaciones Web descriptores de despliegue


Otros elementos que podemos utilizar en el web.xml para fines de seguridad se enumeran en la siguiente lista

**security-role:** Cada función debe ser referenciado en una etiqueta de seguridad en funciones antes de que pueda ser utilizado en el elemento de autenticación en restricciones de seguridad en restricciones.


```xml
<security-role>
  <description>All Managers </description>
  <role-name>Manager</role-name>
</security-role>
```

**session-config:** sirve para especificar durante cuánto tiempo debe permanecer una sesión válida. 

```xml
<session-config>
  <session-timeout>120</session-timeout>
</session-config>
```
**run-as:** Para utilizar una función interna específica para cualquier saliente llamada del servlet.

```xml
<run-as>
   <role-name>internal_role</ role-name>
</run-as>
<!--Este elemento reside dentro de la etiqueta Servlet-->
```

**security-role-ref:** Podemos colocar un alias a un rol con un título más significativo y luego vincular el alias al reino de seguridad utilizando este elemento.

```xml
<security-role-ref>
   <role-name>mid_level_managers</role-name>
   <role-link>manager</role-link>
</security-role-ref>
```

###El uso de anotaciones para reforzar la seguridad en los módulos Web

Podemos utilizar anotaciones para reforzar la seguridad en un módulo Web. por ejemplo, podemos especificar qué roles pueden acceder a un servlet añadiendo algunas anotaciones en el servlet o podemos marcar un método en un Servlet indicando que no se puede acceder a él. Lista de todos Java EE 6 anotaciones y sus descripciones están disponibles a continuacion.

|Anotacion| Uso |
|---|---|
|@DeclareRoles|Antes de hacer referencia a algún rol este debe ser definido. @DeclareRoles actúa como el elemento security-rol del web.xml, ya que  definine roles utilizados en la aplicación|
|@RunAs|Especifica el rol run-as para el componente dado|
|@ServletSecurity|@ServletSecurity pueder opcionalmente tener un @HttpMethodConstraint y @HttpConstraint como parámetros. @HttpMethodConstraint es un array donde se especifican los métodos HTTP con restricción específica, mientras que @HttpConstraint especifica la protección para todos los métodos HTTP restantes que son no especificados en el HttpMethodConstraint.|
|@PermitAll|Permitir que los usuarios con cualquier rol puedan acceder al método dado, usado en EJBs o Servlets|
|@DenyAll|Si se colocan a nivel de método, nadie puede acceder a ese método. En el caso de ser anotado a nivel de clase entonces todos los métodos de un EJB anotada que sean accesibles para todos roles menos que un método se anota con una anotación de @RolesAllowed|
|@RolesAllowed|En caso de anotación nivel de método, permite que los roles incluidos para invocar el método. En caso de anotación nivel de clase, todos los métodos del EJB anotados son accesibles a los roles incluidos a menos que el método que se anota con un conjunto diferente roles utilizando en la anotacion anotación RolesAllowed|

Cada una de estas anotaciones pueden ser colocadas en diferentes objetivos: métodos, clases o ambos, y en diferentes componentes Java EE, como Servlets y EJB. 

A contininuacion se muestran qué tipo de objetivos soportan cada una de estas anotaciones

|Anotacion|Target | Componente|
|---|---|---|
|@DeclareRoles|Class|EJB, Servlet|
|@RunAs|Class|EJB, Servlet|
|@ServletSecurity|Class,Method|Servlet|
|@PermitAll|Class|EJB|
|@DenyAll|Method|EJB|
|@RolesAllowed|Class,Method|EJB|

> Anotación aplicado en un método sobreescriben la anotacione(si es que existe) escrita a nivel de clase

###Seguridad Programático en el módulo Web

Podemos acceder al contexto de seguridad de contenedores mediante programación desde el código fuente de Java. Acontinuacion se muestran los siete métodos de la clase HTTPServletRequest que podemos utilizar para extraer relacionada con la seguridad atributos de la solicitud y decidir de forma manual sobre cómo procesar la
petición. 


***String getRemoteUser()***
Si el usuario se autentica devuelve el nombre de usuario de otro modo devuelve null.

***boolean isUserInRole(String role)***
Devuelve si el usuario actual tiene los roles especificados o no

***Principal getUserPrincipal()***
Devuelve un objeto java.security.Principal que contiene el nombre del usuario autenticado actual

***String getAuthType()***
Devuelve la cadena con el  método de autenticación utilizada para proteger esta aplicación

***void login(String username, String password)***

Este método se autentica el nombre de usuario  y contraseña proporcionada contra el reino de seguridad que la aplicación que es configurado para utilizar. Podemos decir que este método no hace nada de lo que la  autenticación de formas básicas hace, pero le da al desarrollador control total sobre la forma en que va a suceder

***void logout()***

Establecer nulo como el valor devuelto cuando getUserPrincipal, getRemoteUser y getAuthType se llama en la petición.

***String getScheme()***

Devuelve la parte del esquema de la URL, por ejemplo HTTP o HTTPS

El siguiente fragmento muestra cómo comprobamos la función de usuario y decidir donde se le redirigirá.

```java
protected void processRequest(HttpServletRequest request, HttpServletResponse response)
throws ServletException, IOException {
      if (request.isUserInRole(“manager”)) 
          response.sendRedirect(“/mgr/index.jsp”);
      else 
          response.sendRedirect(“/guests/index.jsp”);
}
```

Este fragmento de código muestra el uso del método de acceso a programación iniciar sesión un usuario utilizando la seguridad de los contenedores.

```java
String userName = request.getParameter(“user”); 
String password = request.getParameter(“password”); 
try { 
     request.login(userName, password); 
}catch(ServletException ex) { 
    //Handling Exception 
    return; 
}
```

En el código de ejemplo, que puede ocurrir dentro de la doGet o doPost de un Servlet estamos extrayendo el nombre de usuario y la contraseña de la petición y luego se utiliza el método de inicio de sesión para pedir el contenedor para autenticar el nombre de usuario y la contraseña dada contra el reino configurado.

El uso Programatico de Autorizacion, trae con concecuencia:

* Mas costosa que declarata
* Dificil de dar mantenimiento
* Mas propensa a errores
* HttpServletRequest provee de los metodos:
  + boolean isUserInRole(String role)
  + Principal getUserPrincipal()

##Mapeo de referencia de roles

* Roles declaradas en tiempo de despliegue no existen en el momento de la codificación, por lo que el programador utiliza una referencia
* Las referencias de roles se asignan en el descriptor de despliegue

```xml
<web-app>
<servlet>
   <servlet-name>AuctionManager</servlet-name>
   <servlet-class>web.AuctionManagerServlet</servlet-class>
   <security-role-ref>
<description>
```
tiene que ser capaz de crear y eliminar las subastas
```xml
   </description>
   <role-name>auction-admin</role-name>
   <role-link>Administrator</role-link>
   </security-role-ref>
  </servlet>
```
El nombre en <role-link> es usado en codigo