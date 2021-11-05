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
## 创建版本号
     git tag v1.0
## 查看当前分支
     git branch
## 创建一个分支
     git branch -b test
## 切换到test分支
     git checkout test
## 创建一个分支test 并 切换到该分支
     git checkout -b test
## 放弃当前已经add的内容，还原文件
     git stash
## 重新启动之前更改的内容
     git stash apply
##将远程的项目与当前项目进行合并
    git remote add g