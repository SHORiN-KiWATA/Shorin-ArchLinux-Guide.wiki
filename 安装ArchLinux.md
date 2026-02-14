1. [重要概念讲解](#重要概念讲解) 

2. [手动安装](#手动安装)

3. [脚本安装](#脚本安装)

手动安装的视频教程：[【从「Linuxmint入门」到「ArchLinux安装详解」桌面端Linux入门的最佳路径】](https://www.bilibili.com/video/BV19DBqB4EY4/?share_source=copy_web&vd_source=1c6a132d86487c8c4a29c7ff5cd8ac50)

两种安装方式，按需选择。脚本安装可能会出现意想不到的报错。新手建议先手动安装，把脚本安装当作重装系统的便利工具，否则日后出现问题自己不会解决。如果手动安装太难，就先使用开箱即用的Arch，比如CachyOS。

我假设你会最基本的电脑操作。如果你不懂的话我简单说一下：方向键可以移动光标进行选择，enter键确认选择、换行、执行命令，esc键退出，backspace删除文本。记住这些就足够了。

## 重要概念讲解

太长不看的总结：ESP（启动分区）的挂载点通常是`/boot`，但是本文为了使用btrfs快照功能将其挂载到了`/efi`。grub安装路径从默认的`/boot/grub`移动到了`/efi/grub`。

- Linux目录结构

   Linux的目录是由`/`左斜杠开头的树状结构，所以`/`被称为根目录（root目录）。例如`/home`就是根目录下的home目录，`/home/shorin`就是根目录下的home目录里面的shorin目录。

- 挂载

   意思是把硬盘分区对应到某个目录。

- 挂载点（mount point）

   假设把/dev/nvme0n1这个设备挂载到/home目录，那就称/dev/nvme0n1的挂载点为/home。

- 文件系统

   [archwiki file system](https://wiki.archlinux.org/title/File_systems)

   文件系统决定了文件的存放和检索方式，不同的文件系统有不同的功能和特性。本文使用btrfs文件系统，最大的特点是快照（相当于存档和回档）。

- Bootloader引导程序

   [archwiki_arch_boot_process](https://wiki.archlinux.org/title/Arch_boot_process#Boot_loader)

   引导程序，用来引导系统启动。Grub最为常用。

- EFI系统分区（ESP） 

   [efi system partition](https://wiki.archlinux.org/title/EFI_system_partition)

   一个特殊的分区，用于存放.efi文件，这是启动系统的“第一把钥匙”，文件系统必须是FAT。

### ESP挂载点

常用挂载点为`/boot`、`/boot/efi`和`/efi`。具体挂载到哪里要看情况。

- 因素一：硬盘空间

   `/boot`是最典型的挂载点，很多Bootloader程序只有ESP挂载点为`/boot`时才能正常工作，但是`/boot`存放着系统启动和初始化相关的文件，需要分配较大空间。`/boot/efi`和`/efi`没有这个问题。

- 因素二：文件系统

   ESP必须使用FAT文件系统，无法被btrfs快照记录和恢复，所以使用btrfs文件系统时ESP不能挂载到`/boot`。
   
   假设创建快照时的内核版本是6.16，然后更新到了6.17，然后用快照回档。此时你的系统文件会被恢复到6.16，但是`/boot`里的内核文件和initramfs因为存储在FAT文件系统导致没能回档，版本仍然是6.17。两者版本不一致导致系统无法正常启动。为了避免这种情况，使用btrfs时ESP的挂载点应该是`/boot/efi`或者`/efi`。因为`/efi`是扁平布局更加简洁，所以此时的推荐挂载点为`/efi`。

   
   另外，Grub无法在系统启动初期写入Btrfs上的文件，导致启动项记忆等功能失效，所以Grub不能存储在Btrfs上。最简单的解决办法是把grub装进ESP。但这又会产生新的问题，grub在ESP内意味着无法被快照，假设你创建快照时的内核只有linux，然后你安装了linux-zen内核并更新了grub的配置文件使grub多出了linux-zen的启动项。接着你使用快照回滚到了没有安装linux-zen的状态，但是此时grub的配置文件没有更新，grub中的linux-zen就成了无效启动项。手动更新一次grub的配置文件即可解决这个问题。我觉得这问题不大，所以选择把Grub装进ESP。如果你比起启动项记忆之类的功能更重视快照回档，可以保持默认安装位置（`/boot/grub`）达成全盘快照。

   PS：这个方案的ESP内只存放.efi文件和grub的文件，文件大小加起来只有20MB左右，所以分配给ESP的空间可以非常非常小。

## 手动安装

参考链接：

[archlinux 简明指南](https://arch.icekylin.online/)

[安装指南 - Arch Linux 中文维基](https://wiki.archlinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)

### 连接网络

有线网自动连接，wifi要自己用命令行工具连接。使用如下命令确认网络连接：

```
ip a #查看网络连接信息
ping bilibili.com #确认网络正常
```

Ctrl+C可以中止正在运行的命令。

- 使用iwctl命令行工具连接wifi（此工具由`iwd`提供）

  1. 启动

     ```
     iwctl
     ```

     此时会进入iwctl，提示符会产生变化。

  2. 连接

     ```
     station wlan0 connect 【此处是你的wifi名字（不能是中文）】
     ```

  3. 退出iwctl

     ```
     exit
     ```

  4. 其他命令

     ```
     device list #列出设备
     station wlan0 scan #扫描网络
     station wlan0 get-networks #列出所有扫描的的wifi
     station wlan0 show #查看连接状态
     station wlan0 disconnect #断开连接
     ```

### 确认开启了NTP（网络时间协议）

运行`timedatectl`，应该会在输出看到NTP已经开启：

```
NTP service: active
```

手动开启使用：
```shell
timedatectl set-ntp true 
```

### reflector自动设置镜像源

用reflector配置最快最新的国内镜像源，大幅提高下载速度。

```
reflector -p https -a 12 -c cn -f 10 --sort rate --save /etc/pacman.d/mirrorlist --v

# -p（protocol） https 指定https协议的链接
# -a（age） 12 指定最近24小时更新过的源
# -c（country） cn 指定国家为中国（可以增加邻国）
# -f（fastest） 10 筛选出下载速度最快的10个
# --sort rate 按照下载速度排序（经过前面几道筛选，镜像源通常已经足够稳定，所以这里直接按照速度排序即可）
# --save /etc/pacman.d/mirrorlist 将结果保存到/etc/pacman.d/mirrorlist
# --v（verbose） 过程可视化
```

### 更新密钥

```
pacman -Sy archlinux-keyring

pacman是包管理器，管理软件的安装、卸载之类的
-S代表安装
-Sy代表同步数据库然后安装
```

### 可选：探索Linux文件

我们从u盘加载的其实也是一个archlinux系统，称为live环境。如果你有兴趣，可以安装一个终端管理器查看当前Live环境的目录。（btw，我把live环境称作icu）

```
pacman -S yazi
```

[yazi](https://yazi-rs.github.io/)是好用的终端文档管理器，功能方便的同时内存占用也很低，另外比较常用的还有[ranger](https://github.com/ranger/ranger)。

用`yazi`命令开启鸭子

```
yazi
```

此时应该会处在一个空的/root目录，按左方向键切换到上级目录。

左中右三块区域，左边是上级目录，中间是当前目录，右边是下级目录。上下左右键切换（或者使用vim key，jkhl对应上下左右）。

我重点提几个。

- `/bin` 存放二进制可执行文件，可以找到我们之前运行过的`pacman` `timedatectl` `reflector`之类的命令

- `/dev` 存放硬件设备对应的文件。（是的，硬件在linux上也以文件的形式存在）

- `/etc` 系统级配置文件。比如pacman包管理器的配置、grub引导程序的配置等等。

- `/home` 普通用户的家目录，存放用户数据。如果新建了一个名叫shorin的用户，那么他的所有文件都会存放在`/home/shorin`

- `/boot` 存放内核、initramfs（系统初始化相关）等文件。这个目录下的文件和系统的启动息息相关。

- `/mnt` 用来手动临时挂在外部存储设备，比如我们接下来安装系统要使用的系统分区。

- `/tmp` 这里面的数据存储在内存中，重启后会消失。

其他的目录有兴趣的可以自己了解一下。

q键退出yazi。ctrl+L清屏。

### 硬盘分区

```shell
lsblk -pf  #查看当前分区情况
fdisk -l /dev/想要查询详细情况的硬盘  #小写字母l，查看详细分区信息
```

```shell
cfdisk /dev/nvme0n1 #选择自己要使用的硬盘进行分区
```

1. 如果是新硬盘的话会弹出选项，选GPT。

2. efi分区

   创建512MB的分区，类型（type）选择efi system。

   如果你的类型里没有efi system说明你的硬盘不是gpt分区表，可以使用`fdisk 设备名`后，（⚠️会删除所有已经存在的分区⚠️）输入`g`回车创建gpt，输入`w`回车保存更改。

   PS：也可以直接使用windows的efi，如果使用win的efi分区的话跳过下面格式化efi分区的步骤（windows更新会搞坏linux的引导，建议给linux单独创建efi分区）。

3. 根分区

   其余空间全部分到一个分区里，类型linux filesystem。


#### 格式化分区

通过格式化创建需要的文件系统

1. 再次查看分区情况

   ```shell
   lsblk -pf #查看分区情况
   fdisk -l /dev/想要查询详细情况的硬盘  #小写字母l，查看详细分区信息
   ```

2. 格式化efi分区

   ```shell
   mkfs.fat -F 32 /dev/nvme0n1p1（EFI分区名）
   ```

3. 格式化btrfs根分区

   ```shell
   mkfs.btrfs /dev/nvme0n1p2（根分区名）
   
   #加上-f参数可以强制格式化
   ```

#### 创建btrfs子卷

子卷是btrfs的一个特性，跟快照有关。通常至少要创建root子卷（存放系统文件）和home子卷（存放用户文件），根据命名规范取名为@和@home。由于这两者是平级关系，所以创建@快照时不会包含@home。这样就可以只恢复系统文件，不影响用户数据。

- 挂载

  ```shell
  mount -t btrfs /dev/nvme0n1p2（根分区名） /mnt
  ```

  mount 挂载命令；-t 指定文件系统
  
  这条命令把/dev/nvme0n1p2分区挂载到了/mnt目录，而/dev/nvme0n1p2是我们将要安装的系统的根分区，这意味着/mnt成为了我们将要安装的系统的根目录。

- 创建子卷

  ```shell
  btrfs subvolume create /mnt/@
  btrfs subvolume create /mnt/@home
  btrfs subvolume create /mnt/@swap #不需要休眠到硬盘功能的话跳过这个
  ```

- 可选：确认

  ```shell
  btrfs subvolume list -p /mnt
  ```

- 取消挂载

  ```shell
  umount /mnt
  ```

### 正式挂载

1. 挂载root子卷

   ```
   mount -t btrfs -o subvol=/@,compress=zstd /dev/nvme0n1p2 /mnt
   
   -o 指定额外的挂载参数
   compress=zstd 指定透明压缩，zstd是压缩算法
   ```

   和刚刚的挂载是一样的操作，不过这次是把/dev/nvme0n1p2上的@子卷挂载到了/mnt，而不是把/dev/nvme0n1p2挂载到/mnt。

   compress是btrfs的另一个特性，透明压缩。可以通过算法在数据写入磁盘前先对数据进行压缩，用以节省磁盘空间，延长磁盘寿命，代价是一点点cpu占用，但极小，对现代硬件来说几乎可以忽略不计。zstd是最平衡的压缩算法，可以像这样zstd:3指定压缩等级，最高15，通常3就可以了。

2. 挂载home子卷

   ```
   mount --mkdir -t btrfs -o subvol=/@home,compress=zstd /dev/nvme0n1p2 /mnt/home
   ```

   由于/mnt下没有/mnt/home这个目录，所以要加上`--mkdir`命令创建/mnt/home用来挂载。把@home子卷挂载到了/mnt/home。

3. 可选：挂载swap子卷（不需要休眠功能的话跳过这一步）

   ```
   mount --mkdir -t btrfs -o subvol=/@swap,compress=zstd /dev/nvme0n1p2 /mnt/swap
   ```

4. 挂载efi分区（ESP）

   ```
   mount --mkdir /dev/nvme0n1p1 /mnt/efi
   ```

   记得把/dev/nvme0n1p1替换为自己对应的efi分区设备名。

5. 复查挂载情况

   ```
   df -h
   ```

### 安装系统

```
pacstrap -K /mnt base base-devel linux linux-firmware btrfs-progs

-K 初始化密钥
base-devel是编译其他软件的时候用的
linux是内核，可以更换
linux-firmware是固件
btrfs-progs是btrfs文件系统的管理工具
```

pacstrap命令是把软件安装到指定的根目录下。

注意：如果你使用的是marvell的无线网卡，这里要额外安装`linux-firmware-marvell`，否则进系统找不到网卡。

### 安装必要的功能性软件

```
pacstrap /mnt networkmanager vim sudo amd-ucode

networkmanager 是联网用的，和kde和gnome深度集成，有特殊需求的话可以换成别的
vim 是文本编辑器，也可以换成别的，比如nano、neovim。
sudo 和权限管理有关
amd-ucode 是微码，用来修复和优化cpu，intel用户安装intel-ucode
```

可以再次运行yazi看到刚才在/mnt下安装的东西。

#### vim文本编辑器基础操作

vim是以键盘操作为核心理念的文本编辑器，很陌生，但是绝对值得一学。


`i `键进入编辑模式；

`esc` 回到普通模式；

`/`左斜杠进入搜索模式，回车跳转到搜索到的第一个，`n`n键跳转到搜索到的下一个，`Shift+n`跳转到搜索到的上一个；

`:w` 冒号小写w写入；

`:q` 冒号小写q退出；

`:wq `冒号小写wq保存并退出；

`! `命令后加上感叹号代表强制执行。

知道这些就可以开始使用了。不习惯的话可以安装nano。nano的基础操作只需要记住Ctrl+F搜索、Ctrl+S保存和Ctrl+X退出即可。你也可以选择安装neovim，vim的加强版，更现代更好用。如果安装neovim的话后面所有`vim`命令都改成`nvim`

#### ⚠️没有联网软件的话一会安装完系统连不了网⚠️

### 可选：swap交换空间

参考链接：

[电源管理/挂起与睡眠 - Arch Linux 中文维基](https://wiki.archlinuxcn.org/wiki/%E7%94%B5%E6%BA%90%E7%AE%A1%E7%90%86/%E6%8C%82%E8%B5%B7%E4%B8%8E%E4%BC%91%E7%9C%A0#%E7%A6%81%E7%94%A8_zswap_%E5%86%99%E5%9B%9E%E4%BB%A5%E4%BB%85%E5%B0%86%E4%BA%A4%E6%8D%A2%E7%A9%BA%E9%97%B4%E7%94%A8%E4%BA%8E%E4%BC%91%E7%9C%A0)

[Swap - ArchWiki](https://wiki.archlinux.org/title/Swap)

[Swap - Manjaro](https://wiki.manjaro.org/index.php/Swap)

swap用来存放内存中的冷数据，提高电脑的运行速度。还能把硬盘当作虚拟内存使用。设置了硬盘swap还可以使用休眠功能。休眠指的是把系统当前状态写入硬盘，然后电脑完全断电，下一次开机恢复到休眠前的状态。硬盘swap有swap分区或者swap文件两种方式，前者配置更简单，后者配置稍复杂，但是更加灵活。这里采用交换文件的方式。

内存swap比硬盘swap更合适现代设备，如果你不需要休眠功能的话跳过这一步，后续会有将内存用作swap的设置（zram）。

swap大小参考：

| 内存(GB) | 不需要休眠(GB) | 需要休眠（GB） | 不建议超过（GB） |
| -------- | -------------- | -------------- | ---------------- |
| 1        | 1              | 2              | 2                |
| 2        | 2              | 3              | 4                |
| 3        | 3              | 5              | 6                |
| 4        | 4              | 6              | 8                |
| 5        | 2              | 7              | 10               |
| 6        | 2              | 8              | 12               |
| 8        | 3              | 11             | 16               |
| 12       | 3              | 15             | 24               |
| 16       | 4              | 20             | 32               |
| 24       | 5              | 29             | 48               |
| 32       | 6              | 38             | 64               |
| 64       | 8              | 72             | 128              |
| 128      | 11             | 139            | 256              |
| 256      | 16             | 272            | 512              |


1. 创建swap文件

   ```
   btrfs filesystem mkswapfile --size 64g --uuid clear /mnt/swap/swapfile
   
2. 启动swap

   ```
   swapon /mnt/swap/swapfile
   ```

### 生成fstab文件

系统会根据fstab中的内容自动进行挂载。

```shell
genfstab -U /mnt > /mnt/etc/fstab


# genfstab（生成文件系统表）
# -U 用uuid指定分区
# > 大于号代表输出结果覆盖写入到有右边的文件里
# 如果是>>两个大于号则代表追加写入
```

### 更换根目录（change root）

进入刚刚安装的系统

```shell
arch-chroot /mnt
```

此时根目录从live环境变成了/mnt，可以注意到提示符的变化。

### 设置时间和时区

```shell
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

```
hwclock --systohc 
```

ln 是link的缩写，-s代表跨文件系统的软链接，-f代表强制执行，所以这条命令的意思是在/etc/目录下创建/usr/.../Shanghai这个文件的链接，取名为localtime。zoneinfo里面包含了所有可用时区的文件，localtime是系统确认时间的依据。（顺便一提，`timedatectl set-timezone "Aisa/Shanghai"`是一样的效果，不知道为什么archwiki没有用）

`hwclock --systohc `生成调节时间误差的文件。


### 本地化设置

1. 编辑配置文件

   ```
   vim /etc/locale.gen
   ```

   左斜杠键进行搜索；`i`键进入编辑模式；取消en_US.UTF-8 UTF-8和zh_CN.UTF-8的注释；`esc`退出编辑模式；`:wq`保存并退出。

2. 生成本地化配置

   ```
   locale-gen
   ```

3. 设置系统语言

   ```
   vim /etc/locale.conf
   ```

   `i`键进入编辑模式；写入`LANG=en_US.UTF-8`设置系统语言为英文；

   ```
   LANG=en_US.UTF-8
   ```

   `esc`退出编辑模式；`:wq`保存并退出。

   `/etc/locale.conf`这个文件是系统级的语言设置，`zh_CN.UTF-8`是中文，但是会导致tty的文件变成豆腐块，所以不建议这么做。后续安装完桌面环境后通过桌面环境提供的选项在用户空间修改系统语言即可。例如通过AccountService的偏好储存功能，你上次登录的会话、系统语言等内容都会存在`/var/lib/AccountService/users/你的用户名`这个文件里面。没有显示管理器的话可以在`~/.config/locale.conf`写入中文设置，覆盖掉`/etc/locale.conf`的设置。

### 设置主机名

```
vim /etc/hostname
```

`i`键进入编辑模式；取一个自己喜欢的主机名；`esc`退出编辑模式；`:wq`保存并退出。

PS：此时你应该已经相当熟悉vim编辑器最基本的操作了，所以后面我会省略vim的操作讲解。

### 设置root密码

```
passwd 
```

输入过程不显示，直接输入回车即可。

### 安装引导程序

这是uefi引导的安装方式，如果你是bios设备请看archwiki的grub页面。

就像前面[重要概念讲解](#重要概念讲解)部分说的那样，根据ESP挂载点和个人需求的不同，bootloader的选择也会不同。这里安装最常用的grub，采用的是ESP挂载点为`/efi`且grub装进ESP的方案。

1. 安装必要的软件包

   ```shell
   pacman -S grub efibootmgr os-prober exfat-utils
   ```

   `efibootmgr` 管理uefi启动项；
   
   `os-prober`和`exfat-utils` 用来搜索win11（不配置双系统的话可以不装）。


2. 安装grub

   ```
   grub-install --target=x86_64-efi --efi-directory=/efi --boot-directory=/efi --bootloader-id=ARCH 
   ```

   `grub-install`安装grub；

   `--target` 指定架构；

   `--efi-directory` 指定efi文件的目录（ESP）；

   `--boot-directory` 指定grub文件的目录；

   `--bootloader-id` 任意取一个启动项名字；

   PS：如果是移动设备或者主板只支持默认的efi路径要加上`--removable`选项。

   另外如果你有兴趣看看这是个啥的话可以安装yazi查看。刚刚是在live环境装的，`chroot`之后是另外的系统，所以要重新装。

   ```
   pacman -S yazi
   ```

   输入`yazi`命令打开终端文档管理器。`.efi`文件就存放在`/efi/EFI/你取的启动项名字/`这个目录里面，grub也在`/efi`里，`/boot`里有内核文件和initramfs。其他的东西你感兴趣的话也可以自己看一看。

   按q键退出yazi；clear命令或者按ctrl+L可以清屏。

3. 编辑grub的源文件

   ```
   vim /etc/default/grub
   ```

   这是生成grub的配置文件时需要用到的东西。

   - 启动项记忆功能

     `GRUB_DEFAULT=0`改成`=saved`，再取消`GRUB_SAVEDEFAULT=true`的注释。

   - 显示开机日志

     `GRUB_CMDLINE_LINUX_DEFAULT`里面去掉`quiet`以显示开机日志。有些发行版还会出现`splash`之类的字样，代表的是开机动画。再设置`loglevel=5`把日志等级为5。`loglevel`共7级，5级是一个信息量的平衡点。

   - 禁用watchdog

     `GRUB_CMDLINE_LINUX_DEFAULT`里添加`nowatchdog `以及`modprobe.blacklist=sp5100_tco`。intelcpu用户把`sp5100_tco`换成`iTCO_wdt`

     watchdog的目的简单来说是在系统死机的时候自动重启系统。对个人用户来说没有意义，禁用以节省系统资源、提高开机和关机速度。

   - 允许使用os-prober搜索其他系统

     取消最后一行`GRUB_DISABLE_OS_PROBER=false`的注释。

4. 生成grub的配置文件

   ```
   grub-mkconfig -o /efi/grub/grub.cfg
   ```

5. 在grub的默认安装位置创建链接

   ```
   ln -sf /efi/grub /boot/grub
   ```

   大多数程序会默认检测`/boot/grub`作为grub的安装位置，所以创建一个链接方便使用。


### zram

[zswap - ArchWiki](https://wiki.archlinux.org/title/Zswap)

[zram - ArchWiki](https://wiki.archlinux.org/title/Zram)

zram将内存的一部分空间用作交换空间，如果你没有配置swap，请一定配置zram。如果配置了swap的话可以不配置zram。

1. 安装zram-generator

   ```
   sudo pacman -S zram-generator
   ```

2. 编辑配置文件

   ```
   sudo vim  /etc/systemd/zram-generator.conf
   ```

   ```
   [zram0]
   zram-size = ram
   compression-algorithm = zstd 
   ```
   `zram-size`设置最多存储多少数据，注意这里设置的是压缩之前的大小。

   `compression-algorithm`这一行设置使用zstd算法。

3. 禁用zswap

   zswap是swap的缓存。需要交换的数据在存入交换空间之前会先被zswap压缩后暂时放进内存里。和zram功能重复且引入了复杂性，故禁用。

   ```
   sudo vim /etc/default/grub
   ```

   在GRUB_CMDLINE_LINUX_DEFAULT=""里写入zswap.enabled=0

   ```
   GRUB_CMDLINE_LINUX_DEFAULT="... zswap.enabled=0 ... "
   ```

4. 重新生成grub的配置文件

   ```
   sudo grub-mkconfig -o /efi/grub/grub.cfg
   ```


### 退出chroot

```
exit
```

此时就回到了live环境，可以注意到提示符的变化。

### 重启电脑

```
reboot
```

此时会自动取消所有的挂载。


### 拔掉系统u盘

如果u盘没拔掉的话记得拔掉

### 选择BIOS启动项

通常默认就是刚刚安装的arch，如果不是的话选择一下启动项。

如果没有出现archlinux的启动项，看这个页面：https://wiki.archlinux.org/title/GRUB

### 登录root账户

用户名为root，密码刚刚设置过了。

### 连接网络

0. 可选：替换网络后端为`iwd`

   iwd更轻更快更强更稳

   ```bash
   # 安装iwd
   pacman -S iwd
   # 创建配置文件目录
   mkdir -p /etc/NetworkManager/conf.d
   # 编辑配置文件设置后端使用iwd
   vim /etc/NetworkManager/conf.d/iwd.conf
   ```
   写入：
   ```
   [device]
   wifi.backend=iwd
   ```
   启用`iwd`：
   ```
   systemctl enable iwd
   ```

1. 开启networkmanager服务，注意大小写

   ```
   systemctl enable --now NetworkManager 
   ```

   `systemctl`调用systemd进行操作

   `enbale`代表开机自启
   `--now`代表现在启动

2. 连接wifi

   ```
   nmtui
   ```

   nmtui是networkmanager提供的TUI（终端用户交互程序）

   - 选择activate a connection
   - 选择自己的wifi进行连接
   - esc退出
   - Ctrl+L或者`clear`清屏

   PS：`iwd`还有一个专门链接wifi的tui叫作`impala`，推荐使用。

3. 验证是否有网

   ```
   ip a
   ping bilibili.com
   ```

### 放松一下吧

恭喜你成功手动安装了archlinux，现在小小地奖励一下自己吧。

```
pacman -S fastfetch lolcat cmatrix
```

不做讲解，自己运行命令试试吧。

```
fastfetch
```

```
fastfetch | lolcat 
```

```
cmatrix
```

```
cmatrix | lolcat
```

`|`竖线叫作pipeline管道符，作用是把左边程序的输出结果输入到右边的程序里。

下一节：[安装桌面环境前的准备](安装桌面环境前的准备)

---



## 脚本安装（这节内容待更新）


这部分是arch自带的archinstall脚本使用教程。
 
### 连接网络

新版本archinstall脚本提供了连接网络的功能，可以进iso之后直接运行`archinstall`命令，失败的话重试一下。

### 可选：更新archinstall

如果你的archinstall提示有更新，可以用这个方法更新

1. 更新数据库

   ```
   pacman -Sy
   
   #pacman是包管理器，管理软件的安装、卸载之类的
   #-S代表安装
   #-Sy代表同步数据库
   ```

2. 更新密钥

   ```
   pacman -S archlinux-keyring
   ```

3. 更新archinstall脚本

   ```
   pacman -S archinstall
   ```

### archinstall安装

```
archinstall
```

第一项是脚本语言，第二项是系统本地化，保持英文就行，改了会乱码，直接看第三项。

### Mirrors and repositories 设置镜像源

1. 选择第一项Select regions设置自己的所在地。加载会比较慢，耐心等一等。
2. 选择第三项optional repositories回车激活`multilib`。这是32位程序的源。

### Disk configuration 磁盘分区 

选择partitioning进入磁盘分区

第一项是自动分区，默认格式化整块硬盘，ESP挂载到/boot。我要把ESP挂载到/efi，所以只使用手动分区，具体原因[重要概念讲解](#重要概念讲解)部分已经说过了。

选择第二项手动分区 > 要使用的硬盘 

1. 创建启动分区

   选中要使用的空闲空间 > Size（分区大小）512MB > Filesystem（文件系统）FAT32 > Mountpoint（挂载点）/efi

   选中刚刚创建的分区，回车设置bootable和ESP。

2. 可选：创建swap分区

   **如果你不需要休眠功能的话跳过这一步**。休眠指的是把系统当前状态写入硬盘，然后电脑完全断电，下一次开机恢复到休眠前的状态。

   swap交换空间与虚拟内存和休眠有关。有swap分区或者swap文件两种方式，前者配置更简单，后者配置稍复杂，但是更加灵活。这里采用交换分区的方式。

   | 内存(GB) | 不需要休眠(GB) | 需要休眠（GB） | 不建议超过（GB） |
   | -------- | -------------- | -------------- | ---------------- |
   | 1        | 1              | 2              | 2                |
   | 2        | 2              | 3              | 4                |
   | 3        | 3              | 5              | 6                |
   | 4        | 4              | 6              | 8                |
   | 5        | 2              | 7              | 10               |
   | 6        | 2              | 8              | 12               |
   | 8        | 3              | 11             | 16               |
   | 12       | 3              | 15             | 24               |
   | 16       | 4              | 20             | 32               |
   | 24       | 5              | 29             | 48               |
   | 32       | 6              | 38             | 64               |
   | 64       | 8              | 72             | 128              |
   | 128      | 11             | 139            | 256              |
   | 256      | 16             | 272            | 512              |

   Size参考上面的表 > linux-swap

3. 创建root分区

   Size部分直接回车分配全部空间 > btrfs 

   选中刚刚创建的btrfs，回车。选择Mark/Unmark as compressed设置透明压缩；再选择Set subvolumes（创建子卷）> Add subvolume 

   至少需要创建root子卷和home子卷。Subvolume name设置成 @，对应Subvolume mountpoint是 / ； @home 对应 /home

   confirm and exit > confirm and exit > back 退出硬盘分区

   关于子卷是什么，可以看[创建btrfs子卷](#创建btrfs子卷)

### Swap（zram交换空间）

这一步是自动帮你配置zram交换空间，yes开启即可。

### Bootloader引导系统

最常用的是Grub，选Grub就行。有其他需求可以看[archwiki_boot_process](https://wiki.archlinux.org/title/Arch_boot_process)。

如果你要装进移动存储设备的话激活Install to removable location

### Hostname主机名

 设置一个自己想要的主机名

### Authentication身份认证

- Root password设置管理员密码

- User account > Add a user 创建普通用户

  Should "" be a superuser(sudo)是问你要不要给这个用户管理员权限，选yes就行。

- U2F login setup这个是物理密钥，有需要的自行设置

### Profile

这里可以选择自动安装桌面、最小化安装等等。都选择用archinstall自动安装系统了，那就顺便自动安装一下桌面吧。如果不知道自己想安装哪个就从Gnome和KDE Plasma里随便选一个。KDE默认设置更符合windows用户的直觉，自带功能好用，个性化起来更方便，多显示器支持更，但是初见会觉得杂乱。Gnome的中文输入法体验更好，默认设置更符合mac用户的直觉，外观更好看，更简洁，但是简洁过头有些简陋了。

- Type > Desktop > 想安装的桌面环境或者窗口管理器

- Graphics driver（自动安装显卡驱动）

  amd选AMD/ATi (opensource)

  nvidia去[CodeNames · freedesktop.org](https://nouveau.freedesktop.org/CodeNames.html)这个页面搜索你的显卡型号，确认对应的NV family；NV160以后的显卡选Nvidia (open kernel module ...)；NV110~NV160的选Nvidia (proprietary)，再往前的选Nvidia (open-source nouveau ...)

### Applications（蓝牙和音视频）

- Bluetooth > Yes 自动安装蓝牙

- Audio > pipewire 自动安装音视频服务

  pipewire是新技术，兼容旧的pulseautio等服务，选pipewire就行了。

### Kernel（系统内核）

tab键选择。要续航选linux，要性能选linux-zen，其他选项有兴趣可以自己查询。

### Network configuration （网络配置）

选第四项 NetworkManager（iwd backend）这是使用iwd后端的networkmanager。有别的需求自行查找。

### Additional packages（自定义安装其他软件包）

/左斜杠键进行搜索，tab键选择。

必须安装：vim（任意文本编辑器）、os-prober（双系统需要）

可选安装字体：wqy-zenhei（文泉驿正黑）、noto-fonts（谷歌开源字体）、noto-fonts-emoji（表情）

如果你使用的是marvell的无线网卡，这里要额外安装linux-firmware-marvell，否则进系统找不到网卡。

### Timezone（时区）

左斜杠键搜索Shanghai

### Automatic time sync (NTP) （自动启用网络时间同步）

默认开启，不用修改

### Install

选择install安装

### 双系统

安装完成后配置windows和linux的双系统。

1. archinstall安装完成后选择chroot

2. 安装需要的组件

   ```
   pacman -S os-prober exfat-utils
   ```
   
3. 编辑grub的源文件

   ```
   vim /etc/default/grub
   ```

   方向键移动光标；`i`键进入编辑模式；取消最后一行`GRUB_DISABLE_OS_PROBER=false`的注释；`esc`退出编辑模式；`:wq`保存并退出。

   还有一些其他的设置：

   - 启动项记忆功能

     `GRUB_DEFAULT=0`改成`=saved`，再取消`GRUB_SAVEDEFAULT=true`的注释。

   - 显示开机日志

     `GRUB_CMDLINE_LINUX_DEFAULT`里面去掉`quiet`以显示开机日志。有些发行版还会出现`slash`之类的字样，代表的是开机动画。再设置`loglevel=5`把日志等级为5。`loglevel`共7级，5级是一个信息量的平衡点。

   - 禁用watchdog

     `GRUB_CMDLINE_LINUX_DEFAULT`里添加`nowatchdog `以及`modprobe.blacklist=sp5100_tco`。intelcpu用户把`sp5100_tco`换成`iTCO_wdt`

     watchdog的目的简单来说是在系统死机的时候自动重启系统。对个人用户来说没有意义，禁用以节省系统资源、提高开机和关机速度。

4. 生成grub的配置文件

   ```
   grub-mkconfig -o /efi/grub/grub.cfg
   ```

5. 在grub的默认安装位置创建链接

   ```
   ln -sf /efi/grub /boot/grub
   ```

   我们的grub在`/efi/grub`，大多数程序会默认检测`/boot/grub`作为grub的安装位置，所以创建一个链接方便使用。

6. 退出

   ```
   exit
   ```

7. 重启

   ```
   reboot
   ```

8. 选择bios启动项

如果没有出现archlinux的启动项，看这个页面：https://wiki.archlinux.org/title/GRUB

## 下一节：[安装桌面环境前的准备](安装桌面环境前的准备)