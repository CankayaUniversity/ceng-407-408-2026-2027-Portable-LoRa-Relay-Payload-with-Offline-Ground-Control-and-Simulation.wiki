**Project:** Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform  
**Course:** CENG 407 – Çankaya University, Group 17  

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

# Abstract

Communication often fails exactly where it is needed most: in disaster areas, rural regions and field operations where cellular networks, Wi-Fi and the internet are not available or have been damaged. When buildings or terrain block the direct path, even long-range radios lose the link between two teams. This project develops a fully offline communication system that restores such links with a portable LoRa relay payload designed to be carried by a UAV or placed at a reachable high point.

The system has three subsystems. Two field nodes (Node A and Node B) and the relay are built on the same custom 2-layer PCB with an ESP32-WROOM-32 microcontroller and an Ebyte E22-900M22S (SX1262) LoRa module operating at 868 MHz; their firmware provides acknowledged messaging, link-loss detection, priority-based transmission within the 1 % duty-cycle limit, and real-time or store-and-forward relaying. An offline desktop Ground Control Station (C#/.NET) provides an offline map, messaging, link and health monitoring, and calculates where the relay should be placed, using a calibrated log-distance path-loss model, building obstruction, first Fresnel zone clearance and ITU-R P.526 knife-edge diffraction. A 6-DOF Hardware-in-the-Loop simulation flies a virtual UAV over a 3D model of the campus while the real radios exchange packets on the bench through a channel-emulation layer, so that the aerial relay scenario can be tested safely without a physical flight.

This report covers the CENG 407 work: the literature and technology review, the system requirements, the system architecture with its hardware block diagrams, communication interfaces and control flow, and the project plan for both semesters. Implementation, testing against the KPIs (PDR ≥ 90 % in non-line-of-sight tests, RF model error RMSE ≤ 8 dB, HIL and field PDR within 10 points) and final evaluation follow in CENG 408.

**Keywords:** LoRa, relay, UAV payload, offline communication, ground control station, RF propagation modelling, Fresnel zone, Hardware-in-the-Loop, 6-DOF simulation

# 1. Introduction

This project focuses on development of Portable LoRa Relay Payload with Offline Ground Control and a 6-DOF HIL Simulation Platform. The primary objective of this project is to build a communication system that works without cellular networks or internet access. The project has three parts: First part is a custom built hardware layer consisting of two LoRa communication nodes (Node A and Node B) and a portable, plug and play relay payload with its own dedicated power integrity regulation. Second part is an offline Ground Control Station written in C# and an embedded store and forward routing protocol written in C++ which will allow for direct peer to peer messaging and telemetry exchange which will automatically generate the optimum 3D coordinate for each node's last known location for using a relay point whenever link drops. Third part is a custom engineered 3D simulation and digital twin application from the ground up which talks directly to physical LoRa transreceivers via a Hardware in the Loop (HIL) architecture.  

Natural disasters are becoming more frequent and more dangerous as climate change continues unabated \[1\]. There is a need to manage the fallout from these disasters by creating network communication infrastructure that is both inexpensive and reliable. Wireless communication is a very powerful option for building this kind of infrastructure, but networks from big telecommunication companies or government projects come with problems. It can go down in earthquakes, it costs a lot to set up, and also maintenance is not cheap either.  

Other than disaster relief and emergency response, the defense industry also needs reliable communication that does not need existing infrastructure. It is important for tactical field operations, especially in places where call service is unavailable or where it has been shut down, like because of mountains or conflict zones. Connection of field units makes command and control possible. That is where a portable LoRa relay payload is so important. LoRa uses Chirp Spread Spectrum (CSS) modulation, so it can punch through interference and keep running even on very low power. When this is placed in vehicles it gives teams a way around obstacles, hills, buildings whatever thing tries to block the signal. If units lose line of sight , those vehicles can go to the position where they get a link and reestablish the link. So, there is no need for fixed base stations or internet access.

Having the right physical communication hardware is very important, but so is a safe way to plan, test and validate your operations. Flying real UAVs in city disaster zones or military situations gets expensive fast and it is risky. For this reason, no physical UAV is flown in this project. For this part we are building a simulation platform. It models flight dynamics with six-degree-of-freedom Newton-Euler physics. It also simulates 3D ray-cast RF signal loss, visualized with C# and Helix Toolkit. Connected to the physical LoRa hardware in a hardware-in-the-loop setup, it gives us a solid testbed to check out LoRa hardware and a useful tool for planning where the right place for relays on missions is.

# 2. Literature and Technology Review

## 2.1 Related Works

When regular cell networks like GSM or LTE go down during a disaster or if you are in a conflict zone. In those cases, emergency teams and soldiers usually turn to MANETs or satellite links. Those can give good bandwidth values. But this option is expensive, bulky and consumes too much power. For small teams that need to run on batteries, that is not practical.  
LPWAN technology, especially LoRa, is a very reasonable option. LoRa allows sending data over long distances, does not consume too much power, and uses unlicensed sub-GHz bands \[2\]. It is simple and efficient for sending messages and data with low power.  

Several studies have searched using LoRa for off grid emergency situations. For example, Smartphones communicate with LoRa transceivers via Bluetooth Low Energy, and broadcast emergency requests via multi-hop LoRa links, without needing cellular network or Internet in LOCATE project. This was evaluated with both field experiments and OMNeT++ simulations \[3\]. But, most LoRa setups use the LoRaWAN model. That means fixed gateways and a stable internet connection to a central server \[4\]. In places hit by disaster or on tactical missions where infrastructure is not working properly at that time, or is not available these gateway based systems fall apart fast. Because of these reasons, it is more reliable to use transmission systems that do not need any external infrastructure, and uses peer to peer connections and store and forward method relays. There are already gateway-less LoRa mesh messaging ESP32/SX126x based open-source community projects like Meshtastic \[5\] available, including a store and forward module. Therefore, peer-to-peer relaying that does not require a gateway is not the innovation of this project. The innovative part is determining where the relay should be placed and validating this decision using a calibrated RF model and actual hardware.  

When buildings or mountains block the line of sight, researchers proposed using UAVs to bridge those broken LoRa connections on the ground \[6\]. But actually testing UAV assisted networks out in the real world is not so simple. Drones may crash, those drones are expensive , there are lots of airspace rules that prevent flying drones without permissions. As a result, much earlier research either sticks to small, static tests on the ground or uses 2D simulators like NS-3 or OMNeT++.  

In recent years, there has been a growing focus on Cyber Physical Systems (CPS) and Digital Twins to help move testing from simulations to real , high risk field flights \[7\]. For developing Hardware in the Loop environments for UAVs, open source flight stacks such as ArduPilot SITL and Mission Planner \[8\] are widely used in UAV design. These tools are highly mature and reliable for standard UAV navigation but they were not designed to work with LoRa relay positioning systems or triggers for RF link loss. Recent research has begun to explore the use of radio propagation models inside of UAV digital twins to calculate wireless coverage areas \[9\].  

Just using free space path loss equations is not enough when the purpose is to predict RF signal drop in blocked 3D environments. Ray-tracing and obstacle aware models are used for estimating shadowing and signal loss, especially in urban places \[10\]. A common practical alternative is the log-distance path loss model with log-normal shadowing, whose parameters are fitted to field measurements \[11\]; with the ray-box intersection test, objects along each ray can be detected \[12\]. Since a radio link needs more than a clear geometric line, the clearance of the first Fresnel zone is also checked, and the loss caused by a blocking roof edge or hill is estimated with the knife-edge diffraction model \[11\]; when several obstacles lie in a row, their losses are combined with the Deygout method \[13\]. But, mixing full 3D raycast RF modeling with a custom six degree of freedom (6-DOF) flight simulator and physical Lora hardware is largely unexplored in existing literature.  

This project has a portable LoRa relay payload that is plug and play on UAVs or ground vehicles with no existing infrastructure needed. It comes with a store and forward routing protocol, so whenever one of the nodes loses direct connection to other node, offline C# Ground Control Station jumps in. It uses the last known locations and runs a 3D relay positioning algorithm, combining log-distance path loss with ray cast obstacle detection. It is not based on an autopilot software or game engine. All is performed on a customised HIL (hardware in the loop) digital twin, which uses the link conditions calculated by the simulator and uses that to the actual LoRa firmware, meaning that the link conditions that are actually received by the physical routing code are determined by the link conditions that are calculated by the simulator.

## 2.2 Hardware Platform

The hardware layer does more than just combine standard RF and microcontroller parts, it includes a custom, portable PCB payload. This board takes the inconsistent voltage from Li-ion batteries and turns it into a stable 3.3V power supply, all at the same time protecting RF circuits from electromagnetic interference. The whole setup is plug and play, lightweight, and built to fit UAV payload standards and offers power compatibility for use. To make sure that it meets all requirements about reliable communication and stable power delivery, every component chosen carefully and shaped the PCB architecture so that it meets industry standards:

### 2.2.1 PCB and Power Integrity Architecture

The hardware uses a custom two layer PCB. When it is mounted inside a UAV or any vehicle, battery voltage tends to jump around. For keeping things solid, electromagnetic shielding is important: wide ground pours and lots of via stitching hold everything together. Switching noise from the buck converter does not creep in by carefully routing power traces, keeping current loops tight, and steering clear of sensitive lines near switching nodes or the LDO side. This way, noisy stuff stays away from the clean 3.3V line. On two layer boards, running broad ground pours and plenty of vias around the RF section helps keep the ground plane together. This stops digital jitters or clock noise from leaking into the LoRa module. Decoupling capacitors , sit right next to the power pins, soaking up fast power spikes before they can mess with signals. All of this keeps voltage steady and protects radio sensitivity, so that packet loss caused by supply noise is minimized.

### 2.2.2 Communication Unit (ESP32-WROOM & Ebyte SX1262)

In data processing ESP32-WROOM microcontroller is selected \[14\], the C++ based store and forward routing protocol, and communication with the centralized ground control station. At the RF communication layer, the Ebyte SX1262 LoRa transceiver module operating in the 868 MHz ISM frequency band was chosen. The SX1262 was preferred over older models because of its lower power consumption, more stable TX output power, and integrated antenna impedance matching network, which saves board space by removing the need for extra tuning parts, improves receive sensitivity for weak signals, reduces packet loss while the relay is moving, and helps maintain a stable link over long distances and behind obstacles where direct line of sight is lost \[15\]. The SPI version of the module (E22-900M22S) is used; its RF switch is controlled through the RXEN and TXEN pins, and its 32 MHz TCXO is supplied from the DIO3 pin of the SX1262 \[16\].

### 2.2.3 Power Management Unit (TPS54302 Buck & TPS7A4700 LDO)

LoRa modules draw high current during transmission. Connecting the 2S 18650 Li-ion pack (7.4 V nominal, 6.0 V – 8.4 V) directly to the RF module can result in electromagnetic interference and packet loss. For this reason, a two stage voltage regulation architecture is implemented. In the first stage, an efficient TPS54302 synchronous buck converter from Texas Instruments \[17\] steps down the battery voltage to an intermediate 3.8 V – 4.0 V rail, which leaves enough headroom for the dropout of the LDO. In the second stage, an ultra low noise TPS7A4700 low-dropout regulator (LDO) \[18\] provides a clean, low ripple, stable 3.3V rail to the RF transceiver. In this design, voltage ripple is targeted to remain below 50 mV, which stops the voltage from dropping when the radio sends data, prevents the board from restarting by mistake, and keeps electrical noise from drowning out weak signals received from far away. For safety, the pack includes a BMS protection board and is charged with a balance charger, and the board input has a fuse and reverse-polarity protection.

## 2.3 Design Alternatives

During the design phase, we think that several hardware and software alternatives for our project:

- **Communication Alternatives:** We think of Wi-Fi Mesh or cellular LTE/5G PicoCell architectures for disaster fields, but those architectures propose too much power and also their hardware is too heavy for a small UAV, so we chose LoRa. LoRa component module is more than appropriate for sending data and messages, because its CSS modulation is resistant to interference and uses very little power. We did not want to depend on a fixed LoRaWAN gateway, so we considered our own (P2P) Store-and-Forward routing protocol. In the 868.0–868.6 MHz band, transmissions are limited to 25 mW e.r.p. and a 1% duty cycle \[19\], and the time on air grows quickly with the spreading factor \[20\], so the protocol is designed for short text and telemetry packets.

- **Simulation and Software Alternatives:** Beginning of the project, we considered using game engine Unity or Unreal Engine to create the HIL. But, we needed more control for the simulation, and we wanted to define engineering parameters such as aerodynamic drag and inertia tensors. Because the built-in physics systems did not have enough control, we decided to develop our physics engine. The engine uses 6 DOF Newton-Euler equations, which are solved with the RK4 method, following the standard multirotor model \[21\]. Visualization is done with Helix Toolkit (WPF).

- **HIL Test Alternatives:** We also considered a conducted RF test bench with the radios powered through step attenuators that can be programmed so as to change the received signal level by physically removing the attenuator. But, programmable attenuators for laboratory use are costly and since the LoRa modules are not enclosed, any leakage in the air on the bench would need an RF shield box for each module. The radio channel simulated, however, is emulated in the firmware, with the packets being dropped according to a packet-success-versus-SNR curve \[22\], which is calibrated from field measurements made with our own equipment.

- **PCB Design Alternatives:** We first considered a single-layer PCB and an LDO-only power stage to decrease production cost. But LDO wastes too much power as heat, so we decided to use a Buck converter. Buck converter affects RF in the 868 MHz band. To reduce this risk, we chose a 2-layer PCB design with dedicated ground pours and followed power and signal integrity guidelines during the layout.

# 3. System Requirements

## 3.1 Introduction

This chapter contains Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform’s functional requirements, non functional requirements, and hardware and interface specifications parts. The primary objective of this project is to provide a reliable wireless communication system for situations such as in disaster zones or during field operations, where base stations or internet connectivity are unavailable.

The system has three main parts, all of those parts work together. First, there is a portable LoRa relay built on a custom two-layer PCB, along with two field nodes (Node A and Node B). All of these units use ESP32-WROOM-32 microcontrollers and Ebyte E22-900M22S (SX1262-based, SPI) LoRa modules. Next part of the project is the offline desktop Ground Control Station, built with C# and .NET. This control station tracks locations on a map, handles messages, and calculates 3D relay positions, all without needing an internet connection. Finally, there is a custom-built, six degrees-of-freedom Hardware-in-the-Loop digital twin and RF ray-casting simulation engine.  

This project does not buy or fly any physical UAV due to campus safety concerns, need for airspace clearance for SHGM, and budget restrictions. In the 6-DOF HIL simulation, aerial relay positioning is checked; in the physical relay payload tests, positioning takes place at ground-reachable positions (ground level, rooftops and upper floor windows, or telescopic mast).

The topology of the network is node A, which is the command node. It is connected over USB/UART to the host PC that runs the C#/.NET GCS. The map view, UDP link to 6-DOF HIL simulation (FR8) and 3D relay coordinate calculation (FR4) are controlled from this PC. The remote field node is called Node B. For two-way text messaging (FR1) it is connected to a second operator laptop that runs a second GCS instance or a simple serial terminal. In the single person field test, Node B can operate independently in beacon mode, automatically transmitting heartbeat, ACK, and telemetry packets. The relay payload is a stand-alone payload located between the two nodes.

Operating modes and GCS roles: Relay is meant as a "plug & play" UAV payload, with the UAV being flown to the optimum point calculated by the GCS, and hovering there to maintain the connection between Node A and Node B in real deployment. The nodes are physically separated in the field mode and the real radio channel is employed. In HIL bench mode (FR8), all units are placed on the same bench, the radio channel is emulated from the simulation and the physical relay logically represents the payload carried by the simulated UAV. Both modes: Same gcs application running on each operator laptop with role setting: command role (Node A) all functions are enabled: relay coordinate calculation (FR4) and simulation link; field-operator role (Node B) only map is enabled, as well as the messaging console and the health panel.

## 3.2 Functional Requirements

### 3.2.1 FR1 – Direct Off-Grid Peer-to-Peer LoRa Communication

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

### 3.2.2 FR2 – Link-Loss Detection and Store-and-Forward Relay Routing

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

### 3.2.3 FR3 – Battery Health and Node Telemetry Monitoring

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

### 3.2.4 FR4 – 3D Relay Coordinate Calculation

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

### 3.2.5 FR5 – Offline Desktop Ground Control Station (GCS) Operations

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

### 3.2.6 FR6 – 6-DOF Flight Dynamics and 3D Visualization Simulation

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

### 3.2.7 FR7 – Deterministic Ray-Cast RF Propagation Modeling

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

### 3.2.8 FR8 – Hardware-in-the-Loop (HIL) Synchronization and Data Logging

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

## 3.3 Non-Functional Requirements

### 3.3.1 Performance Requirements

- The 3D visualization interface needs to display the campus environment, UAV model, and RF link indicators at no less than 30 fps on standard lab workstations.

- The C# Ground Control Station processes serial UART telemetry with asynchronous I/O and a circular ring buffer. Flow control is required, so the buffer does not overflow at heavy bursts of packets.

- The custom 6-DOF physics engine uses Runge-Kutta 4 (RK4) integration with a fixed time step. This keeps calculations stable and results predictable.

- The local UDP bridge between the Ground Control Station and the simulation engine must transfer target coordinates and state updates with under 50 milliseconds of latency.

- ESP32-WROOM-32 embedded Store-and-Forward buffer needs to queue at least 50 packets without running out of memory.

### 3.3.2 Physical, Mechanical Requirements

- The whole system, including field nodes, relay payload, GCS, and simulation platform shall run completely offline. It does not need cellular network or Wi-Fi. The Ethernet cable between the two laptops in HIL bench mode is test instrumentation only and is not part of the communication system.

- The physical LoRa relay unit shall be lightweight and compact, built as a plug and play payload that is ready out of the box. It needs its own housing and must have mounting holes that fit standard UAV frames.

### 3.3.3 Regulatory and Security Requirements

- The RF link uses only the 868 MHz ISM band, which is license-free. In the 868.0 - 868.6 MHz range the limits are 25 mW (+14 dBm) and a 1% duty cycle, about 36 seconds of airtime per hour, and the firmware stays under both. The +22 dBm hardware setting is not used in this sub-band. The firmware monitors airtime usage across a rolling 1 hour window and delays transmissions (including retries and flushes of the relay buffer) that would be in excess of the airtime limit. For example, a 32-byte packet takes about 72 ms at SF7, 247 ms at SF9 and 1.8 s at SF12, which allows about 500, 145 and 19 packets per hour. After the status of the 869.4–869.65 MHz sub-band (500 mW e.r.p., 10% duty cycle in ERC/REC 70-03) is confirmed, it will be considered only as an option for the relay link.

- Nodes accept only packets containing the valid, pre-configured Network ID. Packets with other Network IDs shall be discarded.

### 3.3.4 Interface and Maintainability Requirements

- The simulation does not use game engines, for example Unity or Unreal Engine. All flight and RF equations are implemented in our own codebase, at the same time they can be directly inspected and changed. 3D visualization uses Helix Toolkit (WPF), the same UI framework as the GCS.

- The embedded C++ firmware separates radio control, Store-and-Forward routing, and power monitoring into independent modules. Firmware updates shall be supported over USB without requiring the payload enclosure to be opened.

- Ground Control Station (GCS) and simulation communicate through predefined UDP packets. This interface allows either component to be modified independently without requiring changes to the other.

- Flight and RF logs will be exported in UTF-8 encoded CSV format.

### 3.3.5 Power and Electrical Requirements

- The Carrier PCB is powered by 2S 18650 Li-ion battery. We chose this because the voltage range of the battery is 7.4 V nominal, 6.0 – 8.4 V. TPS54302 accepts 4.5 - 28 V. So the range of battery is appropriate for TPS54302. TPS54302 steps down the voltage to an intermediate 3.8 V–4.0 V rail, and the TPS7A4700 LDO regulates it to a clean 3.3 V.

- The buck converter opens and closes very fast. So small voltage ripples. LDO (TPS7A4700) cleans these waves. When LoRa sends a message, it should stay below 50 mV.

- Voltage can drop while LoRa sends messages with the highest power. If the voltage is too low, ESP32 restarts itself. This is called brownout reset. 3.3 V supply should not drop so much that ESP32 restarts.

- The 2S pack will be equipped with a BMS/protection board (over-charge, over-discharge, over-current and short-circuit protection) and must only be charged using a balance charger. PCB input should have a fuse and reverse polarity protection.

- The TPS7A4700 is packaged in a 5 mm × 5 mm VQFN-20 package with the thermal pad being soldered to the PCB, so the board is not intended to be hand soldered, but is best assembled using a stencil and reflow or a PCB assembly service.

### 3.3.6 Electromagnetic Compatibility (EMC) Requirements

- Because the buck converter opens and closes very fast, it spreads EMI. This degrades LoRa receiver sensitivity . The reason for this is EMI. To reduce this EMI, PCB uses ground pour (covering empty areas with ground copper), via stitching (connecting ground areas at the layers with little holes) and routing power lines away from sensitive lines.

- Buck converter makes EMI. This EMI should not affect the Ebyte SX1262 LoRa module working at 868 MHz. Receiver sensitivity should not get worse.

- The PCB is intended to be mounted on a UAV or UGV, where motors, ESCs and flight controllers also produce EMI. Since no physical UAV is used in this project, this requirement is addressed only at design level (layout and space for an optional shield can) and is not verified by test.

### 3.3.7 Reliability Requirements

- The physical LoRa relay link shall provide at least 90% packet delivery ratio (PDR) at blind spot scenarios, where the direct communication between Node A and Node B is interrupted. Blind spots are created on campus with buildings between the nodes; where the direct link still works, reduced transmit power and SF7 are used so that it fails in a controlled way.

- The RF propagation model at digital twin shall predict RSSI values with an RMSE of at most 8 dB against a separate validation subset of the field measurements gathered on the university campus.

- For a ground-reachable relay position, the PDR predicted in HIL bench mode shall differ from the PDR measured in the field at the same position by no more than 10 percentage points.

- The embedded store and forward protocol shall detect the corrupted packets and delete through CRC controls, store queued messages if a forwarding attempt fails and prevent forwarding loops with using unique message IDs.

- The embedded system software shall include a Watchdog timer to automatically restart the microcontroller if the execution hangs.

- The Ground Control Station shall display clear and understandable warning messages when the serial port connection is interrupted, a node times out, battery voltage drops below the threshold (6.4 V) or invalid coordinate values are received.

## 3.4 Hardware and Interface Specifications

Table 1 summarizes the core hardware components, RF transceivers, and physical communication interfaces.

**Table 1. Hardware and Interface Specifications**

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

# 4. System Architecture

## 4.1 Introduction

### 4.1.1 Purpose

This chapter describes the system architecture of the Portable LoRa Relay Payload with Offline Ground Control and 6-DOF HIL Simulation Platform. It describes the implementation of the functional requirements FR1-FR8 and the non-functional requirements identified in the System Requirements document, via hardware blocks, communication interfaces, software modules and control flows. This is the initial version of the architecture developed during the CENG 407 course and will be updated in CENG 408 as the schematic, firmware and field data develop.

### 4.1.2 Scope and Operating Context

The system is composed of three subsystems: (1) the portable LoRa relay payload and two field nodes (Node A and Node B), which are all built on the same custom 2-layer PCB with an ESP32-WROOM-32 microcontroller and an Ebyte E22-900M22S (SX1262) LoRa module; (2) the offline desktop Ground Control Station (GCS), written in C#/.NET; and (3) the 6-DOF Hardware-in-the-Loop (HIL) digital twin and RF simulation platform. No component requires a cellular network, Wi-Fi, the internet or a LoRaWAN gateway.

The relay has been designed as a plug-and-play UAV payload: during a real deployment, the UAV will be deployed to the optimal point that the GCS has calculated, and hover there to maintain the connection between Node A and Node B. This project does not have any physical UAV. The aerial part is simulated and the system is operated in 2 modes: Field mode where the units are separated and the real radio channel is used and HIL bench mode, where the units are on the same bench and the simulated radio channel is emulated in the firmware.

### 4.1.3 Abbreviations

**Table 2. Abbreviations used in this chapter**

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

## 4.2 System Overview

### 4.2.1 Architectural Overview

The system is shown in the field in Figure 1. Node A is the command node (connected via USB-UART to Laptop A, which runs the GCS in the command role together with the simulation). Node B is the remote field node and is connected to Laptop B, which runs the same GCS application in the field-operator role (in single-person tests Node B can act as an independent beacon). When the direct A–B link is blocked, the relay payload forwards the traffic between the two nodes.

![Figure 1](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure1.png?raw=true)

**Figure 1. System architecture in field mode**

### 4.2.2 Subsystems

**Table 3. Subsystems and responsibilities**

| **Subsystem**                | **Runs on**                                                              | **Main responsibilities**                                                                                                                          | **FRs**       |
|------------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| Field nodes (Node A, Node B) | Custom PCB: ESP32-WROOM-32 + E22-900M22S                                 | P2P messaging and telemetry, ACK/retry, link-loss detection, battery and airtime monitoring, UART link to the GCS                                  | FR1–FR3       |
| Relay payload                | Same custom PCB, UAV-mountable                                           | Mode (a) real-time relaying and Mode (b) data-mule store-and-forward with a FIFO of at least 50 packets, duplicate suppression, duty-cycle control | FR2, FR3      |
| Ground Control Station       | Laptop A (command role), Laptop B (field-operator role); C#/.NET 8/9 WPF | Async UART I/O, offline map, messaging console, health panel, relay coordinate calculation, UDP bridge to the simulation, CSV logging              | FR4, FR5, FR8 |
| 6-DOF HIL simulation         | Laptop A; C#/.NET, Helix Toolkit                                         | 6-DOF flight dynamics (RK4 + PID), ray-cast RF model, link table generation, 3D view, CSV logging                                                  | FR6–FR8       |

### 4.2.3 Operating Modes and Deployment

The same hardware, firmware and GCS application is used in both modes, but the radio channel is different. They are compared in table 3 and the HIL bench setup is shown in figure 2. Also, during HIL bench mode, Laptop A sends the link table to the relay via the USB link, and sends the link table to Laptop B via a local Ethernet cable. This cable is test instrumentation only: the link table is sent over this cable and the clock synchronisation for the logs is also sent over this cable, but never user messages themselves, which always go over LoRa.

**Table 4. Comparison of the operating modes**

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

## 4.3 Hardware Architecture

### 4.3.1 Common Unit Hardware

The same custom two-layer PCB is used for Node A, Node B and the relay payload, resulting in minimal design, assembly and testing overhead. Its block diagram is given in figure 3. The firmware runs on the ESP32-WROOM-32 \[14\], which controls the E22-900M22S module \[16\]; this module includes the SX1262 transceiver \[15\], a 32 MHz TCXO and an RF switch. The voltage of the battery is measured using a resistor divider at the ADC1 input. CP2102/CH340 bridge is used for USB-UART connection with the GCS and for firmware flasher. The field nodes contain a UART2 GNSS module that provides the position, which the GCS must have for relay calculation; the GNSS footprint on the relay is optional. The relay version includes mounting holes for standard UAV/UGV frames.

![Figure 3](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure3.png?raw=true)

**Figure 3. Hardware block diagram of a unit (Node A, Node B or relay)**

### 4.3.2 Power Architecture

The two stage power path are shown in figure 4. A BMS board protects the 2S 18650 pack against over-charge, over-discharge, over-current and short circuit, and the PCB input has a fuse and reverse-polarity protection. The TI TPS54302 synchronous buck converter \[17\] is used to efficiently reduce the 6.0–8.4 V battery voltage to an intermediate 3.8–4.0 V rail; it does not go directly to 3.3 V, so that the LDO has dropout headroom. A clean 3.3 V rail is then provided for all loads by the TI TPS7A4700 low noise, high PSRR LDO \[18\]. The goal is to get the ripple below 50mV at the TX peak and the absence of brownout reset. The TPS7A4700 is packaged in a 5 mm × 5 mm VQFN (thermal pad) package and is assembled on the board using a stencil and reflow soldering process or a PCB assembly service.

![Figure 4](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure4.png?raw=true)

**Figure 4. Power tree of a unit**

### 4.3.3 MCU–Transceiver and Peripheral Interface

The signals between the ESP32 and other devices are listed in Table 5. The GPIO numbers are initial assignments and will be finalized during the schematic review in CENG 408 (where possible an ADC1 pin is used as the battery sense, which is an input only pin). For the E22-900M22S, TXEN is controlled by the DIO2 pin of the SX1262, RXEN is controlled by an ESP32 GPIO, and DIO3 supplies the TCXO; both settings must be configured in the RadioLib driver.

**Table 5. Initial signal assignment of the ESP32-WROOM-32**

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

### 4.3.4 PCB Design Considerations

- This is a 2-layer design created in Altium Designer with a continuous ground pour on the bottom layer and via stitching around the board edges and RF section.

- The switching node and inductor are located away from the E22 module and the antenna connector, while the short loop with high di/dt is around the buck converter.

- The 50 Ω RF trace to the SMA/u.FL connector is short and is located at the board edge; the ESP32 antenna area is kept clear of copper as required for the module.

- The mounting holes and connector configuration is designed to allow the same board to attach to standard UAV (and UGV) frames.

## 4.4 Communication Interfaces

### 4.4.1 Interface Overview

Table 6 summarizes all communication interfaces of the system. IF-1 to IF-3 are inside or between the radio units, IF-4 to IF-6 connect the PC software, and IF-7 is the data output used for the evaluation.

**Table 6. Communication interfaces**

| **ID** | **Interface**        | **Endpoints**               | **Parameters**                                                                                | **Data carried**                                        |
|--------|----------------------|-----------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------|
| IF-1   | SPI + control lines  | ESP32 ↔ SX1262              | SPI mode 0, BUSY, DIO1 IRQ, NRESET, RXEN                                                      | Radio commands, TX/RX buffers, status                   |
| IF-2   | USB-UART (host link) | Node / relay ↔ GCS          | 115200 bps, 8N1, framed binary protocol (Section 4.4.3)                                       | Messages, telemetry, alerts, configuration, link table  |
| IF-3   | LoRa air interface   | Node A ↔ relay ↔ Node B     | 868.1 MHz, BW 125 kHz, CR 4/5, SF9 default (SF7 in blind-spot tests), +14 dBm, 1 % duty cycle | Frames of Section 4.4.2                                 |
| IF-4   | Local UDP            | GCS ↔ simulation (Laptop A) | localhost, latency \< 50 ms                                                                   | Relay target, UAV state, link table, scenario commands  |
| IF-5   | Ethernet (HIL only)  | Laptop A → Laptop B         | Local cable, UDP, about 5 Hz                                                                  | Link table, clock synchronisation                       |
| IF-6   | GNSS UART            | GNSS module → ESP32         | UART2, 9600 bps, NMEA                                                                         | Position and time of the field nodes                    |
| IF-7   | CSV log files        | GCS and simulation → disk   | UTF-8, timestamped                                                                            | Telemetry, RSSI/PDR, simulated RF metrics, flight state |

### 4.4.2 LoRa Frame Format

All LoRa traffic is done in one small-sized frame format (Table 7). A typical text or telemetry frame is about 32 bytes, the header is 10 bytes, and thus on air a typical frame takes about 247ms at SF9, and a 10-byte ACK or heartbeat about 144ms \[20\]. The SX1262 hardware CRC is also enabled, in addition to the CRC-16 of the frame. Any frame whose Network ID does not match the network’s own ID is discarded, and the (source ID, message ID) pair is used to prevent routing loops and duplicate frames.

**Table 7. LoRa frame format**

| **Field**      | **Size (bytes)** | **Description**                                                          |
|----------------|------------------|--------------------------------------------------------------------------|
| Network ID     | 1                | Identifies the project network; other networks are filtered out          |
| Destination ID | 1                | Final destination node (Node A, Node B or broadcast)                     |
| Source ID      | 1                | Originating node                                                         |
| Type           | 1                | ALERT, DATA, TELEMETRY, HEARTBEAT, ACK or DELIVERY (Table 8)             |
| Message ID     | 2                | Per-source sequence number; used for ACKs, duplicate suppression and PDR |
| Flags          | 1                | Priority class (Table 9), ACK-required bit, relayed bit, hop count       |
| Length         | 1                | Payload length                                                           |
| Payload        | 0–22 (typ.)      | Text fragment or telemetry fields                                        |
| CRC-16         | 2                | Integrity check over header and payload                                  |

**Table 8. LoRa packet types**

| **Type**  | **Sent by**          | **ACK** | **Purpose**                                                                                                 |
|-----------|----------------------|---------|-------------------------------------------------------------------------------------------------------------|
| ALERT     | All units            | Yes     | Emergency message from an operator, or automatic low-battery alert (below 6.4 V)                            |
| DATA      | Node A, Node B       | Yes     | Operator text (chat) message                                                                                |
| TELEMETRY | All units            | No      | Periodic GNSS position, battery voltage, buffer and airtime usage; a lost frame is replaced by the next one |
| HEARTBEAT | All units            | No      | Presence and link-quality probe; triggers the relay buffer flush                                            |
| ACK       | Receiver of each hop | —       | Hop-by-hop acknowledgement of ALERT and DATA frames; up to three retries if missing                         |
| DELIVERY  | Final destination    | —       | End-to-end delivery confirmation of ALERT and DATA frames, reported to the GCS                              |

The protocol is influenced by the duty-cycle limit. In the 868.0–868.6 MHz sub-band each unit may transmit about 36 s per hour \[19\]. With the default SF9 profile, a 60 s heartbeat uses approximately 8.6 s/h, leaving about 70 message–ACK exchanges per hour for each unit. The firmware consequently monitors the airtime used over a sliding 60-minute window, and postpones any transmission, such as a buffer flush or retries, that would otherwise exceed the limit.

There are two rules to determine the use of this restricted airtime. First, an ALERT or DATA frame is the only one which needs an ACK. Those frames that do not require an ACK are sent periodically without an ACK (TELEMETRY and HEARTBEAT frames are such frames), since a lost position report is followed by the next one later; the ACK budget is reserved for the frames that may not be lost. Second, deferred frames wait in a priority queue (Table 9), and a small part of the hourly budget (about 10 %) is reserved for ALERT, ACK and DELIVERY frames, so that routine telemetry can never use up the airtime needed for an emergency message.

**Table 9. Transmission priority and acknowledgement policy**

| **Priority** | **Frame types**                | **ACK / retries** | **Behaviour when the airtime budget is low**                       |
|--------------|--------------------------------|-------------------|--------------------------------------------------------------------|
| 0 (control)  | ACK, DELIVERY                  | —                 | Sent immediately; may use the reserved budget                      |
| 1 (critical) | ALERT (emergency, low battery) | Yes / up to 3     | Sent first; may use the reserved budget                            |
| 2 (normal)   | DATA (chat)                    | Yes / up to 3     | Sent after critical frames; deferred when only the reserve is left |
| 3 (routine)  | TELEMETRY, HEARTBEAT           | No / none         | Sent last; the period is stretched or a cycle is skipped           |

### 4.4.3 Host Serial Protocol (UART)

The GCS and a unit exchange binary messages over IF-2. Each frame starts with a start byte (0xAA), followed by a type byte, a length byte, the payload and a CRC-16. The GCS reads in asynchronously to a circular ring buffer, and re-synchronizes on the start byte if a frame is corrupted. The list of message types is given in Table 10.

**Table 10. Host serial message types**

| **Message**    | **Direction**         | **Content**                                                                         |
|----------------|-----------------------|-------------------------------------------------------------------------------------|
| TX_REQUEST     | GCS → unit            | Destination and text to send                                                        |
| RX_INDICATION  | Unit → GCS            | Received message with source, message ID, RSSI and SNR                              |
| TELEMETRY      | Unit → GCS            | Own and received telemetry fields                                                   |
| STATUS / ALERT | Unit → GCS            | Delivery status, link state (Table 14), low-battery alert, buffer and airtime state |
| LINK_TABLE     | GCS → unit (HIL only) | Simulated RSSI, SNR and success probability of the three links                      |
| CONFIG         | GCS → unit            | Node ID, Network ID, LoRa profile, field/HIL mode                                   |

### 4.4.4 GCS–Simulation and Laptop A–Laptop B Messages

Compact binary UDP datagrams with common header (message type, sequence number, timestamp) are used in IF-4 and IF-5. The sequence number is used to drop the late/duplicate datagram at the receiver side and the timestamp is used for calculating GCS–simulation latency (below 50ms is targeted).

**Table 11. UDP message types**

| **Message**  | **Direction**                         | **Content**                                                      |
|--------------|---------------------------------------|------------------------------------------------------------------|
| RELAY_TARGET | GCS → simulation                      | Target relay position (local ENU and lat/lon/alt), degraded flag |
| SCENARIO_CMD | GCS → simulation                      | Start full flight, start at target, pause, reset                 |
| UAV_STATE    | Simulation → GCS                      | Position, attitude, velocity, hover status, time to target       |
| LINK_TABLE   | Simulation → GCS; Laptop A → Laptop B | RSSI, SNR and success probability for A–B, A–R, R–B              |
| TIME_SYNC    | Laptop A → Laptop B                   | Reference timestamp for aligning the CSV logs                    |

## 4.5 Software Architecture

### 4.5.1 Embedded Firmware

The firmware is written in C++ using PlatformIO on the ESP32 Arduino core, with RadioLib for the SX1262. It is organized in layers (Figure 5) and, in field mode, the routing code is the same as in HIL bench mode; the channel-emulation layer is added between the radio driver and the link layer, only in HIL bench mode.

![Figure 5](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure5.png?raw=true)

**Figure 5. Layered firmware architecture**

The layers are executed as FreeRTOS tasks, which communicate using queues:

- **Radio task:** started by the DIO1 interrupt; reads received frames, starts transmissions and reports TX-done events.

- **Routing task:** Implements the link-layer checks, ACK/retry logic, link monitoring and the relay FIFO (Section 4.6.2).

- **Host task:** parses and sends UART frames to and from the GCS.

- **Telemetry task:** samples the battery ADC, GNSS state and buffer state at a fixed time period and triggers low battery alert below 6.4 V.

- **Watchdog:** the hardware watchdog restarts the unit if any task stops responding.

### 4.5.2 Ground Control Station

The GCS is a C#/.NET WPF application with three layers (Figure 6). The I/O layer reads the serial port asynchronously and writes to a circular ring buffer, so the UI is never blocked. The logic of the application is defined in the service layer, and the presentation layer displays the offline map (GMap.NET with cached tiles), the messaging console, the link and health panel, and the relay planner view. The role setting enables all functions in the command role, and only the map, messaging and health panel in the field-operator role.

![Figure 6](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure6.png?raw=true)

**Figure 6. GCS software architecture**

### 4.5.3 6-DOF HIL Simulation

The simulation is a C#/.NET application written without a game engine (Figure 7). A scenario manager runs the physics in real time (1×) with a fixed time step. The target position is converted to attitude command by a cascaded PID controller and under wind and drag, the 6-DOF rigid-body model is integrated with RK4 \[21\]. The RF model detects the obstructions caused by buildings with the ray-box (slab) intersection test \[12\] against OSM buildings and SRTM terrain. Since a radio link needs more than a clear geometric line, the model also checks the first Fresnel zone and adds the diffraction loss of the obstacles (see below). The received power is calculated by a calibrated log-distance path-loss model with log-normal shadowing \[11\] and the gain of the relay antenna is scaled to the simulated attitude. The link table is sent to the GCS at ~5 Hz, and the 3D view (Helix Toolkit) is rendered at 30 FPS or more.

![Figure 7](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure7.png?raw=true)

**Figure 7. Simulation architecture**

Fresnel clearance and diffraction loss. The first Fresnel zone is wide at 868 MHz, at the middle of a 500 m link the radius of the first Fresnel zone is approximately 6.6 m, for a 1 km link it is approximately 9.3 m. The RF model samples points along each link (every 2 m) and, at each point, compares the height of the highest building roof or terrain with the line between two antennas; walls of the buildings next to the link reaching into the first Fresnel zone are included as well. At the most critical point it calculates the diffraction parameter: v = h·√(2/λ·(1/d₁ + 1/d₂)), where h is the height of the obstacle above the line (when the obstacle is below the line, h will become negative), d₁ and d₂ are the distances to the two ends, and λ is the wavelength. The excess loss is obtained from the knife-edge approximation of ITU-R P.526 \[23\]: J(v) = 6.9 + 20·log₁₀(√((v − 0.1)² + 1) + v − 0.1) dB for v \> −0.78, and 0 dB otherwise. There is no additional parameter to be calibrated: the loss is determined by the geometry (Table 12).

**Table 12. Excess loss for typical clearance cases (single knife edge)**

| **Situation**                                      | **v**   | **Excess loss** |
|----------------------------------------------------|---------|-----------------|
| First Fresnel zone at least 60 % clear (clean LOS) | ≤ −0.85 | 0 dB            |
| Only 35 % of the first Fresnel zone clear          | −0.5    | about 2 dB      |
| Roof edge exactly on the line (grazing)            | 0       | about 6 dB      |
| Line blocked; v = 1                                | 1       | about 14 dB     |
| Line deeply blocked; v = 2                         | 2       | about 19 dB     |

If there are multiple separate obstacles in a row, e.g. a building and a hill, the Deygout method \[13\] is applied, limited to three edges: the dominant obstacle p divides the path into two sub-paths, and the most critical obstacle on each sub-path (t and r) is also taken into account. The total loss is L = J(vₚ) + T·(J(vₜ) + J(vᵣ)), with T = 1 − exp(−J(vₚ)/6). The weighting factor T is obtained from the limited Deygout construction of previous versions of ITU-R P.526 \[24\] and the correction term C = 10 + 0.04·D for earlier constructions in ITU-R P.526, which was based on long terrain path constructions, is not applied. With a single obstacle the result equals the single knife-edge loss. If the line passes through a building, the signal can either pass through the building or diffract over the roof edge; the smaller of the two losses (plus the diffraction loss of any hill on the path) is used, so that the same building is not counted twice. Reflections are not modelled – indicated as a limitation.

Link margin (Table 13) is used to colour the link lines in the 3D view. The link margin is the simulated RSSI minus the receiver sensitivity at the active spreading factor; at SF9 this sensitivity is approximately −129.5 dBm. The GCS uses the same thresholds: a margin below 10 dB marks a weak link and triggers the relay (Section 4.6.3), and a margin of 15 dB or more allows the UAV to return.

**Table 13. Link line colours and thresholds**

| **Colour** | **Link margin** | **RSSI at SF9**      | **Meaning**                    |
|------------|-----------------|----------------------|--------------------------------|
| Green      | ≥ 10 dB         | ≥ −119.5 dBm         | Good                           |
| Yellow     | 0 – 10 dB       | −129.5 to −119.5 dBm | Weak; relay launch below 10 dB |
| Red        | \< 0 dB         | \< −129.5 dBm        | No signal                      |
| Thin line  | —               | —                    | Line of sight blocked          |

## 4.6 Control Flow

### 4.6.1 Message Transmission and Link-Loss Detection

Figure 8 shows how a frame is sent. The frame is built and checked against the airtime budget of its priority class; if the budget is not sufficient, the frame remains in the priority queue. The frames TELEMETRY and HEARTBEAT are finished frames once they have been sent. For ALERT and DATA frames, it waits for the hop ack, and the amount of airtime that it waits for is based on the airtime of the frame at the active spreading factor; a missing ack will result in up to 3 retries. If the retries are unsuccessful or the RSSI of received heartbeat remains below the threshold, the unit reports link loss, alerts the GCS (initiating the relay calculation) and forwards the remainder of the frames via the relay.

![Figure 8](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure8.png?raw=true)

**Figure 8. Message transmission, ACK and link-loss control flow**

The loss of a link is detected from ACKs, that is, in both directions, and not only from received packets. A link might be one-way, due to antenna orientation, local noise, or varying battery levels, for instance, meaning that Node A might still receive the telemetry from Node B, but Node B cannot receive Node A's telemetry. If so, the map continues to refresh, and the chatter information from A is not received. The link monitor then sends a status to the GCS (see Table 14) and the GCS displays the one-way status with its warning message, for instance “Node B is heard, but does not hear us”, which is a very early indicator that a relay is required.

**Table 14. Link states reported by the link monitor**

| **State** | **Condition**                                                                                       | **GCS indication**                                                    |
|-----------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Two-way   | Frames are received from the peer and ACKs for own frames arrive                                    | Green link indicator                                                  |
| One-way   | Frames (e.g., TELEMETRY) are received from the peer, but ACKs for own ALERT/DATA frames are missing | Amber warning: “peer is heard, but does not hear us”; relay suggested |
| Lost      | No frames and no ACKs from the peer within the timeout, or RSSI below the threshold                 | Red indicator, link-loss alert, relay calculation (FR4)               |

### 4.6.2 Relay Forwarding Logic

The relay firmware follows the state machine shown in Figure 9. In LISTEN it filters frames based on the Network ID and the message ID. A valid frame for another node moves it to FORWARD (Mode (a)): the frame is queued and forwarded within milliseconds, and the relay goes back to LISTEN after the next-hop ACK is received. If the destination does not respond after 3 retries, or no heartbeat has been heard from it, the FIFO retains the frame and the relay enters STORE (Mode (b)). If a heartbeat or ACK is received from the destination, FLUSH transmits the frames in the buffer in order, respecting the duty cycle; if the buffer is full, the oldest frame is dropped.

![Figure 9](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure9.png?raw=true)

**Figure 9. Relay forwarding state machine**

### 4.6.3 Relay Position Calculation (FR4)

After a link-loss alert, or when the direct link becomes weak (its link margin stays below 10 dB, averaged over 5 s for 2 s in the simulation or over the last three received packets on the hardware), the GCS in the command role runs the algorithm in Figure 10, so that the relay can be in place before the link is lost. It produces aerial candidates on altitude layers and also checks the points marked by the operator that are reachable from the ground. If at least 60 % of the first Fresnel zone towards both nodes is clear, so that no diffraction loss occurs, and both predicted link margins are 10 dB or more, the candidate is feasible. The lowest-altitude feasible candidate is chosen; if no feasible candidate is found, the candidate with the highest worst-case margin is chosen and marked as degraded. The aerial target is sent to the simulation, and the best ground-reachable point is displayed on the map for physical tests. When the direct link is strong again (margin at or above 15 dB for 20 s in the simulation, or over the last five received packets on the hardware), the UAV goes back to the vehicle of Node A; the gap between the 10 dB and 15 dB thresholds prevents the UAV from launching and returning repeatedly.

![Figure 10](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure10.png?raw=true)

**Figure 10. Relay position calculation flow**

### 4.6.4 HIL Closed Loop

The closed loop of the HIL bench mode is simulated in real-time, so that the timing for firmware timeouts and duty-cycle counter match the simulated time, as shown in Figure 11. The simulation calculates the 3 links for the current virtual relay position and attitude and the GCS sends the link table to all units. The channel-emulation layer either drops or accepts the real packets based on a packet-success-versus-SNR curve determined from field measurements, and replaces the measured RSSI/SNR with the simulated values. The unchanged routing firmware detects the link loss, the GCS calculates the relay position, and as the virtual UAV gets closer to the target, the physical relay begins to deliver packets. Two scenarios are supported: full flight, in which the UAV takes off from the vehicle of Node A when the direct link becomes weak, flies to the relay position and returns to the vehicle when the direct link is strong again, used to measure the link-restore time and the buffering during the flight; and start-at-target, in which the UAV starts hovering at the relay position, used to measure PDR only.

![Figure 11](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Autonomous-Aerial-LoRa-Relay-System-with-Offline-Ground-Control/blob/main/wiki-images/system-architecture/figure11.png?raw=true)

**Figure 11. HIL closed-loop control flow**

### 4.6.5 Start-up Sequence

When powered on each unit will initialize the hardware watchdog, read its configuration (node ID, Network ID, role, LoRa profile, field or HIL mode) from flash, configure the SX1262 (TCXO voltage, RF switch, LoRa profile) and validate the battery voltage. It then advertises itself by a heartbeat and switches to normal operation. The GCS opens the serial port, outputs a CONFIG message if it is different than what it stores, and in the command role it opens the UDP socket to the simulation.

## 4.7 Requirements Traceability

**Table 15. Mapping of functional requirements to architectural elements**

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

## 4.8 Planned Revisions in CENG 408

This architecture will be modified in CENG 408 when it is implemented. (As indicated in the course plan) The following items are expected to change:

- Final GPIO assignment after the schematic review, and evaluation of the ESP32-WROOM-32E, since Espressif no longer recommends the ESP32-WROOM-32 for new designs.

- A measured power budget and ripple values of the 3.3 V rail.

- Final field sizes of the LoRa frame and of the UART and UDP messages after firmware integration.

- Timing parameters (ACK timeout, heartbeat period, link-loss thresholds, link-weak and return thresholds) tuned with field data within the duty-cycle budget.

- Parameters of the RF model and of the packet-success-versus-SNR curve fitted on the campus measurements, and a comparison of the multiple-edge (Deygout) and single knife-edge diffraction results with these measurements.

# 5. Project Plan

## 5.1 Overview

The project runs over two semesters. CENG 407 (Fall 2026) covers the problem definition, literature review, requirements, system architecture and a simulation-based proof of concept: a flying virtual UAV in the 3D campus scene with coloured line-of-sight links, and a GCS user interface prototype that shows the simulated UAV on its map. During the winter break, the firmware and the GCS serial link are tested on ESP32 DevKit + E22 modules, and the PCB is laid out and ordered, so that the boards are ready at the start of CENG 408. CENG 408 (Spring 2027) covers the custom hardware, the full firmware and GCS, the calibrated RF model, the closed HIL loop, the field relay tests and the final evaluation against the KPIs in the SRS.

Planned period: **28.09.2026 – 06.06.2027**. Course deadlines M1–M6 follow the CENG 407 calendar. CENG 408 has three reports in this order: Implementation, Testing and Validation, and Conclusion and Future Work; their dates are tentative until the course calendar is announced. As in the course plan, the hardware implementation is done in CENG 408; first tests on development boards are done during the winter break.

### 5.1.1 Assumptions

- The relay height in the field tests (WP25) is emulated with a mast; no UAV flight is planned. If a flight test is added, a separate work package for UAV registration and flight permission (SHGM) is added before WP25 and started at least two months in advance.
- CENG 408 starts on 15.02.2027. Midterm and final weeks of CENG 408 are added to the Gantt chart when the course calendar is announced; no internal milestone is placed in those weeks.
- WP29–WP33 were added after the first numbering; the existing numbers were kept, so these packages appear out of numerical order.

## 5.2 Team Members and Responsibilities

**Table 16. Team members and responsibilities**

| Team member | Dept. | Main responsibility | Supporting role |
|---|---|---|---|
| Mustafa KÜÇÜK | CENG | Embedded firmware (node and relay), RadioLib, protocol, ICD, HIL channel-emulation layer | 6-DOF simulation and HIL integration, relay firmware |
| Doruk Ege İYİCİ | CENG | Offline Ground Control Station (C#/.NET WPF), relay planner, system testing and release | 6-DOF simulation and HIL, field relay tests |
| Eren CİVİL | CENG | 6-DOF flight simulation, 3D scene, UDP interface, HIL integration, proof-of-concept integration | GCS, RF model, field measurements and relay tests, evaluation |
| Yunus Emre ÖZCAN | CENG | RF propagation model, calibration, evaluation | GCS and relay planner (Fresnel feasibility), 6-DOF simulation and HIL |
| Fırat ŞAHBAZ | EE | Power tree, schematic, PCB layout and ordering, enclosures and field kit | PCB bring-up, field measurements and relay tests |
| Yiğit Alp ÇELİKER | EE | RF front end, antenna, PCB bring-up, field measurements and field relay tests, relay firmware (WP18) | PCB design and layout, firmware backup |

Documents (proposal, literature review, SRS, architecture, reports) are written by all members; each member writes the parts that belong to their own subsystem. Detailed tasks are tracked as GitHub Issues.

In the tables below, the first name in the *Owner(s)* column (in bold) is the lead who is accountable for the work package; the other names support it.

## 5.3 Work Packages

### 5.3.1 CENG 407 (Fall 2026)

**Table 17. Work packages of CENG 407 (Fall 2026)**

| WP | Work package | Owner(s) | Start | End | Deliverable | Status |
|---|---|---|---|---|---|---|
| **WP01** | **Project selection and Project Proposal Form** | All | 28.09.2026 | 18.10.2026 | Proposal Form (v1–v3) | Done |
| **WP02** | **Introduction and Problem Statement** | All | 12.10.2026 | 26.10.2026 | Introduction chapter (M1) | Done |
| **WP03** | **Literature and Technology Review** | All | 26.10.2026 | 15.11.2026 | Literature review chapter (M2) | Done |
| WP03.1 | LoRa physical layer, airtime and ETSI/BTK regulation | Mustafa KÜÇÜK | 26.10.2026 | 08.11.2026 | LoRa and regulation sections | Done |
| WP03.2 | Existing systems and offline GCS tools | Doruk Ege İYİCİ | 26.10.2026 | 08.11.2026 | Comparison of existing systems | Done |
| WP03.3 | Quadrotor 6-DOF dynamics, SITL and HIL | Eren CİVİL | 26.10.2026 | 08.11.2026 | Simulation and HIL sections | Done |
| WP03.4 | RF propagation and UAV relay placement | Yunus Emre ÖZCAN | 26.10.2026 | 08.11.2026 | Propagation and relay sections | Done |
| WP03.5 | Hardware: MCU, LoRa transceiver and power design | Fırat ŞAHBAZ, Yiğit Alp ÇELİKER | 26.10.2026 | 08.11.2026 | Hardware technology section | Done |
| WP03.6 | References and chapter integration | All | 09.11.2026 | 15.11.2026 | Merged chapter with IEEE references | Done |
| **WP04** | **System Requirements (Product Vision and Scope)** | All | 09.11.2026 | 29.11.2026 | SRS: scope, FR/NFR, KPIs (M3) | Done |
| **WP05** | **SRS and Literature Review revisions (HIL loop, Fresnel/diffraction, protocol rules)** | All | 30.11.2026 | 13.12.2026 | SRS and Literature Review final versions | Done |
| **WP06** | **6-DOF simulation core and 3D scene (RK4, PID, Helix Toolkit)** | **Eren CİVİL**, Yunus Emre ÖZCAN, Mustafa KÜÇÜK, Doruk Ege İYİCİ | 02.11.2026 | 22.12.2026 | Flying virtual UAV in 3D campus scene; UAV_STATE sent over UDP | In progress |
| **WP07** | **Hardware design: component selection, power tree, schematic** | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 16.11.2026 | 27.12.2026 | Frozen schematic, pin assignment and BOM | In progress |
| **WP08** | **System Architecture and Design Decisions** | All | 30.11.2026 | 13.12.2026 | System Architecture report (M4) | Done |
| **WP09** | **Project Plan, Gantt chart and Proposal Form v4** | All | 07.12.2026 | 13.12.2026 | Project Plan, updated Proposal Form (M4) | Done |
| **WP29** | **Interface Control Document v0.1 (frame format, host UART protocol, UDP message schema)** | **Mustafa KÜÇÜK**, Doruk Ege İYİCİ, Eren CİVİL, Yunus Emre ÖZCAN | 14.12.2026 | 22.12.2026 | ICD v0.1 used by WP11 (UDP), WP10 and WP32 | Planned |
| **WP11** | **GCS user interface prototype (offline map, chat, link and health panel) with sample data and live UAV position from the simulation (UAV_STATE over UDP)** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN, Eren CİVİL | 14.12.2026 | 22.12.2026 | GCS prototype; the simulated UAV moves on its map | Planned |
| **WP12** | **LOS ray-cast proof of concept (OSM buildings, slab test)** | **Yunus Emre ÖZCAN**, Eren CİVİL | 14.12.2026 | 22.12.2026 | Coloured LOS links in the 3D scene | Planned |
| **WP13** | **Project Report Appendix and Final Report** | All | 14.12.2026 | 25.12.2026 | Project Report Appendix and Final Report (M5); PoC described as of 22.12 | Planned |
| **WP14** | **Proof-of-concept integration, rehearsal and presentation** | **Eren CİVİL**, All | 23.12.2026 | 28.12.2026 | Simulation-based PoC demo: 6-DOF flight, coloured LOS links, GCS prototype showing the UAV (M6) | Planned |

### 5.3.2 Winter break: PCB, procurement and first tests on development boards (14.12.2026 – 14.02.2027)

**Table 18. Work packages of the winter break**

| WP | Work package | Owner(s) | Start | End | Deliverable | Status |
|---|---|---|---|---|---|---|
| **WP15** | **PCB layout, design review, fabrication order and part procurement** | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 14.12.2026 | 14.02.2027 | PCBs and components received | Planned |
| WP15.1 | Order of long-lead parts (LoRa transceiver/modules, TCXO, RF switch, antennas, connectors) and of the ESP32 DevKit + E22 modules for WP10 | **Yiğit Alp ÇELİKER** | 14.12.2026 | 27.12.2026 | Long-lead parts ordered | Planned |
| WP15.2 | PCB layout and DRC | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 28.12.2026 | 10.01.2027 | Gerber, BOM and pick-and-place files | Planned |
| WP15.3 | Design review (with co-supervisor), fabrication order, shipping and customs | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 11.01.2027 | 14.02.2027 | Design review (IM0), order of 5 boards (IM1), boards received | Planned |
| **WP10** | **Firmware proof of concept on dev boards (RadioLib, frame format, ACK)** | **Mustafa KÜÇÜK**, Yiğit Alp ÇELİKER | 04.01.2027 | 07.02.2027 | Two nodes exchange messages via a forwarding unit | Planned |
| **WP32** | **GCS serial link and messaging with the dev boards (async serial, ring buffer, host UART protocol, chat)** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN, Eren CİVİL | 04.01.2027 | 07.02.2027 | GCS sends and shows messages over USB | Planned |

PCB fabrication and shipping take about three to four weeks, and the Spring Festival closure in China (05–13.02.2027) falls in this window, so the order is placed by 13.01.2027. The fabrication house's last order date before the closure is checked when the order is placed. Five boards are ordered and four are assembled, so that one unit is a spare. WP10 and WP32 are planned around the final exams of other courses and can be shifted within the break. If the boards are late, firmware, GCS and HIL work continue on the ESP32 DevKit + E22 modules used in WP10.

### 5.3.3 CENG 408 (Spring 2027, planned)

**Table 19. Work packages of CENG 408 (Spring 2027, planned)**

| WP | Work package | Owner(s) | Start | End | Deliverable | Status |
|---|---|---|---|---|---|---|
| **WP16** | **PCB assembly and bring-up (rails, ripple < 50 mV, TCXO, RF switch)** | **Yiğit Alp ÇELİKER**, Fırat ŞAHBAZ | 15.02.2027 | 07.03.2027 | Three working units (Node A, Node B, relay) and one spare | Planned |
| **WP30** | **Acceptance test plan and KPI traceability (FR/NFR → test → KPI)** | All | 15.02.2027 | 28.02.2027 | Test plan with pass/fail criteria for every KPI | Planned |
| **WP17** | **Firmware protocol stack** | **Mustafa KÜÇÜK**, Yiğit Alp ÇELİKER | 15.02.2027 | 28.03.2027 | Node firmware v1 | Planned |
| WP17.1 | Framing, CRC, ACK/retries, DELIVERY; ICD v1.0 | **Mustafa KÜÇÜK** | 15.02.2027 | 28.02.2027 | Reliable point-to-point link; ICD v1.0 | Planned |
| WP17.2 | Priority queue and duty-cycle budget | **Mustafa KÜÇÜK** | 01.03.2027 | 14.03.2027 | Duty-cycle-compliant transmit scheduler | Planned |
| WP17.3 | Heartbeat, link states and host UART | **Mustafa KÜÇÜK**, Yiğit Alp ÇELİKER (review) | 15.03.2027 | 28.03.2027 | Node firmware v1 | Planned |
| **WP18** | **Relay firmware: Mode (a) forwarding, Mode (b) store-and-forward FIFO** | **Yiğit Alp ÇELİKER**, Mustafa KÜÇÜK | 15.03.2027 | 11.04.2027 | Relay state machine | Planned |
| **WP19** | **GCS full features (roles, cached map, link colours, health panel, alerts)** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN, Eren CİVİL | 15.02.2027 | 28.03.2027 | GCS v1 | Planned |
| **WP20** | **Relay planner (FR4): candidates, Fresnel feasibility, 10/15 dB hysteresis** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN (Fresnel feasibility function), Eren CİVİL | 22.03.2027 | 18.04.2027 | Relay position on map and RELAY_TARGET | Planned |
| **WP21** | **RF model** | **Yunus Emre ÖZCAN**, Eren CİVİL | 15.02.2027 | 28.03.2027 | RF model v1 | Planned |
| WP21.1 | Fresnel clearance, knife-edge, Deygout, SRTM terrain | **Yunus Emre ÖZCAN**, Eren CİVİL | 15.02.2027 | 07.03.2027 | Terrain path-loss model | Planned |
| WP21.2 | Building loss, shadowing, antenna tilt | **Yunus Emre ÖZCAN**, Eren CİVİL | 08.03.2027 | 28.03.2027 | RF model v1 | Planned |
| **WP22** | **Simulation integration and UDP interface (≥ 30 FPS, < 50 ms)** | **Eren CİVİL**, Yunus Emre ÖZCAN, Mustafa KÜÇÜK, Doruk Ege İYİCİ | 15.02.2027 | 04.04.2027 | Simulation v1 with UDP messages | Planned |
| **WP31** | **Enclosures, mast mount and field kit (batteries, mounts, measurement logging set-up)** | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 08.03.2027 | 04.04.2027 | Temporary housings by 14.03; final enclosures and mast mount by 04.04 | Planned |
| **WP23** | **Field measurement campaign and RF model calibration (RMSE ≤ 8 dB, PSR-vs-SNR curve)** | **Yiğit Alp ÇELİKER** (measurements), Yunus Emre ÖZCAN (calibration), Eren CİVİL, Fırat ŞAHBAZ | 15.03.2027 | 11.04.2027 | Calibration and validation datasets | Planned |
| **WP24** | **HIL integration** | **Eren CİVİL**, Mustafa KÜÇÜK, Yunus Emre ÖZCAN, Doruk Ege İYİCİ | 29.03.2027 | 02.05.2027 | Closed HIL loop on two laptops | Planned |
| WP24.1 | Channel-emulation layer and Ethernet link table | **Mustafa KÜÇÜK**, Yunus Emre ÖZCAN | 29.03.2027 | 18.04.2027 | Channel-emulation layer driven by the RF model | Planned |
| WP24.2 | Time synchronisation, scenarios and loop closure | **Eren CİVİL**, Yunus Emre ÖZCAN, Mustafa KÜÇÜK, Doruk Ege İYİCİ | 12.04.2027 | 02.05.2027 | Closed HIL loop and scenario set | Planned |
| **WP25** | **Field relay tests (NLOS blind spots, reachable points, mast, PDR ≥ 90 %)** | **Yiğit Alp ÇELİKER**, Fırat ŞAHBAZ, Doruk Ege İYİCİ, Eren CİVİL | 12.04.2027 | 02.05.2027 | Field test logs | Planned |
| — | **Buffer: field retests and slipped work** | All | 03.05.2027 | 16.05.2027 | — | Planned |
| **WP26** | **Evaluation: HIL vs field PDR (≤ 10 points) and KPI results** | **Yunus Emre ÖZCAN**, Eren CİVİL | 26.04.2027 | 23.05.2027 | Evaluation results | Planned |
| **WP27** | **System testing against the test plan and release** | **Doruk Ege İYİCİ**, All | 03.05.2027 | 30.05.2027 | Tested release v1.0 and user guide | Planned |
| **WP28** | **CENG 408 reports and final presentation** | All | 12.04.2027 | 06.06.2027 | Three CENG 408 reports and final presentation (M10) | Planned |
| WP28.1 | Implementation report (PCB schematics, firmware, integration, 3D designs, assembly process) | All | 12.04.2027 | 02.05.2027 | Implementation report (M7) | Planned |
| WP28.2 | Testing and Validation report (bench tests, simulations, measurement data, performance evaluation) | All | 03.05.2027 | 23.05.2027 | Testing and Validation report (M8) | Planned |
| WP28.3 | Conclusion and Future Work report (deliverables, possible improvements, industrialization) | All | 24.05.2027 | 06.06.2027 | Conclusion and Future Work report (M9) | Planned |
| WP28.4 | Final presentation and demo preparation | All | 31.05.2027 | 06.06.2027 | Final presentation and demo (M10) | Planned |
| **WP33** | **Revision of CENG 407 documents** | All | 15.02.2027 | 06.06.2027 | Revised Project Work Plan, System Architecture and Project Report Appendix | Planned |
| WP33.1 | Revised Project Work Plan and Gantt chart | All | 15.02.2027 | 28.02.2027 | Project Work Plan (revised) | Planned |
| WP33.2 | Revised System Architecture (as implemented) | All | 12.04.2027 | 02.05.2027 | System Architecture (revised) | Planned |
| WP33.3 | Revised Project Report Appendix (program outcomes check form) | All | 24.05.2027 | 06.06.2027 | Project Report Appendix (revised) | Planned |

## 5.4 Milestones

**Table 20. Milestones**

| ID | Milestone | Due date | Status |
|---|---|---|---|
| M1 | Introduction and Problem Statement | 26.10.2026 | Done |
| M2 | Literature and Technology Review | 15.11.2026 | Done |
| M3 | Product Vision and Scope (System Requirements) | 29.11.2026 | Done |
| M4 | Project Plan, System Architecture and Design Decisions, updated Proposal Form | 13.12.2026 | Done |
| M5 | Project Report Appendix and Final Report submission | 25.12.2026 | Planned |
| M6 | Presentation (proof-of-concept demo) | 28.12.2026 | Planned |
| IM0 | Hardware design review passed (internal) | 11.01.2027 | Planned |
| IM1 | PCBs ordered (internal) | 13.01.2027 | Planned |
| IM2 | All three units brought up (internal) | 07.03.2027 | Planned |
| IM3 | RF model calibrated (RMSE ≤ 8 dB) (internal) | 11.04.2027 | Planned |
| IM4 | HIL loop closed (internal) | 02.05.2027 | Planned |
| IM5 | Field relay tests completed, including retests (internal) | 16.05.2027 | Planned |
| IM6 | Release v1.0 (feature freeze) (internal) | 30.05.2027 | Planned |
| M7 | Implementation report | 02.05.2027 (tentative, course calendar) | Planned |
| M8 | Testing and Validation report | 23.05.2027 (tentative, course calendar) | Planned |
| M9 | Conclusion and Future Work report | 06.06.2027 (tentative, course calendar) | Planned |
| M10 | CENG 408 final product and presentation | June 2027 (tentative) | Planned |

## 5.5 Gantt Chart

Each bar is the planned duration of a work package; the names in brackets are the owners, lead first. Red bars are on the critical path (Section 5.6). Sub-packages of WP03 are shown only in the table. Holidays are shown as their own bars.

### 5.5.1 CENG 407 – Fall 2026 (and winter break)

```mermaid
%%{init: {"gantt": {"leftPadding": 170}}}%%
gantt
    title CENG 407 – Fall 2026 (and winter break)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 1week
    weekday monday
    todayMarker off
    section Milestones
    M1 Introduction and Problem Statement :milestone, m1, 2026-10-26, 0d
    M2 Literature and Technology Review :milestone, m2, 2026-11-15, 0d
    M3 Product Vision and Scope :milestone, m3, 2026-11-29, 0d
    M4 Project Plan, Architecture, Proposal v4 :milestone, m4, 2026-12-13, 0d
    M5 Project Report Appendix and Final Report submission :milestone, m5, 2026-12-25, 0d
    M6 Presentation :milestone, m6, 2026-12-28, 0d
    IM0 Hardware design review passed :milestone, im0, 2027-01-11, 0d
    IM1 PCBs ordered :milestone, im1, 2027-01-13, 0d
    section Documentation
    WP01 Project selection and Project Proposal Form (All) :done, wp01, 2026-09-28, 2026-10-19
    WP02 Introduction and Problem Statement (All) :done, wp02, 2026-10-12, 2026-10-27
    WP03 Literature and Technology Review (All) :done, wp03, 2026-10-26, 2026-11-16
    WP04 System Requirements (All) :done, wp04, 2026-11-09, 2026-11-30
    WP05 SRS and Literature Review revisions (All) :done, wp05, 2026-11-30, 2026-12-14
    WP08 System Architecture and Design Decisions (All) :done, wp08, 2026-11-30, 2026-12-14
    WP09 Project Plan, Gantt chart and Proposal Form v4 (All) :done, wp09, 2026-12-07, 2026-12-14
    WP29 Interface Control Document v0.1 (Mustafa, Doruk, Eren, Yunus) :wp29, 2026-12-14, 2026-12-23
    WP13 Project Report Appendix and Final Report (All) :wp13, 2026-12-14, 2026-12-26
    WP14 PoC integration, rehearsal and presentation (Eren, All) :wp14, 2026-12-23, 2026-12-29
    section Simulation and RF
    WP06 6-DOF simulation core and 3D scene (Eren, Yunus, Mustafa, Doruk) :active, wp06, 2026-11-02, 2026-12-23
    WP12 LOS ray-cast proof of concept (Yunus, Eren) :wp12, 2026-12-14, 2026-12-23
    section Hardware
    WP07 Hardware design (Fırat, Yiğit) :active, crit, wp07, 2026-11-16, 2026-12-28
    WP15.1 Long-lead part order (Yiğit) :crit, wp151, 2026-12-14, 2026-12-28
    WP15.2 PCB layout and DRC (Fırat, Yiğit) :crit, wp152, 2026-12-28, 2027-01-11
    WP15.3 Review, order, shipping, customs (Fırat, Yiğit) :crit, wp153, 2027-01-11, 2027-02-15
    section Firmware
    WP10 Firmware PoC on dev boards (Mustafa, Yiğit) :wp10, 2027-01-04, 2027-02-08
    section Ground control
    WP11 GCS UI prototype with live UAV (Doruk, Yunus, Eren) :wp11, 2026-12-14, 2026-12-23
    WP32 GCS serial link and messaging (Doruk, Yunus, Eren) :wp32, 2027-01-04, 2027-02-08
    section Holidays
    Spring Festival closure in China :hol1, 2027-02-05, 2027-02-14
```

### 5.5.2 CENG 408 – Spring 2027 (planned)

```mermaid
%%{init: {"gantt": {"leftPadding": 170}}}%%
gantt
    title CENG 408 – Spring 2027 (planned)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 1week
    weekday monday
    todayMarker off
    section Milestones
    IM2 All three units brought up :milestone, im2, 2027-03-07, 0d
    IM3 RF model calibrated :milestone, im3, 2027-04-11, 0d
    IM4 HIL loop closed :milestone, im4, 2027-05-02, 0d
    IM5 Field relay tests completed :milestone, im5, 2027-05-16, 0d
    IM6 Release v1.0 :milestone, im6, 2027-05-30, 0d
    M7 Implementation report :milestone, m7, 2027-05-02, 0d
    M8 Testing and Validation report :milestone, m8, 2027-05-23, 0d
    M9 Conclusion and Future Work report :milestone, m9, 2027-06-06, 0d
    M10 CENG 408 final :milestone, m10, 2027-06-06, 0d
    section Documentation
    WP30 Acceptance test plan and KPI traceability (All) :wp30, 2027-02-15, 2027-03-01
    WP28.1 Implementation report (All) :wp281, 2027-04-12, 2027-05-03
    WP28.2 Testing and Validation report (All) :crit, wp282, 2027-05-03, 2027-05-24
    WP28.3 Conclusion and Future Work report (All) :crit, wp283, 2027-05-24, 2027-06-07
    WP28.4 Final presentation and demo (All) :wp284, 2027-05-31, 2027-06-07
    WP33.1 Revised Project Work Plan (All) :wp331, 2027-02-15, 2027-03-01
    WP33.2 Revised System Architecture (All) :wp332, 2027-04-12, 2027-05-03
    WP33.3 Revised Project Report Appendix (All) :wp333, 2027-05-24, 2027-06-07
    section Simulation and RF
    WP21.1 RF model – terrain and diffraction (Yunus, Eren) :wp211, 2027-02-15, 2027-03-08
    WP21.2 RF model – buildings, shadowing, tilt (Yunus, Eren) :wp212, 2027-03-08, 2027-03-29
    WP22 Simulation integration and UDP interface (Eren, Yunus, Mustafa, Doruk) :wp22, 2027-02-15, 2027-04-05
    section Hardware
    WP16 PCB assembly and bring-up (Yiğit, Fırat) :crit, wp16, 2027-02-15, 2027-03-08
    WP31 Enclosures, mast mount and field kit (Fırat, Yiğit) :wp31, 2027-03-08, 2027-04-05
    section Firmware
    WP17.1 Framing, CRC, ACK, ICD v1.0 (Mustafa) :wp171, 2027-02-15, 2027-03-01
    WP17.2 Priority queue, duty-cycle budget (Mustafa) :wp172, 2027-03-01, 2027-03-15
    WP17.3 Heartbeat, link states, host UART (Mustafa, Yiğit) :wp173, 2027-03-15, 2027-03-29
    WP18 Relay firmware (Yiğit, Mustafa) :wp18, 2027-03-15, 2027-04-12
    section Ground control
    WP19 GCS full features (Doruk, Yunus, Eren) :wp19, 2027-02-15, 2027-03-29
    WP20 Relay planner (Doruk, Yunus, Eren) :wp20, 2027-03-22, 2027-04-19
    section Integration and testing
    WP23 Field measurements and RF calibration (Yiğit, Yunus, Eren, Fırat) :crit, wp23, 2027-03-15, 2027-04-12
    WP24.1 Channel emulation and link table (Mustafa, Yunus) :crit, wp241, 2027-03-29, 2027-04-19
    WP24.2 Time sync, scenarios, loop closure (Eren, Yunus, Mustafa, Doruk) :crit, wp242, 2027-04-12, 2027-05-03
    WP25 Field relay tests (Yiğit, Fırat, Doruk, Eren) :wp25, 2027-04-12, 2027-05-03
    Buffer – field retests and slipped work (All) :buf, 2027-05-03, 2027-05-17
    WP26 Evaluation (Yunus, Eren) :crit, wp26, 2027-04-26, 2027-05-24
    WP27 System testing and release (Doruk, All) :wp27, 2027-05-03, 2027-05-31
    section Holidays
    Ramazan Bayramı (eve half day + 3 days) :hol1, 2027-03-08, 2027-03-12
    23 Nisan :hol2, 2027-04-23, 2027-04-24
    1 Mayıs :hol3, 2027-05-01, 2027-05-02
    Kurban Bayramı and 19 Mayıs (eve + 4 days) :hol4, 2027-05-15, 2027-05-20
```

## 5.6 Dependencies and Critical Path

**Table 21. Dependencies between work packages**

| Work package | Depends on | Reason |
|---|---|---|
| WP11 | WP06, WP29 | The GCS prototype shows the UAV from the UAV_STATE messages sent by the simulation |
| WP10, WP32 | WP29 | The dev-board firmware and the GCS serial link use the same frame format and UART protocol |
| WP14 | WP06, WP11, WP12 | The demo integrates the simulation, the LOS links and the GCS prototype |
| WP15.2 | WP07 | Layout starts from the frozen schematic |
| WP15.3 | WP15.2, IM0 | The order is placed only after the design review |
| WP16 | WP15 | Boards and components must be received |
| WP23 | WP16, WP31 (temporary housings) | Calibration uses the final RF front end and antennas |
| WP24.1 | WP21, WP17, WP23 | The channel-emulation layer is driven by the RF model and the node firmware, and uses the packet-success-vs-SNR curve fitted in WP23 (a provisional curve is used until then) |
| WP24.2 | WP22, WP24.1 | The loop is closed between the simulation and the emulated channel |
| WP25 | WP18, WP20, WP31 | Relay firmware, relay planner and enclosures/mast are needed in the field; the relay planner is needed from 19.04, so the first week covers direct-link and blind-spot tests |
| WP26 | WP23, WP24, WP25 | HIL and field PDR are compared |
| WP27 | WP30 | System tests follow the acceptance test plan |
| WP28.1 | WP16–WP22, WP24, WP31 | The report describes the implemented hardware, firmware, software and 3D designs |
| WP28.2 | WP23, WP25, WP26 | The report uses the bench, simulation and field results |
| WP28.3 | WP28.2, WP27 | The conclusions follow the validation results and the release |
| WP33.2 | WP28.1 | The architecture is revised together with the Implementation report |

**Critical path:** WP07 → WP15 → WP16 → WP23 → WP24 → WP26 → WP28. A delay on any of these moves M10. WP25 runs in parallel with WP24 and also feeds WP26; the two-week buffer before IM5 absorbs delays in the field tests.

## 5.7 Schedule Risks

Likelihood (L) and impact (I): H = high, M = medium, L = low.

**Table 22. Schedule risks**

| Risk | L | I | Owner | Effect on schedule | Mitigation |
|---|---|---|---|---|---|
| PCB delivery or assembly is late (Spring Festival closure, customs, university purchasing process) | M | H | Fırat ŞAHBAZ | WP16 and the work that depends on it start late | Long-lead parts ordered in December; order placed by 13.01; continue firmware, GCS and HIL on ESP32 DevKit + E22 modules |
| A board design error needs a rework | M | H | Fırat ŞAHBAZ | WP16 takes longer; WP23 starts late | Design review (IM0) with the co-supervisor; spare board; test points and 0 Ω jumpers on critical nets |
| RF calibration done on dev boards does not match the custom boards | M | M | Yiğit Alp ÇELİKER | WP23 has to be repeated | Calibration datasets are taken with the custom boards and antennas; dev-board data used only for method testing |
| Firmware depends on one person | M | H | Mustafa KÜÇÜK | WP17, WP18 and WP24 slip together | Yiğit leads WP18 and reviews WP17; ICD and code reviews keep knowledge shared |
| Bad weather or no access to test sites | M | M | Yiğit Alp ÇELİKER | WP23 and WP25 slip | Two-week buffer before IM5; HIL bench tests continue indoors |
| 1 % duty-cycle limit slows field data collection | H | M | Mustafa KÜÇÜK | Fewer packets per test hour | Plan test sessions in advance; use SF7 profile for controlled blind spots; check with BTK rules whether the 869.40–869.65 MHz sub-band (10 % duty cycle) can be used for measurements |
| RF model misses the RMSE ≤ 8 dB target | M | H | Yunus Emre ÖZCAN | WP24 and WP26 slip | Recalibrate with more data; add the second edge (Deygout) only if needed |
| Holidays and exam weeks of other courses | H | M | Doruk Ege İYİCİ | Less work in holiday, midterm and final weeks | Holidays are in the Gantt chart; exam weeks are added when announced; no internal milestone in those weeks |
| A team member is unavailable for a long time | L | H | All | Work packages of that member slip | Every main responsibility has a supporting member (Section 5.2) who can take over |

# References
\[1\] World Meteorological Organization, *WMO Atlas of Mortality and Economic Losses from Weather, Climate and Water Extremes (1970–2019)*, WMO-No. 1267. Geneva, Switzerland: WMO, 2021. \[Online\]. Available: https://library.wmo.int/. Accessed: Nov. 14, 2026.

\[2\] M. Centenaro, L. Vangelista, A. Zanella, and M. Zorzi, “Long-range communications in unlicensed bands: The rising stars in the IoT and smart city scenarios,” *IEEE Wireless Communications*, vol. 23, no. 5, pp. 60–67, Oct. 2016, doi: 10.1109/MWC.2016.7721743.

\[3\] L. Sciullo, A. Trotta, and M. Di Felice, “Design and performance evaluation of a LoRa-based mobile emergency management system (LOCATE),” *Ad Hoc Networks*, vol. 96, p. 101993, Jan. 2020, doi: 10.1016/j.adhoc.2019.101993.

\[4\] J. C. Silva, J. J. Rodrigues, A. M. Alberti, P. Solic, and A. L. Aquino, “LoRaWAN — A low power WAN protocol for Internet of Things: A review and opportunities,” in *Proc. 2nd Int. Multidisciplinary Conf. Computer and Energy Science (SpliTech)*, Split, Croatia, Jul. 2017, pp. 1–6, doi: 10.23919/SpliTech.2017.8058353.

\[5\] Meshtastic Project, “Store & Forward module settings,” Meshtastic documentation. \[Online\]. Available: https://meshtastic.org/docs/configuration/module/store-and-forward-module/. Accessed: Nov. 14, 2026.

\[6\] O. A. Saraereh, A. Alsaraira, I. Khan, and P. Uthansakul, “Performance evaluation of UAV-enabled LoRa networks for disaster management applications,” *Sensors*, vol. 20, no. 8, p. 2396, Apr. 2020, doi: 10.3390/s20082396.

\[7\] B. R. Barricelli, E. Casiraghi, and D. Fogli, “A survey on digital twin: Definitions, characteristics, applications, and design implications,” *IEEE Access*, vol. 7, pp. 167653–167671, 2019, doi: 10.1109/ACCESS.2019.2953499.

\[8\] ArduPilot Dev Team, “SITL simulator (software in the loop),” ArduPilot developer documentation. \[Online\]. Available: https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html. Accessed: Nov. 14, 2026.

\[9\] D. Aláez, P. López-Iturri, M. Celaya-Echarri, L. Azpilicueta, F. Falcone, J. Villadangos, and J. J. Astrain, “Digital twin modeling of open category UAV radio communications: A case study,” *Computer Networks*, vol. 242, p. 110276, Apr. 2024, doi: 10.1016/j.comnet.2024.110276.

\[10\] Z. Yun and M. F. Iskander, “Ray tracing for radio propagation modeling: Principles and applications,” *IEEE Access*, vol. 3, pp. 1089–1100, 2015, doi: 10.1109/ACCESS.2015.2453991.

\[11\] T. S. Rappaport, *Wireless Communications: Principles and Practice*, 2nd ed. Upper Saddle River, NJ, USA: Prentice Hall, 2002.

\[12\] A. Williams, S. Barrus, R. K. Morley, and P. Shirley, “An efficient and robust ray–box intersection algorithm,” *Journal of Graphics Tools*, vol. 10, no. 1, pp. 49–54, 2005, doi: 10.1080/2151237X.2005.10129188.

\[13\] J. Deygout, “Multiple knife-edge diffraction of microwaves,” *IEEE Transactions on Antennas and Propagation*, vol. AP-14, no. 4, pp. 480–489, Jul. 1966, doi: 10.1109/TAP.1966.1138719.

\[14\] Espressif Systems, “ESP32-WROOM-32 datasheet.” \[Online\]. Available: https://documentation.espressif.com/esp32-wroom-32_datasheet_en.pdf. Accessed: Nov. 14, 2026.

\[15\] Semtech Corporation, “SX1261/2 long range, low power, sub-GHz RF transceiver,” Datasheet DS.SX1261-2.W.APP. \[Online\]. Available: https://www.semtech.com/products/wireless-rf/lora-core/sx1262. Accessed: Nov. 14, 2026.

\[16\] Chengdu Ebyte Electronic Technology Co., Ltd., “E22-900M22S user manual: SX1262 868/915 MHz SPI SMD LoRa module.” \[Online\]. Available: https://www.cdebyte.com/. Accessed: Nov. 14, 2026.

\[17\] Texas Instruments, “TPS54302 4.5-V to 28-V input, 3-A output, EMI-friendly synchronous step-down converter,” Datasheet SLVSDG6C, May 2016 (rev. Mar. 2026). \[Online\]. Available: https://www.ti.com/lit/pdf/SLVSDG6. Accessed: Nov. 14, 2026.

\[18\] Texas Instruments, “TPS7A470x 36-V, 1-A, 4-µVRMS, RF LDO voltage regulator,” Datasheet SBVS204G, Jun. 2012 (rev. May 2026). \[Online\]. Available: https://www.ti.com/lit/sbvs204. Accessed: Nov. 14, 2026.

\[19\] CEPT ECC, “ERC Recommendation 70-03 relating to the use of Short Range Devices (SRD),” Annex 1: Non-specific Short Range Devices. \[Online\]. Available: https://docdb.cept.org/. Accessed: Nov. 14, 2026.

\[20\] Semtech Corporation, “LoRa modem designer’s guide,” Application Note AN1200.13, Jul. 2013.

\[21\] R. Mahony, V. Kumar, and P. Corke, “Multirotor aerial vehicles: Modeling, estimation, and control of quadrotor,” *IEEE Robotics & Automation Magazine*, vol. 19, no. 3, pp. 20–32, Sep. 2012, doi: 10.1109/MRA.2012.2206474.

\[22\] T. Elshabrawy and J. Robert, “Closed-form approximation of LoRa modulation BER performance,” *IEEE Communications Letters*, vol. 22, no. 9, pp. 1778–1781, Sep. 2018, doi: 10.1109/LCOMM.2018.2849718.

\[23\] International Telecommunication Union, “Propagation by diffraction,” Recommendation ITU-R P.526-16, Nov. 2025. \[Online\]. Available: https://www.itu.int/rec/R-REC-P.526. Accessed: Dec. 12, 2026.

\[24\] International Telecommunication Union, “Propagation by diffraction,” Recommendation ITU-R P.526-10, Feb. 2007. \[Online\]. Available: https://www.itu.int/rec/R-REC-P.526-10-200702-S. Accessed: Dec. 13, 2026.

# Appendix A: Mandatory Project Report Supplement Form

*Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

*Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).*

The table below lists the courses whose topics we used in the project, the topic, and what we used it for. CENG courses were taken by the computer engineering members and EE courses by the electrical and electronics engineering members of the team.

| **Course** | **Topic** | **Purpose in the project** |
|---|---|---|
| MATH 157 / MATH 158 Calculus for Engineering I–II | Derivatives, integrals, vector functions | Writing the UAV motion as rates of change of position, velocity and attitude; deriving the link budget and Fresnel zone expressions. |
| MATH 254 Introduction to Differential Equations | Systems of ordinary differential equations | The 6-DOF quadrotor model is a system of ODEs; PID control behaviour (overshoot, settling) of the virtual UAV. |
| MATH 205 Basic Linear Algebra | Vectors, matrices, rotations | Body-to-world rotations of the UAV, coordinate transforms of the 3D scene, ray–box intersection geometry. |
| PHYS 131 Physics I | Newtonian mechanics, rigid-body motion, torque | Forces and moments of the quadrotor (thrust, drag, gravity) in the 6-DOF simulation. |
| PHYS 132 Physics II | Electricity, magnetism, waves | Basic understanding of radio waves, wavelength at 868 MHz and power/energy of the battery-powered units. |
| CENG 235 Introduction to Probability and Statistics / EE 203 Probability and Random Variables | Random variables, Gaussian distribution, estimation, error measures | Log-normal shadowing in the RF model; fitting the path-loss model and the packet-success-versus-SNR curve; RMSE and PDR as KPIs; separate calibration and validation data sets. |
| CENG 236 Numerical Analysis | Numerical integration, curve fitting | Runge–Kutta (RK4) integration of the 6-DOF equations; least-squares fitting of the log-distance path-loss model. |
| CENG 111 / CENG 114 Computer Programming I–II | Structured programming in C/C++ | Embedded firmware of the nodes and the relay (C++ on ESP32). |
| CENG 241 Object Oriented Programming | Classes, interfaces, encapsulation | Layered design of the C#/.NET GCS (I/O, service and presentation layers) and of the simulation. |
| CENG 218 Data Structures / CENG 383 Algorithms | Queues, ring buffers, priority queues, search | Serial ring buffer in the GCS, store-and-forward FIFO (≥ 50 packets) and priority transmit queue in the firmware, search over relay candidate positions. |
| CENG 124 Discrete Structures | State machines, error-detecting codes | Relay state machine (LISTEN, FORWARD, STORE, FLUSH); CRC-16 error detection in the LoRa and UART frames. |
| CENG 222 Computer Organization / CENG 329 Microprocessors / EE 213 Digital Design | Microcontrollers, interrupts, GPIO, serial interfaces | ESP32–SX1262 connection over SPI with BUSY, DIO1 interrupt and RXEN lines; UART link to the GCS; battery voltage reading with the ADC. |
| CENG 328 Operating Systems | Threads, concurrency, asynchronous I/O | Non-blocking serial reading in the GCS; concurrent tasks (radio, routing, host link) in the firmware. |
| CENG 393 Computer Networks | Framing, addressing, ACK and retransmission, UDP | Design of the LoRa frame (addresses, message ID, flags, CRC), hop-by-hop ACK with retries and end-to-end delivery; UDP messages between the GCS and the simulation. |
| CENG 396 Software Engineering | Requirements, architecture, planning | System Requirements Document, System Architecture report, Project Plan with work packages and Gantt chart. |
| EE 205 / EE 206 Electrical Circuit Analysis I–II, EE 208 Electronics I | DC/AC circuits, regulators, transistors | Power tree (2S Li-ion → buck converter → LDO), ripple target below 50 mV, protection circuits (fuse, reverse polarity). |
| EE 209 Electromagnetic Theory / EE 212 Electromagnetic Wave Theory | Wave propagation, transmission lines | Free-space and log-distance path loss, Fresnel zones and knife-edge diffraction, 50 Ω RF trace and antenna connection on the PCB. |

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

*Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.*

The following techniques, tools and resources were not covered in any of our courses. We learned them for this project from datasheets, official documentation, standards and research papers, and by building small test programs.

- **LoRa and the SX1262 radio:** chirp spread spectrum modulation, spreading factor, bandwidth and coding rate, time-on-air calculation, receiver sensitivity and SNR limits (Semtech datasheet and application notes, Ebyte E22-900M22S manual). We learned module-specific details such as the RF switch driven by DIO2 and the TCXO supplied from DIO3.
- **Embedded tool chain:** PlatformIO, the ESP32 Arduino core and the RadioLib library.
- **Regulation:** short range device rules for 868 MHz (ERC/REC 70-03, ETSI), the 1 % duty-cycle limit and how to enforce it in firmware with an airtime budget.
- **RF propagation modelling:** calibrated log-distance path loss with log-normal shadowing, first Fresnel zone clearance, single knife-edge diffraction from ITU-R P.526 and the Deygout multiple-edge method, ray–box (slab) intersection for building obstruction.
- **Geographic data:** OpenStreetMap building footprints and heights, SRTM terrain elevation data, offline map tiles and the OSM tile usage policy.
- **Flight simulation:** 6-DOF quadrotor dynamics, RK4 integration and PID tuning; Hardware-in-the-Loop (HIL) testing, with ArduPilot SITL documentation as a reference.
- **Desktop and 3D development:** C#/.NET WPF, Helix Toolkit for 3D visualisation, GMap.NET for offline maps, asynchronous serial and UDP programming.
- **Hardware design:** PCB design in Altium Designer (2-layer layout, ground pour, via stitching, 50 Ω RF trace), and reading regulator and module datasheets (TI TPS54302, TI TPS7A4700, Espressif ESP32-WROOM-32).
- **Project tools:** GitHub repository, wiki, issues and pull requests; Mermaid Gantt charts; IEEE reference style; an Interface Control Document to keep the frame formats of the firmware, GCS and simulation consistent.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

*Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.*

The aim of the project has not changed, but several techniques and tools were changed or made more specific after the first version of the proposal. The current proposal (v4) already includes these changes.

- **OpenTK → Helix Toolkit (WPF):** 3D visualisation uses Helix Toolkit, because it works directly inside the WPF application and is enough for the required ≥ 30 FPS; OpenTK would have required a separate low-level rendering layer.
- **No game engine:** Unity, Unreal and Gazebo are not used. The 6-DOF physics, RK4, PID and ray casting are written in C#/.NET, so the RF model and the flight model run in the same loop and can be tested directly.
- **RF module fixed to E22-900M22S (SPI version):** the UART version was not chosen, because the SPI version gives RadioLib direct access to the SX1262 (RSSI, SNR, airtime, spreading factor), which the routing and the HIL channel emulation need.
- **AWGN → log-normal shadowing:** the random part of the RF model is described as log-normal shadowing in dB, which is the standard model for obstruction-related variation; building loss and antenna tilt were added.
- **Fresnel clearance and diffraction added:** the relay planner no longer requires only a clear geometric line of sight. It requires at least 60 % of the first Fresnel zone to be clear and adds ITU-R P.526 knife-edge diffraction loss, because a link that grazes a roof edge already loses several dB. A limited Deygout method (three edges) is used when there is more than one obstacle.
- **HIL loop defined in detail:** a channel-emulation layer in the firmware, a link table sent over an Ethernet test cable and a packet-success-versus-SNR curve fitted on field data were added, so that radios lying next to each other on the bench behave like radios at the simulated positions.
- **KPI change:** the RF accuracy target changed from a percentage to RMSE ≤ 8 dB on a separate validation set, which is the usual way to report path-loss model accuracy; an HIL-versus-field PDR target (difference ≤ 10 points) was added.
- **ESP32-WROOM-32E is being evaluated:** Espressif marks the ESP32-WROOM-32 as not recommended for new designs, so the -32E version of the same family is evaluated for the PCB.
- **Schedule:** tests with development boards (firmware and the GCS serial link) were moved to the winter break, and the CENG 407 proof-of-concept demo is simulation-based (6-DOF flight, coloured line-of-sight links and a GCS interface prototype). The reason is the workload of the CENG 407 reports in December; the full hardware implementation is done in CENG 408 as planned.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

*What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.*

The main limitations and how we took them into account are listed below.

- **868 MHz duty cycle and data rate:** the band allows about 36 s of transmission per hour (1 %). At SF9 this is roughly 70 message–ACK exchanges per hour per unit, and voice is not possible. The firmware keeps an airtime budget, uses a priority order (ACK/DELIVERY, ALERT, DATA, TELEMETRY/HEARTBEAT) with a reserved share for important traffic, and only ALERT and DATA messages are acknowledged. Field measurement sessions are planned in advance for the same reason.
- **RF model accuracy:** reflections and multipath are not modelled, diffraction uses at most three edges, and OSM building heights are often missing (they are estimated from the number of floors) and SRTM terrain has limited resolution. Therefore the model is calibrated with field measurements and checked on a separate validation set (target RMSE ≤ 8 dB). The model is used to plan relay positions, not to replace measurements.
- **No physical UAV flight:** the aerial relay is tested in the 6-DOF HIL simulation; the physical relay is tested only at points a person can reach (ground, roof, upper floor windows, a telescopic mast). The KPIs are defined for these points, and the HIL results are compared with field results at the same points.
- **HIL bench conditions:** on the bench all radios hear each other perfectly, so the channel-emulation layer drops or accepts packets according to the simulated SNR. Its accuracy depends on the packet-success-versus-SNR curve, which is taken from field data. The simulation runs only in real time (1×), so tests take as long as the real scenario.
- **Hardware:** the TPS7A4700 LDO is in a VQFN-20 package with a thermal pad and cannot be soldered by hand, so the boards are assembled with stencil/reflow or a PCB assembly service. The ESP32-WROOM-32 is not recommended for new designs (see item 3). Resistance to drone electromagnetic interference is handled only at design level and is not tested.
- **Tools:** Helix Toolkit and WPF run only on Windows, which fits the laptops we use. GMap.NET tiles must be downloaded in advance within the OSM tile usage policy. RadioLib does not cover every E22 setting by default, so the RF switch and TCXO settings are configured explicitly.
- **Testing equipment:** conducted RF tests with attenuators are not done because of cost and shielding difficulty; all RF tests are done over the air.

## 5. Addressing Future Requirements (PÇ3)

*Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)*

