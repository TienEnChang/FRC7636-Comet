# Comet Build and Restoration

Environment requirements and restoration work for the historical Java project.

[Return to the README](../README.md#documentation)

## Setup and Source Entry Points

Clone the repository and open `full-code/` in a WPILib development environment:

```bash
git clone https://github.com/TienEnChang/FRC7636-Comet.git
cd FRC7636-Comet/full-code
```

Start with `src/main/java/frc/robot/Robot.java` to understand the hardware mapping and active subsystem calls. For the core Compass Drive implementation, read `AngleDetection.java` and `Drive.java` under `src/main/java/frc/lib/victorspx/compassdrive/`.

This is a historical source reference that requires restoration before building. The checked-in project targets Java 11 and declares GradleRIO 2021.1.2. Reconcile the Gradle wrapper with that toolchain, supply compatible CTRE Phoenix and navX vendor dependencies, and align the configured main class with the source package declarations. The build specifies `frc.robot.Main`, while the Java source declares `org.usfirst.frc.team7636.robot`.

The preserved source also needs code-level fixes before compilation. In particular, `MotionControl()` uses `^` with floating-point expressions where the formula appears to intend squaring; this is not a valid Java exponentiation expression. The control description above documents the intended structure of the historical implementation.

Preserve the original source when adapting the project, as requested in the original project notes. Hardware use also requires matching the robot's CAN IDs, wiring, controller assignments, and pneumatic channels to the source configuration.

## Historical Environment Notes

The original development notes list these environment references:

- [WPILib extension for VS Code](https://marketplace.visualstudio.com/items?itemName=wpilibsuite.vscode-wpilib)
- [roboRIO cross-compilation Docker image](https://hub.docker.com/r/wpilib/roborio-cross-ubuntu)

These links document the original setup. Match dependencies to the historical project and address the restoration items above before compilation. The original operator-control diagram is retained in the README's [Resources section](../README.md#resources).
