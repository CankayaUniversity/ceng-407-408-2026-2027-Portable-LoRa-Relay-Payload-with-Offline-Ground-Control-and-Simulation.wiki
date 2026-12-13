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

## 1.1 Purpose

This document describes the system architecture of the Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform. It describes the implementation of the functional requirements FR1-FR8 and the non-functional requirements identified in the System Requirements document, via hardware blocks, communication interfaces, software modules and control flows. This is the initial version of the architecture developed during the CENG 407 course and will be updated in CENG 408 as the schematic, firmware and field data develop.

## 1.2 Scope and Operating Context

The system is composed of three subsystems: (1) the portable LoRa relay payload and two field nodes (Node A and Node B), which are all built on the same custom 2-layer PCB with an ESP32-WROOM-32 microcontroller and an Ebyte E22-900M22S (SX1262) LoRa module; (2) the offline desktop Ground Control Station (GCS), written in C#/.NET; and (3) the 6-DOF Hardware-in-the-Loop (HIL) digital twin and RF simulation platform. No component requires a cellular network, Wi-Fi, the internet or a LoRaWAN gateway.

The relay has been designed as a plug-and-play UAV payload: during a real deployment, the UAV will be deployed to the optimal point that the GCS has calculated, and hover there to maintain the connection between Node A and Node B. This project does not have any physical UAV. The aerial part is simulated and the system is operated in 2 modes: Field mode where the units are separated and the real radio channel is used and HIL bench mode, where the units are on the same bench and the simulated radio channel is emulated in the firmware.

## 1.3 Abbreviations

**Table 1. Abbreviations used in this document**

| **Term**   | **Meaning**                        | **Term**   | **Meaning**                                                               |
|------------|------------------------------------|------------|---------------------------------------------------------------------------|
| ACK        | Acknowledgement                    | OSM        | OpenStreetMap                                                             |
| ADC        | Analog-to-digital converter        | PDR        | Packet delivery ratio                                                     |
| BMS        | Battery management system          | PID        | Proportional–integral–derivative controller                               |
| CRC        | Cyclic redundancy check            | RK4        | Fourth-order Runge–Kutta integration                                      |
| FIFO       | First in, first out                | RSSI / SNR | Received signal strength indicator / signal-to-noise ratio                |
| GCS        | Ground Control Station             | SF         | LoRa spreading factor                                                     |
| GNSS       | Global navigation satellite system | SRTM       | Shuttle Radar Topography Mission (terrain elevation data)                 |
| HIL        | Hardware-in-the-loop               | TCXO       | Temperature-compensated crystal oscillator                                |
| LDO        | Low-dropout regulator              | UART / SPI | Universal asynchronous receiver-transmitter / serial peripheral interface |
| LOS / NLOS | Line of sight / non-line of sight  | UDP        | User Datagram Protocol                                                    |

# 2. System Overview

## 2.1 Architectural Overview

The system is shown in the field in Figure 1. Node A is the command node (connected via USB-UART to Laptop A, which runs the GCS in the command role together with the simulation). Node B is the remote field node and is connected to Laptop B, which runs the same GCS application in the field-operator role (in single-person tests Node B can act as an independent beacon). When the direct A–B link is blocked, the relay payload forwards the traffic between the two nodes.

![Figure 1](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure1.png?raw=true)

**Figure 1. System architecture in field mode**

## 2.2 Subsystems

**Table 2. Subsystems and responsibilities**

| **Subsystem**                | **Runs on**                                                              | **Main responsibilities**                                                                                                                          | **FRs**       |
|------------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| Field nodes (Node A, Node B) | Custom PCB: ESP32-WROOM-32 + E22-900M22S                                 | P2P messaging and telemetry, ACK/retry, link-loss detection, battery and airtime monitoring, UART link to the GCS                                  | FR1–FR3       |
| Relay payload                | Same custom PCB, UAV-mountable                                           | Mode (a) real-time relaying and Mode (b) data-mule store-and-forward with a FIFO of at least 50 packets, duplicate suppression, duty-cycle control | FR2, FR3      |
| Ground Control Station       | Laptop A (command role), Laptop B (field-operator role); C#/.NET 8/9 WPF | Async UART I/O, offline map, messaging console, health panel, relay coordinate calculation, UDP bridge to the simulation, CSV logging              | FR4, FR5, FR8 |
| 6-DOF HIL simulation         | Laptop A; C#/.NET, Helix Toolkit                                         | 6-DOF flight dynamics (RK4 + PID), ray-cast RF model, link table generation, 3D view, CSV logging                                                  | FR6–FR8       |

