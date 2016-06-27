An S-Meter should be able to do two things:
1.)	Accurately measure the absolute signal power level 
2.)	Allow the relative comparison of two signal power levels.
For these purposes, signal power level S9 is defined as an absolue level of -73dBm (a power level -73dB below 1 milliwatt) and one S-meter category is defined as 6dB, making an S8 signal 6dB stronger as a S7 signal.
Although this S-Meter-System has been clearly defined as early as 1981 in a technical recommendation of the IARU, S-Meters of almost all commercial transceivers are mostly not usable, because they do not fulfill these two clearly defined criteria. This is indicated in the test results by WB9KMW:
http://www.wb9kmw.com/WB9KMW/Research/articles/article_S_meter.pdf
and W8WWV:
http://www.seed-solutions.com/gregordy/Amateur%20Radio/Experimentation/SMeterBlues.htm
A second flaw is the following: consider a noise signal of a constant level. If you measure this signal in a bandwidth of 500Hz, you will measure for example a signal power level of -100dBm. Now what if you measure the same signal in a 1000Hz bandwidth? It will be twice the signal level, i.e. -97dBm. That means, a signal power level measurement is pretty useless if you do not state the bandwidth in which you have measured your signal. 
These two points also apply to the S-Meter of the mcHF.

So, how can we give other hams an indication on signal power level without having to use an unreliable S-meter and without having to state the filter bandwidth, in which this level occurs?
I have implemented a measurement of the signal power level in the filter passband of the mcHF, which measures the total signal power inside the filter passband and divides that by the filter bandwidth (in dBHz). That ratio is a signal power level that is independent of the chosen filter bandwidth and it is given in dBm/Hz. 
This display is given in a blue box below the S-Meter. 
Please be aware of certain characteristics of this display, which you may find strange in the first place, if you are used to a conventional and unreliable S-Meter in your old transceiver:
-	If you are listening to a noise signal (a noise signal generator or your antenna on a free frequency), the display will/should be totally independent of your chosen filter bandwidth
-	If you tune into an AM station (with ist very powerful carrier signal) and you decrease the filter bandwidth, the signal display in dBm/Hz will increase!
-	The signal strength is given in dBm/Hz, not in S-units
-	The dBm/Hz display is comparable between different antennas/setups/receivers
Please be also aware that I did not change anything in the old S-Meter display of the mcHF. The S-Meter is still the same as always! However, it is not usable as an accurate absolute signal power level indicator! But it may still have a lot of use for your purposes!
Whether the dBm/Hz display is usable as an accurate absolute signal power level indicator, has still to be proven, however ;-) Please test!

What can you do with this display?
-	Measure your antenna noise and compare it with other antennas
-	Measure a signal of your QSO partner and give an objective and comparable feedback on signal strength

Preliminary measurements for this display have shown a +-5dBm/Hz accuracy verified with a direct sampling SDR (Perseus).
Please test, I may have made faulty assumptions here or implemented something wrong or useless, give your feedback.

You now have the possibility to choose between the dBm/Hz display, a dBm display (which sums up all the signal energy inside the filter passband) or you can switch off the display in the Display Menu (last entry).

You can now also use the oldschool S-Meter of the mcHF or switch the S-Meter to be based on the dBm (calibrated to -73dBm with S9) or dBm/Hz. These are all the options available in the display menu:

dbm display OFF / S-Meter old school (= os)
dbm display ON / S-Meter old school (= os)
dbm/Hz display / S-Meter old school (= os) [DEFAULT]
dbm display / S-Meter based on dbm
dbm/Hz display / S-Meter based on dbm
dbm/Hz display / S-Meter based on dbm/Hz
dbm display OFF / S-Meter based on dbm

User choice is now stored in EEPROM. 
