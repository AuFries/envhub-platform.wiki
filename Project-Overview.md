# Overview
<img width="553" height="502" alt="Embedded_Linux_Monitoring_Hub" src="https://github.com/user-attachments/assets/7c5a1832-2727-4b30-b10a-188a47a27f17" />

This project is a battery-powered environmental monitoring hub running Linux deployed via Buildroot.

## Hardware Features
* Rechargeable LiPo battery controlled and monitored via battery management module
* Resettable fuse for overload protection
* Soft power switch controlled via push-button for safe-shutdown
* Sensors to measure temp, humidity, TVOC, CO2, eCO2, pressure, battery current, and motion
* LCD to display sensor data, battery statistics, and time
* Real-time-clock (RTC) for timestamp synchronization

## Project Goals
Top: Design a featured and robust embedded Linux system
1) Incorporate multiple open-source drivers 
2) Display real-time measurements from sensors to an LCD
3) Implement power-saving strategies on Linux for battery-powered devices
4) Implement safe-shutdown
5) Synchronize internal time with RTC

# Target Build System

# Hardware Platform

# Open Source Projects Used

# Previously Discussed Content
* Buildroot setup and building with external packages
* Init daemons
* Using existing drivers

# New Content
* Device tree overlay
* U-boot
* Power management
* Safe-shutdown
* RTC synchronization

# Shared Material


# Source Code Organization

envhub-fw is this repo and contains buildroot, board-integration, kernel config/DT, and packaging.

[envhub-app](https://github.com/AuFries/envhub-app) contains userspace daemons/libs/tools