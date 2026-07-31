# Arduino Underwater Obstacle Detector

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?logo=arduino)
![Language](https://img.shields.io/badge/Language-C++-00599C?logo=cplusplus)
![Sensor](https://img.shields.io/badge/Sensor-HC--SR04-blue)
![Display](https://img.shields.io/badge/Display-16x2_LCD-success)
![Status](https://img.shields.io/badge/Status-Completed-success)

An **Arduino UNO-based underwater obstacle detection system** developed as a first-year engineering project. The system uses an **HC-SR04 ultrasonic sensor** to detect nearby underwater obstacles and displays the measured distance on a **16×2 LCD**, providing a simple proof-of-concept for underwater obstacle detection.

---

## Overview

Underwater navigation presents unique challenges due to limited visibility and the difficulty of detecting nearby obstacles. This project demonstrates a basic underwater obstacle detection system using ultrasonic sensing technology.

The Arduino continuously measures the distance to nearby objects using an ultrasonic sensor and displays the measured distance on a 16×2 LCD. The project was developed as an introductory embedded systems application to understand sensor interfacing, real-time measurement, and Arduino programming.

---

## Motivation

The objective of this project was to explore the application of ultrasonic sensing for underwater obstacle detection while gaining practical experience in embedded systems development.

The project also served as an introduction to:

- Embedded system design
- Sensor interfacing
- Distance measurement
- Arduino programming
- LCD interfacing
- Prototype development

---

## Features

- Underwater obstacle detection
- Distance measurement using ultrasonic sensing
- Real-time distance display
- Arduino UNO based implementation
- 16×2 LCD user interface
- Proof-of-concept prototype

---

## Hardware Used

| Component | Purpose |
|-----------|---------|
| Arduino UNO | Main controller |
| HC-SR04 Ultrasonic Sensor | Distance measurement |
| 16×2 LCD | Displays measured distance |
| Connecting Wires | Circuit connections |
| Power Supply | System power |

---

## Working Principle

The system continuously transmits ultrasonic pulses through the HC-SR04 sensor. After the transmitted pulse reflects from a nearby obstacle, the sensor measures the echo return time.

The Arduino calculates the distance based on the measured echo time and displays the calculated distance on the LCD.

The process repeats continuously, enabling real-time obstacle monitoring.

---

## System Workflow

```text
Start
   │
   ▼
Initialize Arduino
   │
   ▼
Trigger Ultrasonic Sensor
   │
   ▼
Receive Echo Signal
   │
   ▼
Calculate Distance
   │
   ▼
Display Distance on LCD
   │
   ▼
Repeat
```

---

## Applications

Some potential applications include:

- Underwater obstacle detection
- Educational embedded systems projects
- Marine robotics
- Autonomous underwater vehicles (AUVs)
- Basic underwater navigation systems
- Research prototypes

---

## Limitations

As discussed in the project report, the prototype has several limitations:

- Limited sensing range
- Dependence on a single ultrasonic sensor
- Intended primarily as a proof-of-concept
- Suitable for educational and experimental purposes

---

## Future Improvements

Possible future enhancements include:

- Multiple ultrasonic sensors for wider coverage
- Improved underwater enclosure
- Longer detection range
- Wireless communication
- Data logging
- Integration with autonomous underwater vehicles
- Enhanced obstacle classification

---

## Project Documentation

A detailed project report describing the objectives, methodology, hardware implementation, results, and conclusions is included in this repository.

📄 **Project Report**

- [Underwater Obstacle Detector Report](docs/underwater-obstacle-detector-report.pdf)

---

## Source Code

The original Arduino firmware for this first-year engineering project is no longer available.

This repository has been created to preserve the project documentation and demonstrate the overall system design and implementation methodology.

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Arduino Programming
- Embedded Systems
- Ultrasonic Sensor Interfacing
- LCD Interfacing
- Distance Measurement
- Hardware Prototyping
- Electronic Circuit Design
- Technical Documentation

---

## Repository Structure

```text
Arduino-Underwater-Obstacle-Detector/
│
├── code/
│   └── SOURCE_CODE_NOT_INCLUDED.md
│
├── docs/
│   └── underwater-obstacle-detector-report.pdf
│
├── README.md
├── LICENSE
└── .gitignore
```

---

## Note

This project was completed as a **first-year engineering team project** at **Pune Institute of Computer Technology (PICT)**.

The attached report is the original academic submission and therefore includes the names of all team members.

---

## Author

**Akshay Patankar**

Bachelor of Engineering (Electronics & Telecommunication)

Honours in Artificial Intelligence & Machine Learning

Pune Institute of Computer Technology (PICT)

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for more information.