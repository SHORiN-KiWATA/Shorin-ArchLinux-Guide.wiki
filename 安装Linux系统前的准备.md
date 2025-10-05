# 安装前的准备

## 解决双系统安装后时间错乱

参考链接：
[双系统时间同步-CSDN博客](https://blog.csdn.net/zhouchen1998/article/details/108893660)

windows下管理员身份打开powershell 运行

```
Reg add HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation /v RealTimeIsUniversal /t REG_DWORD /d 1
```

windows默认读取主板硬件时间作为本地时间，如果你在中国就是UTC+8。而当你使用linux时，硬件时间会被改成标准UTC时间，linux读取到硬件时间之后根据系统内部设置的时区对UTC时间进行加减。当你这时重启到windows，windows读取到的硬件时间就是标准UTC时间，而windows默认硬件时间就是本地时间，所以会直接把这个标准UTC时间显示出来。

上面这条命令修改注册表，让windows采用和Linux相同的策略，默认硬件时间为UTC，根据系统设置的时区进行相应的加减后再显示。

## 下载archlinux iso文件

[官网下载](https://archlinux.org/download/)

官网的下载页面往下翻可以看到中国的镜像站，下载速度应该会快一些。

## 制作系统盘

### 方法一 ：压缩卷（没有u盘使用这个方法）

1. windows系统内win+x键，选择磁盘管理。找到想安装archlinux的位置，右键选择压缩卷，空出磁盘空间。

2. 右击空出的空间选择新增简单卷，大小设置为4096MB（足够装下iso里面的文件就行），盘符随意，格式化选择FAT32。

3. 双击打开iso，把里面的内容粘贴进刚刚新建的盘符里。

4. 重启选择bios启动项

### 方法二：ventoy

[ventoy/Ventoy: A new bootable USB solution.](https://github.com/ventoy/Ventoy)

ventoy制作的系统盘可以存放多个系统镜像，推荐。

不知道怎么下载的话下载[图吧工具箱](https://www.tbtool.cn/)，在“其他工具”页面里有ventoy

### 如果你的电脑开启了安全启动，要在bios关闭安全启动才能进入系统盘的live环境。