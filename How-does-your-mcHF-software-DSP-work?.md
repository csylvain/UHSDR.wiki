DSP means "digital signal processing" - this is the basic foundation of the audio processing in the mcHF and all other SDRs (software defined radios) on the market.

This document is meant as a brief description of the functioning of the mcHF software (and part of the hardware) in order to help users to understand the basic principles of their transceiver as well as to give the programmer an overview over the main functioning software DSP blocks in the mcHF.

[parts of this document have been taken from my decription of the Teensy SDR and adapted for the mcHF, DD4WH 2016_08_11]

## Basics of a software radio
As with all IQ SDR radios, the real RF (radio frequency) input signals are transformed by hardware components into complex I & Q signals (see Smith 1998 for a mathematical description of these signals). These analog I & Q signals are then digitized by an ADC (analog-digital-converter) and further processed (filtered, demodulated etc.) in software. At the end, the digital signals are again transformed into analog audio by the DAC (digital-analog-converter) and amplified in the headphone amp for listening. That´s basically all for Rx and in Tx the whole thing works the other way round! ;-)

In general, there are four methods for a receiver to demodulate signals (Youngblood 2003): 1. The **filter method**, where the signal filtering occurs in crystal/mechanical filters (commonly used in superhet receivers), 2.The **phasing method** (normally hardware-based in old-style tube phasing receivers or in the R2Pro, see EMRFD), 3. The “ **Weaver** ” or “ **Third** ” method (nearly forgotten method and rarely implemented, but see Weaver 1956, Kainka 1983 & the excellent website by Summers 2015), 4. The “ **Fourth method** ” (van Graas 1990), which uses a quadrature sampling detector (QSD) and which has become popular due to publications and a patent by Tayloe (2001).
 
## mcHF IQ processing
The mcHF uses the standard approach for an IQ SDR radio (also implemented by many of the PC-based or stand-alone commercial SDR radios like the KX2, KX3, Flex-Radio series, Softrock etc.) – i.e. a hardware QSD (fourth method) to produce the I & Q signals and the phasing method (second method) implemented in software to suppress the undesired sideband in various ways. 

The hardware used to produce the I & Q signals in the mcHF is a single balanced QSD (based on U15 = 3253) followed by an operation amp OPA 2350 (U16) to amplify (and lowpass filter) the IQ signals together with the sampling caps C68 and C69 which also determine the bandwidth of this QSD. [Insert calculation of the bandwidth here !]

Local oscillator (LO) is the famous Si570. Famous not only for the low phase noise, but also for its quite high power consumption and the restriction to frequencies below 4MHz. [Best would be to take something like the Si514 as the LO, which has much lower power demand, but comparable phase noise, and also produces frequencies from 100kHz upwards - (vladn has very good experience with this LO: http://theradioboard.com/rb/viewtopic.php?f=4&t=6641).]. The LO runs with four times the Rx or Tx frequency and feeds a Johnson counter (U11). Thus, the phase noise requirements are not that high, because the use of the Johnson counter U11 (7474) with fLO = 4 x fRx reduces the phase noise by a factor of four.

The I & Q signals from the QSD are then input to the Audio codec. They are converted by the ADC with a sample rate of 48kHz. I am not sure whether there is any built-in analog anti-aliasing filter in front of the ADC ?
 
From this point on, all the processing is in software and is performed by the STM32F4, a 32-bit microprocessor.

## mcHF software IQ processing with the STM32F4
The software path starts by stuffing the I & Q audio samples into two buffer variables. The I and Q signals are just sampled amplitude measurements of the input signal measured in 1/48000 sec = 20.1 µsec intervalls. They are however 90 degrees out of phase (I = cos, Q = sin) and that is the key to the flexibility to use them for all kind of demodulation and also other goodies in your mcHF.

### What the I & Q signals are used for in your mcHF: 

- spectrum display and waterfall: these display the amplitude (= magnitude of the signal) at different frequencies. Because the I & Q samples represent magnitudes at different points in time, we need a time to frequency domain conversion for this purpose. The standard method for this is a Fast Fourier Transform = FFT. The spectrum and waterfall display in the mcHF use 256-point complex FFTs, that means we have 256 "bins" = individual calculations of signal magnitude for a division of the 48kHz spectrum. So the resolution of the spectrum / waterfall display is 48000/256 = 187.5Hz. AND: this resolution remains even in magnify mode, so you have to find other tricks to get more resolution for a higher magnification of the spectrum display (eg. a Zoom FFT as sketched by Lyons 2011 --> go ahead and implement it ;-))

- very accurate frequency determination from an AM carrier (SNAP): the name "SNAP" was borrowed from vladns implementation of an SDR.

- demodulation: this is of course the core of the mcHF: demodulation with I & Q is very easy ;-):
I + Q = USB

I - Q = LSB

SQRT (I * I + Q * Q) = AM

USB + LSB = DSB = SAM

FM = atan(Q * I_old - I * Q_old, I * I_old + Q * Q_old)  [taken from the excellent description by Clint, KA7OEI]










Because of tolerances in the hardware components, the amplitudes and phases of the I and Q signals are not perfectly matched accurately (although I used matched 33nF SMD CGO capacitors for the sampling caps). (BTW, since I switched from using poly caps as sampling caps to ceramic caps, my radio has a very high sensitivity to microphonics, this was also noted by W6JL, maybe I should use poly caps again!?).