## 2.3 Operating Modes and Deployment

The same hardware, firmware and GCS application is used in both modes, but the radio channel is different. They are compared in table 3 and the HIL bench setup is shown in figure 2. Also, during HIL bench mode, Laptop A sends the link table to the relay via the USB link, and sends the link table to Laptop B via a local Ethernet cable. This cable is test instrumentation only: the link table is sent over this cable and the clock synchronisation for the logs is also sent over this cable, but never user messages themselves, which always go over LoRa.

**Table 3. Comparison of the operating modes**

| **Aspect**        | **Field mode**                                         | **HIL bench mode**                                      |
|-------------------|--------------------------------------------------------|---------------------------------------------------------|
| Purpose           | Real offline communication                             | Testing the aerial relay scenario without a UAV         |
| Unit placement    | Nodes physically apart, buildings between them         | All units on one bench, a few metres apart              |
| Messages          | Real LoRa over the air                                 | Real LoRa over the air                                  |
| Relay position    | Ground-reachable point (ground, rooftop, window, mast) | Logically on the simulated UAV; physically on the bench |
| Radio channel     | Real buildings and distances                           | Computed by the simulation, emulated in the firmware    |
| Extra connections | None                                                   | Relay USB to Laptop A; Ethernet Laptop A – Laptop B     |

![Figure 2](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure2.png?raw=true)

**Figure 2. Deployment in HIL bench mode**

# 3. Hardware Architecture

## 3.1 Common Unit Hardware

The same custom two-layer PCB is used for Node A, Node B and the relay payload, resulting in minimal design, assembly and testing overhead. Its block diagram is given in figure 3. The firmware runs on the ESP32-WROOM-32 \[1\], which controls the E22-900M22S module \[2\]; this module includes the SX1262 transceiver \[3\], a 32 MHz TCXO and an RF switch. The voltage of the battery is measured using a resistor divider at the ADC1 input. CP2102/CH340 bridge is used for USB-UART connection with the GCS and for firmware flasher. The field nodes contain a UART2 GNSS module that provides the position, which the GCS must have for relay calculation; the GNSS footprint on the relay is optional. The relay version includes mounting holes for standard UAV/UGV frames.

![Figure 3](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure3.png?raw=true)

**Figure 3. Hardware block diagram of a unit (Node A, Node B or relay)**

## 3.2 Power Architecture

The two stage power path are shown in figure 4. A BMS board protects the 2S 18650 pack against over-charge, over-discharge, over-current and short circuit, and the PCB input has a fuse and reverse-polarity protection. The TI TPS54302 synchronous buck converter \[4\] is used to efficiently reduce the 6.0–8.4 V battery voltage to an intermediate 3.8–4.0 V rail; it does not go directly to 3.3 V, so that the LDO has dropout headroom. A clean 3.3 V rail is then provided for all loads by the TI TPS7A4700 low noise, high PSRR LDO \[5\]. The goal is to get the ripple below 50mV at the TX peak and the absence of brownout reset. The TPS7A4700 is packaged in a 5 mm × 5 mm VQFN (thermal pad) package and is assembled on the board using a stencil and reflow soldering process or a PCB assembly service.

![Figure 4](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure4.png?raw=true)

**Figure 4. Power tree of a unit**

## 3.3 MCU–Transceiver and Peripheral Interface

The signals between the ESP32 and other devices are listed in Table 4. The GPIO numbers are initial assignments and will be finalized during the schematic review in CENG 408 (where possible an ADC1 pin is used as the battery sense, which is an input only pin). For the E22-900M22S, TXEN is controlled by the DIO2 pin of the SX1262, RXEN is controlled by an ESP32 GPIO, and DIO3 supplies the TCXO; both settings must be configured in the RadioLib driver.

**Table 4. Initial signal assignment of the ESP32-WROOM-32**

