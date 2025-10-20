# Cubotino — Rubik's Cube Solving Robot (Raspberry Pi + Python)

> An advanced version of the *Cubotino* robotic system for solving a Rubik's Cube.  
> This project focuses on creating a **small**, **simple**, **fully 3D-printable**, and **autonomous** robot using Raspberry Pi and Python.

---

## Project Description
Cubotino is a compact robot designed to solve a 3×3 Rubik’s Cube using:
- **Computer Vision** (OpenCV + camera)
- **Servo motors**
- **A Raspberry Pi microcontroller**

The robot is built for **simplicity**, **low cost**, and **educational use**.  
Average solving time: ~90 seconds for a scrambled cube.

---

## Features
- Vision-based cube state detection (OpenCV)
- Real-time cube solving using the Kociemba algorithm
- Automated servo control to manipulate the cube
- 3D-printed frame (13 printed parts)
- TFT display + touch sensor
- Fully autonomous operation after boot
- Optional GUI input using Tkinter

---

## System Architecture
```

Cubotino/
├─ src/                  # Source code (Python scripts)
│   ├─ Cubotino_T.py                # Main script
│   ├─ Cubotino_T_moves.py         # Translates solutions into movements
│   ├─ Cubotino_T_servos.py        # Servo control
│   ├─ Cubotino_T_display.py       # TFT display
│   ├─ Cubotino_T_set_picamera_gain.py
│   └─ JSON configuration files
├─ assembly/            # 3D printed parts (SolidWorks/STL)
├─ connections_board/   # Electronics and wiring
├─ doc/                 # Documentation and diagrams
├─ .gitignore
└─ README.md

````

---

## Hardware Components
| Component                        | Description                           |
|-----------------------------------|----------------------------------------|
| Raspberry Pi 4                    | Main controller                       |
| Raspberry Pi Camera 5MP          | Cube face scanning                    |
| 2 × Servo motors                 | Top & bottom rotation                 |
| TFT Display (1.77", SPI)         | Visual feedback                       |
| Touch sensor                     | Start/stop interface                  |
| 3D printed parts                 | Frame and support (553g total)        |
| Power supply                     | 2× phone chargers (1A + 2A) or 3A USB-C|

---

## Software Stack
- **Language:** Python 3.9
- **Computer Vision:** OpenCV
- **Solver:** Kociemba algorithm
- **GUI:** Tkinter
- **Hardware control:** RPi.GPIO, servos
- **Platform:** Raspberry Pi OS

---

## Installation & Setup

### 1. Install Raspberry Pi OS
- Flash the OS to the SD card and boot the Raspberry Pi.
- Run:
```bash
sudo apt-get -y update
sudo apt-get -y dist-upgrade
sudo reboot
````

### 2. Configure the system

* Change default password
* Set keyboard to AZERTY (if needed)
* Enable camera, SPI, I2C

### 3. Install required libraries

```bash
pip install opencv-python kociemba numpy pillow getmac
```

### 4. Run the robot

```bash
python3 Cubotino_T.py
```

The main script starts the camera, analyzes the cube, solves it using Kociemba, and moves the servos accordingly.

---

## Testing & Calibration

* Use `Cubotino_T_servos_GUI.py` to test servo movements before running the full solver.
* Adjust servo angles to the intermediate position.
* Check camera stream with `libcamera-hello`.

---

## How It Works

1. Capture cube faces with Pi Camera.
2. Detect colors and build cube state using OpenCV.
3. Solve using **Kociemba two-phase algorithm**.
4. Translate solution into servo movements (Spin, Rotate, Flip).
5. Execute movements to solve the cube.
6. Log each solution into a text file.

---

## Alternative Solution B

If the camera fails, the GUI allows manual entry of cube states via Tkinter.
The Kociemba solver is then used to compute the solution, and the robot executes the moves.

---

## Future Improvements

* Replace Raspberry Pi with ESP microcontroller for lower power.
* Improve color detection with AI-based classification.
* Solve twisted cubes.
* Speed optimization of movement sequences.

---

## Author & Credits

This project is based on the original work of Andrea Favero — the creator of Cubotino
All the design, code, and concept belong to him .

I personally:

* Printed and assembled the robot
* Configured the electronics and software
* Documented the implementation as part of my academic work
* Tested and calibrated the system

This repository is not a new version of Cubotino, but my personal implementation and documentation of Andrea Favero’s amazing open-source project.)
