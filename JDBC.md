## 给自己的maven工程添加对应数据库的驱动依赖
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.39</version>
</dependency>
添加到自己工程对应的pom文件中
```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.39</version>
</dependency>
```

## 代码讲解
* 
``` java
    // URL 格式 jdbc:<dbType>://<host>:<port>/<databaseName>?user=<userName>&password=<password>
    String url = "jdbc:mysql://localhost:3306/javac2?user=root&password=root";
		
    // 与mysql connection driver 的类建立关系并初始化该驱动类
    Class.forName("com.mysql.jdbc.Driver");
		
    //通过DriverManager 与数据库建立一个链接
    Connection con = DriverManager.getConnection(url);
		
    // 通过该链接 创建一个 "结算单"类
    Statement stmt = con.createStatement();
		
    // 用stmt提供的方法去操作数据库
    ResultSet rs = stmt.executeQuery("select * from student");
    while(rs.next()){
        String name = rs.getString("name");
        System.out.println(name);
    }
```

### 事务要讲吗？

### prepareStatment，传入参数

### 复杂的close代码

### 要不要讲讲java7的try