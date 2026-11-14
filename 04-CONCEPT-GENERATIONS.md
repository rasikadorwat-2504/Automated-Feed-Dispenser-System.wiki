## 4.1 ESTABLISHING FUNCTIONS

| SL.NO | FUNCTIONS |
|---|---|
| 01 | OPEN GATE |
| 02 | CLOSE GATE |
| 03 | SLIDE ON TRACK |
| 04 | DRIVE USING MOTOR |
| 05 | REVERSE DIRECTION |
| 06 | START AND STOP |
| 07 | STOP AT END POSITIONS |
| 08 | SUPPLY POWER |
| 09 | SUPPORT STRUCTURE |

## 4.2 FUNCTION TREE

```mermaid
graph LR
A[Open and Close Gate Automatically] --> B[Provide Motion]
A --> C[Guide Motion]
A --> D[Control Motion]
A --> E[Supply Power]
A --> F[Support Structure]
B --> B1[Drive using motor]
B --> B2[Convert rotation to linear motion]
C --> C1[Slide on track]
C --> C2[Keep gate aligned]
D --> D1[Start and stop]
D --> D2[Reverse direction]
D --> D3[Stop at end positions]
E --> E1[Store energy in battery]
E --> E2[Connect through wires]
F --> F1[Hold gate on frame]
F --> F2[Stand on base and pillars]
```

## 4.3 MORPHOLOGICAL CHART

| Function | Option 1 | Option 2 | Option 3 | Option 4 |
|---|---|---|---|---|
| Drive using motor | DC gear motor | DC motor with reduction gear | Geared toy motor | Hand crank |
| Convert rotation to linear motion | Rack and pinion | Belt and pulley | String and spool | Lead screw |
| Slide on track | Wheels on track | Sliding rail | Hinged swing | Roller bearings |
| Start and stop | Push button | Toggle switch | Slide switch | Rocker switch |
| Reverse direction | DPDT switch | Two push buttons | Manual wire swap | Reversing slide switch |
| Stop at end positions | Cardboard stopper | Rubber stopper | String stopper | Foam stopper |
| Supply power | AA battery pack | 9 V battery | Rechargeable cell | Power adapter |
| Support structure | Cardboard frame | Wooden frame | Plastic sheet frame | Foam board frame |

## 4.4 GENERATED CONCEPTS

### DESIGN 1
![Design 1](add-your-image-link-here)

DC gear motor, belt and pulley, wheels on track, push button with DPDT switch, cardboard stopper, AA battery pack, cardboard frame.

### DESIGN 2
![Design 2](add-your-image-link-here)

DC gear motor, rack and pinion, sliding rail, toggle switch, rubber stopper, 9 V battery, cardboard frame.

### DESIGN 3
![Design 3](add-your-image-link-here)

DC gear motor, string and spool, wheels on track, two push buttons, string stopper, AA battery pack, foam board frame.

### DESIGN 4
![Design 4](add-your-image-link-here)

DC gear motor, lead screw, roller bearings, rocker switch, foam stopper, rechargeable cell, cardboard frame.

### DESIGN 5
![Design 5](add-your-image-link-here)

DC motor with reduction gear, hinged swing gate, slide switch, rubber stopper, 9 V battery, plastic sheet frame.

### DESIGN 6
![Design 6](add-your-image-link-here)

Geared toy motor, rack and pinion, sliding rail, reversing slide switch, cardboard stopper, AA battery pack, wooden frame.