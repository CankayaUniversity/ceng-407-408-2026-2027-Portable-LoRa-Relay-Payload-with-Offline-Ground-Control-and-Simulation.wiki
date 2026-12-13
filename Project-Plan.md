# Project Plan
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


## 1. Overview

The project runs over two semesters. CENG 407 (Fall 2026) covers the problem definition, literature review, requirements, system architecture and a simulation-based proof of concept: a flying virtual UAV in the 3D campus scene with coloured line-of-sight links, and a GCS user interface prototype that shows the simulated UAV on its map. During the winter break, the firmware and the GCS serial link are tested on ESP32 DevKit + E22 modules, and the PCB is laid out and ordered, so that the boards are ready at the start of CENG 408. CENG 408 (Spring 2027) covers the custom hardware, the full firmware and GCS, the calibrated RF model, the closed HIL loop, the field relay tests and the final evaluation against the KPIs in the SRS.

Planned period: **28.09.2026 – 06.06.2027**. Course deadlines M1–M6 follow the CENG 407 calendar. CENG 408 has three reports in this order: Implementation, Testing and Validation, and Conclusion and Future Work; their dates are tentative until the course calendar is announced. As in the course plan, the hardware implementation is done in CENG 408; first tests on development boards are done during the winter break.

### 1.1 Assumptions

- The relay height in the field tests (WP25) is emulated with a mast; no UAV flight is planned. If a flight test is added, a separate work package for UAV registration and flight permission (SHGM) is added before WP25 and started at least two months in advance.
- CENG 408 starts on 15.02.2027. Midterm and final weeks of CENG 408 are added to the Gantt chart when the course calendar is announced; no internal milestone is placed in those weeks.
- WP29–WP33 were added after the first numbering; the existing numbers were kept, so these packages appear out of numerical order.

## 2. Team Members and Responsibilities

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

## 3. Work Packages

### 3.1 CENG 407 (Fall 2026)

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
| **WP08** | **System Architecture and Design Decisions** | All | 30.11.2026 | 13.12.2026 | System Architecture report (M4) | In progress |
| **WP09** | **Project Plan, Gantt chart and Proposal Form v4** | All | 07.12.2026 | 13.12.2026 | Project Plan, updated Proposal Form (M4) | In progress |
| **WP29** | **Interface Control Document v0.1 (frame format, host UART protocol, UDP message schema)** | **Mustafa KÜÇÜK**, Doruk Ege İYİCİ, Eren CİVİL, Yunus Emre ÖZCAN | 14.12.2026 | 22.12.2026 | ICD v0.1 used by WP11 (UDP), WP10 and WP32 | Planned |
| **WP11** | **GCS user interface prototype (offline map, chat, link and health panel) with sample data and live UAV position from the simulation (UAV_STATE over UDP)** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN, Eren CİVİL | 14.12.2026 | 22.12.2026 | GCS prototype; the simulated UAV moves on its map | Planned |
| **WP12** | **LOS ray-cast proof of concept (OSM buildings, slab test)** | **Yunus Emre ÖZCAN**, Eren CİVİL | 14.12.2026 | 22.12.2026 | Coloured LOS links in the 3D scene | Planned |
| **WP13** | **Project Report Appendix and Final Report** | All | 14.12.2026 | 25.12.2026 | Project Report Appendix and Final Report (M5); PoC described as of 22.12 | Planned |
| **WP14** | **Proof-of-concept integration, rehearsal and presentation** | **Eren CİVİL**, All | 23.12.2026 | 28.12.2026 | Simulation-based PoC demo: 6-DOF flight, coloured LOS links, GCS prototype showing the UAV (M6) | Planned |

### 3.2 Winter break: PCB, procurement and first tests on development boards (14.12.2026 – 14.02.2027)

| WP | Work package | Owner(s) | Start | End | Deliverable | Status |
|---|---|---|---|---|---|---|
| **WP15** | **PCB layout, design review, fabrication order and part procurement** | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 14.12.2026 | 14.02.2027 | PCBs and components received | Planned |
| WP15.1 | Order of long-lead parts (LoRa transceiver/modules, TCXO, RF switch, antennas, connectors) and of the ESP32 DevKit + E22 modules for WP10 | **Yiğit Alp ÇELİKER** | 14.12.2026 | 27.12.2026 | Long-lead parts ordered | Planned |
| WP15.2 | PCB layout and DRC | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 28.12.2026 | 10.01.2027 | Gerber, BOM and pick-and-place files | Planned |
| WP15.3 | Design review (with co-supervisor), fabrication order, shipping and customs | **Fırat ŞAHBAZ**, Yiğit Alp ÇELİKER | 11.01.2027 | 14.02.2027 | Design review (IM0), order of 5 boards (IM1), boards received | Planned |
| **WP10** | **Firmware proof of concept on dev boards (RadioLib, frame format, ACK)** | **Mustafa KÜÇÜK**, Yiğit Alp ÇELİKER | 04.01.2027 | 07.02.2027 | Two nodes exchange messages via a forwarding unit | Planned |
| **WP32** | **GCS serial link and messaging with the dev boards (async serial, ring buffer, host UART protocol, chat)** | **Doruk Ege İYİCİ**, Yunus Emre ÖZCAN, Eren CİVİL | 04.01.2027 | 07.02.2027 | GCS sends and shows messages over USB | Planned |

PCB fabrication and shipping take about three to four weeks, and the Spring Festival closure in China (05–13.02.2027) falls in this window, so the order is placed by 13.01.2027. The fabrication house's last order date before the closure is checked when the order is placed. Five boards are ordered and four are assembled, so that one unit is a spare. WP10 and WP32 are planned around the final exams of other courses and can be shifted within the break. If the boards are late, firmware, GCS and HIL work continue on the ESP32 DevKit + E22 modules used in WP10.

### 3.3 CENG 408 (Spring 2027, planned)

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

## 4. Milestones

| ID | Milestone | Due date | Status |
|---|---|---|---|
| M1 | Introduction and Problem Statement | 26.10.2026 | Done |
| M2 | Literature and Technology Review | 15.11.2026 | Done |
| M3 | Product Vision and Scope (System Requirements) | 29.11.2026 | Done |
| M4 | Project Plan, System Architecture and Design Decisions, updated Proposal Form | 13.12.2026 | In progress |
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

## 5. Gantt Chart

Each bar is the planned duration of a work package; the names in brackets are the owners, lead first. Red bars are on the critical path (Section 6). Sub-packages of WP03 are shown only in the table. Holidays are shown as their own bars.

### 5.1 CENG 407 – Fall 2026 (and winter break)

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
    WP08 System Architecture and Design Decisions (All) :active, wp08, 2026-11-30, 2026-12-14
    WP09 Project Plan, Gantt chart and Proposal Form v4 (All) :active, wp09, 2026-12-07, 2026-12-14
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

### 5.2 CENG 408 – Spring 2027 (planned)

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

## 6. Dependencies and Critical Path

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

## 7. Schedule Risks

Likelihood (L) and impact (I): H = high, M = medium, L = low.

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
| A team member is unavailable for a long time | L | H | All | Work packages of that member slip | Every main responsibility has a supporting member (Section 2) who can take over |


