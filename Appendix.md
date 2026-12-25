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
