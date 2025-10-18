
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
