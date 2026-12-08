---
title: "ESC 8S / 60 A Three-Phase Power Stage"
code: "SVX-ESC-60A8S-001"
repo: "SVX-ESC-60A8S-001"
weight: 24
categories: ["embedded-motion-control"]
status: available
summary: "Three-phase BLDC / PMSM power stage for 8S systems: six 80 V MOSFETs, smart gate driver with SPI, three 0.5 mΩ shunts and H5/H6 controller headers."
toolchain: "Hardware module · external MCU controller"
image: /assets/images/products/svx-esc-60a8s-001/cover-1.jpg
gallery:
  - /assets/images/products/svx-esc-60a8s-001/cover-1.jpg
  - /assets/images/products/svx-esc-60a8s-001/cover-2.jpg
  - /assets/images/products/svx-esc-60a8s-001/cover-3.jpg
  - /assets/images/products/svx-esc-60a8s-001/cover-4.jpg
cad_images:
  - /assets/images/products/svx-esc-60a8s-001/cad-1.jpg
highlights:
  - "Six 80 V MOSFETs, three-phase bridge"
  - "Smart gate driver with SPI and integrated 600 mA buck"
  - "Three 0.5 mΩ shunts for FOC current feedback"
  - "8S / 60 A continuous design target"
specs:
  - ["Design target", "8S battery, 60 A continuous"]
  - ["Power MOSFETs", "6 × 80 V, RDS(on) ≤ 1.94 mΩ"]
  - ["Gate driver", "6 – 60 V, SPI, integrated 600 mA buck"]
  - ["Current sensing", "3 × 0.5 mΩ low-side shunts"]
  - ["DC bus", "2 × 1000 µF / 100 V, TVS clamp"]
  - ["Controller interface", "H5 / H6 2 × 7 headers"]
  - ["Board dimensions", "48.5 × 51.5 mm, 6-layer PCB"]
docs:
  - "docs/SaturnVex_SVX-ESC-60A8S-001_Feature_List_EN.pdf"
step_files:
  - "cad/SVX_ESC_60A8S_001.step"
tests: []
download: "downloads/SVX-ESC-60A8S-001_Complete_Resources.zip"
video: ""          # YouTube URL, shown as a button when set
---

A three-phase BLDC / PMSM inverter power stage for 8S battery systems. It carries six MOSFETs, a smart gate driver with SPI configuration, three low-side shunts for FOC current feedback and voltage sensing for the DC bus and each phase. All control and sense signals are brought out on two 2 × 7 headers, so the board pairs with an external MCU controller running the FOC firmware.
