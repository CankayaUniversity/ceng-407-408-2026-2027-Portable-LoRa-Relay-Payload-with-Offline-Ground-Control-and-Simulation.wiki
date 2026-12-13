# System Requirements

**Çankaya University** — Faculty of Engineering, Department of Computer Engineering  
**Course:** CENG 407  , Group 17
**Project Name:** Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform  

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


# 1. Introduction

This document contains Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform’s functional requirements, non functional requirements, and hardware and interface specifications parts. The primary objective of this project is to provide a reliable wireless communication system for situations such as in disaster zones or during field operations, where base stations or internet connectivity are unavailable.

The system has three main parts, all of those parts work together. First, there is a portable LoRa relay built on a custom two-layer PCB, along with two field nodes (Node A and Node B). All of these units use ESP32-WROOM-32 microcontrollers and Ebyte E22-900M22S (SX1262-based, SPI) LoRa modules. Next part of the project is the offline desktop Ground Control Station, built with C# and .NET. This control station tracks locations on a map, handles messages, and calculates 3D relay positions, all without needing an internet connection. Finally, there is a custom-built, six degrees-of-freedom Hardware-in-the-Loop digital twin and RF ray-casting simulation engine.  

This project does not buy or fly any physical UAV due to campus safety concerns, need for airspace clearance for SHGM, and budget restrictions. In the 6-DOF HIL simulation, aerial relay positioning is checked; in the physical relay payload tests, positioning takes place at ground-reachable positions (ground level, rooftops and upper floor windows, or telescopic mast).

The topology of the network is node A, which is the command node. It is connected over USB/UART to the host PC that runs the C#/.NET GCS. The map view, UDP link to 6-DOF HIL simulation (FR8) and 3D relay coordinate calculation (FR4) are controlled from this PC. The remote field node is called Node B. For two-way text messaging (FR1) it is connected to a second operator laptop that runs a second GCS instance or a simple serial terminal. In the single person field test, Node B can operate independently in beacon mode, automatically transmitting heartbeat, ACK, and telemetry packets. The relay payload is a stand-alone payload located between the two nodes.

Operating modes and GCS roles: Relay is meant as a "plug & play" UAV payload, with the UAV being flown to the optimum point calculated by the GCS, and hovering there to maintain the connection between Node A and Node B in real deployment. The nodes are physically separated in the field mode and the real radio channel is employed. In HIL bench mode (FR8), all units are placed on the same bench, the radio channel is emulated from the simulation and the physical relay logically represents the payload carried by the simulated UAV. Both modes: Same gcs application running on each operator laptop with role setting: command role (Node A) all functions are enabled: relay coordinate calculation (FR4) and simulation link; field-operator role (Node B) only map is enabled, as well as the messaging console and the health panel.

# 2. Functional Requirements

## FR1 - Direct Off-Grid Peer-to-Peer LoRa Communication

**Purpose / Description:**  
This requirement lets two field units ( Node A and Node B ) swap text messages and telemetry packets with each other right over the 868 MHz ISM band. There is no need for cellular networks, internet, or any fixed LoRaWAN gateways.  

**Inputs:**

- Text messages that are entered by operators on the Ground Control Station (GCS).

- Node telemetry data including Node ID, GPS, battery voltage and timestamps.

- Firmware handles the radio settings for the LoRa link: frequency, bandwidth, spreading factor, and transmit power. A fixed default profile is used (868.1 MHz, 125 kHz bandwidth, coding rate 4/5, SF9, +14 dBm); SF7 and reduced transmit power are used in controlled blind-spot tests.

**Processing:**  
The ESP32-WROOM-32 microcontroller handles framing the outgoing data. It packs everything up with a header (network ID, source ID, destination ID, unique message sequence ID, and CRC checksum) and hands it over to the Ebyte SX1262 transceiver by SPI. When it is in receive mode, the SX1262 listens on the 868 MHz channel. When a packet arrives, it pings the ESP32 with an interrupt. ESP32 grabs the packet, checks the CRC and network ID, logs RSSI and SNR, and if everything is correct, sends valid data up to the application.