The amplitude of I and Q can be calibrated by simply adjusting input gains in the two mixers (audio_in_I, 0) and (audio_in_Q, 0). Phase calibration is just as simple: A small amount of the I signal can be mixed into the Q channel (audio_in_Q, 1) and vice versa (audio_in_I, 1). This is equivalent to a slight phase shift of the signals (because the amplitude of a wave of different phase added to another wave determines the phase of the resulting wave). The amplitude- and phase-corrected I and Q signals then leave the two mixers and enter the complex quadrature oscillator.
Both adjustments –IQ amplitude and IQ phase- can be best done when listening to a signal of a very strong broadcast station (like Chine Radio Intl) 10kHz below (or injecting a strong RF signal with a signal generator, of course). A heterodyne signal of receive frequency fRx + 2 * IF will become visible in the spectrum display and of course hearable. The intermediate frequency is 5515Hz at the moment. In my favourite example Turkey is on fRx = 5980.021kHz, the mirror is at 5991.051kHz and can be heard as a heterodyne when you tune to 5990 in LSB/USB or DSB. Then you use the menu button to go to menu IQ Ampl. and turn the encoder until the tone is of minimal strength. Go further one step in the menu to IQ Phase and turn encoder again until tone is not hearable any more or at least very very hard to hear. I have not measured mirror rejection, but my sophisticated guess would be at least 45dB, try it and measure it by yourself, it´s amazing to hear how the mirror signal vanishes into the noise by adjusting IQ amplitude and phase in software ;-).
My SDR uses an IF frequency (currently 5515Hz = sampling frequency / 8) in order to get rid of all the noise present near DC (below 1kHz). We need to translate our I & Q signals to baseband before the real audio processing begins. This is accomplished using complex frequency translation. A complex software NCO is built and each input sample is multiplied by the real and imaginary parts of the NCO generator (for an explanation and an evaluation of its effectiveness see Lyons 2014, Wheatley 2011). The NCO uses two IF generators with 90 degrees phase shift (cosIF&sinIF) and uses four complex multipliers to multiply the I and Q signals with the NCOs. At the end, the resulting signals are added and substracted in the mixers add_substract_I and add_substract_Q. At the moment, add_substract_I SUBTRACTS the signals and add_substract_Q ADDS the signals, so that the SDR receives ABOVE the IF, if we swap ADD/SUBSTRACT in these two mixers (and the FIR_I and FIR_Q), we can receive below the IF. The user can thus choose the most convenient option (however, it is not (yet) a menu point entry, so you would have to alter the gain entries in the source code). With my current hardware setup, digital noise is lower, when Receive is above the IF. After passing the Complex Quadrature NCOs and the complex multiply, the I and Q signals are still I and Q, but now they are in baseband and can be processed by the filters!
FIR_I and FIR_Q are the heart of the filtering process in my Teensy SDR. In AM mode, these are standard FIR filters with 66 taps. For the other modes (LSB, USB, DSB, stereoAM), these filters are phase shifted Hilbert FIR with 100 taps. In both types of filters, depending on the users choice of desired bandwidth, these filter bandwidths are choosable by passing precalculated coefficients to the filters: 1.8kHz, 2.6kHz, 3.6kHz, 4.4kHz, 6.5kHz and 8kHz. I use Hilbert filters with plus45degrees and minus45degrees phase shift. I also tried 0/90 degrees filters with the same number of taps, but not the smallest difference in sound quality was notified, so I stayed with the +45/-45 degrees filters. However, the difference in opposite sideband rejection was not systematically checked between these filters and could be very different (thanks Clint). The AM module calculates the magnitude of the filtered I and Q signals as sqrt(I*I+Q*Q). This is a very good sounding module when signals are of moderate to large strength, but if the signal-to-noise-ratio is small, this envelope demodulator sounds distorted (by its nature!) and the signal can be comparatively difficult to demodulate. In these situations, DSB and stereoAM demodulation modes can have an advantage over AM envelope demodulation. For all modes, after filtering in FIR_I and FIR_Q, the audio is passed to the mixers/demodulators USB and LSB. Strictly spoken, they do not act as mixers, but as an adder (I+Q = USB), substractor (I-Q = LSB) or switches (for AM). 

Up to this point in the software path, the audio has been prefiltered by the FIR filter and demodulated according to the user defined mode (LSB, USB, AM, DSB, stereoAM). The audio is further processed in the two paths – LSB path and USB path. Each path is filtered with two cascaded IIR filters. These are very computation efficient filters implemented as four stages of biquad filters, thus each of them is equivalent to an 8th order IIR filter. The first stage in each path, biquad1 and biquad2 is implemented as an IIR filter with an inverted Chebychev response (I tried elliptic response, but those filters were not stable with fixed point calculations). The coefficients have been calculated with the Iowa Hills IIR filter designer for the same bandwidths as for the FIR filters (1.8, 2.6, 3.6, 4.4, 6.5, 8.0kHz). I also made several attempts to use other filter reponses (especially elliptic) and also modified the original audio library to be able to use more than four cascaded stages for the biquad filters. However, with six stages the IIR filters oscillated more or less heavily (resulting in very annoying noise exactly at the designed filter cutoff frequency), regardless of the desired filter responses (elliptic, Chebychev, Butterworth . . .). This is probably due to the inherent inaccuracies in the fixed point calculations of the Teensy (?), so I sticked to the originally allowed maximum number of four cascaded biquad stages. The second IIR filter stage with biquad3 and biquad4 is the standard implementation with a Linkwitz-Riley Response (two cascaded two-stage Butterworth response biquads) with 48db/octave. The inv. Chebychev filters have a more than 2.5 times steeper filter slope. Coefficients for biquad3 and biquad4 are calculated by the Teensy on the fly for the exact bandwidth, not using precalculated coefficients like the other filters.





## RX - receive

## TX - transmit

Audio path:




