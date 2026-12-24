# Airframe Design

## Overview

The NIDAR Scout Drone was designed as a tilt-rotor VTOL aircraft for aerial reconnaissance during flood-rescue operations. Its configuration combines vertical take-off and landing capability with fixed-wing forward flight.

The airframe was modelled in Autodesk Fusion 360 and designed for lightweight additive manufacturing using LW-PLA, with carbon-fibre tubes providing structural reinforcement.

## Principal Dimensions

| Parameter | Value |
|---|---:|
| Wingspan | 2,000 mm |
| Fuselage length | 1,300 mm |
| Wing chord | 340 mm |
| Approximate all-up mass | 2 kg, including battery |
| Tail configuration | V-tail |

These values describe the design as provided; they should be treated as nominal project specifications rather than independently verified measurements.

## LW-PLA Construction

The airframe was intended to be 3D-printed in LW-PLA. The wing-printing approach was inspired by Tom Stanton's vase-mode wing demonstration:

- Video: https://youtu.be/XPXN0QejqM0
- Creator: https://www.youtube.com/@TomStantonEngineering

The approach uses vase-mode slicing to produce a continuous single-wall skin. Structural geometry is incorporated into the wing design so that the print can be produced continuously, without the nozzle lifting between the intended wall and internal structural features.

The repository includes a wing image and a time-lapse/video of the printing process. The exact slicer settings and internal infill parameters are not currently documented here.

![LW-PLA wing](../Images/LW-PLA_Wing.jpeg)

[View wing-printing video](../Images/LW-PLA_Wing_Printing.mp4)

## Structural Reinforcement

Rolled carbon-fibre tubes were used as internal structural supports.

| Parameter | Value |
|---|---:|
| Outside diameter | 20 mm |
| Inside diameter | 18 mm |

The tubes support the wing structure and connect the V-tail assembly to the main fuselage.

## CAD Views

The aircraft was designed in Fusion 360. The images below are the available design views in this repository.

### Overall aircraft

![VTOL CAD overview](../Images/VTOL_3D_1.png)

### Top view

![VTOL top view](../Images/VTOL_3D_Top.png)

### Side view

![VTOL side view](../Images/VTOL_3D_Side.png)

### Front view

![VTOL front view](../Images/VTOL_3D_Front.png)

### Bottom view

![VTOL bottom view](../Images/VTOL_3D_Bottom.png)

### V-tail

![V-tail design](../Images/VTOL_3D_V-Tail.png)

### Sectional analysis

![VTOL sectional analysis](../Images/VTOL_3D_Sectional_Anlysis.png)

## Scope and Availability

The repository currently contains rendered CAD images and the available wing-printing media. Editable Fusion 360 source files, manufacturing drawings, slicer profiles, and structural test reports are not included unless added separately.