| **Signal**        | **ESP32 pin**    | **Connected to**      | **Dir.**  | **Function**                         |
|-------------------|------------------|-----------------------|-----------|--------------------------------------|
| SCK / MOSI / MISO | GPIO18 / 23 / 19 | E22 SCK / MOSI / MISO | → / → / ← | SPI bus (VSPI)                       |
| NSS               | GPIO5            | E22 NSS               | →         | SPI chip select                      |
| BUSY              | GPIO4            | E22 BUSY              | ←         | Radio busy flag                      |
| DIO1              | GPIO26           | E22 DIO1              | ←         | Interrupt: TX done, RX done, timeout |
| NRESET            | GPIO25           | E22 NRST              | →         | Radio reset                          |
| RXEN              | GPIO33           | E22 RXEN              | →         | RF switch, receive path              |
| TXEN              | — (DIO2)         | E22 TXEN ← DIO2       | —         | RF switch, transmit path             |
| TCXO supply       | — (DIO3)         | E22 internal TCXO     | —         | 32 MHz reference                     |
| VBAT_SENSE        | GPIO34 (ADC1)    | Battery divider       | ←         | Battery voltage (FR3)                |
| U0TXD / U0RXD     | GPIO1 / GPIO3    | CP2102 / CH340        | ↔         | GCS link 115200 bps, flashing        |
| U2RXD / U2TXD     | GPIO16 / GPIO17  | GNSS module           | ← / →     | NMEA position data                   |
| LED1–LED2         | GPIO27 / GPIO32  | Status LEDs           | →         | Power, link and relay state          |

## 3.4 PCB Design Considerations

- This is a 2-layer design created in Altium Designer with a continuous ground pour on the bottom layer and via stitching around the board edges and RF section.

- The switching node and inductor are located away from the E22 module and the antenna connector, while the short loop with high di/dt is around the buck converter.

- The 50 Ω RF trace to the SMA/u.FL connector is short and is located at the board edge; the ESP32 antenna area is kept clear of copper as required for the module.

- The mounting holes and connector configuration is designed to allow the same board to attach to standard UAV (and UGV) frames.

# 4. Communication Interfaces

## 4.1 Interface Overview

Table 5 summarizes all communication interfaces of the system. IF-1 to IF-3 are inside or between the radio units, IF-4 to IF-6 connect the PC software, and IF-7 is the data output used for the evaluation.

**Table 5. Communication interfaces**

| **ID** | **Interface**        | **Endpoints**               | **Parameters**                                                                                | **Data carried**                                        |
|--------|----------------------|-----------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------|
| IF-1   | SPI + control lines  | ESP32 ↔ SX1262              | SPI mode 0, BUSY, DIO1 IRQ, NRESET, RXEN                                                      | Radio commands, TX/RX buffers, status                   |
| IF-2   | USB-UART (host link) | Node / relay ↔ GCS          | 115200 bps, 8N1, framed binary protocol (Section 4.3)                                         | Messages, telemetry, alerts, configuration, link table  |
| IF-3   | LoRa air interface   | Node A ↔ relay ↔ Node B     | 868.1 MHz, BW 125 kHz, CR 4/5, SF9 default (SF7 in blind-spot tests), +14 dBm, 1 % duty cycle | Frames of Section 4.2                                   |
| IF-4   | Local UDP            | GCS ↔ simulation (Laptop A) | localhost, latency \< 50 ms                                                                   | Relay target, UAV state, link table, scenario commands  |
| IF-5   | Ethernet (HIL only)  | Laptop A → Laptop B         | Local cable, UDP, about 5 Hz                                                                  | Link table, clock synchronisation                       |
| IF-6   | GNSS UART            | GNSS module → ESP32         | UART2, 9600 bps, NMEA                                                                         | Position and time of the field nodes                    |
| IF-7   | CSV log files        | GCS and simulation → disk   | UTF-8, timestamped                                                                            | Telemetry, RSSI/PDR, simulated RF metrics, flight state |

## 4.2 LoRa Frame Format

All LoRa traffic is done in one small-sized frame format (Table 6). A typical text or telemetry frame is about 32 bytes, the header is 10 bytes, and thus on air a typical frame takes about 247ms at SF9, and a 10-byte ACK or heartbeat about 144ms \[6\]. The SX1262 hardware CRC is also enabled, in addition to the CRC-16 of the frame. Any frame whose Network ID does not match the network’s own ID is discarded, and the (source ID, message ID) pair is used to prevent routing loops and duplicate frames.

**Table 6. LoRa frame format**

| **Field**      | **Size (bytes)** | **Description**                                                          |
|----------------|------------------|--------------------------------------------------------------------------|
| Network ID     | 1                | Identifies the project network; other networks are filtered out          |
| Destination ID | 1                | Final destination node (Node A, Node B or broadcast)                     |
| Source ID      | 1                | Originating node                                                         |
| Type           | 1                | ALERT, DATA, TELEMETRY, HEARTBEAT, ACK or DELIVERY (Table 7)             |
| Message ID     | 2                | Per-source sequence number; used for ACKs, duplicate suppression and PDR |
| Flags          | 1                | Priority class (Table 8), ACK-required bit, relayed bit, hop count       |
| Length         | 1                | Payload length                                                           |
| Payload        | 0–22 (typ.)      | Text fragment or telemetry fields                                        |
| CRC-16         | 2                | Integrity check over header and payload                                  |

