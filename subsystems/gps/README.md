# GPS Subsystem

The GPS subsystem is responsible for providing position, altitude, velocity, and time data throughout the weather balloon's flight. 

This subsystem will actively feed its data to the flight controller, which will transmit it using the telemetry subsystem for real-time tracking and recovery. Further, its data will be actively stored on the balloon's microSD card along with sensor data for analysis after the flight. 


## System Architecture

<br>

![GPS Wiring Diagram](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/subsystems/gps/diagrams/gps-wiring-diagram.png)


The subsystem uses two independent GPS receivers connected to two separate UART interfaces on the Arduino Mega 2560 Rev3. The Arduino Mega acts as our flight controller. As for GPS units, the SAM-M10Q serves as the primary receiver, while the Adafruit Ultimate GPS provides a secondary position source for redundancy and comparison.


### UART Connections

| Receiver | Role | Interface | Mega UART | Mega Pins |
|---|---|---|---|---|
| SparkFun SAM-M10Q | Primary GPS receiver | UART | `Serial2` | TX2 (D16), RX2 (D17) |
| Adafruit Ultimate GPS | Secondary GPS receiver | UART | `Serial1` | TX1 (D18), RX1 (D19) |

<br>

The SAM-M10Q uses 3.3 V logic levels and is interfaced with the Arduino Mega through a logic-level shifter. The Adafruit Ultimate GPS communicates with 5V logic, so it's connected directly to the Mega.

Using separate hardware UART interfaces allows both receivers to operate simultaneously without sharing a serial connection.

## Hardware

### SparkFun SAM-M10Q

The SparkFun SAM-M10Q is the primary GPS receiver because of its altitude capability and position performance. See [GPS Module Comparison](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/docs/research/gps/module-comparison.md) for the hardware evaluation and selection reasoning.

Detailed hardware documentation and integration notes are maintained in [`sam-m10q/`](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/subsystems/gps/sam-m10q/).

### Adafruit Ultimate GPS

The Adafruit Ultimate GPS serves as the secondary GPS receiver. Its independent UART connection allows its output to be recorded alongside the SAM-M10Q data during testing and flight. It was not selected in our module comparison and is only added for redundancy and comparison because of its availability at no further expense. 

Detailed hardware documentation and integration notes are maintained in [`adafruit-ultimate-gps/`](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/subsystems/gps/adafruit-ultimate-gps).

## Design Documentation

- [Subsystem Requirements](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/subsystems/gps/requirements.md)
- [System Design](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/subsystems/gps/system-design.md)
- [SAM-M10Q Documentation](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/subsystems/gps/sam-m10q/)
- [Adafruit Ultimate GPS Documentation](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/subsystems/gps/adafruit-ultimate-gps)
- [GPS Research and Module Comparison](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/blob/main/docs/research/gps/module-comparison.md)
- [Subsystem Testing](https://github.com/GBHS-Amateur-Radio/weather-balloon-telemetry/tree/main/testing/subsystem/)





