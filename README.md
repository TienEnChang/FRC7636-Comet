# Comet — Compass Drive for FRC Team 7636

## Overview

Comet is a Java robot-control project for **FRC Team 7636, Robomania**, preserved as a reference for future team members. Its central feature is **Compass Drive**, a heading-aware drive system that combines joystick translation, manual rotation, cardinal-direction commands, and automatic heading correction. Cargo handling, pneumatics, and camera streaming complete the roboRIO-based control system.

The repository contains an integrated robot project in `full-code/` alongside subsystem examples organized under `Movement/`, `Functions/`, and `Others/`. It preserves the team's earlier implementation and hardware assumptions for study and adaptation.

## Methods

The robot uses WPILib's `TimedRobot` lifecycle to initialize hardware and dispatch periodic subsystem updates. A driver joystick controls movement, while an Xbox controller handles mechanisms.

### Compass Drive

Compass Drive is designed to separate **where the robot moves** from **which direction it faces**. It combines joystick input with navX-MXP heading feedback, supporting field-relative and robot-relative translation, manual rotation, cardinal heading commands, and automatic correction toward a stored heading reference.

The control pipeline has three stages:

1. **Interpret movement:** `AngleDetection.java` derives the joystick direction, tracks heading references, and switches coordinate modes using the zeroed navX frame.
2. **Compute translation and orientation:** `Drive.java` resolves the movement vector into forward/backward and lateral components, then computes manual rotation, POV-directed rotation, and heading correction. Automatic correction is applied when neither twist nor a POV command is active.
3. **Mix wheel outputs:** translation and rotation contributions are combined with different signs for the four Victor SPX drive motors. A throttle condition gates all drive outputs.

Other modules handle the intake, limit-switch elevator, encoder-based arm logic, pneumatics, and USB camera streaming. The [control-system guide](docs/control-system.md) contains the complete update sequence, button mappings, and active subsystem calls.

## Results

Robomania made its FRC competition debut at the **2019 Southern Cross Regional in Sydney, Australia**, held March 9–12. The team's March 16 recap documents its first competition experience, teamwork, and preparations for the following season, with photos from the trip.

- [2019 competition recap and photos — Robomania on Facebook, March 16, 2019](https://www.facebook.com/7636.Robomania/posts/pfbid02mDUrinjgeBr9MTaGrmPD6VyUVBB7fs5rQLdciYmfnrKC9v6Ar9XZuNY6kd6wMapBl)
- [Official 2019 competition record](https://frc-events.firstinspires.org/2019/team/7636)

## Getting Started

The checked-in project targets **Java 11** and declares **GradleRIO 2021.1.2**. It is a historical source reference that requires build and code restoration before compilation.

```bash
git clone https://github.com/TienEnChang/FRC7636-Comet.git
cd FRC7636-Comet/full-code
```

Open `full-code/` in a WPILib development environment and start with `src/main/java/frc/robot/Robot.java`. Before attempting a build or deployment, follow the [environment and restoration guide](docs/build-restoration.md).

## Documentation

- **Control system:** [Compass Drive workflow, driver controls, and subsystem integration](docs/control-system.md).
- **Build and restoration:** [environment setup, vendor dependencies, package configuration, and source-code issues](docs/build-restoration.md).
- **Source code:** [integrated robot project](full-code/) and [Compass Drive implementation](full-code/src/main/java/frc/lib/victorspx/compassdrive/).
- **Historical documentation:** [original README, preserved unchanged](docs/project-documentation.md).

## Resources

### Operator Control Diagram

Original reference diagram for the driver and operator controls.

![Comet driver and operator control diagram](https://user-images.githubusercontent.com/44332180/139131749-eec468e9-8a0e-45da-8925-54f4e668a4a7.jpeg)

- **Team updates and competition photos:** [Robomania on Facebook](https://www.facebook.com/7636.Robomania).
- **Competition record:** [FIRST's official 2019 team record](https://frc-events.firstinspires.org/2019/team/7636).
- **License notice:** [bundled WPILib license](full-code/WPILib-License.md).

Preserved for the programming and electronics members of FRC Team 7636, Robomania.
