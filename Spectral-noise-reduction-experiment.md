# This page is a platform for the discussion on how to potentially implement a good noise reduction for the mchF

Noise reduction is a pretty complex task. The mcHF already has a working noise reduction (based on the least mean squares algorithm LMS, also called a Wiener filter), which is useful in some situations. In most situations, however, this noise reduction tends to produce more additional unwanted noise than reducing the noise. This subsequently leads to an unnatural sound like somebody shouting into a pipe (which is not due to the specific implementation of the LMS noise reduction on the mcHF, but a general feature of ALL implementations of this kind of noise reduction).

Thus, there is a longstanding wish to add a really good state-of-the-art noise reduction to the mcHF. What are the design goals for such a noise reduction?

1. Noise reduction should improve the Signal-to-Noise-Ratio of a signal by taking some of the noise out and leaving the speech signal inside the signal.
1. A noise reduction cannot improve a signal with a very low SNR. Thus applying noise reduction to a very low quality signal does not improve the signal.
1. Signal quality should remain approximately the same without distortion or "musical tones".

