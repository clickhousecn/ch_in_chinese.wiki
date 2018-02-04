> 如果你已经熟悉翻译流程了，那么如何在 Github Fork新分支贡献翻译呢？

## Clone 源代码
  `➜  ~ git clone git@github.com:clickhousecn/ch_in_chinese.git`


## Fork 源代码到自己的 Repo 中
  
   在 [ch_in_chinese](https://github.com/clickhousecn/ch_in_chinese) 中，点击 Fork，将 Repo fork 在自己的路径下，比如我私人的 repo 路径就是 `https://github.com/sundy-li/ch_in_chinese`


## 在命令行中添加自己的 remote 源

```
   ➜  ch_in_chinese git:(master) git remote -v
   origin	git@github.com:clickhousecn/ch_in_chinese.git (fetch)
   origin	git@github.com:clickhousecn/ch_in_chinese.git (push)
   ➜  ch_in_chinese git:(master) git remote add sundy git@github.com:sundy-li/ch_in_chinese.git
```
其中sundy名字根据个人爱好随意变换

## 切换到你本次翻译的分支名，规范中使用 issue 的序号即可

```
➜  ch_in_chinese git:(master) git checkout -b 5
Switched to a new branch '5'
➜  ch_in_chinese git:(5)
```

## 翻译修改文件后，使用 `git commit` 提交， 并且 `git push ` 到自己的 remote 仓库中

```
➜  ch_in_chinese git:(5) ✗ git commit -am "添加Interface翻译"
➜  ch_in_chinese git:(5) ✗ git push sundy 5
```

## 打开浏览器，在自己的 Repo 页面下，新建一个 Pull Request 即可


