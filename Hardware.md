

| Chip Name | Module Name | Selected Bus | Pins | Product Link | Mainline Driver? | Lib Link | Current Usage Estimate (mA) |
|---|---|---|---|---|---|---|---|
| BQ24075 charger & BQ27441-G1A gauge | SparkFun Battery Babysitter - LiPo Battery Manager | I2C | SCL, SDA, VPU, GPOUT, GND | [Sparkfun](https://www.sparkfun.com/sparkfun-battery-babysitter-lipo-battery-manager.html) | power/supply/bq27xx | [Kernel](https://github.com/torvalds/linux/tree/master/drivers/power/supply) | 0.015-0.1 |
| SN74LVC1G14 | SparkFun Soft Power Switch | GPIO | VIN, VOUT, BTN, PUSH, OFF, GND | [Sparkfun](https://www.sparkfun.com/sparkfun-soft-power-switch-jst-2mm.html) | NA | NA | <0.001 |
| STHS34PF80 | SparkFun Human Presence and Motion Sensor | I2C | SCL, SDA, CS, INT, 3V3, GND | [Sparkfun](https://www.sparkfun.com/sparkfun-human-presence-and-motion-sensor-sths34pf80-qwiic.html) | ST platform-independent userspace | [GitHub](https://github.com/STMicroelectronics/sths34pf80-pid) | 0.01 |
| SGP30 | Adafruit SGP30 Air Quality Sensor Breakout - VOC and eCO2 | I2C | SCL, SDA, 1V8o, Vin (3v3 or 5V), GND | [Adafruit](https://www.adafruit.com/product/3709) | iio/chemical | [Kernel](https://github.com/torvalds/linux/tree/master/drivers/iio/chemical) | 48 |
| BMP580 | Adafruit BMP580 I2C or SPI Temperature and Pressure Sensor | I2C | 3Vo, SCL, SDA, INT, Vin (3v3 or 5V), GND | [Adafruit](https://www.adafruit.com/product/6411) | iio/pressure | [Kernel](https://github.com/torvalds/linux/tree/master/drivers/iio/pressure) | ~0.001 |
| INA219 | INA219 High Side DC Current Sensor Breakout | I2C | VIN+, VIN-, SCL, SDA, VCC (3v3 or 5V), GND| [Adafruit](https://www.adafruit.com/product/904) | hwmon/ina2xx | [Kernel](https://github.com/torvalds/linux/blob/master/drivers/hwmon/ina2xx.c) | ~1 |
| SCD30 | Adafruit SCD-30 - NDIR True CO2 Temperature and Humidity Sensor | I2C | SCL, SDA, RDY, Vin (3v3 or 5V), GND | [Adafruit](https://www.adafruit.com/product/4867) | iio/chemical | [Kernel](https://github.com/torvalds/linux/tree/master/drivers/iio/chemical) | 19 |
| ILI9341 | 2.8" TFT LCD with Resistive Touchscreen Breakout Board w/MicroSD Socket | SPI | DIN, DOUT, CLK, SEL, D/C, Vin (3v3 or 5V), GND | [Adafruit](https://www.adafruit.com/product/1770) | gpu/drm/tiny | [Kernel](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/tiny/ili9341.c) | ~100 |
| DS3231 | DS3231 AT24C32 Real Time Clock Timer Module | I2C | 32K, SQW, SCL, SDA, VCC, GND | [Parallax](https://www.parallax.com/package/ds3231-datasheet/) | rtc/rtc-ds1307 | [Kernel](https://github.com/torvalds/linux/tree/master/drivers/rtc) | 0.1-0.3 |

Other components
* BeagleBone Black
* Lithium Ion Battery - 3.7V 10050mAh (10 Ah) 
* 5V Step-Up Voltage Regulator U3V70F5. [Pololu](https://www.pololu.com/product/2891)


| BBB Pin | BBB Pin Name | Driver Using | Description |
|---|---|---|---|
| P9_1 | GND | All | Ground |
| P9_3 | 3V3 | All | 3.3V Output|
| P9_19 | I2C2_SCL | BQ27441, STHS34PF80, SGP30, BMP580, INA219, SCD30, DS3231| I2C Serial Clock Line |
| P9_20 | I2C2_SDA | BQ27441, STHS34PF80, SGP30, BMP580, INA219, SCD30, DS3231| I2C Serial Data Line |
| P9_17 | SPI0_CS0| ILI9341 | SPI Chip Select |
| P9_18 | SPI0_D1 | ILI9341 | SPI MOSI (Controller -> Display) |
| P9_22 | SPI0_SCLK | ILI9341 | SPI Clock |
| P9_14 | EHRPWM1A | ILI9341 | Backlight PWM |
| P8_11 | GPIO1_13 | ILI9341 | Reset |
| P8_12 | GPIO1_12 | ILI9341 | D/C |
| P8_15 | GPIO1_15 | BQ27441 | GPOUT interrupt pin |
| P8_16 | GPIO1_14 | BQ27441 | ~CE (Charge Enable) | 
| P8_7 | TIMER4 | SN74LVC1G14 | PUSH (Pull-up with low indicating a button press) |
| P8_8 | TIMER7 | SN74LVC1G14 | OFF (drive high to turn output off) |  
| | | STHS34PF80 | INT |
| | | BMP580 | INT | 

[Full BBB pinout](https://docs.beagleboard.org/boards/beaglebone/black/ch07.html)