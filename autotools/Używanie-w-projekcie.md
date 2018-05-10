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