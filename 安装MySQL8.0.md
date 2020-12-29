### 安装MySQL

> 安装ECS（EL8系统）默认的MySQL

```
yum install mysql-server
```



> 安装官方最新版本

1、安装RPM包
```
yum install https://dev.mysql.com/get/mysql80-community-release-el8-1.noarch.rpm
```

2、根据需要切换默认MySQL版本（没有yum-config-manager命令的话，需安装yum-utils）

```
// yum
yum-config-manager --disable mysql57-community
yum-config-manager --enable mysql80-community

// dnf
dnf config-manager --disable mysql57-community
dnf config-manager --enable mysql80-community
```

3、禁用默认的MySQL模块（仅限EL8系统）
```
yum module disable mysql
```

4、安装MySQL
```
yum install mysql-community-server
```

5、启动MySQL
```
systemctl start mysqld
```

6、开机启动
```
systemctl enable mysqld
```

7、查看默认密码
```
grep 'temporary password' /var/log/mysqld.log
```

8、修改默认密码
```
// 使用默认密码登录MySQL
mysql -uroot -p

// 修改默认密码
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';
```