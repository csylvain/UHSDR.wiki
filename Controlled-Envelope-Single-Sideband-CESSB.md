### Text and figures © DD4WH, under GNU GPLv3

Controlled Envelope Single Sideband is an invention by Dave Hershberger W9GR with the aim to "allow your rig to output more average power while keeping peak envelope power PEP the same". The increase in perceived loudness can be up to 4dB without any audible increase in distortion and without making you sound "processed" (Hershberger 2014, 2016).

The principle to achieve this is relatively simple. The process involves only audio baseband processing which can be done digitally in software without the need for modifications in the hardware or messing with the RF output of your rig.

Controlled Envelope Single Sideband can be produced using three processing blocks making up the complete CESSB system:

1.) an _**SSB modulator**_ . This typically involves putting the audio input into a Hilbert transform and low pass filters producing I & Q signals (a complex SSB signal)

2.) a _**baseband envelope clipper**_ . This takes the modulus of the I & Q signals (also called the squared magnitude), which is sqrt(I * I + Q * Q) and divides the I & Q signals by the modulus, IF the signal is larger than 1.0. If not, the signal remains untouched. After clipping, the signal is lowpass filtered with a linear phase FIR low pass filter with a stopband frequency of 3.0kHz

3.) an overshoot controller . This does something similar as the envelope clipper: Again, the modulus is calculated (but now on the basis of the current and two preceding and two subsequent samples )     

  
