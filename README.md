# Arduino Remote & Voice Control Car

A hardware–software robotic car controlled from a smartphone over Bluetooth, with both button control and real-time voice commands.

## What it does

- Drive forward, back, left, and right from phone buttons
- Control the car with voice commands like "forward" and "stop"
- Adjust motor speed from the phone

## Components

- Arduino Uno
- HC-05 Bluetooth module
- L298N motor driver + 2 DC gear motors (or a 4-wheel chassis)
- 7.4 V battery pack for the motors, and a 9 V or USB supply for the Arduino
- Phone with a Bluetooth controller or voice app, for example "Arduino Bluetooth Voice Control"

## Wiring

| From | To |
|---|---|
| HC-05 TX | Arduino D2 |
| HC-05 RX | Arduino D3, through a voltage divider (1k + 2k) |
| HC-05 VCC / GND | 5 V / GND |
| L298N ENA, IN1, IN2 | D5, D6, D7 |
| L298N IN3, IN4, ENB | D8, D9, D10 |
| L298N 12 V | Battery +, with the grounds of the battery, L298N, and Arduino connected together |

## Commands

| Mode | Input | Action |
|---|---|---|
| Buttons | `F` `B` `L` `R` `S` | Forward, back, left, right, stop |
| Buttons | `0`–`9` | Speed |
| Voice | `*forward#`, `*back#`, `*left#`, `*right#`, `*stop#` | Same actions |
| Voice | `*faster#`, `*slower#` | Change speed |

## How to upload

1. Open `car_control.ino` in the Arduino IDE.
2. Select the board (Arduino Uno) and the port, then click Upload. Unplug the HC-05 RX/TX wires while uploading if it fails.
3. Pair the phone with the HC-05 (password `1234` or `0000`), then open the app and connect.

## How it works

The sketch reads characters from Bluetooth. Single letters are button commands. Text between `*` and `#` is a voice command, and keyword matching turns it into motor directions. The `drive()` function sets the four L298N input pins and the PWM speed.

## Tech stack

- Arduino (C/C++)
- Bluetooth (HC-05), hardware interfacing, PWM motor control

## Status

Working hardware project. Photos and a demo video still need to be added.
