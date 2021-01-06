title: git命令的使用
date: 2015-11-1 22:13:10
description: git命令使用小记
categories:



- 工具

\#git 常用命令
文件的状态变化周期
![img](http://upload-images.jianshu.io/upload_images/1124873-c13c1ffd98f93353.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



```
检查当前文件状态
$ git status

跟踪新文件
$ git add README //READ ME进入已暂存状态

状态简览
$ git status -s
 M README
MM Rakefile 
A  lib/git.rb
M  lib/simplegit.rb
?? LICENSE.txt

忽略文件
.gitignore

$ cat .gitignore
*.[oa] //忽略所有以 .o 或 .a 结尾的文件
*~  //忽略所有以波浪符（~）结尾的文件

查看已暂存和未暂存的修改
git diff
git diff --cached //查看已暂存的将要添加到下次提交里的内容

提交更新
git commit -m "Story 182: Fix benchmarks for speed"
git commit -am "Story 182: Fix benchmarks for speed" //跳过使用暂存区域

从已跟踪文件清单中移除,从暂存区域移除
下一次提交时，该文件就不再纳入版本管理了.
$ git rm PROJECTS.md
$ git rm --cached README //从暂存区域移除），但保留在当前工作目录中

移动(重命名)文件
$ git mv file_from file_to

查看提交历史
$ git log

取消暂存的文件
$ git reset HEAD CONTRIBUTING.md

撤消对文件的修改
$ git checkout -- CONTRIBUTING.md

查看远程仓库
$ git remote -v

添加远程仓库
git remote add pb https://github.com/paulboone/ticgit

从远程仓库中抓取与拉取
git fetch 命令会将数据拉取到你的本地仓库 - 它并不会自动合并或修改你当前的工作。 当准备好时你必须手动将其合并入你的工作。
git pull 通常会从最初克隆的服务器上抓取数据并自动尝试合并到当前所在的分支。

推送到远程仓库
git push [remote-name] [branch-name]
```



\#git 分支



```
分支创建
$ git branch testing  //创建分支
$ git checkout -b iss53 //新建一个分支并同时切换到那个分支上
$ git checkout master //切换分支

//合并hotfix到master分支， git commit 来完成合并提交
$ git checkout master
$ git merge hotfix

//删除分支
git branch -d iss53

//查看每一个分支的最后一次提交
$ git branch -v

//新建本地分支，推送到远程，然后设置跟踪关系
$ git branch testing2
$ git push origin testing2:testing2-remote
$ git checkout testing2
$ git branch --set-upstream-to=origin/testing2-remote

//本地新建一个远程同名分支并跟踪
$ git checkout -t origin/testing-remote
```



![img](http://upload-images.jianshu.io/upload_images/1124873-9c2bbaee4af96000.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



# git代码仓库如何迁移



从原地址克隆一份裸版本库。
语法：



```
git clone --bare <repository> <directory.git>
```



例如：



```
 git clone --bare git@git.oschina.net:yiyixiaozhi/BookCode.git
```



然后到新的 Git 服务器上创建一个目标项目（准备迁移过去）。比如新项目地址是：



```
git@github.com:bxh7425014/BookCode.git
```



以镜像推送的方式上传代码到github服务器上，如下：



```
$ cd BookCode.git/
$ git push --mirror git@github.com:bxh7425014/BookCode.git
```



# OSChina git 代码fork及PR指南



2016-09-16



## 分支命名规则：



项目代码分为3个特性分支，命名规则为：
开发版本：特性名_master
测试版本：特性名_test_branch
正式版本：特性名_release_branch
注：如果是默认项目，特性名可以省略。否则需要加上对应的特性名称，比如当前在当前项目基础上给某单位/组织/地域开发项目时，特性名前缀为对应的拼音，首字母大写，比如给西安开发某项目，分支名称为Xian******。



## Fork仓库，本地修改后提交PR



![img](http://upload-images.jianshu.io/upload_images/1124873-d77ec58aaf416bbc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
Fork之后，个人名下就可以看到Fork出来的仓库了，对应的分支也能看到：



![img](http://upload-images.jianshu.io/upload_images/1124873-d52efefad537455f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
找到地址，clone代码下来：



![img](http://upload-images.jianshu.io/upload_images/1124873-b3cd82108c9c04a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



在默认的master分支，修改Fork出来的本地文件：



![img](http://upload-images.jianshu.io/upload_images/1124873-60b2b64f25b104b5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



Commit后，push刚才的修改到OSChina个人名下的master分支：



![img](http://upload-images.jianshu.io/upload_images/1124873-9c8cdbb0cbd9a123.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



刷新OSChina个人名下仓库，可以看到对应的ReadMe文件已经修改了，点击Pull Request：



![img](http://upload-images.jianshu.io/upload_images/1124873-0b5312b0226822fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



制定源分支、目标分支、代码审查人员，



![img](http://upload-images.jianshu.io/upload_images/1124873-1d91321353a43209.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



PR提交给组织了，上面我们指定了“刘超”审查代码，“卞晓辉”进行测试。可以看到状态是未审核，未测试。



![img](http://upload-images.jianshu.io/upload_images/1124873-178e17ff0c71fbc2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



对应的人员会收到审查和测试通知，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-822dcfda7f80e1e1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



审查和测试通过后，可以接受代码合并了，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-3d702887b2c41055.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



合并后，如果还有一次反悔的机会，慎重使用：



![img](http://upload-images.jianshu.io/upload_images/1124873-205ea7f897dbb4c1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
可以看到对应的修改已经更新到主仓库上（XAVito/HelloWorld）。如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-87bb165a503e5d57.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
Fork仓库同步主仓库的最新代码
主仓库主分支更新了内容，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-b0ec26779d130435.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
Fork仓库同步主仓库的更新：



![img](http://upload-images.jianshu.io/upload_images/1124873-12970863eec6e68d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
更新后查看差异（注意当前在Fork仓库的master分支上），有如下两种方式：



![img](http://upload-images.jianshu.io/upload_images/1124873-cda26b8a2e96b307.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-09c8ff0e6a879523.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-8145c10ac70fef06.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
测试在Fork出来的仓库master分支做增量修改并提交（预期会产生冲突）。如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-cbcb2ee21cbfd0c1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-691c4f54038cdd90.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-0e1be28c0bbb3cbc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
试用merge，产生冲突，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-6362cb1c16e24548.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-c5ff4cbe47c28501.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
解决冲突，并提交代码到Fork仓库：



![img](http://upload-images.jianshu.io/upload_images/1124873-5d1721ded279f9fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-b72fb7d848a2f017.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
但与此同时主仓库也前进了，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-8a9e99e74394ba73.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-e24c937f62990392.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-5e32805be1db5015.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-996188a474b64044.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
Fork仓库提交更新到主仓库（PR审查代码勾选上），提交PR后，主仓库收到更新通知了：：



![img](http://upload-images.jianshu.io/upload_images/1124873-51f6b226fb43598c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
审查没有问题，通过，发现和主仓库的修改有冲突了，如下：



![img](http://upload-images.jianshu.io/upload_images/1124873-85626684d12696fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
好办，解决冲突：



![img](http://upload-images.jianshu.io/upload_images/1124873-bbcd66a3f74fb6e5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-56be3c50955ce64e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



![img](http://upload-images.jianshu.io/upload_images/1124873-bed54a5cd6196fbe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
注：对于冲突的代码，代码审核人员必须要大家解决冲突，对于存在冲突的PR，关闭PR并评论。
进一步学习
合并最近的多次提交
[参考地址](https://git-scm.com/book/zh/v2/Git-工具-重写历史)
变基
分支是很让人讨厌的，因为代码提交历史不够整洁。也有办法让他归到一个分支上去，使用rebase。方法请参考【[变基](https://git-scm.com/book/zh/v2/Git-分支-变基)】。

# git常用命令

git常用命令
git 命令
文件的状态变化周期



1. 检查当前文件状态

1. $ git status

1. 

1. 跟踪新文件

1. $ git add README //READ ME进入已暂存状态

1. 

1. 状态简览

1. $ git status -s

1. M README

1. MM Rakefile

1. A lib/git.rb

1. M lib/simplegit.rb

1. ?? LICENSE.txt

1. 

1. 忽略文件

1. .gitignore

1. 

1. $ cat .gitignore

1. *.[oa] //忽略所有以 .o 或 .a 结尾的文件

1. *~ //忽略所有以波浪符（~）结尾的文件

1. 

1. 查看已暂存和未暂存的修改

1. git diff

1. git diff --cached //查看已暂存的将要添加到下次提交里的内容

1. 

1. 提交更新

1. git commit -m "Story 182: Fix benchmarks for speed"

1. git commit -am "Story 182: Fix benchmarks for speed" //跳过使用暂存区域

1. 

1. 从已跟踪文件清单中移除,从暂存区域移除

1. 下一次提交时，该文件就不再纳入版本管理了.

1. $ git rm PROJECTS.md

1. $ git rm --cached README //从暂存区域移除），但保留在当前工作目录中

1. 

1. 移动(重命名)文件

1. $ git mv file_from file_to

1. 

1. 查看提交历史

1. $ git log

1. 

1. 取消暂存的文件

1. $ git reset HEAD CONTRIBUTING.md

1. 

1. 撤消对文件的修改

1. $ git checkout -- CONTRIBUTING.md

1. 

1. 查看远程仓库

1. $ git remote -v

1. 

1. 添加远程仓库

1. git remote add pb https://github.com/paulboone/ticgit

1. 

1. 从远程仓库中抓取与拉取

1. git fetch 命令会将数据拉取到你的本地仓库 - 它并不会自动合并或修改你当前的工作。 当准备好时你必须手动将其合并入你的工作。

1. git pull 通常会从最初克隆的服务器上抓取数据并自动尝试合并到当前所在的分支。

1. 

1. 推送到远程仓库

1. git push [remote-name] [branch-name]



git 分支



1. 分支创建

1. $ git branch testing //创建分支

1. $ git checkout -b iss53 //新建一个分支并同时切换到那个分支上

1. $ git checkout master //切换分支

1. 

1. //合并hotfix到master分支， git commit 来完成合并提交

1. $ git checkout master

1. $ git merge hotfix

1. 

1. //删除分支

1. git branch -d iss53

1. 

1. //查看每一个分支的最后一次提交

1. $ git branch -v

1. 

1. //新建本地分支，推送到远程，然后设置跟踪关系

1. $ git branch testing2

1. $ git push origin testing2:testing2-remote

1. $ git checkout testing2

1. $ git branch --set-upstream-to=origin/testing2-remote

1. 

1. //本地新建一个远程同名分支并跟踪

1. $ git checkout -t origin/testing-remote

Git
-repo安装（管理员权限）
1、拷贝repo文件至/usr/bin目录下
2、增加+x权限即可：sudo chmod +x /usr/bin/repo
更新.repo分支信息命令：
进入manifests文件夹，
git remote update
git checkout origin/master



- 我们经常使用的几个git命令：



```
git checkout -t origin/分支名 创建跟踪分支
git checkout -b 分支名 创建本地分支
git branch -a 查看本git库的所有分支
git branch 查看自己创建的分支
git status 查看当前修改了哪些文件
git diff 查看当前修改内容
git commit -m "注释" 提交修改到当前分支
git push 上传到服务器
git pull 更新本库及本地代码
git cherry-pick 提交号 将其它分支上的提交挪到当前分支上
repo sync . 作用同git pull
```



- 回退本地的提交示例：
  git reset --hard 8963bbd4004a60630b1aa062cbb2822d97ced799

- 查看远程仓库的log示例：
  git log remotes/origin/branch_xxx



查看一个文件的所有提交历史：



```
git log -p filename
```



#### 简易的命令行入门教程:



Git 全局设置:



```
git config --global user.name "卞晓辉"
git config --global user.email "bxh7425014@163.com"
```



创建 git 仓库并跟踪远程仓库:



```
mkdir test
cd test
git init
touch README.md
git add README.md
git commit -m "first commit"
git remote add origin git@gitee.com:yyxz/test.git
git push -u origin master
```



已有仓库?



```
cd existing_git_repo
git remote add origin git@gitee.com:yyxz/test.git
git push -u origin master
```