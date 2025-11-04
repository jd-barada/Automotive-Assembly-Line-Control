# Block Diagram

PLC (FX5U) <--> I/O Terminals
  - Inputs: photoeyes, proximity, torque sensor (digital),
            encoder Z, start/stop, E-stop, guard switches
  - Outputs: contactor coils, solenoid valves, screwdriver trigger, diverter

Peripherals:
- VFD for conveyor (control via digital start + analog speed)
- Electric screwdriver with torque signal (digital OK or analog)
- Pneumatic cylinders with solenoid valves for actuation
- HMI (GOT2000) for operator interface and parameter tuning
