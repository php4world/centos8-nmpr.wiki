阿里云ECS-CentOS8.2安装Nignx、MySQL、PHP7、Redis、Swoole等环境。

本教程为“非专业运营环境”搭建。仅供参考！大神勿喷！


***

### 初始化ECS

```
yum upgrade -y
yum update -y
```

### 安装Nginx

1、安装必要工具
```
yum install yum-utils
```

2、创建repo文件，写入一下代码
/etc/yum.repos.d/nginx.repo

```
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true

[nginx-mainline]
name=nginx mainline repo
baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/
gpgcheck=1
enabled=0
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```

3、安装nginx
```
yum install nginx
```

4、开机启动
```
systemctl enable nginx
```