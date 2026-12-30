# Automotive Display EOL Testing: Multi-Interface Software for Measurement Device Integration and Automation

> **EOL Optical Admessy** – an automated End-of-Line (EOL) test station that integrates a PLC, a Display with Automotive ECU (DUT - with CAN-FD), an optical colorimeter, and an infrared temperature sensor into a single, state-machine-driven Python application.

Developed as a Master's thesis in the **Smart Energy Systems** programme at **Hochschule Ansbach (Campus Feuchtwangen)**, in cooperation with the automotive industry (Motherson / SMR Automotive Global / DVS).

---

## Test Demo

**Testbench overview**

[![Wide view of the EOL testbench, laptop and monitor](EOL-Testbench.gif)](https://github.com/shrutej27/Master-thesis-EOL-test-Automotive-Displays-Testbench-software-and-system-integration/raw/refs/heads/main/EOL-Test.mp4)

**Display test close-up**

[![Automotive display cycling through EOL test patterns](EOL-Test.gif)](https://github.com/shrutej27/Master-thesis-EOL-test-Automotive-Displays-Testbench-software-and-system-integration/raw/refs/heads/main/EOL-Test.mp4)

[Watch or download the full-resolution demo (MP4, 7.48 MB)](https://github.com/shrutej27/Master-thesis-EOL-test-Automotive-Displays-Testbench-software-and-system-integration/raw/refs/heads/main/EOL-Test.mp4)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [Hardware Setup](#4-hardware-setup)
5. [System Architecture](#5-system-architecture)
6. [Software Architecture](#6-software-architecture)
7. [Class Structure](#7-class-structure)
8. [Communication Sequence](#8-communication-sequence)
9. [PLC Protocol](#9-plc-protocol)
10. [Test State Machine](#10-test-state-machine)
11. [Optical Measurement Methods](#11-optical-measurement-methods)
12. [Results](#12-results)
13. [Limitations and Future Work](#13-limitations-and-future-work)
14. [References](#14-references)

---

## 1. Overview

Camera Monitoring System (CMS) displays must be verified at the end of the production line for colour, luminance, gamma, and flicker. Before this work, the test was slow and manual: each display needed a **30-minute thermal preheat**, the colorimeter needed **about 62 seconds per test**, and the internal temperature sensor of the DUT was unreliable.

This project replaces that manual procedure with an **automated, multi-interface EOL software**. The software:

- receives test commands from a **PLC** over a TCP/IP ASCII protocol with SOT/EOT framing and ACK/NAK handshakes,
- communicates with the **ECU** under test via **UDS over CAN / ISO-TP** (security access, IVD readout, test-image control),
- controls an **Admesy Prometheus** colorimeter (USBTMC/VISA) for luminance, chromaticity, and flicker,
- reads an **Optris CS LT** infrared sensor over a serial port for temperature compensation,
- compensates the measurements for temperature drift, and
- evaluates every result against a **tolerance table**, reporting PASSED or FAILED back to the PLC.

The thesis reports a reduction of the total cycle time from **1862 s to approximately 25.3 s** per display (see [Results](#12-results)).

---

## 2. Problem Statement

| Challenge | Impact |
|---|---|
| 30-min thermal preheat before measurement | Long takt time and idle equipment |
| Colorimeter measurement of ~62 s per test | Limits throughput per station |
| Unstable internal NTC sensor of the display | Temperature-dependent luminance and colour errors |
| Multiple heterogeneous interfaces (CAN, serial, VISA, TCP) | No single tool covers the whole EOL sequence |
| Manual, operator-driven test steps | Inconsistent results and traceability gaps |

---

## 3. Objectives

1. **Automate** the complete EOL sequence (temperature check → ECU unlock → test images → colour, gray and luminance calibration → flicker).
2. **Integrate** the PLC, CAN/UDS, serial, and VISA interfaces behind one consistent software architecture.
3. **Compensate** for display temperature drift using a measured temperature-dependent lookup model.
4. **Make the system maintainable** through layered design, the State pattern, and separated infrastructure, domain, and application code.
5. **Shorten** the takt time per display without compromising measurement validity.

---

## 4. Hardware Setup

| Component | Model / Interface | Role |
|---|---|---|
| EOL line PLC | TCP/IP server on port **5006** (ASCII, SOT/EOT framed) | Commands test steps (`COM200`–`COM203`) and receives results |
| Device Under Test | ECUs (driver DMDD `0x73`, co-driver DMDC `0x74`, tester `0xF0`) | Security access, IVD readout, test-image control |
| CAN interface | Vector **VN1630A** (CAN / CAN-FD), 500 kbit/s, 29-bit extended IDs | UDS / ISO-TP transport to the ECU |
| Colorimeter | Admesy **Prometheus** 27 mm (USBTMC, VID:PID `0x23CF:0x10D0`) via **pyvisa** | Luminance (Y), CIE x/y, contrast, flicker |
| Temperature sensor | Optris **CS LT** IR sensor, serial **COM5**, 9600 baud | Display temperature for compensation and gating |
| Security key library | Key-generator DLLs (`KeyGeneratorEOL_x64.dll` and a driver DLL, via `ctypes`) | Seed-to-key computation for UDS security access |

---

## 5. System Architecture

The system architecture shows how the external PLC, the DUT, and the measurement hardware are connected to the IPC-based EOL application.

![Hardware architecture of the EOL test station](System-architechture-Hardware.png)

*Figure 1 – Hardware architecture: the Industrial PC with the new software, the Optris IR sensor and temperature probe (USB-Serial), the Vector CAN-FD interface to the display, the wing cameras, and the 24 V power supply.*

---

## 6. Software Architecture

The application follows a **four-layer design**. Each layer depends only on the layer below it, which keeps hardware details out of the test logic.

![Software architecture of the EOL system](software_architecture.svg)

*Figure 2 – Software architecture of the EOL application and its hardware interfaces (PLC over TCP, CAN/UDS to ECU, serial IR sensor, VISA colorimeter).*

| Layer | Modules (`src/`) | Responsibility |
|---|---|---|
| **Interface** | `main.py`, `plc_communication.py` | CLI entry point; TCP server, protocol parsing, ACK/NAK handshakes, status reporting |
| **Application** | `auto_measurment_system.py`, `states.py` | Orchestration, PLC command handlers, tolerance checks, gamma and PWM calculations, State pattern workflow |
| **Domain** | `dut.py` | `DUT` facade: `connect_all`, `unlock_ecu`, persistent tester, `start_test_image`, `measure_*`, `read_ivd_data` |
| **Infrastructure** | `measurment_system.py`, `can_device.py`, `uds_.py`, `can_algo.py`, `temperature_sensor.py`, `prometheus_device.py`, `prometheus_commands.py` | Device drivers (CAN, UDS, serial, VISA), lifecycle management, CSV persistence |
| **Cross-cutting** | `config.py`, `logging_config.py`, `flicker.py` (standalone) | Constants and defaults, JSON / text logging, standalone flicker collector |

Design decisions that matter:

- **Facade (`DUT`)** hides CAN, UDS, serial, and VISA details from the state machine.
- **Abstract base classes** (`MeasurementInfrastructure`, `BaseDevice`) decouple the workflow from concrete devices.
- **State pattern** (`SystemState` and subclasses) makes each test phase a self-contained class with a `handle()` method.
- **Persistent UDS tester**: a background thread sends `TesterPresent` (`0x3E`) every 0.5 s (`TESTER_PRESENT_INTERVAL`) so the ECU stays in diagnostic session during long tests.

---

## 7. Class Structure

The UML class diagram shows the core classes, their main attributes and methods, and the relationships between them (composition, dependency, and inheritance).

![UML class diagram](uml_class_diagram_replica.svg)

*Figure 3 – Core classes and relationships.*

Key classes:

- **`AutoMeasurementSystem`** – owns the current `SystemState`, the `DUT`, the `PlcServer`, the tolerance table, and the collected measurements.
- **`PlcServer`** – TCP server with a command-handler registry (`register_command_handler`) and status reporting (`PlcStatus`: `IDLE`, `PROCESS`, `OK`, `ERROR`).
- **`PlcProtocol`** – static helpers to build, parse, and validate telegrams (including the COM0/COM200 handshake data).
- **`DUT`** – facade over the infrastructure, including `unlock_ecu`, `start_persistent_tester`, `measure_temperature`, `measure_color`, and `measure_flicker`.
- **`MeasurementSystem`** – implements `MeasurementInfrastructure` and owns `CanBusDevice`, `TemperatureSensor`, and `PrometheusDevice`.
- **`UdsClientDevice`** – ISO-TP / UDS client with security access, IVD reads, and test-image commands.

---

## 8. Communication Sequence

The sequence diagram shows the happy path of the `COM203` EOL test, from the PLC command to the final `RET8` response.

![Sequence diagram of the COM203 EOL test](sequence_diagram_replica.svg)

*Figure 4 – Sequence of the COM203 EOL test (happy path).*

Summary of the happy path:

1. PLC sends `SOT;COM203;EOT`; `PlcServer` dispatches it to `_plc_start_eol_test`.
2. The handler checks the COM0 session and device connection, then moves to `MeasuringTempState`.
3. Temperature is polled until it reaches `MIN_TEMP_THRESHOLD` (22.0 °C); below that the system waits 5 s and polls again.
4. `ConnectingState` unlocks the ECU (`unlock_ecu`, seed/key via `can_algo`) and starts the persistent tester.
5. For each colour image in `COLOR_IMAGE_CODES`, `ColorTestingState` calls `start_test_image`, measures colour and temperature, and sends a measurement frame to the PLC (waiting for ACK).
6. When all images are done, results are saved to CSV and the state moves to `IdleState` (`PASSED`).
7. The handler returns `__HANDLED__`, and the PLC reads the final status.

---

## 9. PLC Protocol

Telegrams use ASCII fields separated by `;`, framed by `SOT` and `EOT`. Every telegram must be acknowledged with `ACK` or `NAK`.

```
PLC  ->  IPC :  SOT;COM203;EOT                  (command)
IPC  ->  PLC :  ACK | NAK                        (handshake)
IPC  ->  PLC :  SOT;RET8;EOT  |  SOT;RET9;EOT    (result: passed / failed)
PLC  ->  IPC :  ACK | NAK                        (handshake)
```

| Command | Handler | Purpose |
|---|---|---|
| `COM200` | `PlcServer._handle_com200` | Initial handshake: plant ID, serial number, driver type, production date and time |
| `COM201` | `AutoMeasurementSystem._plc_read_ivd` | Read all IVD DIDs from the DUT and stream them to the PLC |
| `COM202` | `AutoMeasurementSystem._plc_stripe_image` | Display the stripe test image |
| `COM203` | `AutoMeasurementSystem._plc_start_eol_test` | Run the full EOL optical test sequence |

Return codes: `RET8` = passed, `RET9` = failed. The status of the station is published cyclically (every 1 s) through `PlcStatus`.

---

## 10. Test State Machine

The application is driven by a **State pattern**. Each state's `handle()` method performs one step and transitions to the next state through `transition_to(state)`. Any exception or NAK moves the system to `ErrorState`, which stops the persistent tester and sets the result to `FAILED_*`.

| State | Action | Transition |
|---|---|---|
| `MeasuringTempState` | Poll the IR sensor (`COM203`); wait 5 s while temp < 22.0 °C | → `ConnectingState` when temp ≥ 22.0 °C |
| `ConnectingState` | `unlock_ecu` (security access), start persistent tester | → `ColorTestingState` after `unlock_ecu` OK |
| `ColorTestingState` | Per colour image: measure colour and temperature, send RET8 and data to PLC | Next image; → `IdleState` when all images are saved |
| `StripeImageState` | Show the stripe image (`COM202`) | Sends RET8 → PASSED |
| `IVDState` | Read IVD DIDs and send RET8 / data to PLC (`COM201`) | → `IdleState` when all DIDs are OK |
| `IdleState` | Save measurements to CSV, stop persistent tester, set `PASSED` | Terminal (ready for next DUT) |
| `ErrorState` | Stop tester, set `FAILED_*`, clear `_test_in_progress` | Terminal |

Any exception or NAK from the PLC leads to `ErrorState`.

A **timeout of 600 s** guards the whole `COM203` sequence (requirement R3 in the SysML model).

The SysML diagram captures the same structure as blocks and requirements:

- Blocks: `EolTestSystem`, `PlcInterface`, `TestController`, `DutFacade`, `MeasurementSystem`, `CanBus`, `UdsClient`, `TemperatureSensor`, `PrometheusDevice`.
- Requirements R1–R5: COM203 only after a COM0 session and connected devices; temperature ≥ 22 °C before ECU connection; a 600 s test limit; each colour image acknowledged with RET8; IVD read failure leads to RET9 and `ErrorState`.

---

## 11. Optical Measurement Methods

### 11.1 Temperature-compensated lookup tables

The luminance and colour of a CMS display drift as the panel heats from about 25 °C to about 42 °C during a 45-minute logging run (8 displays, 1 s sampling). Lookup tables were generated on a **0.1 °C grid from 25.0 °C to 47.0 °C** using `scipy.interpolate.interp1d` and `numpy.nanmean` over all displays. The stable reference temperature is **T_stable = 41.0 °C** (`REFERENCE_TEMP` in `config.py`).

### 11.2 Gamma

Gamma is computed from a gray-level measurement at level *g* against the black level *Y₀* and the white level *Y₂₅₅*:

$$\gamma = \frac{\ln\left(\dfrac{Y_g - Y_0}{Y_{255} - Y_0}\right)}{\ln\left(\dfrac{g}{255}\right)}$$

Implemented in `compute_gamma_from_grays` (`auto_measurment_system.py`). The thesis gamma tolerance is 2.2 ± 0.2.

### 11.3 Delta (temperature-induced) tolerance

For each measurement the system compares the drift-corrected value with the reference:

- The absolute deviations |ΔY|, |Δx|, |Δy| are added to the tolerance limits, so the acceptance window follows the temperature-dependent drift.
- The result is evaluated by `check_with_tolerance` against the limits in `config/final_tolerance.csv`.

### 11.4 Luminance calibration

The backlight PWM is adjusted with

$$\text{PWM} = \text{PWM}_{max} \cdot \frac{Y_{target}}{Y_{measured}}, \qquad Y_{target} = Y_{desired} + \Delta Y$$

with `TARGET_LUM = 800.0` cd/m² (`calibrated_pwm`). The thesis reports a luminance deviation below 5 % after calibration.

### 11.5 Flicker and contrast

- **Flicker** = (max − min) / average × 100 %, measured with the Prometheus contrast method (SCPI `Measure:Flicker 2,2000,0`) in `prometheus_device.py`.
- **Contrast ratio** = Y_white / Y_black.

---

## 12. Results

| Metric | Before (manual) | After (automated) | Source |
|---|---|---|---|
| Total cycle time per display | 1862 s | ≈ 25.3 s | Thesis §6.3 |
| Reduction of total cycle time | – | > 90 % | Thesis §6.3 |
| Preheat before measurement | 30 min | Gated by the IR sensor (≥ 22 °C) | Thesis, §2 and §5 |

The thesis also discusses the temperature sensor's stability (internal NTC vs. the Optris IR sensor) and the effect of drift on the luminance and colour results. An example CSV output is included in the thesis (Table 5). That sample shows a white-point check failing at 28.4 °C, which is the intended behaviour of the tolerance logic.



## 13. Limitations and Future Work

**Limitations**

- Tests rely on the specific hardware above (Vector VN1630A, Admesy Prometheus, Optris CS LT) and on the vendor security key DLLs.
- The tolerance and calibration values come from the thesis data set (8 displays) and must be re-validated for new display variants.
- The `flicker.py` module is a standalone helper and is not part of the main PLC-driven flow.
- Some values in the thesis (sensor accuracy, luminance deviation) are reported as results and are not reproduced by a separate test suite in this repository.

**Future work**

- Add an automated test suite (unit tests for the tolerance and gamma functions, and simulated PLC and CAN sessions).
- Extend the state machine to cover all planned phases (`ConfigureState`, `LuminanceCalibrationState`, `FlickerMeasurementState`).
- Add a web or dashboard view for live station status and trend analysis of measurements.
- Support additional display variants through configuration files instead of code changes.

---

## 14. References

The full reference list is in the [thesis PDF](20251128_Master_Thesis_Shrutej_Jariwala.pdf).

Library documentation used by the software: python-can, cantools, udsoncan, isotp, pyvisa, pyserial, NumPy, and SciPy.

---

## Author

**Shrutej Jariwala** – Master's thesis, Smart Energy Systems, Hochschule Ansbach (Campus Feuchtwangen)

Supervisors: Prof. Dr. Mathias Moog (Hochschule Ansbach) and Vladimir Petkov (industry partner)

Project period: 01 June – 30 November 2025

See the full thesis in [20251128_Master_Thesis_Shrutej_Jariwala.pdf](20251128_Master_Thesis_Shrutej_Jariwala.pdf) and the presentation in [Master Thesis Final Presentation.pdf](Master%20Thesis%20Final%20Presentation.pdf).
