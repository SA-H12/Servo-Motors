# Servo-Motors
 4 Servo Motors Control using Arduino
 Project Description
This project programs 4 servo motors using Arduino.
The required behavior is:
1. All four servo motors perform the Sweep movement for 2 seconds.
2. After 2 seconds, all servo motors stop and hold their position at 90 degrees.
 Components
- Arduino Uno
- 4 Servo Motors (SG90 or similar)
- Breadboard
- Jumper Wires
- USB Cable
 Circuit Connections

| Servo Motor | Signal Pin | Power | Ground |
|-------------|------------|--------|--------|
| Servo 1 | D3 | 5V | GND |
| Servo 2 | D5 | 5V | GND |
| Servo 3 | D6 | 5V | GND |
| Servo 4 | D9 | 5V | GND |

> All servo motors share the same 5V and GND.
 Software
- Arduino IDE
- Servo Library (`#include <Servo.h>`)
 Program Behavior
- The servo motors sweep from 0° to 180° and back repeatedly for 2 seconds.
- After the timer ends, all motors move to 90° and remain there.
 https://www.tinkercad.com/things/9yWVi32eyXW-frantic-bruticus-jaiks
