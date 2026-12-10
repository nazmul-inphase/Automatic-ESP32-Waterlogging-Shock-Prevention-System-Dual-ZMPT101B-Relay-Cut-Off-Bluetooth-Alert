# Automatic Waterlogging Electric-Shock Prevention System Using ESP32 and Dual ZMPT101B Sensors with Relay Cut-Off and Bluetooth Alerting

An embedded safety prototype developed for **Microprocessor and Embedded Systems Laboratory (EEE 406)** at the **University of Asia Pacific (UAP)** to prevent monsoon waterlogging electrocutions by detecting energized floodwater, issuing local and Bluetooth Low Energy (BLE) alerts, and automatically disconnecting power after a 10-second warning window.

## Overview
During heavy monsoon rainfall in Dhaka, submerged electrical lines and faulty connections frequently energize standing floodwater. Conventional Residual Current Circuit Breakers (RCCBs) protect internal circuits against local leakage but cannot detect water energized from an external source (such as a fallen overhead conductor). 

This system uses two isolated **ZMPT101B** voltage sensors connected to an **ESP32** to continuously compare the supply line voltage (V_1) against the voltage sensed by an electrode immersed in floodwater (V_2).

## Key Features & Decision Logic
* **Galvanic Isolation:** Dual ZMPT101B transformers provide up to 3 kV isolation between the AC lines/water and the ESP32.
* **Three-State Monitoring:**
  * **Safe ($V_1 \ge 8\text{ V}$, $V_2 \le 4\text{ V}$):** Green LED ON; relay remains closed.
  * **Energized Water Danger ($V_2 \ge 8\text{ V}$):** Red LED blinks, buzzer sounds, and a BLE alert (`UAP_Safety_System`) is sent to the operator's smartphone. If the hazard persists after **10 seconds**, the relay disconnects the line.
  * **Transmission Line Fault ($V_1 \le 4\text{ V}$, $V_2 \le 4\text{ V}$):** Yellow LED blinks with an audible beep.
* **Physical Safety Latch:** Once tripped, the relay remains latched OFF until the physical reset push button is pressed on-site—preventing accidental remote re-energization.
* **Low Cost:** Built for **BDT 2,900** (~$24 USD) using a 12 V AC step-down laboratory test line.

## Hardware Pinout (ESP32)
| Component | ESP32 GPIO | Function |
| :--- | :--- | :--- |
| **ZMPT101B #1 (V_1)** | `GPIO 34` | Measures AC supply line RMS voltage |
| **ZMPT101B #2 (V_2)** | `GPIO 35` | Measures submerged electrode RMS voltage |
| **Relay Module** | `GPIO 26` | Cuts off power line after 10 s fault |
| **Reset Push Button** | `GPIO 33` | Manual latch reset (internal pull-up) |
| **Green LED** | `GPIO 18` | Normal / Safe state indicator |
| **Yellow LED** | `GPIO 19` | Line / Supply fault indicator |
| **Red LED** | `GPIO 21` | Energized water danger indicator |
| **Buzzer** | `GPIO 23` | Audible warning alarm |

## SDG Alignment
* **SDG 11 (Target 11.5):** Reducing fatalities from water-related urban disasters.
* **SDG 3:** Preventing electrical burns and electrocution fatalities.
* **SDG 9:** Resilient, low-cost infrastructure safety retrofits.

## Authors & Supervision
* **Authors:** Syed Nazmul Alam (22208026), Jahinur Hossain Bhuiyan (23108048), Fariha Akter (23108054), Shahriar Hossain Rijve (22208025)
* **Supervisor:** Sakhawat Hossen Rakib, Assistant Professor, Department of EEE, University of Asia Pacific (UAP), Dhaka, Bangladesh
## Prototype Image

![System Prototype](2.jpeg)

![Hardware View 1](WhatsApp%20Image%202026-12-10%20at%2019.38.19.jpeg)

![Hardware View 2](WhatsApp%20Image%202026-12-10%20at%2019.38.20.jpeg)

