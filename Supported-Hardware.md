The firmware in this repository is used in several hardware projects. Of course, most notably we have the [mcHF QRP Transceiver](http://www.m0nka.co.uk/) by Chris, M0NKA, which is the starting point for this firmware development effort, but over time different hardware platforms have emerged to use the rich firmware. This page is supposed to list all known hardware which runs the firmware.

If you have not yet listed hardware using the firmware, feel free to add it to this page following the template or let us know whether we should do it. 

Please visit the hardware designers' websites (if available) or get otherwise in touch with them to get informed about conditions of use for their hardware designs and design documents!

## TRX SDR Eagle
Designed by: Artur, SP3OSJ<br/>
Design goal: very  small TRX SDR, compact and very low power consumption.<br/>
General data: MCU: STM32F4xx,  RX sens.: -132dBm/300Hz TX out. power max: 20W -> all bands 3,5-28MHz<br/>
Mechanical design: 2 PCBs in stack<br/>
More information: http://www.sp3osj.pl<br/>
Schematics: Published, see thread linked above<br/>
PCB: yes, please contact: SP3OSJ<br/>
Case: yes,<br/>
Kits: no,<br/>
Complete devices: No.<br/>
[TRX movie](https://youtu.be/WpJv5xuZG04)<br/>

and size<br/>
![size](http://sp3osj.kooikerhondje.com.pl/eagle/eagle2.jpg)<br/>

## mcHF QRP Transceiver
Designed by: Chris, M0NKA<br/>
Design goal: A mega cheap High Frequency (mcHF) standalone QRP SDR Transceiver<br/>
General data: MCU: STM32F4xx, RX sens.: -126dBm/300Hz, TX out.power: 5W<br/>
Mechanical design: up to 0.6 2 PCBs stacked, 0.7 3 PCBs stacked<br/>
Supported version: 0.4 - 0.7; 0.8 uses a two processor design not supported by UHSDR firmware 
More information: http://www.m0nka.co.uk/<br/>
Schematics: Published, see link above<br/>
PCB: Copyrighted by M0NKA, can be bought from M0NKA only<br/>
Kits: Can be bought from M0NKA only<br/>
Complete devices: No. M0NKA does not sell these. Some hams build a mcHF for you and will use the PCB / Kits from M0NKA. But pay attention: there are/have been clones with inferior quality being sold on eBay or Amazon: Do not buy these. 

Not much needs to be said about the mcHF here!

## MiniTRX
Designed by: Helmut, OE3HKC<br/>
Design goal: Small QRP SDR, compact and very low power consumption.<br/>
General data: MCU: STM32F4xx, TX out.power: 3W<br/>
Mechanical design: 4 PCBs in stack<br/>
More information: https://www.amateurfunk-sulingen.de/forum/index.php?board=15;action=display;threadid=747<br/>
Schematics: Published, see thread linked above<br/>
PCB: Not for sale, please contact OE3HKC<br/>
Kits: No<br/>
Complete devices: No<br/>

The MiniTRX is mostly software compatible with the mcHF but uses only 7.4V input voltage and consequently also a different PA stage with 3W PEP max. It has a different form factor including some interesting details like a speaker connected to the back of front PCB. 

![MiniTRX Front Top](https://user-images.githubusercontent.com/17237769/27770636-7dc8adf4-5f42-11e7-90b0-3cc4281abe5c.JPG)

## OVI40
Designed by: developer team at [Amateurfunk Sulingen OV I40](https://www.amateurfunk-sulingen.de)<br/>
Design goal: powerful standalone SDR for 2200m...4m, designed for usage of STM32F7, ~60W RF output<br/>
General data: MCU: STM32F767, 216Mhz<br/>
Mechanical design: 3 PCBs in stack<br/>
More information: The project still is under development. The UI is ready, can be used with mcHF RF 0.4 - 0.6 boards, RF parts will follow soon. Please stay tuned and watch [OVI40 pages](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/ovi40-sdr-en)<br/>
Schematics: Published for UI board under CERN OHL1.2, see [OVI40 pages](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/ovi40-sdr-en)<br/>
PCB: UI: available see [Order page](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/ovi40-order-page)<br/>
Kits: UI kits: available see [Order page](https://www.amateurfunk-sulingen.de/ovi40-sdr-en/ovi40-order-page)<br/>
Complete devices: Will be available<br/>

OVI40 will be a powerful standalone SDR for portable/mobile and stationary use. It will be a mixer concept (like KX3, mcHF and many others) but moving forward a big step regarding digital and analog part. You will find information on the Project Page of OV I40 (see link above) at given time. For now, have a look at the [forum](https://www.amateurfunk-sulingen.de/forum/index.php?board=18).

## mcHF Autotuner add-on board [by Alexey UT0UM](https://mchf.at)
- This internal automatic antenna tuner is designed specifically for mcHF SDR radio.
- low profile and fits well in Chinese case for mcHF SDR radio.
- Due to use of latching relays, the autotuner consumes energy only at the time of tuning. Power consumption of is about 35 mA for 5V. After completing the tuning process, the autotuner turns off.
[[images/UT0UM-mcHF-autotuner.png|alt=UT0UM Autotuner]]

