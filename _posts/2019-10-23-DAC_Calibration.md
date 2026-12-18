---
title: "DAC Calibration referenced from UCSB"
author: Ziyu Tao
description: "about legacy board"
date: 2019-12-25
categories: [SQC, calibration]
tags: [calibration]
math: true
---

## Device

The board requires a microwave source (to supply the carrier $f_c$) and a digital oscilloscope for test.

- DAC board,

- spectrum analyzer

- digital sampling oscilloscope (tektronixDSA8300y)

## Script and operation

Script: GHz_DAC_calibrate.py, which imports server\ghzdac.

### Pulse calibration

Connect the board output to the RF input of the spectrum analyzer and run the first step. The script iterates automatically to find the optimal value that minimizes the spurious peaks outside the target waveform.

Connect the board output to oscilloscope channel CH1 and the board trigger to the Trigger direct input on the adjacent right-hand port to acquire the waveform.

The horizontal_position parameter of ghzdac\calibrate shifts the waveform to the center for easier inspection.

Assess the IQ synchronization from the waveform; if it is poor, re-run bringup repeatedly. When only a coarse measurement is required in routine experiments, an ordinary oscilloscope connected to the IQ outputs is sufficient.

### Zero calibration

### Sideband calibration

Both require only the oscilloscope. After setting the parameters in the script interface, the calibration can be run directly; it is time-consuming.

The sideband calibration amounts to a sweep over a frequency range, with the board applying the sideband at each frequency point and recording the resulting response; the final result is therefore a plot of multiple traces.


## Modeling DAC

For a continuous time-dependent signal $f(t)$, the DAC samples it at a fixed interval (the inverse of the sampling rate):

$$
f_n = f(n\Delta)
$$


## IQ mixer

The output of an IQ mixer is

$$
g(t)=I \cos \left(2 \pi f_{\mathrm{c}} t\right)+Q \sin \left(2 \pi f_{\mathrm{c}} t\right)
$$

For sideband mixing, setting $I = a \cos(2\pi f_{sb} t),Q=-a\sin(2\pi f_{sb} t)$ gives

$$
g(t) = a \cos(2\pi (f_c + f_{sb})t)
$$

where the DAC board provides the IQ components and the microwave source provides $f_c$. This enables fast, flexible control of the waveform while avoiding qubit excitation by the carrier $f_c$. Because the IQ zero point is not always well calibrated (zero calibration), signals that should be off are partially turned on, so the microwave source leaks throughout the pulse. If no sideband is applied, or the sideband is very small, the signal frequency equals the carrier frequency and the leaked signal affects the qubit.

Note: during experiments, $f_c$ must not be too close to the qubit frequency; otherwise carrier leakage affects the qubit.

A real IQ mixer is imperfect: its I and Q amplitudes are unequal and their phase difference deviates from $\pi/2$, so additional calibration is required.



## Calibration procedure

The calibration workflow is as follows:

**Zero calibration at a fixed carrier frequency** (typically 6 GHz).

The output of the microwave chain is plugged into the spectrum analyzer. The DAC A and B values are adjusted so that the output measured by the spectrum analyzer in a very narrow band around the carrier frequency becomes minimal (typically −50 dBm).

**Impulse response**. The microwave source is kept at the same frequency. First the DAC outputs are kept at the zero value determined in the last step. The output signal is measured with the sampling scope to determine the DC baseline. Then one DAC A sample is set to a high value. The signal recorded by the sampling scope is the impulse response of the microwave chain with respect to channel A. The same is done for DAC B.

**Full zero calibration.** The zero calibration is now done for the whole carrier frequency range we want to calibrate.

**Sideband calibration.** A sideband signal at frequency $\Delta f$ is output by the DACs. In the same way as for the zero calibration, the amplitude at $f-\Delta f$ ($f$ being the carrier frequency) is monitored with the spectrum analyzer. We now add an opposite sideband and adjust its complex amplitude so that the amplitude measured at $f-\Delta f$ becomes minimal. In this step the DAC outputs are already corrected for the zero offset and the impulse response (see below).

The zero calibration is split so that the impulse response can be measured first; this way no cables have to be switched between the two longest parts (full zero calibration and sideband calibration), and they can be run over lunch or overnight.

The calibrations can also be done individually. This is useful because the pulse calibration is less critical and drifts less than the zero and sideband calibration, so the spectrum analyzer is needed only most of the time.

The spectrum analyzer is set to a very narrow band (typically 1 kHz) to reduce noise. Thus, the DAC board, the microwave source and the spectrum analyzer have to be phase locked, or the spectrum analyzer will not measure on the peak. So be sure the spectrum analyzer and the microwave source are locked to the clock source!


## Reference

- Numeric Correction of the GHz DAC chain, Max Hofheinz.

