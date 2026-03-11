# Overview
This project uses SparkFun Soft Power Switch MK2 to enable system power control.

<img width="320" height="291" alt="image" src="https://github.com/user-attachments/assets/8ab4d593-5c18-414a-afed-2a1d875eb69a" />

# Hardware Signals
**PUSH**
* This is the active-low button-status output from the MK2
* It's exposed through device tree as a `gpio-keys` input device that generates `KEY_POWER`

**OFF**
* This is the shutdown control input of the MK2
* Driving this line high through `libgpiod` causes MK2 to cut system power

# Shutdown Sequence
1. User clicks a button which sets a `gpio-keys` event that is detected by the `power_service` thread within envhub-app
2. `power_service` sets a shutdown flag which envhub-app `main` periodically reads
3. `main` calls to show a UI popup that shutdown is occuring and breaks the run loop
4.  Important files are synced
5.  Services are stopped and `main` calls `power_service` to assert `OFF` high