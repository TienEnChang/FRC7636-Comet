# Comet Control System

Detailed control flow, driver mappings, and subsystem integration for the preserved Comet source.

[Return to the README](../README.md#documentation)

## Control Architecture

The robot uses WPILib's `TimedRobot` lifecycle to initialize hardware and dispatch periodic subsystem updates. A driver joystick controls movement, while an Xbox controller handles mechanisms.

### Compass Drive

Compass Drive is designed to separate **where the robot moves** from **which direction it faces**. Using the navX-MXP heading, the driver can switch between movement referenced to the field and movement referenced to the robot. This lets translation and orientation be controlled separately as the chassis turns, with the reference frame established by zeroing the navX heading.

The implementation is split between two classes:

- **`AngleDetection.java`** reads navX heading and joystick input, maintains reference angles, and handles mode switches in three background threads. It adjusts angle representations in 360° increments; for POV targets, it repeats this adjustment until the heading error lies within ±180°.
- **`Drive.java`** computes translation, manual rotation, POV-directed rotation, and heading correction separately, then combines their signed contributions into the four wheel-motor outputs.

Each drive update follows this sequence:

1. **Translation:** derive joystick magnitude and direction, apply a radial dead zone, and compensate for chassis heading in field-relative mode. Resolve the resulting vector into forward/backward and left/right components.
2. **Manual rotation:** use joystick twist outside a ±0.2 dead zone.
3. **Cardinal heading:** use the POV's 0°, 90°, 180°, or 270° command as a heading target relative to the initialized navX reference.
4. **Heading correction:** apply correction toward the stored heading reference when neither manual twist nor a POV command is active. No correction is requested when the absolute heading error is less than 2°.
5. **Wheel mixing:** combine translation and rotation terms for each wheel. Motor output is enabled only when the joystick throttle is negative; otherwise all four drive outputs are zero.

| Driver input | Compass Drive control |
| --- | --- |
| Joystick X/Y | Translation direction and magnitude |
| Joystick twist/Z | Manual rotation |
| POV | Select a cardinal heading |
| Button 1 | Toggle heading correction; the disabled mode continuously updates the reference to the measured heading |
| Button 2 | Toggle field-relative and robot-relative translation |
| Button 7 | Re-zero the heading reference and reset modes |
| Throttle | Enable or suppress drive-motor output |

### Other subsystems

| Subsystem | Implementation |
| --- | --- |
| Cargo handling | Trigger-controlled intake, an encoder-based arm module, and a dual-motor elevator with upper and lower limit-switch logic |
| Pneumatics | Two double solenoids toggled by controller bumpers, with closed-loop compressor control |
| Camera streaming | Two USB cameras configured through CameraServer; an additional module provides a starting point for OpenCV processing |

Hardware initialization and subsystem calls are collected in `Robot.java`. The arm module is present, but its periodic `run()` call is commented out in the integrated robot; intake control is called directly. The autonomous callback also uses the joystick-driven routines rather than a separate autonomous trajectory.

## Source Map

- [Robot.java](../full-code/src/main/java/frc/robot/Robot.java): hardware initialization and periodic subsystem calls.
- [AngleDetection.java](../full-code/src/main/java/frc/lib/victorspx/compassdrive/AngleDetection.java): heading references, joystick direction, and mode switches.
- [Drive.java](../full-code/src/main/java/frc/lib/victorspx/compassdrive/Drive.java): translation, rotation, correction, and wheel-output mixing.
- [Mechanism and camera modules](../full-code/src/main/java/frc/lib): cargo handling, pneumatics, and camera setup.
