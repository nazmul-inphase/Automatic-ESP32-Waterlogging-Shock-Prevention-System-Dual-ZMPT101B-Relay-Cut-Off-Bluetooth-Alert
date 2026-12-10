# Automatic Waterlogging Electric-Shock Prevention System Using ESP32 and Dual ZMPT101B Sensors

An embedded safety prototype built for the **Microprocessor and Embedded Systems Laboratory (EEE 406)** at the **University of Asia Pacific (UAP)** to detect energized water in waterlogged areas, warn nearby people and suppliers via local indicators and Bluetooth Low Energy (BLE), and disconnect power through a latched relay if a hazard persists. For safe laboratory testing, a **220 V AC** mains source is stepped down through a **220/12 V transformer** to a **12 V AC** test line, with a prototype bill of materials costing **BDT 2,900**.

## Problem Background & Motivation

Heavy monsoon rainfall in densely populated urban areas such as Dhaka—including low-lying streets and areas around the UAP Green Road campus—frequently causes waterlogging near electrical poles, distribution boxes, and ground-floor wiring. Electrically charged water looks like normal rainwater, creating severe shock and electrocution risks.

Conventional household Residual Current Circuit Breakers (RCCBs) protect circuits against internal line-to-neutral leakage, but they do not directly measure whether surrounding water is energized from an external fault or provide early audible/wireless warnings before disconnection. This project addresses that gap by comparing line voltage against water-electrode voltage and using a gradual, locally resettable safety response.

## System Architecture & Working Principle

The system uses an **ESP32** microcontroller paired with two isolated **ZMPT101B** current-type voltage transformer modules (1000:1000 turns ratio, 2 mA rated current, 3 kV isolation) and a relay module in series with the protected line:

