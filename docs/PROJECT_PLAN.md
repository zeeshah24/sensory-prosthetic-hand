# Project Plan (Draft): Sensorized, Vision-Guided Prosthetic Hand with Sensory Feedback

> Status: initial draft. Scope, components and timelines are working assumptions to refine.

## 1. Project vision

Build an artificial hand/finger system for upper-limb amputees that:

- **Sees**: a camera plus on-device ML identifies the object in front of the hand.
- **Decides**: it automatically selects an appropriate grasp pattern (power, precision/pinch, lateral/key, tripod, hook) for that object, which the user confirms or overrides.
- **Feels**: fingertip and palm sensors detect **hot/cold**, **pressure/force** and **slip**.
- **Tells the user**: those sensations are fed back non-invasively (thermal, vibrotactile and/or electrotactile stimulation on the residual limb or socket), so the user can tell when a cup is hot, how hard they are squeezing, or that an object is slipping.

The long-term goal is a hand that reduces the visual attention and mental effort amputees need for everyday grasping, and that restores some of the sense of touch.

## 2. Background / existing products

### Commercial multi-articulating hands

| Product | Maker | Notes |
|---|---|---|
| i-Limb (Quantum, Ultra) | Össur (formerly Touch Bionics) | Multi-grip, app-configurable grips, gesture control |
| bebionic | Ottobock | Multi-grip, individually motorised fingers |
| COVVI Nexus | COVVI | Multi-grip, Bluetooth app configuration |
| Ability Hand | Psyonic | Fast, durable; offers fingertip pressure sensing with vibration feedback |
| Hero Arm | Open Bionics | 3D-printed, lower cost, multi-grip |

Most of these hands use myoelectric (EMG) control with pre-programmed grip patterns that the user cycles through. Sensory feedback is limited or missing, and where it exists it is mostly pressure-to-vibration.

### Research to build on

- **Thermal feedback**: EPFL and collaborators showed non-invasive thermal feedback ("MiniTouch"-style devices) that lets amputees perceive temperature in their phantom hand. Johns Hopkins (APL and others) has worked on sensory feedback, including temperature and pain perception, for prosthetic users.
- **Vision-guided grasping**: Newcastle University's "hand that sees" used a camera and a deep-learning model to classify objects and trigger the matching grasp automatically.
- **Targeted sensory reinnervation (TSR)**: rerouting residual sensory nerves to chest or arm skin creates a "map" of the missing hand, which gives a natural site for feedback stimulation.
- **Slip detection**: robotics and tactile-sensing research on detecting incipient slip from force and vibration signals, then correcting grip automatically.

### Gap

As far as this draft's review found, **no commercial product combines vision-based automatic grasp selection with thermal sensory feedback**. Slip-triggered automatic grip correction is also uncommon in commercial hands. This project aims at that combination. A formal literature review (Section 4) has to confirm the gap before any novelty claim is made.

## 3. Proposed capabilities

| # | Capability | Initial approach / candidate parts |
|---|---|---|
| 1 | **Object identification** | Camera on the palm or wrist; edge ML (e.g., YOLO / MobileNet-SSD, quantised) on a Raspberry Pi (with optional Coral/Hailo accelerator) or an ESP32-CAM for a minimal build |
| 2 | **Grasp selection & control** | Map object class (plus estimated size and orientation) to a grasp pattern; drive an open-source robotic hand: **OpenBionics Brunel**, **InMoov** hand, or **HACKberry**; servo/linear-actuator control from a microcontroller |
| 3 | **Thermal sensing** | Fingertip thermistors (contact temperature) and an **MLX90614** IR sensor (non-contact pre-grasp warning) |
| 4 | **Thermal feedback** | **Peltier (TEC)** elements on the socket or forearm, with closed-loop temperature control and hard safety limits (no burns, no cold injury) |
| 5 | **Pressure / force feedback** | **FSR** (force-sensitive resistor) fingertip sensors; force is shown to the user by vibration intensity and pattern |
| 6 | **Slip detection & auto-grip correction** | Detect a fast drop or oscillation in fingertip force (optionally an accelerometer or piezo for micro-vibration); increase grip force automatically within a safe limit, and alert the user |
| 7 | **Vibrotactile / electrotactile array** | Small array of coin/LRA vibration motors (and optionally TENS-style electrotactile pads) around the forearm or socket; spatial mapping of each finger to one site |
| 8 | **Socket health monitoring** | Temperature, humidity and pressure sensors inside the socket to flag sweating, hot spots and poor fit |
| 9 | **Phone app** | BLE companion app for logging sessions, tuning grip and feedback parameters, viewing sensor data, and running study tasks |

### Draft system architecture

```
Camera ──► Edge ML (object class, size) ──► Grasp planner ──► Hand controller ──► Robotic hand
                                                  ▲                    │
User intent (EMG / button / app) ─────────────────┘                    ▼
                                                    Fingertip sensors (FSR, thermistor, IR, IMU)
                                                                       │
                                        Slip detector ◄────────────────┤
                                              │ (auto-grip correction) │
                                              ▼                        ▼
                                   Feedback controller ──► Peltier + vibrotactile/electrotactile array
                                              │
                                              ▼
                                      BLE ──► Phone app (logging, tuning)
```

## 4. Research goals & paper plan

