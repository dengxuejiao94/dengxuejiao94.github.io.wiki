获取干净的仓库
当前远程仓库有2个分支，lvhao-dev 与wcy-dev
目标：合并lvhao-dev至wcy-dev，然后删除lvhao-dev

并行开发：

成员1和成员2，远程仓库中主分支 remote/origin 
远程开发分支remote/dev1 remote/dev2
测试员1，仅拉取代码，不上传代码

当前远程仓库中仅有remote/origin 

member1开发新功能1-1，开发前，先从仓库拉取最新主分支代码
> git pull <仓库地址> <下拉的远程分支名>

新建一个功能分支feature1-1
> git checkout -b dev1   //创建本地分支dev1

在本地开发完成后（此时提测但并未通过测试），提交并push到remote/feature1-1
> git push <仓库地址> remote/dev1 //将本地分支dev1推送到远程

> git branch --set-upstream-to=<仓库地址>/remote/dev1 //将当前本地分支关联到远程分支/remote/dev1




