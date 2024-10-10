# 支持引用远程类加载方式打入（Basic路由）

Oracle JDK 11.0.1, 8u191, 7u201, and 6u211及以后的版本，为了限制LDAP协议的JNDI利用，将系统属性com.sun.jndi.ldap.object.trustURLCodebase的默认值设置为false，即默认不允许LDAP从远程地址加载objectfactory类

# 支持本地工厂类加载方式打入（TomcatBypass路由）

9.0.63后forceString选项已作为安全强化措施删除
tomcat-embed-core || tomcat-catalina <= 9.0.62 （Spring Boot Starter Tomcat <= 2.6.7）可用

# GroovyBypass路由

通过 groovy.lang.GroovyShell 来构造命令执行

#WebsphereBypass路由

通过 com.ibm.ws.client.applicationclient.ClientJ2CCFFactory 构造类加载

# TomcatJdbc路由
    - 可选factoryType
        - org.apache.tomcat.dbcp.dbcp2.BasicDataSourceFactory
        - org.apache.tomcat.dbcp.dbcp.BasicDataSourceFactory
        - org.apache.commons.dbcp2.BasicDataSourceFactory
        - org.apache.commons.dbcp.BasicDataSourceFactory
        - com.alibaba.druid.pool.DruidDataSourceFactory
        - org.apache.tomcat.jdbc.pool.DataSourceFactory