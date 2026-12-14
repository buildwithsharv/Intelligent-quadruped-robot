# Intelligent-quadruped-robot
Development of an  intelligent quadruped robot 

# Intelligent Quadruped Robot

**An Embedded Systems, Instrumentation and Intelligent Robotics Project**

## Project Overview

A compact four-legged robotic platform developed using embedded control, servo actuation, instrumentation and intelligent systems.

The initial prototype uses an ESP32 controller, eight servo motors and a PCA9685 PWM driver.

## Objectives

- Design and fabricate a quadruped chassis.
- Develop an eight-servo actuator control system.
- Implement standing and basic locomotion.
- Develop Wi-Fi-based mobile joystick control.
- Integrate orientation, distance and power-monitoring sensors.
- Explore obstacle detection and autonomous responses.
- Investigate future NLP and Vision-Language Model integration.

## Initial Hardware Architecture

| Component | Function |
|---|---|
| ESP32 | Main embedded controller |
| PCA9685 | Servo PWM generation |
| 8 servo motors | Two degrees of freedom per leg |
| IMU | Orientation measurement |
| ToF / ultrasonic | Distance measurement |
| INA219 / suitable monitor | Voltage and current measurement |
| ESP32-CAM (optional) | Visual sensing |

**Power note:** Servo power requires a suitably rated independent supply. PCA9685 generates control signals; it does not power the servos.

## Development Roadmap

1. Project foundation
2. Mechanical design and fabrication
3. Servo calibration and joint control
4. Standing posture and locomotion
5. Mobile joystick control
6. Instrumentation and sensor integration
7. Basic autonomous behaviour
8. Future AI-assisted interaction

## Repository Structure

- `docs/` – Architecture and technical documentation
- `hardware/` – Mechanical and electronic design
- `firmware/` – ESP32 firmware
- `mobile-controller/` – Mobile control interface
- `simulation/` – Simulation experiments
- `testing/` – Validation and test results
- `ai-extension/` – Future AI capabilities
- `media/` – Project images and videos

## Current Status

**Stage:** Initial repository setup.

All specifications and capabilities will be documented as they are designed, implemented and tested.

## Development Philosophy

Build incrementally. Measure performance. Validate hardware. Document failures and improvements.
