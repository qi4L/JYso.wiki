# JNDI

**Gadget不区分大小写**

**Payload不区分大小写**

## JNDI路由

- 支持引用远程类加载方式打入（Basic路由）
    - Oracle JDK 11.0.1, 8u191, 7u201, and 6u211及以后的版本，为了限制LDAP协议的JNDI利用，将系统属性com.sun.jndi.ldap.object.trustURLCodebase的默认值设置为false，即默认不允许LDAP从远程地址加载objectfactory类
- 支持本地工厂类加载方式打入（TomcatBypass路由）
    - 9.0.63后forceString选项已作为安全强化措施删除
    - tomcat-embed-core || tomcat-catalina <= 9.0.62 （Spring Boot Starter Tomcat <= 2.6.7）可用
- GroovyBypass路由
    - 通过 groovy.lang.GroovyShell 来构造命令执行
- WebsphereBypass路由
    - 通过 com.ibm.ws.client.applicationclient.ClientJ2CCFFactory 构造类加载
- TomcatJdbc路由
    - 可选factoryType
        - org.apache.tomcat.dbcp.dbcp2.BasicDataSourceFactory
        - org.apache.tomcat.dbcp.dbcp.BasicDataSourceFactory
        - org.apache.commons.dbcp2.BasicDataSourceFactory
        - org.apache.commons.dbcp.BasicDataSourceFactory
        - com.alibaba.druid.pool.DruidDataSourceFactory
        - org.apache.tomcat.jdbc.pool.DataSourceFactory

## JNDI启动参数

使用 ```java -jar JYso-[version].jar -j -h``` 查看参数说明，其中 ```--ip``` 参数为必选参数

```
Usage: java -jar JYso-[version].jar -j [options]
  Options:
  * -i,  --ip         Local ip address  (default: 0.0.0.0)
    -lPs, --ldapsPort Ldaps bind port (default: 1669)
    -rP,  --rmiPort    rmi bind port (default: 1099)
    -lP,  --ldapPort   Ldap bind port (default: 1389)
    -hP,  --httpPort   Http bind port (default: 3456)
    -u,   --user       ldap bound account
    -p,   --PASSWD     ldap binding password
    -v,   --version    Show version
    -ga,  --gadgets   Show gadgets
    -tP,  --TLSProxy  TLS port forwarding
    -kF,  --keyFile   Path to the TLS private key file
    -cF,  --certFile  Path to the TLS certificate file
    -ak,  --AESkey    AES+BAse64 decryption of routes (default: 123)
    -c,   --command    RMI this command
    -he,  --help      Show this help
    -j,   --jndi        starter
```