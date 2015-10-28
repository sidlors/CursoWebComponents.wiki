#Seguridad en JAVA EE

###Objetivos 

* Describir las fallas comunes en materia de seguridad 
* Obligar al usuario a que inicie sesión antes de acceder a páginas específicas en la aplicación web 
* Describir el modelo de seguridad de Java EE 
* Requerir SSL comunicación cifrada para ciertas URLs o servlets

Si nuestra aplicación utiliza datos que son privados de la empresa o de nuestros usuarios, ¿Cómo podriamos estar seguros de que los usuarios malintencionados no pueden acceder de manera inapropiada o modificar esos datos?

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

La seguridad de Java EE da soporte a conjunto de funcionalidades de tipo seguridad a una aplicacion JEE.

Estas capacidades incluyen la **autenticación**, **autorización**, **integridad de datos** y **seguridad del transporte**. 

Debemos conocer los siguientes términos:

**usuario** es una identidad individual, que se define en el almacenamiento identidad. El almacenamiento que puede ser un RDBMS, archivo plano o un servidor LDAP. Contiene atributos de usuario como nombre de usuario y contraseña. 

**Grupo** es un conjunto de usuarios clasificados con un conjunto de características comunes que por lo general conducen a un conjunto de permisos comunes y niveles de acceso. 

Reino de Seguridad (**Realm**) es el canal de acceso para el servidor al almacenamiento que contiene la autenticación del usuario y agrupacion de la información de este. 

Un **rol** es un concepto Java EE para definir niveles de acceso. Un desarrollador de aplicaciones Java EE especifica qué funciones pueden acceder a qué conjunto de las funcionalidades de la aplicación. Estos roles son entonces asignados a usuarios y grupos. **los archivos de configuración de roles son específicos en cada proveedor**

Un **principal** es una identidad con credenciales conocidos que se pueden autenticar usando un protocolo de autenticación. 

Una **credencial** contiene o información de referencias utilizado para autenticar a un director de servicios de productos de Java EE. Contraseña es una credencial simple que se usa para la autenticación. Diferentes servidores de aplicaciones utilizan diferentes métodos para asignar usuarios, grupos y roles entre sí.


En el módulo Web podemos aplicar la autenticación, autorización y encriptación de nivel de transporte utilizando las anotaciones y con el descriptor de despliegue.

