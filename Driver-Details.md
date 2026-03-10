

## INA219
Location: `/sys/class/hwmon/hwmonx`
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
The upstream SCD30 IIO driver required local fixes/workarounds for probe-time initialization and appears to expose incorrect CO2 scaling. Temperature offset write path also appears to contain a command-selection bug.



## Devicetree Modifications