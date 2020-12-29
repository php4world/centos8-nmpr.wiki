1、下载官方压缩包
```
wget https://download.redis.io/releases/redis-6.0.9.tar.gz
```

2、解压缩
```
tar -zxvf redis-6.0.9.tar.gz
```

3、编译安装`redis`
```
cd redis-6.0.9/
make
make install
```

4、复制配置文件到`/etc`，
```
cp redis.conf /etc/redis.conf
```

5、修改为`daemon`守护运行

`daemonize no` => `daemonize yes`

6、添加密码

`requirepass YouPassword`

7、配置系统服务
```
touch /usr/lib/systemd/system/redis.service

[Unit]
Description=The redis server
After=network.target

[Service]
Type=forking
PIDFile=/run/redis_6379.pid
ExecStart=/usr/local/bin/redis-server /etc/redis.conf
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

8、开机启动
```
systemctl enable redis.service
```