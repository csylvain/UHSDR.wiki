#### User Interface
##### Q: Why is the Band shown twice in the UI?
A: The upper right "Bndxx" is the name of the vfo band memory (switched using Band-/+), the lower right is the band according to the currently used frequency.  You may store any frequency in any vfo band memory but generally it is recommended to keep used band and vfo band memory aligned to avoid confusion.

#### Bootloader and Firmware

###### Q: Can I use the UHSDR firmware with the M0NKA bootloader?
A: Yes, no issues known. However, you miss a lot of cool features such as update of bootloader (!) and firmware using the Mini-USB with standard software, no need to set P6 for bootloader updates. And the display-guided operation of the bootloader makes updating firmware a pleasure.

###### Q: Can I use UHSDR firmware on mcHF board revision xy?
A: Yes. There is no mcHF version where you cannot use UHSDR firmware. Because of there are some changes in hardware configurations (0R jumpers...) regarding LCD mode (SPI/parallel) or touchscreen handling maybe you first have to check correct jumper settings otherwise you will get malfunctions. You can find additional informations in our [modification page](https://github.com/df8oe/UHSDR/wiki/Recommended-Modifications).