**Table 7. LoRa packet types**

| **Type**  | **Sent by**          | **ACK** | **Purpose**                                                                                                 |
|-----------|----------------------|---------|-------------------------------------------------------------------------------------------------------------|
| ALERT     | All units            | Yes     | Emergency message from an operator, or automatic low-battery alert (below 6.4 V)                            |
| DATA      | Node A, Node B       | Yes     | Operator text (chat) message                                                                                |
| TELEMETRY | All units            | No      | Periodic GNSS position, battery voltage, buffer and airtime usage; a lost frame is replaced by the next one |
| HEARTBEAT | All units            | No      | Presence and link-quality probe; triggers the relay buffer flush                                            |
| ACK       | Receiver of each hop | —       | Hop-by-hop acknowledgement of ALERT and DATA frames; up to three retries if missing                         |
| DELIVERY  | Final destination    | —       | End-to-end delivery confirmation of ALERT and DATA frames, reported to the GCS                              |

The protocol is influenced by the duty-cycle limit. In the 868.0–868.6 MHz sub-band each unit may transmit about 36 s per hour \[7\]. With the default SF9 profile, a 60 s heartbeat uses approximately 8.6 s/h, leaving about 70 message–ACK exchanges per hour for each unit. The firmware consequently monitors the airtime used over a sliding 60-minute window, and postpones any transmission, such as a buffer flush or retries, that would otherwise exceed the limit.

There are two rules to determine the use of this restricted airtime. First, an ALERT or DATA frame is the only one which needs an ACK. Those frames that do not require an ACK are sent periodically without an ACK (TELEMETRY and HEARTBEAT frames are such frames), since a lost position report is followed by the next one later; the ACK budget is reserved for the frames that may not be lost. Second, deferred frames wait in a priority queue (Table 8), and a small part of the hourly budget (about 10 %) is reserved for ALERT, ACK and DELIVERY frames, so that routine telemetry can never use up the airtime needed for an emergency message.

**Table 8. Transmission priority and acknowledgement policy**

| **Priority** | **Frame types**                | **ACK / retries** | **Behaviour when the airtime budget is low**                       |
|--------------|--------------------------------|-------------------|--------------------------------------------------------------------|
| 0 (control)  | ACK, DELIVERY                  | —                 | Sent immediately; may use the reserved budget                      |
| 1 (critical) | ALERT (emergency, low battery) | Yes / up to 3     | Sent first; may use the reserved budget                            |
| 2 (normal)   | DATA (chat)                    | Yes / up to 3     | Sent after critical frames; deferred when only the reserve is left |
| 3 (routine)  | TELEMETRY, HEARTBEAT           | No / none         | Sent last; the period is stretched or a cycle is skipped           |

## 4.3 Host Serial Protocol (UART)

The GCS and a unit exchange binary messages over IF-2. Each frame starts with a start byte (0xAA), followed by a type byte, a length byte, the payload and a CRC-16. The GCS reads in asynchronously to a circular ring buffer, and re-synchronizes on the start byte if a frame is corrupted. The list of message types is given in Table 9.

**Table 9. Host serial message types**

| **Message**    | **Direction**         | **Content**                                                                         |
|----------------|-----------------------|-------------------------------------------------------------------------------------|
| TX_REQUEST     | GCS → unit            | Destination and text to send                                                        |
| RX_INDICATION  | Unit → GCS            | Received message with source, message ID, RSSI and SNR                              |
| TELEMETRY      | Unit → GCS            | Own and received telemetry fields                                                   |
| STATUS / ALERT | Unit → GCS            | Delivery status, link state (Table 13), low-battery alert, buffer and airtime state |
| LINK_TABLE     | GCS → unit (HIL only) | Simulated RSSI, SNR and success probability of the three links                      |
| CONFIG         | GCS → unit            | Node ID, Network ID, LoRa profile, field/HIL mode                                   |

## 4.4 GCS–Simulation and Laptop A–Laptop B Messages

