# Welcome to the mchf-github wiki! #
This wiki will serve as an community edited clearing house of information on the mcHF radio. Internal wiki pages are listed in the side box to the right.

# Building the mcHF #
## Suggested tools and equipment ##
## Ordering the parts and compiling a bill of materials (BOM) ##
## Soldering and Assembly ##
## Testing and alignment ##
## Performance enhancements and suggested modifications ##

# Operating with the mcHF #
## Updating the firmware ##
Most of the bits that make the mcHF a radio are performed in software using DSP techniques.  As such, keeping the firmware up to date is critical to getting the most from your radio.  The latest code will be found in the git repository started by DF8OE housing this wiki.  There are several branches of code for the mcHF under active development.  Newcomers and first time builders of the radio should use the [Master](https://github.com/df8oe/mchf-github/tree/master) branch first.  The newest features will be seen first in the [Testing](https://github.com/df8oe/mchf-github/tree/testing) branch.  Once the Testing branch has survived testing by the community, those features and code revisions will move to the Master branch.  Individual developer [Devel](https://github.com/df8oe/mchf-github/tree/devel-DF8OE) branches will contain code under very active development and may not even compile properly on every system.  Those familar with open source projects will be familiar with the mcHF development model.

Currently there are two methods of getting the firmware onto the radio

1. [Firmware Upgrade (old version via pc and mchf-manager)](http://www.m0nka.co.uk/?page_id=519)

2. [Bootloader Install](http://www.m0nka.co.uk/?page_id=514)

A good explanation of github workflow: [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)