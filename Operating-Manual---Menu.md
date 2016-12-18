# Menu Entries Explained

Can't see the menu entry you are looking for? Document it for your fellow mcHF users! This page is filled in an opportunistic mode (i.e. entries are only documented as needed).

The menu entry is documented but now in a different menu? Move it around. You could describe it better? Do it!

In general the entries will cover the newest version of the software, comments will make sure if there are important differences to older version.


## Standard Menu

|Name          | Value Range | Default |  Explanation | Comment|
|-----------------|-------------|---------|--------------|--------|
| A | Dummy    |  0 | 1 |  Entry | For you |

## Configuration Menu

|Name          | Value Range | Default |  Explanation | Comment|
---------------|-------------|---------|--------------|--------|
| TX Initial Muting Time| 0 - 250ms |  10 |  When switching from RX to TX the audio and HF output will be muted for roughly VALUE ms. This does not apply in CW mode. | From 1.5.4 shown as milliseconds (before was 1 == 10ms).  <br/> Default changed to 10ms, was 0.<br/> There are now several minimum times for muting defined in the firmware:<br/><br/> Input from Mic: 100ms<br/> Input from Line In: 50ms<br/> Digital USB Audio  (USB DIG): 20ms<br> Digital Inputs (CW, USB IQ): about 1.33ms.<br/><br/> If the user defined "TX Initial Muting Time" is set to more than zero, the maximum of both fixed input time and user defined time is used.|
| XVTR Offs/Mult | OFF, 1-10   |  OFF |  When connecting to an transverter, set this to 1 and set the XVERTER Offset to the LO Frequency of it. | The mcHF frequency is multiplied by this factor before the offset is added, so anything but 1 will result in each Hz in the mcHF being displayed as 2 to 10 Hz change on display.|
| XVTR Offset | 0 Hz - ~4GHz   |  0 |  When transverter mode is enabled this value is added to the mcHF frequency after being multiplied with the XVTR Offs/Mult. | Use Step+ to set a good step width, much less turns if it is set to 1Mhz |