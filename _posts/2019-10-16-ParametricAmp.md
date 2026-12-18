---
title: "Characterizing a Parametric Amplifier"
author: Ziyu Tao
description: "A concise tutorial on pump optimization, gain mapping, and noise-temperature estimation for a flux-pumped parametric amplifier."
date: 2019-10-23
categories: [SQC]
tags: [SQC]
math: true
pin: false
---

## 1. Experimental parameters

A flux-pumped parametric amplifier is controlled by a static flux bias and an AC pump:

$$
\Phi(t)=\Phi_{\mathrm{DC}}
+\Delta\Phi\cos(\omega_p t).
$$

A typical setup contains two control lines:

- a DC source connected to the flux-bias (Z) line;
- a microwave source connected to the pump line.

The primary pump parameters are:

- **flux bias** $\Phi_{\mathrm{DC}}$, or the corresponding bias voltage;
- **pump frequency** $f_p$;
- **pump power** $P_p$.

The signal frequency and input power should be calibrated independently with the pump disabled.

### 1.1 Choosing the pump frequency

First, choose a flux bias that places the operating band of the amplifier near the desired signal frequency $f_s$.

For a degenerate three-wave-mixing configuration, the pump is applied near twice the signal frequency:

$$
f_p \simeq 2f_s.
$$

A small detuning may be useful when direct conversion to a near-zero intermediate frequency degrades mixer performance. For example,

$$
f_s=6.600\ \mathrm{GHz},
\qquad
f_p=13.203\ \mathrm{GHz}.
$$

The optimum frequency depends on the amplifier bandwidth, dispersion, readout chain, and mixer configuration. It should therefore be determined experimentally rather than inferred from this example.

### 1.2 Mapping the operating region

At fixed $f_s$ and $f_p$, sweep the flux bias and pump power. At each point, measure both the amplified signal and its fluctuations.

The resulting two-dimensional maps identify regions that provide high gain without excessive noise or instability.

A suitable operating point should provide:

- sufficient gain for the downstream receiver chain;
- low added noise;
- stable operation without self-oscillation;
- adequate bandwidth and dynamic range;
- operation below the amplifier compression point.

The practical selection rule is therefore:

> Maximize useful gain while minimizing added noise and preserving stability.

## 2. Gain and effective noise temperature

For each pump setting, acquire repeated measurements with the pump on and off. Let $A_1$ and $A_0$ denote the corresponding measured amplitudes. Their sample means and standard deviations are written as $E(A_i)$ and $D(A_i)$.

If amplitude is stored in linear units, the amplitude gain is

$$
G_A=\frac{E(A_1)}{E(A_0)}.
$$

If the measured signal is already expressed in decibels, the gain is obtained by subtraction:

$$
G_{\mathrm{dB}}
=
E(A_1)_{\mathrm{dB}}
-
E(A_0)_{\mathrm{dB}}.
$$

For a power gain, conversion to a linear ratio gives

$$
G=10^{G_{\mathrm{dB}}/10}.
$$

The relative noise variance is estimated from the measured standard deviations:

$$
\alpha
=
\left[
\frac{D(A_1)}{D(A_0)}
\right]^2.
$$

Under the simplified noise-visibility model used here, the input-referred effective noise temperature is

$$
T_{\mathrm{eff}}
=
\frac{T_{\mathrm{HEMT}}}{G}
(\alpha-1),
$$

where $T_{\mathrm{HEMT}}$ is the effective noise temperature of the following HEMT amplifier. Setting

$$
T_{\mathrm{HEMT}}=2\ \mathrm{K}
$$

reproduces the estimator used in the original analysis.

This result is an operational estimate rather than a complete quantum-noise calibration. It assumes that the receiver noise and measurement bandwidth remain unchanged between the pump-on and pump-off acquisitions.

Cable loss, impedance mismatch, gain drift, image-band noise, and the distinction between phase-sensitive and phase-preserving amplification can all affect the inferred value. Quantitative added-noise measurements require calibration of the complete input chain using an appropriate method such as a Y-factor measurement, a calibrated noise source, or shot-noise thermometry.

## 3. Python analysis

The following Python 3 implementation is independent of a specific data-acquisition system.

Each two-dimensional array has the shape

```text
(number of pump powers, number of flux-bias values)
```

Pump-off references may be scalars, one-dimensional traces, or two-dimensional arrays, provided that NumPy can broadcast them to the pump-on map.

