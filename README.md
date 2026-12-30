## Overview

Little Guardian is an IoT based smart baby seat monitoring prototype developed under GuardianTech Solutions for the UCSI University Integrated Design Project (IDP B, BEE4073), supervised by Asst. Prof. Ts. Dr. Farah Adilah binti Jamaludin. It is designed as a low cost add on to existing child restraint systems rather than a replacement for ECE certified crash seats, targeting pediatric vehicular heatstroke and unattended child incidents in Malaysia.

## Core System & Architecture

* **Hardware & Sensing:** Built around an ESP32 C6 microcontroller (RISC V, Bluetooth 5.0 LE) with an FSR 402 pressure sensor for occupancy detection and a DHT22 sensor for cabin temperature and humidity monitoring, housed separately from the child with a dual voltage (3.3V logic / 5V actuation) design and a two layer EasyEDA PCB layout.
* **Actuation & Escalation:** Uses IRLZ44NPBF MOSFET and relay isolation to drive a 5V cooling fan/ventilation cushion, plus a PAM8403 Class D amplifier and dual speakers for local acoustic alerts, with an estimated worst case draw of ~772.5 mA (~12.9 hours on a 10,000 mAh power bank).
* **Firmware & Cloud:** Runs cooperative tasks on the ESP32 C6 with autonomous local response, BLE proximity checks, and Firebase Realtime Database syncing (`/devices/seat_01/` across `status`, `history`, `events`, and `settings`) using a 38°C trigger and 35°C hysteresis exit threshold.
* **Mobile App:** A Flutter iOS app (~1,700 lines of Dart) using `SensorProvider` for live dashboards, temperature history, configurable thresholds (20 to 45°C), an acknowledgement latch, and a full screen critical alert (with end to end latency under 10 seconds in testing).

## Commercial & Testing Scope

* **Business & Unit Economics:** Modeled around an RM650 retail price, RM520 fully loaded unit cost (RM270 variable materials, RM150 labor, RM100 logistics/overhead), RM380 contribution margin, 400 unit break even point against RM152,000 fixed costs, and a circular trade in/SaaS concept.
* **Role & Contributions:** Cross functional 5 person team where Mohammed Tariq Mohammedelhassan Ahmed served as Sales Engineer (market/competitor/SWOT analysis, Business Model Canvas, component sourcing lists, parental needs survey, and A1 poster work) alongside meeting documentation.
* **Verified Limitations:** Demonstrated sensing, actuation, and app integration, while explicitly documenting uncalibrated FSR occupancy thresholds, binary BLE presence rather than distance estimation, audio amplifier integration delays, and incomplete closed app push/emergency call automation.
