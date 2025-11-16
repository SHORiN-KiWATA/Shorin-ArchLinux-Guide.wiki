# 🏗施工中……

由于Niri很特别，所以简单介绍一下。

## 什么是Niri？

Niri官方repo的demo视频用几分钟简单地演示了Niri的特性，绝对值得一看：[Niri演示视频](https://github.com/YaLTeR/niri)

Niri的一切都是围绕scrolling layoutg滚动布局设计的。niri有三大特点：

1. 无限卷轴式平铺

    传统桌面不论是win、mac、kde、gnome、hyprland、sway，它们的工作区都只有一个屏幕的大小，新开的窗口会挤占其他窗口的空间。而Niri的工作区可以横向无限延伸，像是一个无限长的“卷轴”。

2. 垂直工作区切换

    顾名思义，工作区切换是垂直的而不是常见的水平切换。

3. 动态工作区数量增减

4. 围绕上述三者进行的细节设计

这些结合起来组成了极其舒适的桌面体验。

- niri的“致命”问题

    1. fcitx5导致gtk应用无法弹出窗口。比如nautilus的“重命名”、easyeffects的“添加效果”。

    2. 微信右键菜单异常。单屏情况下会显示在左上角，需要按住鼠标移动过去才能使用，多屏情况下压根不显示右键菜单。

    3. 微信弹出窗口异常。搜索、打字时弹出的表情包选择等窗口打开后会闪退。可以通过禁用自动聚焦解决闪退问题，但是位置依旧错误。

    4. steam菜单异常。包括不限于位置错误、无法显示、点击无反应等异常。

    5. xwayland缩放问题。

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

    出现选项选择``

    `niri`本体

    `xwayland-satellite`提供xwayland功能

    `xdg-desktop-portal-gnome`是niri推荐使用的桌面门户，提供文件选择、屏幕分享等功能

    `fuzzel`是niri默认的程序启动器

    `alacitty`是niri默认的终端仿真器

    `firefox`是linux上最好的浏览器

2. 第一次运行（此时会生成配置文件）

    运行`niri-session`打开niri会话。有显示管理器的话在显示管理器切换会话。

3. 可选：修改默认终端

    super+shift+E退出niri

    ```shell
    vim ~/.config/niri/config.kdl
    ```

    `/`键，搜索``terminal``；

    找到：
    ```
    Mod+T hotkey-overlay-title="Open a Terminal: alacritty" { spawn "alacritty"; }
    ```

    `hotkey-overlay-title="Open a Terminal: alacritty"`是在设置super+shift+/打开的界面里的显示内容。

    把`spawn "alacritty"`改成`spawn "kitty" "-e" "fish"`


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

   类似这样的东西，记住``eDP-1``和``DP-2``这部分，然后在``avaliable modes``里找到自己需要的模式，``@``前面是分辨率后面是刷新率。

2. 配置文件内修改``output{}``

   在``output{}``的示例配置下面自己写一个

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

   有多个显示器的话就再写一个``output{}``，需要计算一下位置。我的eDP-1显示器位置是``x=0 y=0``在最左上角，我想把DP-1显示器放在它的右边，那就要更改``x=0``的值。eDP-1是2560x1440分辨率，1.33缩放，那横向就是2560/1.33=1924.81203008，约等于1925。那我DP-1的位置就是``x=1925 y=0``。其他位置也是按照这个方法计算。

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
    //滚轮滚动速度
    //scroll-factor horizontal=2.0 vertical=-1.0 
}
```

## 重要程序

[Niri-List-of-Important_Software](https://yalter.github.io/niri/Important-Software.html)

[Niri-XWayland](https://yalter.github.io/niri/Xwayland.html)

1. 安装
    ```
    sudo pacman -S mako polkit-gnome 
    ```
    `mako`精简好用的通知服务

    `polkit-gnome`软件会通过这个软件询问权限，没有的话就无法启动那些需要权限的软件

2. 设置重要程序随着niri启动

    nri会话是作为systemd服务启动的，所以可以用systemd启动那些重要程序，但是为了方便移植配置文件，用修改niri配置文件的方式会更方便。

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
    
## 修改系统语言为中文

利用配置文件提供的环境变量功能设置系统语言。设置时一定要让LANG为英文，否则中文输入法会出现异常，然后通过LC_MESSAGES变量设置界面为中文。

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

1. 安装
    
    看中文输入法一节：[中文输入法](中文输入法)

2. 设置环境变量

    在environment里面写入`XMODIFIERS "@im=fcitx"`即可


## 配置图形化文档管理器

安装`xdg-desktop-portal-gnome`会默认把`nautilus`装上，这是gnome的文档管理器。使用这条命令补全nautilus的功能。

```
sudo pacman -S gvfs-smb nautilus-open-any-terminal file-roller gnome-keyring
```
`gvfs-smb` 检查可挂载的外部设备，访问smb分享等功能

`file-roller` 提供压缩解压缩功能

`gnome-keyring`提供密码保存功能。第一次保存密码会让你设置keyring的密码，可以空着。

### thunar

[Xfce4-Projects](https://www.xfce.org/projects)

`xdg-desktop-portal-gnome`默认会安装nautilus，但是兼容性可能有些问题（已知可能出现无法重命名的bug），所以装一个适合`xdg-desktop-poratal-gtk`的thunar备用。thunar功能强大且内存占用仅50MB，推荐。


```
sudo pacman -S --needed xdg-dekstop-portal-gtk thunar tumbler ffmpegthumbnailer poppler-glib gvfs-smb file-roller thunar-archive-plugin gnome-keyring
```

`xdg-dekstop-portal-gtk`是gtk的xdg桌面门户

`tumbler`提供图片预览功能

`ffmpegthumbnailer`视频预览

`poppler-glib`pdf预览

`gvfs-smb` 检查可挂载的外部设备，访问smb分享等功能

`file-roller` 提供压缩解压缩功能

`thunar-archive-plugin`在thunar的右键菜单添加压缩解压缩选项

`gnome-keyring`提供密码保存功能。第一次保存密码会让你设置keyring的密码，可以空着。

- 清理没什么用的侧边栏书签

    在侧边栏的空白处右键即可设置显示哪些东西


### 设置快捷键

    ```
    vim ~/.config/niri/config.kdl
    ```
    搜索`bind`，在合适的

    ```
    Mod+E hotkey-overlay-title="Open a FilesManager: thunar" { spawn "thunar"; }
    ```
    ```
    Mod+Alt+E { spawn "nautilus"; }
    ```

### 更改默认终端为kitty

[set kitty as default terminal in Thunar  ](https://www.reddit.com/r/xfce/comments/uhii90/set_kitty_as_default_terminal_in_thunar/)

thunar和nautilus都默认使用gnome-terminal，通过链接把kitty伪装成gnome-terminal。

```
sudo ln -s /usr/bin/kitty /usr/bin/gnome-terminal
```

### 右键从此处打开终端

- thunar

    thunar提供了强大的自定义右键功能。

    点击左上角编辑 > 配置自定义动作 > 选中open in terminal here > 点击小齿轮 > 命令改成`kitty -e fish`

- nautilus

    ```
    sudo pacman -S nautilus-open-any-terminal
    ```
    ```
    nautilus -q
    ```

## flatpak

```
sudo pacman -S gnome-software flatpak
```

```
reboot 
```

- 换源

    - flathub

        ```
        flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
        ```
    - 国内源

        这里举例的是上交大的源，要使用其他的可以自行浏览器搜索。

        ```
        sudo flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub
        ```

## 音视频固件和服务

1. 可选：安装音视频固件

   ```
   sudo pacman -S --needed sof-firmware alsa-ucm-conf alsa-firmware 
   ```

   `sof-firmware`为现代音视频设备提供固件，通常装这个就可以了

   `alsa-ucm-conf`提供必要的配置文件

   `alsa-firmware`为不常见或者较旧的设备提供固件

2. 安装音视频服务

   ```
   sudo pacman -S --needed pipewire wireplumber pipewire-pulse pipewire-alsa pipewire-jack 
   ```

   `pipewire`是由redhat主导开发的现代音视频服务

   `wireplumber`会智能管理pipewire

   `pipewire-pulse pipewire-alsa pipewire-jack`分别为pulseAudio、ALSA、JACK提供兼容

3. 启用服务

   ```
   systemctl --user enable --now pipewire pipewire-pulse wireplumber
   ```

4. 安装gui

   ```
   sudo pacman -S pavucontrol
   ```

## 性能模式切换工具 power-profiles-daemon

性能模式切换，有三个档位，performance性能、balance平衡、powersave节电。一般平衡档位就够用了，也不需要调节风扇什么的。

```
sudo pacman -S power-profiles-daemon
```

```
sudo systemctl enable --now power-profiles-daemon 
```

这个易用而且足够，不建议使用tlp或者auto-cpufreq，功耗上不会有明显区别。如果想折腾的话可以看[附录-tlp相关](附录#tlp相关)。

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
    Mod+F12 {spawn-sh "pkill waybar || true && waybar & disown";}
   ```

   `Mod+F12`设置具体的快捷键为Mod+F12

   `{spawn-sh "";}`设置具体命令，与`spawn`不同，`spawn-sh`可以在引号里写入完整的命令，而`spawn`要把命令拆开放在多个引号里。

   `pkill waybar`按照进程名字关闭waybar

   `||`如果左边的命令运行失败则运行右边的命令

   `true`输出一个运行成功的信号

   `&&`如果运行成功则运行下一条命令

   `waybar`开启waybar

   所以这段命令的意思是：尝试`pkill waybar`杀死waybar进程，成功则运行`waybar`开启waybar，失败（waybar尚未启动的情况下pkill会运行失败）则运行`true`发送成功信号触发`waybar`命令开启waybar。

