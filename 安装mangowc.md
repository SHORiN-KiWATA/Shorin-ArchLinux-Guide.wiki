本文从tty开始安装mangowc

## 什么是mangowc？

https://github.com/DreamMaoMao/mangowc

mangowc基于dwl开发，兼顾了轻量、动画、软件兼容，最大的特点是多布局切换。可以自由切换master、网格、滚动等布局。

## 可选：安装fish

需要频繁用到终端，安装个fish会方便很多

```
sudo pacman -S fish
```
运行fish命令即可打开fish。如果之后想在打开终端的时候自动进入fish的话可以设置类似`kitty -e fish` `ghostty -e fish`这样的快捷键。

## [安装aur助手](yay-AUR助手)

mangowc在aur里，所以需要先安装aur助手（点击超链接可以跳转安装aur助手页面）。

## 安装mangowc

1. 安装

    ```
    yay -S mangowc-git rofi foot firefox
    ```
    没有特殊需求的话安装的时候出选项选`pipewire-jack`，字体选`noto-fonts`，其他一路回车
    `rofi`应用启动菜单
    `foot`终端
    `firefox`浏览器
    
2. 启动

    使用`mango`命令启动

## 移动配置文件

你有两个选择，使用我修改过的配置文件，或者使用官方默认的配置文件。配置文件路径为`~/.config/mango/config.conf`

- 使用我的配置文件（推荐）

    虽然我的教程都是授人以渔，从零开始配置，但是mangowc的默认快捷键配置要改的地方真的太多太多了，我强烈建议基于我的配置文件进行修改。我参考了niri的快捷键设置修改了mangowc的默认快捷键，增加了一些中文注释，增加了一些默认配置没有的额外配置（比如布局切换、聚焦切换、窗口移动等等）。

    1. 创建配置文件目录和配置文件

        alt+空格键打开foot终端

        ```
        mkdir ~/.config/mango
        ```
        ```
        vim ~/.config/mango/config.conf
        ```

    2. 复制我的配置内容
        
        alt+空格打开程序启动器，打开firefox，搜索栏输入`@bing shorin arch`找到我的git仓库，打开`dotfils/.config/mango/config.conf`。

        [我的mango配置文件](https://github.com/SHORiN-KiWATA/ShorinArchExperience-ArchlinuxGuide/blob/main/dotfiles/.config/mango/config.conf)

        鼠标点进文件内容，ctrl+a全选，ctrl+c复制，然后鼠标移动到配置文件的窗口，ctrl+shift+v粘贴。然后按两下g键来到文件顶部，按下shift+v键进入整行选中的visual模式，移动光标删除monitorrule的内容。然后:wq保存并退出。
    
    3. 重新开启mangowc
        
        super+m退出mangowc，运行`mango`重新打开mangowc。

    4. 使用方法

        super+t打开kitty终端，super+z打开fuzzel程序启动器，super+q关闭窗口，super+f1重新加载配置，ctrl+alt+delete退出mangowc。其他的可以看配置文件，基本都有中文注释。

- 使用默认配置文件

    1. 移动配置文件到`.config`目录

        默认配置文件在`/etc/mango/`里

        ```
        sudo cp -r /etc/mango ~/.config/
        ```
    2. 修改所有权

        ```
        sudo chown -R shorin ~/.config/mango
        ```
        `shorin`改成你的用户名

## 创建程序自动启动脚本

1. 创建自动程序脚本

    ```
    touch ~/.config/mango/autostart.sh
    ```

2. 添加可执行权限

    ```
    chmod +x ~/.config/mango/autostart.sh
    ```


默认alt+回车打开foot，ctrl+shift+加减号可以缩放foot；alt+空格打开rofi；alt+q关闭窗口。

- 可选：使用我的快捷键配置

    虽然我的教程都是授人以渔，从零开始配置，但是mangowc的默认快捷键配置要改的地方真的太多太多了，我强烈建议基于我的配置文件进行修改。我参考了niri的快捷键设置修改了mangowc的默认快捷键，增加了一些中文注释，增加了一些默认配置没有的额外配置（比如布局切换、聚焦切换、窗口移动等等）。

    1. 删除配置文件的默认内容

        ```
        vim ~/.config/mango/config.conf
        ```
        按两次g键到配置文件顶部，接着按下d+shift+g删除全部内容。



- 可选：修改默认终端

    1. 编辑配置文件

        ```
        vim ~/.config/mango/config.conf
        ```
        左斜杠键搜索`foot`，修改成你想要的。比如我使用kitty，快捷键是super+T。
        ```
        bind=SUPER,t,spawn,kitty -e fish
        ```
        `kitty -e fish`让kitty在开启的时候自动运行一次fish命令进入fish。

    2. 刷新配置

        默认super+r键可以刷新配置，需要修改的话改配置文件内的`reload_config`的快捷键。

## 显示器配置

1. 使用`wlr-randr`获取显示器信息

    ```
    sudo pacman -S wlr-randr
    ```
    ```
    wlr-randr
    ```
    基础`eDP-1`这样的接口名称，然后在mode里找到自己需要的分辨率和刷新率

2. 编辑配置文件

    ```
    vim ~/.config/mango/config.conf
    ```
    格式：
    ```
    monitorrule=接口名称,mfact,nmaster,平铺布局,旋转,缩放,x轴,y轴,横向分辨率,竖向分辨率,刷新率
    ```
    `mfact`和n`master`是master布局相关的设置，`mfact`是主要区域的大小，`nmaster`是主要区域内窗口数量。

    示例：
    ```
    monitorrule=eDP-1,0.55,1,tile,0,1,0,0,2880,1800,120
    ```
    `eDP-1`是名称；0.55设置master布局主要区域大小，1设置主要区域内窗口数量为1，tile设置平铺布局（这些设置貌似都不生效，维持默认，在别的地方改就行）；0设置没有旋转；1设置缩放；0,0设置位置；2880,1800设置分辨率；120设置刷新率。
 
## 重要程序

```
sudo pacman -S xorg-xwayland mako polkit-gnome xdg-desktop-portal-gtk xdg-dekstop-portal-wlr
```
