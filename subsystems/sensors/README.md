# Sensors Subsystem

The sensor subsystem is resposible for collecting useful and interesting data throughout the flight. 

This data will help the team track the meteorological conditions the weather balloon encountered via its flight software and help build our next HAB iteration. The data will be stored on the balloon's microSD along with positional data but will also be sent over the flight controller and transmitted using the telemtry subsystem, so we can perserve our findings in case of the balloon being lost or destroyed. 

## System Architecture

<br>

![SPI Wiring Diagram](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/subsystems/sensors/diagrams/spi-wiring-diagram.png)



The components in this subsystem are split into two categories depending on the communication interface they use with the Arduino Mega. The microSD card adapter and two MAX31865 boards use the SPI bus, while the lsm6dso32, ms5611, and sht85 use the I2C interface. These groups are separated for easier initial testing and are only brought together to test the subsystem as a whole.



