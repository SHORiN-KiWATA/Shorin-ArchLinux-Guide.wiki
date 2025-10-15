AUR是archlinux用户仓库，让archlinux拥有了远超其他发行版的软件数量。aur助手用于从aur安装软件。推荐使用yay。常用的还有paru，但是paru有些软件无法安装，所以用yay。



## 方法一：直接从archlinuxcn源安装（推荐）

前面[安装桌面环境前的准备](安装桌面环境前的准备)部分已经添加了archlinuxcn，可以直接pacman安装yay。

   ```
   sudo pacman -S yay 
   ```

如果你没有添加archlinuxcn的话这里是添加方法：

1. 编辑pacman配置文件添加archlinuxcn源

   ```
   sudo vim /etc/pacman.conf
   ```

2. 文件底部写入（ctrl+shift+V粘贴）

   ```
   [archlinuxcn]
   Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch 
   Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch 
   Server = https://mirrors.hit.edu.cn/archlinuxcn/$arch 
   Server = https://repo.huaweicloud.com/archlinuxcn/$arch 
   ```

3. 同步数据库并安装archlinuxcn密钥

   ```
   sudo pacman -Sy archlinuxcn-keyring 
   ```

## 方法二：从github安装

[GitHub - Jguer/yay: Yet another Yogurt - An AUR Helper written in Go](https://github.com/Jguer/yay)

```
sudo pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si && cd.. && rm -rfv yay
```

这条命令有四步，每步之间用&&隔开，意思是前一步完成再运行下一步。第一步用`pacman`安装`git`和`base-devel`，这是git管理工具和编译软件需要的包，`--needed`跳过已经安装的包。第二步`git clone`把链接里的文件下载到本地。第三步`cd`命令进入`yay`目录。第四步`makepkg`编译包。第五步回到`yay`的上级目录删除yay文件夹。

## 下一节：[中文输入法](中文输入法)