**Outputs:**

- GCS shows the text messages that are sent and received.

- Telemetry records pop up live, complete with signal metrics (RSSI and SNR), and sequence numbers.

- Error flag or ACK packets thrown. If the packet lands safely, the system shoots back the ACK packet. If something is wrong with the CRC, the system throws an error flag.

## FR2 - Link-Loss Detection and Store-and-Forward Relay Routing

**Purpose / Description:**

This requirement keeps communication alive when something blocks the direct line of sight between Node A and Node B. Portable physical LoRa Relay units bridge the communication gap.

**Inputs:**

- Regular heartbeat packets and ACK timeouts between the nodes.

- Validated LoRa data packets addressed to an unreachable node.

- Availability status of relay node and quality of links.

**Processing:**

The embedded C++ firmware watches for missed ACKs stacking up or if the signal levels (RSSI) drops below the acceptable level. When the direct link is down, it reroutes outgoing packets through the relay. Relay holds onto each packet in a FIFO buffer, adding information like source ID, message ID, and the time it came in. It keeps things efficient by dropping duplicates using message IDs so it will not end up stuck in a routing loop. There are two modes for the relay, both operating under same FIFO architecture:

Mode (a) – Real-time relay (primary / nominal mode): Relay is at a location that permits it to communicate with both Node A and Node B (position calculated in FR4 and flown in FR6). Since the single SX1262 is half-duplex, each packet has to be queued in the FIFO buffer and then sent to the destination in mere milliseconds.

Mode (b) – Delayed / data-mule store-and-forward (backup mode): Packets are not dropped when the relay is carried by a person or a vehicle from the blind spot to open area, or when link to Node B is dropped for short period, and are stored in the FIFO buffer (at least 50 packets) on the ESP32. As soon as the relay enters the coverage of Node B (a heartbeat or ACK is received), the queued packets are sent in order.

In either mode, each LoRa hop is acknowledged hop-by-hop with up to three retries per packet, and Node B returns an end-to-end delivery confirmation that is reported to the GCS. Duty cycle limit applies to all transmissions (including buffer flushes and retries) (see Regulatory and Security Requirements). When the buffer is full, the first-packet-in-first-packet-out (FIFO) principle is used, and the oldest packets are dropped.  

**Outputs:**

- The system sends a link-loss alert to the ground control station.

- Packets get relayed between A and B, keeping communication alive.

- For each message, it will send a delivery status information and updated Packet Delivery Ratio stats.

- Airtime usage of each unit (duty-cycle budget) is reported in the telemetry.

## FR3 - Battery Health and Node Telemetry Monitoring

**Purpose / Description:**

The relay payload and field nodes report their battery level and health status to the Ground Control Station (GCS). Operators (Node A & Node B) can use this information to monitor battery conditions and check whether each node is operating properly.

**Inputs:**

- The ESP32 reads the battery pack voltage using its ADC after the voltage passes through a hardware divider.

- Firmware telemetry includes store-and-forward buffer usage, system uptime, the RSSI value, and error counts.

**Processing:**

The ESP32 measures battery voltage at fixed intervals and converts the calibrated ADC readings (ESP32 eFuse calibration plus a two-point bench calibration, to correct the ADC non-linearity) into voltage values and an estimated state of charge. The measurements are included in periodic status frames sent to the GCS, along with the firmware telemetry data. If the battery voltage falls below the configured low-voltage cutoff (6.4 V for the 2S 18650 pack), the firmware immediately generates a low-battery alert. Buffered messages are prioritized to reduce the risk of data loss during low battery conditions.

**Outputs:**

- The Ground Control Station health panel shows things like battery health status.

- When the battery voltage drops too low, the system warns the operator with a low-battery alert.

## FR4 - 3D Relay Coordinate Calculation

**Purpose / Description:**

When the communication link between the two nodes is lost or becomes weak, the system calculates a new 3D relay position (latitude, longitude, and altitude). A UAV or another autonomous carrier equipped with the LoRa relay payload can then move to the calculated position to restore communication between the nodes. In this project the aerial carrier is simulated (FR6); for physical tests, the best ground-reachable position is also computed so that the real relay payload can be placed there by hand.

