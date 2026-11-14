## 4.1 ESTABLISHING FUNCTIONS

| SL.NO | FUNCTIONS |
|---|---|
| 01 | OPEN GATE |
| 02 | CLOSE GATE |
| 03 | SLIDE ON WHEELS |
| 04 | START AND STOP MOTOR |
| 05 | REVERSE DIRECTION |
| 06 | STOP AT END POSITIONS |
| 07 | GUIDE THE GATE |
| 08 | SUPPLY POWER |
| 09 | SUPPORT THE STRUCTURE |

## 4.2 FUNCTION TREE

```mermaid
flowchart TD
    A[Open and Close Gate Automatically] --> B[Provide Motion]
    A --> C[Guide Motion]
    A --> D[Control Motion]
    A --> E[Supply Power]
    A --> F[Support Structure]
    B --> B1[DC Motor]
    B --> B2[Pulley and String]
    C --> C1[Wheels]
    C --> C2[Cardboard Track]
    D --> D1[Switch / Push Button]
    D --> D2[Reverse Wiring]
    D --> D3[Cardboard End Stoppers]
    E --> E1[Battery]
    E --> E2[Connecting Wires]
    F --> F1[Cardboard Base]
    F --> F2[Cardboard Pillars]
```

## 4.3 MORPHOLOGICAL CHART

| Function | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Provide motion | DC motor with pulley and string | DC motor with wheel friction drive | DC motor with rubber band belt |
| Guide the gate | Wheels on cardboard track | Wheels on grooved cardboard rail | Cardboard-on-cardboard sliding |
| Control | Push button | Toggle switch (reverses wires) | Two push buttons (open / close) |
| Stop at ends | Cardboard stopper | Manual switch off | Stopper plus manual switch off |
| Power | AA battery holder | 9 V battery | Two battery packs |
| Structure | Cardboard pillars and base | Folded corrugated box frame | Double-layer cardboard frame |
| Finish | Paint | Coloured paper | Plain cardboard |

## 4.4 GENERATED CONCEPTS

### DESIGN 1
Sliding gate pulled by a DC motor through pulley and string. Wheels run on a cardboard track and a toggle switch reverses the direction. Cardboard stoppers at both ends.
(Insert sketch here)

### DESIGN 2
Sliding gate moved by a wheel on the motor shaft pressed against the gate (friction drive). One push button and cardboard end stoppers.
(Insert sketch here)

### DESIGN 3
Sliding gate driven by a rubber band belt between two pulleys. Two push buttons, one for open and one for close.
(Insert sketch here)

### DESIGN 4
Hinged swing gate opened by a string wound on a pulley fixed to the DC motor. A toggle switch gives forward and reverse.
(Insert sketch here)

### DESIGN 5
Two-leaf sliding gate where both leaves open in opposite directions, pulled by one string loop over a motor pulley. One toggle switch.
(Insert sketch here)

### DESIGN 6
Vertical lift gate raised and lowered by string winding on the motor spool. Wheels guide it in cardboard side rails and a push button controls the motor.
(Insert sketch here)