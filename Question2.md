### Question 2: What is the difference between ServletConfig and ServletContext ?
***

### ServletConfig:

1. For every Servlet, web container creates one ServletConfig object.
2. ServletConfig object will be created at the time of Servlet object creation and destroyed at the time of Servlet object destruction.
3. Web container handover config object to the Servlet as the argument to init() method.
4. Within the Servlet we can get its config object as follows.
``` java
ServletConfig config=getServletConfig();

```
5. It is not object of ```javax.servlet.ServletConfig```. It is the object of its implementation class provided by Web server vendor.
6. By using config object,  Servlet can get its configuration information like logical name, initialization parameters etc and used following methods.

``` java
getServletName()
getInitParameter()
getInitParameterNames()
getServletContext()
```

***Use cases***:

1. As we know that Driver, Url, Username, and Password are required for JDBC connection so we can store this information as follows and use ServletConfig object to get it.

``` xml

<web-app>

  <servlet>
     <servlet-name></servlet-name>
     <servlet-class></servlet-class>
     <init-param>
        <param-name>driver</param-name>
        <param-value>oracle.jdbc.driver.OracleDriver</param-value>
     <init-param>
     <init-param>
        <param-name>url</param-name>
        <param-value>jdbc:oracle:thin:@localhost:1521:xe</param-value>
     <init-param>
     <init-param>
        <param-name>username</param-name>
        <param-value>system</param-value>
     <init-param>
     <init-param>
        <param-name>password</param-name>
        <param-value>system</param-value>
     <init-param>
  </servlet>

</web-app>


```

2. For transferring a request from one Servlet to another Servlet we have to use RequestDispatcher and it needs the logical name of Servlet so we can get it using ServletConfig object.
 

### ServletContext:

1. For every web application, web container creates one ServletContext object to hold application level configuration information.
2. context object will be created at the time of application deployment and destroyed at the time of application destruction.
3. Within the Servlet, we can get ServletContext object as follows.

``` java
ServletConfig config=getServletConfig();
ServletContext context=config.getServletContext();
or
ServletContext context=getServletContext();
```
4. It is not an object of ```javax.servlet.ServletContext```. It is an object of its implementation class provided by web server vendor.
5. On ServletContext object we can call following methods.

``` java
getRequestDispatcher();
getInitParameter();
getAttribute();
setAttribute();
getServletInfo();
getResourcePaths();
getContextPath();
log();
getMajorVersion();
getMinorVersion();
```

***Use cases***:

1. As we know that Driver, Url, Username, and Password are required for JDBC connection so we can store this information as follows and use ServletContext object to get it.

``` xml

<web-app>

  <servlet>
     <servlet-name></servlet-name>
     <servlet-class></servlet-class>
  </servlet>
  <context-param>
        <param-name>driver</param-name>
        <param-value>oracle.jdbc.driver.OracleDriver</param-value>
  <context-param>
  <context-param>
        <param-name>url</param-name>
        <param-value>jdbc:oracle:thin:@localhost:1521:xe</param-value>
  <context-param>
  <context-param>
        <param-name>username</param-name>
        <param-value>system</param-value>
  <context-param>
  <context-param>
        <param-name>password</param-name>
        <param-value>system</param-value>
  <context-param>

</web-app>


```

2. For transferring a request from one Servlet to another Servlet we have to use RequestDispatcher. We can get it using ServletContext object.

``` java
ServletContext context=getServletContext();
RequestDispatcher dispatcher=context.getRequestDispatcher();
```

3. If you want that some information is avaible to all the servlet that is present in the application we can use ```setAttribute()``` and ```getAttribute()``` methods of ServletContext. It is also called context scope.


### References:

1. https://www.youtube.com/watch?v=ewFKafeQbw4&index=7&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP&spfreload=10
2. https://www.youtube.com/watch?v=-NiaVZYcIgg&index=8&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP