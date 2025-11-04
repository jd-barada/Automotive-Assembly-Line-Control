# Project Report: Automotive Assembly Line Control using Mitsubishi PLC

## Abstract
This project implements an automated assembly line control for a multi-station automotive subassembly (loading, seating, screw tightening, inspection, and unload) using a Mitsubishi FX5U PLC. The system demonstrates indexing conveyors, pneumatic actuation, torque-controlled screw driving, inspection decision logic, and reject handling.

## 1. Introduction
(Write motivation: industry needs, student learning outcomes, automation benefits.)

## 2. System Architecture
Include block diagram, I/O mapping, and control strategy.

## 3. Hardware Components
- PLC: Mitsubishi FX5U-32MT
- HMI: Mitsubishi GOT2000 7"
- Sensors: Photoelectric, prox, encoder, torque sensor
- Actuators: Solenoid valves, pneumatic cylinders, electric screwdriver, VFD-driven conveyors

## 4. Control Logic & PLC Program
Describe state machine for parts, interlocks, timers, retry logic, and error handling. See PLC_Code/ladder_pseudocode.txt for rungs.

## 5. HMI Design
Main screen, Manual override, Alarm log, Parameter page.

## 6. Wiring & Panel Design
Provide wiring overview and safety notes. Use Drawings/wiring_overview.svg as reference.

## 7. Testing & Commissioning
Describe each test case and acceptance criteria.

## 8. Results & Performance
Throughput measurements, error rates, improvement notes.

## 9. Conclusion & Future Work
Add vision-based inspection, cloud telemetry, predictive maintenance (Industry 4.0).

## Appendix
- BOM.csv
- Ladder pseudocode
- HMI mockups (SVGs)