- **V1 (Supply Line Voltage — Sensor #1 on GPIO 34):** Monitors the AC supply line voltage so the controller can distinguish normal operation from a line/supply fault.
- **V2 (Water Electrode Voltage — Sensor #2 on GPIO 35):** Monitors voltage picked up by an electrode immersed in water to detect live/energized water.
- **Gradual & Latched Protection:** When `V2` crosses the high threshold, local LED/buzzer alarms and BLE notifications trigger immediately. If the hazard remains active past the trip delay, the relay opens to cut power and latches in the cut-off state until manually reset at the physical push button.

## Voltage Thresholds & Operating Modes

In firmware, `SENSITIVITY` is set to `500.0f`, with `HIGH_VOLTAGE_THRESHOLD = 8.0f` V and `LOW_VOLTAGE_THRESHOLD = 4.0f` V. Voltages between `4.0 V` and `8.0 V` sit in an intermediate deadband to reduce state chatter from small fluctuations or ADC non-linearity.

| Operating Condition | V1 (Line) | V2 (Water) | System & Indicator Behavior |
| :--- | :--- | :--- | :--- |
| **Safe / Normal** | Normal (~12 V range) | Low (≤ 4.0 V) | Relay ON (load powered); Green LED ON; system monitors continuously. |
| **Energized Water (Danger)** | High or Low | High (≥ 8.0 V) | Red LED ON, buzzer ON, BLE alert sent; after trip timer expires, relay cuts power and latches OFF until manual reset. |
| **Line / Supply Fault** | Low (≤ 4.0 V) | Low (≤ 4.0 V) | Green LED OFF; Yellow LED blinks with buzzer beep to signal a line/supply fault while keeping normal logic clear. |
| **Latched Power Cut** | — | — | Relay held OFF (power disconnected) and Red LED stays ON until reset button on GPIO 33 is pressed. |

## Hardware Pinout (ESP32)

| Component | ESP32 Pin | Mode / Logic | Function |
| :--- | :--- | :--- | :--- |
| **ZMPT101B #1 (V1)** | GPIO 34 | ADC1 Input | Measures supply line AC RMS voltage |
| **ZMPT101B #2 (V2)** | GPIO 35 | ADC1 Input | Measures water electrode AC RMS voltage |
| **Relay Module** | GPIO 26 | Digital Output (Active-LOW) | Switches/latches protected line power (`RELAY_ON = LOW`, `RELAY_OFF = HIGH`) |
| **Reset Push Button** | GPIO 33 | `INPUT_PULLUP` (Active-LOW) | Manual reset button to clear latched trip state (`LOW` when pressed) |
| **Green LED** | GPIO 18 | Digital Output | Safe / normal operating status indicator |
| **Yellow LED** | GPIO 19 | Digital Output | Line-fault / warning status indicator |
| **Red LED** | GPIO 21 | Digital Output | Danger / tripped status indicator |
| **Buzzer** | GPIO 25 | Digital Output | Audible warning alarm |
| **Extra Output Pin** | GPIO 23 | Digital Output | Auxiliary output (`PIN_C`) |

## Bluetooth Low Energy (BLE) Interface

The ESP32 initializes a BLE server named **`UAP_Safety_System`** using Nordic UART–style TX/RX characteristics (`NOTIFY` and `WRITE`), allowing connection from Android apps such as *Serial Bluetooth Terminal*:

- **Automatic Notifications:** Sends `"UAP Safety System Online!"`, current `ZMP1` and `ZMP2` voltages with system state upon connection, and `"ALERT: ..."` messages whenever the state changes or a trip occurs.
- **Supported Commands:**
  - `TEST` — Replies with `"Bluetooth Test Successful!"` to verify link communication.
  - `STATUS` — Sends live `ZMP1` voltage, `ZMP2` voltage, and current system state.
  - `RESET` — Clears the latched trip state in firmware (for physical safety in field operation, local physical reset at the unit is emphasized so power is not blindly restored remotely).

![Bluetooth Notification](Bluetooth%20Notification.png)

## Prototype & Circuit Media

![Project Prototype](Project%20Image.jpeg)

![PCB with Components](PCB%20with%20Componet%20Image.jpeg)

![PCB Image](PCB%20Image.jpeg)

![PCB Schematic](PCB%20Schematic.png)

![PCB Layout](PCB%20Layout.png)

## Repository Files & Documentation

- [Project Report (Report.pdf)](Report.pdf) — Full EEE 406 complex engineering problem report, design analysis, testing observations, cost breakdown, and references.
- [ESP32 Firmware Source (Code.txt)](Code.txt) — Arduino/ESP32 firmware implementing ZMPT101B RMS sensing, state machine, trip timer, latch/reset logic, and BLE server.
- [ZMPT101B Arduino Library (ZMPT101B-arduino-master.zip)](ZMPT101B-arduino-master.zip) — Library archive used for AC RMS voltage calculation.

## Testing, Safety & Future Work

- **Safe Low-Voltage Lab Testing:** Prototype verification was conducted on a **12 V AC** step-down line in a controlled laboratory environment—do not apply **220 V AC** mains directly to water during testing.
- **Electrochemical & Field Considerations:** Electrode voltage readings in water vary over time—especially in salted or conductive water—due to electrolysis, gas bubbles, and surface corrosion/film buildup. Future field upgrades include faster cut-off response for 220 V AC lines, corrosion-resistant electrodes (such as stainless steel or graphite), multimeter calibration, periodic electrode maintenance, and Wi-Fi/GSM telemetry beyond BLE's short range.

## Authors & Supervision

- **Authors:** Syed Nazmul Alam (22208026), Fariha Akter (23108054), Shahriar Hossain Rijve (22208025),  Jahinur Hossain Bhuiyan (23108048)
- **Supervisor:** Sakhawat Hossen Rakib, Assistant Professor, Department of Electrical and Electronic Engineering (EEE), University of Asia Pacific (UAP), 74/A Green Road, Dhaka-1205, Bangladesh

## Sustainable Development Goals (SDGs)

- **SDG 11 (Target 11.5):** Helps reduce disaster-related fatalities in waterlogged urban streets and low-lying communities.
- **SDG 3:** Supports injury and fatality prevention by reducing electrical burn and shock hazards.
- **SDG 9:** Offers an affordable, practical safety add-on compatible with existing electrical infrastructure.
```[cite: 3, 4, 5, 8, 9, 10, 11, 20]
