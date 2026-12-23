# Sensors Subsystem

The sensor subsystem is resposible for collecting useful and interesting data throughout the flight. This data will help the team track the meteorological conditions the weather balloon encountered via flight software and GUI. It will also be useful for building our next HAB iteration.

The components in this subsystem are split into two categories depending on the communication interface they use with the Arduino Mega. The microSD card adapter and two MAX31865 boards use the SPI bus, while the lsm6dso32, ms5611, and sht85 use the I^2C interface. These groups are separated for easier initial testing and are only brought together to test the subsystem as a whole.


