# Intelligent Quadruped Robot
## Hardware Bill of Materials (BOM) and Component Engineering Reference

**Project:** Intelligent Quadruped Robot
**Controller:** ESP32
**Actuator architecture:** 4 legs × 2 degrees of freedom = 8 servo motors
**Servo control:** PCA9685 PWM driver
**Development stage:** Hardware inventory and specification verification

---

# 1. Purpose of This Document

This document records the hardware required to construct the Intelligent Quadruped Robot.

It is not merely a component list. It documents:

- The purpose of every component.
- Why the component is required.
- Its operating principle.
- Its electrical input requirements.
- Its output and function.
- Its connections to other components.
- Its role in the complete robot.
- Its verification and testing requirements.

**Specification policy:** A value marked *To be verified* must be checked against the actual component marking or manufacturer's datasheet before wiring or operation. Typical values are not substitutes for verified ratings.

# 2. Complete System Component Summary

| Subsystem | Component | Quantity | Status |
|---|---|---:|---|
| Processing | ESP32 development board | 1 | Model to verify |
| Actuation | Servo motors | 8 | Model to verify |
| Servo control | PCA9685 PWM driver | 1 | Model to verify |
| Orientation sensing | IMU | 1 | Model to verify |
| Distance sensing | ToF or ultrasonic sensor | 1 or more | Model to verify |
| Power monitoring | INA219 or equivalent | 1 | Model to verify |
| Vision | ESP32-CAM, optional | 1 | Availability to verify |
| Power | Logic supply | 1 | Rating to verify |
| Power | Servo supply | 1 | Rating to verify |
| Mechanical | Body frame and four legs | 1 set | Material and dimensions to verify |
| Interconnection | Wires, connectors, switches and fasteners | As required | To inventory |

# 3. Main Controller — ESP32

**Quantity:** 1
**Subsystem:** Embedded processing and control

### Purpose

The ESP32 acts as the main embedded controller. It coordinates motor commands, reads sensor information, communicates with the mobile controller and manages the robot's operating states.

### Why it is needed

The robot requires a central controller to coordinate eight actuators and multiple sensors. Without a controller, the motors and sensors cannot work together as a coordinated robotic system.

### Operating principle

The ESP32 is a microcontroller with a processor, memory, GPIO, communication interfaces and hardware peripherals.

It executes firmware that:

1. Receives movement commands.
2. Interprets the requested movement.
3. Calculates or selects the required joint positions.
4. Sends motor-control information to the PCA9685 through I²C.
5. Reads information from connected sensors.
6. Checks operating conditions and applies safety limits.

### Electrical specifications to verify

| Parameter | Specification |
|---|---|
| Board model | To be verified |
| Microcontroller variant | To be verified |
| Operating logic voltage | 3.3 V |
| Board input voltage | Depends on board and input pin |
| USB input | Depends on board design |
| GPIO logic | 3.3 V; not 5 V tolerant |
| Communication | Wi-Fi, Bluetooth and supported wired interfaces, depending on variant |
| Current consumption | Depends on board, radio activity and peripherals |

**Important:** The ESP32 chip uses 3.3 V logic. Do not apply 5 V directly to its GPIO pins. A development board may accept 5 V through a designated USB or VIN input, but this does not mean its GPIO pins accept 5 V.

### Input

- Movement commands from the mobile controller.
- Sensor readings.
- Feedback and status information.

### Output

- I²C commands to the PCA9685.
- Communication messages.
- Control signals to other compatible peripherals.

### How it is used in this robot

The ESP32 is the central controller. It does not directly supply the high current needed by eight servo motors. It sends position commands to the PCA9685, while a separate power supply provides servo power.

### Verification

- Identify the exact ESP32 board.
- Confirm its input voltage.
- Confirm GPIO and I²C pin assignments.
- Upload a basic firmware test.
- Verify serial communication.

# 4. Actuators — Servo Motors

**Quantity:** 8
**Arrangement:** 2 servos per leg
**Degrees of freedom:** 2 per leg

### Purpose

Servo motors produce the mechanical movement required for walking, turning, standing and changing the robot's posture.

### Why they are needed

A quadruped needs coordinated movement of its four legs. Two independently controlled joints per leg provide a simple mechanism for controlling leg position.

### Operating principle

A hobby servo typically contains:

- A DC motor.
- A gear reduction mechanism.
- A position-feedback mechanism.
- An internal electronic controller.

