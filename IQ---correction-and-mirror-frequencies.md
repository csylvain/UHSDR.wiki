### Text and figures © DD4WH, under GNU GPLv3
Sometimes understanding where the rejected mirror frequencies are located can be slightly confusing. I want to try to shed light on how and where to find the mirror frequencies which are normally strongly rejected (up to 65dB) by the automatic or manual IQ amplitude and phase correction.

First, in order to see the mirror frequencies, you have to switch off Auto IQ correction in the menu and you have to strongly adjust the manual IQ amplitude and phase correction to wrong values (very high or very low values). For being able to do this, go to the 80m band. After setting these values to wrong values, you can choose any band to do further experiments.

Second, look for a strong carrier signal on the band of interest (with no signals around this strong signal +-30kHz) or (better) inject a strong signal with a signal generator.

Third, switch demod mode to SAM (this is a trick, so that the carrier is being caught by the SAM PLL as soon it is in the filter passband: in this case the small frequency display very accurately displays your carrier frequency or the mirror frequency depending on whatever you have in the passband)

F(rx) = receive frequency = frequency of the desired signal
--> this is the strong signal visible in the spectrum display / waterfall

F(lo) = local oscillator frequency (if you set the display to magnify 1x, then this is the central frequency in the display)

IF = intermediate frequency = Xlate frequency (you can set this to -6kHz, +6kHz, -12kHz or +12kHz; in this example I use -12kHz)

F(mi) = mirror frequency (this is the frequency where we can find the undesired mirror of the signal that we inject/listen too)

You can calculate the mirror frequency by:

F(mi) = F(rx) - 2 * IF

Attention!  Use the right sign of IF.

I will give you an example:

IF = -12k [ie. if you set magnify to 1x, the reception passband is to the right of the centre of the spectrum/waterfall display]

F(rx) = 3774k

then you can calculate the mirror frequency as F(mi) = 3774k - 2 * (-12k) = 3798kHz

SOMETHING IMPORTANT:

It can be very confusing, if you tune exactly to the signal = F(rx)

If you do that, you can see the mirror in the spectrum/waterfall display (as a large peak almost as big as the real signal), BUT:

now it seems it is located at  

F(rx) + 2* IF = 3774k + 2 * (-12k) = 3750k (in our example)

BUT this signal is moving mirrorwise around the local oscillator frequency, when you retune and try to tune to the mirror! It is moving in the opposite direction of all other "real" signals. Use a low tune step (e.g. 10Hz) in order to experience this.

It is only when you tune to the real mirror frequency

F(mi) = 3774k - 2 * (-12) = 3798kHz

that you are able to catch the mirror and have it in your passband and demodulate it or measure its frequency.


REMEMBER: all of this can only be seen, when your IQ-correction is not working correctly or has been purposely set to weird values. In normal operation either keep Auto-IQ-correction ON or adjust IQ amplitude and IQ phase correction values so that the mirror signal is minimized (should be possible to achieve 60-65dB of attenuation depending on the hardware you use)

Have fun with experimenting!


[Figure where the three signals can be seen: Signal = F(rx), CF = F(lo), Image = F(mirror)](http://www.wb5rvz.com/sdr/RXTX_V6_3/image_rejection_hints.htm)