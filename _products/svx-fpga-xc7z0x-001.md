---
title: "Zynq FPGA Flight Controller and 4in1 FOC"
code: "SVX-FPGA-XC7Z0X-001"
repo: "SVX-FPGA-XC7Z0X-001"
weight: 5
categories: ["fpga-platforms", "aerial-platforms", "embedded-motion-control"]
status: available
summary: "Zynq XC7Z020 flight controller with 4-in-1 FOC: IMU, magnetometer, barometer, GPS port and CAN / DroneCAN, plus a dual 16-channel simultaneous-sampling ADC and 24 FPGA-timed PWM outputs for four sensorless FOC motors."
toolchain: "AMD Vivado · Vitis"
image: /assets/images/products/svx-fpga-xc7z0x-001/cover-1.jpg
gallery:
  - /assets/images/products/svx-fpga-xc7z0x-001/cover-1.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cover-2.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cover-3.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cover-4.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cover-5.jpg
cad_images:
  - /assets/images/products/svx-fpga-xc7z0x-001/cad-1.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cad-2.jpg
  - /assets/images/products/svx-fpga-xc7z0x-001/cad-3.jpg
highlights:
  - "Zynq FPGA flight controller: IMU, magnetometer, barometer, GPS port, CAN / DroneCAN"
  - "AMD Zynq XC7Z020: dual Cortex-A9 + 85K-cell FPGA, 1 GB DDR3, 10-layer core"
  - "Dual Extender ADC: 2 × 16-channel 16-bit simultaneous sampling"
  - "24 FPGA-timed PWM outputs for 4 sensorless FOC motors at high PWM frequency"
  - "Gigabit Ethernet, USB 2.0 host / OTG, UART / I²C / SPI / PL-PS I/O"
  - "Full stack: ESC adapter for four 8S / 60 A ESC power stages"
specs:
  - ["FPGA SoC", "AMD Zynq-7000 XC7Z020-2CLG400I: dual Cortex-A9 up to 766 MHz, 85K logic cells, 220 DSP slices"]
  - ["Memory", "1 GB DDR3 (32-bit), 16 MB QSPI flash"]
  - ["Dual Extender ADC", "2 × 16-channel, 16-bit, 1 MSPS dual simultaneous sampling"]
  - ["Motor sensing", "4 motors × (3 currents, 3 phase voltages, DC bus) + 4 NTC"]
  - ["Motor PWM", "24 gate signals (6 per motor) generated in FPGA logic"]
  - ["Driver control", "SPI, ENABLE, nFAULT and pre-charge per motor"]
  - ["Connectivity", "Gigabit Ethernet, USB 2.0 host / OTG (Type-C), CAN / DroneCAN, microSD"]
  - ["General-purpose I/O", "UART, I²C, SPI, PL / PS I/O headers"]
  - ["Sensors", "6-axis IMU, magnetometer, barometer, GPS + compass port"]
  - ["Expansion", "4 PWM outputs, PL GPIO headers, UART, XADC, JTAG"]
  - ["Power input", "5 V screw terminal, fuse and TVS protection"]
  - ["PCB stackup", "Core module 10 layers (controlled impedance), carrier 6 layers"]
  - ["Board dimensions", "Core 54.9 × 42.6 mm, carrier 87.2 × 76.9 mm, ESC adapter 56.2 × 103.7 mm, ESC power stage 48.5 × 51.5 mm (× 4); full stack outline 98.0 × 104.0 mm (four ESCs, 2 × 2)"]
  - ["ESC adapter", "4-layer PCB; connects the carrier motor headers to four SVX-ESC-60A8S-001 power stages (2 × 2)"]
docs:
  - "docs/SaturnVex_SVX-FPGA-XC7Z0X-001_Feature_List_EN.pdf"
step_files:
  - "cad/SVX_FPGA_XC7Z0X_001_Core.step"
  - "cad/SVX_FPGA_XC7Z0X_001_Assembly.step"
  - "cad/SVX_FPGA_XC7Z0X_001_Full_Stack_STEP.zip"
tests: []
download: "downloads/SVX-FPGA-XC7Z0X-001_Complete_Resources.zip"
video: ""          # YouTube URL, shown as a button when set
---

A two-board AMD Zynq-7000 flight controller with an integrated 4-in-1 FOC motor controller: a compact 10-layer SoC core module with the XC7Z020 FPGA SoC, 1 GB of 32-bit DDR3 and 16 MB of QSPI boot flash, stacked on a 6-layer carrier board. The carrier adds a Dual Extender ADC (two 16-channel, 16-bit simultaneous-sampling converters), 24 gate-drive PWM outputs and driver-control lines for four three-phase inverters, so four sensorless FOC loops can run at the same time, with high-frequency PWM generated in FPGA logic. For flight control, the carrier carries an on-board IMU, magnetometer and barometer, a GPS + compass port, 4 PWM outputs and CAN / DroneCAN, plus Gigabit Ethernet, USB 2.0 host / OTG, microSD, an RTC and general-purpose UART / I²C / SPI / PL-PS I/O headers.

**Motor power stages:** SaturnVex ESC power stages [SVX-ESC-60A8S-001](/products/svx-esc-60a8s-001/) (8S / 60 A) and [SVX-ESC-60A12S-001](/products/svx-esc-60a12s-001/) (12S / 60 A).

**Full motor-control stack:** a 4-layer ESC adapter board (56.2 × 103.7 mm) plugs into the carrier's bottom motor headers and connects four [SVX-ESC-60A8S-001](/products/svx-esc-60a8s-001/) power stages in a 2 × 2 layout, with about 6 mm between stacked boards. Each motor's sense-ground returns are routed separately to its own ESC, and the full-stack STEP model (core, carrier, adapter and four ESCs) is available for enclosure and frame design.
