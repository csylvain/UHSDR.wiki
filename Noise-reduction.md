### Noise reduction in the UHSDR software 
### Text and figures © DD4WH, under GNU GPLv3
[We do want other people to be able to understand the firmware and the underlying theoretical considerations. We see that this is a real challenge and a major flaw in many other software projects]

![Noise reduction: work in progress](https://github.com/DD4WH/Teensy-ConvolutionSDR/blob/master/noise%20reduction%20work%20in%20progress.jpg)
fig. 0: Noise reduction in the UHSDR: work in progress [2017-11-18]

### NEW (January 10th, 2018): devel2 algorithm implemented by Michael DL2FW seems to be a very promising candidate !!! 
### NEW (February 4th, 2018): new spectral NR in final test

![Noise reduction: implementation in the UHSDR software](https://user-images.githubusercontent.com/14326464/35782536-a18d0908-09f9-11e8-8b3c-039f5134ba60.png)
fig. 1: Noise reduction in the UHSDR: implementation [2018-02-04]

### Quick start for the first test version of the Spectral Noise reduction in the UHSDR software
SWITCH ON THE SPECTRAL NOISE REDUCTION WITH THE NORMAL PROCEDURE: BUTTON M2 (DSP BOX)
All adjustments are in the DEBUG MENU:
SPECTRAL NOISE REDUCTION
* you can choose between three different spectral noise reduction algorithms: Release, devel1, devel2
ADJUSTMENTS FOR RELEASE
* NR alpha --> this adjusts the intensity of the noise reduction (970 is pretty strong already)
* NR thresh --> this is the threshold, below which a signal is interpreted as noise by the algorithm. Adjust this, so that speech lights the red LED and noise leads to a dark red LED
* NR VAD type --> the noise reduction has a voice activity detector (VAD) that distinguishes between noise and speech. There are two types in the race for the best VAD (Sohn et al. and Esch & Vary) which can be chosen using this switch
* NR VAD delay --> when the VAD has detected speech in the last frame and noise in the current frame, wait for a number of frames before switching to noise detection in order to allow silent speech components to come to the end (each frame is about 10ms, so a setting of 6 corresponds to a delay of 60ms for the VAD)
* NR beta 850: leave as is ;-)

THIS IS ANOTHER ADJUSTMENT TO HEAL ARTEFACTS OF THE NOISE REDUCTION:
* SNR gain smooth --> ON: if you hear high sizzling noise artefacts, switch this option to ON

* SNR gain smooth alpha: 250 seems to be a working value


ADJUSTMENTS FOR DEVEL2 (noise estimation by MMSE following Gerkmann & Hendriks 2012)
* alpha = NR setting in DSP box = smoothing constant for SNRprio calculation

in DEBUG menu    
* tax = smoothing time constant for noise power estimate (in milliseconds) [default: 72ms]
* tap = smoothing time constant for smoothed speech probability (in milliseconds) [default: 152ms]
* asnr = active SNR in dB [default 15dB]
* SNR prio min = minimum value for SNRprio estimator [default 15dB]
* all other settings are ignored by the devel2 algorithm

Sorry, the algorithm is quite complex now and behaves non-linearly, so I am not able to tell you anything about a "correct" setting. Please try and enjoy!

We would be very happy, if anybody could provide us with prefered settings.

EXPERIMENTAL
FIRST ATTEMPT FOR AN AUTOMATIC NOTCH FILTER FOR PERSISTENT TONES (HETERODYNES ETC.)
[not very convincing at the moment, but this is a very first test version]
* switch autonotch ON with the usual procedure in the DSPbox 
* Long tone alpha 99990
* Long tone thresh --> adjust this, so that heterodynes are eliminated, but speech quality does not suffer . . . 

GAIN SPECTRUM DISPLAY
* Show gains:
Hk = NR gain that the corresponding frequency bin is multiplied with (64 bins, each is 94Hz wide)
notch = Notch gain that the corresponding frequency bin is multiplied with (only notch)
Hk & notch = Hk gain multiplied with notch gain

_**END OF QUICK START FOR TEST VERSION OF UHSDR SPECTRAL NOISE REDUCTION**_

_**Noise reduction**_ is a pretty complex task. The UHSDR already has a working noise reduction (based on the _**least mean squares algorithm LMS, also called a Wiener filter**_), which is useful in some situations. In most situations, however, this noise reduction tends to produce more additional unwanted noise than reducing the noise. This subsequently leads to an unnatural sound like somebody shouting into a pipe (which is not due to the specific implementation of the LMS noise reduction on the UHSDR, but a general feature of ALL implementations of this kind of noise reduction).

There are better, but also much more complex noise reduction algorithms out there (most of them working in the frequency domain): The most promising algorithms mentioned in the professional noise reduction literature are spectral subtraction and spectral weighting methods (Martin 1994, Kim et al. 2002).

There is a longstanding wish to add a really good state-of-the-art noise reduction to the UHSDR. What are the design goals for such a noise reduction?

1. Noise reduction should improve the Signal-to-Noise-Ratio of a signal by taking some of the noise out and leaving the speech signal inside the signal.
1. A noise reduction cannot improve a signal with a very low SNR. Thus applying noise reduction to a very low quality signal does not improve the signal.
1. Signal quality should remain approximately the same without distortion or "musical tones".
1. It should be "light" enough to run on our small STM32F4 processor/or on the STM32F7.

Inventing a new noise reduction is far from our capabilities. So we should look around how others have dealt with this problem and use existing approaches. By reading through some papers of the very very rich literature (that´s awesome and awful at the same time ;-)) on this subject I drew these subjective conclusions:
 