**Inputs:**

- The latest valid 3D coordinates of Node A and Node B (the current ones when the link is weak, or the last ones received before the link was lost).

- A 3D terrain heightmap and low-poly campus building models, with building footprints from OpenStreetMap. Missing building heights are entered manually (number of floors × ~3.5 m), and terrain elevation is taken from an offline SRTM elevation model.

- Configured RF path loss parameters and the minimum RSSI required to maintain the link.

- A list of ground-reachable candidate points marked by the operator on the map (ground level, rooftops, upper-floor windows, telescopic mast up to ~8 m).

**Processing:**

If a link failure is detected, or the direct link becomes weak (its link margin stays below 10 dB, about −119.5 dBm RSSI at SF9, averaged over 5 s for 2 s in the simulation or over the last three received packets on the hardware), the Ground Control Station (GCS) starts the relay positioning algorithm, which evaluates candidate relay positions between the last known coordinates of Node A & Node B, so that the relay can be in place before the link is lost. For each candidate position, deterministic ray casting checks line of sight (LOS) and the Fresnel zone clearance to both nodes against the building and terrain model. A candidate is feasible if the first Fresnel zone towards both nodes is at least 60 % clear, so that no diffraction loss occurs, and the calculated margin for both the Node A–relay and relay–Node B link is greater than or equal to the minimum link margin set in the configuration (default is 10 dB). Out of the feasible candidates, the lowest-altitude one is chosen. If a candidate is not available, then the candidate with the highest worst-case link margin is selected and marked as degraded. Again a search is performed on the points that are reachable by ground, just to provide a location for physical tests.

**Outputs:**

- Target relay calculated. (X, Y, Z / Lat, Lon, Alt).

- Before the UAV moves, we get an estimate of how good each link will be: the link budget and expected RSSI between Node A and the relay, and between the relay and Node B.

- The coordinates go to the simulation as a UDP packet, and the UAV in the simulation heads to that position.

- The best ground-reachable relay point and its predicted link margins are shown on the GCS map for physical deployment.

## FR5 – Offline Desktop Ground Control Station (GCS) Operations

**Purpose / Description:**  
The operator needs to see the status of the nodes, like battery and other information. So this C#/.NET desktop app provides the warnings, status and chat. This app works without the internet. If the link disconnects, the app helps to decide where to put the relay. The same application runs on both operator laptops with a role setting: command role on Node A (all functions) and field-operator role on Node B (map, messaging and health panel only).

**Inputs:**

- Messages from field, nodes location and battery status from Node A, which is connected to the GCS host via USB/UART

- Previously downloaded map and coordinate data

- Messages of operator and commands

**Processing:**  
The app listens to the USB/UART port asynchronously. So the screen does not freeze. Incoming data is kept in the ring buffer. The app takes the frames from the buffer and parses them. On the map app shows node A, node B and relay. And links are shown with colors. Colors are specified by RSSI/PDR. The battery and buffer status is available on the app. If a link disconnects, it points to the calculated best relay spot. Also if the serial connection is lost or battery is low, a warning comes on the screen.

**Outputs:**

- Live offline map

- Messaging console

- RSSI/PDR panels

- Battery and health status

- Warning on the screen

## FR6 - 6-DOF Flight Dynamics and 3D Visualization Simulation

**Purpose / Description:**  
We simulate a drone which carries a LoRa relay on it. In the simulation, there are no physical problems. For example you have to get permission to fly the drone etc. In the simulation, the drone should reach the target point and hover there. The 6-DOF attitude is also used by the RF model (FR7): roll and pitch tilt the relay antenna and change its gain toward each node.

**Inputs:**

- Target point: the relay spot calculated by the GCS app

- Drone's physical information: weight, air friction (drag coefficient), motor power (motor thrust constant) and inertia tensor

- Wind speed and direction set by the user

