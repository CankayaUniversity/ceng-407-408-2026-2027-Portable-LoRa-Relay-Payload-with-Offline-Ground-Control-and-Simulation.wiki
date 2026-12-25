# Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform

**Çankaya University – Department of Computer Engineering – CENG 407–408 (2026–2027), Group 17**

This project builds an offline communication system for areas without cellular, Wi-Fi or internet coverage. Two field nodes exchange messages over LoRa (868 MHz), and a portable relay payload, designed to be carried by a UAV, restores the link when buildings or terrain block the direct path. A desktop Ground Control Station calculates where the relay should be placed, and a 6-DOF Hardware-in-the-Loop simulation tests the aerial relay scenario with the real radios on the bench.

## System Overview

| Subsystem | Description |
|---|---|
| Relay payload and field nodes | Custom 2-layer PCB with ESP32-WROOM-32 and Ebyte E22-900M22S (SX1262); store-and-forward relaying |
| Offline Ground Control Station | C#/.NET WPF application: offline map, messaging, link and health panel, relay position calculation |
| 6-DOF HIL simulation | C#/.NET flight dynamics, 3D campus scene and ray-cast RF model, connected to the real radios |

## Team

| Name | Department |
|---|---|
| Yunus Emre ÖZCAN | Computer Engineering |
| Doruk Ege İYİCİ | Computer Engineering |
| Mustafa KÜÇÜK | Computer Engineering |
| Eren CİVİL | Computer Engineering |
| Yiğit Alp ÇELİKER | Electrical and Electronics Engineering |
| Fırat ŞAHBAZ | Electrical and Electronics Engineering |

**Supervisor:** Murat SARAN | **Co-Supervisor:** Barbaros PREVEZE

## Project Documentation

1. [[Literature and Technology Review]]
2. [[System Requirements]]
3. [[System Architecture]]
4. [[Project Plan]]
5. [[Appendix]]
6. [[Project Final Report]]

