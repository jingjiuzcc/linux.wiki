## 安装polipo
```
sudo apt install polipo
```

## 配置polipo,打开/etc/polipo/config
```
logSyslog = true
logFile = /var/log/polipo/polipo.log
socksParentProxy = "localhost:1080"
socksProxyType = socks5
logLevel=4
```
## 重启polipo
```
sudo service polipo restart
```
## 验证
```
$curl ip.gs
当前 IP：*.*.*.* 来自：中国
$http_proxy=http://localhost:8123 curl ip.gs(或export http_proxy=http://localhost:8123之后再curl ip.gs)
当前 IP：*.*.*.* 来自：美国
```
## 撤销
`unset http_proxy`

## git设置代理
```
git config --global http.proxy=localhost:8123
```

## 别名使用代理，打开~/.bashrc
```
alias gp="config --global http.proxy=localhost:8123"
alias hp="http_proxy=http://localhost:8123"
```