**Processing:**  
The simulation uses 6-DOF Newton-Euler equations. It divides time into little steps and calculates with RK4 at every step. PID controllers always check "where is my target and where am I". There are 2 controllers. One of them is for location, the other one is for balance. When the controllers see the difference, they adjust the motor power. Wind and air friction challenge the drone to see if the drone can stay fixed. 6 DOF of the drone (X, Y, Z, Roll, Pitch, Yaw) is calculated and it is drawn with Helix Toolkit. In the full-flight scenario the UAV starts on the vehicle that carries Node A. It takes off when the direct A–B link becomes weak (see FR4), before the link is lost, and flies to the relay position. When the direct link is strong again (link margin averaged over 5 s at or above 15 dB for 20 s), the relay is no longer needed and the UAV returns to the vehicle and lands.

**Outputs:**

- 3D display of drone

- Position, altitude, attitude angles and wind, recorded in the flight log (CSV)

- Whether the drone reached the target or not

- Whether the drone can stay fixed

- Time to reach the target position (used for the link-restore time in FR8)

## FR7 – Deterministic Ray-Cast RF Propagation Modeling

**Purpose / Description:**

This requirement estimates the 3D RF signal attenuation across the simulated campus and aims to validate the relay placement. Also compares simulated link quality with the real life LoRa field measurements.

**Inputs:**

- Real time 3D coordinates of Node A, Node B and simulated aerial relay.

- 3D bounding boxes of buildings and land elevation data.

- Experimental calibration coefficients (path-loss exponent, reference loss, per-building obstruction loss and shadowing standard deviation) fitted on a calibration subset of the RSSI measurements taken on the Çankaya University campus.

- Operating frequency (868.1 MHz), used for the Fresnel zone and diffraction calculations.

**Processing:**

RF propagation module sends rays from the relay to every node and detects the buildings on each ray with the Ray-Box Intersection (Slab Method) algorithm. Since a radio link needs more than a clear geometric line, the module also samples points along each ray and checks the clearance of the first Fresnel zone against the building roofs, the walls of buildings next to the ray and the terrain. For the most critical obstacle it computes the diffraction parameter v and the excess loss with the knife-edge diffraction model of ITU-R P.526; this loss is 0 dB when at least 60 % of the first Fresnel zone is clear and increases as the obstacle blocks the line. When several separate obstacles lie in a row, such as a building and a hill, the Deygout method adds the loss of one further obstacle on each side of the most critical one. When the line passes through a building, the smaller of the diffraction loss and the calibrated building loss (plus the diffraction loss of any hill on the path) is used, so that the same obstacle is not counted twice. The calibrated logarithmic distance model then calculates the total path loss from the distance, this obstacle loss and a log-normal shadowing term (zero-mean Gaussian in dB). The relay antenna gain is adjusted for the simulated attitude of the UAV (FR6). Reflections are not modeled.

**Outputs:**

- RSSI (dBm) and link margin values of every radio link attained by simulation

- Color-coded 3D link lines by link margin (green: at least 10 dB; yellow: 0–10 dB, weak; red: below 0 dB, no signal); a thin line marks a link whose line of sight is blocked.

- Live RSSI graphs of the A–B, A–relay and relay–B links and of the end-to-end relay path, each on its own and all together, with the threshold levels (no signal −129.5 dBm, weak/launch −119.5 dBm, return −114.5 dBm at SF9).

- Error measures (RMSE and mean error in dB) computed by comparing the simulated values of the RSSI with a separate sub-sample of the field RSSI measurements. Validation is performed at ground-level and rooftop/mast level, as RSSI at aerial level can not be measured without actual UAV.

- Fresnel clearance and diffraction loss of each link.

## FR8 – Hardware-in-the-Loop (HIL) Synchronization and Data Logging

**Purpose / Description:**

This requirement provides closed loop synchronization between the physical LoRa hardware, offline Ground Control Station and 3D simulation engine. The simulated radio channel is used to control the behaviour of the real firmware in this loop, and the behaviour of the real routing code is determined by the simulated relay position.

**Inputs:**

