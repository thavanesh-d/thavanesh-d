<div align="center">

<img src="./assets/hero-chip.gif" width="100%" alt="Animated 3D-style ESP32 engineering hero"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=900&color=00D9FF&center=true&vCenter=true&width=850&lines=Embedded+Systems+%7C+Robotics+%7C+IoT;Engineering+hardware+that+senses%2C+thinks+and+acts;ESP32+%7C+Embedded+C+%7C+PCB+Design;Exploring+VLSI%2C+TinyML+and+Edge+AI;Learn.+Build.+Debug.+Engineer." alt="Animated engineering tagline"/>

<a href="https://github.com/thavanesh-d"><img src="https://img.shields.io/badge/GitHub-thavanesh--d-111827?style=for-the-badge&logo=github"/></a>
<a href="https://www.linkedin.com/in/thavanesh-d-394723358/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/></a>
<img src="https://komarev.com/ghpvc/?username=thavanesh-d&style=for-the-badge&color=00BCD4&label=PROFILE+VIEWS"/>

**I design embedded systems that sense, compute and act — connecting electronics, firmware and intelligent control.**

</div>

---

## `01 / BIO`

### Thavanesh Dhanabalan
**B.E. Electronics and Communication Engineering | K.S. Rangasamy College of Technology**

I am an Electronics and Communication Engineering undergraduate focused on Embedded Systems, Robotics and IoT. I enjoy turning engineering concepts into working prototypes — from sensor interfacing and firmware development to control systems, circuit debugging and PCB design.

My work is driven by practical experimentation: understanding how a system behaves, identifying why it fails, and improving it through measurement and iteration.

**Academic snapshot**

| Field | Details |
|---|---|
| Degree | B.E. Electronics and Communication Engineering |
| Institution | K.S. Rangasamy College of Technology, Tamil Nadu |
| CGPA | 9.3 (update when your latest result changes) |
| Core interests | Embedded Systems, Robotics, IoT, Electronics |
| Exploring | VLSI, TinyML, Edge AI, Networking and Cybersecurity |

## `02 / ENGINEERING FOCUS`

<img src="./assets/chip-3d.svg" width="100%" alt="Animated SVG microcontroller illustration"/>

- **Embedded firmware:** C, Embedded C, C++, ESP32 and Arduino.
- **Robotics & control:** PID control, sensor calibration, motor drivers and IMU-based systems.
- **IoT:** Wi-Fi connectivity, Blynk dashboards, telemetry and alerts.
- **Hardware design:** KiCad schematic capture, footprints, PCB layout and power regulation.
- **Computer vision:** Python, OpenCV and MediaPipe.
- **Digital design:** Verilog fundamentals; developing further in VLSI and RTL design.

## `03 / TECH STACK`

<p align="center">
<img src="https://skillicons.dev/icons?i=c,cpp,python,arduino,raspberrypi,opencv,git,github,vscode,linux,ubuntu,firebase,mongodb,html,css,js&theme=dark&perline=8" alt="Technology icons"/>
</p>

| Domain | Tools and technologies |
|---|---|
| Firmware | C, Embedded C, C++, Arduino IDE, PlatformIO |
| Controllers | ESP32, Arduino Nano |
| Robotics | PID, MPU6050, TB6612FNG, DC motors, IR arrays |
| Protocols | UART, I2C, SPI, Wi-Fi |
| PCB | KiCad, Altium (learning / using as applicable) |
| IoT | Blynk, Firebase, Telegram Bot |
| Vision | Python, OpenCV, MediaPipe |
| Digital design | Verilog HDL |
| Environment | VS Code, Git, GitHub, WSL Ubuntu |

## `04 / FEATURED PROJECTS`

### PETTA 2.0 — PID Line Following Robot

<img src="./assets/linebot-3d.svg" width="100%" alt="Animated line follower robot illustration"/>

An autonomous line-following robot built around sensor feedback and PID-based motor control.

- PID correction using proportional, integral and derivative terms.
- Wi-Fi-based live tuning interface.
- Sensor calibration, junction handling and navigation logic.
- Gap recovery and U-turn behaviour in the developed navigation logic.
- **Achievement:** First Prize, Evitron 2k26, Mahendra Engineering College (team project).

**Stack:** ESP32 · IR sensor array · PID · TB6612FNG · Embedded C

### Self-Balancing Robot

<img src="./assets/balancer-3d.svg" width="100%" alt="Animated self balancing robot illustration"/>

A two-wheeled balancing platform using inertial sensing and closed-loop motor correction.

- MPU6050 accelerometer and gyroscope integration.
- Tilt estimation and sensor-fusion fundamentals.
- PID balancing control.
- ESP32 motor-control and power-management integration.

**Stack:** ESP32 · MPU6050 · TB6612FNG · PID · Embedded C

### WEEDGUARD — Smart Agriculture

