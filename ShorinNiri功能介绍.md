
本文主要以【使用的时候】的视角进行介绍。
# 🚧施工中。。。
## 快捷键

对窗口管理器来说，称手的快捷键至关重要。

`Super+Shift+/`打开简易按键教程，可以在`.config/niri/binds.kdl`查看所有快捷键绑定，我写了详细的中文注释。

最常用的：

|       快捷键        |      功能      |
| :-----------------: | :------------: |
|       super+Z       |   软件启动器   |
|       super+Q       |    关闭窗口    |
|       super+T       |      终端      |
|      super+G/O      |  overview概览  |
|      super+H/L      | 向左右切换聚焦 |
|      super+u/i      |   切换工作区   |

虽然快捷键看着多，但其实都有迹可循。桌面快捷键大部分以`Mod键`，也就是`win键`开头，配合三套上下左右。1. 方向键 2. vimkey（hjkl对应左下上右） 3. 游戏方向键（wasd）。加上`Ctrl`做修饰就是和窗口相关，通常是移动窗口；加上`Shift`做修饰就是切换功能；加上`Alt`做修饰通常和软件相关。如果是`Mod+F1~12`就是特殊功能。

## 壁纸

壁纸功能的核心是waypaper和swww。壁纸默认存放路径为`~/Pictures/Wallpapers`。

- 壁纸切换

    `Super+Alt+W`或者右键点击任务栏上的logo打开waypaper切换壁纸。waypaper的配置在`~/.config/waypaper/`下。

- 桌面自动模糊

    脚本路径：`~/.config/scripts/niri_auto_blur_bg.sh`

    缓存文件路径：`~/.cache/blur-wallpapers`

    因为niri暂时不支持Blur（窗口模糊）效果，所以通过脚本在聚焦时自动切换壁纸为当前壁纸的模糊版本。第一次打开niri会通过imagemagic生成模糊壁纸，cpu会起飞一会。

- overview壁纸

    切换壁纸时通过waypaper配置文件中的`post_command`自动运行`~/.config/scripts/niri_set_overview_blur_dark_bg.sh`脚本设置overview背景为当前壁纸的暗色模糊版本。

- 主题颜色切换

    切换壁纸时自动调用`~/.config/scripts/matugen-update.sh`脚本基于壁纸更换大部分软件的颜色。matugen颜色模板在`~/.config/matugen/templates`下。

    - 更换颜色模式

      `super+alt+T/M`可以打开matugen-update相关的菜单，可选浅色、暗色以及各种不同的颜色生成方案。

## 任务栏

使用waybar做任务栏。`super+f2`是顶部，`super+f3`是底部，`super+f4`关闭任务栏，`super+shift+f4`隐藏任务栏。鼠标悬浮在任务栏的模块上会显示使用方法。

## 输入法

自带fcitx5-rime中州韵输入法。f4键可以打开菜单，包含主流的五笔、拼音、双拼、注音输入方案。

使用`fcitx5-configtool`可以进行详细的配置。如果想去除rime输入法菜单中无用的输入法可以编辑`~/.local/share/fcitx5/rime/default.custom.yaml`

## 自动熄屏锁屏休眠

软件：swayidle

文件：`~/.config/niri/scripts/swayidle`

`super+alt+L` 锁屏

`super+alt+P`关闭屏幕后锁屏休眠

## 跳转窗口

- niri自带的recent-window

  `super+tab`进行有缩略图的窗口跳转

- fuzzel菜单

  `alt+tab`打开窗口跳转菜单。输入窗口名称直接跳转，效率极高。按下`ctrl`之后支持vimkey

## 系统信息显示 + 二次元老婆生成器

用`fastfetch`显示系统信息

脚本文件：`~/.config/scripts/fastfetch-random-wife.sh `

缓存：`~/.cache/fastfetch_waifu`

我的终端打开就是fish，fish的配置文件在`~/.config/fish/`，自定义了两个命令

- `f`

  随机下载二次元美少女图片，显示系统信息的同时打印图片。

- `fnsfw`

  :)

## 文档管理器

主要使用thuanr，但同时安装了nautilus作为xdg-desktop-portal-gnome的依赖。

- 右键视频用kitty显示视频详细信息

- 右键视频转gif

- 右键图片转png

- `ctrl+shift+v`粘贴为链接

- `ctrl+alt+v`粘贴剪贴板图片为png文件

## 实用命令



文件：`~/.local/bin`

- `clean`

  自动清理孤立软件包、清理软件包缓存、清理过于老旧的系统日志、清空回收站和缩略图、清理flatpak残留

- `pac`

  基于fzf的软件安装tui

- `pacr`

  对应`pac`，是基于fzf的软件卸载tui

- `shorin-update`

  更新Shorin Niri的配置文件

- `sysup`

  系统更新命令。更新前先获取最新的archlinux新闻

- `mirror-update`

  使用reflector更新镜像源

- `change-grub-theme`

  可以更换grub主题。只要主题文件存放在`/boot/grub/themes`里，就可以检测到。

  使用旧脚本安装的用户可以`crul -L shorin.xyz/change-grub-theme | sudo bash `安装这个脚本。