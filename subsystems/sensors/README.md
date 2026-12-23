# Sensors Subsystem

The sensor subsystem is responsible for collecting useful and interesting data throughout the flight. 

This data will help the team track the meteorological conditions the weather balloon encountered via the sensors we add and help build our next HAB iteration. The data will be stored on the balloon's microSD along with positional data but will also be processed by the flight controller and transmitted using the telemetry subsystem, so we can preserve our findings in case of the balloon being lost or destroyed. 

## System Architecture

<br>

![SPI Wiring Diagram](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/subsystems/sensors/diagrams/spi-wiring-diagram.png)



The components in this subsystem are split into two categories depending on the communication interface they use with the Arduino Mega. The microSD card adapter and two MAX31865 boards use the SPI bus, while the LSM6DSO32, MS5611, and SHT85 use the I2C interface. These groups are separated for easier initial testing and are only brought together to test the subsystem as a whole.



