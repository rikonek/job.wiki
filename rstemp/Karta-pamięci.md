# Partycje

Sprawdzić gdzie zamontowana jest karta pamięci
```
sudo fdisk -l
sudo cfdisk /dev/sdd
```

Utworzyć partycje:
  * Type: c - W95 FAT32 (LBA); Size: 100M; Bootable
  * Type: 83 - LINUX

Utworzyć system plików dla każdej partycji
```
sudo mkfs.vfat -n boot /dev/sdd1
sudo mkfs.ext4 /dev/sdd2
```

Zmiana nazwy dysku
```
sudo e2label /dev/sdd2 "root"
```



# Pliki na karcie pamięci

Na pierwszą partycję wgrać pliki:
  * MLO
  * u-boot.img
  * am335x-boneblack.dtb
  * zImage
  * uEnv.txt

Na drugą partycję wgrać pliki systemowe z paczki rootfs i rozpakować.



## uEnv.txt

uEnv.txt is used on new uboot versions. Older u-boot versions use a boot.scr file.

Very important is the uEnv.txt. It describes the u-boot boot environment for the device. It contains the kernel cmdline, root partition device and filesystem. The console ttyO0 is the debug serial console attached to the device. With this console you can see very early debug information from u-boot and the kernel. 

```
kernel_file=zImage
fdtfile=am335x-boneblack.dtb

loadzimage=load mmc ${mmcdev}:${mmcpart} ${loadaddr} ${kernel_file}
loadfdt=load mmc ${mmcdev}:${mmcpart} ${fdtaddr} ${fdtfile}

console=ttyO0,115200n8
mmcroot=/dev/mmcblk0p2 ro
mmcrootfstype=ext4 rootwait

mmcargs=setenv bootargs console=${console} root=${mmcroot} rootfstype=${mmcrootfstype} ${optargs}

uenvcmd=run loadzimage; run loadfdt; run mmcargs; bootz ${loadaddr} - ${fdtaddr}

optargs="debug init=/etc/preinit"
```
