---
title: Stereo depth analysis
date: 2026-11-06
author: [Nathan, Hunter]
tags: [sensors, localization]
---

# Stereo depth analysis

Worked out how accurately the single-camera stereo scan can measure vial height, based on disparity matching error.

## Error model

- Depth from stereo: `Z = f·B/d` (focal length, baseline, disparity)
- Disparity error: `ΔZ ≈ Z²/(f·B)·Δd`. A closer camera and a wider baseline both help
- Radius parallax error: `Δr = r_app·h/Z_scan`

## Assumptions

- Placeholder values: 12 MP stills (f ≈ 3386 px), 0.5 px matching error
- The ±1 mm allowed Z error is arbitrary, but it shows what we need
- Scanning has to be slow, ~35 mm/s

## Results

![Stereo depth error vs. baseline at three camera heights](docs/stereo-depth-error.png)

- Error drops off quickly as the baseline gets wider
- Error grows with the square of camera height, so the 350 mm max height is by far the hardest case
