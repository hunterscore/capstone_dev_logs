---
title: Interfacing design
date: 2026-11-23
author: [Khushmeet, Nathan, Hunter]
tags: [interfacing]
---

# Interfacing design

Designed the software chain from the orchestrator down to the motor controller, built on Klipper. Proof of concept drove all three carriages from a web dashboard.

## Orchestration

- Client computer sits between the SDL platforms and SHARE
- Keeps a job queue + sample registry (where each sample is, and its status)
- Flow:
  1. Platform requests a move (e.g. Sample 02 → Instrument 1)
  2. Client queues the job and sends it to SHARE
  3. SHARE finds the sample by ID tag, picks and places it
  4. SHARE confirms, client updates the registry
  5. Client tells the receiving instrument the sample arrived

## Software stack

| Layer | Hardware | Software | Job |
| --- | --- | --- | --- |
| Client | Laptop browser | Mainsail | Dashboard: jog, G-code, status |
| API | Pi 4 | Moonraker | Jobs, files, status |
| Motion host | Pi 4 | Klippy | Kinematics, motion planning |
| MCU | STM32F401RE Nucleo | Klipper firmware | Step timing, endstops, sensors |

- Mainsail ↔ Moonraker: HTTP/WebSocket
- Moonraker ↔ Klippy: Unix socket
- Klippy ↔ STM32: USB serial, 250000 baud

## Motion control

- Open-loop
- IK solver turns a target (X, Y, Z) into carriage positions (d1, d2, d3)
- Pi plans trajectory and velocity in a Python Klipper module, STM32 handles step/dir timing

```
d1 = Y_G − (√3·r)/2 − (X_G − r/2)·tan α1
d2 = Y_G − Z_G·tan α2
d3 = Y_G + (√3·r)/2 + (X_G − r/2)·tan α3
```

## Proof of concept

- Mainsail connected to the Pi (`share-pi`) with DEMO and MOVE ALL macros
- Demo started with all carriages at 0 mm → (50, 80, 30) mm → (20, 40, 70) mm → back to zero

## Next steps

- Move IK into the Python Klipper module and retest `IK_MOVE`
- Pick the Pi ↔ STM32 link: PoC used USB serial, schematic shows direct UART
