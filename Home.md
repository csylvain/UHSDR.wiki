# Welcome to the mchf-github wiki! #
This wiki will serve as an community edited clearing house of information on the mcHF radio. Internal wiki pages are listed in the side box to the right.  There are currently several good sources of information on the mcHF.  The first is of course Chris's [webpage](http://www.m0nka.co.uk).  There is also a [yahoo group](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/info) where most of the development discussion occurs.  The [files](https://uk.groups.yahoo.com/neo/groups/M0NKA-mcHF/files) section of the yahoo group contains a wealth of community supplied documentation and modifications.

# Building the mcHF #

## Suggested tools, equipment and techniques ##

Builders of the mcHF should have access to a quality soldering iron.  Good temperature control of the soldering station is essential to working with the small SMT based components which comprise the mcHF radio.  A good pair of ESD safe tweezers should also be available along with a jewelers loupe or desk mounted magnifier.

Soldering the main CPU and other multipin small form factor components can be accomplished using drag soldering techniques.  Chris has a great [video](https://www.youtube.com/watch?v=IlJGA8yfrwE) he put together specifically on soldering the STM32F407 to the mcHF.  Andreas DF8OE also has a [video](https://www.youtube.com/watch?v=6wA8F7sm8VI) - he shows a different method of soldering. The eevblog has an entire [series](https://www.youtube.com/watch?v=J5Sb21qbpEQ) on SMT soldering techniques with the drag solder technique covered in episode [#186](https://www.youtube.com/watch?v=b9FC9fAlfQE).

## Ordering the parts and compiling a bill of materials (BOM) ##

The mcHF is composed of two main boards, the RF board and the UI board.  Both are available for sale from Chris (M0NKA) from his [webpage](http://m0nka.co.uk).  He also has complete kits for order so you can avoid having to source all the components yourself and save on shipping.  

The original bill of materials (BOM) references parts from the electronics supplier [Farnell](http://www.farnell.com/), primarily supplying to the European part of the world.  Builders in the US can use Farnell part numbers with the electronics supplier [Newark](http://www.newark.com/).  Clint (KA7OEI) has also provided a BOM giving part numbers from [Mouser](http://www.mouser.com/), another major US electronics part supplier.

## Soldering and Assembly ##

## [Adjustment and Configuration](https://github.com/df8oe/mchf-github/wiki/Adjustment-and-Configuration-Manual) ##


## [Recommended Modifcations](https://github.com/df8oe/mchf-github/wiki/Recommended-Modifications) ##

# Operating with the mcHF #

## Updating the firmware ##
Most of the bits that make the mcHF a radio are performed in software using DSP techniques.  As such, keeping the firmware up to date is critical to getting the most from your radio.  The latest code will be found in the git repository started by DF8OE housing this wiki.  There are several branches of code for the mcHF under active development.  Newcomers and first time builders of the radio should use the [Master](https://github.com/df8oe/mchf-github/tree/master) branch first.  The newest features will be seen first in the [Testing](https://github.com/df8oe/mchf-github/tree/testing) branch.  Once the Testing branch has survived testing by the community, those features and code revisions will move to the Master branch.  Individual developer [Devel](https://github.com/df8oe/mchf-github/tree/devel-DF8OE) branches will contain code under very active development and may not even compile properly on every system.  Those familar with open source projects will be familiar with the mcHF development model.

Currently there are two methods of getting the firmware onto the radio

1. [Firmware Upgrade (old version via pc and mchf-manager)](http://www.m0nka.co.uk/?page_id=519)

2. [Bootloader Install](http://www.m0nka.co.uk/?page_id=514)


## [USB CAT and Audio support](https://github.com/df8oe/mchf-github/wiki/USB-CAT-and-AUDIO-Mode) ##


# Contributing #

The heart of any open source project is the contributions by individuals.  Source code for the project is using git currently.  There is a good explanation of github workflow [here](http://nvie.com/posts/a-successful-git-branching-model/) that is worth a read before branching and hacking on the code.  

## [Setting up a Firmware build enviroment](https://github.com/df8oe/mchf-github/wiki/Setting-up-Firmware-Development-Software) ##