![](http://snag.gy/uWdd8.jpg)

JAAS  autentica usuarios y empaqueta las credenciales como Principal

### Autenticación y autorización en el módulo Web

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
Con estas lineas en el DD hemos definido una restricción de seguridad, definimos un conjunto de recursos  
URL /mgr/* y se define una restricción sobre los métodos GET, PUT, y POST. Luego nos permitimos el papel gestor para acceder a la recursos limitados. El patrón de URL puede especificar cualquier cosa, desde una
Servlet a un conjunto de archivos JSP. Podemos incluir tantos papeles como que necesitamos en el auth-constraintelement.

Cualquier rol de seguridad referenciadp en la etiqueta *<auth-constraint>* debe definirse utilizando un elemento de seguridad en roles como lo hicimos para el rol *manager*.

Hasta ahora hemos dicho como configurar roles que tengan acceso al recurso protegido, pero todavía necesitamos que el servidor de aplicaciones sepa cómo autenticar los usuarios y más tarde cómo determinar qué roles tiene el usuario.

Los contenedores Java EE proporcionan algunos mecanismos de autenticación estándar para usar en aplicaciones web. 

###Autenticación del caller

* BASIC 
   + No cerrar implementa logout
   + No hay control en ventana de inicio de sesion
   + Requiere HTTPS para proteger la contraseña
* DIGEST
    + No implementa cierres de sesión 
    + No hay control en ventana de inicio de sesion
    + Protege contraseña en el medio, pero no en el servidor 
* FOMUMARIO (FORM)
    + Soporta logout 
    + Control completo sobre ventana de login
    + Requiere HTTPS para proteger la contraseña 
* CLIENTE (CLIENT-CERT)
    + certificado Requiere cliente tenga un certificado de clave pública 
    + puede ser muy seguro
    + lo general sólo se utiliza para business-to-business


###Basic & Digest

Los  primeros metodos inicia una autenticación básica HTTP y por lo general el cliente Web (Navegador) muestra el diálogo estándar para recoger el nombre de usuario y la contraseña. La única diferencia es que cuando
utilizando DIGEST, el cliente envía un resumen(ofuscacion) de la contraseña en lugar de enviar en texto claro. 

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

Ahora es el momento de dejar que el servidor de aplicaciones sabe donde los usuarios las credenciales se almacenan por lo que puede autenticar las credenciales recibidas con ellos y decidir si el usuario es auténtico o no. Este es donde descriptor de despliegue específico del proveedor entra en juego. Básicamente
tenemos que asignar los papeles que utilizamos en la implementación estándar descriptor de usuarios y grupos (en algunos casos de usuarios y roles definidos) en reino de seguridad. Diferentes proveedores utilizan diferentes elementos de configuración para asignar roles a usuarios individuales y grupos de usuarios en la seguridad reino. La siguiente tabla muestra cómo una función se puede asignar a los usuarios y grupos en diferentes servidores de aplicaciones


GlassFish: (sun-web.xml)
```xml
<security-role-mapping>
<role-name>manager</role-name>
<principal-name>JoneDoe</principal-name>
<group-name>managers</group-name>
</security-role-mapping>|
```
Geronimo: (geronimo-web.xml)

```xml
<security-realm-name>file-realm</security-realm-name>
<security> 
<role-mapping> 
<role role-name=”manager”> 
<principal class=”org.apache.geronimo.security.realm.
providers.GeronimoUserPrincipal” name=”JohnDoe” /> 
<principal class=”org.apache.geronimo.security.realm.
providers.GeronimoGroupPrincipal” name=”managers” /> 
</role> 
</role-mapping> 
</security> 
```
The realm need to be created as a top level realm in the application server management console or it can be added to the web application as a deployment module. Using the second way, the security realm will be deployed along with the application and will be underployed when we undeploy the application.

JBoss: jboss-web.xml

The JBoss case is different because JBoss uses the concept of Security Domain which is definedin a separate descriptor file named jboss-web.xml and is located in the conf directory of server instance. Following element is used to specify the security domain.

```xml
<security-domain>java:/jaas/jboss-sec-domain</security-domain>
```

For JBoss application server some of the declaration we specified in *-web.xmlis moved to login-config.xmlwhich includes both role mappings and security realm definition. A security domain can be deployed with the enterprise application itself or it can be defined in the global login-conf.xml file. A sample security domain definition is 
shown [here]()


![Authenticating the Caller](http://snag.gy/uEgDy.jpg)

###Declarative Authorization

* Colleccion de credenciales de usuarios en unadatabase
* dependiente de la plataforma
* roles declarados
* <security-role> and <role-name> son elementos en el deployment descriptor (web.xml )
<security-role>
<description>

Necesitamos crear/aliminar subastas

```xml
< /description>
<role-name>auction-admin< /role-name>
</security-role>
 <security-constraint>
      <display-name>Constraint1</display-name>
      <web-resource-collection>
         <web-resource-name>Private</web-resource-name>
         <description/>
         <url-pattern>/PrivateServlet</url-pattern>
      </web-resource-collection>
      <auth-constraint>
         <description/>
          <role-name>Trusted</role-name>
      </auth-constraint>
 </security-constraint>
```
En una anotacion

```java
@ServletSecurity( @HttpConstraint( rolesAllowed = "Trusted"))
```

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

##Enforcing Encrypted Transport

Transport security ensures that no one can tamper with the data being sent to a client or data we receive from a client. Java EE specification lets us enforce the transport security in two levels.

* CONFIDENTIAL:By using SSL, this level guarantees that our data is encrypted so that it cannot be deciphered by third parties and the data remains confidential.
* INTEGRAL:By using SSL, this level guarantees that the data will not be modified in transit by third parties.
* NONE:This level does not apply SSL, and lets the data transport happen as usual.

We can enforce transport security in web.xml using the user-dataconstraint element which we should place inside the security-constraint tag containing the resource which need transport protection. For example we can add the following snippet inside the security-constraint of Listing 1 to enforce use of SSL when user is accessing manager 
resources

```xml
<user-data-constraint>
<transport-guarantee>CONFIDENTIAL</transport-guarantee>
</user-data-constraint>
```

* In the deployment descriptor

```xml
< security-constraint>
   <display-name>Constraint1</display-name>
   <web-resource-collection>
      <web-resource-name>Private</web-resource-name>
      <description/>
      <url-pattern>/PrivateServlet</url-pattern>
   </web-resource-collection>
   <auth-constraint>
      <description/>
      <role-name>Trusted</role-name>
   </auth-constraint>
   <user-data-constraint>
      <description/>
      <transport-guarantee>CONFIDENTIAL</transport-guarantee>
      </user-data-constraint>
      </security-constraint>
```
En una anotacion:

```JAVA
@ServletSecurity(@HttpConstraint(transportGuarantee= TransportGuarantee.CONFIDENTIAL))
```