A PWM control signal communicates the desired position. The servo's internal controller drives the motor until the measured position approaches the requested position.

### Electrical specifications

The following values must be taken from the actual servo datasheet.

| Parameter | Required information |
|---|---|
| Manufacturer | To be verified |
| Exact model | To be verified |
| Operating voltage | Datasheet value required |
| No-load current | Datasheet value required |
| Operating current | Datasheet value required |
| Stall current | Datasheet value required |
| Stall torque | Datasheet value required |
| Speed | Datasheet value required |
| Rotation range | Datasheet value required |
| Control pulse range | Datasheet value required |
| Gear material | To be verified |

### Input

- Regulated servo supply voltage.
- PWM position-control signal.
- Common ground reference with the controller.

### Output

- Angular movement of the servo shaft.
- Mechanical torque delivered through the servo horn.

### How it is used

Each leg uses two servo motors. The firmware assigns each motor a joint role and calculates the requested joint positions.

The exact arrangement—hip/upper-leg and knee/lower-leg, for example—must match the mechanical design.

### Critical power requirement

The servo supply must be selected using the actual servo operating and stall-current specifications.

For eight servos, a conservative supply design must account for simultaneous movement and possible high-current conditions.

Do not power all eight servos from the ESP32 board's 5 V pin or a USB port.

# 5. Servo Controller — PCA9685

**Quantity:** 1
**Subsystem:** Multi-channel servo signal generation

### Purpose

The PCA9685 generates multiple PWM control signals for the robot's servo motors.

### Why it is needed

The ESP32 has limited convenient hardware resources for independently generating and managing multiple servo signals. The PCA9685 provides 16 PWM channels through an I²C interface.

Eight channels are required for the eight servos. The remaining channels can be reserved for future expansion.

### Operating principle

The PCA9685 is a 16-channel, 12-bit PWM controller.

The ESP32 communicates with it over I²C. The controller configures the PWM frequency and channel duty-cycle settings. Each channel produces a PWM signal used by a connected servo.

### Electrical specifications

| Parameter | Specification |
|---|---|
| IC | PCA9685 |
| PWM channels | 16 |
| Resolution | 12-bit |
| Communication | I²C |
| Logic supply (VCC) | IC operating range: 2.3–5.5 V |
| PWM frequency | Programmable; servo frequency must follow servo specifications |
| Servo supply terminal (V+) | Separate servo power rail |
| Module input voltage | Verify module implementation and ratings |

### Input

- I²C clock (SCL).
- I²C data (SDA).
- Logic supply (VCC).
- Separate servo supply (V+).

### Output

- Independent PWM signals on its channel outputs.

### How it is used

The ESP32 sends position settings over I²C. The PCA9685 generates PWM signals for the eight servo motors.

### Important electrical distinction

**The PCA9685 generates control signals; it does not provide the motor power required by the servos.**

The V+ terminal supplies the servo power rail on the module. It must be connected to a properly rated external servo supply.

The ESP32, PCA9685 logic ground and servo supply ground must share a suitable common reference.

# 6. Orientation Sensor — IMU

**Quantity:** 1
**Subsystem:** Motion and orientation measurement

### Purpose

The IMU measures the robot's movement and orientation.

### Why it is needed

A quadruped must detect changes in body orientation while standing and walking. An IMU provides measurements useful for detecting tilt, rotation and acceleration.

### Operating principle

An IMU typically combines:

- An accelerometer, which measures acceleration along three axes.
- A gyroscope, which measures angular velocity along three axes.

Some IMUs also contain a magnetometer.

Sensor-fusion algorithms can estimate orientation from these measurements. The accuracy and drift characteristics depend on the sensor and algorithm.

### Specifications to verify

| Parameter | Required information |
|---|---|
| Manufacturer and model | To be verified |
| Supply voltage | Datasheet value required |
| Logic voltage | To be verified |
| Communication | I²C or SPI, depending on model |
| Accelerometer range | To be verified |
| Gyroscope range | To be verified |
| Measurement rate | To be verified |
| Current consumption | To be verified |

### Input

- Electrical supply.
- Physical acceleration and rotation.

### Output

- Acceleration measurements.
- Angular velocity measurements.
- Orientation estimate after sensor processing.

### How it is used

The IMU is mounted securely on the robot body. Its measurements can later support posture monitoring, body stabilization and balance control.

# 7. Distance Sensor — ToF or Ultrasonic