**Software maintenance:**

- The firmware is modular: radio driver, routing, power monitoring and the channel-emulation layer are separate modules, so one part can be changed without touching the others.
- The GCS has three layers (I/O, service, presentation). The same application serves both the command role and the field-operator role through a role setting, so only one code base is maintained.
- All message formats (LoRa frame, host UART protocol, UDP messages) are defined in one versioned Interface Control Document, and the frames carry a type field, so new message types can be added without breaking the existing ones.
- Code, documents and the project wiki are kept on GitHub; changes go through pull requests and work is tracked with issues linked to work packages.

**Growth in use and new requirements:**

- Frames carry a Network ID and source and destination addresses, so more nodes or more than one relay can be added later; duplicate and loop detection already uses the (source ID, message ID) pair.
- The RF model parameters come from calibration data, so the model can be re-calibrated for another site without code changes; the diffraction model can be extended (e.g. more Deygout edges) if the validation error requires it.
- The 869.40–869.65 MHz sub-band (500 mW, 10 % duty cycle) is kept as an option for the relay link to increase capacity, to be used only if the national regulator (BTK) confirms it.
- A mobile application for the field-operator role (over Bluetooth Low Energy) is a possible extension; the GCS service layer is kept independent of the user interface so that it can be reused.

**Hardware capacity:**

