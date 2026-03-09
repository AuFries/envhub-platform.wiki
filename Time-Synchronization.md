### Implementation

1. The kernel is configured upon boot to set the system clock from the hardware RTC (DS1307)
2. When the network is up with DNS servers & default route set, NTPD is started at init and synchronizes the system clock continuously
3. A cron job once daily writes the system clock back to the hardware RTC

### Useful Commands
1. Ensure system & RTC are synchronized
> `date && hwclock -r -f /dev/rtc0`
2. Set RTC from system time
> `hwclock --systohc -f /dev/rtc0`
3. Set system time from RTC
> `hwclock --hctosys -f /dev/rtc0`