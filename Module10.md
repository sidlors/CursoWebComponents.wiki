Seguridad en JAVA EE

Si su aplicación utiliza datos que son privados de su empresa o sus usuarios, ¿Cómo puedes estar seguro de que los usuarios malintencionados no pueden acceder de manera inapropiada o modificar esos datos?

###Consideraciones de seguridad

* Confusión de código y datos
* El cifrado de datos en tránsito por la red
* Autenticación y autorización de usuarios

###Características de seguridad de Java EE

* Portátil, sin referencia directa al medio ambiente
* Declarativo, puede ser aumentado programáticamente
* Sobre la base de JAAS 
* (JAAS) para la interoperabilidad  
* Modelo de seguridad de punto a punto hace haciendo disponibles donde sea necesario

###Authenticating the Caller

* BASIC
   + No logout
   + No control of login window
   + Requires HTTPS to protect password
* DIGEST
   + No logout
   + No control of login window
   + Protects password on-the-wire, but not in server
* FORM
   + Supports logout
   + Full control of login window
   + Requires HTTPS to protect password
* CLIENT CERTIFICATE
   + Requires client to have a public key certificate
   + Can be very secure
   + Usually only used for business-to-business