Compact binary UDP datagrams with common header (message type, sequence number, timestamp) are used in IF-4 and IF-5. The sequence number is used to drop the late/duplicate datagram at the receiver side and the timestamp is used for calculating GCS–simulation latency (below 50ms is targeted).

**Table 10. UDP message types**

| **Message**  | **Direction**                         | **Content**                                                      |
|--------------|---------------------------------------|------------------------------------------------------------------|
| RELAY_TARGET | GCS → simulation                      | Target relay position (local ENU and lat/lon/alt), degraded flag |
| SCENARIO_CMD | GCS → simulation                      | Start full flight, start at target, pause, reset                 |
| UAV_STATE    | Simulation → GCS                      | Position, attitude, velocity, hover status, time to target       |
| LINK_TABLE   | Simulation → GCS; Laptop A → Laptop B | RSSI, SNR and success probability for A–B, A–R, R–B              |
| TIME_SYNC    | Laptop A → Laptop B                   | Reference timestamp for aligning the CSV logs                    |

# 5. Software Architecture

## 5.1 Embedded Firmware

The firmware is written in C++ using PlatformIO on the ESP32 Arduino core, with RadioLib for the SX1262. It is organized in layers (Figure 5) and, in field mode, the routing code is the same as in HIL bench mode; the channel-emulation layer is added between the radio driver and the link layer, only in HIL bench mode.

![Figure 5](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure5.png?raw=true)

**Figure 5. Layered firmware architecture**

The layers are executed as FreeRTOS tasks, which communicate using queues:

- **Radio task:** started by the DIO1 interrupt; reads received frames, starts transmissions and reports TX-done events.

- **Routing task:** Implements the link-layer checks, ACK/retry logic, link monitoring and the relay FIFO (Section 6.2).

- **Host task:** parses and sends UART frames to and from the GCS.

- **Telemetry task:** samples the battery ADC, GNSS state and buffer state at a fixed time period and triggers low battery alert below 6.4 V.

- **Watchdog:** the hardware watchdog restarts the unit if any task stops responding.

## 5.2 Ground Control Station

The GCS is a C#/.NET WPF application with three layers (Figure 6). The I/O layer reads the serial port asynchronously and writes to a circular ring buffer, so the UI is never blocked. The logic of the application is defined in the service layer, and the presentation layer displays the offline map (GMap.NET with cached tiles), the messaging console, the link and health panel, and the relay planner view. The role setting enables all functions in the command role, and only the map, messaging and health panel in the field-operator role.

![Figure 6](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure6.png?raw=true)

**Figure 6. GCS software architecture**

## 5.3 6-DOF HIL Simulation

The simulation is a C#/.NET application written without a game engine (Figure 7). A scenario manager runs the physics in real time (1×) with a fixed time step. The target position is converted to attitude command by a cascaded PID controller and under wind and drag, the 6-DOF rigid-body model is integrated with RK4 \[8\]. The RF model detects the obstructions caused by buildings with the ray-box (slab) intersection test \[9\] against OSM buildings and SRTM terrain. Since a radio link needs more than a clear geometric line, the model also checks the first Fresnel zone and adds the diffraction loss of the obstacles (see below). The received power is calculated by a calibrated log-distance path-loss model with log-normal shadowing \[10\] and the gain of the relay antenna is scaled to the simulated attitude. The link table is sent to the GCS at ~5 Hz, and the 3D view (Helix Toolkit) is rendered at 30 FPS or more.

![Figure 7](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure7.png?raw=true)

**Figure 7. Simulation architecture**

Fresnel clearance and diffraction loss. The first Fresnel zone is wide at 868 MHz, at the middle of a 500 m link the radius of the first Fresnel zone is approximately 6.6 m, for a 1 km link it is approximately 9.3 m. The RF model samples points along each link (every 2 m) and, at each point, compares the height of the highest building roof or terrain with the line between two antennas; walls of the buildings next to the link reaching into the first Fresnel zone are included as well. At the most critical point it calculates the diffraction parameter: v = h·√(2/λ·(1/d₁ + 1/d₂)), where h is the height of the obstacle above the line (when the obstacle is below the line, h will become negative), d₁ and d₂ are the distances to the two ends, and λ is the wavelength. The excess loss is obtained from the knife-edge approximation of ITU-R P.526 \[11\]: J(v) = 6.9 + 20·log₁₀(√((v − 0.1)² + 1) + v − 0.1) dB for v \> −0.78, and 0 dB otherwise. There is no additional parameter to be calibrated: the loss is determined by the geometry (Table 11).

