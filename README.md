# Simple Food Delivery Robot

A low-cost autonomous food delivery robot capable of following a predefined line path, detecting tables using ultrasonic sensors, and delivering food to selected destinations through Bluetooth commands.

The robot combines manual order selection with autonomous navigation, making it suitable for restaurant automation, cafeteria demonstrations, robotics competitions, and educational projects.

Orders are transmitted wirelessly via Bluetooth, and the robot automatically delivers food to the selected table while following a line-marked route.

---

# 🚀 Project Overview

This project demonstrates an autonomous food delivery system where restaurant staff can select destination tables using Bluetooth commands.

After receiving an order, the robot:

* Starts autonomous navigation
* Follows a predefined line path
* Detects table locations
* Verifies delivery destination
* Releases the food tray
* Continues navigation

The robot uses a PID-based line following algorithm for smooth movement and ultrasonic sensing for obstacle detection.

---

# ✨ Features

## 🍽 Bluetooth Order Management

The robot receives destination information wirelessly.

Supported table numbers:

```text
1
2
3
4
```

Multiple delivery requests can be queued before dispatch.

---

## 🤖 Autonomous Line Following

The robot follows a black line using:

* 6-channel sensor array
* PID control
* Real-time correction

This provides smooth and reliable navigation.

---

## 📍 Automatic Table Detection

The robot identifies table locations using side-mounted sensors.

Each detected table is counted and compared against the requested delivery destination.

---

## 🎁 Automatic Food Delivery

When the robot reaches the selected table:

* Robot stops
* Delivery servo activates
* Food compartment opens
* Order is delivered automatically

---

## 🚧 Obstacle Detection

An ultrasonic sensor continuously monitors the path.

If an obstacle is detected:

* Robot stops
* Collision is prevented
* Navigation resumes when the path clears

---

## 🔄 Multi-Order Support

The firmware supports multiple table requests simultaneously.

Example:

```text
Table 1
Table 3
Table 4
```

The robot delivers orders when each corresponding table is reached.

---

# 🛠 Hardware Used

| Component                 | Purpose                |
| ------------------------- | ---------------------- |
| Arduino Nano              | Main controller        |
| HC-05 Bluetooth Module    | Wireless communication |
| 6-Channel IR Sensor Array | Line following         |
| HC-SR04 Ultrasonic Sensor | Obstacle detection     |
| Servo Motor               | Food release mechanism |
| L298N Motor Driver        | Motor control          |
| DC Gear Motors            | Robot locomotion       |
| Battery Pack              | Portable power         |

---

# ⚙ How It Works

## Step 1 — Receive Order

Restaurant staff sends a table number through Bluetooth.

Example:

```text
1
```

The robot stores the destination internally.

---

## Step 2 — Start Navigation

After receiving an order, the robot begins following the predefined route.

---

## Step 3 — Track Line

The line sensor array continuously calculates position error.

The robot adjusts motor speed using PID correction.

---

## Step 4 — Detect Table

Side sensors detect table markers placed along the route.

The robot increments its table counter.

---

## Step 5 — Deliver Order

When the detected table matches the requested destination:

* Robot stops
* Servo opens delivery compartment
* Food is released
* Servo returns to home position

---

## Step 6 — Continue Operation

The robot resumes operation until all requested deliveries are completed.

---

# 📡 Bluetooth Communication

The robot communicates through a Bluetooth serial connection.

Supported commands:

| Command | Function           |
| ------- | ------------------ |
| 1       | Deliver to Table 1 |
| 2       | Deliver to Table 2 |
| 3       | Deliver to Table 3 |
| 4       | Deliver to Table 4 |

Example:

```text
1
```

means:

```text
Deliver food to Table 1
```

---

# 🤖 Line Following System

The robot uses:

```text
6 IR Sensors
```

for line detection.

Position error is calculated using weighted sensor values.

The PID controller computes:

```text
PID = Kp × Error
```

where:

```text
Kp = 60
```

Motor speeds are adjusted dynamically for smooth navigation.

---

# 🚧 Obstacle Detection System

The ultrasonic sensor scans ahead every:

```text
30 ms
```

Detection range:

```text
10 cm
```

When an object is detected:

```text
Distance < 10 cm
```

the robot stops immediately.

This prevents collisions with:

* Customers
* Chairs
* Obstacles
* Other robots

---

# 🎁 Delivery Mechanism

The robot uses a servo-controlled delivery system.

Depending on the detected table side:

```text
Left Table  → Servo 180°
Right Table → Servo 0°
```

The compartment remains open for:

```text
5 Seconds
```

before returning to its neutral position.

---

# 📚 Technical Documentation

Additional documentation can be added inside:

```text
docs/
├── Bluetooth_Protocol.md
├── PID_Line_Following.md
├── Table_Detection_System.md
├── Delivery_Mechanism.md
├── Obstacle_Detection.md
└── Hardware_Architecture.md
```

---

# 🎯 Applications

This project can be used for:

* Restaurant Automation
* Cafeteria Food Delivery
* Service Robotics
* Educational Demonstrations
* Robotics Competitions
* Autonomous Navigation Research
* STEM Learning

---

# 📁 Repository Structure

```text
Bluetooth_Food_Delivery_Robot/
│
├── food_delivery_robot.ino
├── lfr.ino
├── motor.ino
├── sensor.ino
├── serial.ino
│
├── docs/
│   ├── Bluetooth_Protocol.md
│   ├── PID_Line_Following.md
│   ├── Table_Detection_System.md
│   ├── Delivery_Mechanism.md
│   ├── Obstacle_Detection.md
│   └── Hardware_Architecture.md
│
└── README.md
```

---

# 🔮 Future Improvements

Potential upgrades include:

* ESP32 WiFi Dashboard
* Mobile App Integration
* QR-Based Table Selection
* Voice Order System
* Automatic Kitchen Dispatch
* Multi-Robot Coordination
* Battery Monitoring
* Indoor Localization
* Dynamic Route Planning

---

# 🎓 Educational Value

This project demonstrates:

* Arduino Programming
* Bluetooth Communication
* PID Control
* Line Following Algorithms
* Obstacle Detection
* Servo Control
* Autonomous Navigation
* Service Robotics

---

# 👨‍💻 Author

Developed by **Fazle Elahi Tonmoy**

Areas of Interest:

* Robotics
* Service Automation
* Embedded Systems
* Autonomous Navigation
* IoT Systems

---