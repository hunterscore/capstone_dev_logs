---
title: Component selection
date: 2026-11-13
author: [Justin, Khushmeet, Nathan]
tags: [components]
---

# Component selection

Picked the motion, control, sensing and power parts. Pi 4 does vision and job planning, an STM32 Nucleo does step timing, and a 24 V supply runs three NEMA 17s through TMC2209 drivers.

## Components

| Subsystem | Part | Role |
| --- | --- | --- |
| Motion | 3× NEMA 17 | Drive the carriages |
| Motion | 3× TMC2209 | STEP/DIR drivers, UART config, stall-detect homing |
| Motion | GT2 belts (wide, fiberglass) | Carriage drive |
| Structure | Aluminum extrusion | Rail, belts inside |
| Structure | Carbon fiber tubes | Arm links |
| Structure | Thrust bearings | Arm joints |
| Structure | Drag chain | Cable management |
| Control | STM32F401RE Nucleo | Klipper firmware: step timing, endstops, sensors, gripper force loop, safety |
| Compute | Raspberry Pi 4 | Vision, ID tags, jobs, path planning, Klipper host |
| Sensing | Pi Camera Module 3 (CSI) | Overhead scan, ID tags, stereo depth |
| Sensing | Strain gauge | Gripper force |
| Sensing | Limit switches | Safety |
| Power | 24 V supply | Motor + logic power |
| Power | 24 → 5 V buck converter | Logic power for STM32, drivers, Pi |
| Safety | 6 A fuse + E-stop | Protect / cut the motor supply |

## Power

- Mains → 24 V supply with two outputs
- Output 1 → buck → 5 V to the STM32 (E5V) and driver logic (VCC); its USB port powers the Pi
- Output 2 → 6 A fuse → E-stop → driver motor supply (VM)
- E-stop only kills motor power, so the Pi and STM32 stay on
- 24 V is under the 30 V power constraint

## Signals

| Link | Connection |
| --- | --- |
| Pi → STM32 | UART (TX/RX) |
| STM32 → driver 1 | STEP PA0, DIR PB0 |
| STM32 → driver 2 | STEP PA1, DIR PB1 |
| STM32 → driver 3 | STEP PA6, DIR PB2 |
| STM32 → all drivers | Shared single-wire UART: PA2 through 1 kΩ, joined to PA3 |
| Camera → Pi | CSI |

## Next steps

- Give each TMC2209 a unique UART address (0–3) via MS1/MS2. They share one line, and the firmware config has to match
- Pick the Pi ↔ STM32 link: schematic says UART, PoC used USB serial
- Double-check PA2/PA3. On Nucleo-64 boards they're wired to the ST-LINK virtual COM port by default, so USB comms and the driver UART bus could collide
- Add missing parts to the schematic: gripper actuator, strain gauge, limit switches
- Build the BOM and check it against the $1500 prototype limit
