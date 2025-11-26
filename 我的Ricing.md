
这部分是我的WM自定义配置

## 什么是Ricing？

Ricing，源自汽车领域的术语，在Linux下指对系统进行超过正常个性化（Customizing）范畴的自定义。通常把按照自己的喜好配置wm的过程称作ricing。

## 壁纸

[swww](https://github.com/LGFae/swww)

使用swww，因为有很炫酷的动画。

1. 安装swww
    ```
    sudo pacman -S swww
    ```

2. 运行swww守护进程

    ```
    swww-daemon & disown
    ```

3. 设置`swww-daemon`自动启动

    通过前面安装Hyprland/Niri的部分你应该已经学会了编辑配置文件设置软件自动启动，这里最后再演示一下

    - Hyprland 

    ```
    exec-once = swww-daemon
    ```

    - Niri

    ```
    spawn-at-startup "swww-daemon"
    ```

4. 切换壁纸

    ```
    swww img /path/to/image.png
    ```

5. GUI

    [waypaper](https://github.com/anufrievroman/waypaper)

    ```
    yay -S waypaper
    ```
    修改waypaper的配置文件可以开启zen模式（简洁模式）
    
## waybar



## flatpak安装的gtk应用的主题

```
# 1. 允许读取用户图标目录 (关键！否则你刚做好的 Adwaita-Matugen 图标在 Flatpak 里看不到)
flatpak override --user --filesystem=~/.local/share/icons:ro

# 2. 允许读取用户主题目录
flatpak override --user --filesystem=~/.local/share/themes:ro

# 3. 允许读取 GTK3/4 的配置文件 (Matugen 生成的 colors.css 通常在这里)
flatpak override --user --filesystem=xdg-config/gtk-3.0:ro
flatpak override --user --filesystem=xdg-config/gtk-4.0:ro

# 4. 强制设定环境变量 GTK_THEME (让 Flatpak 知道用哪个主题)
# 如果你的 Matugen 主题名固定叫 "Adwaita-Matugen"，直接写死：
flatpak override --user --env=GTK_THEME=Adwaita-Matugen

```