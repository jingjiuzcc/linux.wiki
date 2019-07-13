### 下载php源码包

### 解压后在目录执行
`sudo ./configure --prefix=/etc/php`
### 解决依赖问题后
```
sudo make
sudo make install
```
### 加入全局
```
sudo ln -s /etc/php/bin/php /usr/local/bin/
```
### 将下载包中的php.ini-development 移至/etc/php/etc/php.ini
```
sudo cp ./php.ini-development /etc/php/etc/php.ini
```
### 移动php.ini文件
```
php -i | grep php.ini
Configuration File (php.ini) Path => /etc/php/lib
```

## 安装swoole
1. 下载swoole源码.
`https://gitee.com/swoole/swoole.git`
2. cd进入swoole目录，执行
`$ /etc/php/bin/phpize`
3. 此时生成了configure文件，执行
`./configure --with-php-config=/etc/php/bin/php-config`
4. make&make install
```
sudo make
sudo make install
```
5. 配置php.ini
```
sudo vim /etc/php/lib/php.ini
extension=swoole
```
***
## 查看之前编译的参数
```
php -i |grep 'Configure'
```


