七牛云SSL证书更新

简述：
在七牛云的对象存储部署了静态资源，通过https进行访问。

Tips：
1. 阿里云购买免费的SSL证书。
2. 更新pem证书到七牛云上。

前提：购买了阿里云的域名。

# 阿里云控制台购买SSL证书

进入路径：
产品与服务 -> SSL证书（应用安全）

然后可以看到有`购买证书`按钮，点击。
```
域名类型：单个域名
证书类型：DV域名级SSL
证书等级：免费版
证书品牌：DigCert（原Symantec）
服务时长：1年
```
支付0元成功后，可以在控制台看到有待申请的证书：
![20210105112036](http://bxh7425014.bianxh.top/img/2020/20210105112036.png)
点击`证书申请`，填写要绑定的域名等信息后，提交审核。
![20210105112443](http://bxh7425014.bianxh.top/img/2020/20210105112443.png)
接下来回到控制台下载nginx版本的证书。
可以看到两个文件：
```
5018288_api2.bianxh.top.pem
5018288_api2.bianxh.top.key
```

# 更新证书到七牛云对象存储上

进入[证书服务](https://portal.qiniu.com/certificate),上传自有证书。
![20210105113047](http://bxh7425014.bianxh.top/img/2020/20210105113047.png)

进入相关的[对象存储bucket](https://portal.qiniu.com/kodo/bucket)，绑定https域名，可以看到CNAME，回到阿里云域名控制台配置CNAME即可。