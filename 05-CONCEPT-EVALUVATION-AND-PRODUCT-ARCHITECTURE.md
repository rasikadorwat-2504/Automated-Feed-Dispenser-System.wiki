
# 05 CONCEPT SELECTION

## PUGH CHART

| Criteria | Sliding Gate | Rotating Disc | Screw Mechanism | Servo Flap |
|----------|:------------:|:-------------:|:---------------:|:----------:|
| Low Cost | + | 0 | - | + |
| Easy Manufacturing | + | 0 | - | + |
| Easy Maintenance | + | 0 | - | + |
| Compact Design | 0 | + | 0 | + |
| Simple Operation | + | 0 | - | + |
| **Total (+)** | **4** | **1** | **0** | **5** |
| **Total (-)** | **0** | **0** | **4** | **0** |

**Selected Concept:** Servo Flap Mechanism

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN

1. **Low Cost:** The servo flap mechanism requires fewer components.
2. **Easy Manufacturing:** It has a simple mechanical structure.
3. **Easy Maintenance:** The gate and servo motor can be accessed easily.
4. **Compact Design:** The mechanism occupies less space.
5. **Simple Operation:** ESP32 controls the servo motor using a simple signal.

## 5.2 SELECTED DESIGN

The Servo Flap Automatic Food Dispenser is selected as the final design.

**Reasons:**

1. Simple mechanical design.
2. Low manufacturing cost.
3. Easy electronic control.
4. Compact structure.
5. Easy assembly.
6. Suitable for dry food dispensing.

## 5.3 PRODUCT ARCHITECTURE

The product consists of five main systems:

1. Food Storage System
2. Input System
3. Control System
4. Dispensing System
5. Power Supply System

### 5.3.1 FUNCTION CLUSTERING

| Function | Component |
|----------|-----------|
| Store food | Food Container |
| Receive input | Push Button |
| Process input | ESP32 |
| Control movement | Servo Motor |
| Open and close gate | Dispensing Flap |
| Release food | Food Outlet |
| Supply power | Adapter |

### 5.3.2 SUBSYSTEMS

1. **Storage Subsystem:** Stores dry food safely inside the container.
2. **Input Subsystem:** The push button provides the command to start dispensing.
3. **Control Subsystem:** ESP32 processes the input signal and controls the servo motor.
4. **Dispensing Subsystem:** The servo motor operates the flap to release food.
5. **Power Subsystem:** Provides electrical power to the ESP32 and servo motor.

### 5.3.3 INTERACTION BETWEEN SUBSYSTEMS

| Subsystem Interaction | Description |
|-----------------------|-------------|
| Push Button – ESP32 | Input Signal |
| ESP32 – Servo Motor | Control Signal |
| Servo Motor – Flap | Mechanical Movement |
| Food Container – Outlet | Food Flow |
| Power Supply – ESP32 | Electrical Power |
| Power Supply – Servo | Electrical Power |

**Diagram 5.3: Product Architecture**

**Food Flow:**
```text
Food Container → Dispensing Flap → Food Outlet
```

**Control Flow:**
```text
Push Button → ESP32 → Servo Motor → Dispensing Flap
```

**Power Supply:**
```text
Power Supply → ESP32
Power Supply → Servo Motor
```
