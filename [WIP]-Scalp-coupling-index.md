# Method

The scalp coupling index is a quality check to assess the correlation between the two wavelength channels in the cardiac band. It is originally described in [1]. It is applied separately to each pair and comprises the following steps:
* the signal is bandpass-filtered to keep only the cardiac band. In [1], they use a rather wide band of [0.5 - 2.5] Hz, but this can be left to the user to define.
* amplitude normalization
* SCI computation = absolute cross-correlation value at 0-time lag

For in-phase and counter-phase identical waveforms SCI=1, whereas SCI=0 for totally uncorrelated signals, eg where there is only noise in both channels.
A threshold of SCI > 0.75 is recommended by the authors in [1].

# Implementation

**Input**: fNIRS time-series

**Parameters**: bandpass window to extract the cardiac band (Hz)

**Ouput**: SCI map

<img src="./images/nst_SCI_process_panel.png" alt="SCI process panel"/>

<img src="./images/nst_SCI_motor_map.png" alt="SCI motor"/>

<img src="./images/nst_SCI_motor_signal_high.png" alt="SCI signal motor"/>

<img src="./images/nst_SCI_motor_signal_low.png" alt="SCI signal motor"/>

The the SCI map can be thresholded by [TODO FIND Brainstorm tool] and applied to the channelFlags by [TODO FIND Brainstorm tool]

[1] [Pollonini L., Olds C., Abaya H., Bortfeld H., Beauchamp M.S., Oghalai J.S., _Auditory cortex activation to natural speech and simulated cochlear implant speech measured with functional near-infrared spectroscopy._, Hear Res. 2014 Mar;309:84-93. doi: 10.1016/j.heares.2013.11.007. Epub 2013 Dec 14.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3939048/)

