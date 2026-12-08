---
title: "ESC 12S / 60 A Three-Phase Power Stage"
code: "SVX-ESC-60A12S-001"
repo: "SVX-ESC-60A12S-001"
weight: 26
categories: ["embedded-motion-control"]
status: available
summary: "Three-phase BLDC / PMSM power stage for 12S systems: six 100 V MOSFETs, 100 V smart gate driver with SPI, three 0.5 mΩ shunts and H5/H6 controller headers."
toolchain: "Hardware module · external MCU controller"
image: /assets/images/products/svx-esc-60a12s-001/cover-1.jpg
gallery:
  - /assets/images/products/svx-esc-60a12s-001/cover-1.jpg
  - /assets/images/products/svx-esc-60a12s-001/cover-2.jpg
  - /assets/images/products/svx-esc-60a12s-001/cover-3.jpg
  - /assets/images/products/svx-esc-60a12s-001/cover-4.jpg
cad_images:
  - /assets/images/products/svx-esc-60a12s-001/cad-1.jpg
highlights:
  - "Six 100 V MOSFETs, three-phase bridge"
  - "100 V smart gate driver with SPI and integrated 350 mA buck"
  - "Three 0.5 mΩ shunts for FOC current feedback"
  - "12S / 60 A continuous design target"
specs:
  - ["Design target", "12S battery, 60 A continuous"]
  - ["Power MOSFETs", "6 × Infineon IPT015N10N5, 100 V"]
  - ["Gate driver", "100 V, SPI, integrated 350 mA buck"]
  - ["Current sensing", "3 × 0.5 mΩ low-side shunts"]
  - ["DC bus", "3 × 1000 µF / 100 V, TVS clamp"]
  - ["Controller interface", "H5 / H6 2 × 7 headers"]
  - ["Board dimensions", "55.3 × 81.0 mm, 4-layer PCB"]
docs:
  - "docs/SaturnVex_SVX-ESC-60A12S-001_Feature_List_EN.pdf"
step_files:
  - "cad/SVX_ESC_60A12S_001.step"
tests: []
download: "downloads/SVX-ESC-60A12S-001_Complete_Resources.zip"
video: ""          # YouTube URL, shown as a button when set
---

A three-phase BLDC / PMSM inverter power stage for 12S battery systems. It uses six 100 V MOSFETs, a 100 V smart gate driver with SPI configuration, three low-side shunts for FOC current feedback and voltage sensing for the DC bus and each phase. Control and sense signals are brought out on two 2 × 7 headers for an external MCU controller.
