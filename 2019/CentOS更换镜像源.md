

```
备份
[root@xa-yyxz sda320GB]# mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
下载新的 CentOS-Base.repo 到 /etc/yum.repos.d/
[root@xa-yyxz sda320GB]# wget -O /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
运行 yum makecache 生成缓存
# yum makecache
```



https://developer.aliyun.com/mirror/centos?spm=a2c6h.13651102.0.0.3e221b11ya1Fhg

