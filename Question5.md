### Question 5: What steps are required for JDBC connectivity?
***

### Steps:

1. ### [Load Driver](#load)
2. ### [Get Connection](#get)
3. ### [Create Statements](#create)
4. ### [Execute Statements](#execute)
5. ### [Read Data](#read)

***

#### <a name="load"></a>Step 1: Load Driver implementation into JVM

*Class.forName("Driver implementation classes");* - ***It loads and register driver implementation class with JVM.***

Examples:
```
Class.forName("oracle.jdbc.OracleDriver");//Oracle connectivity
Class.forName("com.mysql.jdbc.Driver"); //MySQL connectivity

```

#### <a name="get"></a>Step 2: Get Connection

We have 3 ways to get connection from Database.

1. *DriverManager.getConnection(String url);*
2. *DriverManager.getConnection(String url, String username, String password);*
3. *DriverManager.getConnection(String url,Properties properties);*

Examples:

```java

Connection con=DriverManager.getConnection("jdbc:mysql://localhost:3306/test?user=system&password=manager");
Connection con=DriverManager.getConnection("jdbc:mysql://localhost:3306/test",system,manager);

Properties info = new Properties();
info.put("user", "system");
info.put("password", "manager");
Connection con=DriverManager.getConnection("jdbc:mysql://localhost:3306/test",info);

```

#### <a name="create"></a>Step 3: Create Statements

We have 3 ways to create statements.

1. *Statement statement=con.createStatement();*
2. *PreparedStatement statement=con.prepareStatement("SQL");* - ***We can pass all type of SQL queries here like DDL, DML and DRL***
3. *CallableStatement statement=con.prepareCall("PL/SQL");*

#### <a name="execute"></a>Step 4: Execute Statements

1. Using Statement
  * *statement.execute(DDL);* - ***It returns boolean value***
  * *statement.executeUpdate(DML);* - ***It returns int value***
  * *statement.executeQuery(DRL);* - ***It returns ResultSet***
2. Using PreparedStatement
  * *statement.execute();* - ***It returns boolean value***
  * *statement.executeUpdate();* - ***It returns int value***
  * *statement.executeQuery();* - ***It returns ResultSet***
3. Using CallableStatement - *We can execute Stored Procedures and Functions.*

Note:
  
* DDL - CREATE, ALTER, DROP, TRUNCATE, RENAME
* DML - INSERT, UPDATE, DELETE
* DRL - SELECT

#### <a name="read"></a>Step 5: Read data from database

*We use ResultSet interface for reading data from database.*