## grub主题

下载grub主题放到```/usr/share/grub/themes/```或者```/boot/grub/themes```或者```/efi/grub/themes```，然后编辑``/etc/default/grub``设置```GRUB_THEME="/path/to/theme.txt"```，修改```GRUB_GFXMODE=2560X1440,1920x1080,auto```设置分辨率，最后重新```grub-mkconfig```生成grub.cfg。

我喜欢的主题：

[CyberGRUB-2077](https://github.com/adnksharp/CyberGRUB-2077)

[Crossgrub](https://github.com/krypciak/crossgrub)

这个repo有一些别人收集的主题：

https://github.com/Jacksaur/Gorgeous-GRUB

## 下一节：[显卡切换](显卡切换)