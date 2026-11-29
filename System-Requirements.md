# System Requirements

**Çankaya University** — Faculty of Engineering, Department of Computer Engineering  
**Course:** CENG 407  
**Project Name:** Autonomous Aerial LoRa Relay System with Offline Ground Control and Simulation Platform  

### Project Team
| Student ID | Name |
| :--- | :--- |
| 202211053 | Yunus Emre ÖZCAN |
| 202211035 | Doruk Ege İYİCİ |
| 202211047 | Mustafa KÜÇÜK |
| 202111081 | Eren CİVİL |
| 202226021 | Yiğit Alp ÇELİKER |
| 202326058 | Fırat ŞAHBAZ |

* **Supervisor:** Murat SARAN  
* **Co-Supervisor:** Barbaros PREVEZE  

---

## 1. Introduction

This document contains the functional requirements, non-functional requirements, and hardware and interface specifications of the **Autonomous Aerial LoRa Relay System with Offline Ground Control and Simulation Platform**. The primary objective of this project is to provide a reliable wireless communication system for situations such as disaster zones or field operations, where base stations or internet connectivity are unavailable.

The system consists of three main parts that work together:
* **Hardware Nodes & Relay:** A portable LoRa relay built on a custom two-layer PCB, along with two field nodes (Node A and Node B). All of these units use ESP32-WROOM-32 microcontrollers and Ebyte SX1262 LoRa modules.
* **Offline Ground Control Station (GCS):** A desktop application built with C# and .NET that tracks locations on a map, handles messages, and calculates 3D relay positions without needing an internet connection.
* **Simulation Engine:** A custom-built, six degrees-of-freedom (6-DOF) Hardware-in-the-Loop (HIL) digital twin and RF ray-casting simulation engine.

---

## 2. Functional Requirements

### FR1 - Direct Off-Grid Peer-to-Peer LoRa Communication
* **Purpose / Description:** This requirement lets two field units (Node A and Node B) swap text messages and telemetry packets with each other right over the 868 MHz ISM band. There is no need for cellular networks, internet, or any fixed LoRaWAN gateways.
* **Inputs:**
  * Text messages entered by operators on the Ground Control Station (GCS).
  * Node telemetry data including Node ID, GPS, battery voltage, and timestamps.
  * Firmware-handled radio settings for the LoRa link: frequency, bandwidth, spreading factor, and transmit power.
* **Processing:** The ESP32-WROOM-32 microcontroller handles framing the outgoing data. It packs everything with a header (network ID, source ID, destination ID, unique message sequence ID, and CRC checksum) and hands it over to the Ebyte SX1262 transceiver via SPI. In receive mode, the SX1262 listens on the 868 MHz channel. When a packet arrives, it pings the ESP32 with an interrupt. The ESP32 grabs the packet, checks the CRC and network ID, logs RSSI and SNR, and sends valid data up to the application.
* **Outputs:**
  * GCS displays the sent and received text messages.
  * Live telemetry records with signal metrics (RSSI and SNR) and sequence numbers.
  * ACK packets for successfully received packets, or error flags if the CRC check fails.

### FR2 - Link-Loss Detection and Store-and-Forward Relay Routing
* **Purpose / Description:** This requirement keeps communication alive when something blocks the direct line of sight between Node A and Node B. Portable physical LoRa Relay units bridge the communication gap.
* **Inputs:**
  * Regular heartbeat packets and ACK timeouts between the nodes.
  * Validated LoRa data packets addressed to an unreachable node.
  * Availability status of the relay node and link quality metrics.
* **Processing:** The embedded C++ firmware watches for consecutive missed ACKs or RSSI drops below the acceptable threshold. When the direct link is down, it reroutes outgoing packets through the relay. The relay stores each packet in a FIFO buffer with its source ID, message ID, and timestamp, dropping duplicates via message IDs to prevent routing loops. When Node B comes back online, the relay transmits stored packets in order, retrying up to three times per packet if no ACK is received. If the buffer overflows, the oldest packets are dropped.
* **Outputs:**
  * Link-loss alert sent to the Ground Control Station.
  * Relayed packets between Node A and Node B to maintain communication.
  * Delivery status information and updated Packet Delivery Ratio (PDR) statistics for each message.

