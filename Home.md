# Welcome to the McHF-Github Wiki! #
This wiki will serve as an community edited clearing house of information on the mcHF radio. Internal wiki pages are listed in the side box to the right.  There are currently several good sources of information on the mcHF.  The first is of course Chris's [webpage](http://www.m0nka.co.uk).  There is also a [yahoo group](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/info) where most of the development discussion occurs.  The [files](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/files) section of the yahoo group contains a wealth of community supplied documentation and modifications.

Binary builds for this repository are available [here](http://df8oe.github.io/mchf-github/) .

# Building the McHF #

Building your own mcHF is a lot of fun (and stress) and can be done by any motiviated ham. Yes, it is mostly SMD, but soldering SMD is no more complicated than soldering wires, tools for SMD soldering are not expensive (a good soldering iron is enough). Yes it is about 400 items and 1 of these has 100 pins, but if you buy a prepopulated kit from  Chris M0NKA, this goes down to a few dozen rather simple items to solder.

[Learn more](https://github.com/df8oe/mchf-github/wiki/Building-Your-Very-Own-mcHF)

## [Adjustment and Configuration](https://github.com/df8oe/mchf-github/wiki/Adjustment-and-Configuration-Manual) ##
Before using the mcHF it is strongly recommended to run the appropriate adjustment procedures in order to have calibrated output, proper signals, etc. Don't skip over this [section](https://github.com/df8oe/mchf-github/wiki/Adjustment-and-Configuration-Manual).

## [Recommended Modifications](https://github.com/df8oe/mchf-github/wiki/Recommended-Modifications) ##

# Using the McHF#
The following part provides you with information how to operate and maintain the mcHF. See this as an attempt to move away from the very nice manual made by Clint, KA7OEI, which you can find [here](https://github.com/df8oe/mchf-github/raw/active-devel/mchf-eclipse/useful_manuals/mcHF_Operators_Manual_firmware_ver_0_0_219_26.pdf). The document from Clint is based on a very old firmware version (0.0.219.26) and is partially outdated by our continuous work on the firmware. Still the document is worth reading, as is the [quick manual](https://github.com/df8oe/mchf-github/raw/active-devel/mchf-eclipse/useful_manuals/mcHF_quick_manual_firmware_ver_0_0_219_26.pdf) but you should have a look at the following links first. 

## [Operating Manual](https://github.com/df8oe/mchf-github/wiki/Operating-Manual) #
Explains which button / touch actions does what. *Strongly recommended* read!  

## [USB CAT and Audio Support](https://github.com/df8oe/mchf-github/wiki/USB-CAT-and-AUDIO-Mode) ##
The mcHF provides CAT control and also audio (demodulated audio or even 48khz IQ) via USB. This page tells you how to use it.

## [Updating the Firmware](https://github.com/df8oe/mchf-github/wiki/Firmware-Upgrades)
Most of the bits that make the mcHF a radio are performed in software using DSP techniques. As such, keeping the firmware up to date is critical to getting the most from your radio. The latest code will be found in the git repository started by DF8OE, which also hosts this wiki. There is a single branch of code for the mcHF under active development but different kind of releases. 

*  Stable Releases: Newcomers and first time builders of the radio should use stable releases first. If the second part of the release version is an even number, it is a stable release.
*  Development Releases: The newest features will be seen first in the active-devel branch. From time to time releases are made, either for preparation of new stable releases or in order to test new features with support of the community. If the second part of the release version is an odd number, it is a development release.
*  Daily Builds: Bleeding edge code, this is where the contributors code is integrated. 
*  Other Branches/Repositories: Individual developers may contain code under very active development and may not even compile properly on every system. Those familar with open source projects will be familiar with the mcHF development model. 

Prebuilt binaries including daily builds for the latest releases are available from https://df8oe.github.com/mchf-github/ . Older Releases are available using the "Releases" link in Github.

[Learn more](https://github.com/df8oe/mchf-github/wiki/Firmware-Upgrades)


# Contributing

The heart of any open source project is the contributions by individuals.  Source code for the project is using git currently.  There is a good explanation of github workflow [here](http://nvie.com/posts/a-successful-git-branching-model/) that is worth a read before branching and hacking on the code. And an online book written directly from the git creators you can find  [here](https://git-scm.com/book/en/v1/).

## [Setting Up a Firmware Build Enviroment](https://github.com/df8oe/mchf-github/wiki/Setting-up-Firmware-Development-Software)

If you think, the mcHF is missing some cool feature, you could simply program it yourself. Start with setting up your development environment. It is easy and it can be done on Linux, Windows or even Mac OS X.