- The ESP32 has two cores, 520 KB SRAM and 4 MB flash, far more than the firmware needs today; the store-and-forward buffer (≥ 50 packets) can be enlarged.
- The SX1262 supports up to +22 dBm, while the design uses +14 dBm to stay within the 868.0–868.6 MHz limit, so there is reserve power for a band with a higher limit.
- The 3.3 V rail is designed for the peak transmit current with ripple below 50 mV; the PCB has standard UAV/UGV mounting holes so the payload can be moved to another vehicle; five boards are ordered and one assembled unit is kept as a spare.

## 6. Realistic Constraints and Conditions (PÇ3)

*Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.• a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations).• b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals).• c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times).• d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface).• e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit).• f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).*

The Project Proposal Form listed economic, manufacturability, health and safety, and ethical and legal constraints. The remaining two types, and the constraints that appeared during the term, are also covered below.

**a. Economic constraints and cost**

- The project is funded within a student budget. No drone is bought; the aerial relay is tested with the 6-DOF HIL simulation and the physical relay at reachable points and on a mast. Attenuator-based conducted tests are not done because of their cost.
- Low-cost, widely available parts are used (ESP32 module, E22 LoRa module, 2-layer PCB, 18650 cells), which keeps the unit cost low. The same PCB is used for Node A, Node B and the relay, which lowers design and production cost.
- Free and open-source software is used wherever possible: PlatformIO, RadioLib, .NET, Helix Toolkit, GMap.NET, OpenStreetMap and SRTM data.
- Rechargeable Li-ion cells and an offline design (no subscription, no gateway, no cellular service) keep the life-cycle cost low.

