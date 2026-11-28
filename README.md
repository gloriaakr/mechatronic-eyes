# mechatronic-eyes

A robotic eye mechanism that tracks faces with the help of an esp 32 camera and points 2 linked eyeballs at the face detected using servos.

## Goal
Closed-loop face tracking with measured performance: latency, tracking
error and step response.

## Current status (28 Nov 2026)
- Working: [e.g. ESP32-CAM streams to laptop / not yet tested]
- Not working yet: [e.g. closed-loop tracking, final mechanism]
- Mechanical: first CAD prototype of the eye mechanism; [what's wrong with it]

## Hardware
- ESP32-CAM (OV2640)
- Arduino Uno R3
- MG90S servos (pan-tilt test rig), SG90 servos (head)
- 5 V 2 A power supply

## Measurements
| Metric | Value | Method |
|---|---|---|
| Stream FPS | TBD | |
| End-to-end latency | TBD | |

## Roadmap
- [ ] M1 (9 Dec): closed-loop tracking on pan-tilt rig + step-response plot
- [ ] M2 (18 Dec): 2-page technical report

