# \# ADEPT — Autonomous Detection and Engagement Platform

# 

# !\[ADEPT Robot](media/ADEPT\_Cropped.jpg)

# 

# \## Overview

# 

# The \*\*Autonomous Detection and Engagement Platform (ADEPT)\*\* is a modular autonomous robotics system combining sensor fusion, navigation, and actuator control.

# 

# It integrates thermal imaging, lidar-based navigation, IR input, and motor control into a single embedded system running on a Raspberry Pi and supporting microcontrollers.

# 

# \---

# 

# \## System Scope

# 

# ADEPT navigates using a tank-style drivetrain and environmental awareness sensors.

# 

# It is capable of:

# \- Thermal detection of heat signatures (AMG8833)

# \- LIDAR-based mapping and distance measurement

# \- Autonomous tank movement control

# \- Actuation response via firing subsystem

# \- Manual override via IR remote input

# 

# \---

# 

# \## System Architecture

# 

# \### Sensor Layer

# \- AMG8833 Thermal Camera

# \- RPLIDAR A2M12

# \- IR Remote Receiver

# 

# \### Processing Layer

# \- Central logic in `main/`

# \- Real-time sensor data processing

# \- Decision-making and system coordination

# 

# \### Actuation Layer

# \- Motor control system (tank drive)

# \- Firing subsystem (mechanical actuation)

# 

# \### Hardware Interface Layer

# \- Raspberry Pi GPIO control

# \- Arduino motor interface (`robot\_arduino.cpp`)

# 

# \---

# 

# \## Project Structure

# 

# \- `amg8833/` → Thermal sensing module  

# \- `motor\_lidar/` → Navigation + movement system  

# \- `ir\_remote/` → IR control system  

# \- `firing/` → Actuation system  

# \- `main/` → System controller  

# \- `archive/` → Legacy / experimental code  

# 

# \---

# 

# \## Hardware

# 

# \- Raspberry Pi 4  

# \- Keyestudio Tank Chassis  

# \- AMG8833 Thermal Camera  

# \- RPLIDAR A2M12  

# \- BTS7960 Motor Drivers  

# \- IR Remote System  

# \- Gel Blaster Actuator  

# \- 12V Power System  

# 

# \---

# 

# \## Contributors

# 

# \- Andres Armendariz — Motor \& Electrical Systems  

# \- Li Fitzgerald — Thermal Camera Integration  

# \- Anthony Gendreau — Chassis Design  

# \- Gabriel Rodriguez — LIDAR \& Navigation  

# \- August Ramberg — Lead Systems Integration (main control architecture), IR system, firing subsystem, cross-module coordination  

# 

# \---

# 

# \## Notes

# 

# Developed as primary robotics project focusing on modular embedded system design, sensor fusion, and autonomous behavior.

