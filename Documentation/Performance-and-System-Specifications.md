# Performance and System Specifications

## Aircraft Summary

| Parameter | Project specification |
|---|---|
| Aircraft type | Tilt-rotor VTOL |
| Motor count | 3 brushless motors |
| Motor | Tarot 4006, 620 KV |
| Propellers | 13 inch |
| ESCs | 3 × BLHeli 30 A |
| Flight controller | Pixhawk 2.4.8 |
| Flight stack | Custom-built PX4 configuration |
| Battery | 4S, 10,000 mAh |
| Wingspan | 2 m |
| Fuselage length | 1.3 m |
| Wing chord | 34 cm |
| Structural reinforcement | Rolled carbon-fibre tubes, 20 mm OD / 18 mm ID |
| Airframe material | LW-PLA |
| Design software | Autodesk Fusion 360 |
| Approximate mass | 2 kg including battery |

## Reported Flight Performance

| Flight mode | Reported duration |
|---|---:|
| Hover | Approximately 20 minutes |
| Fixed-wing glide/cruise | Approximately 45–50 minutes |
| Reported glide/cruise speed | Approximately 8–10 m/s |

The endurance and speed figures are approximate values reported for the project. They are not presented as independently validated test results. Test conditions, payload, wind, battery state, and flight profile were not supplied.

## System Role

The Scout Drone is the aerial reconnaissance element of NIDAR. Its role is to survey an area, process camera imagery at the Ground Control Station, detect people using a CNN-based model, and associate detections with aircraft GPS telemetry.

It is intended to work alongside the separate NIDAR delivery-drone system. The delivery aircraft is documented in its own repository.

## Documentation Status

This repository currently documents the design and system architecture based on available project information and media. It does not include a complete flight-test log, detailed PX4 parameter set, wiring diagrams, source firmware, or validated performance report.
