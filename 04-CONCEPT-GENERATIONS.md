# 04 CONCEPT GENERATIONS

## 4.1 ESTABLISHING FUNCTIONS

| SL.NO | FUNCTIONS                |
|:-----:|--------------------------|
|  01   | STORE FEED               |
|  02   | DISPENSE FEED            |
|  03   | CONTROL PORTION QUANTITY |
|  04   | SCHEDULE FEEDING TIME    |
|  05   | CONTROL MOTOR            |
|  06   | DETECT FEED LEVEL        |
|  07   | MANUAL OPERATION         |
|  08   | ALERT USER               |
|  09   | SUPPLY POWER             |

## 4.2 FUNCTION TREE
<img width="1302" height="614" alt="image" src="https://github.com/user-attachments/assets/37110e99-c8c9-4ba3-8ba0-f87e52912660" />

## 4.3 MORPHOLOGICAL CHART

| FUNCTION | AUGER SCREW CONVEYOR | ROTARY VANE WHEEL | SERVO SLIDE GATE | VIBRATORY GATE | LOAD CELL WEIGHTED GATE | OPTION 6 | OPTION 7 |
|----------|---------------------|-------------------|------------------|----------------|-------------------------|----------|----------|
| Feed Storage | Gravity Hopper | Cylindrical Bin | Sloped Bottom Hopper | Sealed Tank | Agitator Hopper | - | - |
| Metering Mechanism | Auger Screw | Rotary Vane Wheel | Servo Slide Gate | Vibratory Gate | Weighted Gate | - | - |
| Actuator | DC Motor | Stepper Motor | Servo Motor | Vibration Motor | Solenoid | - | - |
| Portion Control | Run Time | Step/Rotation Count | Load Cell | Optical Drop Sensor | Level Sensor | - | - |
| Scheduling | RTC | MCU | Mechanical Timer | Wi-Fi / NTP | Manual Button | - | - |
| Controller | Arduino Nano | Arduino Nano | ESP32 | Raspberry Pi Pico | ESP32 | - | - |
| User Interface | Button + LCD | Keypad + Display | Mobile App / Manual Button | Rotary Knob | Web Page | - | - |
| Power | 12V Adapter | Li-ion Battery | Solar + Battery | USB Power Bank | 9V Battery | - | - |
| Alert | Buzzer | LED | SMS / App Alert | Display Message | Buzzer | - | - |