**Table 11. Excess loss for typical clearance cases (single knife edge)**

| **Situation**                                      | **v**   | **Excess loss** |
|----------------------------------------------------|---------|-----------------|
| First Fresnel zone at least 60 % clear (clean LOS) | ≤ −0.85 | 0 dB            |
| Only 35 % of the first Fresnel zone clear          | −0.5    | about 2 dB      |
| Roof edge exactly on the line (grazing)            | 0       | about 6 dB      |
| Line blocked; v = 1                                | 1       | about 14 dB     |
| Line deeply blocked; v = 2                         | 2       | about 19 dB     |

If there are multiple separate obstacles in a row, e.g. a building and a hill, the Deygout method \[12\] is applied, limited to three edges: the dominant obstacle p divides the path into two sub-paths, and the most critical obstacle on each sub-path (t and r) is also taken into account. The total loss is L = J(vₚ) + T·(J(vₜ) + J(vᵣ)), with T = 1 − exp(−J(vₚ)/6). The weighting factor T is obtained from the limited Deygout construction of previous versions of ITU-R P.526 \[13\] and the correction term C = 10 + 0.04·D for earlier constructions in ITU-R P.526, which was based on long terrain path constructions, is not applied. With a single obstacle the result equals the single knife-edge loss. If the line passes through a building, the signal can either pass through the building or diffract over the roof edge; the smaller of the two losses (plus the diffraction loss of any hill on the path) is used, so that the same building is not counted twice. Reflections are not modelled – indicated as a limitation.

Link margin (Table 12) is used to colour the link lines in the 3D view. The link margin is the simulated RSSI minus the receiver sensitivity at the active spreading factor; at SF9 this sensitivity is approximately −129.5 dBm. The GCS uses the same thresholds: a margin below 10 dB marks a weak link and triggers the relay (Section 6.3), and a margin of 15 dB or more allows the UAV to return.

**Table 12. Link line colours and thresholds**

| **Colour** | **Link margin** | **RSSI at SF9**      | **Meaning**                    |
|------------|-----------------|----------------------|--------------------------------|
| Green      | ≥ 10 dB         | ≥ −119.5 dBm         | Good                           |
| Yellow     | 0 – 10 dB       | −129.5 to −119.5 dBm | Weak; relay launch below 10 dB |
| Red        | \< 0 dB         | \< −129.5 dBm        | No signal                      |
| Thin line  | —               | —                    | Line of sight blocked          |

# 6. Control Flow

## 6.1 Message Transmission and Link-Loss Detection

Figure 8 shows how a frame is sent. The frame is built and checked against the airtime budget of its priority class; if the budget is not sufficient, the frame remains in the priority queue. The frames TELEMETRY and HEARTBEAT are finished frames once they have been sent. For ALERT and DATA frames, it waits for the hop ack, and the amount of airtime that it waits for is based on the airtime of the frame at the active spreading factor; a missing ack will result in up to 3 retries. If the retries are unsuccessful or the RSSI of received heartbeat remains below the threshold, the unit reports link loss, alerts the GCS (initiating the relay calculation) and forwards the remainder of the frames via the relay.

![Figure 8](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure8.png?raw=true)

**Figure 8. Message transmission, ACK and link-loss control flow**

The loss of a link is detected from ACKs, that is, in both directions, and not only from received packets. A link might be one-way, due to antenna orientation, local noise, or varying battery levels, for instance, meaning that Node A might still receive the telemetry from Node B, but Node B cannot receive Node A's telemetry. If so, the map continues to refresh, and the chatter information from A is not received. The link monitor then sends a status to the GCS (see Table 13) and the GCS displays the one-way status with its warning message, for instance “Node B is heard, but does not hear us”, which is a very early indicator that a relay is required.

**Table 13. Link states reported by the link monitor**

| **State** | **Condition**                                                                                       | **GCS indication**                                                    |
|-----------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Two-way   | Frames are received from the peer and ACKs for own frames arrive                                    | Green link indicator                                                  |
| One-way   | Frames (e.g., TELEMETRY) are received from the peer, but ACKs for own ALERT/DATA frames are missing | Amber warning: “peer is heard, but does not hear us”; relay suggested |
| Lost      | No frames and no ACKs from the peer within the timeout, or RSSI below the threshold                 | Red indicator, link-loss alert, relay calculation (FR4)               |

## 6.2 Relay Forwarding Logic

