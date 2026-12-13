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

This project focuses on development of Portable LoRa Relay Payload with Offline Ground Control and a 6-DOF HIL Simulation Platform. The primary objective of this project is to build a communication system that works without cellular networks or internet access. The project has three parts: First part is a custom built hardware layer consisting of two LoRa communication nodes (Node A and Node B) and a portable, plug and play relay payload with its own dedicated power integrity regulation. Second part is an offline Ground Control Station written in C# and an embedded store and forward routing protocol written in C++ which will allow for direct peer to peer messaging and telemetry exchange which will automatically generate the optimum 3D coordinate for each node's last known location for using a relay point whenever link drops. Third part is a custom engineered 3D simulation and digital twin application from the ground up which talks directly to physical LoRa transreceivers via a Hardware in the Loop (HIL) architecture.  

Natural disasters are becoming more frequent and more dangerous as climate change continues unabated \[1\]. There is a need to manage the fallout from these disasters by creating network communication infrastructure that is both inexpensive and reliable. Wireless communication is a very powerful option for building this kind of infrastructure, but networks from big telecommunication companies or government projects come with problems. It can go down in earthquakes, it costs a lot to set up, and also maintenance is not cheap either.  

Other than disaster relief and emergency response, the defense industry also needs reliable communication that does not need existing infrastructure. It is important for tactical field operations, especially in places where call service is unavailable or where it has been shut down, like because of mountains or conflict zones. Connection of field units makes command and control possible. That is where a portable LoRa relay payload is so important. LoRa uses Chirp Spread Spectrum (CSS) modulation, so it can punch through interference and keep running even on very low power. When this is placed in vehicles it gives teams a way around obstacles, hills, buildings whatever thing tries to block the signal. If units lose line of sight , those vehicles can go to the position where they get a link and reestablish the link. So, there is no need for fixed base stations or internet access.

Having the right physical communication hardware is very important, but so is a safe way to plan, test and validate your operations. Flying real UAVs in city disaster zones or military situations gets expensive fast and it is risky. For this reason, no physical UAV is flown in this project. For this part we are building a simulation platform. It models flight dynamics with six-degree-of-freedom Newton-Euler physics. It also simulates 3D ray-cast RF signal loss, visualized with C# and Helix Toolkit. Connected to the physical LoRa hardware in a hardware-in-the-loop setup, it gives us a solid testbed to check out LoRa hardware and a useful tool for planning where the right place for relays on missions is.

# 2. Related Works

When regular cell networks like GSM or LTE go down during a disaster or if you are in a conflict zone. In those cases, emergency teams and soldiers usually turn to MANETs or satellite links. Those can give good bandwidth values. But this option is expensive, bulky and consumes too much power. For small teams that need to run on batteries, that is not practical.  
LPWAN technology, especially LoRa, is a very reasonable option. LoRa allows sending data over long distances, does not consume too much power, and uses unlicensed sub-GHz bands \[2\]. It is simple and efficient for sending messages and data with low power.  

Several studies have searched using LoRa for off grid emergency situations. For example, Smartphones communicate with LoRa transceivers via Bluetooth Low Energy, and broadcast emergency requests via multi-hop LoRa links, without needing cellular network or Internet in LOCATE project. This was evaluated with both field experiments and OMNeT++ simulations \[3\]. But, most LoRa setups use the LoRaWAN model. That means fixed gateways and a stable internet connection to a central server \[4\]. In places hit by disaster or on tactical missions where infrastructure is not working properly at that time, or is not available these gateway based systems fall apart fast. Because of these reasons, it is more reliable to use transmission systems that do not need any external infrastructure, and uses peer to peer connections and store and forward method relays. There are already gateway-less LoRa mesh messaging ESP32/SX126x based open-source community projects like Meshtastic \[5\] available, including a store and forward module. Therefore, peer-to-peer relaying that does not require a gateway is not the innovation of this project. The innovative part is determining where the relay should be placed and validating this decision using a calibrated RF model and actual hardware.  

