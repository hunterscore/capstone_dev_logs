---
title: Compliant gripper end effector
date: 2026-11-17
author: [Khushmeet]
tags: [mechanical, end-effector]
---

# Compliant gripper end effector

Switched from a cable-driven gripper to a compliant one. It mounts under the moving platform and closes on a container until it hits a target radius or grip force.

## Requirements

- Handle typical lab consumables (vials, vacutainers)
- Payloads up to 200 g
- Grip the smallest vial, ~1 cm diameter

## Pick-and-place cycle

1. Stereo scan gets the vial's height and radius
2. Descend to pickup height
3. Close until target radius or strain-gauge force target (STM32 runs the force loop)
4. Camera confirms the sample ID in the gripper. No grip → rescan and retry
5. At drop-off, open and camera confirms placement

On any fault, the gripper keeps holding the sample (if applicable).

## Decisions

- Compliant gripper over cable-driven

