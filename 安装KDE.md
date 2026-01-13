目录

- [安装KDE组件](安装KDE#1-安装)
- [开启SDDM服务](安装KDE#2-开启显示管理器sddm)
- [设置SDDM自启](安装KDE#4-设置sddm开机自启)
- [设置系统语言](安装KDE#设置系统语言)
- [生成Home目录](安装KDE#生成home下目录如果没有的话)
- [故障排除:SDDM卡顿](安装KDE#issue--kde开机会卡住必须重启sddm才好)

---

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

### 生成home下目录（如果没有的话）

```
xdg-user-dirs-update
```


## issue--KDE开机会卡住，必须重启sddm才好

[看wiki的这个issue条目](https://github.com/SHORiN-KiWATA/ShorinArchExperience-ArchlinuxGuide/wiki/issues#kde%E5%BC%80%E6%9C%BA%E4%BC%9A%E5%8D%A1%E4%BD%8F%E5%BF%85%E9%A1%BB%E9%87%8D%E5%90%AFsddm%E6%89%8D%E5%A5%BD)

### 接下来你自己根据需求决定安装什么软件，进行什么配置。当然，你也可以选择参考我的。

## 下一节：[软件安装相关](软件安装相关)