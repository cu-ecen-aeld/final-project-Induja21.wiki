# Climate Change Monitoring System

## Overview
The **Climate Change Monitoring System** is a project designed to monitor environmental data by utilizing two Raspberry Pi 3B devices. The primary goal of the project is to read data from a BMP180 sensor, which provides temperature and pressure readings, and transmit this data to another Raspberry Pi over MQTT. The second Raspberry Pi receives the data and displays it on LCD. This system is built using the Yocto Project, which enables a customized, lightweight build for the Raspberry Pi hardware.

### Project Goals:
- Efficiently monitor environmental conditions (temperature and pressure).
- Communicate sensor data between devices over MQTT.
- Utilise own buildin I2C Driver for communicationg with the sensor on Raspberry Pi 3B.
- Read sensor data on first Raspberry Pi 3B.
- Application for MQTT server and client to establish the communication in Python or Rust.
- Display real-time sensor data on LCD on the second Raspberry Pi 3B.
- Use Yocto to create a customized build for the Raspberry Pi 3B platform.

### Block Diagram

![LCD_ADDED](https://github.com/user-attachments/assets/95d1651a-2cfb-4ca6-a81d-91913298a4ee)


## Target Build System
- **Yocto** is the chosen build system to customize and streamline the build for Raspberry Pi 3B.

## Hardware Platform
- **Hardware Platform**: Raspberry Pi 3B
- **Support**: The project will be supported using Yocto, which provides the support of MQTT, UART and I2C configurations for the Raspberry Pi 3B.
- **Documentation**: [Yocto Raspberry Pi Support Documentation](https://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html)
- **Hardware Requirements**: Two Raspberry Pi 3B boards.

## Open Source Projects Used
- The project will use the **Mosquitto MQTT broker** for enabling MQTT communication between the Raspberry Pi 3B. (meta-networking layer)
- **BMP180 Sensor Drivers** will be used for reading sensor data. 
- Python or Rust for building Application. (meta-open-embedded)

## Previously Discussed Content
- **Yocto**: Covered in yocto bringup assignment 6.
- Concepts of Sleep and timers.
- Creating standalone linux distribution with Yocto that links to git repositories.
- Including the Yocto build scripts to apply patches for bblayer.conf and local.conf file before bitbake execution.

## New Content
- **Yocto Build System for Raspberry Pi 3B**: This project will explore Yocto’s capabilities for creating a custom Linux distribution for the Raspberry Pi 3B.
- **BMP180 Sensor Integration**: Working with sensors in Yocto.
- **MQTT**: Installing and using MQTT for establishing a server client communication
- **Python/RUST**:Write Python/RUST to establish a server client communication in user space
- **Application**:Write C/RUST to read the data from the sensor
- **UART**: Configure and use UART to display the contents received in MQTT client
- **I2C**:Configure and use I2C to read the sensor data
- **LCD**:Configure and use LCD to display the sensor data

## Shared Material
- This project uses yocto build setup covered in this AESD course.
- Running yocto on Raspberry Pi 3B: https://docs.yoctoproject.org/
- Enabling UART on Raspberry Pi 3B: https://forums.raspberrypi.com/viewtopic.php?t=234771
- Datasheet of BMP180: https://www.adafruit.com/product/1603
- For enabling I2C contents from: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c maybe used as reference

## Source Code Organization
- The **Yocto build environment** will be hosted at [Yocto-Climate-Change-Monitoring-Repo](https://github.com/cu-ecen-aeld/final-project-Induja21).
- The **MQTT communication and sensor data processing code** will be hosted in a separate repository at [Climate-Monitoring-App](https://github.com/cu-ecen-aeld/final-project-shpr8875).

## Group Overview
This project is being completed with a group of two members:
| Team Member       | Responsibility                                                                                  |
|-------------------|-------------------------------------------------------------------------------------------------|
| Induja Narayanan  | - Add required layers to the Yocto<br> - Configuring I2C in Yocto<br> - MQTT server and client communication establishment & script creation<br>- Feasibility of adding RUST |
| Shewtha Prasad    | - Initial board bring up by loading yocto on Raspberry Pi 3B <br>- Creation of application script to read the sensor data via I2C<br>- Enabling UART and LCD in Yocto<br>- Integration and test|

- Shweta Prasad (shweta.prasad@colorado.edu)
- Induja Narayanan (induja.narayanan@colorado.edu)

## Schedule Page
- A shared schedule and milestones for the project can be found at [[Project Schedule](https://github.com/users/Induja21/projects/1/views/1)].
## Demo Video Links
- Induja Narayanan: [link](https://github.com/cu-ecen-aeld/final-project-Induja21/wiki/Induja-Narayanan's-Final-Project-Video)
- Shweta Prasad: [Final_Project_Demo_Shweta](https://github.com/cu-ecen-aeld/final-project-shpr8875/wiki/Final-Project-Demo-Shweta)