# Arduino Servo Joystick Control

## Overview

This project is an Arduino-based servo control system built as a beginner electronics and programming exercise. It uses a joystick module to control the position of a servo motor, while an LCD displays the servo's current movement status and angle.

The system also includes a push button that allows the user to enable or disable servo movement. An active buzzer provides audio feedback whenever the movement state is changed.

This project is intended as an introduction to microcontrollers, electronic components, input processing, and hardware control before moving on to more advanced projects using the ESP32.

## Components Used

- Arduino (Main Microcontroller)
- Servo Motor
- Active Buzzer
- Push Button
- LCD Display
- Joystick Module
- Jumper Wires
- Breadboard (if needed)

## How It Works

The Arduino acts as the central microcontroller, processing inputs from the joystick and button while controlling the connected components.

### Joystick Control

The joystick module provides directional input to the Arduino. The Arduino reads the joystick's analog values and uses them to adjust the servo motor's position.

### LCD Display

The LCD is connected to the Arduino and displays information about the servo motor, including:

- Current servo angle in degrees.
- Whether the servo is currently moving or locked.
- Changes in the servo's movement state.

### Button Control

A push button is used to toggle between two operating states:

- **Enabled:** The joystick can control the servo motor.
- **Disabled:** Joystick input is ignored, preventing further servo movement.

This allows the user to lock the servo at its current position without physically disconnecting the motor.

### Active Buzzer

The active buzzer provides audio feedback whenever the button is pressed and the servo's movement state changes.

A short buzz indicates that the system has switched between enabled and disabled states.

## Different components

The Arduino manages communication between all components.

| Component | Function |
|---|---|
| Joystick | Provides directional input |
| Servo Motor | Moves according to joystick input |
| LCD | Displays servo angle and movement status |
| Push Button | Enables or disables servo movement |
| Active Buzzer | Provides audio feedback |

<img width="3000" height="4000" alt="PXL_20261229_030441358" src="https://github.com/user-attachments/assets/e8775e3c-d44c-4b7b-aee8-b6d49ff2c57f" />

| Arduino | Processes inputs and controls all components |

## Project Goals

The main goals of this project are to:

1. Learn how to interface multiple electronic components with a microcontroller.
2. Understand analog input processing using a joystick.
3. Control a servo motor using Arduino programming.
4. Display real-time system information on an LCD.
5. Implement button-based state switching.
6. Use an active buzzer for feedback.
7. Develop a better understanding of hardware and software interaction.

## Current Progress

This project is an ongoing learning exercise. The initial goal is to establish a working system where all components communicate through the Arduino.

Additional functionality and improvements may be introduced as development continues.

## Future Plans

This Arduino project is also preparation for working with the ESP32.

Potential future improvements include:

- Rebuilding
