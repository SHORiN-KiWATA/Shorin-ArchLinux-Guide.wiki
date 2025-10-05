## 手动安装

参考链接：

[archlinux 简明指南](https://arch.icekylin.online/)

[安装指南 - Arch Linux 中文维基](https://wiki.archlinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)

### 确认网络

```
ip a #查看网络连接信息
ping bilibili.com #确认网络正常
```

#### iwctl工具连接wifi

```
iwctl
```

```
station wlan0 connect <wifiname> 
```

```
exit
```

### 同步时间

```
timedatectl set-ntp true 
```

这条命令让arch连接到互联网上的公共时间服务器

### 重要概念讲解

接下来要进行硬盘分区，但是在分区之前需要讲解几个重要概念。

#### Linux目录结构

Linux的目录是由 / 左斜杠开头的树状结构，/是一切的开始，所以被称为根目录（root目录）。例如/home就是根目录下的home目录，/home/shorin就是根目录下的home目录里面的shorin目录。

#### 挂载

意思是把分区对应到某个目录。

##### 挂载点

假设把分区1挂载到/home目录，那就称分区1的挂载点（mount point）为/home。

#### 文件系统

[archwiki file system](https://wiki.archlinux.org/title/File_systems)

文件系统决定了文件的存放和检索方式，根分区文件系统常用的有btrfs、ext4、xfs，不同的文件系统有不同的功能和特性。本文使用btrfs文件系统，最大的特点是快照（相当于存档和回档）

#### Bootloader引导程序

[archwiki_arch_boot_process](https://wiki.archlinux.org/title/Arch_boot_process#Boot_loader)

引导程序，用来引导系统启动。grub最为常用。arch用户也有很多使用systemd-boot。

#### EFI系统分区（ESP） 

[efi system partition](https://wiki.archlinux.org/title/EFI_system_partition)

用于存放.efi文件，这是启动系统的“第一把钥匙”。esp的文件系统必须是FAT。

#### ESP挂载点

 常用挂载点为/boot、/boot/efi和/efi。

/boot是最典型的挂载点，但要注意，/boot还存放着内核文件，所以作esp挂载点的话需要分配较大空间。使用systemd-boot必须把esp挂载到/boot。

如果使用grub或者rEFind，则可以挂载到任意位置，但通常是/boot/efi或者/efi，因为/boot/efi会复杂化挂载过程，所以推荐挂载点为/efi。

影响esp挂载点选择的另一大因素是btrfs的快照功能。esp的文件系统必须是FAT，如果/boot是esp的挂载点，那就无法创建/boot的快照。假设创建快照时的内核版本是6.16，然后把内核更新到了6.17，然后用快照进行回档。此时你的系统文件会被恢复到6.16，但是/boot里的内核文件却仍然是6.17，版本不一致导致系统无法正常启动。所以如果要使用btrfs快照，/boot必须是btrfs文件系统。这种情况下esp的推荐挂载点为/efi。

另外，因为systemd-boot要求挂载点必须是/boot，所以这种情况下无法使用systemd-boot。使用grub的话也会产生问题，grub无法在btrfs写入grubenv（记忆启动项等功能相关）。最简单的解决办法是把grub也装进esp。此时要注意，grub在esp内无法被btrfs快照，假设你创建快照时的内核只有linux，然后你安装了linux-zen并更新了grub的配置文件，此时快照回滚不会修改grub配置文件，grub中的linux-zen因此成为了“幽灵启动项”。手动更新一次grub的配置文件即可解决这个问题。或者也可以选择放弃grub的便利功能，把grub安装到btrfs进行快照。本文采用grub装进esp的方案。

顺便一提，因为这种情况下esp只存放.efi文件和grub的文件，这些文件加起来只有17MB左右，所以esp需要的硬盘空间非常小，但是我依旧选择给esp分512MB，奢侈！

### 硬盘分区

```
lsblk -pf  #查看当前分区情况
fdisk -l /dev/想要查询详细情况的硬盘  #小写字母l，查看详细分区信息
```

```
cfdisk /dev/nvme0n1 #选择自己要使用的硬盘进行分区
```

如果是新硬盘的话会弹出选项，选GPT。

创建512MB的分区，类型（type）选择efi system。

其余全部分到一个分区里，类型linux filesystem。


#### 格式化分区

```
lsblk -pf #查看分区情况
fdisk -l /dev/想要查询详细情况的硬盘  #小写字母l，查看详细分区信息
```

- 格式化efi启动分区

```
mkfs.fat -F 32 /dev/nvme0n1p1（EFI分区名）
```

- 格式化btrfs根分区

```
mkfs.btrfs /dev/nvme0n1p2（根分区名）

#加上-f参数可以强制格式化
```

#### 创建btrfs子卷

子卷是btrfs的一个特性，跟快照（相当于存档和回档）有关。通常至少要创建root子卷（存放系统文件）和home子卷（存放用户文件），也就是@和@home。由于这两者是平级关系，所以创建@快照时不会包含@home。这样就可以只恢复系统文件，不影响用户数据。知道原理之后就可以按照自己的需求创建额外的子卷啦。

- 挂载

```
mount -t btrfs -o compress=zstd /dev/nvme0n1p2（根分区名） /mnt
```

```
mount 挂载命令
-t 指定文件系统
-o 指定额外的挂载参数
conpress=zstd 指定透明压缩，zstd是压缩算法
```

/mnt是根目录下的子目录，用于手动临时挂载外部设备。我们之前从u盘加载的其实也是一个的archlinux系统，称为live环境。这里的/mnt就是u盘系统（live环境）的/mnt目录。这条命令把/dev/nvme0n1p2分区挂载到了/mnt目录，而/dev/nvme0n1p2是我们将要安装的系统的根分区，这意味着/mnt成为了我们将要安装的系统的根目录。

compress是btrfs的另一个特性，透明压缩。可以通过算法在数据写入磁盘前先对数据进行压缩，用以节省磁盘空间，延长磁盘寿命，代价是一点点cpu占用，但极小，对现代硬件来说几乎可以忽略不计。zstd是最平衡的压缩算法，可以像这样zstd:3指定压缩等级，最高15，通常3就可以了。

- 创建子卷

```
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@swap #不需要睡眠功能的话跳过这个
```

- 可选：确认

```
btrfs subvolume list -p /mnt
```

- 取消挂载

```
umount /mnt
```

此时取消了/dev/nvme0n1p2和/mnt目录的对应关系。

### 正式挂载

1. 挂载root子卷

   ```
   mount -t btrfs -o subvol=/@,compress=zstd /dev/nvme0n1p2 /mnt
   ```

   和刚刚的挂载是一样的操作，不过这次是把/dev/nvme0n1p2上的btrfs文件系统里的@子卷挂载到了/mnt。

2. 挂载home子卷

   ```
   mount --mkdir -t btrfs -o subvol=/@home,compress=zstd /dev/nvme0n1p2 /mnt/home
   ```

   由于/mnt下没有/mnt/home这个目录，所以要加上`--mkdir`命令创建/mnt/home用来挂载。把@home子卷挂载到了/mnt/home。

3. 可选：挂载swap子卷（不需要睡眠功能的话跳过这一步）

   ```
   mount --mkdir -t btrfs -o subvol=/@swap,compress=zstd /dev/nvme0n1p2 /mnt/swap
   ```

4. 挂载efi分区（esp）

   ```
   mount --mkdir /dev/nvme0n1p1 /mnt/efi
   ```

   记得把/dev/nvme0n1p1替换为自己对应的efi分区设备名。

5. 复查挂载情况

   ```
   df -h
   ```

这时候可以尝试运行ls命令看看/mnt目录下的东西。会发现原本空的/mnt目录下多出来了home、boot这些文件夹

```
ls /mnt
```

### reflector自动设置镜像源

```
reflector -a 24 -c cn -f 10 --sort score --save /etc/pacman.d/mirrorlist --v

-a（age） 24 指定最近24小时更新过的源
-c（country） cn 指定国家为中国（可以增加邻国）
-f（fastest） 10 筛选出下载速度最快的10个
--sort score 按照下载速度和同步时间综合评分并排序，比单纯按照下载速度排序更可靠
--save /etc/pacman.d/mirrorlist 将结果保存到/etc/pacman.d/mirrorlist
--v（verbose） 过程可视化
```

### 更新密钥

```
pacman -Sy archlinux-keyring

pacman是包管理器，管理软件的安装、卸载之类的
-S代表安装
-Sy代表同步数据库然后安装
```

### 有趣的事

如果你有好奇心，可以安装终端文档管理器查看当前live环境的文件

```
pacman -S yazi
```

pacman是arch的包管理器，调用pacman在当前根目录下安装软件，-S代表安装，[yazi](https://yazi-rs.github.io/)是好用的终端文档管理器，另外比较常用的还有[ranger](https://github.com/ranger/ranger)。

开启yazi：

```
yazi
```

左中右三块区域，左边是上级目录，中间是当前目录，右边是下级目录。上下左右键切换（或者使用vim key，jkhl对应上下左右）。可以看看/mnt目录，里面是空的，但是一会安装完系统就不是了。

q键退出yazi。

### 安装系统

```
pacstrap -K /mnt base base-devel linux linux-firmware btrfs-progs

-K 复制密钥
base-devel是编译其他软件的时候用的
linux是内核，可以更换
linux-firmware是固件
btrfs-progs是btrfs文件系统的管理工具
```

pacstrap命令是把软件安装到指定的根目录下。

如果你使用的是marvell的无线网卡，这里要额外安装linux-firmware-marvell，否则进系统找不到网卡。

### 安装必要的功能性软件

```
pacstrap /mnt networkmanager vim sudo amd-ucode

networkmanager 是联网用的，和kde和gnome深度集成，也可以换成别的
vim 是文本编辑器，也可以换成别的，比如nano
sudo 和权限管理有关
amd-ucode 是微码，用来修复和优化cpu，intel用户安装intel-ucode
```

可以再次运行yazi看到刚才在/mnt下安装的东西。

### swap交换空间

参考链接：

[Swap - ArchWiki](https://wiki.archlinux.org/title/Swap)

[Swap - Manjaro](https://wiki.manjaro.org/index.php/Swap)

swap与虚拟内存和睡眠有关。睡眠指的是把系统当前状态写入硬盘，然后电脑完全断电，下一次开机恢复到睡眠前的状态。如果你不需要睡眠功能的话跳过这一步。

有swap分区或者swap文件两种方式，前者配置更简单，后者配置稍复杂，但是更加灵活。这里采用交换文件的方式。

```
SWAP大小参考
       内存  		      不需要睡眠          需要睡眠   不建议超过
       1GB              1GB                 2GB        2GB
       2GB              2GB                 3GB        4GB
       3GB              3GB                 5GB        6GB
       4GB              4GB                 6GB        8GB
       5GB              2GB                 7GB       10GB
       6GB              2GB                 8GB       12GB
       8GB              3GB                 11GB       16GB
      12GB              3GB                 15GB        24GB
      16GB              4GB                 20GB       32GB
      24GB              5GB                 29GB       48GB
      32GB              6GB                 38GB       64GB
      64GB              8GB                 72GB       128GB
     128GB             11GB                 139GB       256GB
     256GB             16GB                 272GB       512GB
     512GB             23GB                 535GB       1TB
       1TB             32GB                1056GB       2TB
       2TB             46GB                2094GB       4TB
       4TB             64GB                4160GB       8TB
       8TB             91GB                8283GB       16TB
```

1. 创建swap文件

```
btrfs filesystem mkswapfile --size 64g --uuid clear /mnt/swap/swapfile
```

2. 启动swap

```
swapon /mnt/swap/swapfile
```

### 生成fstab文件

这可以让系统启动时自动完成挂载

```
genfstab -U /mnt > /mnt/etc/fstab

genfstab（生成文件系统表）
-U 用uuid指定分区
 > 大于号代表输出结果覆盖写入到有右边的文件里，>>两个大于号代表追加写入
```

### 为双系统做准备

需要挂载windows的efi分区。在genfstab之后才进行是因为没有必要自动挂载win的efi分区。

```
mount --mkdir /dev/nvme1n1p1 /mnt/winboot 
```

记得/dev/nvme1n1p1替换为自己windows efi分区对应的设备名。

### change root

进入刚刚安装的系统

```
arch-chroot /mnt
```

此时根目录从live环境变成了/mnt

### 设置时间和时区

```
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

ln 是link的缩写，-s代表跨文件系统的软链接，-f代表强制执行，所以这条命令的意思是在/etc/目录下创建/usr/.../Shanghai这个文件的链接，取名为localtime。zoneinfo里面包含了所有可用时区的文件，localtime是系统确认时间的依据。

```
hwclock --systohc #系统时钟写入主板硬件时钟
```

### 本地化设置

```
vim /etc/locale.gen

左斜杠键进行搜索，取消en_US.UTF-8 UTF-8和zh_CN.UTF-8的注释
```

```
locale-gen
```

```
vim /etc/locale.conf

写入 LANG=en_US.UTF-8
```

/etc/locale.conf这个文件关系到系统的语言。如果一个桌面环境没有给你调节系统语言的设置，那就可以通过编辑这个文件重启后修改系统语言。这里先设置系统语言为英文，否则后面会乱码。

### 设置主机名

```
vim /etc/hostname
```

随意取一个自己喜欢的主机名

### 设置root密码

```
passwd 
```

### 安装引导程序

这里根据esp挂载点的不同，grub的安装也会有所不同，本文演示的是/efi为esp，grub装进esp的方案。

```
pacman -S grub efibootmgr os-prober

grub是最常用的工具，其他还有systemd-boot，有需要自行查找
efibootmgr 管理uefi启动项
os-prober 用来搜索win11
```

```
grub-install --target=x86_64-efi --efi-directory=/efi --boot-directory=/efi --bootloader-id=ARCH 

--target 指定架构
--efi-directory 指定efi文件的目录（esp）
--boot-directory 指定grub文件的目录（默认是/boot/grub，本文把grub装进esp）
--bootloader-id 任意取一个启动项名字
```

如果你有兴趣看看这是个啥的话可以安装yazi，刚刚是在live环境装的，chroot之后是另外的系统，所以要重新装。

```
pacman -S yazi
```

输入`yazi`命令就可以打开终端文档管理器了。.efi文件就存放在```/efi/EFI/你取的启动项名字/```这个目录里面，grub也在/efi里，/boot里有内核文件和initramfs。其他的东西你感兴趣的话也可以自己看一看。

按q键退出yazi。clear命令或者按ctrl+L可以清屏。

- 编辑grub的源文件

```
vim /etc/default/grub
```

这是生成grub的配置文件时需要用到的东西。

  1. GRUB_DEFAULT=0改成saved，再取消GRUB_SAVEDEFAULT=true的注释。这一步是记住开机的选择。

  2. GRUB_CMDLINE_LINUX_DEFAULT里面去掉quiet以显示开机日志，loglevel设置日志等级为5。再添加`nowatchdog modprobe.blacklist=sp5100_tco`，禁用watchdog。intelcpu用户把sp5100_tco换成iTCO_wdt。

     loglevel共7级，5级是一个信息量的平衡点。watchdog的目的简单来说是在系统死机的时候自动重启系统。这在服务器或者嵌入式上有用，但是对个人用户来说没有意义，禁用以节省系统资源、提高开机和关机速度

3. 取消最后一行GRUB_DISABLE_OS_PROBER=false的注释。这一步让grub使用os-prober生成其他系统的启动项

- 生成grub的配置文件

```
grub-mkconfig -o /efi/grub/grub.cfg
```

### 完成安装

```
exit 退出changeroot
reboot 重启，会自动取消所有的挂载
```

如果u盘没拔掉的话记得拔掉

### 重启后进入系统登录root账号

可能需要选择一下启动项

### 启动网络

- 开启networkmanager服务，注意大小写

```
systemctl enable --now NetworkManager 

enbale代表开机自启
--now代表现在启动
```

#### 连接wifi

- 启动nmtui

```
nmtui开启工具
选择activate a connection
选择自己的wifi，回车，，输入密码，回车，esc退出软件
clear清屏，或者ctrl+L清屏
```

- 确认网络连接

```
ip a
ping bilibili.com
```

### 放松一下吧

```
pacman -S fastfetch lolcat cmatrix
```

使用示例： fastfetch | lolcat，竖线代表把左边程序的输出结果输入到右边的程序里。

cmatrix是代码雨，输入cmatrix回车运行。

接下来看[安装桌面环境前的准备](