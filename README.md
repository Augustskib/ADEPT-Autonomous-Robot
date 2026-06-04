# ADEPT — Autonomous Detection and Engagement Platform

![ADEPT Robot](media/ADEPT_Cropped.jpg)

## Overview

The **Autonomous Detection and Engagement Platform (ADEPT)** is a modular autonomous robotics system combining sensor fusion, navigation, and actuator control.

It integrates thermal imaging, lidar-based navigation, IR input, and motor control into a unified embedded system running on a Raspberry Pi and supporting microcontrollers.

---

## Demo Videos

### Full System Demo
[![ADEPT Main Demo](https://img.youtube.com/vi/KNHmRYIbjS8/0.jpg)](https://www.youtube.com/watch?v=KNHmRYIbjS8)

### Thermal Camera Demo
[![ADEPT Thermal Demo](https://img.youtube.com/vi/DPKqaxkHi2A/0.jpg)](https://www.youtube.com/watch?v=DPKqaxkHi2A)

> **Note:** Due to a power system failure the day before presentation, the main demo shows all subsystems functioning (thermal detection, LIDAR, firing) with the chassis raised. Full mobility was demonstrated during development.

---

## System Scope

ADEPT navigates using a tank-style drivetrain with real-time environmental awareness.

The system is capable of:

- Detecting heat signatures using AMG8833 thermal sensor
- Mapping surroundings using RPLIDAR A2M12
- Navigating via tank-style motor control system
- Responding to detected targets using a firing actuator system
- Receiving manual input via IR remote control

---

## System Architecture

### Sensor Layer
- AMG8833 Thermal Camera
- RPLIDAR A2M12
- IR Remote Receiver

### Processing Layer
- Central control logic in `main/`
- Real-time sensor fusion and decision making
- System coordination between modules

### Actuation Layer
- Motor control system (tank drivetrain)
- Firing/actuation subsystem

### Hardware Interface Layer
- Raspberry Pi GPIO control
- Arduino motor interface (`robot_arduino.cpp`)

---

## Project Structure

- `amg8833/` → Thermal imaging module
- `motor_lidar/` → Movement and navigation system
- `ir_remote/` → IR input handling
- `firing/` → Actuation system
- `main/` → Central control system
- `archive/` → Legacy / experimental code

---

## Hardware Components

- Raspberry Pi 4
- Keyestudio Tank Chassis
- AMG8833 Thermal Camera
- RPLIDAR A2M12
- BTS7960 Motor Drivers
- IR Remote System
- Gel Blaster Actuator
- 12V Battery System

---

## Contributors

- Andres Armendariz — Motor & Electrical Systems
- Li Fitzgerald — Thermal Camera Integration
- Anthony Gendreau — Chassis Design
- Gabriel Rodriguez — LIDAR & Navigation
- August Ramberg — Lead Systems Integration (main control architecture), IR system, firing subsystem, cross-module coordination

---

## Notes

Developed as a final project for **EGN4060C — Introduction to Robotics** at the **University of Central Florida (UCF)**, focusing on modular embedded systems, sensor integration, and autonomous behavior.
