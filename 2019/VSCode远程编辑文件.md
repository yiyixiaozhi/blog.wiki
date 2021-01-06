VSCode远程编辑文件

title: SSH登录远端后，使用本地VS Code编辑远端文件
date: 2019-01-26
description:
categories:



- 工具
  tags:

> 微信公众号：**[一一小知](#jump_1)**
> 问题或建议，请公众号留言



# 远程Linux安装rmate



```
wget https://raw.githubusercontent.com/sclukey/rmate-python/master/bin/rmate
chmod +x ./rmate
mv ./rmate /usr/local/bin/rmate
```



# vs code安装`remote vscode`插件



重启vs code加载插件。



启动插件：`ctrl + shift + P`输入`remote`，点击`Remote: Start Server`。



连接远程系统：powershell输入：



```
ssh -R 52698:127.0.0.1:52698 root@hw.bianxh.top
```



这里52698是插件默认端口。如下图：



> 这里也配置了插件自启动：`remote vscode`插件自动加载：`文件>首选项>设置`，搜索remote：



![img](https://images.gitee.com/uploads/images/2019/0126/163009_e8dc7024_438941.png?x-oss-process=image%2Fresize%2Cw_1200)



之后输入密码ssh连接远程Linux系统即可。



# 编辑文件



打开要编辑的文件，例如：



```
rmate -p 52698 /etc/rc.local
```



vs code编辑区就会自动打开该文件。



设置了端口之后，这样子也是可以的：



```
rmate /etc/rc.local
```