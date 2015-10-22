##Herramientas Línea JAVA

![](https://4.bp.blogspot.com/-PxOJ6KVZNxc/VMmH-QxooaI/AAAAAAAAJf0/-raZPgQ_y2o/s1600/javaTools.png)

###TDD Test Driven Development

Desarrollo guiado por pruebas de software, o Test-driven development (TDD) es una práctica de ingeniería de software que involucra otras dos prácticas: Escribir las pruebas primero (Test First Development) y Refactorización (Refactoring). Para escribir las pruebas generalmente se utilizan las pruebas unitarias (unit test en inglés). En primer lugar, se escribe una prueba y se verifica que las pruebas fallan. A continuación, se implementa el código que hace que la prueba pase satisfactoriamente y seguidamente se refactoriza el código escrito. El propósito del desarrollo guiado por pruebas es lograr un código limpio que funcione. La idea es que los requisitos sean traducidos a pruebas, de este modo, cuando las pruebas pasen se garantizará que el software cumple con los requisitos que se han establecido.

|Herramienta| Uso |Referencia|
|---|---|---|
|JUnit| Pruebas unitarias| http://www.junit.org/|
|JMock| Pruebas unitarias| http://www.jmock.org/|
|DbUnit| Pruebas unitarias de DAO's Pruebas de integración con acceso a datos| http://www.dbunit.org/|
|OpenEjb| Pruebas de integración de EJB's| http://openejb.apache.org/|
|Selenium| Pruebas funcionales con interfaz gráfica| http://seleniumhq.org/|
|Cobertura| Análisis de cobertura de pruebas| http://cobertura.sourceforge.net/|
|SOAPUI| Pruebas de Web Services| http://www.soapui.org|


###Integración Continúa


La integración continua (continuous integration en inglés) es una práctica de ingeniería de software propuesto inicialmente por Martin Fowler que consiste en hacer integraciones automáticas de un proyecto lo más a menudo posible para así poder detectar fallos cuanto antes. Entendemos por integración la compilación y ejecución de pruebas de todo un proyecto.

El proceso suele ser: cada cierto tiempo (horas), descargarse el codigo fuente desde el control de versiones (por ejemplo CVS, Git, Subversion, Mercurial o Microsoft Visual SourceSafe) compilarlo, ejecutar pruebas y generar informes.

|Herramienta| Uso |Referencia|
|---|---|---|
|Maven| Automatización de la generación de artefactos.| http://maven.apache.org/|
|Hudson| Servidor de integración continua| http://hudson-ci.org/|
|Subversion| Repositorio de código| http://subversion.tigris.org/|

 

### Liberaciones Continuas

En el desarrollo de software, el modelo de desarrollo liberación continua o actualización continua se refiere a un sistema de software en constante desarrollo; esto en lugar de un modelo de desarrollo estándar de liberación que utiliza versiones de software que deben reinstalarse sobre la versión anterior. El software continuo, en cambio, se actualiza (update) continuamente, en contraste con el software de liberación o lanzamiento estándar, que se moderniza, asciende o sube de grado (upgrade) entre versiones. Los modelos de desarrollo rolling release son uno de los muchos tipos de ciclos de vida de liberación de software.

|Herramienta| Uso |Referencia|
|---|---|---|
|Go| Automatización de la generación de artefactos. |http://www.thoughtworks-studios.com/go-agile-release-management|
|Hudson| Servidor de integración continua| http://hudson-ci.org/|
|Subversion| Repositorio de código| http://subversion.tigris.org/|



###Revisiones de Código


Revisión de código es una practica de sofware que conciste en la examinación sistemática (como en la revisión por pares *aka PeerReview*) del código fuente de un programa informático. Se practica con el objetivo de mejorar la calidad del código que se genera en el proceso de desarrollo del software, mediante la detección temprana de errores en el código de los programas o alternativas más eficientes a la implementación inicial. También se utiliza como técnica para mejorar las cualidades de los desarrolladores involucrados en la práctica, mediante la discusión abierta de posibles mejores en el programa.

Se realizan principalmente revisiones de código por parte de las metodologías ágiles que practican programación en pareja como parte del proceso, o en otras que pueden implementar revisiones periódicas de código, tanto informales como formales.1


|Herramienta| Uso |Referencia|
|---|---|---|
|PMD|Análisis estático de código Métricas de calidad de código|http://pmd.sourceforge.net/|
|FindBugs|Análisis estático de código Métricas de calidad de código.|http://findbugs.sourceforge.net|
|Checkstyle|Análisis estático de código|http://checkstyle.sourceforge.net/|
|Testability-Explorer|Métricas de calidad de código|http://code.google.com/p/testability-explorer
|Crucible|Revisiones de código|http://www.atlassian.com/software/crucible/|
|Sonar|Panel de Control de la calidad del código|http://sonar.codehaus.org/|

###Sonar

Video da clic a la imagen:

 [![image alt text](https://pbs.twimg.com/media/CO2iCkcVAAA8yoS.png)](https://youtu.be/rQISsvGelns)

###Control de la Configuración

|Herramienta| Uso |Referencia|
|---|---|---|
|Subversion|Repositorio de código.|http://subversion.tigris.org/|
|Maven|Automatización de la generación de artefactos.|http://maven.apache.org/|
|Puppet|Administración de la configuración de los ambientes. Automatización de la generación de nuevas instancias de un tipo de ambiente.|http://www.puppetlabs.com/|
|dbdeploy|Administración del control de cambios a base de datos|http://dbdeploy.com/|
|TortoiseSVN|Cliente del repositorio de código|http://tortoisesvn.tigris.org/|

