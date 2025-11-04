# Test Plan & Commissioning - Automotive Assembly Line

1. Pre-commissioning checks
   - Verify wiring, earthing, fuse ratings
   - Confirm sensor wiring and polarity

2. Dry-run (no actuators live)
   - Simulate sensors via jumpers and step through sequence
   - Validate state transitions and HMI status

3. Actuator verification
   - Energize solenoids and confirm cylinder movement
   - Test conveyor start/stop and VFD ramp

4. Torque calibration
   - Run screwdriver on sample fasteners and verify torque OK signal

5. Fault handling
   - Simulate torque fail, sensor fail, stuck cylinder; confirm retries and reject path

6. Safety tests
   - Press E-STOP at different phases; verify emergency stop and safe state

7. Throughput test
   - Run N parts (e.g., 100) and measure parts/hour; log failures
