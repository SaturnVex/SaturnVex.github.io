---
title: "RK3588 Edge AI Computer"
code: "SVX-AI-RK3588-Carrier-001"
repo: "SVX-AI-RK3588-Carrier-001"
weight: 14
categories: ["edge-ai"]
status: available
summary: "Edge AI computer built on the Rockchip RK3588: four MIPI CSI-2 cameras, HDMI out / in, MIPI DSI, 2 × 2.5 GbE, USB-C, CAN FD, plus four M.2 expansion slots for an AI accelerator, NVMe SSD, Wi-Fi and 5G."
toolchain: "RK3588 Linux BSP · RKNN Toolkit"
image: /assets/images/products/svx-ai-rk3588-carrier-001/cover-1.jpg
gallery:
  - /assets/images/products/svx-ai-rk3588-carrier-001/cover-1.jpg
  - /assets/images/products/svx-ai-rk3588-carrier-001/cover-2.jpg
cad_images:
  - /assets/images/products/svx-ai-rk3588-carrier-001/cad-1.jpg
  - /assets/images/products/svx-ai-rk3588-carrier-001/cad-2.jpg
highlights:
  - "Built on the Rockchip RK3588: 8 CPU cores and a 6 TOPS NPU"
  - "M.2 AI accelerator slot: about 32 TOPS in total with a 26 TOPS-class module"
  - "4 × MIPI CSI-2 cameras: 2 × 4-lane high resolution, 2 × triggered global shutter"
  - "HDMI out (4K60), HDMI in, 4-lane MIPI DSI, DisplayPort over USB-C"
  - "2 × 2.5 GbE, USB-C, USB 3.0, CAN FD / DroneCAN, secure element"
  - "M.2 expansion: AI accelerator, NVMe SSD, Wi-Fi / Bluetooth, 5G / 4G with nano-SIM"
specs:
  - ["Platform", "Rockchip RK3588: 4 × Cortex-A76 + 4 × Cortex-A55, 6 TOPS NPU, LPDDR4X, eMMC"]
  - ["AI acceleration", "RK3588 NPU + M.2 M-key 2242 slot (PCIe 3.0 ×1) for a 26 TOPS-class AI accelerator"]
  - ["Storage", "M.2 M-key 2280 NVMe SSD (PCIe 3.0 ×1), eMMC, microSD"]
  - ["Wireless", "M.2 E-key 2230 Wi-Fi / Bluetooth; M.2 B-key 3052 / 3042 5G / 4G with nano-SIM and 6 A modem supply"]
  - ["Ethernet", "2 × 2.5 GbE RJ45"]
  - ["Cameras", "4 × MIPI CSI-2, 22-pin FPC (Raspberry Pi pinout); hardware trigger on two ports"]
  - ["Display & video", "HDMI out (mini HDMI, up to 4K60), HDMI in (mini HDMI), 4-lane MIPI DSI with touch I²C"]
  - ["USB", "USB-C (USB 3, DisplayPort alt mode capable), USB 3.0 Type-A"]
  - ["Industrial I/O", "CAN FD / DroneCAN, 20-pin I²C / SPI / PWM / UART header, debug UART, fan PWM"]
  - ["Audio", "3.5 mm headset jack, microphone input, class-D speaker amplifier"]
  - ["Security", "Hardware secure element for device keys"]
  - ["Power input", "12 V, reverse-polarity protection, electronic fuse with over-voltage cut-off"]
  - ["PCB stackup", "Main board 6 layers, M.2 expansion board 4 layers; controlled 85 / 90 / 100 Ω differential and 50 Ω single-ended impedance"]
  - ["Dimensions", "Main board 106.0 × 83.6 mm, M.2 expansion board 90.2 × 75.8 mm, stacked 4.0 mm"]
docs:
  - "docs/SaturnVex_SVX-AI-RK3588-Carrier-001_Feature_List_EN.pdf"
step_files:
  - "cad/SVX_AI_RK3588_Carrier_001_Main_Board.step"
  - "cad/SVX_AI_RK3588_Carrier_001_M2_Board.step"
  - "cad/SVX_AI_RK3588_Carrier_001_System_STEP.zip"
tests: []
download: "downloads/SVX-AI-RK3588-Carrier-001_Complete_Resources.zip"
video: ""          # YouTube URL, shown as a button when set
---

A complete Edge AI computer built on the **Rockchip RK3588** platform: 8 CPU cores, a 6 TOPS NPU, LPDDR4X and eMMC. It connects to the outside world through a full set of peripheral ports: four MIPI CSI-2 camera ports, HDMI out and in, a 4-lane MIPI DSI display port, two 2.5 Gigabit Ethernet ports, USB-C and USB 3.0, CAN FD / DroneCAN, a 20-pin I²C / SPI / PWM / UART header, audio and microSD, with a hardware secure element on board.

**M.2 expansion:** an AI accelerator slot (M-key 2242), an NVMe SSD slot (M-key 2280), a Wi-Fi / Bluetooth slot (E-key 2230) and a 5G / 4G cellular slot (B-key 3052 / 3042) with a nano-SIM socket, each with its own supply. With a 26 TOPS-class accelerator next to the 6 TOPS RK3588 NPU, the system reaches about 32 TOPS for multi-camera inference.

**Construction:** a compact three-level stack (RK3588 compute module, 6-layer main board and 4-layer M.2 expansion board) with controlled-impedance, length-matched high-speed routing, powered from a single 12 V input with reverse-polarity protection and an electronic fuse. STEP models of the main board, the M.2 expansion board and the complete system are available for enclosure design.
