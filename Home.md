I want to put here some hacks & investigations on the Akai force 👍 

I'll try to organize later with sections .. 

Akai force is based on the Radxa Rock2 Som : 

[Radxa Rock2 Som](https://wiki.radxa.com/Rock2/som)

The Core is a RK3288, and is also used by the Firefly dev board. 

This SOC seems to be used in Denon SCx DJ products, and on the Gigboard by Headrush . 
  

# Create Boostrap/Chroot Env
From this link [Create Boostrap/Chroot](https://wiki.t-firefly.com/ROC-RK3328-CC/linux_build_rootfilesystem.html)

wget -c http://cdimage.ubuntu.com/ubuntu-base/releases/16.04.1/release/ubuntu-base-16.04.1-base-arm64.tar.gz

> fallocate -l 1000M rootfs.img    #Increase Size for a bigger Image 

> sudo mkfs.ext4 -F -L ROOTFS rootfs.img
> mkdir mnt
> sudo mount rootfs.img mnt  #on the akf can be /media/yourSD/
> eg : mount /media/12345/rootfs.img  /media/12345/my_mount_point

> untar the distro image into your file.fs (rootfs.img upper) 
> sudo tar -xzvf ubuntu-base-16.04.1-base-arm64.tar.gz /media/12345/my_mount_point


# USB Gadget ( eg : midi gadget )

https://hackaday.io/project/19471-hackpi/details

https://developer.toradex.com/knowledge-base/usb-device-mode-linux

https://usermanual.wiki/Document/RockchipDeveloperGuideLinux44USBGadgetUACCN.1940954219/help


# OTG port 
https://www.programmerall.com/article/7026335194/


# DTS / DTB Manipulation 

https://forum.radxa.com/t/otg-on-rock-pi-e/4544



# To Enable DRM / KMS Debug  Log 👍 

/sys/module/drm/parameters/debug

debug:Enable debug output, where each bit enables a debug category.
1. > Bit 0 (0x01) will enable CORE messages (drm core code)
1. > Bit 1 (0x02) will enable DRIVER messages (drm controller code)
1. > Bit 2 (0x04) will enable KMS messages (modesetting code)
1. > Bit 3 (0x08) will enable PRIME messages (prime code)
1. > Bit 4 (0x10) will enable ATOMIC messages (atomic code)
1. > Bit 5 (0x20) will enable VBL messages (vblank code) (int)

echo 0x0c > /sys/module/drm/parameters/debug

Doc on KMS / DRM : 
[DRM/KMS](http://wiki.100ask.org/DRM_KMS_overview#Show_display_overall_status)


# To Enable Kernel debug via dmesg 

Open file /sys/kernel/debug/dynamic_debug/control, and look what you can echo.
As an example we can do this : 

* echo "file *inmusic* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *soc-pcm* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *bus* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *dapm* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *dai* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *codec* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *clock* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *midi* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *snd* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *dma* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *tas* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *card* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *mixer* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *i2c* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *i2s* +p" > /sys/kernel/debug/dynamic_debug/control
* echo "file *midi* +p" > /sys/kernel/debug/dynamic_debug/control
 
Then do dmesg, and you'll have more info than usual 

# Akai Drivers 

> I2S : /sys/bus/platform/drivers/rockchip-i2s/ff890000.i2s
* To unbind it ( echo ff890000.i2s > unbind ) : Audio interface disabled. 
* To rebind it ( echo ff890000.i2s > bind ) : Audio interface enable 
when rebinding audio interface you have to rebind codec. 

* when codec is not binded it appears : 
> card 1: ADA2 [ADA2], device 0: ADA2 PCM inmusic,ada2-audio-codec-0 [] 

* to rebind codec goto : /sys/bus/platform/drivers/jp07-codec
* sameway do ( echo sound-codec > unbind // echo sound-codec > bind ) 

* when codec is binded it appears : 
> card 1: ADA2 [ADA2], device 0: ADA2 PCM inmusic,ada2-audio-codec-0 [ADA2 PCM inmusic,ada2-audio-codec-0]



> USB devices : /sys/bus/platform/drivers/rk3x-i2c 

> ff140000.i2c :
usb 2-1: USB disconnect, device number 2
usb 2-1.5: USB disconnect, device number 3