**b. Environmental issues and sustainability**

- LoRa is a low-power technology and the transmit power is limited to +14 dBm; units run on rechargeable 18650 cells protected by a BMS, which extends battery life and reduces battery waste.
- The system needs no infrastructure (towers, gateways, data centres), so no additional energy-consuming infrastructure is built for it.
- The project supports UN Sustainable Development Goals 9 (industry, innovation and infrastructure), 11 (sustainable cities and communities) and 13 (climate action), as stated in the proposal: it provides communication in areas where infrastructure is missing or damaged, for example after disasters.
- Developing and testing most of the aerial scenario in simulation reduces the number of physical test trips and avoids buying a drone.

**c. Manufacturability**

- The design uses a 2-layer PCB and standard parts that can be ordered from common suppliers. The TPS7A4700 package requires stencil/reflow or an assembly service.
- Additional constraints that appeared during the term: (1) Espressif lists the ESP32-WROOM-32 as not recommended for new designs, so the -32E version is evaluated; (2) PCB fabrication and shipping take three to four weeks and the factories in China close for the Spring Festival (5–13 February 2027), so the PCB order is placed by 13 January 2027 and long-lead parts are ordered in December; (3) import and customs time is added to the schedule.
- To reduce the risk, five boards are ordered and four are assembled (one spare), a design review is done before the order, and ESP32 DevKit + E22 development boards are used for firmware and GCS work until the custom boards arrive.

