# 练习目的
抽象出数据库store 中user production order category四张表对应的Java类。 并写出对应的DAO类 来对表中的数据做增删改查

# 在自己的工程里新建两个package 来存放练习要实现的类
* com.zizaitianyuan.javac2.store.dto 这个包中用来存放 数据库表 对应的抽象出来的类 可以先成为数据类 如 User.class Production.class
* com.zizaitianyuan.javac2.store.dao 包中的类用来操作对应的数据库表,对某一张表的数据做增删改查。 **命名规则 <数据类>DAO**。 如UserDAO.class ProductionDAO.class


# 举例说明
以production表来举例说明

## Production.class
我们有商品表 production 并且有如下字段 name, description, original_price, price 
我们可以定义一个 Production.class  这个类包含 name， description，originalPrice, price 这三个成员变量， 并且为每个成员变量添加对应的 getter setter

## ProductionDAO.class

ProductionDAO.class. 其中包含五个方法  

* addProduction(Production production)   无返回值 当调用这个方法时， 会把Production 对象里的数据存到数据库中
* deleteProduction(int productionId)  无返回值  当调用这个方法时， 根据productionId 删除对应数据库中数据
* updateProduction(Production production) 无返回值  当调用这个方法时，根据productionId 更改 production对象里的数据到对应的数据库中
* getProduction(int productionId) 通过给定的产品id 去数据库查找对应数据，  返回值是一个会把Production 对象
* getAllProduction() 查找所有的商品， 方法返回值是一个 list。


# 要求按照上面给的例子完成user production order category四张表对应的Java类 已经DAO类