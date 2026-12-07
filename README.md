# Comet Robot Control Software

## Overview

Comet is a Java robot-control project for **FRC Team 7636, Robomania**, preserved as a reference for future team members. Its central feature is **Compass Drive**, a heading-aware drive system that combines joystick translation, manual rotation, cardinal-direction commands, and automatic heading correction. Cargo handling, pneumatics, and camera streaming complete the roboRIO-based control system.

The repository contains an integrated robot project in `full-code/` alongside subsystem examples organized under `Movement/`, `Functions/`, and `Others/`. It preserves the team's earlier implementation and hardware assumptions for study and adaptation.

## Methods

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

## Results

Robomania made its FRC competition debut at the **2019 Southern Cross Regional in Sydney, Australia**, held March 9–12. The team's March 16 recap documents its first competition experience, teamwork, and preparations for the following season, with photos from the trip.

- [2019 competition recap and photos — Robomania on Facebook, March 16, 2019](https://www.facebook.com/7636.Robomania/posts/pfbid02mDUrinjgeBr9MTaGrmPD6VyUVBB7fs5rQLdciYmfnrKC9v6Ar9XZuNY6kd6wMapBl)
- [Official 2019 competition record](https://frc-events.firstinspires.org/2019/team/7636)

## Getting Started

Clone the repository and open `full-code/` in a WPILib development environment:

```bash
git clone https://github.com/TienEnChang/FRC7636-Comet.git
cd FRC7636-Comet/full-code
```

Start with `src/main/java/frc/robot/Robot.java` to understand the hardware mapping and active subsystem calls. For the core Compass Drive implementation, read `AngleDetection.java` and `Drive.java` under `src/main/java/frc/lib/victorspx/compassdrive/`.

This is a historical source reference that requires restoration before building. The checked-in project targets Java 11 and declares GradleRIO 2021.1.2. Reconcile the Gradle wrapper with that toolchain, supply compatible CTRE Phoenix and navX vendor dependencies, and align the configured main class with the source package declarations. The build specifies `frc.robot.Main`, while the Java source declares `org.usfirst.frc.team7636.robot`.

The preserved source also needs code-level fixes before compilation. In particular, `MotionControl()` uses `^` with floating-point expressions where the formula appears to intend squaring; this is not a valid Java exponentiation expression. The control description above documents the intended structure of the historical implementation.

Preserve the original source when adapting the project, as requested in the original project notes. Hardware use also requires matching the robot's CAN IDs, wiring, controller assignments, and pneumatic channels to the source configuration.

## Resources

### Operator Control Diagram

Original reference diagram for the driver and operator controls.

![Comet driver and operator control diagram](https://user-images.githubusercontent.com/44332180/139131749-eec468e9-8a0e-45da-8925-54f4e668a4a7.jpeg)

### Documentation and Source Code

- [Project documentation](docs/project-documentation.md): original environment notes and operator-control diagram
- [Integrated robot project](https://github.com/TienEnChang/FRC7636-Comet/tree/master/full-code)
- [Compass Drive implementation](https://github.com/TienEnChang/FRC7636-Comet/tree/master/full-code/src/main/java/frc/lib/victorspx/compassdrive)
- [Movement and heading modules](https://github.com/TienEnChang/FRC7636-Comet/tree/master/Movement)
- [Cargo, pneumatics, and camera modules](https://github.com/TienEnChang/FRC7636-Comet/tree/master/Functions)
- [Main-control and NetworkTables examples](https://github.com/TienEnChang/FRC7636-Comet/tree/master/Others)
- [Build configuration](https://github.com/TienEnChang/FRC7636-Comet/blob/master/full-code/build.gradle)
- [Bundled WPILib license notice](https://github.com/TienEnChang/FRC7636-Comet/blob/master/full-code/WPILib-License.md)

Preserved for the programming and electronics members of FRC Team 7636, Robomania.
