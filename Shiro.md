# Shiro 的几个重要概念
![](https://shiro.apache.org/assets/images/ShiroArchitecture.png)

* Subject: 相当于客户端类， 当我们选择或者实现了具体的SecurityManager以后， 我们的程序只要简单的调用subject.login()来进行验证，通过验证会返回成功， 不通过则会抛出对应的异常。或者调用subject.hasRole()来判断该用户是否为某一个role。

* SecurityManager: 本身是一个接口，Shiro有一些默认的实现类。SecurityManager是真正做认证逻辑的地方。 当调用subject.login()以后实际上是SecurityManager来去组织调用shiro的各种模块来判断是否通过身份或权限认证。SecurityManager 本身继承了Authenticator, Authorizer, SessionManager等接口。

* Authenticator：它的实现类 是负责根据用户提供的AuthenticationToken里的Priciple(用户名)获取对应的认证信息并封装成AuthenticationInfo 返回。
* Authorizer：它的实现类 是负责根据用户提供的的Priciple(用户名) 和给定的Role  或者Permit来判断是否有对应的Role 或者对应的Permit.

* Realm: 一般来说 用户的身份存在某些介质中 内存？配置文件？数据库。Realm就是对于各种介质的抽象，只要调用对应类getAuthenticationInfo()方法就可以获取 认证身份信息。比如JdbcRealm 会提供从对应的数据库中获取身份信息。原始的Realm只会跟Authenticator打交道。不会跟Authorizer打交道。但是Shiro扩展了一个AuthorizingRealm来把权限认证跟Realm集成一起


开发过程中 为了方便使用 我们可以继承AuthorizingRealm并且实现对应方法来获取身份认证 或者权限认证信息
* AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token)
* AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals)


# Web Shiro开发流程
* 创建自己的Realm类 继承AuthorizingRealm 实现要求的方法
* 创建Filter类继承于AccessControlFilter 用来拦截所有的http Request 确保身份权限认证 
* 配置 spring 和web.xml 把shiro集成到web工程里