- Telemetry packets, sent from physical LoRa hardware to Ground Control Station through UART.

- Target relay coordinates sent from local UDP and virtual UAV state vectors.

- Simulated link-state table from the simulation engine: RSSI, SNR and packet drop probability for the Node A–Node B, Node A–relay and relay–Node B links.

**Processing:**

In HIL bench mode, laptop A is running the GCS in command role and the simulation engine, while node A and the relay are connected to laptop A by USB. Laptop B is used in the field-operator role to carry the GCS, using Node B via the USB connection. The two laptops are a couple of metres apart and connected by a local Ethernet cable, which is only used as test instrumentation (link-state table and clock synchronization for the logs). No user messages are carried by the cable, messages are still sent between the nodes by LoRa technology. The loop is real time (1×) and is as follows:

1- The simulation calculates the three links for the current virtual relay position and attitude (FR7) and publishes the link-state table to the GCS via UDP.

2- The table is sent from Laptop A to Node A and the relay via UART, and to Laptop B via Ethernet cable; Laptop B sends it to Node B via the UART (around 5 Hz).

3- A channel-emulation layer in the firmware, placed between the SX1262 driver and the routing module, drops each received packet with a probability obtained from the simulated SNR of its link through a packet-success-versus-SNR curve, and replaces the measured RSSI/SNR with the simulated values. This curve is fitted on field measurements (sequence-numbered packets with logged SNR), so the emulation is calibrated against the real radios. Without this layer, all packets would be received because the units are close to each other on the bench.

4- The losses of the link are detected by the unchanged routing firmware using these values and an alert message is sent to indicate the loss of link. The GCS computes the relay position (FR4) and passes the information to the simulation via UDP.

5- The virtual UAV is now piloted to the target (FR6). Once the simulated links get better, the actual relay begins to send packets.

There are two HIL scenarios, both in real time: full flight (from link loss until the relay link is restored, used to measure the link-restore time and the buffering during the flight) and start-at-target (the virtual UAV starts hovering at the computed position, used to measure PDR only). The simulation is not accelerated, so that firmware timeouts and the duty-cycle counter stay consistent with the simulated time.

Structured log files are created from the timestamped flight dynamics, simulated RF metrics and the RSSI/PDR recorded on the physical hardware, which is buffered before being written. When in field mode the emulation layer is disabled and the real radio channel is used.

**Outputs:**

- Synchronized HIL operational state between Ground Control Station and 3D simulator.

- Exported CSV record files that include timestamped telemetry, flight state and RF performance data.

- End-to-End PDR and link restore time (from the link-loss or link-weak alert to the first packet received through the relay), on the physical hardware under simulated channel conditions.

# 3. Non-Functional Requirements

## Performance Requirements:

- The 3D visualization interface needs to display the campus environment, UAV model, and RF link indicators at no less than 30 fps on standard lab workstations.

- The C# Ground Control Station processes serial UART telemetry with asynchronous I/O and a circular ring buffer. Flow control is required, so the buffer does not overflow at heavy bursts of packets.

- The custom 6-DOF physics engine uses Runge-Kutta 4 (RK4) integration with a fixed time step. This keeps calculations stable and results predictable.

- The local UDP bridge between the Ground Control Station and the simulation engine must transfer target coordinates and state updates with under 50 milliseconds of latency.

- ESP32-WROOM-32 embedded Store-and-Forward buffer needs to queue at least 50 packets without running out of memory.

## Physical, Mechanical Requirements:

- The whole system, including field nodes, relay payload, GCS, and simulation platform shall run completely offline. It does not need cellular network or Wi-Fi. The Ethernet cable between the two laptops in HIL bench mode is test instrumentation only and is not part of the communication system.

- The physical LoRa relay unit shall be lightweight and compact, built as a plug and play payload that is ready out of the box. It needs its own housing and must have mounting holes that fit standard UAV frames.

## Regulatory and Security Requirements:

- The RF link uses only the 868 MHz ISM band, which is license-free. In the 868.0 - 868.6 MHz range the limits are 25 mW (+14 dBm) and a 1% duty cycle, about 36 seconds of airtime per hour, and the firmware stays under both. The +22 dBm hardware setting is not used in this sub-band. The firmware monitors airtime usage across a rolling 1 hour window and delays transmissions (including retries and flushes of the relay buffer) that would be in excess of the airtime limit. For example, a 32-byte packet takes about 72 ms at SF7, 247 ms at SF9 and 1.8 s at SF12, which allows about 500, 145 and 19 packets per hour. After the status of the 869.4–869.65 MHz sub-band (500 mW e.r.p., 10% duty cycle in ERC/REC 70-03) is confirmed, it will be considered only as an option for the relay link.

- Nodes accept only packets containing the valid, pre-configured Network ID. Packets with other Network IDs shall be discarded.

## Interface and Maintainability Requirements:

- The simulation does not use game engines, for example Unity or Unreal Engine. All flight and RF equations are implemented in our own codebase, at the same time they can be directly inspected and changed. 3D visualization uses Helix Toolkit (WPF), the same UI framework as the GCS.

- The embedded C++ firmware separates radio control, Store-and-Forward routing, and power monitoring into independent modules. Firmware updates shall be supported over USB without requiring the payload enclosure to be opened.

- Ground Control Station (GCS) and simulation communicate through predefined UDP packets. This interface allows either component to be modified independently without requiring changes to the other.

- Flight and RF logs will be exported in UTF-8 encoded CSV format.

## Power and Electrical Requirements:

- The Carrier PCB is powered by 2S 18650 Li-ion battery. We chose this because the voltage range of the battery is 7.4 V nominal, 6.0 – 8.4 V. TPS54302 accepts 4.5 - 28 V. So the range of battery is appropriate for TPS54302. TPS54302 steps down the voltage to an intermediate 3.8 V–4.0 V rail, and the TPS7A4700 LDO regulates it to a clean 3.3 V.

- The buck converter opens and closes very fast. So small voltage ripples. LDO (TPS7A4700) cleans these waves. When LoRa sends a message, it should stay below 50 mV.

- Voltage can drop while LoRa sends messages with the highest power. If the voltage is too low, ESP32 restarts itself. This is called brownout reset. 3.3 V supply should not drop so much that ESP32 restarts.

- The 2S pack will be equipped with a BMS/protection board (over-charge, over-discharge, over-current and short-circuit protection) and must only be charged using a balance charger. PCB input should have a fuse and reverse polarity protection.

- The TPS7A4700 is packaged in a 5 mm × 5 mm VQFN-20 package with the thermal pad being soldered to the PCB, so the board is not intended to be hand soldered, but is best assembled using a stencil and reflow or a PCB assembly service.

## Electromagnetic Compatibility (EMC) Requirements:

- Because the buck converter opens and closes very fast, it spreads EMI. This degrades LoRa receiver sensitivity . The reason for this is EMI. To reduce this EMI, PCB uses ground pour (covering empty areas with ground copper), via stitching (connecting ground areas at the layers with little holes) and routing power lines away from sensitive lines.

- Buck converter makes EMI. This EMI should not affect the Ebyte SX1262 LoRa module working at 868 MHz. Receiver sensitivity should not get worse.

- The PCB is intended to be mounted on a UAV or UGV, where motors, ESCs and flight controllers also produce EMI. Since no physical UAV is used in this project, this requirement is addressed only at design level (layout and space for an optional shield can) and is not verified by test.

## Reliability Requirements:

- The physical LoRa relay link shall provide at least 90% packet delivery ratio (PDR) at blind spot scenarios, where the direct communication between Node A and Node B is interrupted. Blind spots are created on campus with buildings between the nodes; where the direct link still works, reduced transmit power and SF7 are used so that it fails in a controlled way.

- The RF propagation model at digital twin shall predict RSSI values with an RMSE of at most 8 dB against a separate validation subset of the field measurements gathered on the university campus.

- For a ground-reachable relay position, the PDR predicted in HIL bench mode shall differ from the PDR measured in the field at the same position by no more than 10 percentage points.

