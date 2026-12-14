
# System Architecture

## 1. Architecture Overview

The Intelligent Quadruped Robot follows a modular embedded robotics architecture. The ESP32 acts as the primary controller, managing servo commands, sensor communication, and wireless control.

## 2. System Block Diagram

```text
              MOBILE APPLICATION
                      |
                 Wi-Fi Control
                      |
                      v
                +-----------+
                |   ESP32   |
                | Controller|
                +-----------+
                  |       |
              I2C |       | GPIO / Communication
                  |       |
           +------+--+    +----------------+
           | PCA9685 |    | Sensors        |
           | Driver  |    | IMU            |
           +---------+    | Distance Sensor|
                |         | Power Monitor  |
           PWM Signals    +----------------+
                |
          +-----+------+
          |            |
       Servos       Servos
       (4 Legs)     (8 Total)

          Optional Vision
             ESP32-CAM
```

## 3. Main Subsystems

### 3.1 Embedded Controller
- ESP32 development board.
- Executes movement commands.
- Handles sensor communication.
- Manages wireless connectivity.
- Implements basic safety logic.

### 3.2 Actuator Control
- PCA9685 16-channel PWM driver.
- Eight servo motors.
- Two degrees of freedom per leg.
- Coordinated joint movement.

### 3.3 Sensor Subsystem
- IMU for orientation monitoring.
- ToF or ultrasonic sensor for distance measurement.
- INA219 for electrical power monitoring.

### 3.4 Wireless Control
- Wi-Fi communication between mobile interface and ESP32.
- Joystick-based movement commands.
- Command validation and emergency stop functionality.

### 3.5 Optional Vision Subsystem
- ESP32-CAM for image capture.
- Future exploration of external vision processing.
- Potential integration with higher-level AI systems.

## 4. Communication Interfaces

| Interface | Connection | Purpose |
|---|---|---|
| I2C | ESP32 to PCA9685 | Servo PWM control |
| I2C | ESP32 to IMU | Orientation data |
| I2C | ESP32 to INA219 | Power monitoring |
| GPIO | ESP32 to distance sensor | Sensor triggering / data |
| Wi-Fi | Mobile to ESP32 | Wireless control |

Actual pin assignments and sensor interfaces will be finalized during hardware design.

## 5. Control Architecture

The control system will be developed in stages:

1. Receive movement commands.
2. Validate commands and safety conditions.
3. Calculate desired joint positions.
4. Generate PWM signals through PCA9685.
5. Move the corresponding servo motors.
6. Monitor sensor information.
7. Apply appropriate control or stop commands.

### 5.1 Control Objectives

- Control eight servo motors independently.
- Coordinate the movement of four legs.
- Develop stable standing and sitting positions.
- Implement basic walking sequences.
- Support wireless joystick control.
- Integrate sensor feedback.
- Implement emergency-stop functionality.

### 5.2 Movement Stages

1. Test each servo independently and establish safe movement limits.
2. Develop standing, sitting, and controlled posture transitions.
3. Coordinate all four legs.
4. Explore basic walking sequences and evaluate stability.
5. Use IMU and distance measurements for feedback and obstacle response.

### 5.3 Safety Constraints

- Define safe servo angle limits.
- Avoid sudden large movements.
- Prevent mechanical joint collisions.
- Stop movement when communication is lost.
- Provide an emergency-stop command.
- Monitor supply voltage and abnormal current where supported.
- Test movement with the robot safely supported before ground operation.

## 6. Future System Expansion

The architecture may later support:
- ROS 2 integration through an external computer.
- Computer vision and object detection.
- Voice-based interaction.
- Vision-Language Model integration.
- Sensor-assisted autonomous navigation.

## 7. Design Principle

The architecture separates low-level motor control from higher-level
intelligence. The ESP32 remains responsible for real-time actuator commands
and basic safety, while computationally demanding AI and vision tasks can be
handled by an external computer.
