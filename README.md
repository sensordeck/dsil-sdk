# DSIL SDK
Deterministic Sensor Integration Layer (DSIL)

DSIL is the software layer of the Atlas Sensor Infrastructure platform.

It provides deterministic telemetry decoding, timestamp synchronization, 
and ROS2 integration for multi-sensor robotics systems.

---

## Atlas Architecture

Sensors → Atlas Fusion Hardware → DSIL SDK → Robot Compute Platform

DSIL converts hardware telemetry streams into synchronized sensor data 
that robotics applications can consume through ROS2 or standard APIs.

Supported sensor types:

• USB cameras (UVC)  
• USB LiDAR  
• SPI / UART IMU  
• GNSS with PPS timing  

---

## Key Features

• Deterministic sensor telemetry pipeline  
• Hardware timestamp alignment  
• Sensor health monitoring  
• ROS2 integration  
• Multi-sensor synchronization  

---

## Quick Start

Clone the repository:

git clone https://github.com/sensordeck/dsil-sdk
cd dsil-sdk

Install dependencies:

pip install -r requirements.txt

Run telemetry stream:

dsil_telemetry --device /dev/ttyACM0

---

## ROS2 Integration

DSIL publishes synchronized sensor topics:

/imu/data  
/gnss/fix  
/pps/trigger  
/sensor/health  

Example launch:

ros2 launch dsil multi_sensor_demo.launch.py

---

## Repository Structure

dsil-sdk
│
├── telemetry
├── timestamp_sync
├── ros2
├── examples
└── docs

---

## Atlas Platform

DSIL is part of the Atlas Sensor Infrastructure platform.

Atlas consists of:

• Atlas Fusion Hardware  
• Deterministic Sensor Integration Layer (DSIL)  
• Certified Sensor Ecosystem  

Atlas simplifies multi-sensor robotics integration by providing a unified
sensor infrastructure between sensors and the robot compute platform.

---

## License

Apache 2.0 License