- The embedded store and forward protocol shall detect the corrupted packets and delete through CRC controls, store queued messages if a forwarding attempt fails and prevent forwarding loops with using unique message IDs.

- The embedded system software shall include a Watchdog timer to automatically restart the microcontroller if the execution hangs.

- The Ground Control Station shall display clear and understandable warning messages when the serial port connection is interrupted, a node times out, battery voltage drops below the threshold (6.4 V) or invalid coordinate values are received.

# 4. Hardware and Interface Specifications

Table 1 summarizes the core hardware components, RF transceivers, and physical communication interfaces.

**Table 1: Hardware and Interface Specifications**

| **Subsystem / Category** | **Component / Specification** | **Role** |
|---|---|---|
| Embedded CPU (MCU) | ESP32-WROOM-32 | Dual-core 32-bit Xtensa LX6 (up to 240 MHz), 520 KB SRAM, 4 MB Flash; executes modular C++ Store-and-Forward routing protocol, ADC battery voltage monitoring, and SPI/UART I/O operations. |
| RF Transceiver | Ebyte E22-900M22S (SX1262, SPI) LoRa Module | 868 MHz ISM band, CSS modulation; software-configurable TX power (14 dBm nominal, up to +22 dBm hardware limit); RX sensitivity down to -148 dBm at the narrowest bandwidth (the value for the configured SF/BW profile is used in link budgets); 32 MHz TCXO supplied from DIO3; integrated 50-Ohm antenna matching. |
| Antenna | 868 MHz External Antenna (SMA / u.FL) | Tuned for 868 MHz ISM band with SMA or secured u.FL RF connector; provides omnidirectional radiation pattern for line-of-sight and non-line-of-sight link maintenance on the airborne relay. |
| Positioning / Telemetry | GPS Module & Voltage Divider (ADC) | Provides latitude, longitude, and altitude telemetry for spatial positioning (with offline coordinate fallback for HIL simulation); resistive divider network interfaces with ESP32 ADC for real-time 2S battery monitoring. |
| Power Supply (Battery) | 2S 18650 Li-ion Battery Pack | 7.4 V nominal (6.0 V – 8.4 V operational range); dedicated battery pack ensuring input voltage remains strictly above the 4.5 V minimum operating threshold of the first-stage TPS54302 buck converter. The pack includes a BMS protection board and is charged with a balance charger. |
| Power Management | Two-Stage Regulation:<br> TI TPS54302 Buck +<br> TI TPS7A4700 LDO | Stage 1: TPS54302 synchronous buck converter steps down raw 2S battery voltage to an intermediate ~3.8 V – 4.0 V rail with >90% efficiency.<br> Stage 2: TPS7A4700 ultra-low-noise LDO regulates intermediate rail down to clean 3.3 V (<50 mV voltage ripple) dedicated to MCU and RF transceiver. |
| Carrier PCB | Custom 2-Layer Carrier PCB | The design intended for implementation in Altium Designer offers high signal integrity through continuous ground planes, peripheral via stitching, and optimized, short, high di / dt current loops. |
| Host PC (GCS & Sim) | Windows  Workstation | Multi-core x64 CPU ( >4 cores), > 8 GB RAM, dedicated/integrated GPU; runs C#/.NET offline GCS dashboard and custom 6-DOF simulation engine for node tracking and Hardware-in-the-Loop (HIL) testing. |
| Hardware Interfaces | SPI (+Control) & USB-UART | High-speed SPI bus plus BUSY, DIO1 (interrupt), and RESET control lines between ESP32 and SX1262, plus RXEN (MCU GPIO) and TXEN (driven by DIO2) for the module’s RF switch; CP2102/CH340 USB-to-UART bridge (115200 bps) for GCS telemetry streaming and firmware flashing. |
| Software & Protocols | Local UDP Sockets & UTF-8 CSV | Low-latency UDP socket bridge between C# GCS and simulation engine for real-time state and coordinate exchange; structured UTF-8 CSV logging for mission, flight telemetry, and post-run RF link analysis. |
