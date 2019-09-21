# 通过Ubuntu的apt安装
### 下载shadowsocks
`sudo apt install shadowsocks`

### 配置/etc/shadowsocks/config.json文件
```
{
    "server":"自己的IP",
    "server_port":端口,
    "local_address": "127.0.0.1",
    "local_port":1080,
    "password":"密码",
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false,
    "workers": 1,
    "prefer_ipv6": false
}
```
### 启动服务
`sudo ssserver -c /etc/shadowsocks/config.json -d start`


# 或者脚本安装
## 一、下载
```
wget — no-check-certificate -O shadowsocks.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh
```
## 二、增加权限
```
chmod +x shadowsocks.sh
```

## 三、安装
```
./shadowsocks.sh 2>&1 | tee shadowsocks.log
```



## 安装谷歌BBR(19.04以上已自带)
_使用root用户登录，运行以下命令：_
`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh`
安装完成后，脚本会提示需要重启 VPS，输入 y 并回车后重启。
重启完成后，进入 VPS，验证一下是否成功安装最新内核并开启 TCP BBR，输入以下命令：
`uname -r`

_查看内核版本，显示为最新版就表示 OK _
```
sysctl net.ipv4.tcp_available_congestion_control
返回值一般为：
net.ipv4.tcp_available_congestion_control = bbr cubic reno
或者为：
net.ipv4.tcp_available_congestion_control = reno cubic bbr
```
```
sysctl net.ipv4.tcp_congestion_control
返回值一般为：
net.ipv4.tcp_congestion_control = bbr
```
```
sysctl net.core.default_qdisc
返回值一般为：
net.core.default_qdisc = fq
```
```
lsmod | grep bbr
返回值有 tcp_bbr 模块即说明 bbr 已启动。
```