When buildings or mountains block the line of sight, researchers proposed using UAVs to bridge those broken LoRa connections on the ground \[6\]. But actually testing UAV assisted networks out in the real world is not so simple. Drones may crash, those drones are expensive , there are lots of airspace rules that prevent flying drones without permissions. As a result, much earlier research either sticks to small, static tests on the ground or uses 2D simulators like NS-3 or OMNeT++.  

In recent years, there has been a growing focus on Cyber Physical Systems (CPS) and Digital Twins to help move testing from simulations to real , high risk field flights \[7\]. For developing Hardware in the Loop environments for UAVs, open source flight stacks such as ArduPilot SITL and Mission Planner \[8\] are widely used in UAV design. These tools are highly mature and reliable for standard UAV navigation but they were not designed to work with LoRa relay positioning systems or triggers for RF link loss. Recent research has begun to explore the use of radio propagation models inside of UAV digital twins to calculate wireless coverage areas \[9\].  

Just using free space path loss equations is not enough when the purpose is to predict RF signal drop in blocked 3D environments. Ray-tracing and obstacle aware models are used for estimating shadowing and signal loss, especially in urban places \[10\]. A common practical alternative is the log-distance path loss model with log-normal shadowing, whose parameters are fitted to field measurements \[11\]; with the ray-box intersection test, objects along each ray can be detected \[12\]. Since a radio link needs more than a clear geometric line, the clearance of the first Fresnel zone is also checked, and the loss caused by a blocking roof edge or hill is estimated with the knife-edge diffraction model \[11\]; when several obstacles lie in a row, their losses are combined with the Deygout method \[13\]. But, mixing full 3D raycast RF modeling with a custom six degree of freedom (6-DOF) flight simulator and physical Lora hardware is largely unexplored in existing literature.  

This project has a portable LoRa relay payload that is plug and play on UAVs or ground vehicles with no existing infrastructure needed. It comes with a store and forward routing protocol, so whenever one of the nodes loses direct connection to other node, offline C# Ground Control Station jumps in. It uses the last known locations and runs a 3D relay positioning algorithm, combining log-distance path loss with ray cast obstacle detection. It is not based on an autopilot software or game engine. All is performed on a customised HIL (hardware in the loop) digital twin, which uses the link conditions calculated by the simulator and uses that to the actual LoRa firmware, meaning that the link conditions that are actually received by the physical routing code are determined by the link conditions that are calculated by the simulator.

# 3. Hardware Platform

The hardware layer does more than just combine standard RF and microcontroller parts, it includes a custom, portable PCB payload. This board takes the inconsistent voltage from Li-ion batteries and turns it into a stable 3.3V power supply, all at the same time protecting RF circuits from electromagnetic interference. The whole setup is plug and play, lightweight, and built to fit UAV payload standards and offers power compatibility for use. To make sure that it meets all requirements about reliable communication and stable power delivery, every component chosen carefully and shaped the PCB architecture so that it meets industry standards:

## 3.1 PCB and Power Integrity Architecture

The hardware uses a custom two layer PCB. When it is mounted inside a UAV or any vehicle, battery voltage tends to jump around. For keeping things solid, electromagnetic shielding is important: wide ground pours and lots of via stitching hold everything together. Switching noise from the buck converter does not creep in by carefully routing power traces, keeping current loops tight, and steering clear of sensitive lines near switching nodes or the LDO side. This way, noisy stuff stays away from the clean 3.3V line. On two layer boards, running broad ground pours and plenty of vias around the RF section helps keep the ground plane together. This stops digital jitters or clock noise from leaking into the LoRa module. Decoupling capacitors , sit right next to the power pins, soaking up fast power spikes before they can mess with signals. All of this keeps voltage steady and protects radio sensitivity, so that packet loss caused by supply noise is minimized. **  

## 3.2 Communication Unit (ESP32-WROOM & Ebyte SX1262)

