# PulseCore — Wearable Core Temperature Monitor

Hardware design for a wrist-worn, multi-sensor physiological monitor built around the **ESP32-WROOM-32E**. The board fuses heart-rate (PPG), skin-contact temperature, and ambient temperature/humidity readings to drive a research-backed **core body temperature estimation** pipeline (ECTemp™-style heart-rate-to-core-temperature algorithm), with on-device alerting via buzzer and RGB LED.

This repository holds the **Altium Designer project** for the board — schematics, PCB layout, component library, and generated fabrication outputs. It does not include firmware/cloud-logging source.

## Background

Core temperature is normally only measurable with invasive sensors (rectal, ingestible pill, esophageal probes). The ECTemp approach instead estimates core temperature from heart rate alone, using a **sigmoid heart-rate-to-temperature model run through a Kalman filter**, as validated in:

- Buller, M. J. et al., *"A Heart Rate-Based Algorithm to Estimate Core Temperature Responses in Elite Athletes Exercising in the Heat,"* Frontiers in Sports and Active Living (2022).
- *"Estimating Resting Core Temperature Using Heart Rate,"* Journal for the Measurement of Physical Behaviour, Vol. 1, Issue 2 (2018).

This board is the sensing front end for an implementation of that algorithm: it collects the heart-rate, skin-temperature, ambient-temperature/humidity, and motion signals the estimator needs, in a single wearable package.

## Sensing & feature overview

| Function | Device | Interface |
|---|---|---|
| MCU | ESP32-WROOM-32E-N8R2 (dual-core, Wi-Fi/BT) | — |
| Heart rate (PPG) | MAX30101 pulse-oximetry/heart-rate IC | I²C, level-shifted to 1.8 V |
| Skin/body temperature | MAX30205 clinical-grade temperature sensor | I²C |
| Ambient temperature & humidity | SHTC3 | I²C |
| Motion (gyro/accel) | IMU, interrupt-driven (`INT_GYRO`) | I²C |
| Alerting | Piezo buzzer (CMT-8530S) + SK6805 addressable RGB LED | GPIO |
| Charging | TP4056 Li-ion charge controller + DW01-P protection IC, USB-C input | — |
| Power rails | TPS62060 buck (1.8 V) + MIC5365 LDO (1.8 V sensor rail), PAM2401 boost (LED supply) | — |

The MAX30101 runs on a separate 1.8 V rail and is bridged onto the main 3.3 V I²C bus through two discrete level-shifting transistor stages (`LV_SCL`/`LV_SDA` → `SCL`/`SDA`), since it needs a different I²C domain and clock speed than the other sensors on the bus.

## Repository contents

```
PulseCore/
├── LICENSE                       MIT license
├── CT_ESP32.PrjPcb              Altium project file
├── CT_ESP32.PrjPcbStructure      Project structure definition
├── CT_ESP32.IntLib               Integrated component library (symbols/footprints/models)
├── CT_ESP32.OutJob                Output job file (Gerber/drill/report generation)
├── MCU.SchDoc                    ESP32 module, programming/UART header
├── POWER.SchDoc                  Buck/LDO/boost regulation
├── CHARGING.SchDoc                USB-C input, TP4056 charger, battery protection
├── SENSORS.SchDoc                 MAX30101, MAX30205, SHTC3, I²C level shifting
├── ALERT.SchDoc                   Buzzer + RGB status LED
├── PCB1.PcbDoc                    4-layer PCB layout (Top, GND, PWR, Bottom)
├── Project Outputs for CT_ESP32.zip   Generated Gerbers, NC drill files, and reports
├── CT_ESP32.pdf                   Exported schematic set (reference/print copy)
└── docs/images/                  Live prototype photos and test-log screenshot
```

## PCB summary

- 4-layer stack-up: Top signal, Internal 1 (GND plane), Internal 2 (PWR plane), Bottom signal.
- 92 drilled holes (plated through-holes for vias/components, plus slots and 2 non-plated mounting holes).
- Full Gerber (RS-274X) and Excellon NC drill output included in `Project Outputs for CT_ESP32.zip`, ready to send to a fab house.

## Live testing

Assembled first-revision prototype, powered over USB-C and logging live:

| Sensor side (bottom) | MCU/power side (top, running) | Live log output |
|---|---|---|
| ![Sensor-side of assembled board](docs/images/board-bottom-sensors.png) | ![Top side running, USB-C powered, status LED lit](docs/images/board-top-running.png) | ![Live Google Sheets data log](docs/images/live-data-log.png) |

The board streams a row every ~20 seconds to a Google Sheet: timestamp, instantaneous and rolling-average BPM (from the MAX30101), estimated core temperature (`CT`), skin temperature from the MAX30205, SHTC3 ambient temperature/humidity, and the 6-axis accelerometer/gyro readings (`ax/ay/az`, `gx/gy/gz`) — the full input set the ECTemp-based estimator runs on.

## Opening the project

1. Install **Altium Designer** (the schematics/PCB were authored and last saved in Altium's native `.SchDoc`/`.PcbDoc`/`.PrjPcb` formats).
2. Open `CT_ESP32.PrjPcb` — this pulls in all five schematic sheets and the PCB document, backed by `CT_ESP32.IntLib`.
3. To regenerate fabrication outputs, run the existing `CT_ESP32.OutJob`, or unzip `Project Outputs for CT_ESP32.zip` directly for the already-generated Gerbers/drill files.

If you don't have Altium, the exported `CT_ESP32.pdf` gives a readable schematic reference, and the Gerbers in the outputs zip can be viewed with any free Gerber viewer.

## Status

First hardware revision. Firmware (sensor acquisition, the Kalman/sigmoid core-temperature estimator, and the cloud-logging layer) is developed separately and is not part of this hardware repository.

## License

Released under the [MIT License](LICENSE).