The relay firmware follows the state machine shown in Figure 9. In LISTEN it filters frames based on the Network ID and the message ID. A valid frame for another node moves it to FORWARD (Mode (a)): the frame is queued and forwarded within milliseconds, and the relay goes back to LISTEN after the next-hop ACK is received. If the destination does not respond after 3 retries, or no heartbeat has been heard from it, the FIFO retains the frame and the relay enters STORE (Mode (b)). If a heartbeat or ACK is received from the destination, FLUSH transmits the frames in the buffer in order, respecting the duty cycle; if the buffer is full, the oldest frame is dropped.

![Figure 9](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure9.png?raw=true)

**Figure 9. Relay forwarding state machine**

## 6.3 Relay Position Calculation (FR4)

After a link-loss alert, or when the direct link becomes weak (its link margin stays below 10 dB, averaged over 5 s for 2 s in the simulation or over the last three received packets on the hardware), the GCS in the command role runs the algorithm in Figure 10, so that the relay can be in place before the link is lost. It produces aerial candidates on altitude layers and also checks the points marked by the operator that are reachable from the ground. If at least 60 % of the first Fresnel zone towards both nodes is clear, so that no diffraction loss occurs, and both predicted link margins are 10 dB or more, the candidate is feasible. The lowest-altitude feasible candidate is chosen; if no feasible candidate is found, the candidate with the highest worst-case margin is chosen and marked as degraded. The aerial target is sent to the simulation, and the best ground-reachable point is displayed on the map for physical tests. When the direct link is strong again (margin at or above 15 dB for 20 s in the simulation, or over the last five received packets on the hardware), the UAV goes back to the vehicle of Node A; the gap between the 10 dB and 15 dB thresholds prevents the UAV from launching and returning repeatedly.

![Figure 10](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure10.png?raw=true)

**Figure 10. Relay position calculation flow**

## 6.4 HIL Closed Loop

The closed loop of the HIL bench mode is simulated in real-time, so that the timing for firmware timeouts and duty-cycle counter match the simulated time, as shown in Figure 11. The simulation calculates the 3 links for the current virtual relay position and attitude and the GCS sends the link table to all units. The channel-emulation layer either drops or accepts the real packets based on a packet-success-versus-SNR curve determined from field measurements, and replaces the measured RSSI/SNR with the simulated values. The unchanged routing firmware detects the link loss, the GCS calculates the relay position, and as the virtual UAV gets closer to the target, the physical relay begins to deliver packets. Two scenarios are supported: full flight, in which the UAV takes off from the vehicle of Node A when the direct link becomes weak, flies to the relay position and returns to the vehicle when the direct link is strong again, used to measure the link-restore time and the buffering during the flight; and start-at-target, in which the UAV starts hovering at the relay position, used to measure PDR only.

![Figure 11](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure11.png?raw=true)

**Figure 11. HIL closed-loop control flow**

## 6.5 Start-up Sequence

When powered on each unit will initialize the hardware watchdog, read its configuration (node ID, Network ID, role, LoRa profile, field or HIL mode) from flash, configure the SX1262 (TCXO voltage, RF switch, LoRa profile) and validate the battery voltage. It then advertises itself by a heartbeat and switches to normal operation. The GCS opens the serial port, outputs a CONFIG message if it is different than what it stores, and in the command role it opens the UDP socket to the simulation.

# 7. Requirements Traceability

**Table 14. Mapping of functional requirements to architectural elements**

| **Requirement**                                 | **Architectural elements**                                                                            | **Sections**            |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------|
| FR1 – Direct P2P LoRa communication             | Radio driver, link layer, LoRa frame format, host protocol, GCS messaging                             | 3.1, 4.2, 4.3, 5.1, 6.1 |
| FR2 – Link-loss detection and store-and-forward | Routing layer, relay FIFO, relay state machine, airtime manager                                       | 4.2, 5.1, 6.1, 6.2      |
| FR3 – Battery and telemetry monitoring          | Power tree, battery divider and ADC, telemetry task, TELEMETRY frames                                 | 3.2, 3.3, 5.1           |
| FR4 – 3D relay coordinate calculation           | GCS relay planner (link-loss and link-weak triggers), OSM/SRTM model, UDP RELAY_TARGET                | 4.4, 5.2, 6.3           |
| FR5 – Offline GCS operations                    | GCS I/O, service and presentation layers, roles                                                       | 5.2                     |
| FR6 – 6-DOF flight dynamics and visualization   | Scenario manager, PID, RK4 rigid body, Helix Toolkit view                                             | 5.3                     |
| FR7 – Ray-cast RF propagation modeling          | RF model (slab LOS, Fresnel clearance, knife-edge diffraction with Deygout), campus model, link table | 5.3                     |
| FR8 – HIL synchronization and logging           | Channel-emulation layer, IF-4/IF-5, link table, CSV logging                                           | 2.3, 4.1, 4.4, 6.4      |

