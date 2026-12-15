# Electrical Architecture

## 1. Purpose and Status

This document defines the electrical architecture and wiring of the Intelligent
Quadruped Robot.

The topology is proposed from the current project hardware plan. Values marked
**TBD** or **verify** must be confirmed from the exact component markings,
datasheets, and measurements before the circuit is energized.

This document is not a substitute for a verified schematic. It is the
engineering reference used to create the schematic, physical wiring drawing,
and assembly checks.

## 2. System Scope

The current robot architecture contains:

- One ESP32 development board as the main controller.
- One PCA9685 16-channel PWM driver.
- Eight SG90-class servo motors, two per leg.
- One IMU.
- One distance sensor.
- One INA219 or equivalent power-monitoring module.
- One logic/controller power supply.
- One separate servo power supply.
- An optional ESP32-CAM vision module.

The exact ESP32 board, IMU, distance sensor, current monitor, battery, and
regulator models remain to be verified.

## 3. System Block Diagram

```mermaid
flowchart LR
    MOBILE[Mobile controller / Wi-Fi]
    ESP32[ESP32 controller]
    PCA[PCA9685 PWM driver]
    SERVO[Eight SG90-class servos]
    IMU[IMU]
    DIST[Distance sensor]
    INA[INA219 / power monitor]
    CAM[Optional ESP32-CAM]

    MOBILE -->|Wi-Fi control commands| ESP32
    ESP32 -->|I2C control commands| PCA
    PCA -->|PWM channels 0-7| SERVO
    ESP32 -->|I2C data| IMU
    ESP32 -->|Sensor interface: TBD| DIST
    ESP32 -->|I2C data| INA
    CAM -->|Optional vision data| ESP32

    LOGIC[Logic / controller supply]
    SERVO_SUPPLY[Servo supply]

    LOGIC --> ESP32
    LOGIC -->|Regulated logic rail| IMU
    LOGIC -->|Regulated logic rail| DIST
    LOGIC -->|Regulated logic rail| INA
    SERVO_SUPPLY -->|Servo rail| PCA
    SERVO_SUPPLY -->|Servo rail| SERVO
```

The ESP32 controls the system, but it does not provide the high-current supply
required by the eight servos. The PCA9685 generates PWM signals; it does not
provide servo motor power.

## 4. Electrical Schematic

The following diagram shows the intended electrical relationship. It is a
working schematic reference, not a replacement for a verified circuit diagram.

```mermaid
flowchart TB
    subgraph LOGIC[Controller and sensor power]
        LPS[Logic supply / regulator]
        ESP[ESP32 development board]
        IMU[IMU]
        DIST[Distance sensor]
        INA[INA219 / power monitor]
        LPS -->|3.3 V or board-approved input| ESP
        LPS -->|Voltage and logic level: verify| IMU
        LPS -->|Voltage and logic level: verify| DIST
        LPS -->|Voltage and logic level: verify| INA
    end

    subgraph ACTUATION[Actuation power and control]
        SPS[Servo supply: voltage TBD]
        PCA[PCA9685]
        S0[Servo 0]
        S1[Servo 1]
        S2[Servo 2]
        S3[Servo 3]
        S4[Servo 4]
        S5[Servo 5]
        S6[Servo 6]
        S7[Servo 7]
        SPS -->|V+ servo rail| PCA
        SPS -->|Servo rail| S0
        SPS -->|Servo rail| S1
        SPS -->|Servo rail| S2
        SPS -->|Servo rail| S3
        SPS -->|Servo rail| S4
        SPS -->|Servo rail| S5
        SPS -->|Servo rail| S6
        SPS -->|Servo rail| S7
        PCA -->|PWM 0| S0
        PCA -->|PWM 1| S1
        PCA -->|PWM 2| S2
        PCA -->|PWM 3| S3
        PCA -->|PWM 4| S4
        PCA -->|PWM 5| S5
        PCA -->|PWM 6| S6
        PCA -->|PWM 7| S7
    end

    ESP -->|GPIO21 / SDA: proposed| PCA
    ESP -->|GPIO22 / SCL: proposed| PCA
    ESP -->|I2C SDA: proposed| IMU
    ESP -->|I2C SCL: proposed| IMU
    ESP -->|I2C SDA: proposed| INA
    ESP -->|I2C SCL: proposed| INA
    ESP -->|GPIO / interface: TBD| DIST

    ESP -.->|Common ground| PCA
    LPS -.->|Common ground| ESP
    SPS -.->|Common ground| PCA
    SPS -.->|Common ground| ESP
```

