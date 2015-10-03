#Seguridad en JAVA EE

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
   + No cerrar implementa logout
   + No hay control en ventana de inicio de sesion
   + Requiere HTTPS para proteger la contraseña

* DIGEST
    + No implementa cierres de sesión 
    + No hay control en ventana de inicio de sesion
    + Protege contraseña en el medio, pero no en el servidor 
* FOMUMARIO 
    + Soporta logout 
    + control completo sobre ventana de login
    + Requiere HTTPS para proteger la contraseña 
* CLIENTE 
    + certificado Requiere cliente tenga un certificado de clave pública 
    + puede ser muy seguro
    + lo general sólo se utiliza para business-to-business

![Authenticating the Caller](Authenticating the Caller)