### Target contributions

- **(a) Combined vision-based grasp selection with thermal feedback**: one integrated system, evaluated together. It tests whether automatic grasp selection plus temperature awareness improves safety and efficiency in tasks such as handling hot or cold objects.
- **(b) Slip detection with auto-grip correction**: a low-cost sensing and control method that detects slip and corrects grip force without the user having to react, compared against no correction and against feedback-only.
- **(c) Measurable user study**: quantitative outcomes, including:
  - grasp success rate (correct grasp chosen, object held without dropping)
  - reaction time (to slip, to temperature cues)
  - force error (applied force vs. target force for fragile objects)
  - task completion time, plus cognitive load (e.g., NASA-TLX) and visual attention where feasible
  - standard measures where applicable (e.g., SHAP, Box and Blocks, Clothespin Relocation)

### Target venues

| Venue | Type | Fit |
|---|---|---|
| IEEE Transactions on Biomedical Engineering (TBME) | Journal | Full system + user study |
| Journal of NeuroEngineering and Rehabilitation (JNER) | Journal (open access) | Sensory feedback + rehabilitation outcomes |
| IEEE Robotics and Automation Letters (RA-L) | Journal (with conference option) | Vision-guided grasping, slip control |
| ICORR (IEEE Int'l Conf. on Rehabilitation Robotics) | Conference | Early prototype + pilot results |
| MyoElectric Controls Symposium (MEC) | Conference | Prosthetics community, control + feedback |

### Draft publication sequence

1. Literature review and gap analysis (internal; possibly a short survey paper).
2. Conference paper (ICORR / MEC): benchtop prototype, slip detection and auto-grip results.
3. Journal paper (RA-L / TBME / JNER): integrated vision + thermal + slip system, with an able-bodied user study.
4. Later: an amputee pilot study, after ethics approval.

## 5. Prototype roadmap

| Phase | Goal | Key outputs |
|---|---|---|
| 0. Research & design | Literature review, requirements, part selection, safety limits | Requirements doc, BOM, risk register |
| 1. Benchtop prototype | Open-source robotic hand on a stand, with camera, fingertip sensors and feedback devices worn on the **forearm** of an able-bodied operator | Working end-to-end loop: see → grasp → sense → feed back |
| 2. Subsystem validation | Benchmark object recognition accuracy and latency, grasp success, sensor calibration, slip detection accuracy, and thermal feedback safety | Bench test reports, datasets |
| 3. Able-bodied user study | Participants wear the feedback array and operate the hand (bypass or bench setup); compare feedback vs. no feedback, auto-grip vs. manual | Study data; first paper |
| 4. Wearable integration | Reduce size, weight and power; integrate with a socket or bypass prosthesis | Wearable prototype |
| 5. Amputee pilot (future) | Small study with amputee participants **only after** ethics approval and safety sign-off | Pilot results; journal paper |

### Ethics / IRB considerations

- **Ethics or IRB approval is required before any human-subject testing**, including able-bodied participants.
- Informed consent, the right to withdraw, and data protection for any personal or health data.
- Thermal and electrical stimulation safety: hardware and firmware temperature/current limits, automatic cut-off, and a manual stop.
- Amputee trials must involve clinical partners (prosthetists, rehabilitation physicians).
- Pre-register study protocols where practical.

## 6. Risks & challenges

| Risk | Description | Mitigation ideas |
|---|---|---|
| **Power** | Camera + ML + actuators + Peltier elements draw a lot of power; Peltiers are especially hungry | Duty-cycle the camera/ML; run ML only before a grasp; small, pulsed thermal cues; careful battery sizing |
| **Weight** | Prostheses must be light; added electronics and sensors increase distal weight | Move compute and battery to the socket or forearm; choose lightweight parts |
| **Latency** | Object recognition and grasp selection must feel instant (target well under ~300 ms); feedback must be near real-time | Quantised models, accelerators, pre-grasp recognition while the hand approaches |
| **Socket fit** | Feedback devices and sensors in the socket can affect comfort, fit and skin health | Work with prosthetists; thin, flexible components; socket health monitoring |
| **Sensor robustness** | FSRs drift; thermistors are slow; sensors wear out with daily use | Calibration routines, sensor fusion, durable encapsulation |
| **ML generalisation** | Real-world objects, lighting and clutter differ from training data | Diverse datasets, user override, confidence thresholds |
| **User acceptance** | Too much automation or feedback may annoy users or raise cognitive load | Adjustable automation level and feedback intensity; user-centred design |
| **Regulatory path** | If it ever becomes a product: FDA (likely Class II, 510(k) or De Novo) in the US, CE marking under EU MDR, and a quality management system under **ISO 13485**; also IEC 60601 (electrical safety), ISO 14971 (risk management) and IEC 62304 (software) | Keep design history and risk files from early on; treat the current work as research-only until a regulatory strategy exists |

## Next steps

- [ ] Complete a structured literature review to confirm the gap (Section 2)
- [ ] Choose the open-source hand platform (Brunel vs. InMoov vs. HACKberry)
- [ ] Draft the bill of materials and order sensors for benchtop tests
- [ ] Define the object set and grasp taxonomy for the ML model
- [ ] Define thermal and electrical safety limits
- [ ] Contact the ethics board / IRB about requirements for the able-bodied study
