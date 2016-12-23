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

# Menu Overview (Automatically Generated)
We will improve the generation process for the documentation below so that it will become the reference documentation for the menu entries straight from code! Do not comment or change anything below in the Wiki itself. 


[//]: # (                                                             ) 
[//]: # ( WARNING: generated data!  DO NOT EDIT MANUALLY ! ! !        )
[//]: # (                                                             )
[//]: # ( generated from  <${BUILD_ID}>  at  2016-12-23T11:46:52  by  ui_menu_graph.py )
[//]: # (                                                             )
[//]: # ( mcHF SDR TRX - Menue Structure Diagram as MarkDown-Table    )
[//]: # (                                                             )
[//]: # ( see <https://help.github.com/categories/writing-on-github/> )
[//]: # (                                                             )
    
## Menue MENU_CONF 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_CONF | CONFIG_FREQ_MEM_LIMIT_RELAX  | Save Out-Of-Band Freq. | 
| MENU_CONF | CONFIG_TX_OUT_ENABLE  | TX on Out-Of-Band Freq. | 
| MENU_CONF | CONFIG_TX_DISABLE  | Transmit Disable | 
| MENU_CONF | CONFIG_AUDIO_MAIN_SCREEN_MENU_SWITCH  | Menu SW on TX disable | 
| MENU_CONF | CONFIG_MUTE_LINE_OUT_TX  | TX Mute LineOut | 
| MENU_CONF | CONFIG_TXRX_SWITCH_AUDIO_MUTE  | TX Initial Muting Time | 
| MENU_CONF | CONFIG_MAX_VOLUME  | Max Volume | 
| MENU_CONF | CONFIG_MAX_RX_GAIN  | Max RX Gain (0=Max) | 
| MENU_CONF | CONFIG_BEEP_ENABLE  | Key Beep | 
| MENU_CONF | CONFIG_BEEP_FREQ  | Beep Frequency | 
| MENU_CONF | CONFIG_BEEP_VOLUME  | Beep Volume | 
| MENU_CONF | CONFIG_CAT_ENABLE  | CAT Mode | 
| MENU_CONF | CONFIG_CAT_IN_SANDBOX  | CAT Running In Sandbox | 
| MENU_CONF | CONFIG_CAT_XLAT  | CAT-IQ-FREQ-XLAT | 
| MENU_CONF | CONFIG_XVTR_OFFSET_MULT  | XVTR Offs/Mult | 
| MENU_CONF | CONFIG_XVTR_FREQUENCY_OFFSET  | XVTR Offset | 
| MENU_CONF | CONFIG_STEP_SIZE_BUTTON_SWAP  | Step Button Swap | 
| MENU_CONF | CONFIG_BAND_BUTTON_SWAP  | Band+/- Button Swap | 
| MENU_CONF | MENU_REVERSE_TOUCHSCREEN  | Reverse Touchscreen | 
| MENU_CONF | CONFIG_VOLTMETER_CALIBRATION  | Voltmeter Cal. | 
| MENU_CONF | CONFIG_FREQUENCY_CALIBRATE  | Freq. Calibrate | 
| MENU_CONF | CONFIG_RF_FWD_PWR_NULL  | Pwr. Det. Null | 
| MENU_CONF | CONFIG_FWD_REV_SENSE_SWAP  | FWD/REV ADC Swap. | 
| MENU_CONF | CONFIG_80M_RX_IQ_GAIN_BAL  | RX IQ Balance (80m) | 
| MENU_CONF | CONFIG_80M_RX_IQ_PHASE_BAL  | RX IQ Phase   (80m) | 
| MENU_CONF | CONFIG_10M_RX_IQ_GAIN_BAL  | RX IQ Balance (10m) | 
| MENU_CONF | CONFIG_10M_RX_IQ_PHASE_BAL  | RX IQ Phase   (10m) | 
| MENU_CONF | CONFIG_80M_TX_IQ_GAIN_BAL  | TX IQ Balance (80m) | 
| MENU_CONF | CONFIG_80M_TX_IQ_PHASE_BAL  | TX IQ Phase   (80m) | 
| MENU_CONF | CONFIG_10M_TX_IQ_GAIN_BAL  | TX IQ Balance (10m) | 
| MENU_CONF | CONFIG_10M_TX_IQ_PHASE_BAL  | TX IQ Phase   (10m) | 
| MENU_CONF | CONFIG_DSP_NR_DECORRELATOR_BUFFER_LENGTH  | DSP NR BufLen | 
| MENU_CONF | CONFIG_DSP_NR_FFT_NUMTAPS  | DSP NR FFT NumTaps | 
| MENU_CONF | CONFIG_DSP_NR_POST_AGC_SELECT  | DSP NR Post-AGC | 
| MENU_CONF | CONFIG_DSP_NOTCH_CONVERGE_RATE  | DSP Notch ConvRate | 
| MENU_CONF | CONFIG_DSP_NOTCH_DECORRELATOR_BUFFER_LENGTH  | DSP Notch BufLen | 
| MENU_CONF | CONFIG_DSP_NOTCH_FFT_NUMTAPS  | DSP Notch FFTNumTap | 
| MENU_CONF | CONFIG_AGC_TIME_CONSTANT  | NB AGC T/C (<=Slow) | 
| MENU_CONF | CONFIG_RESET_SER_EEPROM  | Reset Config EEPROM | 
 
## Menue MENU_FILTER 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_FILTER | MENU_FP_SSB_01  | SSB Filter 1 | 
| MENU_FILTER | MENU_FP_SSB_02  | SSB Filter 2 | 
| MENU_FILTER | MENU_FP_SSB_03  | SSB Filter 3 | 
| MENU_FILTER | MENU_FP_SSB_04  | SSB Filter 4 | 
| MENU_FILTER | MENU_FP_CW_01  | CW Filter 1 | 
| MENU_FILTER | MENU_FP_CW_02  | CW Filter 2 | 
| MENU_FILTER | MENU_FP_CW_03  | CW Filter 3 | 
| MENU_FILTER | MENU_FP_CW_04  | CW Filter 4 | 
| MENU_FILTER | MENU_FP_AM_01  | AM Filter 1 | 
| MENU_FILTER | MENU_FP_AM_02  | AM Filter 2 | 
| MENU_FILTER | MENU_FP_AM_03  | AM Filter 3 | 
| MENU_FILTER | MENU_FP_AM_04  | AM Filter 4 | 
| MENU_FILTER | MENU_FP_SAM_01  | SAM Filter 1 | 
| MENU_FILTER | MENU_FP_SAM_02  | SAM Filter 2 | 
| MENU_FILTER | MENU_FP_SAM_03  | SAM Filter 3 | 
| MENU_FILTER | MENU_FP_SAM_04  | SAM Filter 4 | 
| MENU_FILTER | CONFIG_AM_TX_FILTER_DISABLE  | AM  TX Audio Filter | 
| MENU_FILTER | CONFIG_SSB_TX_FILTER  | SSB TX Audio Filter2 | 
 
## Menue MENU_BASE 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_BASE | MENU_SSB_AUTO_MODE_SELECT  | LSB/USB Auto Select | 
| MENU_BASE | MENU_DIGI_DISABLE  | Digital Modes | 
| MENU_BASE | MENU_CW_DISABLE  | CW Mode | 
| MENU_BASE | MENU_AM_DISABLE  | AM Mode | 
| MENU_BASE | MENU_DEMOD_SAM  | SyncAM Mode | 
| MENU_BASE | MENU_FM_MODE_ENABLE  | FM Mode | 
| MENU_BASE | MENU_FM_GEN_SUBAUDIBLE_TONE  | FM Sub Tone Gen | 
| MENU_BASE | MENU_FM_DET_SUBAUDIBLE_TONE  | FM Sub Tone Det | 
| MENU_BASE | MENU_FM_TONE_BURST_MODE  | FM Tone Burst | 
| MENU_BASE | MENU_FM_DEV_MODE  | FM Deviation | 
| MENU_BASE | MENU_AGC_MODE  | AGC Mode | 
| MENU_BASE | MENU_RF_GAIN_ADJ  | RF Gain | 
| MENU_BASE | MENU_CUSTOM_AGC  | Custom AGC (+=Slower) | 
| MENU_BASE | MENU_CODEC_GAIN_MODE  | RX Codec Gain | 
| MENU_BASE | MENU_NOISE_BLANKER_SETTING  | RX NB Setting | 
| MENU_BASE | MENU_RX_FREQ_CONV  | RX/TX Freq Xlate | 
| MENU_BASE | MENU_MIC_LINE_MODE  | Mic/Line Select | 
| MENU_BASE | MENU_MIC_GAIN  | Mic Input Gain | 
| MENU_BASE | MENU_LINE_GAIN  | Line Input Gain | 
| MENU_BASE | MENU_TX_COMPRESSION_LEVEL  | TX Audio Compress | 
| MENU_BASE | MENU_ALC_RELEASE  | TX ALC Release Time | 
| MENU_BASE | MENU_ALC_POSTFILT_GAIN  | TX ALC Input Gain | 
| MENU_BASE | MENU_DSP_NR_STRENGTH  | DSP NR Strength | 
| MENU_BASE | MENU_TCXO_MODE  | TCXO Off/On/Stop | 
| MENU_BASE | MENU_TCXO_C_F  | TCXO Temp. (C/F) | 
| MENU_BASE | MENU_BACKUP_CONFIG  | Backup Config | 
| MENU_BASE | MENU_RESTORE_CONFIG  | Restore Config | 
| MENU_BASE | MENU_RESTART_CODEC  | Restart Codec | 
 
## Menue MENU_TOP 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_TOP | MENU_BASE  | Standard Menu | 
| MENU_TOP | MENU_CONF  | Configuration Menu | 
| MENU_TOP | MENU_DISPLAY  | Display Menu | 
| MENU_TOP | MENU_CW  | CW Mode Settings | 
| MENU_TOP | MENU_FILTER  | Filter Selection | 
| MENU_TOP | MENU_POW  | PA Configuration | 
| MENU_TOP | MENU_SYSINFO  | System Info | 
| MENU_TOP | MENU_DEBUG  | Debug/Exper. Settings | 
 
## Menue MENU_POW 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_POW | CONFIG_TUNE_POWER_LEVEL  | Tune Power Level | 
| MENU_POW | CONFIG_TUNE_TONE_MODE  | Tune Tone (SSB) | 
| MENU_POW | CONFIG_REDUCE_POWER_ON_LOW_BANDS  | Reduce Power on Low Bands | 
| MENU_POW | CONFIG_CW_PA_BIAS  | CW PA Bias (If >0 ) | 
| MENU_POW | CONFIG_PA_BIAS  | PA Bias | 
| MENU_POW | CONFIG_2200M_5W_ADJUST  | 2200m 5W PWR Adjust | 
| MENU_POW | CONFIG_630M_5W_ADJUST  | 630m  5W PWR Adjust | 
| MENU_POW | CONFIG_160M_5W_ADJUST  | 160m  5W PWR Adjust | 
| MENU_POW | CONFIG_80M_5W_ADJUST  | 80m   5W PWR Adjust | 
| MENU_POW | CONFIG_60M_5W_ADJUST  | 60m   5W PWR Adjust | 
| MENU_POW | CONFIG_40M_5W_ADJUST  | 40m   5W PWR Adjust | 
| MENU_POW | CONFIG_30M_5W_ADJUST  | 30m   5W PWR Adjust | 
| MENU_POW | CONFIG_20M_5W_ADJUST  | 20m   5W PWR Adjust | 
| MENU_POW | CONFIG_17M_5W_ADJUST  | 17m   5W PWR Adjust | 
| MENU_POW | CONFIG_15M_5W_ADJUST  | 15m   5W PWR Adjust | 
| MENU_POW | CONFIG_12M_5W_ADJUST  | 12m   5W PWR Adjust | 
| MENU_POW | CONFIG_10M_5W_ADJUST  | 10m   5W PWR Adjust | 
| MENU_POW | CONFIG_6M_5W_ADJUST  | 6m    5W PWR Adjust | 
| MENU_POW | CONFIG_4M_5W_ADJUST  | 4m    5W PWR Adjust | 
| MENU_POW | CONFIG_2M_5W_ADJUST  | 2m    5W PWR Adjust | 
| MENU_POW | CONFIG_70CM_5W_ADJUST  | 70cm  5W PWR Adjust | 
| MENU_POW | CONFIG_23CM_5W_ADJUST  | 23cm  5W PWR Adjust | 
| MENU_POW | CONFIG_2200M_FULL_POWER_ADJUST  | 2200m Full PWR Adjust | 
| MENU_POW | CONFIG_630M_FULL_POWER_ADJUST  | 630m  Full PWR Adjust | 
| MENU_POW | CONFIG_160M_FULL_POWER_ADJUST  | 160m  Full PWR Adjust | 
| MENU_POW | CONFIG_80M_FULL_POWER_ADJUST  | 80m   Full PWR Adjust | 
| MENU_POW | CONFIG_60M_FULL_POWER_ADJUST  | 60m   Full PWR Adjust | 
| MENU_POW | CONFIG_40M_FULL_POWER_ADJUST  | 40m   Full PWR Adjust | 
| MENU_POW | CONFIG_30M_FULL_POWER_ADJUST  | 30m   Full PWR Adjust | 
| MENU_POW | CONFIG_20M_FULL_POWER_ADJUST  | 20m   Full PWR Adjust | 
| MENU_POW | CONFIG_17M_FULL_POWER_ADJUST  | 17m   Full PWR Adjust | 
| MENU_POW | CONFIG_15M_FULL_POWER_ADJUST  | 15m   Full PWR Adjust | 
| MENU_POW | CONFIG_12M_FULL_POWER_ADJUST  | 12m   Full PWR Adjust | 
| MENU_POW | CONFIG_10M_FULL_POWER_ADJUST  | 10m   Full PWR Adjust | 
| MENU_POW | CONFIG_6M_FULL_POWER_ADJUST  | 6m    Full PWR Adjust | 
| MENU_POW | CONFIG_4M_FULL_POWER_ADJUST  | 4m    Full PWR Adjust | 
| MENU_POW | CONFIG_2M_FULL_POWER_ADJUST  | 2m    Full PWR Adjust | 
| MENU_POW | CONFIG_70CM_FULL_POWER_ADJUST  | 70cm  Full PWR Adjust | 
| MENU_POW | CONFIG_23CM_FULL_POWER_ADJUST  | 23cm  Full PWR Adjust | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_2200M_ADJ  | 2200m Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_630M_ADJ  | 630m Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_160M_ADJ  | 160m Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_80M_ADJ  | 80m  Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_40M_ADJ  | 40m  Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_20M_ADJ  | 20m  Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_15M_ADJ  | 15m  Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_6M_ADJ  | 6m   Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_2M_ADJ  | 2m   Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_70CM_ADJ  | 70cm Coupling Adj. | 
| MENU_POW | CONFIG_FWD_REV_COUPLING_23CM_ADJ  | 23cm Coupling Adj. | 
 
## Menue MENU_SYSINFO 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_SYSINFO | INFO_DISPLAY  | Display | 
| MENU_SYSINFO | INFO_DISPLAY_CTRL  | Disp. Controller | 
| MENU_SYSINFO | INFO_SI570  | SI570 | 
| MENU_SYSINFO | INFO_EEPROM  | EEPROM | 
| MENU_SYSINFO | INFO_TP  | Touchscreen | 
| MENU_SYSINFO | INFO_CPU  | CPU | 
| MENU_SYSINFO | INFO_FLASH  | Flash Size (kB) | 
| MENU_SYSINFO | INFO_RAM  | RAM Size (kB) | 
| MENU_SYSINFO | INFO_FW_VERSION  | Firmware | 
| MENU_SYSINFO | INFO_BUILD  | Build | 
| MENU_SYSINFO | INFO_BL_VERSION  | Bootloader | 
| MENU_SYSINFO | INFO_RFMOD  | RF Bands Mod | 
| MENU_SYSINFO | INFO_VHFUHFMOD  | V/UHF Mod | 
 
## Menue MENU_CW 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_CW | MENU_KEYER_MODE  | CW Keyer Mode | 
| MENU_CW | MENU_KEYER_SPEED  | CW Keyer Speed | 
| MENU_CW | MENU_SIDETONE_GAIN  | CW Sidetone Gain | 
| MENU_CW | MENU_SIDETONE_FREQUENCY  | CW Side/Off Freq | 
| MENU_CW | MENU_PADDLE_REVERSE  | CW Paddle Reverse | 
| MENU_CW | MENU_CW_TX_RX_DELAY  | CW TX->RX Delay | 
| MENU_CW | MENU_CW_OFFSET_MODE  | CW Freq. Offset | 
 
## Menue MENU_DEBUG 
 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_DEBUG | MENU_DEBUG_TX_AUDIO  | TX Audio via USB | 
 
## Menue MENU_DISPLAY 
 
| ID      | NR    | LABEL | 
| ------- | ----- | ----- | 
| MENU_DISPLAY | CONFIG_LCD_AUTO_OFF_MODE  | LCD Auto Blank | 
| MENU_DISPLAY | CONFIG_FREQ_STEP_MARKER_LINE  | Step Size Marker | 
| MENU_DISPLAY | CONFIG_DISP_FILTER_BANDWIDTH  | Filter BW Display | 
| MENU_DISPLAY | MENU_SPECTRUM_MODE  | Spectrum Type | 
| MENU_DISPLAY | MENU_SPECTRUM_MAGNIFY  | Spectrum Magnify | 
| MENU_DISPLAY | MENU_SPECTRUM_SIZE  | Spectrum Size | 
| MENU_DISPLAY | MENU_SPECTRUM_FILTER_STRENGTH  | Spectrum Filter | 
| MENU_DISPLAY | MENU_SPECTRUM_FREQSCALE_COLOUR  | Spec FreqScaleClr | 
| MENU_DISPLAY | MENU_SPECTRUM_CENTER_LINE_COLOUR  | Spectrum LineClr | 
| MENU_DISPLAY | CONFIG_SPECTRUM_FFT_WINDOW_TYPE  | Spectrum FFT | 
| MENU_DISPLAY | MENU_SCOPE_LIGHT_ENABLE  | Scope Light | 
| MENU_DISPLAY | MENU_SCOPE_SPEED  | Scope 1/Speed | 
| MENU_DISPLAY | MENU_SCOPE_AGC_ADJUST  | Scope AGC Adj. | 
| MENU_DISPLAY | MENU_SCOPE_TRACE_COLOUR  | Scope Trace Colour | 
| MENU_DISPLAY | MENU_SCOPE_GRID_COLOUR  | Scope Grid Colour | 
| MENU_DISPLAY | MENU_SCOPE_DB_DIVISION  | Scope Div. | 
| MENU_DISPLAY | MENU_SCOPE_NOSIG_ADJUST  | Scope NoSig Adj. | 
| MENU_DISPLAY | MENU_WFALL_SPEED  | Wfall 1/Speed | 
| MENU_DISPLAY | MENU_WFALL_COLOR_SCHEME  | Wfall Colours | 
| MENU_DISPLAY | MENU_WFALL_STEP_SIZE  | Wfall Step Size | 
| MENU_DISPLAY | MENU_WFALL_OFFSET  | Wfall Brightness | 
| MENU_DISPLAY | MENU_WFALL_CONTRAST  | Wfall Contrast | 
| MENU_DISPLAY | MENU_WFALL_NOSIG_ADJUST  | Wfall NoSig Adj. | 
| MENU_DISPLAY | MENU_S_METER  | S-Meter | 
| MENU_DISPLAY | MENU_METER_COLOUR_UP  | Meter Colour Up | 
| MENU_DISPLAY | MENU_METER_COLOUR_DOWN  | Meter Colour Down | 
| MENU_DISPLAY | MENU_DBM_DISPLAY  | dBm display | 
| MENU_DISPLAY | CONFIG_FWD_REV_PWR_DISP  | Disp. Pwr (mW) | 
 

[//]: # ( EOFILE                                                            )

 