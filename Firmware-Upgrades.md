# Firmware Upgrades

Most of the bits that make the mcHF a radio are performed in software using DSP techniques.  As such, keeping the firmware up to date is critical to getting the most from your radio.  The latest code will be found in the git repository started by DF8OE housing this wiki.  At serious states there releases of testing or stable versions are published. This is done when speed of development has decreased and a version is not changed much during some days. Of course the releases can contain issues - as this is natural behaviour of EVERY software or firmware... If you choose testing or stable releases, you can rest there for a while and send issue reports to this GitHub. If you want to test the newest features you can get daily snapshots which are build from every active-devel stage where functional changes have been made. Those familar with open source projects will be familiar with the mcHF development model.

Currently there are three methods of getting the firmware onto the radio

1. Upgrading via USB Key (described below). Requires DF8OE bootloader to be installed first. See below for instructions.
1. [Firmware Upgrade (old version via pc and mchf-manager)](http://www.m0nka.co.uk/?page_id=519). Requires M0NKA bootloader 0.0.14 to be installed first.
1. Uploading using ST-Link Debugger. This expert use, but once setup very easy to use. See [firmware development pages](https://github.com/df8oe/mchf-github/wiki/Setting-up-Firmware-Development-Software#flashing-using-the-st-link-v2-usb-interface) for more details. Requires one of the two bootloader to be installed first (which one does not matter).



## FAQ

1. Q: Is my hardware compatible with firmware relase x.y.z?

   A: If you have an unmodified 0.4 (or 0.3) the firmware should work. If you made the modifications as documented in this wiki, it should work. If you made other modifications, it may or may not work. For 0.5 hardware the answer is more complex, but in general yes. Please see [FAQ 0.5](https://github.com/df8oe/mchf-github/wiki/FAQ-0.5-Boards).

1. Q: Do I have to reenter my settings after a firmware upgrade?
   
   A: In general the answer is no. Currently only when going from  0.219.26.15 or older to any newer version, all settings have to be reentered (once). Remember to save the changed settings.



## Updating via USB Stick

You can now easily do firmware upgrades using a simple USB flash memory / pen drive / flash drive ("USB stick"). The advantages are:
* no need of a computer connection
* no need to use closed source OS specific software

## Preparing the mcHF for USB Key Updates
It is recommended to use the DF8OE bootloader version 2.x.x  or newer, which requires no hardware modification and uses the large USB A plug.

### Required Additional Hardware (only for bootloader version 1.0.0, not for 2.x.x)

You will need to buy or make a Female-Female adapter Mini-USB to USB to plug into the cable so the USB Key can be fitted. These are typically called "Mini-USB OTG Adapter". Make sure to get a Mini-USB, not a Micro-USB one (which are more common these days).

#### Hardware Modification of UI 0.4 and older (only for bootloader version 1.0.0, , not for 2.x)
As a first step you have to apply +5V to the small USB plug for this one is the one the USB stick must be connected to. 

Place a wire from +5V on UI board, in series a low-voltage-loss schottky diode and a polyfuse (or fuse) 0.5A to the +5V pin of the small USB connector. These two parts prevent externally applied 5V (via PC...) going into mcHF and prevents mcHF if +5V on USB connector is fed to GND. At last you place a capacitor (tantalum 47...220uF/6V) from uSB connector 5V to GND. Thats all you need to modify.

### Hardware Bootloader DF8OE Version 2.0.0 and newer
Just to make sure: Since DF8OE Bootloader Version 2.0.0 the USB stick must be plugged in big USB-A plug directly. No modifications to the original hardware of 0.4/0.5 boards required. Modifications for DF8OE Bootloader Version 1.0.0 to the small Mini-USB plug can be removed or left in place, your choice.

### Install the DF8OE Bootloader 
As a second step you must program the USB stick capable bootloader to mcHF. You can find the necessary bootloader.dfu file in every branch on this GitHub, its recommended to use the one from the latest release or from even easier, from [here](https://df8oe.github.io/mchf-github/). Procedure for flashing bootloader is the same as using old bootloader for mcHF-manager from Chris, M0NKA. [See this document](http://www.m0nka.co.uk/wp-content/uploads/2016/03/Bootloader-Install.pdf). After programming this bootloader the mcHF is ready for getting firmware updates via USB stick.

## USB Key Update Procedure

1. Get a compatible USB key. Best results I got with older sticks with max. 2GB size.
1. Format the stick using FAT file system (if not already so).
1. Firmware you want to upload must be named mchf.bin and must reside in root directory of the stick
1. Connect the stick via adapter cable to the SMALL USB connector if you use bootloader 1.0.0, see note above on the right cable. [Standard USB-USB cables have a male connector on the end. <vk3pe>] If you use bootloader 1.2.0 or newer you connect the stick to the big USB plug (USB_A) without the need of an adapter.
1. Press&hold BAND- Button (also known as BANDM or S4 on PCB).
1. Switch on mcHF with power button. Backlight lights and after 1...3 seconds green LED lights, too. Now (!!) you can release BAND- button. During green LED is ON mcHF saves contents of flash from STM32F4 to USB stick to file "mchfold.bin". Green LED stays light and after a few seconds red LED lights, too. At this stage file contents of "mchf.bin" is programmed to flash of STM32F4. Again after a few seconds backlight goes dark and both LEDs remain ON. This is behaviour if everything succeeded.
1. You can now: remove USB stick (mcHF restarts to normal operation) or push power button (mcHF powers down) or push BAND- button (mcHF restarts to normal operation).

A flashing backlight indicates ERROR state. Mostly causes are:
* incompatible USB stick (not uncommon, try older sticks, these tend to work better)
* missing 5V connection on USB plug (only bootloader 1.0.0)
* diode has too high voltage loss (> 0.4V). Voltage with connected USB-Key must be >4.6V (only bootloader 1.0.0)

**The USB stick bootloader does not support programming firmware via mcHF-manager and is NOT recognized by PC**!

Bootloader has some features the old bootloader doesn't have (e.g. "restarting mcHF" does not work with old bootloader - mcHF powers down when this function is called in firmware) and there are some bugfixes regarding stack handling which may improve stability of older firmware.