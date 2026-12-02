---
title: Material selection
date: 2026-11-09
author: [Justin]
tags: [mechanical, materials]
---

# Material selection

Compared materials for the arm linkages by specific stiffness and deflection. Hollow carbon fiber tubes deflect the least, so that's the pick.

## Method

- Specific stiffness = `E/ρ`. Higher means stiffer for the same mass
- Deflection from a cantilever with an end load: `δ = F·L³/(3·E·I)`
- Load case: 60 cm arm, 200 g max payload at the tip

## Results

| Material | Specific stiffness (GPa/(g/cm³)) | Deflection (L = 60 cm, 200 g) |
| --- | --- | --- |
| **Carbon fiber** | **~85** | **~0.66 mm** |
| Aluminum 6061-T6 | ~25 | ~1.30 mm |
| 3D-printed PLA | ~2 | ~25.52 mm |

- Carbon fiber is ~3.4× stiffer per unit mass than aluminum and deflects about half as much
- PLA is out, way too much deflection

## Decisions

- Hollow carbon fiber tubes for the arm links
