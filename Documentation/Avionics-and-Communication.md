# Avionics and Communication

## Flight Controller

The aircraft uses a Pixhawk 2.4.8 flight controller running a custom-built PX4 firmware configuration tailored to the project's tilt-rotor VTOL requirements.

The custom build was intended to support the selected aircraft configuration and its motor/servo arrangement. The repository does not currently contain the PX4 source modifications, build configuration, airframe definition, or parameter backup.

## Remote Control, Video, and Telemetry

A Skydroid T12 handset was used for remote operation and camera/gimbal control.

The stated link arrangement included:
- An aircraft-side video transmitter.
- Aircraft-side telemetry transmission and reception.
- A remote-side video receiver.
- Remote-side telemetry transmission and reception.

The received video feed was forwarded from the remote station to the Ground Control Station (GCS), where the computer-vision workflow could process the live imagery.

The exact radio frequencies, link protocols, antenna configuration, telemetry baud rates, and wiring details are not currently documented.

## Camera and Gimbal

The camera was mounted on a gimbal. The gimbal was controlled using the Skydroid T12 handset.

Camera model, gimbal model, stabilization specifications, and camera-to-aircraft alignment details are not available in the current project notes.

## Power System

| Parameter | Specification |
|---|---|
| Battery chemistry | LiPo |
| Configuration | 4S |
| Capacity | 10,000 mAh |
| Approximate aircraft mass | 2 kg including battery |

Power-distribution details, regulator ratings, current measurements, and battery telemetry configuration should be added if those design records become available.
