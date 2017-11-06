Document for installing bootloader is available at [viewing location](https://github.com/df8oe/mchf-github/blob/active-devel/mchf-eclipse/useful_manuals/bootloader_install.pdf) and can be downloaded from
[Download location](https://github.com/df8oe/mchf-github/raw/active-devel/mchf-eclipse/useful_manuals/bootloader_install.pdf)

If you are running Linux you need package "dfu-util" from the repository of your distribution. For programming the bootloader simply enter enter

`dfu-util -d -R -a 0 0483:df11 -D /this/is/path/to/bl-mchf.dfu`

in console.