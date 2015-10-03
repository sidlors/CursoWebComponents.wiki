#Seguridad en JAVA EE

Si nuestra aplicación utiliza datos que son privados de su empresa o sus usuarios, ¿Cómo puedes estar seguro de que los usuarios malintencionados no pueden acceder de manera inapropiada o modificar esos datos?

###Consideraciones de seguridad

* No injeccion de código y datos
* El cifrado de datos en tránsito por la red
* Autenticación y autorización de usuarios

###Características de seguridad de Java EE

* Portátil, sin referencia directa al medio ambiente
* Declarativo, puede ser aumentado programáticamente
* Basado en la api de JAAS 
* Usa JAAS para la interoperabilidad  
* Modelo de seguridad de punto a punto haciendo uso de credenciales donde sea necesario


Seguridad de Java EE da soporte a conjunto de funcionalidades de tipo seguridad a una aplicacion JEE.

Estas capacidades incluyen la **autenticación**, **autorización**, **integridad de datos** y **seguridad del transporte**. 

Todo el mundo debemos de conocer los siguientes términos:

**usuario** es una identidad individual, que se define en el almacenamiento identidad. El almacenamiento que puede ser un RDBMS, archivo plano o un servidor LDAP contiene atributos de usuario como nombre de usuario y contraseña. 

**Grupo** es un conjunto de usuarios clasificados con un conjunto de características comunes que por lo general conducen a un conjunto de permisos comunes y niveles de acceso. 

Un reino de Seguridad **Realm** es el canal de acceso para el servidor de aplicaciones de almacenamiento que contiene la autenticación del usuario y agrupar la información. 

Un **rol** es un concepto Java EE para definir niveles de acceso. Un desarrollador de aplicaciones Java EE especifica qué funciones pueden acceder a qué conjunto de las funcionalidades de la aplicación. Estos roles son entonces asignados a usuarios y grupos que utilizan los archivos de configuración específicos del proveedor. 

Un **principal** es una identidad con credenciales conocidos que se pueden autenticar usando un protocolo de autenticación. 

Una **credencial** contiene o información de referencias utilizado para autenticar a un director de servicios de productos de Java EE. Contraseña es una credencial simple que se usa para la autenticación. Diferentes servidores de aplicaciones utilizan diferentes métodos para asignar usuarios, grupos y roles entre sí.


En el módulo Web podemos aplicar la autenticación, autorización y encriptación de nivel de transporte utilizando las anotaciones proporcionadas y apoyados con el descriptor de despliegue.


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
* FOMUMARIO 
    + Soporta logout 
    + Control completo sobre ventana de login
    + Requiere HTTPS para proteger la contraseña 
* CLIENTE 
    + certificado Requiere cliente tenga un certificado de clave pública 
    + puede ser muy seguro
    + lo general sólo se utiliza para business-to-business

![Authenticating the Caller](Authenticating the Caller)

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

@ServletSecurity(@HttpConstraint(transportGuarantee= TransportGuarantee.CONFIDENTIAL))