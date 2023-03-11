获取干净的仓库
当前远程仓库有2个分支，lvhao-dev 与wcy-dev
先删除本地分支
> git branch -d wcy-dev

删除wcy-dev，恢复lvhao-dev至20230310提交状态
> git push <仓库地址> --delete wcy-dev

开发者1从仓库拉取代码解决冲突后，重新commit、push即可






