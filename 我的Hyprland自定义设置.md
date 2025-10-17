
## 壁纸

使用swww，因为有更换壁纸的特效，很酷。

1. 安装

   ```
   sudo pacman -S swww
   ```

2. 开启守护进程

   ```
   swww-daemon & disown
   ```

   通常从终端开启一个软件后关闭终端的话软件也会随之关闭，`disown`之后就不会了。

3. 换个壁纸试试

   ```
   swww img /path/to/yourwallpaper.png
   ```

4. 设置swww开机自启

   ```
   nvim ~/.config/hypr/hyprland.conf
   ```

   ```
   exec-once = swww-daemon
   ```
   记住这部分，这是hyprland设置程序自动启动的方法。

- 禁用hyprland的壁纸

## 修复微信的模糊问题

需要在配置文件设置windowrule

1. 获取窗口信息

   ```
   hyprctl clients
   ```

2. 编辑配置文件


   ```
   windowrule = noborder, class:wechat,title:negative:微信（测试版）
   windowrule = noblur, class:wechat,title:negative:微信（测试版）
   windowrule = noshadow, class:wechat,title:negative:微信（测试版）

   ```
   用`class:`指定wechat相关窗口无边框(noborder)、无模糊（noblur）、无阴影（noshadow）。用`title:nagative:`排除微信的主界面窗口。

## 截图

### grimp+slurp

   仅0.1MB的轻量化工具，是wayland合成器下截图的标配工具，slurp提供坐标，grim用来截图。

   ```
   sudo pacman -S grim slurp
   ```

   具体使用方法：

   运行`grim`命令可以截图整个屏幕并默认保存在`~/Pictures`。也可以指定保存位置和名称格式

   ```
   grim ~/Pictures/screenshots/$(date +'%Y-%m-%d-%H%M%S.png')
   ```
   `$()`的意思是运行到此处时先获取括号内命令的输出

   `date`是时间相关的命令

   `+`声明后面引号里的内容是格式模板

   `%Y-%m-%d-%H%M%S.png`的输出格式是2025-10-12-210018.png

   运行`slurp`命令可以选取区域，输出结果类似`2331,244 860x713`。在`grim -g ""`填入slurp输出的坐标就可以指定截图区域。`grim -g "2331,244 860x713"`。实际使用时通过`$(slurp)`将两个命令结合起来：

   ```
   grim -g "$(slurp)"
   ```
   
   在此基础上指定输出文件的位置，最终的截图命令就是：
   ```
   grim -g "$(slurp)" ~/Pictures/screenshots/$(date +'%Y-%m-%d-%H%M%S.png')
   ```

### 截图保存到剪贴板

需要使用到`wl-clipboard`提供的`wl-copy`命令

```
sudo pacman -S --needed wl-clipboard
```
使用方法：
```
grim -g "$(slurp)" - | wl-copy
```

注意grim后面的短横杠`-`，它所在的位置原本是用来指定保存文件位置的，改成`-`意思是将二进制数据传到输出管道（stdout）而不是保存为图片文件。终端运行`echo $(grim)`和`echo $(grim -)`可以体会到这种差别。`echo`命令用于在终端打印文字。

### 截图并编辑

安装了`grim`、`slurp`和`wl-clipboard`之后就可以使用截图编辑工具了。

- swappy 

   超级轻量化的截图编辑工具，grim+slurp的绝配

   ```
   sudo pacman -S swappy
   ```

   ```
   grim -g "$(slurp)" - | swappy -f -
   ```

   `swappy -f`通过`-f`指定文件，`-`意思是不读取文件了，改从输入管道（stdin）读取grim传来的二进制数据。管道符的作用是把一个程序的标准输出管道和另一个程序的标准输入管道对接起来。

- gradia

   超级好用的GTK截图编辑工具

   ```
   yay -S gradia 
   ```
   
   使用方法：
   
   ```
   gradia --screenshot
   ```
   
   建议在hyprland的配置文件设置`windowrule`让gradia作为浮动窗口打开
   
   ```
   windowrule = float, class:be.alexandervanhee.gradia,title:Gradia
   ```

-  flameshot

   如果你只有一个显示器，可以使用flameshot

   ```
   sudo pacman -S flameshot 
   ```

   `flameshot gui`开启，`flameshot config`配置

## fuzzel配置

fuzzel是类似wofi的启动器，运行速度和内存占用都远低于fuzzel

