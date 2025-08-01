# Eyes for Blind: Ultrasonic Obstacle Detection System

## 📄 Overview

**Eyes for Blind** is an innovative obstacle detection system developed as a lab project for the *Introduction to Electrical Engineering Lab (EEE 102)* at **Green University of Bangladesh**. Utilizing an Arduino UNO and an HC-SR04 ultrasonic sensor, this system functions as a sonar-based solution to assist visually impaired individuals and enhance safety in industrial environments by detecting obstacles and triggering alerts.

---

## 🎯 Objectives

- Detect obstacles in real-time using ultrasonic sensors.
- Provide audible or tactile alerts (via buzzer/vibrator) to warn users of nearby objects.
- Prevent accidents in industrial workplaces by automatically shutting down machinery when obstacles are detected.
- Offer a low-cost, efficient solution to aid visually impaired individuals in navigation.
- Create an accessible and user-friendly prototype using open-source hardware.

---

## 🚀 Features

- 🔍 **Real-Time Obstacle Detection** – Uses ultrasonic waves to detect objects within a 50 cm range.
- 🚨 **Alert System** – Triggers a buzzer or vibrator to notify users of obstacles.
- 🔋 **Energy Efficient** – Operates with minimal power consumption via Arduino UNO.
- 📦 **Cost-Effective Design** – Built with affordable and widely available components.
- 📟 **Versatile Applications** – Supports navigation for the visually impaired and safety in industrial settings.

---

## ⚙️ Components Used

- ✅ **Arduino UNO** – Microcontroller board for processing sensor data.
- ✅ **HC-SR04 Ultrasonic Sensor** – Detects obstacles using ultrasonic waves.
- ✅ **Buzzer or Vibrator** – Provides audible or tactile feedback.
- ✅ **LED** (optional, for visual indication).
- ✅ **Resistors** (as needed for circuit stability).
- ✅ **Power Supply** (5V via USB or battery).
- ✅ **Breadboard** or PCB.
- ✅ **Connecting Wires**.

---

## 🛠️ Circuit Description

- The **HC-SR04 ultrasonic sensor** is connected to the Arduino UNO:
  - **Trigger Pin**: Connected to Arduino pin 9 (output).
  - **Echo Pin**: Connected to Arduino pin 10 (input).
  - **VCC**: Connected to 5V power supply.
  - **GND**: Connected to ground.
- A **buzzer or vibrator** is connected to Arduino pin 13 to provide alerts.
- The sensor emits ultrasonic waves, measures the time for the echo to return, and calculates the distance to obstacles.
- If an object is detected within 50 cm, the buzzer/vibrator is activated.

> 📄 Detailed circuit diagram is available in the `docs/circuit_diagram.pdf` file.

---

## 🔋 Power Supply

- Operates on **5V DC**, provided via:
  - USB connection to a computer.
  - External 5V battery or AC-to-DC adapter.

---

## 🧪 Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/IrfanTech-X/EyesForBlind.git


2. **Assemble the Hardware**:
   - Connect the HC-SR04 sensor to the Arduino UNO as described in the circuit description.
   - Attach the buzzer/vibrator to pin 13 and ground.
   - Verify all connections using the circuit diagram in `docs/circuit_diagram.pdf`.

3. **Install Software**:
   - Download and install the [Arduino IDE](https://www.arduino.cc/en/software).

4. **Upload Code**:
   - Open the `src/EyesForBlind.ino` file in the Arduino IDE.
   - Connect the Arduino UNO to your computer via USB.
   - Upload the code to the Arduino.

5. **Test the System**:
   - Power on the Arduino.
   - Place objects within 50 cm of the sensor to verify buzzer/vibrator activation.

---

## 🔧 How to Use

1. Power on the Arduino UNO.
2. The HC-SR04 sensor will continuously emit ultrasonic waves and measure distances.
3. If an object is detected within 50 cm, the buzzer/vibrator will activate to alert the user.
4. Monitor distance readings via the Serial Monitor in the Arduino IDE (set to 9600 baud).
5. For visually impaired users, wear the device (e.g., as a helmet) to receive alerts while navigating.
6. For industrial use, configure the system to trigger a machine shutdown when obstacles are detected.

---

## 📜 License

This project is released under the [MIT License](LICENSE).

---

## 📬 Contact

**Irfan Ferdous Siam**  
🎓 BSc in CSE, Green University of Bangladesh  
📧 Email: [siamtalukdar3@gmail.com](mailto:siamtalukdar3@gmail.com)  
🔗 LinkedIn: [linkedin.com/in/irfan-ferdous-siam](https://linkedin.com/in/irfan-ferdous-siam)  
💻 GitHub: [github.com/IrfanTech-X](https://github.com/IrfanTech-X)

**Taufiq Zahan Tushar**  
🎓 BSc in CSE, Green University of Bangladesh  
📧 Email: [toufiqtushar99@gmail.com](mailto:toufiqtushar99@gmail.com)  
🔗 LinkedIn: [linkedin.com/in/toufiq-zahan-tushar](https://www.linkedin.com/in/toufiq-zahan-tushar)  
💻 GitHub: [github.com/ToufiqTushar](https://github.com/ToufiqTushar)
