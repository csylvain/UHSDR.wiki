## work in progress - conceptual thoughts
(c) DD4WH, 2018_07_10

A longstanding plan is the modification of the main audio filtering in UHSDR from time domain filtering to Fast Convolution filtering. However, in order to obtain filters steep enough, the FFT size for the FFT-iFFT audio chain has to be at least 2048 or even 4096 (FIR filter impulse response with 1025 / 2049 coefficients). This produces an inherent delay of 170msec @24ksps sample rate, which is unacceptable for CW operators and can also be annoying for operators in other modes. 

A solution to this problem has been highlighted by Warren Pratt in his HAMRADIO 2018 talk at the Software Defined Academy, which is called "Partitioned Convolution" (see also Kulp 1988, Armelloni et al. 2003). In Partitioned Convolution, the filters impulse response is partitioned into separate blocks and so are the convolutions which are performed for the separate blocks and not one big FFT for the whole impulse response.

For UHSDR running on OVI40 with the STM32F7 processor, we would like to implement Fast Convolution filtering with partitioned convolution in order to minimize filter latency while maintaining a high quality filter with steep filter skirts ("brickwall").

Setup (repeat every time the filter is adjusted):

1. calculate 2048 FIR filter coefficients (= impulse response) with windowing (Kaiser)
2. partition coefficients into 8 blocks of 256 coeffs
3. Calculate an FFT256 of one block
4. store FFT results in fmask[8][512]
--> have to carefully understand how this is done in wdsp --> half of the impulse response is discarded

Real-time filter process:
1. accumulate 128 samples 
2. overlap 50% with previous samples
3. repeat for i=0; i < 8; i++
4. FFT[i] of 256 samples
5. complex-multiply with fmask[i]





Benchmark figures could be:

* FFT size 128
* partitioned blocks nfor = 8
* no. of FIR coefficients 1024 (or 1025 ?)
* running at 24ksps
* delay of an 128-point FFT @24ksps -> 5.33msec
* --> estimated memory consumption about 35kbytes

OR:

* FFT size 256
* partitioned blocks nfor = 8
* no. of FIR coefficients 2048 (or 2049 ?)
* running at 24ksps
* delay of a 256-point FFT @24ksps -> 10.67msec
* --> estimated memory consumption about 70kbytes

OR:

* FFT size 128
* partitioned blocks nfor = 16
* no. of FIR coefficients 2048 (or 2049 ?)
* running at 24ksps
* delay of a 128-point FFT @24ksps -> 5.33msec
* --> estimated memory consumption about 70kbytes






Armenolli et al. (2013): Iplementation of real-time partitioned convolution on a DSP board. - IEEE workshop on Applications of Signal Processing to Audio and Acoustics

Kulp, B.D. (1988): Digital Equalization using Fourier Transform Techniques. -  