```
sudo pacman -S fuzzel
```

[这里有一些示例配置，位置是`~/.config/fuzzel/fuzzel.ini`](https://codeberg.org/dnkl/fuzzel/src/branch/master/fuzzel.ini#)

我的配置：

```
[main]
#字体
font=adwaita sans
#行数
lines=9
#宽度
width=45
#边距
horizontal-pad=40
vertical-pad=15
inner-pad=5
#行高
line-height=30
[border]
#边框宽度
width=2
#圆角
radius=10
```

## 剪贴板

### 剪贴板历史记录

使用`wl-paste`+`cliphist`

`wl-paste`由`wl-clipboard`提供。终端运行`wl-paste`可以打印当前剪贴板的内容。通过管道符将输出输入给cliphist进行保存就达成了剪贴板历史记录功能：

```
wl-paste | cliphist store
```

运行`cliphist list`可以打印出当前的剪贴板历史记录。

我们不可能每次都手动记录，通过`wl-paste --watch <command>`命令可以在剪贴板发生变化时自动记录

```
wl-paste --watch cliphist store
```

在hyprland的配置文件里添加自动启动

```
exec-once = wl-paste --watch cliphist store
```

### 剪贴板菜单

- 如果你想省事可以用`copyq`

   ```
   sudo pacman -S copyq
   ```
   ```
   copyq & disown 
   ```
   hyprland设置copyq的自动启动
   ```
   exec-once=copyq
   ```
   再设置一个快捷键，命令写`copyq toggle`即可

- cliphist （推荐）

   ```
   cliphist list | fuzzel --dmenu | cliphist decode | wl-copy
   ```

   详细解释一下这段命令，因为很有趣。

   运行`cliphist list`会输出当前剪贴板所有的历史记录。

   运行`fuzzel --dmenu`会打开一个什么都没有的wofi菜单。其他像是`wofi`、`dmenu`、`rofi`之类的软件都有这样的功能，由于hyprland默认使用wofi，我就用wofi做演示。`--dmenu`可以简写为`-d`。

   运行`cliphist list | fuzzel --dmenu`，刚刚什么都没有的wofi菜单把剪贴板历史显示了出来。

   选中一项内容回车后会发现终端输出了刚刚选中的内容，大概是这样`11 这是一条剪贴板内容`。此时把这段输出出入到`wl-copy`的话就已经做到剪贴板菜单的功能了。`cliphist list | fuzzel --dmenu | wl-copy`。

   通过`cliphist decode`可以去掉前面无用的数字序号。运行`cliphist list | fuzzel --dmenu | cliphist decode`会发现终端里输出的内容没有数字序号了，最后把这个输出输入到剪贴板就完成了剪贴板菜单功能。

   记得设置一个快捷键

### 剪贴板菜单图片预览

你会发现剪贴板菜单把图片显示成了了`[[ bnary data 290 KiB png 1048x618 ]]`。现在来解决这个问题。

## mako配置

mako是内存占用仅仅几MB大小的通知中心程序

```
sudo pacman -S mako
```

```
exec-once=mako
```

我的配置：

```
border-size=2
border-radius=8
icon-border-radius=8
icons=1
anchor=top-right
default-timeout=8000
margin=10
padding=10,0
font=adwaita sans regular 11
history=1
max-visible=20
max-history=100
```

## 复制我的dotfile

```
yay -S matugen starship ttf-jetbrains-mono-nerd eza waybar-cava-git cava waybar-updates wlogout blueberry python-pywal hyprpicker wl-clipboard python-pywalfox
```

## qt主题

qt5ct qt6ct



## hyprland plugins

https://hypr.land/plugins/

```
sudo pacman -S meson cmake 
hyprpm update
hyprpm add https://github.com/hyprwm/hyprland-plugins
```

- 激活你想要的插件

  ```
  hyprpm list 
  hyprpm enable <plugin-name>
  ```

  ```
  hyprpm enable hyprexpo hyprtrails hyprscrolling
  ```

### hyprexpo

```
bind = SUPER, g, hyprexpo:expo, toggle
```


## matugen

### gtk theme

手动处理主题文件

gtk.css底部导入

### qt theme

```
ln -s $HOME/.local/share/color-schemes/Matugen.colors $HOME/.config/kdeglobals
```

```
vim ~/.config/kdeglobals
```

```
[UiSettings]
ColorScheme=Matugen
```