**d. Health and safety**

- No drone is flown, which removes the safety risk of flights on campus and the need for airspace permission.
- Lithium-ion safety: each unit has a BMS/protection board, an input fuse and reverse polarity protection; the cells are charged only with a balanced charger, and the firmware warns the user when the battery falls below 6.4 V.
- The transmit power (+14 dBm, 25 mW e.r.p.) is very low, so RF exposure is negligible.
- Ease of use: the GCS uses colour-coded link states (green, yellow, red), clear alerts for link loss and one-way links, and a simpler field-operator view, so that the operator can understand the situation quickly.

**e. Ethical and legal dimensions**

- Radio use complies with the 868 MHz short range device rules (ERC/REC 70-03, ETSI EN 300 220): +14 dBm e.r.p. and a 1 % duty cycle enforced in the firmware. The 869.4–869.65 MHz option is used only if BTK confirms it.
- Drone use is subject to SHGM rules; this is one reason why there is no physical flight in the project.
- Only licensed or open-source software is used; the licences of the libraries and the OpenStreetMap attribution and tile usage policy are respected. All sources are cited in IEEE style.
- Messages and positions can be personal data. The system stores them only locally on the team's laptops (no cloud), the Network ID filters out frames from other networks, and test logs are used only for the project, in line with KVKK.

