### 解决Ubuntu合上注销
```
sudo vim /etc/systemd/logind.conf 
将#HandleLidSwitch=suspend改为
HandleLidSwitch=ignore
重启后生效:
service systemd-logind restart
```

## 查看系统当前使用的shell [参考](https://www.jianshu.com/p/d194d29e488c)
`echo $SHELL`

### 查看系统是否安装了zsh
`cat /etc/shells`

### 若没有，则安装zsh
`sudo apt install zsh`

### 切换shell为zsh
` chsh -s /bin/zsh`

### 安装 oh my zsh
`wget https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh -O - | sh`

### 修改主题
` vim ~/.zshrc ` <br>
`ZSH_THEME="ys"`

### 更新配置
`source .zshrc`

### 安装自动补齐插件
**incr.zsh下载**
`wget http://mimosa-pudica.net/src/incr-0.2.zsh `

**创建incr文件夹**
`mkdir .oh-my-zsh/plugins/incr`

**移动至插件库**
`mv ./incr-0.2.zsh  ./.oh-my-zsh/plugins/incr `

**添加至~/.zshrc文件末尾**
`source ~/.oh-my-zsh/plugins/incr/incr*.zsh`

**更新配置**
`source ~/.zshrc`





