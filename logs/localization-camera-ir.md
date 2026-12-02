---
title: Localization changed to camera and vertical IR sensor
date: 2026-11-04
author: [Nathan, Hunter]
tags: [sensors, localization]
---

# Localization changed to camera and vertical IR sensor

Switched localization to a camera + vertical IR sensor. The camera finds and IDs vials from above, and stereo shots from different gantry positions give each vial's height.

## Camera pipeline

**Calibration**

- Set the table bounding box, max and pickup heights, robot geometry and camera calibration (curve vs. focal length)
- On homing, find a fiducial on the table and set it as the origin (0, 0)

**Overhead scan**

- Raster-scan the table at max height and stitch the images
- Detect vials with bounding boxes
- Read ID tags and match them to the sample registry
- Map pixel → global coordinates

**Stereo scan**

- Move above the target, take three images
- Get true height and radius from `Z = f·B/d` (focal length, baseline, disparity)
- Solving both Z_X and Z_Y gives error correction on glass
- Optionally repeat for the drop-off slot
- Only one camera (Pi Camera Module 3). The baseline is just how far the gantry moves between shots

## Decisions

- Localize with a camera + vertical IR sensor