```python
from dataclasses import dataclass

import matplotlib.pyplot as plt
import numpy as np
from numpy.typing import ArrayLike, NDArray


@dataclass(frozen=True)
class ParampResult:
    """Results of a parametric-amplifier parameter sweep."""

    gain_db: NDArray[np.float64]
    gain_linear: NDArray[np.float64]
    noise_temperature_k: NDArray[np.float64]
    optimal_mask: NDArray[np.bool_]


def analyze_paramp(
    mean_on_db: ArrayLike,
    mean_off_db: ArrayLike,
    std_on: ArrayLike,
    std_off: ArrayLike,
    *,
    hemt_noise_temperature_k: float = 2.0,
    gain_correction_db: float = 0.0,
    minimum_gain_db: float = 15.0,
    maximum_noise_temperature_k: float = 0.5,
) -> ParampResult:
    """Estimate gain and effective input-referred noise temperature.

    Parameters
    ----------
    mean_on_db, mean_off_db
        Mean signal levels, in dB, measured with the pump on and off.

    std_on, std_off
        Standard deviations measured with the pump on and off. These
        quantities must be expressed in the same linear units.

    hemt_noise_temperature_k
        Effective noise temperature of the following HEMT amplifier.

    gain_correction_db
        Optional calibrated correction applied before conversion to
        linear power gain. Use -3 dB only when an independently
        justified 3 dB correction is required by the measurement chain.

    minimum_gain_db
        Minimum acceptable measured gain.

    maximum_noise_temperature_k
        Maximum acceptable effective noise temperature.
    """
    mean_on_db = np.asarray(mean_on_db, dtype=float)
    mean_off_db = np.asarray(mean_off_db, dtype=float)
    std_on = np.asarray(std_on, dtype=float)
    std_off = np.asarray(std_off, dtype=float)

    if hemt_noise_temperature_k <= 0:
        raise ValueError(
            "hemt_noise_temperature_k must be positive"
        )

    if np.any(std_off <= 0):
        raise ValueError(
            "std_off must contain only positive values"
        )

    gain_db = mean_on_db - mean_off_db

    gain_linear = 10.0 ** (
        (gain_db + gain_correction_db) / 10.0
    )

    alpha = np.square(std_on / std_off)

    noise_temperature_k = (
        hemt_noise_temperature_k
        * (alpha - 1.0)
        / gain_linear
    )

    valid = (
        np.isfinite(gain_db)
        & np.isfinite(noise_temperature_k)
    )

    optimal_mask = (
        valid
        & (gain_db >= minimum_gain_db)
        & (noise_temperature_k >= 0.0)
        & (
            noise_temperature_k
            <= maximum_noise_temperature_k
        )
    )

    return ParampResult(
        gain_db=gain_db,
        gain_linear=gain_linear,
        noise_temperature_k=noise_temperature_k,
        optimal_mask=optimal_mask,
    )


def plot_paramp_maps(
    flux_bias_v: ArrayLike,
    pump_power_dbm: ArrayLike,
    result: ParampResult,
) -> tuple[plt.Figure, np.ndarray]:
    """Plot the gain and effective noise-temperature maps."""
    flux_bias_v = np.asarray(flux_bias_v, dtype=float)
    pump_power_dbm = np.asarray(
        pump_power_dbm,
        dtype=float,
    )

    expected_shape = (
        pump_power_dbm.size,
        flux_bias_v.size,
    )

    if result.gain_db.shape != expected_shape:
        raise ValueError(
            f"Map shape {result.gain_db.shape} does not match "
            f"(pump power, flux bias) = {expected_shape}."
        )

    bias_grid, power_grid = np.meshgrid(
        flux_bias_v,
        pump_power_dbm,
    )

    figure, axes = plt.subplots(
        1,
        2,
        figsize=(11, 4),
        constrained_layout=True,
    )

    maps = (
        (result.gain_db, "Gain", "dB"),
        (
            result.noise_temperature_k,
            "Effective noise temperature",
            "K",
        ),
    )

    for axis, (values, title, unit) in zip(axes, maps):
        image = axis.pcolormesh(
            bias_grid,
            power_grid,
            values,
            shading="auto",
            cmap="viridis",
        )

        axis.scatter(
            bias_grid[result.optimal_mask],
            power_grid[result.optimal_mask],
            s=24,
            facecolors="none",
            edgecolors="white",
            linewidths=0.8,
            label="candidate operating point",
        )

        axis.set(
            xlabel="Flux-bias voltage (V)",
            ylabel="Pump power (dBm)",
            title=title,
        )

        figure.colorbar(image, ax=axis, label=unit)

    return figure, axes
```

Example usage:

```python
result = analyze_paramp(
    mean_on_db,
    mean_off_db,
    std_on,
    std_off,
    hemt_noise_temperature_k=2.0,
    gain_correction_db=-3.0,
    minimum_gain_db=15.0,
    maximum_noise_temperature_k=0.5,
)

print(
    f"Maximum gain: "
    f"{np.nanmax(result.gain_db):.2f} dB"
)

print(
    f"Candidate operating points: "
    f"{np.count_nonzero(result.optimal_mask)}"
)

figure, axes = plot_paramp_maps(
    flux_bias_v,
    pump_power_dbm,
    result,
)

plt.show()
```

The `-3 dB` correction in this example reproduces the correction used in the original analysis. It should be removed or changed unless it is supported by an independent calibration.

The implementation deliberately does not clip negative or large noise-temperature estimates. These values are diagnostically useful:

- a negative estimate commonly indicates calibration drift or failure of the simplified model;
- a large estimate may identify an unstable or excessively noisy pump region.

Display limits may be applied when plotting, but the raw values should be retained for analysis.

## 4. Recommended measurement procedure

1. Disable the pump and calibrate the signal path, measurement bandwidth, and reference noise.
2. Select a flux bias that places the amplifier band near $f_s$.
3. Set $f_p$ near the mixing condition required by the device, such as $f_p\simeq2f_s$ for the configuration considered here.
4. Sweep flux bias and pump power while recording repeated pump-on and pump-off measurements.
5. Calculate the gain, relative noise variance, and effective noise-temperature map.
6. Reject operating points that oscillate, compress, drift, or fail the bandwidth requirement.
7. Select a robust point inside the acceptable region rather than a sharp optimum at its boundary.
8. Recalibrate after changing the frequency, cabling, attenuation, or cryogenic conditions.