### FR3 - Battery Health and Node Telemetry Monitoring
* **Purpose / Description:** The relay payload and field nodes report their battery level and health status to the Ground Control Station (GCS). Operators (Node A & Node B) can use this information to monitor battery conditions and verify that each node is operating properly.
* **Inputs:**
  * Battery pack voltage read by the ESP32 ADC through a hardware voltage divider.
  * Firmware telemetry including store-and-forward buffer usage, system uptime, RSSI value, and error counts.
* **Processing:** The ESP32 measures battery voltage at fixed intervals and converts ADC readings into voltage values and an estimated state of charge. These measurements are sent in periodic status frames to the GCS alongside firmware telemetry. If the battery voltage falls below the configured low-voltage cutoff (6.4 V for the 2S 18650 pack), the firmware immediately generates a low-battery alert and prioritizes buffered messages to reduce the risk of data loss.
* **Outputs:**
  * Battery health status displayed on the GCS health panel.
  * Low-battery warning alert to the operator when voltage drops below the threshold.

### FR4 - 3D Relay Coordinate Calculation
* **Purpose / Description:** When two nodes lose their communication link, the system calculates a new 3D relay position (latitude, longitude, and altitude). A UAV or another autonomous carrier equipped with the LoRa relay payload can then move to the calculated position to restore communication.
* **Inputs:**
  * Last valid 3D coordinates of Node A and Node B before link loss.
  * 3D terrain heightmap and low-poly campus building models (with building heights from OpenStreetMap).
  * Configured RF path loss parameters and the minimum RSSI required to maintain the link.
* **Processing:** Upon detecting a link failure, the GCS starts the relay positioning algorithm to evaluate candidate relay positions between the last known coordinates of Node A and Node B. For each candidate position, deterministic ray casting checks line of sight (LOS) to both nodes against the building geometry model. The system selects the lowest-altitude candidate position that satisfies both nodes; if none meets the condition, it selects the position with the highest link margin.
* **Outputs:**
  * Calculated target relay coordinates (`X, Y, Z` / `Lat, Lon, Alt`).
  * Estimated link budget and expected RSSI for both Node A–Relay and Relay–Node B links before the UAV moves.
  * UDP packet containing target coordinates sent to the simulation so the virtual UAV navigates to that position.

### FR5 - Offline Desktop Ground Control Station (GCS) Operations
* **Purpose / Description:** This C#/.NET desktop application provides operators with warnings, node status, battery levels, and chat functionality completely offline. If a link disconnects, the app helps determine optimal relay placement.
* **Inputs:**
  * Field messages, node locations, and battery status from the LoRa node connected via USB/UART.
  * Previously downloaded offline map and coordinate data.
  * Operator messages and commands.
* **Processing:** The app listens to the USB/UART port asynchronously so the UI does not freeze. Incoming data is stored in a ring buffer, parsed into frames, and displayed on the offline map (Node A, Node B, Relay, and color-coded links based on RSSI/PDR). Battery and buffer statuses are continuously updated. If a link disconnects, it highlights the calculated best relay spot; if the serial connection drops or battery is low, an on-screen warning is triggered.
* **Outputs:**
  * Live offline map.
  * Messaging console.
  * RSSI/PDR monitoring panels.
  * Battery and health status indicators.
  * On-screen warnings and alerts.

### FR6 - 6-DOF Flight Dynamics and 3D Visualization Simulation
* **Purpose / Description:** Simulates a drone carrying a LoRa relay without physical constraints (such as flight permissions). The simulated drone must reach the target relay point and hover stably.
* **Inputs:**
  * Target point (relay coordinates calculated by the GCS app).
  * Drone physical parameters: weight, drag coefficient, motor thrust constant, and inertia tensor.
  * User-defined wind speed and direction.
* **Processing:** Uses 6-DOF Newton-Euler equations integrated with Runge-Kutta 4 (RK4) at fixed time steps. Two PID controllers (one for position, one for attitude/balance) continuously adjust motor power to counteract wind and air friction. The 6-DOF state (`X, Y, Z, Roll, Pitch, Yaw`) is rendered in 3D using OpenGL / Helix Toolkit.
* **Outputs:**
  * 3D visualization of the drone.
  * Live graphs of position, altitude, attitude angles, and wind.
  * Target-reached status and hover stability indicators.