### 4.1 Signal and power rails

| Rail / signal | Source | Destination | Voltage / level | Status |
|---|---|---|---|---|
| Controller supply | Logic supply / regulator | ESP32 | Board-approved input; 3.3 V logic | Verify |
| PCA9685 logic supply | ESP32 3.3 V or approved regulator | PCA9685 VCC | 3.3 V | Verify module |
| PCA9685 servo supply | Servo supply | PCA9685 V+ | Servo voltage; expected 5 V for SG90-class servos | Verify |
| Servo power | Servo supply | Eight servos | Servo voltage; expected 5 V | Verify |
| I2C SDA | ESP32 GPIO21 (proposed) | PCA9685, IMU, INA219 | 3.3 V | Verify pin |
| I2C SCL | ESP32 GPIO22 (proposed) | PCA9685, IMU, INA219 | 3.3 V | Verify pin |
| PWM 0-7 | PCA9685 channels | Eight servos | Servo control pulse; 3.3 V or 5 V compatible | Verify |
| Distance interface | ESP32 GPIO(s) | Distance sensor | Interface and voltage TBD | Verify |
| Common ground | Logic and servo supplies | ESP32, PCA9685, sensors, servos | 0 V reference | Required |

The PCA9685 VCC and V+ terminals have different purposes. VCC supplies the
driver logic; V+ supplies the servo output rail. Do not use V+ as a logic supply.

## 5. Physical Wiring Diagram

The following diagram is a module-level wiring guide. It intentionally avoids
claiming pin names that have not been verified against the selected boards.

```text
                         LOGIC / CONTROLLER SUPPLY
                                     |
                                     +---- ESP32 VIN / approved input
                                     |
                                     +---- ESP32 3V3 -> PCA9685 VCC
                                     |
                                     +---- Sensor VCC rails

ESP32 GPIO21 (SDA, proposed) --------+---- PCA9685 SDA
                                     +---- IMU SDA
                                     +---- INA219 SDA

ESP32 GPIO22 (SCL, proposed) --------+---- PCA9685 SCL
                                     +---- IMU SCL
                                     +---- INA219 SCL

ESP32 GPIO TBD -----------------------+---- Distance sensor signal

                         SERVO SUPPLY (voltage TBD)
                                     |
                                     +---- PCA9685 V+
                                     |
                                     +---- Servo 0-7 VCC

PCA9685 PWM0 ------------------------+---- Servo 0 signal
...
PCA9685 PWM7 ------------------------+---- Servo 7 signal

All module grounds ------------------------------------- Common ground
```

### 5.1 Connector and wire requirements

| Connection | Minimum conductor | Connector / termination | Notes |
|---|---|---|---|
| Servo supply to PCA9685 V+ | Verify from measured peak current | High-current terminal or connector | Use a short, low-resistance run |
| Servo supply to servos | Verify from measured peak current | Separate supply distribution | Avoid long thin wires |
| Servo signal | 26 AWG or suitable signal wire | Dupont / JST / soldered terminal | Keep away from motor current wires |
| I2C bus | 26-28 AWG signal wire | Header or connector | Short runs; pull-ups verified |
| Common ground | Same current rating as supply path | Secure shared ground point | Do not use a GPIO pin as ground |

Wire gauge and connector ratings must be finalized from measured current,
wire length, and the exact servo and battery specifications.

## 6. Power Distribution