A computer-vision-assisted agricultural safety concept combining a camera-based detection workflow with an ESP32 safety controller.

- Image-processing / weed-detection workflow.
- ESP32 safety-control architecture.
- MPU6050 and distance sensing.
- OLED, buzzer and LED alerts.

**Stack:** Python · OpenCV · ESP32 · MPU6050 · Distance sensor

### Smart Plant Monitoring & Irrigation

An IoT plant-care prototype monitoring environmental conditions and controlling irrigation.

- Soil-moisture-based pump control.
- Temperature, humidity and light monitoring.
- Remote telemetry and control through Blynk.

**Stack:** ESP32 · DHT11 · LDR · Soil moisture sensor · Relay · Blynk

### Air Writing & Hand Gesture Recognition

A laptop-camera computer-vision project exploring fingertip tracking, virtual drawing and hand gesture input.

- Hand landmark detection with MediaPipe.
- Finger tracking and virtual canvas.
- Gesture-to-character interaction.

**Stack:** Python · OpenCV · MediaPipe

### Milk Quality & Mastitis Detection Prototype

A prototype exploring CMT-based observation of abnormal milk samples, conductivity measurements and temperature display.

- CMT-based sample classification workflow.
- Conductivity sensing exploration.
- Temperature monitoring and OLED status display.

**Stack:** ESP32 · Conductivity sensing · Temperature sensor · OLED

### Smart Water Tank & Leakage Monitor

An ESP32-based water monitoring concept with power conversion and custom PCB development.

**Stack:** ESP32 · Sensors · LM2596 buck converter · KiCad

## `05 / OTHER ENGINEERING BUILDS`

| Project | Focus | Stage |
|---|---|---|
| AeroShield Smart Helmet | Safety sensing, GPS and Telegram SOS concept | Exploration |
| Hand Tremor Stabilization Spoon | IMU and servo-based stabilization concept | Exploration |
| BinCredible Smart Bin | Waste segregation and Edge Impulse concept | In progress |
| Smart Hostel Room Monitor | Environmental sensing and automation | Exploration |
| Smart Lab Safety Monitor | Gas, flame and climate monitoring | Exploration |
| Solar Tracker | LDR-based solar positioning | Exploration |
| Laser Anti-Theft System | Intrusion detection and alerts | Exploration |

## `06 / CONTROL SYSTEMS`

A feedback loop is central to my robotics work:

```mermaid
flowchart LR
    A[Setpoint] --> B[Error]
    B --> C[PID Controller]
    C --> D[Motor Driver]
    D --> E[Robot]
    E --> F[IR / IMU Sensors]
    F -->|Feedback| B
```

```cpp
// Simplified PID illustration
float computePID(float setpoint, float measured) {
    float error = setpoint - measured;
    integral += error * dt;
    float derivative = (error - previousError) / dt;
    previousError = error;

    return Kp * error + Ki * integral + Kd * derivative;
}
```

*Production controllers also need output saturation, integral windup protection, sensor filtering and a stable sampling interval.*

## `07 / CURRENT ROADMAP`

```mermaid
flowchart TD
    A[Programming Foundations] --> B[Embedded C]
    B --> C[ESP32 & Peripherals]
    C --> D[UART / I2C / SPI]
    D --> E[IoT & Cloud]
    E --> F[PCB Design]
    F --> G[RTOS]
    G --> H[Verilog & RTL]
    H --> I[VLSI]
    I --> J[TinyML & Edge AI]
```

**Current priorities**
- Strengthen Embedded C, C++ and DSA.
- Improve practical networking fundamentals.
- Develop stronger PCB design and debugging skills.
- Progress in Verilog, SystemVerilog and VLSI.
- Explore RTOS, TinyML and Edge AI through practical work.

## `08 / GITHUB ANALYTICS`

<div align="center">
<img width="49%" src="https://github-readme-stats.vercel.app/api?username=thavanesh-d&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub stats"/>
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=thavanesh-d&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
<br/><br/>
<img width="75%" src="https://streak-stats.demolab.com?user=thavanesh-d&theme=tokyonight&hide_border=true" alt="Contribution streak"/>
<br/><br/>
<img width="95%" src="https://github-profile-trophy.vercel.app/?username=thavanesh-d&theme=algolia&no-frame=true&no-bg=true&column=7" alt="GitHub trophies"/>
</div>

## `09 / CONNECT`

<div align="center">

**Open to internships, engineering collaborations and embedded / IoT / robotics projects.**

<a href="https://github.com/thavanesh-d"><img src="https://img.shields.io/badge/GitHub-Explore_My_Work-181717?style=for-the-badge&logo=github"/></a>
<a href="https://www.linkedin.com/in/thavanesh-d-394723358/"><img src="https://img.shields.io/badge/LinkedIn-Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin"/></a>

### LEARN → DESIGN → BUILD → DEBUG → INNOVATE

</div>