**Quantity:** At least 1 for initial experiments; final quantity depends on sensor placement.

### Purpose

Measures distance between the robot and nearby objects.

### Why it is needed

Distance information can help the robot detect obstacles and avoid collisions.

### Operating principle

**Time-of-Flight sensor:** Emits light, commonly infrared, and estimates distance from the time taken for reflected light to return.

**Ultrasonic sensor:** Emits an ultrasonic pulse and measures the time taken for the reflected sound wave to return.

These are different technologies and have different environmental limitations.

### Specifications to verify

| Parameter | Required information |
|---|---|
| Exact sensor model | To be verified |
| Supply voltage | To be verified |
| Logic voltage | To be verified |
| Measurement range | Datasheet value required |
| Interface | I²C, GPIO or other supported interface |
| Update rate | To be verified |
| Current consumption | To be verified |
| Environmental limitations | To be documented |

### Input

- Electrical supply.
- Physical reflected light or sound from the surroundings.

### Output

- Distance measurement, usually expressed in millimetres or centimetres.

### How it is used

The sensor is mounted at a suitable position on the robot. The ESP32 reads distance values and can use them to trigger obstacle warnings or stop commands.

A single forward-facing sensor provides only limited directional coverage. Additional sensors or a camera may be needed for broader environmental perception.

# 8. Power Monitoring — INA219 or Equivalent

**Quantity:** 1, if the selected module is available.

### Purpose

Measures electrical voltage, current and calculated power in a monitored power path.

### Why it is needed

Monitoring current and voltage helps identify excessive electrical load, unexpected power consumption and battery-related problems.

### Operating principle

The INA219 is a digital current and power monitor. It measures the voltage across a shunt resistor and bus voltage, then communicates measurement data through I²C.

Power can be calculated from voltage and current.

### Specifications to verify

| Parameter | Specification |
|---|---|
| IC | INA219, if confirmed |
| Bus voltage measurement range | Up to 26 V |
| Shunt measurement | Depends on shunt resistor and configuration |
| Interface | I²C |
| Supply voltage | Depends on IC/module implementation |
| Current range | Depends on shunt resistor and thermal limits |
| Measurement accuracy | Depends on component, calibration and module |

### Input

- Voltage and current from the monitored electrical path.
- Electrical supply.
- I²C communication from the ESP32.

### Output

- Bus voltage reading.
- Shunt voltage reading.
- Current measurement.
- Calculated power measurement.

### How it is used

The monitor is installed in a suitable power path and configured for its actual shunt resistance and current rating.

**Important:** The INA219 is not a power supply, motor driver or battery charger. Its current rating is not unlimited. Do not route the combined servo current through a small sensor module unless the complete module and shunt are explicitly rated for that load.

# 9. Optional Vision Module — ESP32-CAM

**Quantity:** 1, if available.

### Purpose

Provides camera-based image capture for future visual perception experiments.

### Why it is needed

A camera can provide visual information about the surroundings, objects and navigation environment.

### Operating principle

The camera captures image data and passes it to the ESP32-CAM module for processing or transmission.

### Specifications to verify

| Parameter | Required information |
|---|---|
| Exact board model | To be verified |
| Camera sensor | To be verified |
| Operating voltage | Board-specific |
| Current consumption | Depends on Wi-Fi, camera and board |
| Wireless interface | Depends on board |
| Image resolution | Sensor and firmware dependent |
| GPIO availability | Board-specific |

### Input

- Electrical supply.
- Light reflected from the environment.

### Output

- Digital image frames.
- Image stream or captured image data.

### How it is used

The camera may initially transmit images to an external computer for computer-vision experiments.

Visual-language-model processing should be treated as a future system extension, not an assumed capability of the basic ESP32 controller.

# 10. Power Supply Architecture

The robot has two distinct electrical power requirements:

1. Logic and sensing power for the ESP32 and sensors.
2. High-current actuator power for the eight servo motors.

### 10.1 Logic supply

**Purpose:** Powers the ESP32 and compatible sensor electronics.

The exact input voltage depends on the selected development board and its regulator design.

### 10.2 Servo supply

**Purpose:** Supplies the electrical energy required by the eight servo motors.

The supply voltage must match the selected servo specifications.

Its current capability must be calculated from the servo current requirements, including simultaneous movement and high-load conditions.

### 10.3 Current calculation

For an initial conservative estimate:

