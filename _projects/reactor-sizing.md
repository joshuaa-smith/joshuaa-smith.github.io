---
layout: page
title: Chemical Reactor Sizing and Sensitivity Analysis
description: MATLAB model comparing the volume and residence time of ideal continuously stirred tank reactors and plug-flow reactors.
---

## Objective

I built this MATLAB calculator to compare continuous stirred-tank reactors (CSTRs) and plug-flow reactors (PFRs) and see how operating conditions affect the volume required to reach a target conversion.

## Model

The model assumes steady-state, isothermal operation, constant volumetric flow, and irreversible first-order kinetics. It uses perfect mixing for the CSTR and ideal plug flow for the PFR.

$$
\begin{aligned}
V_{\mathrm{CSTR}} &= \frac{\dot{V}X_A}{k(1-X_A)} \\
V_{\mathrm{PFR}} &= -\frac{\dot{V}}{k}\ln(1-X_A) \\
\tau &= \frac{V}{\dot{V}}
\end{aligned}
$$

Here, $\dot{V}$ is the volumetric flow rate, _Xₐ_ is fractional conversion, _k_ is the first-order rate constant, _V_ is reactor volume, and _τ_ is residence time.

## Method and verification

The script validates user inputs, calculates volume and residence time, and plots how reactor volume changes when conversion, flow rate, or the rate constant varies one at a time. The closed-form equations reproduce the benchmark below. The repository README documents the script’s input-validation checks.

## Results

At 80% conversion, a flow rate of 33 L/min, and a rate constant of 0.2 min⁻¹, the model gives:

| Parameter      |   CSTR |       PFR |
| -------------- | -----: | --------: |
| Reactor volume |  660 L |  265.56 L |
| Residence time | 20 min | 8.047 min |

For this case, the PFR requires about 59.76% less volume. Both volumes increase nonlinearly with conversion, with the CSTR volume rising more sharply. At fixed conversion, volume scales directly with flow rate and inversely with the rate constant. Inlet concentration cancels from the sizing equations under the first-order assumption.

![The MATLAB conversion plot shows both reactor volumes rising from zero, with the CSTR curve increasing more sharply than the PFR curve at high conversion.]({{ '/assets/img/reactor-sizing/volume_vs_conversion.png' | relative_url }})

## Limitations

The calculator is an educational model for ideal reactors. Physical reactor design requires additional analysis of effects such as heat transfer, pressure drop, and nonideal flow.

## Source code

[View the MATLAB code and project documentation on GitHub](https://github.com/joshuaa-smith/chemical-reactor-sizing) · [Open in MATLAB Online](https://matlab.mathworks.com/open/github/v1?repo=joshuaa-smith/chemical-reactor-sizing)
