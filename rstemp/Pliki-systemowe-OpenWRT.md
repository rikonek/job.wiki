## Pliki systemowe OpenWRT

Pliki można pobrać ze strony https://downloads.openwrt.org/releases/17.01.4/targets/omap/generic

### Kompilacja ze źródeł

Zainstalować w systemie pakiety ze strony https://openwrt.org/docs/guide-developer/build-system/install-buildsystem

Jeżeli wymagane będzie GCC 6 to zainstalować według sekcji [[GCC 6]]

Pobrać i skonfigurować źródła OpenWRT:

```
git clone https://git.openwrt.org/openwrt/openwrt.git
cd openwrt
git fetch --tags
git checkout v17.01.4
make package/symlinks
make menuconfig
```

Ustawić:
  * Target System
    * TI OMAP3/4/AM33xx
  * Kernel Modules -> W1 support
    * <*> kmod-w1
    * <*> kmod-w1-gpio-custom
    * <*> kmod-w1-master-gpio
    * <*> kmod-w1-slave-therm

```
make kernel_menuconfig
```

Ustawić:
  * Device Drivers
    * <*> Dallas's 1-wire support

W przypadku wykorzystywania 1-wire należy zrobić patch z sekcji [[beagleboneblack:openwrt:1wire#patch_1-wire_dla_openwrt|Patch 1-wire dla OpenWRT]]

```
make download
make V=99 -j3 (poziom błędów, ilość wątków)
```

Całość zostanie skompilowana do folderu "bin/"

Przywrócenie domyślnej konfiguracji
```
make defconfig
```



### Aktualizacja źródeł

```
git pull
make package/symlinks
```

Opcjonalnie (nie używałem tego)
```
./scripts/feeds update -a
./scripts/feeds update packages luci
./scripts/feeds install -a -p luci
```
