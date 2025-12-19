[Archwiki_GNOME](https://wiki.archlinux.org/title/GNOME)

这个部分是安装GNOME，以及一些最基本的配置。

1. 安装

   ```
   pacman -S gnome-desktop gdm ghostty gnome-control-center gnome-software flatpak file-roller nautilus-python firefox 
   ```

   jack选择pipewire-jack，因为pipewire是新技术，piperwire-jack兼容jack

   `gnome-desktop `最小化安装gnome；

   `gdm` 是显示管理器(gnome display manager)；

   `ghostty` 是一个可高度自定义，主打无缝融入任何环境的终端模拟器（terminal emulator）。当然，如果你需要可以自行更换；

   `gnome-control-center` 是设置中心；

   `gnome-software` 是软件商城；

   `nautilus-python`开启ghostty在文档管理器右键从此处打开终端的功能，对于其他终端，还需要`nautilus-open-any-terminal`；

   `flatpak` 是flatpak软件，这是一种全发行版通用的软件打包形式，软件沙盒运行；

   `file-roller`是和gnome的文档管理器集成的压缩解压缩工具；

   `firefox`是linux上最好用的浏览器。

2. 临时开启gdm

   ```
   systemctl start gdm 
   ```

3. 登录普通用户账号

4. 设置gdm开机自启

   正常开启桌面后打开ghostty设置gdm

   ```
   sudo systemctl enable gdm
   ```

   `sudo` 全称substitute user and do something，功能是以管理员身份运行命令。

## 修改系统语言

[Archwiki-Locale](https://wiki.archlinux.org/title/Locale)

1. 编辑配置文件

   - 系统级

      ```
      vim /etc/locale.conf
      ```
      ```
      LANG=zh_CN.UTF-8
      ```
   - 用户空间

         ```
         vim ~/.config/locale.conf
         ```
         写入

         ```
         LANG=zh_CN.UTF-8
         ```

   - 如果是archinstall安装，需要额外进行如下操作：

      1. ```
         sudo vim /etc/locale.gen 
         ```

      2. 左斜杠键搜索，取消`zh_CN.UTF-8`的注释

      3. ```
         sudo locale-gen
         ```
2. super+M退出hyprland会话（用显示管理器的话可以直接`reboot`重启）

3. `exit`退出登录

4. 重新登录即可激活


### 音视频固件和服务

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

4. 可选：安装gui

   ```
   sudo pacman -S pavucontrol
   ```

### 性能模式切换工具 power-profiles-daemon

性能模式切换，有三个档位，performance性能、balance平衡、powersave节电。一般平衡档位就够用了，也不需要调节风扇什么的。

```
sudo pacman -S power-profiles-daemon
```

```
sudo systemctl enable --now power-profiles-daemon 
```

这个易用而且足够，不建议使用tlp或者auto-cpufreq，功耗上不会有明显区别。如果想折腾的话可以看[附录-tlp相关](附录#tlp相关)。

### 启用蓝牙

```
sudo pacman -S --needed bluez
```

```
sudo systemctl enable --now bluetooth
```

### 安装高级网络配置工具nm-connection-editor

```
sudo pacman -S --needed nm-connection-editor dnsmasq
```

### 更换flatpak国内源

这里举例的是上交大的源，要使用其他的可以自行浏览器搜索。

```
sudo flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub
```

### 可变刷新率和分数缩放

商店安装refine修改

```
flatpak install flathub page.tesk.Refine
```

### 修改gnome默认终端

- 方法一：dconf-editor

  ```
  sudo pacman -S dconf-editor
  ```

  org.gnome.desktop.applications.terminal里的exec取消“使用默认值”，自定义值填ghostty，exec-arg同理，自定义值改成-e。这么写是因为别的程序调用ghostty运行命令时需要通过-e参数把命令传给ghostty。

- 方法二：gsettings命令

  ```
  gsettings set org.gnome.desktop.default-applications.terminal exec 'ghostty'
  gsettings set org.gnome.desktop.default-applications.terminal exec-arg '-e'
  ```

两个方法效果是一样的，可以运行这段命令查看是否修改成功：

```
gsettings get org.gnome.desktop.default-applications.terminal exec
gsettings get org.gnome.desktop.default-applications.terminal exec-arg
```

输出应该为

```
‘ghostty’
’-e‘
```

### 生成home下目录（如果没有的话）

```
xdg-user-dirs-update
```

### 睡眠到硬盘

如果需要睡眠到硬盘功能，且之前设置了硬盘swap的话。

查看`/etc/mkinitcpio.conf`这个文件的`HOOKS`部分

- 如果是`HOOKS(base systemd....)`的话无须手动配置

- 如果是`HOOKS(base udev.....)`的话

   1. 添加hook

      ```
      sudo vim /etc/mkinitcpio.conf
      ```

      ```
      在HOOKS()内添加resume,注意需要添加在udev的后面
      ```

   2. 重新生成initramfs

      ```
      sudo mkinitcpio -P
      ```

   3. 重启电脑

      ```
      reboot
      ```

   4. 使用命令进行睡眠

      ```
      systemctl hibernate
      ```

### 接下来你自己根据需求决定安装什么软件，进行什么配置。当然，你也可以选择参考我的。

## 下一节：[快照](快照)