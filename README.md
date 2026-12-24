# NIDAR Scout Drone

![NIDAR Scout Drone — VTOL CAD overview](Images/VTOL_3D_1.png)

The NIDAR Scout Drone is a custom tilt-rotor VTOL aircraft developed for aerial reconnaissance in the NIDAR flood-rescue system. It combines vertical take-off and landing capability with fixed-wing forward flight, using a lightweight 3D-printed airframe, a three-motor propulsion system, a Pixhawk flight controller running a project-specific PX4 build, and a camera-to-GCS survivor-detection workflow.

## Project Overview

The Scout Drone is the reconnaissance component of NIDAR. It is designed to take off and hover vertically, transition to efficient fixed-wing flight for area coverage, and provide live camera imagery to a Ground Control Station (GCS). A CNN-based model at the GCS detects people in the video, while aircraft GPS telemetry is used to associate location information with detections.

The aircraft was designed in Autodesk Fusion 360. Its airframe was intended to be 3D-printed in LW-PLA and reinforced with rolled carbon-fibre tubes.

## Key Features

- Three-motor tilt-rotor VTOL configuration.
- Two servo-actuated front motor mounts for thrust-vector control.
- Rear motor used for vertical lift during hover.
- Additional servo-operated yaw mechanism for tricopter-mode hovering.
- 2 m wingspan and 1.3 m fuselage.
- LW-PLA airframe with carbon-fibre structural reinforcement.
- Custom vase-mode wing-printing approach with integrated structural geometry.
- Tarot 4006 620 KV brushless motors and 13-inch propellers.
- Three independent 30 A BLHeli ESCs.
- Pixhawk 2.4.8 running a custom-built PX4 configuration.
- Gimbal-mounted camera and Skydroid T12 control/video/telemetry arrangement.
- Ground-station CNN-based person detection using live video and GPS telemetry.

## Airframe Design

The aircraft uses a fixed-wing airframe with a V-tail and tilting propulsion units. The design targets a balance between low structural mass and sufficient stiffness for flight.

| Parameter | Specification |
|---|---:|
| Aircraft configuration | Tilt-rotor VTOL |
| Wingspan | 2,000 mm |
| Fuselage length | 1,300 mm |
| Wing chord | 340 mm |
| Approximate all-up mass | 2 kg, including battery |
| Airframe material | LW-PLA |
| Structural reinforcement | Rolled carbon-fibre tubes |
| Carbon-fibre tube dimensions | 20 mm OD, 18 mm ID |
| CAD software | Autodesk Fusion 360 |

### CAD Views

**Top view**

![VTOL top view](Images/VTOL_3D_Top.png)

**Side view**

![VTOL side view](Images/VTOL_3D_Side.png)

**Front view**

![VTOL front view](Images/VTOL_3D_Front.png)

**Bottom view**

![VTOL bottom view](Images/VTOL_3D_Bottom.png)

**V-tail design**

![VTOL V-tail](Images/VTOL_3D_V-Tail.png)

**Sectional design view**

![VTOL sectional analysis](Images/VTOL_3D_Sectional_Anlysis.png)

## Lightweight Wing Manufacturing

The airframe was designed for LW-PLA 3D printing. The wing-printing method was inspired by Tom Stanton's vase-mode wing demonstration:

- [Tom Stanton Engineering](https://www.youtube.com/@TomStantonEngineering)
- [Vase-mode wing printing video](https://youtu.be/XPXN0QejqM0)

The approach uses vase-mode slicing to produce a continuous single-wall skin. Structural geometry was incorporated into the wing design so that the wing could be printed continuously without lifting the hotend nozzle between the intended wall and internal structural features.

![LW-PLA wing](Images/LW-PLA_Wing.jpeg)

A video of the wing-printing process is available in the repository: [LW-PLA wing printing](Images/LW-PLA_Wing_Printing.mp4).

## Propulsion and Actuation

The propulsion system consists of three Tarot 4006 620 KV brushless motors, each connected to an independent 30 A BLHeli ESC and fitted with a 13-inch propeller.

The two front motors are mounted on servo-actuated tilt mechanisms. Their orientation changes the direction of thrust for vertical operation and transition to forward flight. The front tilt mechanisms are also used for directional control during glide mode.

The rear motor is used during hover to provide additional vertical thrust. A servo-operated mechanism underneath the aircraft provides yaw control and helps counter unwanted rotation during tricopter-mode hovering.

| Component | Specification |
|---|---|
| Drive motors | 3 × Tarot 4006 |
| Motor KV rating | 620 KV |
| Propellers | 13 inch |
| ESCs | 3 × BLHeli 30 A |
| Tilt servos | 15 kg dual-shaft servos |
| Battery system | 4S |

![Front motor mount](Images/VTOL_3D_Motor_Mount.png)

![Rear motor assembly](Images/VTOL_3D_Back_Motor.png)

## Flight Controller and Avionics

The aircraft uses a Pixhawk 2.4.8 flight controller running a custom-built PX4 firmware configuration tailored to the project's tilt-rotor VTOL requirements.

A Skydroid T12 handset was used for remote operation and gimbal control. The aircraft-side setup included video transmission and telemetry links; the remote station received the video and telemetry, then forwarded the video feed to the GCS for computer-vision processing.

The camera was mounted on a gimbal controlled through the Skydroid T12 handset. Camera and gimbal model details are not currently included in this repository.

## Ground Control Station and Survivor Detection

The live video feed was passed to a Ground Control Station running a CNN-based person-detection model. The GCS processed the video, detected people, and displayed detection tags. GPS telemetry from the aircraft was used to associate location information with detections.

The documented workflow is:

1. Capture video using the aircraft-mounted camera.
2. Transmit video to the remote station.
3. Forward the video feed to the GCS.
4. Run CNN-based person detection on the video.
5. Use aircraft GPS telemetry to associate geographic information with detections.
6. Display detection tags with the video/location information.

**Geolocation note:** The current project information confirms association of detections with aircraft GPS telemetry. It does not establish whether the system calculated each person's precise ground coordinate using camera calibration, gimbal orientation, aircraft attitude, altitude, and image geometry. This README therefore does not claim precise target-coordinate estimation.

## Power System and Reported Performance

The aircraft used a 4S, 10,000 mAh battery. The reported all-up mass was approximately 2 kg, including the battery.

| Parameter | Reported value |
|---|---:|
| Battery | 4S, 10,000 mAh |
| Hover endurance | Approximately 20 minutes |
| Fixed-wing glide endurance | Approximately 45–50 minutes |
| Glide speed | Approximately 8–10 m/s |
| All-up mass | Approximately 2 kg |

These are approximate project-reported figures, not independently validated performance measurements. Actual endurance and speed depend on flight conditions, payload, battery condition, and operating profile.

## CAD Model

The repository includes a neutral STEP export of the aircraft assembly:

- [Download NIDAR Scout Drone — STEP model](CAD/Nidar_Scout_Drone.step)

The STEP file can be opened in Fusion 360 and other CAD applications that support STEP. The native editable Fusion 360 project and its parametric feature history are not included.

## Documentation

Detailed project notes are available in the [Documentation](Documentation/) folder:

- [Airframe Design](Documentation/Airframe-Design.md) — dimensions, LW-PLA wing construction, carbon-fibre reinforcement, and CAD views.
- [Propulsion and Actuation](Documentation/Propulsion-and-Actuation.md) — motors, ESCs, tilt mechanisms, yaw actuation, and battery.
- [Avionics and Communication](Documentation/Avionics-and-Communication.md) — Pixhawk, PX4, Skydroid T12, camera/gimbal, and communication arrangement.
- [Survivor Detection and GCS](Documentation/Survivor-Detection-GCS.md) — video processing, CNN-based detection, and GPS telemetry association.
- [Performance and System Specifications](Documentation/Performance-and-System-Specifications.md) — consolidated specifications and reported performance.

## Repository Contents

```text
NIDAR-Scout-Drone/
├── .gitignore
├── CAD/
│   └── Nidar_Scout_Drone.step
├── Images/
│   ├── LW-PLA_Wing.jpeg
│   ├── LW-PLA_Wing_Printing.mp4
│   ├── VTOL_3D_1.png
│   ├── VTOL_3D_Back_Motor.png
│   ├── VTOL_3D_Bottom.png
│   ├── VTOL_3D_Front.png
│   ├── VTOL_3D_Motor_Mount.png
│   ├── VTOL_3D_Sectional_Anlysis.png
│   ├── VTOL_3D_Side.png
│   ├── VTOL_3D_Top.png
│   └── VTOL_3D_V-Tail.png
├── Documentation/
│   ├── README.md
│   ├── Airframe-Design.md
│   ├── Avionics-and-Communication.md
│   ├── Performance-and-System-Specifications.md
│   ├── Propulsion-and-Actuation.md
│   └── Survivor-Detection-GCS.md
├── LICENSE
└── README.md
```

## Scope and Availability

This repository currently documents the aircraft design and system architecture using the available project notes and media. It does not currently include the editable Fusion 360 source design, complete PX4 source modifications/build configuration, flight-controller parameter files, wiring diagrams, GCS source code, CNN model weights, or training data.

Only files that are actually present in the repository should be treated as published design or implementation artifacts. Additional source files and test records can be added as they become available.

## Related NIDAR Project

The Scout Drone is the reconnaissance component of the broader NIDAR dual-drone flood-rescue system. The companion delivery-drone platform is documented separately.

## Credits and References

- [Tom Stanton Engineering](https://www.youtube.com/@TomStantonEngineering) — inspiration for the vase-mode LW-PLA wing-printing approach.
- [Vase-mode wing printing demonstration](https://youtu.be/XPXN0QejqM0).

## License

See the [LICENSE](LICENSE) file for the terms applicable to this repository.
