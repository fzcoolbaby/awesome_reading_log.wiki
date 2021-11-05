# 背景
    适合初识git的同学。

# 关键命令行
  ## 在本地创建一个 git 项目
     git init
  ## 查看当前git 项目状态
     git status
## 将当前项目下的文件添加到缓存区
     git add .
## 将缓存区的代码提交
     git commit -m "this is my demo code v1.0"
## 查看commit记录
     git log
## 查看当前分支
     git branch
## 创建一个分支
     git branch -b test
## 切换到test分支
     git checkout test
## 创建一个分支test 并 切换到该分支
     git checkout -b test
## 将test分支上的代码合并到master分支
    git checkout master
    git merge test
## 删除test分支
    git branch -d test 
## 创建版本号
     git tag v1.0
## 将本地代码推到server上
     git push origin master
## 将远程代码拉取到本地
     git pull origin master
## 将远程代码克隆到本地
     git clone git@github.com:fzcoolbaby/awesome_reading_log.git
## 将本地test项目与线上test2项目进行关联
     git remote add origin git@github.com:fzcoolbaby/test.git
## 用户名和邮箱
     git config --global user.name "fzcoolbaby"
     git config --global user.email "fzcoolbaby@163.com"
## 查看两版代码的差异
     git diff <branch1> <branch2>
     git diff <id1> <id2>
## 放弃当前已经add的内容，还原文件
     git stash
## 查看暂存区的内容
     git stash list
## 还原代码
    git stash apply
## 将暂存区的stash删除
    git stash drop
#只删除最近一条stash
    git stash pop
#清空stash
    git stash clear
# merge与rebase
    git checkout master
    git merge test2
    git rebase test2