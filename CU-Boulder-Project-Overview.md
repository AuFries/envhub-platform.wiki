# Overview
<img width="585" height="552" alt="Embedded_Linux_Monitoring_Hub(2)" src="https://github.com/user-attachments/assets/60f32585-c1d3-4414-b327-48adb6ae19f1" />

This project is a battery-powered environmental monitoring hub running Linux deployed via Buildroot.

## Hardware Features
* Rechargeable LiPo battery controlled and monitored via battery management module
* Soft power switch controlled via push-button for safe-shutdown
* Sensors to measure temp, humidity, TVOC, CO2, eCO2, pressure, battery current, and motion
* LCD with touchscreen to display sensor data, battery/system statistics, and time
* Real-time-clock (RTC) and Network Time Protocol (NTP) for time synchronization

## Project Goals
Top: Design a featured and robust embedded Linux system from end-to-end
1) Incorporate multiple open-source drivers 
2) Display real-time measurements from sensors to an LCD
3) Implement power-saving strategies on Linux for battery-powered devices
4) Implement safe-shutdown & log important info
5) Synchronize internal time with RTC + NTP
6) Implement TFTP + NFS for fast boot development

# Target Build System

Buildroot using Linux v6.18.1

# Hardware Platform
* [Beaglebone Black](https://www.beagleboard.org/boards/beaglebone-black)
* Adafruit and Sparkfun modules soldered onto a perfboard

# Open Source Projects Used
* [Buildroot](https://github.com/buildroot/buildroot)
* [U-Boot](https://github.com/u-boot/u-boot)
* [Linux Kernel](https://github.com/torvalds/linux)
* [Platform-independent driver for sths34pf80](https://github.com/STMicroelectronics/sths34pf80-pid)

# Previously Discussed Content
* Buildroot setup and building with external packages
* Init daemons
* Using existing drivers

# New Content
* Device tree overlay
* U-boot
* Power management
* Safe-shutdown
* RTC + NTP synchronization
* TFTP + NFS boot
* I2C, SPI, GPIO control

# Shared Material
No shared material from prior assignments beyond a similar buildroot project architecture.

# Source Code Organization

[envhub-platform](https://github.com/AuFries/envhub-platform) is this repo and contains buildroot, board-integration, kernel config/DT, and packaging.

[envhub-app](https://github.com/AuFries/envhub-app) contains the userspace application for UI, sensor reading, logging, etc

# Project Planning
This project is completed solo. \
The [project sprint page](https://github.com/users/AuFries/projects/1/) is most relevant for how the project was actually completed. \
The [schedule page](https://github.com/AuFries/envhub-platform/wiki/Schedule) reflects the goals for which each sprint was planned.
