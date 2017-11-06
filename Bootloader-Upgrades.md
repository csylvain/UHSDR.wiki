**Bootloader Upgrades can only be done in DFU mode**. Bootloader upgrades are completely independent from firmware upgrades. One does not impact the other. You can upgrade bootloader using DFUse Demo Tool from STMicroelectronics (Windows) or dfu-util (Linux).

Before Upgrade you must enter DFU mode of MCU. If your bootloader is older than 3.2.0 (or no DF8OE bootloader) you first have to open mcHF and set jumper P6. If you have installed DF8OE bootloader 3.2.0 or newer this can simply be done without setting jumper P6!. 

1. connect mcHF via USB OTG plug with PC
2. press & hold BAND+ button (using DF8OE bootloader 3.2.0 or newer no need to set jumper P6)
3. now turn on mcHF by pressing and holding power button
4. after a few seconds you can release BAND+ button. **Power button must be hold during the whole process.**
5. now PC should recognize a new hardware (Windows). If this is the PC you already do have installed bootloader for the first time it knows the neccessary driver. You can now start with bootloader installation like in [Bootloader Installation](https://github.com/df8oe/UHSDR/wiki/Bootloader-Installation). If you do run Linux simply enter

   `dfu-util -d -R -a 0 0483:df11 -D /this/is/path/to/bl-mchf.dfu`

    in console. When upgrade procedure is finished release power button.

Now new bootloader is installed and ready to use.