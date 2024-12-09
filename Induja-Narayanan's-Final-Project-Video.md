# Climate Change Monitoring System

## Overview
The **Climate Change Monitoring System** is a project designed to monitor environmental data by utilizing two Raspberry Pi 3B devices. The primary goal of the project is to read data from a BMP180 sensor, which provides temperature and pressure readings, and transmit this data to another Raspberry Pi over MQTT. The second Raspberry Pi receives the data and displays it on UART. This system is built using the Yocto Project, which enables a customized, lightweight build for the Raspberry Pi hardware.

### Project Goals:
- Efficiently monitor environmental conditions (temperature and pressure).
- Communicate sensor data between devices over MQTT.
- Utilise own buildin I2C Driver for communicationg with the sensor on Raspberry Pi 3B.
- Read sensor data on first Raspberry Pi 3B.
- Application for MQTT server and client to establish the communication in Python or Rust.
- Display real-time sensor data on UART on the second Raspberry Pi 3B.
- Use Yocto to create a customized build for the Raspberry Pi 3B platform.

## Contribution
- Yocto setup on rasbperrypi by adding required meta-layers.
- Developed custom core-image-aesd to install all required packages for the project(including mosquitto,i2ctools,python and other network tools)
- Created meta-custom to add patches for i2c enablement, mosquitto configuration and wlan configuration
- Made systemd as init manager instead of default sysvinit
- Enabled wifi and thereby ssh capability on both the publisher and subscriber side.
- Created MQTT scripts to communicate and send messages between publisher and subscriber.
- Feasibility analysis done on including RUST applications in yocto. Only "Hello World" program was successful. Few simple applications  were written in RUST and corresponding recipes were done for the analysis.

## Video Outline
- The demo video link can be found here. [link](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/inna2223_colorado_edu/EYVpHENtsRlCrAHk6R3APYYBpPcOWQ4ps371FNcnyWAXQQ)
- A walkthrough on code and other changes added.
- I2C communication and SSH working demo.
- MQTT working between publisher and subscriber.

## Challenges
- Issues with WLAN configurations as the brcm firmware was not getting loaded. Finally found the issue was that core-image-minimal do not include the required packages for wlan and moved to core-image-base.
- MQTT communication was happening within the raspberrypi using localhost but not between two raspberrypi. Found out that mosquitto.conf needs to be updated to allow external connections over configured port 1883.
- Initializing and integration RUST was a major challenge , the MQTT subscriber script was written in RUST however no successful compilation in yocto environment as updating of the crates failed. The issue was however narrowed down and detailed analysis captured in the ticket.

## Lessons Learnt
- Learnt how to add meta-layers, write recipe files and usage of devtools in yocto
- Learnt about MQTT basics and WLAN configurations
- Learnt basics on how to write code with RUST programming language.

## References 
- Rust with yocto : https://advt3.com/posts/yocto-rust/
- Enable WIFI with yocto : https://lynxbee.com/how-to-enable-wifi-with-yocto-raspberry-pi3/ 