# Instalacja

```sudo apt-get install autotools-dev autoconf```

# Używanie w projekcie

Źródła programu trzymane są w folderze ```src/```

1. Utworzyć konfigurację

    ```sh
    autoscan
    mv configure.scan configure.ac
    ```

    Dodać do pliku ```configure.ac```:
    ```diff
    AC_INIT([FULL-PACKAGE-NAME], [VERSION], [BUG-REPORT-ADDRESS])
    ++AM_INIT_AUTOMAKE
    ```

2. Utworzyć makefile

    - Makefile.am
      ```
      SUBDIRS = src
      ```

    - src/Makefile.am
      ```
      bin_PROGRAMS = math
      math_SOURCES = myconfig.h main.c function.h function.c
      ```

3. Wykonać
    ```
    autoheader
    touch NEWS README AUTHORS ChangeLog
    aclocal
    automake --add-missing
    autoconf
    ./configure
    make
    make distcheck
    ```

    lub prościej
    ```
    touch NEWS README AUTHORS ChangeLog
    autoreconf -i
    ./configure
    make
    make distcheck
    ```

## Definiowanie parametrów do konfiguracji

```./configure``` możemy wywoływać z różnymi parametrami, które skonfigurują nam odpowiednio funkcje w naszym programie. W tym celu w pliku ```configure.ac``` musimy zdefiniować sekcję
```diff
++AC_ARG_ENABLE([dev],
++    AS_HELP_STRING([--enable-dev], [Enable developer system config]),
++    AC_DEFINE([_DEV_], [1], [Use developer system config])
++)
```
gdzie:
- **dev** - definicja parametru "--enable-dev"
- **\_DEV_** - definicja stałej

Dodanie powyższej sekcji i wywołanie ```./configure``` z parametrem spowoduje:
- ```./configure --help``` zostaną wyświetlone informacje z AS_HELP_STRING
- ```./configure --enable-dev``` zostanie wykonana akcja z AC_DEFINE, czyli zostanie ustawiona stała \_DEV_ o wartości 1


## Co i skąd się bierze

- autoscan -> configure.scan (zmienić nazwę na configure.ac)
- autoheader -> config.h.in
- aclocal -> aclocal.m4
- autoconf: configure.ac aclocal.m4 -> configure
- automake: Makefile.am -> Makefile.in
- ./configure: Makefile.in -> Makefile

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

# Linki
- http://www.ece.drexel.edu/walsh/Mengkeautotools.pdf
- http://staff.uz.zgora.pl/agramack/files/Linux/ANSI_C_Linux_Lab_Configure.pdf
- http://h-wrt.com/en/mini-how-to/autotoolsSimpleProject
- https://openwrt.org/docs/guide-developer/crosscompile