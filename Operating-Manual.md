### LCD touchscreen functions:

#### Firmware >= 08/19/2016 (>= 1.1.4):
* tapping right hand waterfall/scope bar < : selecting wf/scope magnifying down
* tapping right hand waterfall/scope bar > : selecting wf/scope magnifying up
* tapping left hand waterfall/scope bar: toggle waterfall / scope
* in big mode the bar is switched off for bigger viewing area ... but the toggling still works with tapping on that (now invisible) bar
* tapping at a frequency/peak shown in wf/spectrum (lower part of the wf/scope) will tune to the tapped frequency
* you can get a preview how it looks if mcHF selects new bands provided by future expansion PCBs if you touch "40" of S-Meter (rf-bands-mod) or "60" of S-Meter (vhf/uhf-bands-mod) on touchscreen when you are in hardware-menu (touching toggles pcb present or not "hard-coded"). 
* touchscreen tuning disabled when frequency lock set
* touchscreen steps 5kHz in AM and SAM mode
* tapping in an imaginable box where step size incl. Hz / kHz is inside toggles dynamically tuning (shown with blue background color in that box if switched on)
* tapping in signal meter area changes lower Signal meter (AUD, SWR, ALC) ... it is the same funktion as pressing longer on "snap" button (for those who did not make the touch screen mod)
* tapping in TUNE box resets last three digits to "000"
* tapping in Mode box toggles modes
* tapping in Audio in box toggles audio in sources
* tapping in TX power box toggles TX power
* tapping left hand red band display digits switches band -
* tapping right hand red band display digits switches band +
* tapping in DSP box restarts Codec-I2S-Stream (neccessary, if you have "twin peaks syndrom")

### Key Press Map
Based on the current active-devel firmware

|Name of Key(s)| When        | Short Press | Long Press | Comment|
|--------------|-------------|-------------|------------|--------|
|Power              |      | Dimm LCD    | Power On / Save Config and Powerdown| |
|POWER+BAND-   |      | -           |Powerdown without saving config ||
|BAND-         |      | Next Lower Band| - ||
|BAND+         |      | Next Higher Band| - ||
|M1            |      |Select Encoder 1 Value| - |   |
|M2            | No Menu      |Select Encoder 2 Value| (De)activate Noise Blanker ||
|M2            | Menu Mode      |Select Menu Item| (De)activate Noise Blanker |  |
|M3            | No Menu        |Encoder 3 Value | Switch Line In Channel | |
|M3            | Menu Mode      |Select Menu Item Value| Switch Line In Channel | |
|G1            |                |Changes (De)Modulation Mode|Switches to alternate mode, see below||
|G2            |                |Changes DSP Modes| DSP Off||
|G3            |                |Switches Power Levels| -||
|G4            |                |Switches Predefined Filters|Enables Filter Selection by Encoder 3||
|G4            | Encoder 3 Filter Selection Active|Disables Encoder 3 Filter Selection|-||
|F1            |                |Toggles Menu Mode|Save Config to EEPROM||
|F2            |No Menu         |Snap Carrier | Change Meter (SWR,ALC,AUD)||
|F2            |Menu            |Prev Menu Page|First Menu Page||         
|F3            |No Menu         |Toogles Split Mode | Toggles Memory Mode||
|F3            |Mempory Mode         |Toggles Waterfall/Scope  | Switch to Memory Mode|Memory Mode not implemented|
|F3            |Menu            |Next Menu Page|Last Menu Page||
|F4            |No Menu         |Toggle VFO A/B|Copy active VFO Freq to inactive VFO||
|F4            |Menu Mode       |Reset Menu Item Value to Default|-||
|F5            |                |Start/Stop Tune|Disable/Enable TX||
|STEP-         |                |Decrease Tuning Step|Temporarily Enable Smaller Step||
|STEP+         |                |Increase Tuning Step|Temporarily Enable Larger Step||
|STEP- + STEP+ |                |(Un)Lock Frequency Change|||
|BAND- + BAND+ |                |Toggle Scope/Waterfall|||
|POWER + BAND- |Autodimm Active |Turn Display On/Off|||
|F1+F3+F5      |Splashscreen    |Ask for Reset to Default Config||
|F2+F4         |Splashscreen    |Ask for Reset to VFOs to default||
|any Button|Splashscreen|Button and Touchscreen Test||
|F5+ Touchscreen|Splashscreen|Touchscreen Calibration|Not finished|


#### Encoder 1 & M1 Button 

M1 is used to select the following settings/values with a short press. Change these values using Encoder 1.
The actively controlled value is typically indicated using a yellow box background.
 
|Label|Name|When|Comment|
|---|---|---|---|
|AFG |AF Gain |RX| Audio Volume for Speaker or Headphone |
|STG |Sidetone Gain |TX in CW|Controls volume of control tone if in CW mode|


#### Encoder 2 & M2 Button 

M2 is used to select the following settings/values with a short press. Change these values using Encoder 2.
The actively controlled value is typically indicated using a yellow box background.
 
|Label|Name|When|Comment|
|---|---|---|---|
|RFG |RF Gain |RX| |
|DSP |Noise Blanker |RX||
|PEAK| Peak Filter|RX||
|NOTCH| Notch Filter|RX||
|NR| Noise Reduction|RX||
|BAS| Bass | RX,TX|RX and TX have independent settings|
|TRB| Treble| RX,TX|RX and TX have independent settings| 

#### Encoder 3 & M3 Button 

M3 is used to select the following settings/values with a short press. Change these values using Encoder 3.
The actively controlled value is typically indicated using a yellow box background.
 
|Label|Name|When|Comment|
|---|---|---|---|
|RIT |RIT |RX| RX frequency deviation (20Hz steps) |
|MIC |TX Micropohe Signal |TX||
|L-> |TX Left LineIn Signal |TX||
|R-> |TX Right LineIn Signal |TX||
|DIG |TX USB Audio Signal |TX||
|DIQ |TX USB IQ Signal |TX|48Khz IQ Baseband Signal e.g. from HDSDR. Do not send normal audio, USB Audio sent to PC is also IQ|
|WPM| Words Per Minute|TX in CW| CW Keyer Setting|
 
#### G1 - Mode Switch (>= 1.3.1)
A short press cycles through all enabled (de)modulation modes (SSB, CW, AM, FM, SAM, DIG).

Each band has at least one mode which is always available. For all HF bands at least one SSB mode, for 10m: in addtion to SSB also FM if USB/LSB Autoselect is on (!).

Which SSB bands are in the "short press" list depends on the setting of USB/LSB Autoselect in the menu. If off, both modes are there, if on, depending on the band's frequency either USB or LSB.

A long press toggles to the alternative mode for the currently selected mode (Mode1 -> Mode2 and Mode2 -> Mode1):

|Mode1|Mode2|
|-----|-----|
|LSB|USB|
|AM|SAM|
|CW-L|CW-U|
|DI-L|DI-U|

FM does not have an alternative mode, a long press doesn't do anything.

 
    