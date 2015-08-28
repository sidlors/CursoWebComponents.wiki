```jsp
<html>
 <body>
 <h1 align="center">P&aacutegina de selecci&oacuten de cerveza</h1>
 <form method="POST" action="SelectBeer.do">
 Selecciona las caracter&iacutesticas de la cerveza<p>
 Color y tipo:
 <select name="color" size="1">
 <option value="pilsner"> Clara tipo Pilsner </option>
 <option value="lager"> Clara tipo Lager </option>
 <option value="munich"> Oscura tipo M&uacutenich </option>
 <option value="viena"> Oscura tipo Viena </option>
 </select>
 <br><br>
 <center>
 <input type="SUBMIT">
 </center>
 </form>
 </body>
</html>
```


```java
package mx.com.certificatic.practica5.mvc.servlet

protected void doPost(HttpServletRequest request, HttpServletResponse response)
 throws ServletException, IOException {
 response.setContentType("text/html");
 PrintWriter out = response.getWriter();
 out.println("Consejos de Selecci&oacuten de Cerveza<br>");
 String t = request.getParameter("tipo");
 out.println("<br>Tipo de cerveza obtenido: " + t);
 }
```