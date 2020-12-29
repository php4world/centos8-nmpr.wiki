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

1、安装源
```
yum install https://mirrors.aliyun.com/remi/enterprise/remi-release-8.rpm
```

2、修改`remi*.repo`
> 注释所有的`mirrorlist`和`baseurl`
> 复制一份`baseurl`并替换成阿里源

一个示例，以后再写一个脚本
```
[remi]
name=Remi's RPM repository for Enterprise Linux 8 - $basearch
#baseurl=http://rpms.remirepo.net/enterprise/8/remi/$basearch/
baseurl=https://mirrors.aliyun.com/remi/enterprise/8/remi/$basearch/
#mirrorlist=https://rpms.remirepo.net/enterprise/8/remi/$basearch/httpsmirror
#mirrorlist=http://cdn.remirepo.net/enterprise/8/remi/$basearch/mirror
enabled=0
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-remi.el8
```

3、切换默认PHP版本
```
yum module reset php
yum module install php:remi-7.4
```

4、安装PHP及扩展
```
yum install php-xxx
```