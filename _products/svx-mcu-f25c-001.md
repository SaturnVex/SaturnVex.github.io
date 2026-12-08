---
title: "TI C2000 F280025C Single ESC Controller"
code: "SVX-MCU-F25C-001"
repo: "SVX-MCU-F25C-001"
weight: 22
categories: ["embedded-motion-control"]
status: available
summary: "Compact TMS320F280025C controller for single-motor sensorless FOC: six drive signals, SPI driver link, 3 current + 4 voltage sense inputs, 2 NTC, CAN and PWM command input."
toolchain: "Code Composer Studio · C2000Ware"
image: /assets/images/products/svx-mcu-f25c-001/cover-1.jpg
gallery:
  - /assets/images/products/svx-mcu-f25c-001/cover-1.jpg
  - /assets/images/products/svx-mcu-f25c-001/cover-2.jpg
cad_images:
  - /assets/images/products/svx-mcu-f25c-001/cad-1.jpg
highlights:
  - "100 MHz C28x DSP with FPU, TMU and CLB"
  - "Six inverter drive signals plus SPI, ENABLE and FAULT"
  - "3 current, 3 phase-voltage, DC-bus and 2 NTC inputs"
  - "CAN with selectable 120 Ω termination"
specs:
  - ["MCU", "TI TMS320F280025C, C28x DSP with FPU / TMU / CLB, 100 MHz"]
  - ["Memory", "128 KB Flash, 24 KB RAM"]
  - ["Motor PWM", "6 inverter drive signals, SPI, ENABLE, FAULT"]
  - ["Analog sensing", "2 × 12-bit ADC: 3 currents, 3 phase voltages, DC bus"]
  - ["Temperature", "2 NTC inputs"]
  - ["Communication", "CAN (SN65HVD234), UART TX, PWM command input"]
  - ["Debug", "JTAG, reset switch, boot jumpers"]
  - ["Board dimensions", "22.5 × 32.6 mm, 4-layer PCB"]
docs:
  - "docs/SaturnVex_SVX-MCU-F25C-001_Feature_List_EN.pdf"
step_files:
  - "cad/SVX_MCU_F25C_001.step"
tests: []
download: "downloads/SVX-MCU-F25C-001_Complete_Resources.zip"
video: ""          # YouTube URL, shown as a button when set
---

A compact TMS320F280025C controller for one three-phase motor channel (BLDC / PMSM, FOC). It provides the six inverter drive signals, the SPI, enable and fault lines to a smart gate driver, and conditioned inputs for three phase currents, three phase voltages, the DC bus and two NTC sensors. CAN, a PWM command input, UART TX and JTAG complete the interface.