```mermaid
flowchart LR
    BATTERY[Battery / power source: TBD]
    LOGIC_REG[Logic regulator: TBD]
    SERVO_REG[Servo regulator: TBD]
    ESP[ESP32]
    SENSORS[Sensors and power monitor]
    PCA[PCA9685 V+]
    SERVOS[Eight servos]

    BATTERY --> LOGIC_REG
    BATTERY --> SERVO_REG
    LOGIC_REG --> ESP
    LOGIC_REG --> SENSORS
    SERVO_REG --> PCA
    SERVO_REG --> SERVOS
    ESP -->|I2C control| PCA
    PCA -->|PWM| SERVOS
```

The final design must use a supply or regulator with enough current capacity
for the selected servos. The servo supply must be independently rated and must
not be taken from the ESP32 3.3 V or 5 V pins.

The logic and servo grounds must share a suitable common reference. The
servo supply should be protected from voltage drops and transients with
appropriate capacitance and physical layout.

### 6.1 Power budget

| Load | Quantity | Voltage | Current | Status |
|---|---:|---|---|---|
| ESP32 board | 1 | TBD | TBD | Measure in operation |
| PCA9685 logic | 1 | 3.3 V | TBD | Measure |
| IMU | 1 | TBD | TBD | Datasheet |
| Distance sensor | 1 | TBD | TBD | Datasheet |
| INA219 / monitor | 1 | TBD | TBD | Datasheet |
| SG90-class servos | 8 | Expected 5 V | TBD per servo; peak and stall current required | Datasheet and measurement |
| Optional ESP32-CAM | 1 | TBD | TBD | Datasheet |

The servo supply current is not calculated by adding only nominal running
currents. The design must account for simultaneous movement, stall/peak current,
wire losses, supply tolerance, and a conservative margin.

## 7. ESP32 Pin Assignment

The following assignments are proposed and must be checked against the exact
ESP32 development board.

| Function | ESP32 pin | Direction | Connection | Status |
|---|---|---|---|---|
| I2C SDA | GPIO21 | Bidirectional | PCA9685, IMU, INA219 SDA | Proposed default |
| I2C SCL | GPIO22 | Output | PCA9685, IMU, INA219 SCL | Proposed default |
| Distance sensor | TBD | TBD | Exact sensor interface | To assign |
| Optional camera | TBD | TBD | ESP32-CAM is separate hardware | Not assigned |
| Emergency stop input | TBD | Input | Optional hardware stop | Future |

GPIO21 and GPIO22 are common ESP32 DevKit defaults, but they are not valid
until the exact board pinout and firmware configuration are verified.

## 8. I2C Communication Map

| Device | Proposed address | Bus voltage | Pull-ups | Status |
|---|---|---|---|---|
| PCA9685 | 0x40 default | 3.3 V logic | Verify module pull-ups | Verify address pins |
| IMU | TBD | TBD | Verify required pull-ups | Datasheet |
| INA219 | 0x40 or alternate, module-dependent | TBD | Verify address pins | Datasheet |
| Distance sensor | TBD | TBD | Verify | Only if I2C-based |

The I2C bus is shared. Address conflicts must be checked before firmware
initialization. SDA and SCL are 3.3 V signals unless the exact module and
datasheet explicitly permit another level.

## 9. Servo Channel Map

| Channel | Component | Leg / joint | Status |
|---|---|---|---|
| PCA9685 PWM0 | Servo 0 | Front-left joint: TBD | Assign during wiring |
| PCA9685 PWM1 | Servo 1 | Front-left joint: TBD | Assign during wiring |
| PCA9685 PWM2 | Servo 2 | Front-right joint: TBD | Assign during wiring |
| PCA9685 PWM3 | Servo 3 | Front-right joint: TBD | Assign during wiring |
| PCA9685 PWM4 | Servo 4 | Rear-left joint: TBD | Assign during wiring |
| PCA9685 PWM5 | Servo 5 | Rear-left joint: TBD | Assign during wiring |
| PCA9685 PWM6 | Servo 6 | Rear-right joint: TBD | Assign during wiring |
| PCA9685 PWM7 | Servo 7 | Rear-right joint: TBD | Assign during wiring |

