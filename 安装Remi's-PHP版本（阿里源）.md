> 安装`epel`源

1、备份(如有配置其他epel源)
```
mv /etc/yum.repos.d/epel.repo /etc/yum.repos.d/epel.repo.backup
mv /etc/yum.repos.d/epel-testing.repo /etc/yum.repos.d/epel-testing.repo.backup
```

2、下载新`repo`到`/etc/yum.repos.d/`
```
yum install https://mirrors.aliyun.com/epel/epel-release-latest-8.noarch.rpm
```
3、将`repo`配置中的地址替换为阿里云镜像站地址
```
sed -i 's|^#baseurl=https://download.fedoraproject.org/pub|baseurl=https://mirrors.aliyun.com|' /etc/yum.repos.d/epel*
sed -i 's|^metalink|#metalink|' /etc/yum.repos.d/epel*
```

> 其他CentOS版本，参考`https://developer.aliyun.com/mirror/epel`

***

> 安装`remi`源
```
dnf install https://mirrors.aliyun.com/remi/enterprise/remi-release-8.rpm
```