# 8. Planned Revisions in CENG 408

This architecture will be modified in CENG 408 when it is implemented. (As indicated in the course plan) The following items are expected to change:

- Final GPIO assignment after the schematic review, and evaluation of the ESP32-WROOM-32E, since Espressif no longer recommends the ESP32-WROOM-32 for new designs.

- A measured power budget and ripple values of the 3.3 V rail.

- Final field sizes of the LoRa frame and of the UART and UDP messages after firmware integration.

- Timing parameters (ACK timeout, heartbeat period, link-loss thresholds, link-weak and return thresholds) tuned with field data within the duty-cycle budget.

- Parameters of the RF model and of the packet-success-versus-SNR curve fitted on the campus measurements, and a comparison of the multiple-edge (Deygout) and single knife-edge diffraction results with these measurements.

# References

\[1\] Espressif Systems, “ESP32-WROOM-32 datasheet.” \[Online\]. Available: https://documentation.espressif.com/esp32-wroom-32_datasheet_en.pdf. Accessed: Dec. 11, 2026.

\[2\] Chengdu Ebyte Electronic Technology Co., Ltd., “E22-900M22S user manual: SX1262 868/915 MHz SPI SMD LoRa module.” \[Online\]. Available: https://www.cdebyte.com/. Accessed: Dec. 11, 2026.

\[3\] Semtech Corporation, “SX1261/2 long range, low power, sub-GHz RF transceiver,” Datasheet DS.SX1261-2.W.APP. \[Online\]. Available: https://www.semtech.com/products/wireless-rf/lora-core/sx1262. Accessed: Dec. 11, 2026.

\[4\] Texas Instruments, “TPS54302 4.5-V to 28-V input, 3-A output, EMI-friendly synchronous step-down converter,” Datasheet SLVSDG6C, May 2016 (rev. Mar. 2026). \[Online\]. Available: https://www.ti.com/lit/pdf/SLVSDG6. Accessed: Dec. 11, 2026.

\[5\] Texas Instruments, “TPS7A470x 36-V, 1-A, 4-µVRMS, RF LDO voltage regulator,” Datasheet SBVS204G, Jun. 2012 (rev. May 2026). \[Online\]. Available: https://www.ti.com/lit/sbvs204. Accessed: Dec. 11, 2026.

\[6\] Semtech Corporation, “LoRa modem designer’s guide,” Application Note AN1200.13, Jul. 2013.

\[7\] CEPT ECC, “ERC Recommendation 70-03 relating to the use of Short Range Devices (SRD),” Annex 1: Non-specific Short Range Devices. \[Online\]. Available: https://docdb.cept.org/. Accessed: Dec. 11, 2026.

\[8\] R. Mahony, V. Kumar, and P. Corke, “Multirotor aerial vehicles: Modeling, estimation, and control of quadrotor,” IEEE Robotics & Automation Magazine, vol. 19, no. 3, pp. 20–32, Sep. 2012, doi: 10.1109/MRA.2012.2206474.

\[9\] A. Williams, S. Barrus, R. K. Morley, and P. Shirley, “An efficient and robust ray–box intersection algorithm,” Journal of Graphics Tools, vol. 10, no. 1, pp. 49–54, 2005, doi: 10.1080/2151237X.2005.10129188.

\[10\] T. S. Rappaport, Wireless Communications: Principles and Practice, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2002.

\[11\] International Telecommunication Union, “Propagation by diffraction,” Recommendation ITU-R P.526-16, Nov. 2025. \[Online\]. Available: https://www.itu.int/rec/R-REC-P.526. Accessed: Dec. 12, 2026.

\[12\] J. Deygout, “Multiple knife-edge diffraction of microwaves,” IEEE Transactions on Antennas and Propagation, vol. AP-14, no. 4, pp. 480–489, Jul. 1966, doi: 10.1109/TAP.1966.1138719.

\[13\] International Telecommunication Union, “Propagation by diffraction,” Recommendation ITU-R P.526-10, Feb. 2007. \[Online\]. Available: https://www.itu.int/rec/R-REC-P.526-10-200702-S. Accessed: Dec. 13, 2026.
