
# nginx
#### 执行
```
sudo wget http://nginx.org/keys/nginx_signing.key
sudo apt-key add nginx_signing.key
```
#### 在/etc/apt/sources.list 文件中加入下面两行：
```
deb http://nginx.org/packages/ubuntu/ codename nginx
deb-src http://nginx.org/packages/ubuntu/ codename nginx
```
#### 更新源
'sudo apt update'

#### 执行
`sudo apt-get install nginx`
***


# mysql
```
1. sudo apt-get install mysql-server
2. sudo vim /etc/mysql/debian.cnf # 查看默认用户密码
3. mysql> update mysql.user set authentication_string=password('root') where user='root' and Host = 'localhost';
```

# php
```
1. sudo apt-get install php-fpm php-mysql
2. sudo vim /etc/php/7.2/fpm/php.ini # 修改为cgi.fix_pathinfo=0
3. sudo service php7.2-fpm restart # 重启服务

```

# 修改nginx配置
```
1. sudo vim /etc/nginx/sites-available/default # 增加index.php、启动fastcgi_pass、deny all等
2. sudo service nginx restart # 重启服务
```

