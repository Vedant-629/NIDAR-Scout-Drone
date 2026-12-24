# Propulsion and Actuation

## Overview

The Scout Drone uses a three-motor tilt-rotor propulsion arrangement. Servo-actuated motor joints change the orientation of the front propulsion units for vertical flight and the transition to forward flight.

## Propulsion Hardware

| Component | Specification |
|---|---|
| Brushless motors | 3 × Tarot 4006 |
| Motor KV rating | 620 KV |
| Propellers | 13 inch |
| ESCs | 3 × BLHeli 30 A |
| ESC supply configuration | 4S battery system |
| Tilt servos | 15 kg dual-shaft servos |

Each motor is driven by a separate ESC.

## Motor and Servo Arrangement

- **Front propulsion units:** Each front motor is mounted on a servo-actuated tilt mechanism. The tilt changes motor thrust direction for vertical operation and transition to forward flight. The front tilt mechanisms are also used for directional control in glide mode, as described in the project notes.
- **Rear propulsion unit:** The rear motor provides additional vertical thrust during hover.
- **Yaw actuation:** A servo-operated mechanism beneath the aircraft is used to control yaw and counter unwanted rotation during tricopter-mode hovering.

The exact mechanical linkage dimensions, servo travel limits, motor mixing, and actuator calibration are not included in the current repository documentation.

![Front motor mount](../Images/VTOL_3D_Motor_Mount.png)

![Rear motor design](../Images/VTOL_3D_Back_Motor.png)

## ESC and Flight-Control Integration

The three motors are connected to three independent 4S, 30 A BLHeli ESCs. Motor and servo commands are managed through the Pixhawk 2.4.8 flight controller running a project-specific PX4 build.

This repository documents the hardware arrangement at a high level. It does not currently include the ESC configuration files, motor output mapping, or PX4 actuator-mixing source.

## Battery

The aircraft uses a 4S, 10,000 mAh battery.

Reported endurance figures are approximately:
- 20 minutes in hover.
- 45–50 minutes in fixed-wing glide/cruise operation.

These are project-reported figures. Actual endurance depends on flight conditions, payload, battery condition, and operating profile.
