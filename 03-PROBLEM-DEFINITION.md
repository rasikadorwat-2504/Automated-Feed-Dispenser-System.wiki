# 03 PROBLEM DEFINITION

## NEED STATEMENT

Automated Feed Dispensing System

---

## 3.1 QUESTION AND ANSWER

| SL.NO | QUESTIONS | ANSWERS | OBJECTIVE | FUNCTION | CONSTRAINT |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 01 | What project are you working on? | We are working on an Automated Feed Dispensing System for animals | Yes | | |
| 02 | What is the main idea you are working on? | Dispensing a predetermined amount of feed at scheduled intervals with minimal human intervention | Yes | | |
| 03 | What does the system represent? | A feeder for farms, animal shelters and households | Yes | | |
| 04 | What is the target budget for components used? | Limited budget, as low as possible | | | Yes |
| 05 | What materials will you use for the body? | Food-safe, non-toxic plastic or acrylic | | | Yes |
| 06 | What is the primary function of the system? | To store feed and dispense it automatically at set times | | Yes | |
| 07 | What drives the dispensing mechanism? | A DC, stepper or servo motor | | Yes | |
| 08 | How is the feed dispensed? | By an auger screw conveyor below a gravity-fed hopper | | Yes | |
| 09 | How is the portion quantity controlled? | By motor run time or rotation count | | Yes | |
| 10 | How is feeding scheduled? | By an RTC (real-time clock) module | | Yes | |
| 11 | Can it be operated manually? | Yes, with a manual push button | | Yes | |
| 12 | Which controller is used? | Arduino Nano or ESP32 | | Yes | |
| 13 | Does it have any indication unit? | Yes, a buzzer and LED for low feed and dispensing status | Yes | | |
| 14 | Can it detect the remaining feed? | Yes, a level sensor monitors the hopper | | Yes | |
| 15 | What is the maximum hopper capacity? | About 1 to 2 kg of feed | | | Yes |
| 16 | What is the maximum size? | Compact, to fit the available space | | | Yes |
| 17 | How should it be powered? | A 12 V adapter with optional battery backup | | | Yes |
| 18 | How is blockage or jamming handled? | Suitable auger and outlet design, with reverse motor rotation to clear jams | | | Yes |
| 19 | What dispensing accuracy is expected? | Within about ±10% of the set quantity | Yes | | |
| 20 | Which mechanisms can be seen? | Hopper, auger screw, motor and outlet chute | Yes | | |
| 21 | Is it easy to operate? | Yes, buttons and an LCD to set time and quantity | Yes | | |
| 22 | Is it safe for animals and users? | Yes, no sharp edges and insulated electronics | Yes | | |
| 23 | Is it easy to clean and maintain? | Yes, with a removable hopper and auger | Yes | | |
| 24 | How is feed wastage reduced? | Controlled portions and a closed outlet to prevent spillage | Yes | | |
| 25 | What is the power consumption requirement? | Low, as the motor runs only during dispensing | | | Yes |
| 26 | Is it portable? | It can be carried from one place to another | Yes | | |

---

## 3.2 BASIC SURVEY AND REQUIREMENTS

| SL.NO | OBSERVATION FROM SURVEY | REQUIREMENTS |
| :---: | :--- | :--- |
| 01 | Feed storage capacity | Hopper stores enough feed for regular feeding |
| 02 | Cost | Built with minimum budget |
| 03 | Materials to be used | Food-safe and non-toxic |
| 04 | Reliability | Smooth, jam-free dispensing |
| 05 | Interaction | Simple buttons and LCD to set time and quantity |
| 06 | Sensors | Level sensor for remaining feed |
| 07 | Power supply | 12 V adapter with battery backup |
| 08 | Portability | Compact body, easy to install and refill |

---

## 3.3 IDENTIFY CLIENTS OBJECTIVES

| SL.NO | OBJECTIVES |
| :---: | :--- |
| 1 | The system should store sufficient feed for regular feeding |
| 2 | The system should dispense feed automatically at scheduled times |
| 3 | The system should provide an accurate, predetermined feed quantity |
| 4 | The system should minimize unnecessary feed loss |
| 5 | The system should be safe and easy to use |
| 6 | The system should have manual control when required |
| 7 | The system should have an indication unit for low feed and dispensing status |
| 8 | The system should be easy to clean, maintain and repair |

## PROBLEM DEFINITION VERSION 1.1

Design a reliable, low-cost and user-friendly automated feed dispensing system that stores sufficient feed and dispenses accurate, predetermined quantities at scheduled intervals. The system should minimize feed wastage, reduce human intervention, and provide manual control and an indication unit. It should be safe for animals and users, compact, and easy to assemble, clean, maintain and repair using common materials and simple electronics.

---

## 3.4 IDENTIFY CONSTRAINTS

| SL.NO | CONSTRAINTS |
| :---: | :--- |
| 01 | Total component cost must be kept within a limited budget. |
| 02 | Hopper capacity is limited (about 1 to 2 kg). |
| 03 | Feed blockage and jamming must be avoided. |
| 04 | Dispensing accuracy depends on the mechanism design and sensor accuracy. |
| 05 | The timer (RTC) must be reliable. |
| 06 | Motor cost and power consumption must be low; power sources are limited. |
| 07 | Materials must be safe, food-grade and durable. |
| 08 | Prototype complexity and development time are limited. |

## PROBLEM DEFINITION VERSION 1.2

Design a reliable, low-cost and user-friendly automated feed dispensing system that stores sufficient feed and dispenses accurate, predetermined quantities at scheduled intervals. It can be used in farms, animal shelters and households. The system must be built within a limited budget, using available materials, space and power supply. It should store about 1 to 2 kg of feed, dispense portions within about ±10% accuracy, use safe food-grade materials, avoid blockage and jamming, and keep power consumption low, with simple construction for easy maintenance.

---

## 3.5 ESTABLISH FUNCTIONS

| SL.NO | FUNCTIONS |
| :---: | :--- |
| 01 | The system stores feed in a gravity-fed hopper |
| 02 | The system dispenses feed through an auger screw driven by a motor |
| 03 | The system controls the portion by motor run time or rotation count |
| 04 | The system schedules feeding using an RTC |
| 05 | The system detects the feed level and alerts when it is low |
| 06 | The system allows manual dispensing using a push button |

## PROBLEM DEFINITION VERSION 1.3

Design a reliable, low-cost and user-friendly automated feed dispensing system for farms, animal shelters and households, built within a limited budget. The system stores feed in a gravity-fed hopper and dispenses it through an auger screw driven by a motor. A microcontroller (Arduino Nano or ESP32) controls the portion by motor run time or rotation count and starts feeding at set times using an RTC. A level sensor detects the remaining feed and triggers a buzzer or LED alert when it is low, and a manual push button allows dispensing on demand. The whole mechanism is supported on a compact frame with a removable hopper for easy cleaning.