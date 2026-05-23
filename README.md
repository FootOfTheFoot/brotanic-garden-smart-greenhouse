# Brotanic Garden – Smart Greenhouse Monitoring & Control System

![Brotanic Garden instruction manual](instruction%20manual/instruction_manual.jpeg)

Brotanic Garden is a smart greenhouse monitoring and control system developed using STM32 embedded hardware, environmental sensors, a local web dashboard and a Telegram bot. The system was designed to help users monitor greenhouse conditions, manage access and control plant-care actions through both physical and digital interfaces.

## Project Context

> Note: This was developed as a team project for Singapore Polytechnic.  
> This repository is maintained as my portfolio copy with clearer documentation.  
> Original team repository: [r3dspar0w/Brotanic-Garden](https://github.com/r3dspar0w/Brotanic-Garden)

## Demo and Presentation

- [Demo Video](https://youtu.be/IM8WN9mi-rQ)
- [Project Slides](https://www.canva.com/design/DAG4xBIvEpg/LWL0BFeIUPzBWzoZ4xI4-A/view)

## System Overview

The system connects embedded hardware, sensor readings, automation logic and user-facing interfaces into one plant-care workflow.

Key capabilities include:

- Monitoring temperature, humidity and soil moisture conditions.
- Displaying greenhouse condition data through a local web dashboard.
- Supporting Telegram bot commands for remote monitoring and control.
- Providing keypad PIN access for users.
- Providing RFID-based access for admin users.
- Supporting manual and automatic greenhouse control modes.
- Triggering watering and plant-day updates through gesture-based interaction.
- Closing the door automatically after 20 seconds of inactivity for safety.

## Features

### Sensor Monitoring

- Temperature monitoring.
- Humidity monitoring.
- Soil moisture monitoring.
- Sensor data viewing through hardware controls.
- Local dashboard display for clearer greenhouse condition visibility.

### User Access Control

- 4-digit PIN access through keypad input.
- RFID-based admin access.
- Door lock/unlock workflow.
- 20-second auto door-close safety behaviour.

### Plant Care Controls

- Plant selection workflow.
- Manual fan toggle.
- Automatic fan control mode.
- Watering gesture control.
- Plant-day update gesture control.

### Digital Interfaces

- Local web dashboard for monitoring greenhouse conditions.
- Telegram bot server for remote interaction.
- Hardware interaction through STM32-connected input/output devices.

## Repository Structure

This repository keeps the original project folder structure.

```text
full software code/       Full integrated software project, including dashboard and Telegram bot files
hardware/                 Hardware-related files, including 3D print and laser-cut references
instruction manual/       Instruction manual image
photos/                   Project photos and setup images
software/                 Separated software files, including source/header files, website and Telegram files
README.md                 Project overview and setup guide