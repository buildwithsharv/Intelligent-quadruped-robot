
# Mechanical Design

## 1. Design Overview

The Intelligent Quadruped Robot is designed as a compact four-legged robotic platform with coordinated leg movement.

The mechanical structure consists of a central body and four articulated legs. Each leg has two degrees of freedom, resulting in eight actuated joints.

## 2. Proposed Design Specifications

| Parameter | Proposed Specification |
|---|---|
| Robot configuration | Quadruped |
| Number of legs | 4 |
| Degrees of freedom per leg | 2 |
| Total actuated joints | 8 |
| Total servo motors | 8 |
| Final body dimensions | To be determined |
| Main controller | ESP32 |
| Actuator driver | PCA9685 |

**Note:** These are preliminary design specifications. Final dimensions will
be confirmed after CAD modelling and component selection.

## 2.1 Current Foam Cut Layout

A one-page foam cut layout is available in
[foam_dimensions.pdf](./foam_dimensions.pdf). Derived dimensions and
measurement limitations are recorded in
[foam-dimensions.md](./foam-dimensions.md).

The foam layout is a current fabrication reference, not a confirmed full
robot dimension specification.

## 2.2 Third-Party Visual References

The repository includes third-party full-robot images in
[hardware/reference-images.md](../hardware/reference-images.md). They show a
different 12-DOF robot and are visual references only.

![Third-party quadruped top view](../hardware/reference-images/quadruped_top_view.jpeg)

![Third-party quadruped front view](../hardware/reference-images/quadruped_front_view.jpeg)

## 3. Mechanical Structure

### 3.1 Central Body
The central body will support:
- ESP32 controller.
- PCA9685 servo driver.
- Battery and power distribution.
- Sensor modules.
- Optional camera module.

The body should provide sufficient space for wiring, mounting, and maintenance.

### 3.2 Leg Assembly

The robot consists of four legs:
- Front-left leg.
- Front-right leg.
- Rear-left leg.
- Rear-right leg.

Each leg uses two servo-driven joints to generate coordinated movement.

### 3.3 Degrees of Freedom

Each leg contains:

1. Hip joint – controls the movement of the upper leg.
2. Knee joint – controls the movement of the lower leg.

Four legs multiplied by two joints per leg gives eight actuated degrees of freedom.

## 4. Material Considerations

Potential materials include:
- 3D-printed PLA for initial prototyping.
- PETG for components requiring improved toughness.
- Aluminium brackets or plates where additional stiffness is required.
- Screws, nuts, and mechanical fasteners for assembly.

Final material selection will depend on load, weight, fabrication method, and cost.

## 5. Mechanical Design Considerations

- Keep the centre of gravity close to the body centre.
- Distribute the battery and electronics carefully.
- Minimize unnecessary structural weight.
- Ensure sufficient clearance between moving joints.
- Provide secure servo mounting.
- Protect wiring from moving components.
- Design components for easy replacement and maintenance.

## 6. Mechanical Development Workflow

1. Establish preliminary robot dimensions from the foam layout and CAD.
2. Select suitable servo motors.
3. Determine joint geometry and linkage lengths.
4. Create a CAD model.
5. Check joint clearances and movement limits.
6. Fabricate the body and leg components.
7. Assemble the mechanical structure.
8. Test joint movement and structural stability.

## 7. Future Improvements

Potential improvements include:
- Optimized leg geometry.
- Reduced structural weight.
- Improved foot contact and grip.
- Better weight distribution.
- Mechanical modifications based on locomotion testing.

## 8. Current Status

Mechanical design specifications are preliminary. CAD modelling, fabrication, assembly, and physical testing will be documented as they are completed.
