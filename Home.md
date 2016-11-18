## 如何获取作业？

TODO: newBranch这些东西最好在最前面说明以下是变量，比如你可以说<branch-name>表示你自己想要给branch取的名字。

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

此时你会进入一个vi界面，Shirt+‘：’  然后输入wq，再按回车就会退出界面。

然后可能你的分支名后面会有rebase +一个分数，这个说明出现了冲突，继续以下步骤。
git add .

git rebase --continue
这两步重复来，直到你的分支名后面分数消失。
```

### 4. 写好作业后，提交作业到自己分支
```bash
git checkout yourbranch

git add .        (注意：add之后还有一个空格，一个‘.’,并且这个操作必须在，你把老师作业pull下来之后作业所在的目录下完成)

git commit -i "homework"（这里的homework只是个例子，说明我交的东西的类型是作业，可以所交东西的类型更改）

git push origin yourbranch(TODO: 是不是还漏掉了怎么配置up-stream,这样就不需要带上branch　name了【这个是真的不会，网上的都看不懂】)
