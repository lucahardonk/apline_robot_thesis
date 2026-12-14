# ALPINE Climbing Robot: Mechatronic Design (Bachelor's Thesis)

My Bachelor's thesis at the University of Trento: the mechatronic design of ALPINE, a rope-assisted robot that jumps along steep mountain walls while two motorised winches hold it on ropes.

![Type: University thesis](https://img.shields.io/badge/Type-University%20thesis-blue)
![Status: Working prototype](https://img.shields.io/badge/Status-Working%20prototype-orange)
![Category: Robotics](https://img.shields.io/badge/Category-Robotics-red)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?logo=ros&logoColor=white)
![ODrive](https://img.shields.io/badge/ODrive%20Pro-lightgrey)
![Fusion 360](https://img.shields.io/badge/Fusion%20360-F58025?logo=autodesk&logoColor=white)
![Pneumatics](https://img.shields.io/badge/Pneumatics-lightgrey)

![ALPINE Robot poster: the jumping body hanging from two winch ropes on a mountain wall](project_poster.png)

▶️ [Watch ALPINE presented at the IROS conference](https://www.youtube.com/watch?v=ANr4rr6-7jc) · ▶️ [ALPINE paper video](https://www.youtube.com/watch?v=FqsREaoe-28)

📄 [Read the full thesis (PDF)](docs/Luca_Hardonk_thesis.pdf) · 🏔️ [Official project organisation: alpine-robot](https://github.com/alpine-robot)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [The code](#code)
- [File guide](#files)
- [Project photos](#photos)
- [Videos](#videos)
- [Hardware and components](#hardware)
- [Authors and contributions](#authors)
- [Future work](#future)
- [Links and references](#links)

<a id="project-description"></a>
## 🎯 Project Description

**ALPINE** (*A cLimbing robot for oPerations In mouNtain Environments*) is a research project of the University of Trento, led by **Prof. Michele Focchi**. It is supported by the VRT foundation.

On mountain slopes, people still do dangerous jobs by hand: they remove unstable rocks, cut dangerous vegetation and install protective nets against landslides. ALPINE aims to do this work instead of people. The robot hangs from **two ropes** pulled by **two winches** anchored above it. It moves by **jumping off the wall** with a pneumatic leg while the winches control the ropes. Because it stays detached from the wall during the jump, it can pass over obstacles such as bushes and rocks.

My thesis, **"Mechatronics Design of the ALPINE Climbing Robot"** (Bachelor's degree in Computer, Communication and Electronic Engineering, academic year 2024/2025, supervisor Prof. Michele Focchi), turned the concept from the ALPINE paper into the **first working physical prototype**. I worked on the mechanics, the electronics and the low-level software of both the winches and the robot body.

This was a great end-of-study project. It combined everything I learned in these years in one build: mechanical engineering, CAD modelling, embedded programming, power electronics, pneumatics and control theory.

Later, **Andrea Dalla Villa** extended the project with proper **attitude control** in his own thesis.

**Requirements for the prototype** (from the thesis):

| # | Requirement |
| --- | --- |
| R1 | Support heavy payloads and stay still on vertical walls for long periods **without using energy** |
| R2 | Move quickly by combining jumps with lateral and vertical movements |
| R3 | Pass over obstacles (bushes, rocks) by staying detached from the wall during motion |
| R4 | Land in a controlled way that absorbs the impact, so that maintenance work is possible |
| R5 | As a first prototype, weigh **at most 5 kg** for safe handling and testing |

<a id="operation"></a>
## ⚙️ How It Works

1. **Two winches** are fixed at the top of the wall. Each one winds a rope that holds the robot from one side. By changing rope length and tension, the winches move the robot left, right, up and down.
2. **The ropes also carry the power.** The robot has no heavy battery on board. 36 V travels from the winches down a custom conductive rope to the body. This keeps the robot light and agile.
3. **The pneumatic leg jumps.** A small air tank feeds a piston. Two servo valves let air in to push the robot off the wall. During landing, they let air out so the leg works as a damper instead of bouncing.
4. **The body keeps its pitch.** A linear actuator moves a control rope to keep the leg perpendicular to the wall (within about ±10°). This makes landings stable.
5. **Sensors tell where the robot is.** An encoder on each winch measures how much rope has gone out. A second IMU on the rope measures its angle. Together they give the robot's position.
6. **A host PC running ROS 2** sends commands and receives telemetry. It talks to the winches over USB and to the robot body over a wireless ESP-NOW link.
7. **Brakes keep it safe.** When the robot is still, each winch locks its drum with a mechanical brake. The robot then hangs with no power used. If the power fails, the brake closes by itself.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Autodesk Fusion 360 | CAD of winch and robot body | Designed both assemblies and the 3D-printed parts |
| 2040 / 2020 aluminium extrusions | Winch frame (2040) and body chassis (2020) | Chose the profiles and designed the joints and brackets |
| ODrive M8325S 100 KV motor + ODrive Pro | Winch actuation, torque control | Sized the motor from the jump simulations (≥ 6.5 Nm, up to 3000 RPM, ≥ 700 W) and integrated it |
| ODrive Regen Clamp + 2 Ω shunt | Dissipates energy when the motor acts as a generator | Included it in the winch power design |
| Synchronous roller + 600 PPR encoder | Measures rope displacement independently of the drum winding | Designed the roller and the variable gear-ratio computation |
| Linear-actuator disc brake | Holds the rope with no power, fail-safe | Designed the brake, the relay H-bridge and the backup battery |
| Custom conductive rope | Carries the load and the 36 V power | Developed the hybrid PET + copper rope; load and creep tests |
| ESP32 | Winch controller, onboard body controller, wireless dongle | Wrote the firmware for all three |
| ESP-NOW | Wireless link between host and robot body (~100 Hz) | Built the dongle-to-ROS 2 bridge |
| ROS 2 | High-level interface on the host PC | Wrote the winch telemetry node and the dongle node |
| Movella IMUs (×2) | Body orientation and rope angle | Integrated them over RS232 → TTL |
| Pneumatic cylinder + servo valves | Jumping leg and landing damper | Sized the piston and tubing, built the pneumatic circuit |
| BTS7960 H-bridge + linear actuator | Pitch control | Implemented the PID pitch controller |

### 🔍 Engineering Spotlight: the rope that carries the power

**Why I used it:** a battery on board would make the robot heavy and slow, and the jumps less agile. So the power comes from the winches, through the same ropes that hold the robot. A zinc-coated steel wire was tried first: it is strong, but about 42 times less conductive than copper, so it lost too much voltage and heated up. Pure copper conducts well but cannot handle the load and the continuous bending.

**Implementation:** I developed a **hybrid rope**, which was later patented. A flexible **22 AWG silicone-insulated copper wire** (rated up to 30 A) runs inside an expandable **PET braided sleeve**. The sleeve carries all the load, while the copper inside stays stress-free. On the winch, the copper ends in an **electrically insulated aluminium shaft**, isolated by a 3D-printed dielectric shield, which passes the power to the rotating drum.

**Tests:**
- **Load test:** the rope held the **500 N** design load with no measurable electrical degradation.
- **Creep test:** a 1 m piece of rope held **10 kg** for 6, 12, 24 and 36 h and stretched **less than 1 mm**.

### 🔍 Engineering Spotlight: measuring the rope without a spooling system

**Why I used it:** when rope winds on a drum in many layers, the effective radius keeps changing. This makes it hard to know how much rope is out, and how much force the motor puts on it. Industrial winches solve this with complex spooling mechanisms or thickness sensors.

**Implementation:** a separate **synchronous roller** at the top of the winch has a **600 PPR encoder**. Rope length and speed are measured directly from that roller, whatever the winding on the drum. By comparing the roller speed with the motor speed, the software estimates the **variable gear ratio** in real time. From that ratio and the motor torque, it computes the real **rope force**. The roller also takes part of the rope load away from the motor drum.

### 🔍 Engineering Spotlight: friction estimation

To control rope force precisely, the friction in the winch must be known. I wrote a ROS 2 node (`friction_estimator.py`) that drives the motor through torque steps (0.75, 1.25 and 1.75 Nm) and records speed and torque at 200 Hz. It then fits a **Stribeck friction model** (stiction, Coulomb and viscous friction). The fit scans 200 candidate Stribeck velocities between 0.1 and 1.0 rad/s, with a linear least-squares fit for each.

The first identification captured the Coulomb and stiction effects but **not the viscous part**. The thesis lists what is needed before the model can be considered validated: compensating passive and inertial torques, and testing over a wider speed range.

<a id="structure"></a>
## 🔧 Project Structure

The system has two main subsystems connected to one host PC.

**1. Two symmetrical winch units (left "sx" and right "dx")**
- Mechanics: 2040 aluminium frame, M8325S motor, HTD-5M timing belt (1:1) to the drum, disc brake, synchronous roller with encoder, and a mechanical end stop. The end stop is a buoy-shaped part on the rope that blocks against the rollers when the rope is fully retracted, and it doubles as a calibration point.
- Electrical panel: external AC/DC supply giving a 36 V / 33 A bus to the ODrive Pro, a 12 V converter for logic and brake, and a 12 V 5 Ah backup lead-acid battery used only for the emergency brake. A diode prevents the battery from discharging back into the converter.
- Control: an ESP32 talks to the ODrive Pro over UART at 2 Mbaud and to the PC over USB.

**2. The ALPINE body (the jumping robot)**
- Chassis: 2020 aluminium extrusions with 3D-printed connectors and a protective "halo" (a roll cage around the electronics).
- Leg: 32 mm bore, 200 mm stroke pneumatic cylinder, supplied by a 200 bar air tank regulated down to 4.5 bar, with an inlet and an exhaust servo valve.
- Pitch: a linear actuator driven by a BTS7960 H-bridge, moving a control rope.
- Sensing: two Movella IMUs, one for the body and one for the rope.
- Power: 36 V from the ropes, a DC-DC step-down for the logic, and electrically isolated rope anchor points.

**Communication**

```
                     ┌──────────────── Host PC (ROS 2) ────────────────┐
                     │  winch telemetry nodes · dongle_node · planner   │
                     └───────┬──────────────┬───────────────┬──────────┘
                         USB │          USB │           USB │
                  ┌──────────┴──┐   ┌───────┴─────┐   ┌─────┴───────┐
                  │ ESP32 winch │   │ ESP32 winch │   │ ESP32 dongle│
                  │   left sx   │   │  right dx   │   └─────┬───────┘
                  └──────┬──────┘   └──────┬──────┘   ESP-NOW│ ~100 Hz
                    UART │ 2 Mbaud    UART │ 2 Mbaud  ┌───────┴────────┐
                  ┌──────┴──────┐   ┌──────┴──────┐   │ ESP32 onboard  │
                  │ ODrive Pro  │   │ ODrive Pro  │   │  ALPINE body   │
                  └─────────────┘   └─────────────┘   └────────────────┘
```

- The winches stream telemetry at **200 Hz**.
- The wireless link to the body runs at about **100 Hz**, the highest rate that was stable in both directions.
- ESP-NOW uses a fixed Wi-Fi channel and one dedicated pair of ESP32 boards for each link. A time-division scheme with several peers was tested, but it added too much latency.

<a id="code"></a>
## 💻 The Code

The code of the project lives in the official ALPINE organisation, [alpine-robot](https://github.com/alpine-robot). This repository presents my work; it does not duplicate that code.

**Embedded firmware: [alpine-robot/Climb_arduino](https://github.com/alpine-robot/Climb_arduino)**

| Firmware | What it does |
| --- | --- |
| [`firmware_arganello_json_setup/`](https://github.com/alpine-robot/Climb_arduino/tree/main/firmware_arganello_json_setup) | Winch ESP32 ("arganello" means winch in Italian). In the thesis version it runs a deterministic **200 Hz telemetry loop**: it queries a pre-compiled set of ODrive variables and sends them as one compact CSV line over USB. It also accepts text commands for the brake and for reading or writing ODrive parameters. The same firmware runs on both winches; the left and right ones are told apart by the board's serial ID. |
| [`climb_onboard_firmware/`](https://github.com/alpine-robot/Climb_arduino/tree/main/climb_onboard_firmware) | ALPINE body ESP32. It drives the two servo valves and the pitch motor, reads the two Movella IMUs and streams IMU telemetry over ESP-NOW at 100 Hz. Each telemetry record is a 23-field CSV line: timestamp plus quaternion, acceleration and angular rate for each IMU. It can be commanded over USB serial or over ESP-NOW. |
| [`dongle_espnow_ros2_bridge/`](https://github.com/alpine-robot/Climb_arduino/tree/main/dongle_espnow_ros2_bridge) | The "dongle": a USB-to-radio bridge between the host PC and the robot body over ESP-NOW. |

⚠️ The firmware has since been extended by the team, so the current `main` is not the exact thesis version. For example, the body firmware now also drives the EDF thrusters used for Andrea Dalla Villa's pitch/yaw attitude control. The behaviour described in this README is the one documented in my thesis.

**ROS 2 nodes (described in the thesis)**

- **Winch telemetry node.** This node turns the serial text protocol into ROS 2 topics and services, under the namespace `/winch/<id>/` (`sx` or `dx`).
  - It republishes the raw CSV and parses it into a custom `winchTelemetry` message.
  - It provides mode and brake services: `/set_idle`, `/set_closed_loop`, `/set_torque_mode`, `/set_velocity_mode`, `/set_position_mode`, `/set_brake` and `/set_initial_rope_position`.
  - It works in **rope quantities**: it estimates the variable gear ratio and computes rope force with gear-ratio and friction compensation. Rope force is commanded through `/winch/<id>/cmd_rope_force`. It also gives rope length (m) and speed (m/s).
  - This way, the optimal controller written by Ruben Malacarne can work only with rope force, length and speed.
- **`dongle_node.py`.** It publishes the body telemetry on `/alpine/telemetry` and provides the `/alpine/jump` service, which takes one float (the desired leg force) and starts a jump.
- **`friction_estimator.py`.** It runs the friction identification described [above](#technology).

**How a jump is executed on board (thesis version)**
1. The robot receives the desired leg force `F_leg` and computes the target acceleration from its known mass.
2. A **PID controls the inlet valve** so that the measured acceleration follows the target during the thrust.
3. In flight, the firmware watches the IMU for an **acceleration spike** along the leg axis, which means touchdown.
4. On touchdown, it runs an **open-loop exhaust-valve profile** (tuned experimentally) that releases the pressure gently, so the robot does not bounce back off the wall.

**Simulation and planning (by other team members)**
- The reference jumps used to size the hardware came from Prof. Focchi's MATLAB simulator, [mfocchi/climbing_robots2](https://github.com/mfocchi/climbing_robots2).
- The trajectory optimisation is in Ruben Malacarne's work: [Casadi_multijump](https://github.com/alpine-robot/Casadi_multijump) and [result_Bi_Level_Optimization](https://github.com/alpine-robot/result_Bi_Level_Optimization).

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`docs/Luca_Hardonk_thesis.pdf`](docs/Luca_Hardonk_thesis.pdf) | The full thesis (41 pages), with CAD drawings, electrical schematics, the pneumatic diagram, all calculations and the bibliography |
| [`project_poster.png`](project_poster.png) | The project poster |
| [`media/`](media) | Photos and videos of the prototype, the tests and the Maker Faire Rome demo |
| [Documentation_Climb](https://github.com/alpine-robot/Documentation_Climb) | The team's full documentation vault: BOM, winch and piston calculations, friction estimation, firmware notes and experimental results |

<a id="photos"></a>
## 🖼️ Project Photos

![CAD of the ALPINE body in Fusion 360](media/cad_alpine_body.jpg)

*The ALPINE body in Fusion 360: the piston leg in a T layout that balances the air tank at the back.*

![CAD of the winch in Fusion 360](media/cad_winch.jpg)

*The winch assembly in Fusion 360.*

![Winch close-up: drum, disc brake and ODrive](media/winch_drum_brake_odrive.jpg)

*Inside a winch: the 3D-printed drum with the disc brake, the belt drive and the ODrive motor driver on the aluminium frame.*

![Winch with rope wound on the drum](media/winch_rope_drum.jpg)

*The drum with the custom conductive rope wound on it.*

![Winch tested outdoors from a balcony](media/winch_outdoor_test.jpg)

*An outdoor winch test from a balcony.*

![Winch outdoor test, second view](media/winch_outdoor_test_2.jpg)

*The same outdoor test.*

![ALPINE body on the test wall](media/alpine_body_on_test_wall.jpg)

*The ALPINE body against the wooden test wall in the lab.*

![ALPINE body suspended in the lab](media/alpine_body_suspended_lab.jpg)

*The body hanging from the ropes in the lab.*

![Demo wall at Maker Faire Rome](media/maker_faire_demo_wall.jpg)

*The demo wall for Maker Faire Rome (University of Trento booth B12): the two winches at the top corners and the robot hanging between them.*

![ALPINE booth at Maker Faire Rome](media/maker_faire_booth.jpg)

*The ALPINE booth at Maker Faire Rome – The European Edition.*

![Visitors at the ALPINE booth](media/maker_faire_booth_visitors.jpg)

*Visitors at the ALPINE booth.*

<a id="videos"></a>
## 🎬 Videos

- ▶️ [Jump test on the lab wall](media/jump_test_lab_wall.mp4)
- ▶️ [Winches and robot body in the lab](media/winches_and_body_lab.mp4)
- ▶️ [Winch test with current measurement on the multimeter](media/winch_current_measurement.mp4)
- ▶️ [Winch drum test outdoors](media/winch_drum_outdoor_test.mp4)

**On YouTube**

- ▶️ [Video of the ALPINE robot presented at the IROS conference](https://www.youtube.com/watch?v=ANr4rr6-7jc)
- ▶️ [ALPINE: A cLimbing robot for oPerations In mouNtain environmEnts (paper video)](https://www.youtube.com/watch?v=FqsREaoe-28)

<a id="hardware"></a>
## 🧩 Hardware and Components

Values below are taken from the thesis.

| Component | Quantity | Function |
| --- | ---: | --- |
| ODrive M8325S 100 KV BLDC motor (onboard absolute encoder) | 2 | Winch motor, one per winch |
| ODrive Pro motor driver | 2 | Closed-loop motor control |
| ODrive Regen Clamp with 2 Ω shunt resistor | 2 | Dissipates regenerative energy |
| HTD-5M timing belt drive, 1:1 | 2 | Motor to drum |
| 600 PPR incremental encoder on synchronous roller | 2 | Rope displacement measurement |
| 12 V linear actuator (1500 N holding force, non-back-drivable) + disc brake | 2 | Fail-safe rope brake |
| Relay H-bridge (2 relays) | 2 | Brake actuator control |
| 12 V 5 Ah lead-acid battery | 2 | Emergency power for the brake |
| AC/DC supply, 36 V / 33 A bus | – | Main power, sent to the robot through the ropes |
| ESP32 | 4 | 2 winch controllers, 1 onboard controller, 1 ESP-NOW dongle |
| Custom PET-sleeve rope with 22 AWG copper conductor | 2 | Load-bearing and power-carrying rope |
| Pneumatic cylinder, 32 mm bore, 200 mm stroke | 1 | Jumping leg and landing damper |
| Compressed air tank, 200 bar, with regulator to 4.5 bar | 1 | Air supply for the leg |
| Servo valves (inlet and exhaust) | 2 | Shape the chamber pressure for thrust and damping |
| Tubing, 6.5 mm ID / 10 mm OD | < 0.5 m | Pneumatic connections |
| Movella IMU + RS232-to-TTL converter | 2 | Body orientation and rope angle (100 Hz) |
| Linear actuator + BTS7960 H-bridge | 1 | Pitch control |
| DC-DC step-down converter | 1 | Logic power on the robot body |
| 2040 and 2020 aluminium extrusions, 3D-printed parts | – | Winch frames and body chassis |

**Some numbers from the design calculations**
- The worst case was sized for a 10 kg robot (the target prototype is 5 kg), using simulated jumps in many directions.
- The winch motor needs at least 6.5 Nm, up to 3000 RPM and at least 700 W.
- The leg needs 280 N of thrust. The 32 mm bore was the smallest standard cylinder size that exceeds this at 4.5 bar.
- Servo valves replaced solenoid valves, because landing needs pressure control faster than 20 Hz to give a critically damped leg.

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** — Mechatronic design of the first ALPINE prototype (my Bachelor's thesis):
  - mechanical design of the winches and the robot body;
  - motor sizing and the variable gear-ratio method;
  - the conductive rope and its tests;
  - the winch and body electronics;
  - the pneumatic leg;
  - the ESP32 firmware (winch, onboard, dongle);
  - the ROS 2 winch telemetry and dongle nodes;
  - friction estimation.
- **Prof. Michele Focchi** — Thesis supervisor and ALPINE team leader. He wrote the MATLAB simulator used for the reference jumps.
- **Prof. Luigi Palopoli** — Thanked in the thesis for his guidance and for making the project possible.
- **Ruben Malacarne** — Teammate. He developed the offline jump-trajectory optimisation and the optimal control, and co-authored the winch drawing.
- **Andrea Dalla Villa** — Later expanded the project with proper attitude control in his thesis, *Orientation Control and Experimental Integration of the ALPINE Climbing Robot* (2026): a six-EDF attitude-control subsystem, pitch and yaw control, winch homing and real-robot jump execution.

<a id="future"></a>
## 🔭 Future Work

- **What I'd add:** active stabilisation in flight. My prototype could not control its orientation during the jump, so it could tip over on landing. Propellers and cold-gas thrusters were considered and partly tested but did not fit the time and budget. A gyroscopic wheel was also explored, but it needs about 30,000 RPM, extra tilting mechanisms and more mass. Andrea Dalla Villa's thesis later added a six-EDF attitude-control system.
- **What I'd do differently:**
  - Moving from the concept to a real prototype showed that some parts were overcomplicated. The articulated landing mechanism from the original paper was replaced by **one piston leg** that does both the jump and the landing.
  - The landing damping is still open-loop and should become closed-loop.
  - The friction model needs better experiments to capture the viscous friction.

<a id="links"></a>
## 🔗 Links and References

- 🏔️ Official project organisation: [github.com/alpine-robot](https://github.com/alpine-robot)
- 🎓 My thesis: [Mechatronic Design of the ALPINE robot](https://github.com/mfocchi/mfocchi.github.io/blob/master/_data/thesis/Luca_Hardonk_thesis.pdf) (also in [`docs/`](docs/Luca_Hardonk_thesis.pdf))
- 📝 Paper: Focchi M., Del Prete A., Fontanelli D., Frego M., Peer A., Palopoli L., [*ALPINE: A climbing robot for operations in mountain environments*](https://www.sciencedirect.com/science/article/pii/S0921889025000855), Robotics and Autonomous Systems, vol. 190, 2025
- 📝 Patent: [Climbing Robot System](https://www.knowledge-share.eu/en/patents/climbing-robot-system)
- 🎓 Andrea Dalla Villa's thesis: [Orientation Control and Experimental Integration of the ALPINE Climbing Robot](https://github.com/AndreaDallaVilla/Bachelor-thesis/blob/main/Dalla_Villa_Andrea_Bachelor26-1.pdf)
- 🌐 [IDRA Lab, University of Trento](https://idra-lab.github.io/research/field/)