In data processing ESP32-WROOM microcontroller is selected \[14\], the C++ based store and forward routing protocol, and communication with the centralized ground control station. At the RF communication layer, the Ebyte SX1262 LoRa transceiver module operating in the 868 MHz ISM frequency band was chosen. The SX1262 was preferred over older models because of its lower power consumption, more stable TX output power, and integrated antenna impedance matching network, which saves board space by removing the need for extra tuning parts, improves receive sensitivity for weak signals, reduces packet loss while the relay is moving, and helps maintain a stable link over long distances and behind obstacles where direct line of sight is lost \[15\]. The SPI version of the module (E22-900M22S) is used; its RF switch is controlled through the RXEN and TXEN pins, and its 32 MHz TCXO is supplied from the DIO3 pin of the SX1262 \[16\].

## 3.3 Power Management Unit (TPS54302 Buck & TPS7A4700 LDO)

LoRa modules draw high current during transmission. Connecting the 2S 18650 Li-ion pack (7.4 V nominal, 6.0 V – 8.4 V) directly to the RF module can result in electromagnetic interference and packet loss. For this reason, a two stage voltage regulation architecture is implemented. In the first stage, an efficient TPS54302 synchronous buck converter from Texas Instruments \[17\] steps down the battery voltage to an intermediate 3.8 V – 4.0 V rail, which leaves enough headroom for the dropout of the LDO. In the second stage, an ultra low noise TPS7A4700 low-dropout regulator (LDO) \[18\] provides a clean, low ripple, stable 3.3V rail to the RF transceiver. In this design, voltage ripple is targeted to remain below 50 mV, which stops the voltage from dropping when the radio sends data, prevents the board from restarting by mistake, and keeps electrical noise from drowning out weak signals received from far away. For safety, the pack includes a BMS protection board and is charged with a balance charger, and the board input has a fuse and reverse-polarity protection.

# 4. Design Alternatives

During the design phase, we think that several hardware and software alternatives for our project:

- **Communication Alternatives:** We think of Wi-Fi Mesh or cellular LTE/5G PicoCell architectures for disaster fields, but those architectures propose too much power and also their hardware is too heavy for a small UAV, so we chose LoRa. LoRa component module is more than appropriate for sending data and messages, because its CSS modulation is resistant to interference and uses very little power. We did not want to depend on a fixed LoRaWAN gateway, so we considered our own (P2P) Store-and-Forward routing protocol. In the 868.0–868.6 MHz band, transmissions are limited to 25 mW e.r.p. and a 1% duty cycle \[19\], and the time on air grows quickly with the spreading factor \[20\], so the protocol is designed for short text and telemetry packets.

- **Simulation and Software Alternatives:** Beginning of the project, we considered using game engine Unity or Unreal Engine to create the HIL. But, we needed more control for the simulation, and we wanted to define engineering parameters such as aerodynamic drag and inertia tensors. Because the built-in physics systems did not have enough control, we decided to develop our physics engine. The engine uses 6 DOF Newton-Euler equations, which are solved with the RK4 method, following the standard multirotor model \[21\]. Visualization is done with Helix Toolkit (WPF).

- **HIL Test Alternatives:** We also considered a conducted RF test bench with the radios powered through step attenuators that can be programmed so as to change the received signal level by physically removing the attenuator. But, programmable attenuators for laboratory use are costly and since the LoRa modules are not enclosed, any leakage in the air on the bench would need an RF shield box for each module. The radio channel simulated, however, is emulated in the firmware, with the packets being dropped according to a packet-success-versus-SNR curve \[22\], which is calibrated from field measurements made with our own equipment.

- **PCB Design Alternatives:** We first considered a single-layer PCB and an LDO-only power stage to decrease production cost. But LDO wastes too much power as heat, so we decided to use a Buck converter. Buck converter affects RF in the 868 MHz band. To reduce this risk, we chose a 2-layer PCB design with dedicated ground pours and followed power and signal integrity guidelines during the layout.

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
