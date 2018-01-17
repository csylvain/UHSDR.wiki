# Welcome to the UHSDR Project Wiki!

This wiki will serve as a community edited clearing house of information regarding firmware on all UHSDR (Universal Ham Software Defined Radio) supported radios such as the mcHF TRX, MiniTRX and OVI40 TRX. The UHSDR software was originally started as mcHF firmware, so a lot of information is dedicated to the mcHF. Most of this applies to other supported radios (since they share the same firmware, with differences). 

Internal wiki pages are listed in the side box to the right.  

Binary builds for this repository are available [here](http://df8oe.github.io/UHSDR/) .

For the impatient we have the [Quick Operating Guide](../wiki/Quick-Operating-Guide)

## Building your UHSDR TRX

### mcHF
If you want to start building your ham SDR, the mcHF is a mature design with (partially built) KITS and PCB available for sale from the original designer and a recommended choice.   

### OVI40
The [OVI40 SDR](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/#start) has been designed by the OV I40 development team. Discussion forum [here](https://www.amateurfunk-sulingen.de/forum/), ordering [here](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/ovi40-order-page#start), wiki [here](https://www.amateurfunk-sulingen.de/wiki/).
 
## The mcHF
There are currently several good sources of information on the mcHF.  The first is of course Chris's [webpage](http://www.m0nka.co.uk).  There is also a [yahoo group](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/info) where most of the development discussion occurs.  The [files](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/files) section of the yahoo group contains a wealth of community supplied documentation and modifications.

Building your own mcHF is a lot of fun (and stress) and can be done by any motiviated ham. Yes, it is mostly SMD, but soldering SMD is no more complicated than soldering wires, tools for SMD soldering are not expensive (a good soldering iron is enough). Yes it is about 400 items and 1 of these has 100 pins, but if you buy a prepopulated kit from  Chris M0NKA, this goes down to a few dozen rather simple items to solder.

[Learn more](../wiki/Building-Your-Very-Own-mcHF)

### [Adjustment and Configuration](../wiki/Adjustment-and-Configuration-Manual)
Before using the TRX it is strongly recommended to run the appropriate adjustment procedures in order to have calibrated output, proper signals, etc. Don't skip over this [section](../wiki/Adjustment-and-Configuration-Manual).

### [Recommended Modifications](../wiki/Recommended-Modifications)

# Using the UHSDR Firmware
The following part provides you with information how to operate and maintain a UHSDR TRX. See this as an attempt to move away from the very nice mcHF manual made by Clint, KA7OEI, which you can find [here](https://github.com/df8oe/UHSDR/blob/active-devel/mchf-eclipse/useful_manuals/oldguides/mcHF_Operators_Manual_firmware_ver_0_0_219_26.pdf). The document from Clint is based on a very old mcHF firmware version (0.0.219.26) and is partially outdated by our continuous work on the firmware. Still the document is worth reading, as is the [quick manual](https://github.com/df8oe/UHSDR/blob/active-devel/mchf-eclipse/useful_manuals/oldguides/mcHF_quick_manual_firmware_ver_0_0_219_26.pdf) but you should have a look at the following links first. 

## [Operating Manual](../wiki/Operating-Manual)
Explains which button / touch actions does what. *Strongly recommended* read!  
The all menu items are explained in the [Operating Manual Menu](../wiki/Operating-Manual---Menu)!

## [USB CAT and Audio Support](../wiki/USB-CAT-and-AUDIO-Mode)
The UHSDR firmware provides CAT control and also audio (demodulated audio or even 48khz IQ) via USB. This page tells you how to use it.

## [Updating the Firmware](../wiki/Firmware-Upgrades)
Most of the bits that make a UHSDR hardware a radio are performed in software using DSP techniques. As such, keeping the firmware up to date is critical to getting the most from your radio. The latest code will be found in the git repository started by DF8OE, which also hosts this wiki. There is a single branch of code for the UHSDR under active development but different kind of releases:  

*  Stable Releases: Newcomers and first time builders of the radio should use stable releases first. If the second part of the release version is an even number, it is a stable release.
*  Development Releases: The newest features will be seen first in the active-devel branch. From time to time releases are made, either for preparation of new stable releases or in order to test new features with support of the community. If the second part of the release version is an odd number, it is a development release.
*  Daily Builds: Bleeding edge code, this is where the contributors code is integrated. 
*  Other Branches/Repositories: Individual developers may contain code under very active development and may not even compile properly on every system. Those familar with open source projects will be familiar with the UHSDR development model. 

Prebuilt binaries including daily builds for the latest releases are available from (https://df8oe.github.com/UHSDR/). Older Releases are available using the "Releases" link in Github. Please make sure that the firmware your are trying to use, fits the hardware of your TRX.  Different variants will have different names. The UHSDR bootloader "knows" the right name of your firmware (from the filename) and will not load other firmware files. ATTENTION: If you rename a file to the expected name of the firmware, the bootloader will flash this file as firmware without further checks. 
 

[Learn more](../wiki/Firmware-Upgrades)


# Contributing

The heart of any open source project is the contributions by individuals.  Source code for the project is using git currently and can be found [here](https://github.com/df8oe/UHSDR).  There is a good explanation of github workflow [here](http://nvie.com/posts/a-successful-git-branching-model/) that is worth a read before branching and hacking on the code. And an online book written directly from the git creators you can find  [here](https://git-scm.com/book/en/v1/).

We have specific instructions for contributors collected in [guidelines for contributing](https://github.com/df8oe/mchf-github/blob/active-devel/CONTRIBUTING.md). 

## [Setting Up a Firmware Build Enviroment](https://github.com/df8oe/UHSDR/wiki/Topics:-UHSDR-SW-Development)

If you think, the UHSDR firmware is missing some cool feature, you could simply program it yourself. Start with setting up your development environment. It is easy and it can be done on Linux, Windows or even Mac OS X.