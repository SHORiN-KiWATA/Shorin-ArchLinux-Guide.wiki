目录

- [Niri简介](安装Niri#什么是niri)
- [更换Shell](安装Niri#可选更换shell为fish)
- [安装Niri](安装Niri#安装)
- [显示器配置](安装Niri#显示器配置)
- [鼠标设置](安装Niri#关闭鼠标加速)
- [基础组件](安装Niri#重要程序)
- [系统语言](安装Niri#修改系统语言为中文)
- [中文输入法](安装Niri#安装中文输入法)
- [文件管理器](安装Niri#配置图形化文档管理器)
- [锁屏设置](安装Niri#锁屏)
- [电源管理](安装Niri#自动熄屏锁屏休眠)
- [蓝牙](安装Niri#蓝牙)
- [剪贴板](安装Niri#剪贴板)
- [截图配置](安装Niri#截图)
- [屏幕分享](安装Niri#屏幕分享)
- [软件商店](安装Niri#软件商城)
- [窗口切换](安装Niri#alttab切换窗口)
- [亮度调节](安装Niri#笔记本屏幕亮度调节)
- [壁纸管理](安装Niri#壁纸切换)
- [面板(Waybar)](安装Niri#面板任务栏)
- [进阶配置](安装Niri#niri配置文件修改)
- [Overview壁纸](安装Niri#设置overview背景壁纸)
- [大写锁定](安装Niri#可选大写锁定显示)
- [自动登录](安装Niri#可选自动登录)
---

## 这是你在这篇文章之后能够获得的niri环境

![](pictures/waybar-bottom-niri.png)

视频教程：[「Niri入门指南」颠覆传统桌面体验，最适合新手的窗口管理器](https://www.bilibili.com/video/BV1fgUEBMEMZ/?share_source=copy_web&vd_source=1c6a132d86487c8c4a29c7ff5cd8ac50) 

如果你想用我的配置文件一键安装niri，看：https://github.com/SHORiN-KiWATA/shorin-arch-setup

由于Niri很特别，所以简单介绍一下。

## 什么是Niri？

Niri官方repo的demo视频用几分钟简单地演示了Niri的特性，绝对值得一看：[Niri演示视频](https://github.com/YaLTeR/niri)

Niri的一切都是围绕scrolling layout滚动布局设计的。niri有三大特点：

1. 无限卷轴式平铺

    传统桌面不论是win、mac、kde、gnome、hyprland、sway，它们的工作区都只有一个屏幕的大小，新开的窗口会挤占其他窗口的空间。而Niri的工作区可以横向无限延伸，像是一个无限长的“卷轴”。

2. 垂直工作区切换

    顾名思义，工作区切换是垂直的而不是常见的水平切换。

3. 动态工作区数量增减

4. column合并

    可以将窗口合并到同一列，甚至可以开启标签页，这让niri可以同时做到mater布局、网格布局和标签页布局。

5. 其他细节设计

    比如overview、快捷键教程、舒适的默认配置等等。

这些结合起来组成了极其舒适的桌面体验。

- niri的“致命”问题

    1. fcitx5导致gtk应用无法弹出窗口。比如nautilus的“重命名”、easyeffects的“添加效果”。解决方法是设置一个快捷键开关输入法。（后记：设置GTK_IM_MODULE=fcitx环境变量可以解决nautilus重命名的问题，其他异常的程序也可以尝试这个设置，但不一定有效，这个bug仍在排查中）

## 可选：更换shell为fish

[FishShell](https://fishshell.com/)

由于会频繁用到命令行，有一个便利的shell会方便很多

```
sudo pacman -S fish
```

运行`fish`命令即可打开fish。如果想在打开终端的时候自动进入fish的话可以设置类似`kitty -e fish` `ghostty -e fish`这样的快捷键.


##  安装

[Niri-Getting-Started](https://yalter.github.io/niri/Getting-Started.html)

1. 安装

    ```
    sudo pacman -S niri xwayland-satellite xdg-desktop-portal-gnome fuzzel alacritty（自己喜欢的终端仿真器）firefox   
    ```

    出现选项选择`pipewire-jack`

    `niri`本体

    `xwayland-satellite`提供xwayland功能

    `xdg-desktop-portal-gnome`是niri推荐使用的桌面门户，提供文件选择、屏幕分享等功能

    `fuzzel`是niri默认的程序启动器

    `alacritty`是niri默认的终端仿真器

    `firefox`是linux上最好的浏览器

2. 第一次运行（此时会生成配置文件）

    运行`niri-session`打开niri会话。有显示管理器的话在显示管理器切换会话。

3. 可选：修改默认终端

    super+shift+E退出niri

    ```shell
    vim ~/.config/niri/config.kdl
    ```

    PS：没有特指的话后文所有“编辑配置文件”指的都是这个文件。

    `/`键，搜索`alacritty`；

    找到：
    ```
    Mod+T hotkey-overlay-title="Open a Terminal: alacritty" { spawn "alacritty"; }
    ```

    `hotkey-overlay-title="Open a Terminal: alacritty"`是在设置super+shift+/打开的界面里的显示内容。

    把`spawn "alacritty"`改成`spawn "kitty" "-e" "fish"`

    - 关于niri设置自定义快捷键

        在niri配置文件里自己新增的快捷键会自动添加进快捷键教程

        当按下快捷键运行的命令有多个部分时，有两种写法，一种是`spawn`，以空格为界，把命令分段写在多个引号里。

        ```
        spawn "kitty" "-e" "fish"
        ```
        另一种是`spawn-sh`，命令不用分段，直接写在一个引号里

        ```
        spawn-sh "kitty -e fish"
        ```
        `-sh`的写法性能消耗会略高一点（但是方便）

4. 基础使用方法

    `super+shift+/`打开重要快捷键教程

    `super+t`打开终端

    `super+d`打开应用启动器

    `super+u/i`上下切换工作区
    
    知道这些就可以开始使用niri啦。

## 显示器配置

[niri_wiki_outputs](https://github.com/YaLTeR/niri/wiki/Configuration:-Outputs)

1. 运行命令获取显示器信息

   ```
   niri msg outputs
   ```

   ```shell
   Output "BOE NE156QHM-NY1 Unknown" (eDP-1)
     Current mode: 2560x1440 @ 165.000 Hz (preferred)
     Variable refresh rate: supported, disabled
     Physical size: 340x190 mm
     Logical position: 0, 0
     Logical size: 1920x1080
     Scale: 1.3333333333333333
     Transform: normal
     Available modes:
       2560x1440@165.000 (current, preferred)
       2560x1440@60.000 (preferred)
   ……………………
   Output "Shenzhen KTC Technology Group H27T22C 0x00000001" (DP-2)
     Current mode: 2560x1440 @ 180.000 Hz
     Variable refresh rate: supported, disabled
     Physical size: 600x330 mm
     Logical position: 1925, 0
     Logical size: 2560x1440
     Scale: 1
     Transform: normal
     Available modes:
       2560x1440@59.951 (preferred)
       2560x1440@180.000 (current)
       2560x1440@164.999
   ………………
   ```

   类似这样的东西，记住``eDP-1``和``DP-2``这部分，然后在``avaliable modes``里找到自己需要的模式，格式为``分辨率@刷新率``。

2. 配置文件内修改``output{}``

   做斜杠搜索`output`在示例配置下面自己写一个

   ```rust
   output "eDP-1"{
   	//分辨率和刷新率
   	mode "2560x1440@165"
   	//缩放倍率
   	scale 1.33
   	//位置，x=0 y=0代表最左上角
   	position x=0 y=0
   	//启动时聚焦此显示器
   	focus-at-startup
   	//取消下面这行的注释设置可变刷新率
   	//variable-refresh-rate 
   	//取消下面这行的注释可以设置旋转，参数有：90, 180, 270, flipped（水平翻转）, flipped-90（水平翻转后旋转）, flipped-180 and flipped-270
   	//transform "90"
   
   }
   ```

   有多个显示器的话就再写一个``output{}``，把最左上角的显示器的位置设置为`position x=0 y=0`，然后计算其他显示器的位置。
   
   我的eDP-1显示器位置是``x=0 y=0``在最左上角，我想把DP-2显示器放在它的右边，那就要更改``x=0``的值。eDP-1是2560x1440分辨率，1.33缩放，那横向就是2560/1.33=1924.81203008，约等于1925。那我DP-2的位置就是``x=1925 y=0``。其他位置也是按照这个方法计算。想放在下面就修改y轴的值。设置了旋转的话计算的时候横竖的值也要对应旋转。

   ```rust
    output "DP-2"{
   	mode "2560x1440@180"
   	scale 1
   	position x=1925 y=0
   }
   ```

## 关闭鼠标加速

[niri_wiki_input](https://github.com/YaLTeR/niri/wiki/Configuration:-Input)

找到``input{mouse{}``取消`accel-profile "flat"`的注释。

```
mouse {
    //取消下面这行注释修改鼠标速度，正数加快，负数减慢
    //accel-speed -0.2
    //鼠标加速是默认开启的，设置这一行可以关闭鼠标加速度
    accel-profile "flat"
    //滚轮滚动速度，如果是负号的话会变更方向
    //scroll-factor horizontal=2.0 vertical=-1.0 
}
```

## 重要程序

[Niri-List-of-Important_Software](https://yalter.github.io/niri/Important-Software.html)

[Niri-XWayland](https://yalter.github.io/niri/Xwayland.html)

1. 安装
    ```
    sudo pacman -S libnotify mako polkit-gnome 
    ```
    `mako`精简好用的通知服务

    `polkit-gnome`软件会通过这个软件询问权限，没有的话就无法启动那些需要权限的软件

2. 设置重要程序随着niri启动

    niri会话是作为systemd服务启动的，所以可以用systemd启动那些重要程序，但是为了方便移植配置文件，用修改niri配置文件的方式会更方便。

    ```
    vim ~/.config/niri/config.kdl
    ```
    搜索`spawn-at-startup`，在合适的地方写入：
    ```
    spawn-at-startup "/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1"

    spawn-at-startup "mako"
    ```

3. 现在启动
   
    ```
    /usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 & disown 
    ```

    ```
    mako & disown 
    ```
    `&`代表在终端后台运行，这样就可以运行其他命令了。`disown`命令从终端解绑程序

- 编辑mako的配置文件设置通知的显示时长

    ```
    mkdir -p ~/.config/mako
    vim ~/.config/mako/config
    ```

    ```
    default-timeout=8000
    border-radius=8
    ```
## 修改系统语言为中文

利用配置文件提供的环境变量功能设置系统语言。

```
environment {
    LANG "zh_CN.UTF-8"
    LC_CTYPE "en_US.UTF-8"
}
```

用`LANG`变量设置本地化使用中文。再把`LC_CTYPE`设置为英文解决输入法漏字的异常

- 也可以反过来。本地化使用英文，但用`LC_MESSAGES`设置界面为中文。

    ```
    environment {
        LC_MESSAGES "zh_CN.UTF-8"
    }
    ```

- 如果是archinstall安装，需要进行如下操作：

  1. ```
     sudo vim /etc/locale.gen 
     ```

  2. 左斜杠键搜索，取消`zh_CN.UTF-8`的注释

  3. ```
     sudo locale-gen
     ```

  4. 登出


## 安装中文输入法

0. 需要[添加archlinuxcn](yay-AUR助手)

1. 安装
    
    看中文输入法一节：[中文输入法](中文输入法)

2. 设置环境变量

    在environment里面写入`XMODIFIERS "@im=fcitx"`即可

3. 现在启动

    ```
    fcitx5 -d
    ```

4. 自动启动

    ```
    spawn-at-startup "fcitx5" "-d"
    ```

5. 可选：输入法导致gtk应用异常

    fcitx5会导致部分gtk应用无法弹出窗口，可以设置一个快捷键开启和关闭输入法。
    ```
    Mod+F1 {spawn-sh "pkill fcitx5 || fcitx5";} 
    ```

## 配置图形化文档管理器

### nautilus

安装`xdg-desktop-portal-gnome`会默认把`nautilus`装上，这是gnome的文档管理器。使用这条命令补全nautilus的功能。

```
sudo pacman -S ffmpegthumbnailer gvfs-smb nautilus-open-any-terminal file-roller gnome-keyring gst-plugins-base gst-plugins-good gst-libav
```

`ffmpegthumbnailer`视频预览

`gvfs-smb` 检查可挂载的外部设备，访问smb分享等功能

`nautilus-open-any-terminal` 右键从此处打开终端

`file-roller` 提供压缩解压缩功能

`gnome-keyring`提供密码保存功能。第一次保存密码会让你设置keyring的密码，可以空着。

`gst-plugins-base gst-plugins-good gst-libav`这些让你可以预览视频信息

可选：

`nautilus-image-converter`右键方便调整图片大小或者旋转

`libheif webp-pixbuf-loader libopenraw gst-plugins-bad gst-plugins-ugly`提供更多视频、图片格式支持

`gnome-font-viewer`字体缩略图

-  更改默认终端为kitty

    [set kitty as default terminal in Thunar  ](https://www.reddit.com/r/xfce/comments/uhii90/set_kitty_as_default_terminal_in_thunar/)

    thunar和nautilus都默认使用gnome-terminal，通过链接把kitty伪装成gnome-terminal。

    ```
    sudo ln -s /usr/bin/kitty /usr/bin/gnome-terminal
    ```

- 设置右键从此处打开终端的shell为fish

    从nautilus右键打开kiity默认是bash，这里介绍另一种打开kitty就是fish的方法:

    可以修改kitty的配置文件设置kitty的shell为fish

    ```
    vim ~/.config/kitty/kitty.conf
    ```
    写入
    ```
    shell /usr/bin/fish
    ```
    美化kitty的部分在这里：[kitty美化](终端美化#Kitty美化)


- 设置快捷键

    ```
    vim ~/.config/niri/config.kdl
    ```

    搜索bind

    ```
    Mod+E { spawn "nautilus";}
    ```

- 如果nautilus启动慢

    是因为gtk4使用的新的渲染器和n卡驱动工具之间有一些兼容性问题，即这个包：'nvidia-utils'，解决办法是编辑nautilus的环境变量，使用旧的渲染器。

    ```
    env GSK_RENDERER=gl nautilus
    ```

- 如果无法打开重命名窗口

    加上`GTK_IM_MODULE`环境变量
    ```
    env GSK_RENDERER=gl GTK_IM_MODULE=fcitx nautilus
    ```

### thunar

[Xfce4-Projects](https://www.xfce.org/projects)

如果你不想用nautilus，我推荐使用`xdg-desktop-portal-gtk`的thunar。thunar功能强大且内存占用仅50MB，推荐。

```
sudo pacman -S --needed xdg-desktop-portal-gtk thunar tumbler ffmpegthumbnailer poppler-glib gvfs-smb file-roller thunar-archive-plugin gnome-keyring thunar-volman gvfs-mtp gvfs-gphoto2 webp-pixbuf-loader
```

`xdg-dekstop-portal-gtk`是gtk的xdg桌面门户

`tumbler`提供图片预览功能

`ffmpegthumbnailer`视频预览

`poppler-glib`pdf预览

`gvfs-smb` 检查可挂载的外部设备，访问smb分享等功能

`file-roller` 提供压缩解压缩功能

`thunar-archive-plugin`在thunar的右键菜单添加压缩解压缩选项

`gnome-keyring`提供密码保存功能。第一次保存密码会让你设置keyring的密码，可以空着。

`thunar-volman`自动管理移动硬盘等设备

`gvfs-mtp`连接手机

`gvfs-gphoto2`连相机

`webp-pixbuf-loader` webp缩略图

远程服务器上的图片的缩略图预览功能需要在首选项里手动开启。

- 清理没什么用的侧边栏书签

    在侧边栏的空白处右键即可设置显示哪些东西

- 右键从此处打开终端

    thunar提供了强大的自定义右键功能。

    点击左上角编辑 > 配置自定义动作 > 选中open in terminal here > 点击小齿轮 > 命令改成`kitty -e fish`

- 配置门户

    ```
    mkdir -p ~/.config/xdg-desktop-portal/
    vim ~/.config/xdg-desktop-portal/niri-portals.conf
    ```
    ```
    [preferred]
    default=gnome;gtk;
    org.freedesktop.impl.portal.FileChooser=gtk
    ```

    `default=gnome;gtk;`设置默认portal是gnome，如果gnome不行就fallback到gtk。
    
    `org.freedesktop.impl.portal.FileChooser=gtk`设置文件选择器用gtk

    如果你使用的是kde的dolphin，可以把gtk改成kde。

- 如果使用dolphin没有默认应用菜单可以看

    ```
    sudo pacman -S archlinux-xdg-menu
    ```

    编辑niri的环境变量

    ```
    XDG_MENU_PREFIX "arch-"
    ```

## 锁屏

niri默认使用swaylock

1. 安装

    ```
    sudo pacman -S swaylock-effects
    ```

2. 创建目录并编辑配置文件

    ```
    mkdir -p ~/.config/swaylock
    vim ~/.config/swaylock/config
    ```

    ```
    screenshots
    clock
    indicator
    indicator-radius=200
    indicator-thickness=15
    effect-blur=10x5
    ```

    从上到下分别是：

    ```
    用桌面当背景
    显示时钟
    显示圆环
    圆环大小
    圆环粗细
    背景模糊
    ```

niri配置文件默认设置了一个Mod+Alt+L锁屏的快捷键，可以搜索swaylock自行修改

## 自动熄屏锁屏休眠

    使用swayidle

1. 安装
    ```
    sudo pacman -S swayidle
    ```

2. 创建swayidle脚本

    虽然niri的wiki说可以使用systemd，但是为了方便移植，我使用脚本

    ```
    mkdir -p ~/.config/niri/scripts
    vim ~/.config/niri/scripts/swayidle.sh
    ```
    ```
    #!/usr/bin/env bash

    # 5分钟锁屏，10分钟熄屏，20分钟休眠
    swayidle -w \
        timeout 300  'swaylock -f' \
        timeout 600  'niri msg action power-off-monitors' \
        resume       'niri msg action power-on-monitors' \
        timeout 1200 'systemctl suspend'
    ```
    添加可执行权限
    ```
    chmod +x ~/.config/niri/scripts/swayidle.sh
    ```
    设置自动启动
    ```
    spawn-at-startup "~/.config/niri/scripts/swayidle.sh"
    ```

    `swaylock -f`是前台运行swaylock，如果不加`-f`的话后续的timeout命令会不生效

## 蓝牙

[ArchWiki-Bluetooth](https://wiki.archlinux.org/title/Bluetooth)

hyprland的文档我使用了blueman，这里玩点不一样的，使用bluetui。（blueberry已经过时）

```
sudo pacman -S --needed bluez bluetui
```

```
sudo systemctl enable --now bluetooth
```

`bluetui`可以打开终端交互界面

## 剪贴板

hyprland的文档我使用了copyq。这里玩玩clipse。需要从aur下载，前面安装了archlinuxcn，可以从archlinuxcn安装aur助手。

1. 安装

    ```
    sudo pacman -S yay
    ```

    ```
    yay -S wl-clipboard clipse clipse-gui
    ```

    `wl-clipboard`提供`wl-copy`和`wl-paste`工具

    `clipse-bin`是已经编译好的clipse，-bin是binary代表二进制，如果-git就是源码编译，如果没有后缀就是最新的发行版本

    `clipse-gui`是gui

2. 开启clipse

    ```
    clipse --listen
    ```

3. 配置文件里设置自动启动

    ```
    spawn-sh-at-startup "clipse --listen"
    ```

4. 设置一个clipse-gui的快捷键

    ```
    Mod+Alt+V {spawn "clipse-gui";}
    ```
5. 浮动模式打开clipse-gui

    ```
    niri msg pick-window
    ```
    点选clipse-gui的窗口获取窗口信息，主要使用title或者app-id

    然后编辑niri的配置文件搜索`window-rule`，在合适的位置自己写一个窗口规则的代码块。

    或者搜`open-floating`，niri的默认配置里有一个window-rule代码块是这个规则。

    ```
    window-rule {
        //match app-id用appid指定窗口规则生效的窗口，也可以使用title
        match app-id="clipse-gui"
        
        //规则是以浮动模式打开窗口
        open-floating true
    }
    ```

6. 禁用选取后自动粘贴

    clipse-gui的配置文件里`enter_to_paste = False`可以禁用复制即粘贴，但是似乎没有生效。解决办法是把`paste_simulation_cmd_wayland=`里的命令改成true。
    
    ```
    paste_simulation_cmd_wayland = true
    ```

- clipse提供剪贴板tui

PS：clipse-gui可能因为python更新暂时无法使用。可以使用clipse提供的tui。终端运行clipse即可打开。为了方便使用可以设置快捷键自动打开kitty运行clipse。

```
Mod+Alt+V {spawn-sh "kitty --class clipse -e clipse";}
```
`--class`指定这个终端的app-id为clipse，目的是方便设置浮动窗口规则。

`-e`传入要运行的命令

然后设置窗口规则以浮动打开

```
window-rule {
    match app-id="clipse"
    open-floating true
}
```
## 截图

niri自带了截图功能，在配置文件搜索screenshot可以找到键位，screenshot-path设置壁纸保存的位置和文件名模板。

不仅可以截区域，还可以截取窗口或者全屏，很好用。

### 编辑截图

hyprland的部分使用了gradia，这里玩点别的。试试satty，想要轻量化可以使用swappy。还有一个新出的，在自定义动作这方面比较便利的截图编辑软件，有兴趣的可以试一下：[markpix](https://github.com/jswysnemc/markpix)。

```
sudo pacman -S satty
```
- 设置截图命令为wl-copy

    需要编辑satty的配置文件

    ```
    mkdir -p ~/.config/satty
    vim ~/.config/satty/config.toml
    ```
    
    ```
    [general]
    copy-command = "wl-copy"
    focus-toggles-toolbars= true
    actions-on-right-click = ["save-to-clipboard"]
    ```

niri截图的命令行工具暂时不支持把图片的数据传给别的软件，但截图数据会自动保存到剪贴板，我们可以从剪贴板获取图片数据，需要使用脚本。

1. 创建一个脚本

    比如`edit-screenshot.sh`

    ```
    vim ~/.config/niri/scripts/edit-screenshot.sh
    ```
2. 编辑脚本

    - 简单命令

        ```
        niri msg action screenshot && sleep 3 && wl-paste | satty -f -
        ```
        用`niri msg`开启截图工具之后`sleep`等待截图完成写入剪贴板，然后`wl-paste`输出截图数据，通过管道符把数据传给`satty`进行编辑。

    - 脚本

        上面那个办法的缺点是必须在sleep的期间完成截图，我们可以在开启niri截图后循环检测剪贴板变化解决这个
        
        ```
        #!/usr/bin/env bash

        # 声明一个变量，值是根据wl-paste输出的当前剪贴版的数据计算出的哈希值
        CLIPNOW=$(wl-paste | sha1sum)

        # 启动niri截图
        niri msg action screenshot

        # 循环，不断地打印当前剪贴板数据计算哈希值，和之间声明的变量里的数据进行对比，如果相等则循环继续，不相等则循环结束。
        while [ "$(wl-paste | sha1sum)" = "$CLIPNOW" ]; do
        sleep .05
        done

        # 将新的剪贴板内容的数据传给satty打开
        wl-paste | satty -f -
        ```

3. 设置可执行权限

    ```
    chmod +x ~/.config/niri/scripts/edit-screenshot.sh
    ```

4. 设置快捷键

    ```
    Mod+Shift+S {spawn "~/.config/niri/scripts/edit-screenshot.sh";}
    ```

更好的方式是不用脚本，而是仅设置一个satty读取剪贴板的快捷键，像是这样：

```
wl-paste | satty -f -
```

这个方法使用时先用niri的截图工具截图（不论全屏、选择区域、聚焦窗口截图都可以），然后按下这个快捷键手动让satty读取剪贴板里的那张截图。最可控，最简单，无性能开销。


## 屏幕分享

录屏推荐使用obs或者kooha，推荐使用flatpak版本。想要最好的录屏效果可以了解一下wf-recorder。

niri通过gnome的xdg桌面门户进行屏幕分享，我们已经安装了，为了不和其他桌面门户产生冲突，可以在配置文件里设置自动启动

```
spawn-sh-at-startup "dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP=niri & /usr/lib/xdg-desktop-portal-gnome"
```
做两件事，通过`WAYLAND_DISPLAY`和`XDG_CURRENT_DESKTOP=niri`这两个变量让dbus和systemd知道我的当前wayland会话是哪个，桌面环境是什么。然后确保启动gnome的桌面门户提供屏幕分享功能。

设置完之后重启电脑。下一段的软件商城也需要重启，可以安装完一起重启。

- PS：如果在某些软件屏幕分享出现异常可以试试hyprland的桌面门户

    编辑`~/.config/xdg-desktop-portal/niri-portals.conf`写入：

    ```
    org.freedesktop.impl.portal.Screencast=hyprland
    org.freedesktop.impl.portal.RemoteDesktop=hyprland
    ```
    

## 软件商城

```
sudo pacman -S flatpak gnome-software
```

## alt+tab切换窗口

- niri自带

    https://github.com/YaLTeR/niri/wiki/Configuration:-Recent-Windows

- 可选：niriswitcher

    （niri从25.11版本开始自带有缩略图预览的alt+tab切换功能，此配置不再必须）

    1. 安装
        ```
        yay -S niriswitcher
        ```
        现在启动
        ```
        niriswitcher & disown
        ```
    2. 自动启动
        ```
        spawn-at-startup "niriswitcher"
        ```
    3. 快捷键
        ```
        Alt+Tab repeat=false {spawn "niriswitcherctl" "show" "--window";}
        ```
    4. 编辑niriswitcher的配置文件
        ```
        mkdir -p ~/.config/niriswitcher
        vim ~/.config/niriswitcher/config.toml
        ```
        设置只显示当前显示器
        ```
        current_output_only = true
        ```
    5. 现在启动

        ```
        niriswitcher & disown
        ```
## 笔记本屏幕亮度调节

笔记本用户装这个包之后可以用笔记本键盘的快捷键调节屏幕亮度

```
sudo pacman -S brightnessctl
```

## 壁纸切换

使用swww和waypaper。swww已经更名为awww，所以下个release版本应该会叫awww，但目前任然使用swww。

1. 安装

    ```
    yay -S swww waypaper
    ```

2. 打开waypaper切换壁纸

3. 设置swww-daemon自动启动

    ```
    spawn-at-startup "swww-daemon"
    ```

4. 设置快捷键

    ```
    Mod+Alt+W {spawn "waypaper";}
    ```

5. 设置窗口规则

    打开waypaper窗口，运行：
    ```
    niri msg pick-window
    ```
    选择waypaper窗口获取窗口信息，然后在niri的配置我呢见里面设置窗口规则

    ```
    window-rule {

        match app-id="waypaper"

        open-floating true
    }
    ```

## 面板（任务栏）

[Github-Wiki-Waybar](https://github.com/Alexays/Waybar/wiki)

初学使用waybar即可

1. 安装

   ```
   sudo pacman -S waybar ttf-jetbrains-mono-nerd
   ```

   `ttf-jetbrains-mono-nerd starship`提供图标文字

2. 现在启动

   ```
   waybar & disown
   ```

3. 开机自启

    编辑niri的配置文件

    ```
   vim ~/.config/niri/config.kdl
   ```
   ```
   spawn-at-startup "waybar"
   ```

4. 设置重启waybar的快捷键

   后续自定义waybar需要频繁更新waybar配置，所以设置一个重启waybar的快捷键。

   ```
   vim ~/.config/niri/config.kdl
   ```

   找到快捷键的部分，新增以下内容

   ```
    Mod+F12 {spawn-sh "pkill waybar || true && waybar";}
   ```

   `Mod+F12`设置具体的快捷键为Mod+F12

   `{spawn-sh "";}`设置具体命令，与`spawn`不同，`spawn-sh`可以在引号里写入完整的命令，而`spawn`要把命令拆开放在多个引号里。

   `pkill waybar`按照进程名字关闭waybar

   `||`如果左边的命令运行失败则运行右边的命令

   `true`输出一个运行成功的信号

   `&&`如果运行成功则运行下一条命令

   `waybar`开启waybar

   所以这段命令的意思是：尝试`pkill waybar`杀死waybar进程，成功则运行`waybar`开启waybar，失败（waybar尚未启动的情况下pkill会运行失败）则运行`true`发送成功信号触发`waybar`命令开启waybar。


- 可选：面板里的蓝牙组件
    
    1. 安装blueman

        ```
        sudo pacman -S blueman
        ```

    2. 设置自动启动`blueman-applet`

        ```
        vim ~/.config/niri/config.kdl
        ```

        ```
        spawn-at-startup "blueman-applet"
        ```
    
    3. 现在启动

        ```
        blueman-applet & disown
        ```

-  可选：网络面板组件

    如果使用networkmanager的话，可以安装对应的面板组件

    1. 安装
        ```
        sudo pacman -S network-manager-applet dnsmasq
        ```

    2. 自动启动
        和蓝牙一样设置`spawn-at-starup `自动启动以及在终端用`disown`现在启动即可

        ```
        spawn-at-startup "nm-applet"
        ```
    3. 现在启动
        ```
        nm-applet & disown
        ```

    如果追求精简的话可以不安装这个组件，用`nmtui`命令启动TUI进行网络连接就行了。甚至可以不装networkmanager，在这方面有需求的话可以看[archwiki的networkconfiguration页面](https://wiki.archlinux.org/title/Network_configuration)

### 使用我的配置

我之前直播重装niri的时候新配置了一个类似win11布局的waybar，可以基于壁纸自动更改颜色，有兴趣的可以使用。

1. 安装依赖

    ```
    yay -S --needed waybar-cava-git cava grim slurp swappy wf-recorder hyprpicker waybar-niri-taskbar-git waybar-module-pacman-updates-git ddcutil-service blueberry wlogout 
    ```

    `waybar-cava-git cava`前者是cava音频可视化模块，cava是本体

    `grim` 截图工具

    `slurp`选取区域工具

    `swappy`截图编辑工具

    `wf-recorder`录屏工具

    `hyprpicker`提取屏幕颜色

    `waybar-niri-taskbar-git`waybar的niri任务栏模块

    `waybar-module-pacman-updates-git`archlinux更新相关模块

    `ddcutil-service`ddc调节外接屏幕亮度

    `blueberry`蓝牙的gui
    
    `wlogout`电源菜单

    - ddcutil安装和使用方法
         
         [我的GNOME自定义设置#调节外接屏幕亮度](我的GNOME自定义设置#调节外接屏幕亮度)

        需要添加组然后重启

        ```
        sudo gpasswd -a $USER i2c
        reboot
        ```

2. 下载我的仓库

    ```
    git clone https://github.com/SHORiN-KiWATA/ShorinArchExperience-ArchlinuxGuide.git
    ```
    找到`dotfiles/.config/waybar-niri-LikeWin11`文件夹，复制到`~/.config/`目录下，把文件夹重命名为`waybar`

    重启waybar就可以啦

#### 根据壁纸自动更改颜色

    使用matugen根据壁纸生成颜色，让waybar自动变更颜色。

1. 安装matugen

    ```
    yay -S matugen 
    ```

2. 创建需要的目录和配置文件

    ```
    mkdir -p ~/.config/matugen
    mkdir -p ~/.config/matugen/templates
    ```

3. 复制颜色模板

    找到我文档里的`dotfiles/.config/matugen/templates/`目录，把`colos.css`文件复制粘贴到`~/.config/matugen/templates`目录里。

4. 编辑matugen配置文件

    ```
    vim ~/.config/matugen/config.toml
    ```
    写入如下内容：

    ```
    [config.wallpaper]
    command = "swww"

    [templates.waybar]
    input_path = '~/.config/matugen/templates/colors.css'
    output_path = '~/.config/waybar/colors.css'
    ```
5. 编辑waypaper的配置文件

    ```
    vim ~/.config/waypaper/config.ini
    ```
    把`post_command`改成：

    ```
    post_command = matugen image $wallpaper
    ```
6. 使用wayppaer切换壁纸

## niri配置文件修改

1. 全局窗口规则

    搜索`geometry-corner-radius`，会搜到一个被注释掉的window-rule，这是niri默认配置配置文件自带的全局生效的窗口规则。删除前面的`/-`取消注释：

    ```
    window-rule {
        //圆角
        geometry-corner-radius 100
        //剪掉圆角外的窗口内容
        clip-to-geometry true
        //透明度
        opacity 0.99
        //禁止边框画到窗口后面
        draw-border-with-background false
    }
    ```

2. 边框

    设置focus-ring可以调整窗口的边框。

3. 隐藏窗口的标题栏

    ```
    prefer-no-csd
    ```
4. 聚焦跟随鼠标

    搜索`focus-follows-mouse`

5. 切换聚焦自动移动鼠标到聚焦窗口上

    搜索`warp-mouse-to-focus`
    
6. 切换光标主题

    在合适的位置（我放在了文件顶部）写入：

    ```
    cursor {
        //鼠标的光标主题
        xcursor-theme "breeze_cursors"

        //大小
        xcursor-size 27

        //闲置15s自动隐藏光标
        hide-after-inactive-ms 15000

    }
    ```
以上就是本文全部的配置了，其他配置可以空闲的时候自己阅读niri的文档。niri已经很久没有发布新的发行版本了，所以下一次应该会是一个大更新，可以关注一下niri的gitrepo的动态。


## 设置overview背景壁纸

安装任意壁纸程序，这里以swww为例。

1. 启用壁纸程序

    swww可以同时运行多个不同namespace的守护进程，所以我们可以创建一个专门用于overview壁纸的swww守护进程。

    ```
    swww-daemon -n overview
    ```

2. 获取layer的namespace

    ```
    niri msg layers
    ```
    会找到swww-daemonoverview这个layer

3. niri配置文件里设置layer规则

    通过`place-within-backdrop true`这个规则把刚刚运行的壁纸程序放进overview

    ```
    layer-rule{
    match namespace="swww-daemonoverview"
    place-within-backdrop true
    }
    ```
4. 设置一个喜欢的壁纸
    
    需要用`-n`选项指定overview的swww守护进程

    ```
    swww img 你喜欢的壁纸.png -n overview
    ```

然后你就可以发挥想象力了。比如利用`imagemagick`提供的`magick`命令自动把当前壁纸处理成模糊、暗色版本放进overview之类的。

## 可选：大写锁定显示

- swayosd

    ```
    sudo pacman -S swayosd
    ```
    开启监控输入的后端
    ```
    sudo systemctl enable --now swayosd-libinput-backend.service
    ```
    设置自动启动
    ```
    spawn-at-startup "swayosd-server"
    ```

- waybar的keyboard-state功能


    我还没试过，你可以试试


## 可选：自动登录

配置完的效果是进入tty1自动登录，然后自动打开niri会话

[ArchWiki-getty](https://wiki.archlinux.org/title/Getty)

- 自动登录tty

  ```
  sudo mkdir -p /etc/systemd/system/getty@tty1.service.d/
  ```

  ```
  sudo vim /etc/systemd/system/getty@tty1.service.d/autologin.conf
  ```

  ```
  [Service]
  ExecStart= 
  ExecStart=-/sbin/agetty --noreset --noclear --autologin shorin - ${TERM}
  ```

  `shorin`改成要自动登录的账户的用户名

- 自动启动niri

  [Autostarting Niri without a DM     ](https://www.reddit.com/r/niri/comments/1kdgc08/autostarting_niri_without_a_dm/)

  ```
  mkdir -p ~/.config/systemd/user
  ```

  ```
  vim ~/.config/systemd/user/niri-autostart.service
  ```

  ```
  [Service]
  ExecStart=/usr/bin/niri-session
  
  [Install]
  WantedBy=default.target
  ```

  ```
  systemctl --user enable niri-autostart.service
  ```

- 重启电脑

### 接下来你可以按照自己的需求决定安装什么软件。当然，你也可以选择参考我的。

## 下一节：[软件安装相关](软件安装相关)