### FR7 - Deterministic Ray-Cast RF Propagation Modeling
* **Purpose / Description:** Estimates 3D RF signal attenuation across the simulated campus to validate relay placement and compares simulated link quality with real-life LoRa field measurements.
* **Inputs:**
  * Real-time 3D coordinates of Node A, Node B, and the simulated aerial relay.
  * 3D building bounding boxes and terrain elevation data.
  * Experimental calibration coefficients obtained from physical campus RSSI tests.
* **Processing:** Detects building and obstacle effects on the Fresnel zone using the Ray-Box Intersection (Slab Method) algorithm by casting rays from the relay to each node. A calibrated logarithmic distance model calculates total path loss, incorporating obstacle attenuation and Additive White Gaussian Noise (AWGN).
* **Outputs:**
  * Simulated RSSI (dBm) and link margin values for every radio link.
  * Color-coded 3D link lines representing link quality between nodes.
  * Error metrics comparing simulated RSSI values against physical field measurements.

### FR8 - Hardware-in-the-Loop (HIL) Synchronization and Data Logging
* **Purpose / Description:** Provides closed-loop synchronization between the physical LoRa hardware, offline Ground Control Station, and 3D simulation engine.
* **Inputs:**
  * Telemetry packets sent from physical LoRa hardware to the GCS via UART.
  * Target relay coordinates sent via local UDP and virtual UAV state vectors.
* **Processing:** The GCS transmits calculated relay coordinates to the simulation engine over UDP. The simulation executes virtual flight and returns simulated RF metrics based on the UAV's location and movement. Structured log files combining timestamped flight dynamics, simulated RF metrics, and physical RSSI/PDR measurements are buffered and recorded.
* **Outputs:**
  * Synchronized HIL operational state between the GCS and 3D simulator.
  * Exported CSV log files containing timestamped telemetry, flight state, and RF performance data.

---

## 3. Non-Functional Requirements

### Performance Requirements
* The 3D visualization interface shall display the campus environment, UAV model, and RF link indicators at no less than **30 FPS** on standard lab workstations.
* The C# GCS shall process serial UART telemetry with asynchronous I/O, a circular ring buffer, and flow control to prevent buffer overflows during heavy packet bursts.
* The custom 6-DOF physics engine shall use Runge-Kutta 4 (RK4) integration with a fixed time step to ensure numerical stability and predictable results.
* The local UDP bridge between the GCS and simulation engine shall transfer target coordinates and state updates with **under 50 ms** latency.
* The ESP32-WROOM-32 embedded Store-and-Forward buffer shall queue at least **50 packets** without running out of memory.

### Physical and Mechanical Requirements
* The entire system (field nodes, relay payload, GCS, and simulation platform) shall operate completely offline without cellular networks or Wi-Fi.
* The physical LoRa relay unit shall be lightweight, compact, and built as a plug-and-play payload with its own enclosure and mounting holes compatible with standard UAV frames.

### Regulatory and Security Requirements
* The RF link shall use only the license-free **868 MHz ISM band**. Within 868.0–868.6 MHz, firmware shall enforce the **25 mW (+14 dBm)** power limit and **1% duty cycle** (~36 seconds of airtime per hour). The +22 dBm hardware setting shall only be enabled where legally permitted.
* Nodes shall accept only packets containing the valid, pre-configured **Network ID** and discard all others.

### Interface and Maintainability Requirements
* The simulation shall not rely on third-party game engines (e.g., Unity or Unreal Engine); all flight and RF equations shall be implemented in custom, inspectable, and modifiable code.
* The embedded C++ firmware shall separate radio control, Store-and-Forward routing, and power monitoring into independent modules, supporting USB firmware updates without opening the enclosure.
* The GCS and simulation engine shall communicate via predefined UDP packets so either component can be modified independently.
* Flight and RF logs shall be exported in **UTF-8 encoded CSV** format.

### Power and Electrical Requirements
* The Carrier PCB shall be powered by a **2S 18650 Li-ion battery** (7.4 V nominal, 6.0–8.4 V range), matching the TPS54302 input range (4.5–28 V). The TPS54302 steps voltage down to an intermediate 3.8–4.0 V rail, and the TPS7A4700 LDO regulates it to a clean 3.3 V.
* The TPS7A4700 LDO shall filter switching ripple from the buck converter so voltage ripple stays **below 50 mV** during LoRa transmission.
* The 3.3 V supply shall not sag enough to trigger an ESP32 brownout reset during peak-power LoRa transmissions.