The final leg and joint assignments must match the physical servo installation.
The firmware must not assume a channel is correct until it is tested.

## 10. Component Datasheet References

| Component | Required reference | Status |
|---|---|---|
| ESP32 development board | Exact board pinout and input-voltage specification | TBD |
| PCA9685 module | Module schematic, VCC/V+ arrangement, address pins | TBD |
| SG90-class servo | Exact model, operating voltage, PWM range, speed, torque, stall current | TBD |
| IMU | Exact model, voltage, interface, address | TBD |
| Distance sensor | Exact model, voltage, interface, address or GPIO timing | TBD |
| INA219 / monitor | Exact model, address, shunt rating, measurement range | TBD |
| Battery / power source | Voltage, capacity, discharge rating, protection | TBD |
| Logic regulator | Input/output range, current capacity, thermal limits | TBD |
| Servo regulator | Input/output range, current capacity, transient behavior | TBD |

References should be stored in a repository datasheet folder or linked to the
manufacturer's official document. Do not label an internet reference image as
the robot's actual circuit.

## 11. Assembly and Verification Procedure

1. Verify every component model and pinout.
2. Confirm voltage and logic-level compatibility.
3. Confirm I2C addresses and resolve conflicts.
4. Check the PCA9685 VCC and V+ arrangement.
5. Build the circuit on a bench with no servo load.
6. Measure logic supply voltage and ground continuity.
7. Test ESP32-to-PCA9685 I2C communication.
8. Test one servo with the separate servo supply.
9. Measure servo supply voltage during movement.
10. Add one servo at a time and observe current and voltage drops.
11. Test all eight servos with safe limits.
12. Integrate the IMU, distance sensor, and power monitor.
13. Record measured values and photographs of the completed circuit.

## 12. Electrical Safety Checks

- Never apply 5 V directly to an ESP32 GPIO pin unless the exact board and pin
  are explicitly 5 V tolerant.
- Never power the servos from the ESP32 3.3 V or 5 V output.
- Never connect the servo supply without a common ground reference.
- Never route combined servo current through a small sensor module unless its
  current rating is verified.
- Use a fuse or suitable overcurrent protection for the battery and servo
  supply.
- Use reverse-polarity protection and an accessible power disconnect.
- Keep high-current servo wiring separated from I2C and sensor wiring.
- Check polarity and continuity before applying power.
- Use a current-limited bench supply for initial tests.
- Disconnect power before changing wiring.

## 13. Required Evidence

The following evidence should be added after hardware validation:

- Verified component datasheets.
- A circuit schematic produced from the actual modules.
- A physical wiring diagram with module pin labels.
- A power distribution diagram with measured ratings.
- Photographs of the assembled circuit.
- ESP32 GPIO and I2C pin-assignment table.
- Measured supply voltages and current values.
- Servo current measurements under load.
- I2C device scan results.
- Test records for each servo and sensor.

## 13.1 Third-Party Reference Images

The repository includes third-party reference images in
[hardware/reference-images.md](../hardware/reference-images.md). These images
are visual examples only:

![Third-party prototype wiring reference](../hardware/reference-images/prototype_wiring.jpeg)

![Third-party circuit schematic reference](../hardware/reference-images/circuit_schematic.png)

The source repository uses a 12-DOF robot and 3S LiPo power system. Its
schematic and wiring photo must not be treated as this project's verified
8-servo circuit.

## 14. Completion Checklist

- [ ] Exact ESP32 board verified
- [ ] PCA9685 module and address pins verified
- [ ] Eight servo models and ratings verified
- [ ] IMU model and interface verified
- [ ] Distance sensor model and interface verified
- [ ] INA219 or equivalent model verified
- [ ] Logic and servo supplies selected
- [ ] Power budget calculated and measured
- [ ] GPIO assignments confirmed
- [ ] I2C addresses checked
- [ ] Schematic reviewed
- [ ] Physical wiring diagram reviewed
- [ ] Circuit assembled and tested
- [ ] Actual circuit photographs added