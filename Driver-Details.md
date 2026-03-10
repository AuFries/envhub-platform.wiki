

## INA219
Interactive location: `/sys/class/hwmon/hwmonx`
| File | Purpose |
|---|---|
| in0_input | Shunt voltage in mV (drop across shunt resistor) |
| in1_input | Bus/load-side voltage (Vin-) |
| curr1_input | Current in mA (calculated from shunt voltage and the resistor) |
| power1_input | Power in µW |
| shunt_resistor | Configured shunt value in µΩ|

#### Voltages mapped to module pins
VIN+ ≈ in1_input + in0_input \
VIN- ≈ in1_input

## SCD30
Interactive location: `/sys/bus/iio/devices/iio:devicex`
| File | Purpose |
|---|---|
| in_concentration_co2_raw | Unscaled CO2 reading |
| in_temp_input| Temperature |
| in_humidityrelative_input| Relative humidity |
| sampling_frequency | Currently configured sampling frequency |
| sampling_frequency_available | Selectable sampling frequencies |

### Kernel Patch
The upstream SCD30 IIO driver required local fixes/workarounds for probe-time initialization and appears to expose incorrect CO2 scaling. Temperature offset write path also appears to contain a command-selection bug.

****The writes within the probe that initiate a reset, setting of interval, and starting of measurement were commented out such that the device can properly register.****

# BMP580
Interactive location: `/sys/bus/iio/devices/iio:devicex`

# SGP30
Interactive location: `/sys/bus/iio/devices/iio:devicex`


## Devicetree Modifications