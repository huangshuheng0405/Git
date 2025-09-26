# Git

将本地代码上传到github上

1.初始化本地仓库

```bash
git init
```

 2.将文件添加到暂存区

```bash
git add .  # 添加所有文件
# 或指定文件：git add 文件名1 文件名2
```

3.提交文件到本地仓库

```bash
git commit -m "提交说明"  # 替换为有意义的提交信息
```

4.关联本地仓库与远程仓库

```bash
git remote add origin https://github.com/你的用户名/你的仓库名.git
```

5.将本地代码推送到github

在推送之前要确保分支是否正确，可以创建分支

```bash
git branch -M main
```

```bash
git push -u origin main  # 首次推送，-u 参数设置默认上游
# 如果默认分支是 master 则使用：git push -u origin master
```

如果是更新已有代码

```bash
git add .
git commit -m "message"
git push
```

### 删除远程仓库

```bash
git remote rm 仓库名称
```

## Error

```
fatal: You are not currently on a branch.
To push the history leading to the current (detached HEAD)
state now, use

    git push origin HEAD:<name-of-remote-branch>
```

这个错误提示表明你当前处于 **"分离头指针（detached HEAD）"** 状态，这意味着你不在任何分支上，而是直接指向了某个具体的提交（commit）。这种状态下无法直接推送代码，需要明确指定推送到远程仓库的哪个分支。

### 直接推送到已有远程分支



```bash
# 直接推送当前提交到远程的 main 分支
git push origin HEAD:main
```

1. 放弃未暂存文件：`git checkout <filename>`
2. 将被修改的文件暂存并提交：`git commit -a`
3. 暂存文件：`git add <filename>`
4. `git init`初始化仓库
5. `git clone`

## git的各种状态

1. `M`-被修改
2. `A`-被添加
3. `R`-重命名
4. `??`-未被跟踪

## git clone

使用`git clone`命令可以从Git仓库拷贝项目，类似于SVN中的 svn checkout，命令格式为：

```bash
git clone <url> [directory]
```

`url`为`git`仓库地址，`directory`为本地目录

## git add

指定某一类文件

```bash
it add *.java
```

指定所有文件

```bash
git add .
```

## git status

我们可以使用 `git status` 命令来查看相关文件的状态

## git commit

`git commit` 将缓存区内容添加到仓库中，可以在后面加`-m`选项，以在命令行中提供提交注释，格式如下：

```bash
git commit -m "第一次版本提交"
```

## git reset HEAD

`git reset HEAD` 命令用于取消已缓存的内容，如我们要取消已提交的`test.txt`文件，可以如下使用：

```bash
git reset HEAD test.txt
```

执行完之后，再使用`commit`提交时，`test.txt`文件不会被提交。

## 分支

### git branch

`git branch`可以查看分支，也可以创建分支，如果没有参数时，`git branch`会列出你在本地的分支；如果有参数时，`git branch`就会创建改参数的分支。

### git checkout (branchName)

`git checkout`可以切换分支

### git merge

`git merge`命令可以将任意分支合并到到当前分支中去

### git branch -d (branchName)

`git branch -d`可以删除分支，删除分支命令格式如下：

```bash
git branch -d (branchname)
```

## git log

在使用 Git 提交了若干更新之后，又或者克隆了某个项目，想回顾下提交历史，我们可以使用`git log` 命令查看

`–oneline` ：查看历史记录的简洁版本
`–graph` ：查看历史中什么时候出现了分支、合并
`–reverse` ：逆向显示所有日志
`–author `：查找指定用户的提交日志
`–since、–before、 --until、–after`： 指定筛选日期
`–no-merges` ：选项以隐藏合并提交

## Git 远程仓库

### git remote add

`git remote add`可以添加一个远程仓库，其命令格式如下：

```bash
git remote add [alias] [url]
```

参数`[alias]`为别名， `[url]`为远程仓库的地址

### git remote

`git remote`可以查看当前有哪些远程仓库

### git remote rm

```bash
git remote rm [repositoryName]
```

