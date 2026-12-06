# Industrial Environmental Monitoring and Timestamp-Based Data Logging System

**ARM7-based embedded data acquisition and monitoring**

![Platform](https://img.shields.io/badge/MCU-NXP%20LPC2148-087E8B?style=for-the-badge)
![Core](https://img.shields.io/badge/Core-ARM7TDMI--S-244A7C?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Embedded%20C-00599C?style=for-the-badge)
![Interface](https://img.shields.io/badge/Display-16%C3%972%20LCD-5B8C3A?style=for-the-badge)

![UART](https://img.shields.io/badge/UART-9600%208N1-087E8B?style=for-the-badge) ![IDE](https://img.shields.io/badge/IDE-Keil%20uVision-244A7C?style=for-the-badge)

## Table of Contents

- [Project Overview](#project-overview)
- [Aim and Objectives](#aim-and-objectives)
- [Key Features](#key-features)
- [System Block Diagram](#system-block-diagram)
- [Hardware Requirements](#hardware-requirements)
- [Physical Hardware Setup](#physical-hardware-setup)
- [Complete Pin Map](#complete-pin-map)
- [Peripheral Connection Diagrams](#peripheral-connection-diagrams)
- [Software Requirements](#software-requirements)
- [Firmware Architecture](#firmware-architecture)
- [Project Workflow](#project-workflow)
- [Temperature Measurement Principle](#temperature-measurement-principle)
- [RTC and Timestamp Generation](#rtc-and-timestamp-generation)
- [Interrupt-Driven Operation and User Configuration](#interrupt-driven-operation-and-user-configuration)
- [Threshold-Based Alert Mechanism](#threshold-based-alert-mechanism)
- [Timestamp-Based Data Logging](#timestamp-based-data-logging)
- [LCD Presentation](#lcd-presentation)
- [Output Results](#output-results)
- [Test Cases and Validation](#test-cases-and-validation)
- [Development Environment](#development-environment)
- [Build Flash and Execution](#build-flash-and-execution)
- [Repository Structure](#repository-structure)
- [Industrial Applications](#industrial-applications)
- [Technical Skills and Engineering Concepts](#technical-skills-and-engineering-concepts)
- [Future Enhancements](#future-enhancements)
- [Conclusion](#conclusion)

## Project Overview

Industrial environments benefit from continuous temperature monitoring and timestamped records. This bare-metal Embedded C project integrates the LPC2148 ARM7 controller, LM35 sensor, internal RTC, LCD, keypad, audible alerts and UART reporting to a host computer.

---

## Aim and Objectives

**Aim:** Develop an ARM7-based environmental monitoring system with continuous temperature acquisition, RTC-based timestamps and interrupt-driven configuration.

- Acquire ambient temperature using the on-chip ADC.
- Display temperature, date and time locally.
- Transmit timestamped records to a PC for optional capture and analysis.
- Provide configurable warning limits and keypad-based RTC editing.

---

## Key Features

| Acquisition & timing | Interaction & reporting |
|---|---|
| LM35 + 10-bit ADC | 16×2 LCD |
| Internal RTC and calendar | 4×4 keypad configuration |
| Threshold comparison | Buzzer and UART alerts |
| EINT1 configuration access | UART0 timestamped records |

---

## System Block Diagram

![System Block Diagram](assets/diagrams/system-block-diagram.svg)

<details><summary>Original project block illustration</summary>

<img width="1536" height="1024" alt="Block Diagram" src="https://github.com/user-attachments/assets/505bb153-8bd0-48d1-9b6a-71ec17e3f169" />

</details>

---

## Hardware Requirements

| Component | Function |
|---|---|
| NXP LPC2148 / Vector India ARM7 board | Main controller, Series 1.1 as described in original README |
| LM35 | Analog temperature sensing |
| 16×2 HD44780-compatible LCD | Local display |
| 4×4 matrix keypad | Parameter entry |
| Buzzer and switch | Alert and configuration input |
| MAX232 | RS-232 level conversion |
| USB-UART converter / DB-9 cable | Host connection, matched to interface levels |
| Board power and contrast potentiometer | Supply and LCD adjustment |
| 12 MHz main crystal | Project clock configuration |

---

## Physical Hardware Setup

<img width="1280" height="720" alt="hardware_setup" src="https://github.com/user-attachments/assets/08f7cf1c-c035-4165-8a60-6a26625e02a7" />

*Original LPC2148 development board connection illustration.*

---

## Complete Pin Map

![Complete Pin Map](assets/diagrams/complete-pin-map.svg)

The map reproduces the original README firmware assignments. P0.15 is listed as LCD RW in that map but omitted from its hardware summary; physical routing is not confirmed.

---

## Peripheral Connection Diagrams

### LCD

![Lcd Interfacing](assets/diagrams/lcd-interfacing.svg)

8-bit data bus; RS and EN are separate. LCD supply, ground and contrast follow the fitted module.

### Matrix keypad

![Keypad Interfacing](assets/diagrams/keypad-interfacing.svg)

Rows are scanned as outputs and columns read as inputs. Key layout: `123A / 456B / 789C / *0#D`.

### LM35

![Lm35 Interfacing](assets/diagrams/lm35-interfacing.svg)

ADC channel CH1 (AD0.1).

### Buzzer

![Buzzer Interfacing](assets/diagrams/buzzer-interfacing.svg)

Use the fitted board driver; polarity is unconfirmed.

### Configuration switch

![External Interrupt](assets/diagrams/external-interrupt.svg)

P0.3 is configured for EINT1.

### UART0 and MAX232

![Uart Interfacing](assets/diagrams/uart-interfacing.svg)

For RS-232: MCU UART → MAX232 → compatible RS-232 cable/adapter → PC. For direct logic-level UART, bypass MAX232 and use a compatible adapter. Never connect RS-232 levels directly to MCU pins.

---

## Software Requirements

| Tool | Purpose |
|---|---|
| Embedded C | Firmware implementation |
| Keil µVision | Build and debug |
| Flash Magic | ISP programming |
| Serial terminal | View and optionally capture UART records |

---

## Firmware Architecture

![Firmware Architecture](assets/diagrams/firmware-architecture.svg)

The application uses direct LPC21xx register access, without an operating system. Peripheral modules separate acquisition, display, timing and communication from application logic.

---

## Project Workflow

![System Workflow](assets/diagrams/system-workflow.svg)

Configuration access is handled separately through the external interrupt path.

---

## Temperature Measurement Principle

![Temperature Acquisition](assets/diagrams/temperature-acquisition.svg)

The original README describes a 3.3 V reference assumption and conversion of ADC voltage to °C by multiplying by 100. A nominal 10-bit ADC step is 3.3/1024 V; the exact firmware scaling denominator is not available for verification.

---

## RTC and Timestamp Generation

The internal RTC supplies hour, minute, second, date, month, year and weekday. The application associates temperature with these fields for display and UART reporting. The original README describes startup writes to RTC fields; clock retention and prescaler settings are not independently verified.

---

## Interrupt-Driven Operation and User Configuration

![User Configuration](assets/diagrams/user-configuration.svg)

| Key | Action |
|---|---|
| 1 | RTC editing |
| 2 | Temperature threshold editing |
| 3 | Exit main menu |
| # | Confirm numeric entry |
| * | Clear/backspace |

---

## Threshold-Based Alert Mechanism

![Threshold Alert](assets/diagrams/threshold-alert.svg)

The application compares measured temperature with the user-configurable threshold (`tt > TT`). The default threshold and buzzer polarity are not established by the supplied documents.

---

## Timestamp-Based Data Logging

![Timestamp Data Logging](assets/diagrams/timestamp-data-logging.svg)

Normal UART reporting is conditioned on `SEC == 59`, with a delay before transmission, as described in the original README. Alert records use a separate reporting routine. Persistent storage requires host-side capture; no onboard SD-card or filesystem logging is documented.

---

## LCD Presentation

| Row | Normal display |
|---|---|
| 1 | `HH:MM:SS` and temperature |
| 2 | `DD/MM/YYYY` and weekday |

See the original LCD output states below for menu and alert displays.

---

## Output Results

The following original output illustrations and sample records are mockups, not independently verified hardware measurements.

### LCD output states

<img width="1536" height="1024" alt="Industrial LCD Monitoring Results Poster" src="https://github.com/user-attachments/assets/2f9a36b4-6cc2-469a-8417-878de7f8275d" />

### UART0 serial output

**Normal monitoring records**

```text
07/05/2026    03:21:59     32.45°C
07/05/2026    03:22:59     32.60°C
07/05/2026    03:23:59     34.10°C
```

**Over-temperature records**

```text
Temp: 36.20°C @07/05/2026    03:24:05 -OVER TEMP!
Temp: 37.05°C @07/05/2026    03:24:06 -OVER TEMP!
Temp: 36.70°C @07/05/2026    03:24:07 -OVER TEMP!
```

**Configuration events**

```text
***Main Menu Mode Activated***
 
 ***Time Editing Mode Activated***
 
 ***Exit From Time Editing Mode***
 
 ***Threshold Temp Editing Mode Activated***
 
 ***Exit From Threshold Temp Editing Mode***
 
 ***Exit From Editing Mode***
```

<img width="1536" height="1024" alt="LPC2148 UART Serial Monitor Infographic" src="https://github.com/user-attachments/assets/74e06853-0506-4c26-bb6e-476e96ead327" />

---

## Test Cases and Validation

The system was functionally tested on the LPC2148 development board to validate peripheral interfacing, monitoring, configuration and alert operations.

| ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC01 | Power ON | Peripherals initialize correctly | ✅ PASS |
| TC02 | LM35 input | Temperature measured correctly | ✅ PASS |
| TC03 | RTC progression | Time and calendar advance | ✅ PASS |
| TC04 | Switch press | Configuration menu opens | ✅ PASS |
| TC05 | RTC edit | Updated fields displayed | ✅ PASS |
| TC06 | Threshold edit | New threshold applied | ✅ PASS |
| TC07 | Below/equal threshold | Normal monitoring | ✅ PASS |
| TC08 | Above threshold | Warning and buzzer activated | ✅ PASS |
| TC09 | UART reporting | Timestamped records received | ✅ PASS |
| TC10 | Invalid input | Input handled correctly | ✅ PASS |
| TC11 | Exit menu | Normal monitoring resumes | ✅ PASS |
| TC12 | Continuous operation | Monitoring continues correctly | ✅ PASS |

**Validation Summary:** All 12 functional test cases passed successfully.

---

## Development Environment

| Setting | Reported configuration |
|---|---|
| Target hardware | LPC2148 / ARM7TDMI-S |
| Crystal | 12 MHz |
| UART | 9600 baud, 8N1 |
| Flash region | `0x00000000`, 512 KB |
| RAM region | `0x40000000`, 32 KB |
| Linked image | `Industrial_Environmental_Monitoring.axf` |
| Code + RO data | ~10.70 KB (2.09% of configured flash) |
| RW + ZI data | ~1.35 KB (4.22% of configured RAM) |

Build figures are reported in the original README. Its Keil target statements conflict (LPC2138 versus LPC2148); select LPC2148 for the intended board and verify the actual project configuration before building.

---

## Build Flash and Execution

1. Open the `.uvproj` in Keil µVision and select the intended LPC2148 target.
2. Check startup code, source/include paths and memory settings.
3. Build and enable HEX generation.
4. Use Flash Magic and the board-supported ISP procedure to program the HEX file.
5. With power disconnected, check peripheral wiring and interface voltage levels.
6. Power on and open the serial terminal at 9600 baud, 8N1.
7. Validate the LCD, RTC, keypad, ADC, UART and alert paths using the test checklist.

---

## Repository Structure

Recommended layout (source paths must match the actual Keil project):

``` text
Industrial-Environmental-Monitoring/
│
├── README.md
├── assets/
│   └── diagrams/
├── ANNOTATION_NOTES.md
│
├── src/
│   ├── application/
│   │   ├── main.c
│   │   ├── main_definition1.c
│   │   └── main1.h
│   │
│   ├── drivers/
│   │   ├── adc1.c
│   │   ├── lcd1.c
│   │   ├── KeyPd.c
│   │   ├── rtc1.c
│   │   ├── uart1.c
│   │   ├── lm35_1.c
│   │   ├── Pin_connect.c
│   │   └── delay1.c
│   │
│   ├── headers/
│   │   ├── adc1.h
│   │   ├── lcd1.h
│   │   ├── KeyPd.h
│   │   ├── rtc1.h
│   │   ├── uart1.h
│   │   ├── lm35_1.h
│   │   ├── Pin_connect.h
│   │   └── delay1.h
│   │
│   ├── defines/
│   │   ├── adc_defines1.h
│   │   ├── lcd_defines1.h
│   │   ├── KeyPd_Defines.h
│   │   ├── rtc_defines1.h
│   │   ├── uart_defines1.h
│   │   └── defines1.h
│   │
│   └── common/
│       └── types1.h
│
├── hardware/
│   └── board-connection-diagram/
│       └── lpc2148_hardware_board.jpg
│
├── docs/
│   └── project-description.pdf
│
└── Industrial_Environmental_Monitoring.uvproj
```

Application logic, drivers, headers and macros are separated by role. The new SVG assets belong beside the README under `assets/diagrams/`.

---

## Industrial Applications

| Potential application | Use |
|---|---|
| Equipment and control panels | Ambient temperature tracking |
| Server rooms | Temperature warning |
| Warehouses | Environmental records |
| Laboratories | Timestamped observations |

These are potential uses, not verified deployments.

---

## Technical Skills and Engineering Concepts

| Area | Concepts |
|---|---|
| Embedded C | Modular drivers, macros, bit manipulation |
| ARM7 | Register-level programming, GPIO and pin multiplexing |
| Acquisition | ADC, analog sensor interfacing, RTC |
| Interfaces | LCD, keypad, UART and external interrupts |
| Engineering | Threshold logic, hardware bring-up and debugging |

---

## Future Enhancements

Possible extensions include non-volatile threshold storage, SD-card logging, additional environmental sensors, configurable reporting intervals, RS-485/CAN communication and a host monitoring dashboard. These are not current features.

---

## Conclusion

The project integrates temperature acquisition, RTC timestamps, local presentation, interrupt-driven configuration and UART reporting in a modular ARM7 firmware design. It demonstrates practical register-level Embedded C and hardware–software integration for environmental monitoring. The supplied documentation describes the implementation; independent build and hardware validation require the source files and measured results.
