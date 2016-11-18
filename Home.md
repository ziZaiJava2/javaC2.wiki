## 如何获取作业？

初始条件：
* 安装git
* 申请github账号
* 账号被加入到作业的项目中（需要自己通过邮件确认），否则只能获取，不能提交作业


### 1. clone作业项目，这个只需要最开始做一次

```bash
git clone git@github.com:ziZaiJava2/javaC2.git
```

### 2. 创建自己的分支以及远程分支
```bash
git branch "newbranch"

git checkout yourbranch

git push origin yourbranch
```
### 3. 获取每次老师发布的作业

```bash
git checkout master

git pull

git checkout youtbranch

git rebase -i master
```

### 4. 提交作业到自己分支
```bash
git checkout yourbranch

git add .            (add之后还有一个空格，一个‘.’)

git commit -i "homework"

git push origin yourbranch
