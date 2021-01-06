---
title: IDEA配置
date: 2019-01-24
description: IDEA配置
categories:
- 工具
tags:
---

# application.properties中的中文乱码 

解决application.properties中的中文，java读取后的乱码问题：

读取示例：

```
@Value("${wx.service.smsSign}")
private String smsSign;
```

File -> Settings -> Editor -> File Encodings，将Properties Files (*.properties)下的Default encoding for properties files设置为UTF-8，将Transparent native-to-ascii conversion前的勾选上。
注意：做了上面操作后，一定要重新创建application.properties，才有效。