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

## web.xml
配置filter， 不能直接配置我们实现的filter 而是配置spring提供的代理filter. 因为我们要通过spring来管理我们的filter或者spring注入一些bean。
```xml
	<filter>
    	<filter-name>shiroFilter</filter-name>
    	<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    	<init-param>
        	<param-name>targetFilterLifecycle</param-name>
        	<param-value>true</param-value>
    	</init-param>
	</filter>
	<filter-mapping>
    	<filter-name>shiroFilter</filter-name>
    	<url-pattern>/*</url-pattern>
	</filter-mapping>
```

## applicationContext.xml
```xml
	<bean id="tokenFilter" class="com.zzty.filter.TokenAuthenticationFilter" />
	<bean id="shiroFilter" class="org.apache.shiro.spring.web.ShiroFilterFactoryBean">
		<property name="securityManager" ref="securityManager" />
		<property name="filters">
			<util:map>
				<entry key="tokenAuthc" value-ref="tokenFilter" />
			</util:map>
		</property>
		<property name="filterChainDefinitions">
			<value>
				/** = tokenAuthc
			</value>
		</property>
	</bean>
	<bean id="securityManager" class="org.apache.shiro.web.mgt.DefaultWebSecurityManager">
		<property name="realm" ref="bearerTokenRealm" />
		<property name="subjectDAO.sessionStorageEvaluator.sessionStorageEnabled"
			value="false" />
		<property name="sessionManager" ref="sessionManager" />
	</bean>

	<bean id="bearerTokenRealm" class="com.zzty.security.BearerTokenRealm" />
	<bean id="sessionManager" class="org.apache.shiro.session.mgt.DefaultSessionManager">
		<property name="sessionValidationSchedulerEnabled" value="false" />
	</bean>
	<bean
		class="org.springframework.aop.framework.autoproxy.DefaultAdvisorAutoProxyCreator"
		depends-on="lifecycleBeanPostProcessor" />
	<bean id="lifecycleBeanPostProcessor" class="org.apache.shiro.spring.LifecycleBeanPostProcessor" />
	<bean
		class="org.apache.shiro.spring.security.interceptor.AuthorizationAttributeSourceAdvisor">
		<property name="securityManager" ref="securityManager" />
	</bean>
```