## 蓝牙

[ArchWiki-Bluetooth](https://wiki.archlinux.org/title/Bluetooth)

```
sudo pacman -S --needed bluez blueman
```

```
sudo systemctl enable --now bluetooth
```

`blueman-manager`启动gui。

- 可选：面板里的蓝牙组件

   1. 设置`blueman-applet`自动启动

      ```
      vim ~/.config/niri/config.kdl
      ```
      ```
      spawn-at-startup "blueman-applet"
      ```

   2. 现在启动

      ```
      blueman-applet & disown
      ```

如果需要精简的蓝牙GUI可以使用blueberry。

## 可选：网络面板组件

如果使用networkmanager的话，可以安装对应的面板组件

```
sudo pacman -S network-manager-applet dnsmasq
```

和蓝牙一样设置`spawn-at-starup `自动启动以及在终端用`disown`现在启动即可

```
spawn-at-startup "nm-applet"
```
```
nm-applet & disown
```

如果追求精简的话可以不安装这个组件，用`nmtui`命令启动TUI进行网络连接就行了。甚至可以不装networkmanager，在这方面有需求的话可以看[archwiki的networkconfiguration页面](https://wiki.archlinux.org/title/Network_configuration)

## 笔记本亮度控制

```
sudo pacman -S brightnessctl
```
## 可选：自动登录

[ArchWiki-getty](https://wiki.archlinux.org/title/Getty)

- 自动登录tty

  ```
  suod mkdir -p /etc/systemd/system/getty@tty1.service.d/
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

### 基础的安装就此结束。接下来你可以按照自己的需求决定安装什么软件。当然，你也可以选择参考我的。为了防止安装出现问题，建议先配置快照

## 下一节：[快照](快照)