1. Use an algorithm in the frequency domain rather than in the time domain. See for example Schmitt et al. (2002).
1. Use the algorithm by Ephraim & Malah (1984, 1985) or (much better) some modified less CPU-demanding version of that algorithm for the estimation of the noise amplitude in each frequency bin
1. Use an algorithm that has explicitly been designed for low CPU load AND suppression of the musical tones often associated with Spectral Weighting, e.g. the low CPU load rule by Romanin et al. (2009).
1. Use a VAD (voice activity detector) to decide which bins/frames should be weighted by the algorithm.
1. Use relatively small sizes for the FFT-iFFT chain in order to restrict the memory needs, i.e. 256-point FFT/iFFTs.
1. Use the algorithm in the decimated path, eg. in 12ksps (= 48ksps & decimate-by-4). 
1. Think hard whether the latency introduced by this implementation is small enough to be negligible even for CW freaks with QSK etc. and potentially new applications like VOX. Is a latency of 21.333ms (256 * 4 / 48000) acceptable??? 

I will now provide the starting point for a discussion:

Our time domain signal is x(k) which consists of the pure speech signal s(k) and noise n(k)

x(k) = s(k) + n(k)  (eq. 1 of Schmitt et al. 2002)

Have a look at figure 1: Spectral Noise Reduction transforms the time domain signal into the frequency domain. This is done for "frames", ie. blocks of samples one at a time. The frame number is n. When we transform into the frequency domain, we get a spectrum of the signal with a number of frequency bins bin[i].

The principle of Spectral noise reduction is to estimate the noise in each bin (Nest) and multiply the bin amplitude with (1 - Nest) in order to eliminate the noise.

