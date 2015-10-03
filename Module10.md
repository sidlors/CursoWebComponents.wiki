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

###Authenticating the Caller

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

* Collect user credentials into a database
* Platform dependent
* Declare roles
* <security-role> and <role-name> elements in deployment descriptor (web.xml )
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
         <web-resource-name>Private</web-resour ce-name>
         <description/>
         <url-pattern>/PrivateServlet</url-pattern>
      </web-resource-collection>
      <auth-constraint>
         <description/>
          < role-name>Trusted< /role-name>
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
   <role-name>auction-admin< /role-name>
   < role-link>Administrator< /role-link>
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