### Electromagnetic Compatibility (EMC) Requirements
* To minimize buck converter EMI that could degrade LoRa receiver sensitivity, the PCB shall utilize ground pours, via stitching, and physical separation between power traces and sensitive RF lines.
* Buck converter EMI shall not degrade the 868 MHz receiver sensitivity of the Ebyte SX1262 LoRa module.
* The PCB shall be shielded against EMI generated by UAV motors, ESCs, and flight controllers to operate without packet loss.

### Reliability Requirements
* The physical LoRa relay link shall achieve at least **90% Packet Delivery Ratio (PDR)** in blind-spot scenarios where direct communication between Node A and Node B is interrupted.
* The digital twin's RF propagation model shall predict RSSI values within a **10% error margin (RMSE)** of experimental university campus field measurements.
* The embedded Store-and-Forward protocol shall detect and discard corrupted packets via CRC checks, retain queued messages upon forwarding failure, and prevent routing loops using unique message IDs.
* Embedded software shall implement a **Watchdog timer** to automatically restart the microcontroller if execution hangs.
* The GCS shall display clear warning messages upon serial port disconnection, node timeouts, low battery voltage (< 6.4 V), or invalid coordinate reception.

---

## 4. Hardware and Interface Specifications

Table 1 summarizes the core hardware components, RF transceivers, and physical communication interfaces.

| Subsystem / Category | Component / Specification | Role |
| :--- | :--- | :--- |
| **Embedded CPU (MCU)** | ESP32-WROOM-32 | Dual-core 32-bit Xtensa LX6 (up to 240 MHz), 520 KB SRAM, 4 MB Flash; executes modular C++ Store-and-Forward routing protocol, ADC battery voltage monitoring, and SPI/UART I/O operations. |
| **RF Transceiver** | Ebyte SX1262 LoRa Module | 868 MHz ISM band, CSS modulation; software-configurable TX power (14 dBm nominal, up to +22 dBm hardware limit); down to -148 dBm RX sensitivity; integrated 50-Ohm antenna matching. |
| **Antenna** | 868 MHz External Antenna (SMA / u.FL) | Tuned for 868 MHz ISM band with SMA or secured u.FL RF connector; provides omnidirectional radiation pattern for LOS and NLOS link maintenance on the airborne relay. |
| **Positioning / Telemetry** | GPS Module & Voltage Divider (ADC) | Provides latitude, longitude, and altitude telemetry for spatial positioning (with offline coordinate fallback for HIL simulation); resistive divider network interfaces with ESP32 ADC for real-time 2S battery monitoring. |
| **Power Supply (Battery)** | 2S 18650 Li-ion Battery Pack | 7.4 V nominal (6.0 V – 8.4 V operational range); dedicated battery pack ensuring input voltage remains strictly above the 4.5 V minimum operating threshold of the first-stage TPS54302 buck converter. |
| **Power Management** | Two-Stage Regulation: TI TPS54302 Buck + TI TPS7A4700 LDO | **Stage 1:** TPS54302 synchronous buck converter steps down raw 2S battery voltage to an intermediate ~3.8 V – 4.0 V rail with >90% efficiency. **Stage 2:** TPS7A4700 ultra-low-noise LDO regulates intermediate rail down to clean 3.3 V (<50 mV voltage ripple) dedicated to MCU and RF transceiver. |
| **Carrier PCB** | Custom 2-Layer Carrier PCB | Designed in Altium Designer for high signal integrity through continuous ground planes, peripheral via stitching, and optimized, short, high di/dt current loops. |
| **Host PC (GCS & Sim)** | Windows Workstation | Multi-core x64 CPU (>4 cores), >8 GB RAM, dedicated/integrated GPU; runs C#/.NET offline GCS dashboard and custom 6-DOF simulation engine for node tracking and HIL testing. |
| **Hardware Interfaces** | SPI (+Control) & USB-UART | High-speed SPI bus plus BUSY, DIO1 (interrupt), and RESET control lines between ESP32 and SX1262; CP2102/CH340 USB-to-UART bridge (115200 bps) for GCS telemetry streaming and firmware flashing. |
| **Software & Protocols** | Local UDP Sockets & UTF-8 CSV | Low-latency UDP socket bridge between C# GCS and simulation engine for real-time state and coordinate exchange; structured UTF-8 CSV logging for mission, flight telemetry, and post-run RF link analysis. |