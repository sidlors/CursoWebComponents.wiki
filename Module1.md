##Module 1 Web Application Essentials

1. [Describing Java Servlet Technology]()
1. [Describing JavaServer Pages Technology]()
1. [Understanting the Model-View-Controller (MVC) Architecture]()
1. [Explaining Java EE Containers and Java Application Servers]()
1. [Describing the Web Application Development Process]()
1. [Identifying the Essential Structure of a WAR File]()


###What Is a Servlet?

A servlet is a Java programming language class used to extend the capabilities of servers that host applications accessed by means of a **request-response programming model**. Although servlets can respond to any type of request, they are commonly used to extend the applications hosted by web servers. For such applications, Java Servlet technology defines HTTP-specific servlet classes.

The javax.servlet and javax.servlet.http packages provide interfaces and classes for writing servlets. **All servlets must implement the Servlet interface**, which defines lifecycle methods. When implementing a generic service, **you can use or extend the GenericServlet class provided with the Java Servlet API**. 

**The HttpServlet class provides methods, such as doGet and doPost, for handling HTTP-specific services.**


![](https://drive.google.com/drive/folders/0B1ZDulbxrdz6dWJXYkpSc0w4V00)