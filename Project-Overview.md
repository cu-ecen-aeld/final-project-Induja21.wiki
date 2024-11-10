# Overview

This project idea was formed with an interest to learn about MQTT, yocto and writing drivers for sensors. This is a climate condition monitoring system. There will be two raspberrypi3 boards one which acts as server and another as client. The client node reads the sensor data from TMP102 sensor, forms packet and publishes the sensor data to server via MQTT. The server receives the sensor data and displays the contents on console.

![image](https://github.com/user-attachments/assets/7c125b0d-6df6-43b4-bafa-1cfc7d034abc)

## Goals
* Build yocto image for raspberrypi hadware
* Integrate required tools for MQTT as part of yocto recipe
* Implement MQTT server and client application ,create recipes and integrate as part of yocto
* Implement an application to read sensor data via I2C in client and integrate with yocto
* Implement a script to get the sensor data from MQTT server and display on UART console

# Target Build System

For this project we are planning to use Yocto

# Hardware Platform
This project will be implemented with two Raspberry Pi 3. There is a meta-raspberrypi layer available in yocto specific for raspberrypi models. We are planning to use kirkstone branch with core-image-minimal.
Below are the components already borrowed from the estore
1) Raspberrypi3 -2
2) TMP102 /BMP180 sensor

# Open Source Projects Used
meta-networking layer shall be used for MQTT moquitto package.
meta-openembedded layer shall be used for python package
meta-rust layer may be used for compiling the rust application based on the progress of the project.

# Previously Discussed Content
This project will include
* Creation of char driver.
* Concepts of Sleep and timers.
* Creating standalone linux distribution with Yocto that links to git repos
* Including in the Yocto build scripts to apply patches for bblayer.conf and local.conf file before bitbake execution.

# New Content
* Installing and using MQTT for establishing a server client communication
* Write Python/RUST to establish a server client communication in user space
* Write C/RUST to read the data from the sensor
* Configure and use UART to display the contents received in MQTT client
* Configure and use I2C to read the sensor data

# Shared Material
For this project there are no shared materials from previous course that is used.
For enabling I2C contents from https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c maybe used as reference

# Source Code Organization

Yocto will be hosted at:

Temperature sensor driver, MQTT host and client script: 

# Group Overview

## Team project members
| Team Member   | Responsibility                                                                                  |
|-------------------|-------------------------------------------------------------------------------------------------|
| Induja Narayanan  | - Add required layers to the Yocto<br>- MQTT server and client communication establishment & script creation<br>- Feasibility of adding RUST |
| Shewtha Prasad    | - Initial board bring up with meta-raspberrypi<br>- Creation of script to read the sensor data via I2C<br>|


# Schedule Page


