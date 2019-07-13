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