Y(n, bin[i]) = X(n, bin[i]) * (1 - (Nest(n,bin[i] / X(n, bin[i])))  (eq. 2 of Schmitt et al. 2002)

which is equivalent to:

Y(n, bin[i]) = X(n, bin[i]) * H(n, bin[i])  (eq. 3 of Schmitt et al. 2002)

So we need two core elements for the noise reduction:

1. the noise estimator Nest to estimate the noise in each bin
1. the algorithm/function H to calculate the weight to be applied to each bin

After that the weighting function is multiplied with the bin spectrum X(n, bin[i]) and that is transformed to the time domain again. Ready!


![](https://github.com/df8oe/mchf-github/blob/active-devel/mchf-eclipse/useful_manuals/noise%20reduction%20figure1.png)
Diagram A: General functioning blocks of the noise reduction (modified from Schmitt et al. 2002). (c) DD4WH, under GNU GPLv3


I will now explain a relatively simple algorithm using _**spectral weighting and noise estimation by minimum statistics**_:

* FFT size is 256 points, overlap is 50% (half-overlapped data buffers), window function is Hann, frame step size is 128  
* fill first half of FFT_buffer with last frame´s audio samples
* fill second half of FFT buffer with recent frame´s audio samples
* do windowing on the whole FFT buffer
* perform FFT 256 points
* NR_X[bin] --> calculate magnitude for 128 frequency bins (sqrtf(real * real + imag * imag))  
* NR_E[bin] --> average magnitude over 2 to 6 frames
* NR_M[bin] --> search bin-wise for the minimum magnitude value in the last 12 to 40 frames 
* NR_lambda[bin] --> calculate signal-noise-ration NR_T[bin] = NR[X] / NR_M[bin]; if NR_T > NR_PSI (this is an SNR threshold user-definable from 2 to 7) --> NR_lambda[bin] = NR_M[bin] else NR_lambda[bin] = NR_E[bin]
* gain weight calculation: NR_G[bin] = 1 - (NR_lambda[bin] / NR_X[bin])
* time smoothing (exponential averaging) of gain weights: NR_Gts[t, bin] = alpha * NR_Gts[t-1, bin] + (1 - alpha) * NR_G[t, bin] 
* frequency smoothing of gain weights: NR_Gfs[bin] = beta * NR_Gts[bin - 1] + (1 - 2 * beta) * NR_Gts[bin] + beta * NR_Gts[bin + 1]
* apply gain weighting to all the FFT bins in the first half of the FFT buffer, real AND imaginary
* do this also for the second half of the FFT buffer in order to account for conjugate symmetry
* perform 256 point inverse FFT
* do overlap-add: take real part of first half of current iFFT result and add to 2nd half of last frames´ iFFT result
* DONE !

Acceptable preliminary results (clear noise suppression, some minor bubbling sounds, better intelligibility) have been achieved with the following settings:

* decimation-by-4 --> effective sample rate 12ksps
* number of frames to average magnitudes: L = 3
* number of averaged magnitudes values for minimum search: N = 18
* threshold for noise floor PSI = 2.5
* time averaging constant alpha = 0.98
* frequency averaging constant beta = 0.25
 

**_A second way of doing this is described in the scheme by Romanin et al. (2009) and Schmitt et al. (2002):_**

We need a fast weighting function Hk (taken from Romanin et al. 2009):

The weighting function estimates the signal-noise-ration SNR prior to the weighting SNRprio and the SNR posterior the weighting SNRpost.

1. set time constant alpha for estimation of apriori SNR
1. set time constant beta for exponential averager for noise power estimation to 0.85
1. estimate the noise power spectrum in each bin by applying an exponential averager with beta = 0.85: Nest(n, bin[i]) = beta * Nest(n-1, bin[i]) + X(n, bin[i]) * (1 - beta) (eq. 5 of Schmitt et al. 2002, eq. 12 of Romanin et al. 2009)
1. calculate SNRpost (n, bin[i]) = (X(n, bin[i])^2 / Nest(n, bin[i])^2) - 1 (eq. 13 of Schmitt et al. 2002)
1. calculate SNRprio (n, bin[i]) = (1 - alpha) * Q(SNRpost(n, bin[i]) + alpha * (Hk(n - 1, bin[i]) * X(n - 1, bin[i])^2 / Nest(n, bin[i])^2 (eq. 14 of Schmitt et al. 2002, eq. 13 of Romanin et al. 2009) [Q[x] = x if x>=0, else Q[x] = 0]
1. calculate vk = SNRprio(n, bin[i]) / (SNRprio(n, bin[i]) + 1) * SNRpost(n, bin[i]) (eq. 12 of Schmitt et al. 2002, eq. 9 of Romanin et al. 2009)
1. finally calculate the weighting function for each bin: Hk(n, bin[i]) = 1 / SNRpost(n, [i]) * sqrtf(0.7212 * vk + vk * vk) (eq. 26 of Romanin et al. 2009)

Although the algorithm is faster than the original Ephraim/Malah algorithm by a factor of 115 (!) on average according to Romanin et al. (2009), it still consumes a lot of resources. Therefore we should update the noise spectrum estimation of Nest only in those frames n, where only noise is present (Romanin et al. 2009, p. 239). Those bins are detected by a voice activity detector VAD. The approach in Hu et al. (2001) is followed for this detector. The detector is a statistical model-based voice activity detection approach, which computes the likelihood ratio of speech being present or absent in the input frame n. The threshold of speech detection has to be determined: VAD_thresh

1. We have to calculate (eq. 10) from Hu et al.(their eq.(10)) for one frame n:

VAD = 1/frame_size * sum of i = 0 to frame_size -1 of (X(n, bin[i])^2 / Nest(n, bin[i]^2) - logf (X(n, bin[i])^2 / Nest(n, bin[i]^2)) - 1)

If VAD is larger than VAD_thresh --> speech present!
If VAD is smaller than VAD_thresh --> noise present!

Only in the latter case we should estimate the noise spectrum in that frame!

![](https://github.com/df8oe/mchf-github/blob/active-devel/mchf-eclipse/useful_manuals/noise%20reduction%20figure2.png)
Diagram B: Implementation blocks of the noise reduction (modified from Romanin et al. 2009). (c) DD4WH, under GNU GPLv3

Preliminary tests of this algorithm implemented in the Teensy Convolution SDR show very promising results of strong noise reduction effects with neglectable artefacts ! 

**References**

**Berouti, M., R. Schwartz & J. Makhoul** (1979): Enhancement of speech corrupted by acoustic noise. - Proc. IEEE Int Conf Acoust Speech Signal Proc, April 1979, pages 208-211. - [HERE](https://www.researchgate.net/profile/Richard_Schwartz3/publication/224738211_Enhancement_of_speech_corrupted_by_acoustic_noise/links/54fb22090cf2859b88579d56.pdf)

**Ephraim, Y. & D. Malah** (1984): Speech enhancement using a minimum mean-square error log-spectral amplitude estimator. - IEEE Trans Acoust Speech Signal Proc ASSP-32 (6), Dec 1984, pages 1109-1121. - HERE

**Ephraim, Y. & D. Malah** (1985): Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator. - IEEE Trans Acoust Speech Signal ASSP-33 (2), April 1985, pages 443-445. - HERE

**Esch, T. & P. Vary** (2009): Efficient musical noise suppression for speech enhancement systems. - ICASSP 2009: 4409-4412. - [HERE](https://pdfs.semanticscholar.org/8fdb/fef3bac889a4f7f5ac382377fa7e1a2b8a7f.pdf)

**Hu, Y., M. Bhatnagar & P. Loizou** (2001): A cross-correlation technique for enhancing speech corrupted with correlated noise. - ICASSP 1, May 2001, pages 673-676. - [HERE](https://pdfs.semanticscholar.org/3eec/afbf4041573a5a13f2a346be69d3317bd879.pdf)
 
**Gerkmann, T. & R.C. Hendriks** (2012): Unbiased MMSE-based noise power estimation with low complexity and low tracking delay. - IEEE Transactions on Speech and Audio Processing 13(5): 857-869.
[HERE](http://www.academia.edu/download/42885362/Unbiased_MMSE-Based_Noise_Power_Estimati20160220-32638-2g8fw5.pdf)

**Kim, H.-G. & D. Ruwisch** (2002): SPEECH ENHANCEMENT IN NON-STATIONARY NOISE ENVIRONMENTS. - 7th international Conference on Spoken Language Processing Denver, Colorado, USA; September 16-20, 2002. [HERE](https://pdfs.semanticscholar.org/6965/4f8fe6548e72f52bb146b2b828878f081861.pdf)

**Kim, H.-G., Obermayer, K., Bode, M. & D. Ruwisch** (2001): Efficient Speech Enhancement by Diffusive Gain Factors (DGF). - Eurospeech 2001, Scandinavia. [HERE](https://pdfs.semanticscholar.org/c1ef/b7eba7943f5820e16233cb078ba39219a377.pdf)

**Martin, R.** (2001): Noise Power Spectral Density Estimation Based on Optimal Smoothing and Minimum Statistics. - IEEE TRANSACTIONS ON SPEECH AND AUDIO PROCESSING, VOL. 9, NO. 5, JULY 2001 [HERE](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.472.3691&rep=rep1&type=pdf)
 
**Martin, R.** (1994): Spectral Subtraction Based on Minimum Statistics. - Proc. EUSIPCO 94: 1182-1185. [HERE](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.468.6639&rep=rep1&type=pdf)

**MATLAB voicebox implementation - MMSE noise estimation.** [HERE](http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/doc/voicebox/estnoiseg.html)

**Romanin, M., E. Marchetto & F. Avanzini** (2009): A spectral subtraction rule for real-time DSP implementation of noise reduction in speech signals. - Proc. 12th Conf. DAFx-09, pages 235-239. - [HERE](http://dafx09.como.polimi.it/proceedings/papers/paper_49.pdf)

**Schmitt, S., M. Sandrock & J. Cronemeyer** (2002): Single channel noise reduction for hands free operation in automotive environments. - AES 112th Convention, Munich 2002 May 11-14. - [HERE](http://123.physics.ucdavis.edu/week_5_files/filters/noise_reduction.pdf)

**Sohn, J. & W. Sung**(): A voice activity detector employing soft decision based noise spectrum adaptation. - [HERE](http://ai2-s2-pdfs.s3.amazonaws.com/c09e/03dc880c9bb1762b2208f456e5689a97dadb.pdf)

 