**f. Social and political dimensions**

- The system is meant for users in areas without coverage, such as search-and-rescue teams, rural areas and disaster zones. It is used alongside radios, not as a replacement: it adds text messages that are not lost, delivery confirmation, automatic position updates and a plan for where to place a relay.
- Low cost and fully offline operation make it usable where people cannot pay for or reach commercial services.
- Regulatory limits are national: frequency use depends on BTK and drone use on SHGM rules, and importing electronic parts depends on customs procedures. These were taken into account in the design (868 MHz band and power limits) and in the schedule (early ordering).

## 7. Individual Team Member Contributions (PÇ8)

*Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).*

All members took part in the Project Proposal Form, the Introduction and Problem Statement, the System Requirements Document, the System Architecture report, the Project Plan and this report; each member wrote the parts that belong to their own subsystem. The individual contributions in CENG 407 are:

| **Member** | **Role** | **Completed tasks and deliverables (CENG 407)** |
|---|---|---|
| Yunus Emre ÖZCAN (CENG) | RF propagation model, calibration and evaluation (lead); support on the GCS and the simulation | • Literature review sections on RF propagation and UAV relay placement.<br>• RF model requirements in the SRS; Fresnel clearance, ITU-R P.526 diffraction and Deygout additions to the SRS, Literature Review and System Architecture.<br>• Project wiki on GitHub.<br>• Line-of-sight ray-cast proof of concept with OSM buildings; offline map of the GCS prototype; link table fields of the Interface Control Document. |
| Doruk Ege İYİCİ (CENG) | Offline Ground Control Station (lead); system testing | • Literature review section on existing systems and offline GCS tools.<br>• GCS requirements in the SRS and the GCS part of the System Architecture.<br>• GCS user interface prototype (offline map, chat, link and health panel) that shows the simulated UAV live on the map. |
| Mustafa KÜÇÜK (CENG) | Embedded firmware and communication protocol (lead); HIL channel-emulation layer | • Literature review section on the LoRa physical layer, airtime and ETSI/BTK rules.<br>• Firmware and protocol requirements in the SRS and the protocol part of the System Architecture (frame format, ACK policy, priority order, link states).<br>• Interface Control Document v0.1 (LoRa frame, host UART protocol, UDP messages). |
| Eren CİVİL (CENG) | 6-DOF flight simulation and HIL integration (lead); proof-of-concept demo | • Literature review section on quadrotor 6-DOF dynamics, SITL and HIL.<br>• Simulation requirements in the SRS and the simulation part of the System Architecture.<br>• 6-DOF simulation core (RK4, PID, 3D campus scene with Helix Toolkit) that sends the UAV state over UDP; integration of the proof-of-concept demo. |
| Fırat ŞAHBAZ (EE) | Power design, schematic, PCB layout and enclosures (lead) | • Literature review section on the MCU, LoRa transceiver and power design (with Yiğit Alp Çeliker).<br>• Hardware and power requirements in the SRS and the hardware block diagrams of the System Architecture.<br>• Component selection, power tree (buck converter + LDO) and schematic of the custom PCB. |
| Yiğit Alp ÇELİKER (EE) | RF front end and antenna, board bring-up, field measurements and field tests (lead); relay firmware | • Literature review section on the MCU, LoRa transceiver and power design (with Fırat Şahbaz).<br>• RF front-end part of the schematic (E22 connections, antenna and RF switch control).<br>• Ordering of long-lead parts and of the development boards used in the winter-break firmware tests. |
