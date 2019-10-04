# 安装chrome
#### 下载源加入列表,以及下载密匙
```
sudo wget http://www.linuxidc.com/files/repo/google-chrome.list -P /etc/apt/sources.list.d/
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
```
#### 更新源并安装
```
sudo apt-get update
sudo apt-get install google-chrome-stable
```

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
`sudo apt update`

#### 执行
`sudo apt install nginx`

***


# mysql
#### 安装mysql
```
sudo apt install mysql-server
```
#### 运行安全脚本
```
sudo mysql_secure_installation
```
#### 调整用户认证和权限
```
进入数据库: sudo mysql
查看认证方式: SELECT user,authentication_string,plugin,host FROM mysql.user;
设置成密码认证: ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
重新加载数据库: FLUSH PRIVILEGES;
```
#### 创建新用户并授权(本地连接)
```
使用root进入数据库:
CREATE USER 'sammy'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'sammy'@'localhost' WITH GRANT OPTION;
```

#### 创建远程用户并授权
vim /etc/mysql/mysql.conf.d/mysqld.cnf 修改
```
bind-address            = 0.0.0.0
```
使用root进入数据库:
```
CREATE USER 'zhaochencheng'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'zhaochencheng'@'%' WITH GRANT OPTION;
```

#### 查看数据库运行状态（非必须）
`sudo service mysql status`

_使用mysqladmin工具查看数据库状态: _
`sudo mysqladmin -p -u root version`

#### 若出现禁止root登陆
```
找到mysql安装目录下的my.ini，找到里面的[mysqld] 然后在下面加上这句：
skip_grant_tables (启动MySQL服务的时候跳过权限表认证)

执行 flush privileges;
```
***

# php
#### apt安装php以及扩展包
```
sudo apt install php7.2-mysql php7.2-fpm php7.2-curl php7.2-xml php7.2-gd php7.2-mbstring php-memcached php7.2-zip php7.2-dev
```


***

### 增加 /etc/nginx/conf.d文件夹下的配置文件example.conf :
```
server {
    listen 80;
    server_name example.com;
    root /example.com/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    index index.html index.htm index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php7.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### 将vim  /etc/php/7.2/fpm/pool.d/www.conf 修改为:
```
listen.owner = nginx
listen.group = nginx
重启nginx： sudo service nginx restart
```
#### 安装composer [安装](https://pkg.phpcomposer.com/#how-to-install-composer)
```
切换阿里源: composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/
```

### 附:
_卸载nginx_
```
sudo apt-get remove nginx nginx-common # 卸载删除除了配置文件以外的所有文件
sudo apt-get purge nginx nginx-common # 卸载所有东东，包括删除配置文件
```
_ssh自动掉线_

```
ssh上配置/etc/ssh/sshd_config文件：
ServerAliveInterval 30
ServerAliveCountMax 999
或者sshd上:
ClientAliveInterval 30
ClientAliveCountMax 6
```

#### Ubuntu下安装swoole
1. 下载后cd目录
2. 执行`phpize7.2`生成configure
3. 执行`./configure --with-php-config=/usr/bin/php-config7.2`
4. 执行`sudo make`  和 `sudo make install`
5. 创建swoole.ini文件
```
cd /etc/php/7.2/fpm/conf.d/
sudo touch swoole.ini
sudo chmod -R 777 swoole.ini
vim swoole.ini->增加extension=swoole.so

```
6. php.ini添加扩展
```
vi /etc/php/7.2/cli/php.ini
添加扩展 extension=swoole.so
```
#### 安装nodejs
1. 解压
```
tar xf node-v10.16.0.tar.zx
```
2. 移至/opt目录
3. 创建软链接
```
sudo ln -s /opt/node-v10.16.0/bin/npm /usr/local/bin/
sudo ln -s /opt/node-v10.16.0/bin/node /usr/local/bin/
```
#### 安装phpMyAdmin
1. 官网下载并解压至/opt目录
1. 配置nginx
1. 修改phpMyAdmin/libraries/config.default.php`$cfg['blowfish_secret'] = '32位以上';`



