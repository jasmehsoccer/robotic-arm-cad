# Technical writeup: Robotic palpation prototype

## Research question

Can a robot distinguish changes in the mechanical response of a soft silicone test sample when it contains a buried inclusion? The experiment is meant to test whether the dynamic measurement adds useful information beyond the contact force or force–displacement curve alone. Estimating inclusion depth or stiffness is a research goal, not a demonstrated result.

## Mechanical design

I designed the arm assembly in Onshape for a custom wrist-mounted probe. The arm positions the probe and provides the larger, slow indentation; the piezo actuator at the probe adds a small dynamic excitation around that contact position. Keeping those roles separate lets us compare vibrational response while holding the contact conditions as consistent as possible. An inline load cell measures the normal force at the probe.

The prototype uses printed mechanisms, including custom gearbox components. Backlash appeared during assembly. That matters for palpation: commanding the same pose from opposite directions can produce different contact forces. The validation plan treats approach direction, load-cell readings, and repeated contacts as measured factors rather than assuming the arm can reproduce a commanded contact perfectly.

## Custom tactile PCB

The four-layer Rev B board is the low-voltage hub for probe control, readout, and timing. It does not generate the piezo drive voltage; the actuator amplifier is separate.

| Path | Rev B design |
| --- | --- |
| Excitation and timing | An STM32G474 is designed to generate the drive command and synchronize acquisition. The recorded amplifier monitor is the reference for what was actually applied, rather than assuming the command and output are identical. |
| Dynamic response | A charge amplifier conditions the piezo receiver signal. An AD7606B simultaneously samples that signal, an ADXL1002 acceleration reference, and the amplifier monitor. Sampling the three channels together preserves their relative timing for frequency-response analysis. |
| Contact force | An ADS1220 digitizes the load-cell bridge. That reading records preload and helps distinguish changes in the sample from changes in contact pressure. A separate analog comparator path is intended to flag excessive force; its threshold and shutdown behavior still need bench validation. |
| Temperature and telemetry | A TMP117 measures local board temperature. It is not a measurement of probe-tip temperature. The firmware architecture timestamps the measurements and sends them to a host for analysis. |

## Data analysis and experiment plan

The proposed host analysis compares the receiver spectrum with the measured excitation spectrum to estimate how strongly the probe responds at different frequencies. The acceleration and force signals help check whether a change came from the probe motion or the contact conditions. Repeat trials would establish how much the estimate varies at the same location and preload. An uncertainty-guided scan could then choose another contact location where an additional reading would be most useful. That adaptive scan is a planned experiment, not a tested capability.

The baseline comparison is a homogeneous silicone sample versus samples with inclusions of known depth and stiffness. Useful checks include repeated contacts on the same sample, matched preload between samples, and a comparison with force-only measurements. Evaluation should hold out entire samples so readings from the same sample are not used for both tuning and testing.

## Status and credits

The repository contains the arm geometry and a technical description of the board. It does not contain PCB manufacturing files, firmware, clinical results, or validated estimates of inclusion depth or stiffness. Before interpreting phantom data, the integrated system still needs independent electrical review, force and timing calibration, and repeatability measurements that account for arm backlash.

This is an independent student research project. Jasmeh Singh designed the arm in Onshape and worked on the tactile PCB with his project partner. The team shared its design and experiment plan with [Professor Lueder Kahrs](https://bme.utoronto.ca/faculty-research/core-faculty/lueder-kahrs/) for feedback. This is not a claim of university sponsorship or clinical validation.
