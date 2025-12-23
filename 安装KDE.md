[KED-Archwiki](https://wiki.archlinux.org/title/KDE)

1. 安装

   ```
   pacman -S plasma-meta konsole dolphin flatpak flatpak-kcm kate firefox qt6-multimedia-ffmpeg pipewire-jack
   ```

   出现选项的话选有pipewire和ffmpeg的，字体选noto-fonts

   `plasma-meta` 其实`plasma-desktop`这个包可以像`gnome-desktop`那样进行最小化安装，但是kde自带的东西都很实用，装meta就可以了

   `konsole` 是kde标配终端仿真器

   `dolphin` 是kde标配文档管理器

   `flatpak` 是flatpak软件

   `flatpak-kcm` 通过系统设置管理flatpak应用的权限

   `kate` 是标配文本编辑器

   `firefox`是linux上最好用的浏览器

2. 开启显示管理器sddm

   ```
   systemctl start sddm
   ```

3. 登录普通用户

4. 设置sddm开机自启

   成功开启桌面后打开konsole设置显示管理器开机自启

   ```
   sudo systemctl enable sddm 
   ```

### 设置系统语言

- 系统设置 > regin&language > language边上的modify > 点击add more添加简体中文 > 移动到english上方

- 如果是archinstall安装，需要进行如下操作：

  1. ```
     sudo vim /etc/locale.gen 
     ```

  2. 左斜杠键搜索，取消`zh_CN.UTF-8`的注释

  3. ```
     sudo locale-gen
     ```

  4. 登出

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

### 启用蓝牙 

kde的蓝牙前端由`bluedevil`提供，`plamsa-meta`已经包含，开启服务即可。

```
sudo systemctl enable --now bluetooth
```

### 性能模式切换

```
sudo pacman -S power-profiles-daemon
sudo systemctl enable --now power-profiles-daemon
```

### 更换flatpak国内源

这里举例的是上交大的源，要使用其他的可以自行浏览器搜索。

```
sudo flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub
```

### 生成home下目录（如果没有的话）

```
xdg-user-dirs-update
```
w
### 休眠到硬盘

如果需要休眠到硬盘功能，且之前设置了硬盘swap的话。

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

   4. 使用命令进行休眠

      ```
      systemctl hibernate
      ```

## issue--KDE开机会卡住，必须重启sddm才好

[看wiki的这个issue条目](https://github.com/SHORiN-KiWATA/ShorinArchExperience-ArchlinuxGuide/wiki/issues#kde%E5%BC%80%E6%9C%BA%E4%BC%9A%E5%8D%A1%E4%BD%8F%E5%BF%85%E9%A1%BB%E9%87%8D%E5%90%AFsddm%E6%89%8D%E5%A5%BD)

### 接下来你自己根据需求决定安装什么软件，进行什么配置。当然，你也可以选择参考我的。

## 下一节：[快照](快照)