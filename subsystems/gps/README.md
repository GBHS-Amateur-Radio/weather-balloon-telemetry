# GPS Subsystem

The GPS subsystem is responsible for providing the position, altitude, velocity, and time data for the weather balloon throughout the flight. This subsystem will actively feed its data to the flight controller, which will transmit it using the telemetry subsystem for real-time tracking and recovery. Further, it's data will be actively stored onto the balloon's microSD card along with sensor data for post-flight analysis. 

<br>

## System Architecture

- [x] Initial GPS research
- [x] Define subsystem requirements
- [x] Compare candidate GPS modules
- [x] Select GPS hardware
- [ ] Design subsystem integration
- [ ] Develop firmware
- [ ] Conduct ground testing
- [ ] Integrate with telemetry system
- [ ] Conduct flight testing

<br>

## Documentation

- [GPS Requirements](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/research/gps-tracking/requirements.md)
- [GPS Module Comparison](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/research/gps-tracking/module-comparison.md)
- [System Design](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/research/gps-tracking/system-design.md)
- [Datasheets](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/research/gps-tracking/datasheets)
- [References](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/research/gps-tracking/references)
- [Testing](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/research/gps-tracking/testing)
- [Firmware](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/research/gps-tracking/firmware)

<br>

## Selected Hardware

**GPS Receiver:** SparkFun SAM-M10Q GPS Breakout

See [GPS Module Comparison](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/research/gps-tracking/module-comparison.md) for the hardware evaluation and selection reasoning.

<br>

## Contributors

**GPS & Tracking Team**
- James
- Josh
