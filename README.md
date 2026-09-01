# Analog PID Controller - LTspice Guide

This repository contains the configuration settings and circuit architectures required to simulate an analog Proportional-Integral-Derivative (PID) controller using operational amplifiers in LTspice.

## 1. Global Power & Signal Setup

All operational amplifiers (`UniversalOpamp2`) in this circuit share a single set of power rails and a common ground to ensure mathematical accuracy across all stages.

* **Positive Power:** 15V DC source connected to all `V+` (top) pins.
* **Negative Power:** -15V DC source connected to all `V-` (bottom) pins.
* **Common Ground:** The non-inverting `(+)` inputs of all op-amps, the negative terminals of all power supplies, and the signal generator must be connected to the global ground.
* **Signal Routing:** A single voltage source (`V3`) acts as the function generator. Its output branches simultaneously into the P, I, and D input stages.

## 2. Function Generator Configurations

Right-click the input voltage source (`V3`) and click **Advanced** to set up the test waveforms.

| Waveform Type | LTspice Mode | Required Parameters |
| :--- | :--- | :--- |
| **100 Hz Sine** | `SINE` | DC offset = `0`, Amplitude = `2`, Freq = `100` |
| **50 Hz Square** | `PULSE` | Vinitial = `-2.5`, Von = `2.5`, Trise = `0.0001`, Tfall = `0.0001`, Ton = `0.01`, Tperiod = `0.02`, Tdelay = `0` |
| **100 Hz Triangle** | `PULSE` | Vinitial = `-2`, Von = `2`, Trise = `0.005`, Tfall = `0.005`, Ton = `0`, Tperiod = `0.01`, Tdelay = `0` |

## 3. Circuit Stage Architectures

Each stage receives the raw input wave, processes it independently, and outputs the result to the final summing amplifier.

* **Proportional (P) Stage:** Inverting amplifier.
  * Input Resistor: 10 kΩ
  * Feedback Resistor: 10 kΩ
* **Integral (I) Stage:** Active integrator with anti-drift protection.
  * Input Resistor: 15 kΩ
  * Feedback Capacitor: 0.1 µF
  * Anti-Drift Resistor: 1 MΩ (placed perfectly parallel to the feedback capacitor)
* **Derivative (D) Stage:** Practical differentiator with high-frequency filtering.
  * Input Damping Resistor: 100 Ω (in series with the capacitor)
  * Input Capacitor: 0.1 µF
  * Feedback Resistor: 15 kΩ
* **Final PID Summing Stage:** 4th op-amp configured as a 3-channel inverting summer.
  * Input Resistors: Three 10 kΩ resistors (one connected to the P output, one to the I output, one to the D output). The right legs of all three merge into the inverting `(-)` pin.
  * Feedback Resistor: 10 kΩ

Heres the gdrive link for schematics download:[https://drive.google.com/drive/folders/1wJ8yCslbFdcTkAP8OwQ0kwiKzQkfXFsU?usp=sharing]
