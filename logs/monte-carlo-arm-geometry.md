---
title: Monte Carlo simulation of arm angle and arm length
date: 2026-11-02
author: [Justin]
tags: [mechanical, simulation]
---

# Monte Carlo simulation of arm angle and arm length

Ran a Monte Carlo sweep over the arm tilt angles and arm length to find the geometry that reaches the most of the target workspace. The geometry we presented reaches 131 L, 55% of the target volume.

## Setup

- Target workspace: 550 mm X (table depth) × 1200 mm Y (along the table) × 350 mm Z (height)
- Varied the three chain tilt angles and the arm length

## Result

| Parameter | Value |
| --- | --- |
| Tilt angles α | 25°, 13°, 8° |
| Arm length L | 300 mm |
| Reachable volume | 131 L |
| Task coverage | 55% |

- Reach covers most of the table length but narrows at the start of the rail
- The first ~150–200 mm of depth next to the rail is out of reach

![Top-down view of the reachable workspace](docs/monte-carlo-workspace-top.png)

![3D view of the reachable workspace inside the task box](docs/monte-carlo-workspace-3d.png)
