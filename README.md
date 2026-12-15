# Intelligent Quadruped Robot

Development of a compact four-legged robot using an ESP32 controller,
PCA9685 PWM driver, eight servo motors, and sensor feedback.

## Project Overview

The project is currently in the hardware-design and documentation phase.
The initial prototype is planned around eight servo actuated joints, with
separate servo power and controller/sensor power.

## Objectives

- Document and verify the hardware architecture.
- Design and fabricate a quadruped chassis.
- Develop eight-servo actuator control.
- Implement standing and basic locomotion.
- Add Wi-Fi-based mobile joystick control.
- Integrate orientation, distance, and power-monitoring sensors.
- Validate the robot through measured tests.

## Initial Hardware Architecture

| Component | Function |
|---|---|
| ESP32 | Main embedded controller |
| PCA9685 | Servo PWM generation |
| 8 servo motors | Two joints per leg |
| IMU | Orientation measurement |
| Distance sensor | Obstacle-distance measurement |
| INA219 / equivalent | Voltage and current measurement |
| ESP32-CAM (optional) | Future visual sensing |

**Power note:** Servo power must use a separately rated supply. The PCA9685
generates control signals; it does not provide servo motor power.

## Development Roadmap

1. Verify components and electrical ratings.
2. Complete the mechanical design and fabrication.
3. Calibrate and test individual servos.
4. Implement standing and basic locomotion.
5. Add mobile joystick control.
6. Integrate and validate sensors.
7. Document test results and limitations.

## Repository Structure

- `docs/` — Architecture, design, roadmap, and foam cut layout
- `hardware/` — Hardware bill of materials and labeled third-party reference images

## Current Status

**Stage:** Hardware documentation and component verification.

No firmware or physical prototype has been added to the repository yet.

## Development Philosophy

Build incrementally. Measure performance. Validate hardware. Document failures
and improvements.
