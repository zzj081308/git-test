# git test

  这里演示git的基础测试操作（Windows11）

下载和安装就不演示了，仙人指路：https://git-scm.com/install/

## Git Bash

桌面右键打开“显示更多选项”（鬼知道为什么win11为什么要多此一举）

![](pic/Snipaste_2026-11-27_16-05-53.png)

里面有“Open Git Bash here”

![](C:\Users\27891\Desktop\git test\pic\Snipaste_2026-11-27_16-06-10.png)

打开就相当于是一个linux控制台

你甚至可以运行ls这样的linix命令

![](pic/Snipaste_2026-11-27_16-09-38.png)

## 创建版本库

进入演示文件夹，我在里面放了点演示文件

```bash
cd git_test
```

![](pic/Snipaste_2026-11-27_16-14-41.png)

创建版本库

```bash
git init
```

执行后会多出一个`.git`目录

![](pic/Snipaste_2026-11-27_16-17-37.png)

## 提交文件

然后把相关文件提交到版本库，可以`git add [文件名]`一个个提交，这里直接全部提交

```bash
git add .
```

这还没完，再用`commit`命令将修改传送到版本库

`git commit --message "提交注释"`这里需要添加提交的注释，可用-m简写

```bash
git commit -m "第一次提交"
```

![](pic/Snipaste_2026-11-27_16-25-05.png)

可以看见已经提交到版本库

这里由于本markdown是一起在这个文件夹所以相关截图也一并提交了

这就是一次提交

## 修改文件

这里改一下文件1的内容，删除文件2，再新增一个文件`test3.txt`

![](pic/Snipaste_2026-11-27_16-32-21.png)

### 检查状态

来检查一下状态

```bash
git status
```

![](pic/Snipaste_2026-11-27_16-35-03.png)

可以看到被删除和修改的文件

还可以用`diff`命令查看详细修改

```bash
git diff test1.txt
```

![](pic/Snipaste_2026-11-27_16-38-19.png)

把此次修改提交，但删除文件3

```bash
git add .
git rm 'test3.txt'
git commit -m "一些修改"
```

![](pic/Snipaste_2026-11-27_16-44-24.png)

### 查看日志

`git log`可以查看项目日志

![](pic/Snipaste_2026-11-27_16-46-09.png)

这里甚至还有我以前绑定的头歌仓库信息，竟然有我的学号和邮箱

## 克隆版本库

其实就是复制文件夹啦

这里把test文件夹及内容克隆一份，先回到上级目录

```bash
cd ..
git clone git_test git_test_clone
```

![](pic/Snipaste_2026-11-27_16-58-18.png)

克隆成功

![](pic/Snipaste_2026-11-27_16-58-45.png)

## 跨库获取修改

在克隆库增加文件2

![](pic/Snipaste_2026-11-27_17-02-15.png)

从克隆的库里获取修改