#### Development Process
###### Q: Is there a place that will tell us what is changed in each new firmware update?
A: Yes, there is a more or less short comment for each commit. You can find them here:
(https://github.com/df8oe/UHSDR/commits/active-devel)
Just click on a commit and you can see the comment which usually tells you what was changed by this commit.

#### User Interface
##### Q: Why is the Band shown twice in the UI?
A: The upper right "Bndxx" is the name of the vfo band memory (switched using Band-/+), the lower right is the band according to the currently used frequency.  You may store any frequency in any vfo band memory but generally it is recommended to keep used band and vfo band memory aligned to avoid confusion.

##### Q: After doing a band change through WSJTX (or any other CAT program), BAND +/- does not go to the correct band. Instead it acts as though the CAT band change had never occurred. Only power cycle brings the "normal" order back.

A: This is the expected behavior with default settings. You can achieve the same by dialing a different frequency by hand. The UHSDR has named band memory, which are switch through in the order of band wave length. Each band memory can be dialed to any frequency. The label BndXXm (right , below meters) will show you the active Band Memory Name. 
For CAT you can set in the configuration menu the "CAT in a sandbox" item to "On". This will prevent the band memory from being overwritten by CAT commands. You'll see "CAT" in the label field if the frequency has been change by a CAT command. Switching bands manually makes the transceiver  "forget" the CAT frequency change if this option is active.

There is also an option which controls if out-of-band-memory-range frequency storage is permitted (default off). This is independent from the CAT setting and will not permit permanent (i.e. when you turn the transceiver off) storage of changed frequencies. 

##### Q: Can I switch off scope or waterfall in the spectrum display?
A: Yes, you can. Setting the waterfall or scope speed to 0 will stop the permanent redraw of the spectrum display.

#### Bootloader and Firmware

###### Q: Can I use the UHSDR firmware with the M0NKA bootloader?
A: Yes, no issues known. However, you miss a lot of cool features such as update of bootloader (!) and firmware using the Mini-USB with standard software, no need to set P6 for bootloader updates. And the display-guided operation of the bootloader makes updating firmware a pleasure.

###### Q: Can I use UHSDR firmware on mcHF board revision xy?
A: Yes. There is no mcHF version where you cannot use UHSDR firmware. Because of there are some changes in hardware configurations (0R jumpers...) regarding LCD mode (SPI/parallel) or touchscreen handling maybe you first have to check correct jumper settings otherwise you will get malfunctions. You can find additional information in our [modification page](https://github.com/df8oe/UHSDR/wiki/Recommended-Modifications).

###### Q: What is the meaning of LEDs when booting?
A: Boot LED coding is as follows:
1. LEDs OFF -> bootloader active and starting firmware
2. LED RED (aka firmware just started)
3. LED RED + LED GREEN (running through main initialization)
4. LED GREEN (all init passed, starting radio application)

#### Firmware Functions

###### Q: Is there a VOX function?
A: No, and with the mcHF hardware alone you will never get one purely based on software extensions. The mcHF uses the analog input to sample the IQ signals during receive, so it has not way to sample the microphone signal. For the OVI40 hardware this is different, audio input and IQ input can be handled in parallel. And so it may eventually get a VOX function with the OVI40. For the mcHF the only solution is to use some "external"/"additional" circuit to detect voice on the microphone input.
