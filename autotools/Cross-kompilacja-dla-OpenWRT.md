# Cross kompilacja dla OpenWRT

Zlokalizować binarki toolchain'a, np. ```staging_dir/toolchain-arm_cortex-a9+vfpv3_gcc-5.4.0_musl-1.1.16_eabi/bin```

Ustawić zmienne:
```sh
PATH=$PATH:(pełna ścieżka toolchain/bin)
export PATH
STAGING_DIR=(pełna ścieżka toolchain - bez folderu "bin")
export STAGING_DIR
```

W folderze programu który chcemy skompilować uruchamiamy konfigurację, pamiętając o odpowiednim ustawieniu:
- --build=(architektura na której kompilujemy)
- --host=(architektura na której będzie program docelowo uruchamiany)

```sh
./configure --build=x86_64-pc-linux-gnu --host=arm-openwrt-linux-muslgnueabi
```
Architekturę można odczytać poprzez
```sh
wget -O config.guess 'http://git.savannah.gnu.org/gitweb/?p=config.git;a=blob_plain;f=config.guess;hb=HEAD'
chmod +x config.guess
./config.guess
```

Sprawdzić czy w logach będzie widniało ```checking whether we are cross compiling... yes```

Uruchamiamy kompilację ```make```

Gdyby coś nie działało to należy ustawić przy kompilacji zmienne CC i LD ```make CC=arm-openwrt-linux-muslgnueabi-gcc LD=arm-openwrt-linux-muslgnueabi-ld```