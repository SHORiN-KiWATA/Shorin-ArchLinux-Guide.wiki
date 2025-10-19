
[详细的配置方法看官方文档，这里只写了我用到的配置](https://github.com/YaLTeR/niri/wiki)

niri的配置文件在``~/.config/niri/config.kdl``

``//``双左斜杠代表内容被注释，``/-``代表代码块被注释。

```shell
vim ~/.config/niri/config.kdl
```
## wl-mirror

## niri-float-sticky

## 窗口圆角、透明度、取消focusring的背景

找到这一段window-rule取消注释（就是那个``/-``符号）或者自己写入。

```rust
window-rule {
    geometry-corner-radius 14
    clip-to-geometry true
    opacity 0.95
    draw-border-with-background false 
}
```

``geometry-corner-radius 14``设置圆角的像素半径；``clip-to-geometry true``设置裁剪超出圆角的部分。opacity 0.95设置全局窗口透明度。

## 根据鼠标自动聚焦窗口

[niri_wiki_input](https://github.com/YaLTeR/niri/wiki/Configuration:-Input)

```rust
input{
    //设置鼠标移动到新聚焦的窗口
    warp-mouse-to-focus
	//聚焦鼠标移动到的窗口上；max-scroll-amount="50%"设置如果聚焦一个窗口会让屏幕滚动超过10%就不聚焦，默认是0%，意味着聚焦新窗口会让屏幕滚动就不聚焦。
    focus-follows-mouse max-scroll-amount="50%"
}
```

## 自定义按键绑定

[niri_wiki_bind](https://github.com/YaLTeR/niri/wiki/Configuration:-Key-Bindings)

在`binds{}`设置按键绑定，里面的快捷键自己看一下，学习一下怎么用。修饰键：`Ctrl`;`Shift`;`Alt`;`Super` ;`Mod`;上下左右是`Up`;`Down`;`Left`;`Right`;左斜杠是`Slash`;空格是`Space`。具体键名可以使用[wev](https://archlinux.org/packages/extra/x86_64/wev/)查看。[还可以自定义Mod键](https://github.com/YaLTeR/niri/wiki/Configuration:-Input#mod-key-mod-key-nested)。

示例：

```rust
//设置一个快捷键
Mod+T { spawn "konsole"; }
//设置一个快捷键，同时把它显示到Super+Shift+/的快捷键教程里
Mod+T hotkey-overlay-title="Open a Terminal: konsole" { spawn "konsole"; }
//传递选项。第一个“”代表程序的二进制文件，后续的每一个“”代表一个选项，这种方法无法设置环境变量。比如wofi --show drun就是：
Mod+X { spawn "wofi" "--show" "drun"}
//可以指定shell运行命令
Mod+X { spawn "fish" "-c" "wofi --how drun"}
//也可以这样运行shell命令
Mod+X { spwan-sh "wofi --show drun"}
```

### 常用软件（终端浏览器，文档管理器等）

直接复制粘贴已有的配置进行修改就行，重要程序可以加上``hotkey-overlay-title=""``让它显示在super+shift+/打开的教程里。`“”`代表字符串，所以可以写中文

- Mod+T打开终端

  ```rust
  Mod+T hotkey-overlay-title="Open a Terminal: ghostty" { spawn "ghostty"; }
  ```

- Mod+E打开文档管理器

  ```rust
  Mod+E hotkey-overlay-title="Open a FilesManager: dolphin" { spawn "dolphin"; }
  ```

- Mod+B打开浏览器

  ```rust
  Mod+B hotkey-overlay-title="打开浏览器：firefox" { spawn "firefox"; }
  ```

- Alt+空格打开软件启动器

  ```rust
  Alt+Space hotkey-overlay-title="Run an Application: fuzzel" { spawn "fuzzel"; }
  ```

### 窗口调整

```rust
Mod+Alt+F { fullscreen-window; }
```

### 导航

使用键盘导航的话通常用vimkey（jkhl对应上下左右）作为方向键。如果是左手键盘右手鼠标的布局的话会使用wasd或者esdf，由于我打游戏，所以我用wsad，还会增加一些鼠标的操作。

```rust
//新增
//Mod+G打开overview
Mod+G repeat=false { toggle-overview; }
//Mod+A/D合并colume移动窗口，Mod+Ctrl+A/D左右移动窗口。
Mod+A  { consume-or-expel-window-left; }
Mod+D { consume-or-expel-window-right; }
Mod+Ctrl+A  { move-column-left; }
Mod+Ctrl+D { move-column-right; }
//同一个column上下移动窗口
Mod+Ctrl+S  { move-window-down; }
Mod+Ctrl+W    { move-window-up; }
//同一个column上下切换聚焦，如果到顶了就切换工作区
Mod+S  { focus-window-or-workspace-down; }
Mod+W    { focus-window-or-workspace-up; }
//Mod+Shift+W/S/A/D切换聚焦屏幕
Mod+Shift+A     { focus-monitor-left; }
Mod+Shift+S     { focus-monitor-down; }
Mod+Shift+W     { focus-monitor-up; }
Mod+Shift+D     { focus-monitor-right; }
//Mod+shift+Ctrl+W/A/S/D移动colume到其他屏幕
Mod+Shift+Ctrl+A     { move-column-to-monitor-left; }
Mod+Shift+Ctrl+S     { move-column-to-monitor-down; }
Mod+Shift+Ctrl+W     { move-column-to-monitor-up; }
Mod+Shift+Ctrl+D     { move-column-to-monitor-right; }
//把右侧的窗口合并到当前聚焦的column下
Mod+Alt+A  { consume-window-into-column; }
//解除合并当前column最下方的窗口到右侧
Mod+Alt+D { expel-window-from-column; }
//Mod+中键关闭窗口
Mod+MouseMiddle  { close-window; }
```

```rust
//新增
//上下左右屏幕整个移动工作区（用处不大）
Mod+Shift+Alt+W  { move-workspace-to-monitor-up; }
Mod+Shift+Alt+S  { move-workspace-to-monitor-down; }
Mod+Shift+Alt+D  { move-workspace-to-monitor-right; }
Mod+Shift+Alt+A  { move-workspace-to-monitor-left; }

Mod+Shift+Alt+K  { move-workspace-to-monitor-up; }
Mod+Shift+Alt+J  { move-workspace-to-monitor-down; }
Mod+Shift+Alt+L  { move-workspace-to-monitor-right; }
Mod+Shift+Alt+H  { move-workspace-to-monitor-left; }

Mod+Shift+Alt+Up  { move-workspace-to-monitor-up; }
Mod+Shift+Alt+Down  { move-workspace-to-monitor-down; }
Mod+Shift+Alt+Right  { move-workspace-to-monitor-right; }
Mod+Shift+Alt+Left  { move-workspace-to-monitor-left; }
```



```rust
//修改已有配置
//设置Mod+滚轮上下左右切换聚焦（默认是mod+shift），再加上ctrl可以移动窗口
Mod+WheelScrollDown      { focus-column-right; }
Mod+WheelScrollUp        { focus-column-left; }
Mod+Ctrl+WheelScrollDown { move-column-right; }
Mod+Ctrl+WheelScrollUp   { move-column-left; }
//设置Mod+Shift+滚轮上下切换工作区（默认是Mod），再加上Ctrl可以移动窗口
Mod+Shift+WheelScrollDown      cooldown-ms=150 { focus-workspace-down; }
Mod+Shift+WheelScrollUp        cooldown-ms=150 { focus-workspace-up; }
Mod+Ctrl+Shift+WheelScrollDown cooldown-ms=150 { move-column-to-workspace-down; }
Mod+Ctrl+Shift+WheelScrollUp   cooldown-ms=150 { move-column-to-workspace-up; }
//设置column宽度
Mod+Minus { set-column-width "-5%"; }
Mod+Equal { set-column-width "+5%"; }
//设置column高度
Mod+Shift+Minus { set-window-height "-5%"; }
Mod+Shift+Equal { set-window-height "+5%"; }
//开启标签页模式的column
Mod+X { toggle-column-tabbed-display; }
//退出niri
Mod+Shift+Ctrl+E { quit; }
```

## 自动窗口宽度

```
default-column-width {}
```

## 禁用按键教程的开机自启

取消注释`hotkey-overlay{}`里面的`skip-at-startup`

## 窗口间隔

调整`layout{gaps }`

## 预设窗口宽度

`layout{preset-column-widths{}}`

## 聚焦窗口边框

`layout{focus-ring{}}`

## waybar

新建moudules.jsonc文件，在config.jsonc里引用

```jsonc
"include": [
        "modules.jsonc"
    ],
```

### 网络模块

```jsonc
"network": {
        //设置各个连接状态的图标
        "format-icons": {
            "disconnected": "󰤮",
            "wifi": [
                "󰤯",
                "󰤟",
                "󰤢",
                "󰤥"
            ],
            "ethernet": "󰈀",
        },
        //用{icon}调用刚刚设置的图标
        "format-disconnected": "{icon}",
        "format-wifi": "{icon}",
        "format-ethernet": "{icon}",
        //鼠标悬浮在wifi图标上会显示wifi名称、信号强度、ip地址、设备名
        "tooltip-format-wifi": "{essid} ({signalStrength}%)\n{ifname} : {ipaddr}",
        "tooltip-format-ethernet": "{ifname} : {ipaddr}",
        "tooltip-format-disconnected": "Disconnected",
        "on-click": "networkmanager_dmenu",
        "on-click-middle": "nm-connection-editor",
    }
```

```shell
sudo pamcan -S networkmanager-dmenu
```

### 外接屏幕亮度

使用ddctil

```shell
sudo pacman -S ddcutil
sudo gpasswd -a $USER i2c
reboot
```

1. 显示后台应用✅

tray

waybar-niri-taskbar


2. 网络/蓝牙（能弹出一个小组件让我调节，像是gnome的那种设计，而不是弹出一个软件。）✅

3. 输入法✅

4. 性能模式调节✅

5. 电池电量✅

6. 时间✅

7. 音量调节（最好能像plasma那样能弹出一个小组件单独调节每个软件的音量，同时可以调节麦克风的音量）✅

8. app launcher✅

9. powermenu✅

10. 屏幕亮度调节✅

11. 通知✅

12. 剪贴板✅

    copyq（100+MB内存消耗）

    ```
    yay -S copyq
    ```

    ```
    Super+Alt+V {spawn "copyq" "toggle";}
    ```

    或者cliphist（1.5MB内存消耗）

    ```shell
    sudo pacman -S cliphist wl-clipboard
    ```

    ```
    spawn-at-startup "wl-paste --watch cliphist store"
    ```

    ```
    cliphist list | wofi --dmenu | cliphist decode | wl-copy
    ```

13. coloerpicker✅

    ```
    sudo pacman -S hyprpicker
    ```

    ```
    Mod+P hotkey-overlay-title="Pick a color" { spawn-sh "hyprpicker | wl-copy"; }
    ```

14. 截图并编辑✅

    satty

    ```
    grim -g "$(slurp)" -t png | satty -f -
    ```

    gradia

    ```
    grim -g "$(slurp)" /tmp/screenshot.png && gradia /tmp/screenshot.png 
    ```

15. cava✅

16. 调节麦克风音量✅

17. wlogout自定义

18. 漂亮的程序启动菜单

19. fastfetch

20. 壁纸切换

    waypaper

    ```
    sudo pacman -S swww 
    ```

    ```
    swww-daemon
    ```

    ```
    swww img /path/to/image.png
    ```

21. 更新助手

[Waybar-module-pacman-updates](https://github.com/coffebar/waybar-module-pacman-updates?tab=readme-ov-file#waybar-config)

    ```
    yay -S waybar-module-pacman-updates-git
    ```

    ```jsonc
    "custom/updates": {
        "format": "{} {icon}",
        "return-type": "json",
        "format-icons": {
            "has-updates": "",
            "updated": ""
        },
        "exec-if": "which waybar-module-pacman-updates",
        "exec": "waybar-module-pacman-updates --no-zero-output",
        "on-click": "kitty -e yay"
    }
    ```

    

22. niri msg pick-window

23. 不同工作区使用不同壁纸、不同颜色配置


 

matugen pywal 



## pywal

```shell
yay -S python-pywal16
```

终端运行命令生成颜色文件

```
wal -i /path/to/folder or image.png
```
### firefox

https://github.com/Frewacom/pywalfox

```
yay -S python-pywalfox
```

安装pywal扩展

点击fetch pywalcolors或者终端运行`pywalfox update`

### ghostty

```
ln -s ~/.cache/wal/ghostty.conf ~/.config/ghostty/theme/ghostty.conf
```

```
vim ~/.config/ghostty/conf
```

```
theme = ghostty.conf
```

### btop

### steam

### fcitx5

### gtk

### qt

## 禁止pywal重新加载waybar

不知道该怎么让pywal别重载waybar，所以采用了破坏代码功能的的方式。reload文件的位置在`/usr/lib/python3.13/site-packages/pywal/reload.py`。注释掉waybar reload相关的内容。

## niriswitcher

```
yay -S niriswitcher
```

## 好用的软件

swww 带动画的壁纸更换

matugen pywal 调色板生成

pastel 配色工具

impala（iwd based）TUI连接wifi工具

pacseek TUI包查询工具

pulsemixer TUI音量调节工具

gdu TUI磁盘使用情况分析工具

jrnl 一个记录你突发奇想的终端工具

vv 终端图片查看
## issuse

### 透明窗口会有背景

关闭focus ring，改用shadow。

### gtk软件冷启动特别慢

### 大写锁定键OSD显示

### gtk,qt,wlogout,lock，vscode，nvim，theme with matugen 

### 剪贴板

### 壁纸切换工具

### 开始菜单

### force close module

### swaync

## 用到的软件

```
yay -S --needed ddcutil pavucontrol nm-connection-editor wtype ghostty kitty 
````


