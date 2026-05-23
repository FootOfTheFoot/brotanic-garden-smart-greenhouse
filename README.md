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
```

Main project folders:

- [Full Software Code](full%20software%20code/)
- [Hardware Files](hardware/)
- [Instruction Manual](instruction%20manual/instruction_manual.jpeg)
- [Project Photos](photos/)
- [Separated Software Files](software/)

## Technical Stack

- STM32 embedded development
- C / C++
- Python
- Local web dashboard
- Telegram bot integration
- Environmental sensors
- RFID access control
- Keypad input
- LCD / display feedback
- Servo / door control
- Fan and watering control logic

## Key Software Locations

The full integrated software project is located here:

- [full software code/](full%20software%20code/)

The separated software files are located here:

- [software/](software/)

The local dashboard files are located here:

- [software/website/](software/website/)

The Telegram bot files are located here:

- [software/telegram/](software/telegram/)

## Running the Local Dashboard

The local dashboard is located in:

```text
software/website/
```

From the repository root:

```bash
cd "software/website"
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

If port 8000 is busy, use:

```bash
python -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Running the Telegram Bot Server

The Telegram bot server is located in:

```text
software/telegram/
```

From the repository root:

```bash
cd "software/telegram"
python telegram_server.py
```

Before running, configure your own Telegram bot token and local network settings.

Do not commit private tokens, passwords or API keys to the repository.

## Hardware / Network Setup Notes

This project requires the STM32 hardware setup and the required connected sensors, access-control components and actuators.

For wireless or Telegram-related features, configure a compatible 2.4 GHz hotspot or local network according to your own hardware setup. Avoid committing real Wi-Fi passwords, Telegram tokens or private API keys.

## Usage Guide

### Plant Selection

Press `C` to select a plant:

1. Peace Lily  
2. Water Lily  
3. Spider Lily  

### User Door Access

Press `A` to enter the 4-digit PIN.

- Correct PIN: door opens.
- Incorrect PIN: user may try again.

### View Sensor Data

Press `B`, then select:

- `5` for temperature
- `6` for humidity
- `7` for soil moisture

### Manual Fan Control

- Press `PC12` to toggle manual fan mode.
- Press `PA15` to resume automatic mode.

### Watering and Plant Growth

- Swipe hand once to water the plant.
- Swipe hand twice to update the plant day.

### Admin RFID Access

- Tap RFID tag to unlock the door.
- Tap again to lock the door.

### Auto Safety Feature

The door closes automatically after 20 seconds of inactivity.

## What This Project Demonstrates

This project demonstrates how embedded hardware, sensor monitoring, automation logic and user-facing interfaces can be integrated into one practical system.

The system combines physical interaction, digital monitoring and remote control so users can check greenhouse conditions, manage access and control plant-care actions more efficiently.

It also shows how safety and usability features, such as RFID access, PIN entry, manual/automatic control modes and 20-second auto door-close behaviour, help make a prototype feel more complete and reliable.

## My Contributions

- Contributed to the smart greenhouse system design and plant-care workflow.
- Worked on integrating embedded hardware, sensor readings, automation logic and user-facing controls.
- Helped implement monitoring and control features across physical inputs and digital interfaces.
- Contributed to dashboard and Telegram-based interaction flows for greenhouse status checking and control.
- Supported documentation, testing, debugging and project demonstration preparation.

## What I Learnt

This project strengthened my understanding of software and systems engineering by showing how embedded hardware, sensors, automation logic and user interfaces need to work together for a practical system to feel reliable and usable.

It also helped me understand the importance of building systems that reduce manual checking, provide clearer visibility and support both local and remote user control.

## Portfolio Relevance

This project supports my interest in building automation and hardware-software systems. It connects embedded development, sensor monitoring, user access control, local dashboards and remote bot interaction into one practical engineering prototype.

It aligns with my broader direction in software and systems engineering, especially where software, hardware, data and automation need to work together reliably.

## Notes

This repository is intended for portfolio and documentation purposes. Some configuration files, credentials or deployment-specific settings may need to be recreated before running the project locally.

Do not commit private Telegram tokens, Wi-Fi passwords, API keys or other deployment secrets into this repository.