\[
I_{\text{servo,design}} \geq \sum_{n=1}^{8} I_{\text{servo,required},n}
\]

The appropriate design current depends on the expected simultaneous load and the manufacturer's current ratings. Stall current is an important worst-case consideration, but the supply, wiring, connectors and protection must all be designed together.

### 10.4 Power safety requirements

- Never power eight servos directly from the ESP32.
- Never assume a USB power bank can supply the required servo current.
- Use a regulated supply compatible with the servo voltage.
- Use suitably rated wires and connectors.
- Provide appropriate overcurrent protection.
- Check polarity before powering the circuit.
- Establish a common ground reference between the controller and servo driver.
- Keep high-current servo wiring appropriately separated from sensitive signal wiring.
- Verify voltage under load, not only when disconnected.

# 11. Mechanical Hardware

### Purpose

The mechanical structure supports the electronics and converts servo rotation into leg movement.

### Required parts

| Component | Quantity | Purpose |
|---|---:|---|
| Main body frame | 1 | Supports electronics and legs |
| Upper leg links | 4 | Connects body-side joints to lower links |
| Lower leg links | 4 | Transfers joint movement to the feet |
| Servo mounts | As required | Holds servo motors securely |
| Servo horns | 8 or as required | Transfers servo rotation to the mechanism |
| Fasteners | As required | Secures mechanical assembly |
| Feet | 4 | Contact the ground |

**Mechanical material, dimensions, thickness, fastener sizes and actual quantities must be recorded from the final design and physical assembly.**

# 12. Interconnection and Supporting Hardware

These components provide the electrical and mechanical connections needed for assembly.

| Component | Purpose |
|---|---|
| Jumper wires | Low-current signal connections |
| Power wires | Carry supply current |
| Connectors | Provide reliable removable electrical connections |
| Power switch | Allows controlled power isolation |
| Fuse or suitable protection | Helps protect against excessive current |
| Mounting hardware | Secures electronic modules |
| Insulation and cable management | Prevents accidental shorts and wire damage |

Wire gauge and connector ratings must be selected according to the actual load current and cable length.

# 13. System-Level Operating Sequence

1. The logic supply powers the ESP32 and compatible electronics.
2. The ESP32 starts the firmware and initializes communication.
3. The ESP32 establishes I²C communication with the PCA9685.
4. The PCA9685 is configured for the servo-control frequency.
5. Sensor modules are initialized and checked.
6. The robot receives a movement command from the mobile controller.
7. The ESP32 interprets the requested movement.
8. The ESP32 sends joint-position commands to the PCA9685.
9. The PCA9685 generates PWM signals for the servo motors.
10. The servo motors move the leg joints.
11. Sensors provide measurements for monitoring and future feedback control.
12. The firmware checks operating limits and handles faults.

# 14. Required Hardware Verification Record

Before finalizing this BOM, verify the following from the actual components.

| Item | Verification |
|---|---|
| ESP32 | Exact board and input voltage |
| Servos | Exact model, operating voltage, stall current and torque |
| PCA9685 | Module pinout, logic supply and servo supply arrangement |
| IMU | Exact model, supply and logic levels |
| Distance sensor | Exact model, interface and voltage |
| INA219 | Shunt value, module rating and wiring |
| ESP32-CAM | Exact board and supply requirements |
| Battery or power bank | Output voltage, rated current and capacity |
| Wiring | Current and voltage ratings |
| Mechanical parts | Material, dimensions and mounting details |

# 15. Validation Checklist
check these details for safer completion of bot.

- [ ] Physical component inventory completed.
- [ ] Exact component models recorded.
- [ ] Manufacturer datasheets collected.
- [ ] Voltage compatibility checked.
- [ ] Current requirements calculated.
- [ ] Servo power supply selected and verified.
- [ ] Wiring and connector ratings checked.
- [ ] ESP32 tested independently.
- [ ] PCA9685 communication tested.
- [ ] Individual servo operation tested.
- [ ] Sensor readings tested.
- [ ] Full-system power test completed.
- [ ] Assembly inspection completed.

# 16. Engineering Notes

This BOM is the hardware reference for the actual robot build.

Any change in the selected servo, controller, sensor, battery or power architecture must be reflected in this document.

Do not mark a component as tested merely because it has been purchased or connected. Record actual test results separately in the project's testing documentation.

**Design principle:** Every component must have a defined purpose, compatible electrical specifications, a documented connection and a verifiable contribution to the robot's operation.