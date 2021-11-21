I want to put here some hacks & investigations on the Akai force 👍 

I'll try to organize later with sections .. 

Akai force is based on the Radxa Rock2 Som : 

[Radxa Rock2 Som](https://wiki.radxa.com/Rock2/som)

The Core is a RK3288, and is also used by the Firefly dev board. 

This SOC seems to be used in Denon SCx DJ products, and on the Gigboard by Headrush . 
  


# To Enable DRM / KMS Debug  Log 👍 

/sys/module/drm/parameters/debug

debug:Enable debug output, where each bit enables a debug category.
* *     Bit 0 (0x01) will enable CORE messages (drm core code)
* *     Bit 1 (0x02) will enable DRIVER messages (drm controller code)
* *     Bit 2 (0x04) will enable KMS messages (modesetting code)
* *     Bit 3 (0x08) will enable PRIME messages (prime code)
* *     Bit 4 (0x10) will enable ATOMIC messages (atomic code)
* *     Bit 5 (0x20) will enable VBL messages (vblank code) (int)

echo 0x0c > /sys/module/drm/parameters/debug

