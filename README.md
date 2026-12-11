# Robotic Arm for Tactile Palpation

I designed this arm in Onshape for an independent robotics research project on tactile palpation. My project partner and I developed a custom tactile-sensing PCB for the same setup. We’ve shared the project with [Professor Lueder Kahrs at the University of Toronto](https://bme.utoronto.ca/faculty-research/core-faculty/lueder-kahrs/) for technical feedback.

The idea is to give a robot useful information about what it touches. The arm brings a probe into contact with a soft test sample and applies a preload. A separate actuator delivers a small vibration at the probe. The PCB records the excitation, the probe’s response, and the contact force so we can study whether a buried inclusion changes the measured response.

- [Download the robotic arm STEP assembly](https://raw.githubusercontent.com/jasmehsoccer/robotic-arm-cad/main/robotic-arm-assembly.step)
- [Read the technical writeup](TECHNICAL.md)

The STEP AP242 file contains the exported assembly geometry, not the native Onshape feature history or mate definitions. The board is documented here as part of the system; the PCB design files and firmware aren’t included. This is a bench research prototype, not a clinical or diagnostic device.

STEP SHA-256: `568cd8dfdd3269470570f6cc111e0152a66bd22164b5d65bbadede423814a7be`
