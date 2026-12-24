# Ground Control Station and Survivor Detection

## Overview

The Scout Drone's reconnaissance workflow used a live camera feed together with aircraft GPS telemetry. The video was received at the remote station and forwarded to a Ground Control Station (GCS), where a convolutional neural network (CNN) model detected people in the imagery.

The application displayed detection tags and used GPS telemetry to associate location information with the live video.

## Processing Flow

1. The onboard camera captures the scene.
2. The video is transmitted to the remote station.
3. The remote station forwards the video feed to the GCS.
4. A CNN-based model processes the video and detects people.
5. GPS telemetry is used by the GCS to associate geographic information with detections.
6. Detection tags are displayed with the video/location information.

## Important Geolocation Qualification

The available project description confirms that GPS telemetry was used to associate location information with detections. It does not specify whether the system calculated the detected person's ground position using camera calibration, gimbal orientation, aircraft attitude, altitude, and image geometry.

Therefore, this documentation does not claim that every detection represented a precisely measured ground coordinate. The geolocation method and its accuracy should be documented once the implementation details are available.

## Software Details Not Yet Included

The current repository does not contain:
- CNN model architecture or model weights.
- Training dataset or training procedure.
- GCS source code.
- Video-processing pipeline.
- Telemetry parsing implementation.
- Detection-to-coordinate calculation code.
- Measured detection or geolocation accuracy.

Add these artifacts and their dependencies if they are available and permitted for publication.
