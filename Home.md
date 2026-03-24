# IoT Connectivity Design and Validation  
## Air Quality Monitoring System – Sabana Centro

---

## 1. Introduction

Air quality represents a critical public health concern, especially due to exposure to particulate matter (PM2.5) and harmful gases.

This project proposes a distributed IoT-based air quality monitoring system that enables real-time data collection, processing, and visualization through interconnected sensor nodes.

The objective of this document is to design and validate the connectivity component of the system, ensuring reliable communication between devices using IoT networking principles.

---

## 2. Design Overview

### 2.1 System Architecture

The system is composed of multiple sensor nodes equipped with environmental sensors, including PM2.5, gas (MQ135), and environmental variables (temperature, humidity, and pressure using BME280).

These nodes are interconnected through a Wireless Sensor Network (WSN) using WiFi technology.

Each node transmits data to a central IoT server through a router acting as a gateway. The server is responsible for processing, storing, and visualizing the collected data.

This architecture enables a scalable and distributed monitoring system.

---

### 2.2 Network Type

A Wireless Sensor Network (WSN) was selected due to its flexibility, scalability, and reduced infrastructure requirements.

WiFi was chosen as the communication technology because:
- It eliminates the need for physical wiring  
- It allows easy deployment of new sensor nodes  
- It integrates seamlessly with existing network infrastructure  

---

### 2.3 Data Flow

The system follows a structured data flow:

1. Sensor nodes collect environmental data (PM2.5, gas concentration, temperature, humidity, pressure).
2. Data is transmitted via WiFi to the router (gateway).
3. The router forwards the data to the IoT server.
4. The server processes, stores, and makes the data available for visualization.

This approach ensures real-time monitoring and efficient data management.

---

### 2.4 Network Protocols

The system uses multiple communication protocols:

- **WiFi**: Enables wireless communication between devices  
- **IP (Internet Protocol)**: Provides addressing and routing within the network  
- **MQTT**: Handles efficient data exchange within the IoT ecosystem  

---

### 2.5 MQTT Implementation

MQTT (Message Queuing Telemetry Transport) was selected as the primary communication protocol due to its lightweight nature and efficiency in IoT environments.

#### Why MQTT?

- Low bandwidth consumption  
- Suitable for constrained devices (such as Arduino-based nodes)  
- Supports publish/subscribe communication model  
- Enables real-time data transmission  

#### Implementation in the System

- Sensor nodes act as **publishers**, sending environmental data  
- The IoT server acts as the **MQTT broker**  
- Applications or dashboards act as **subscribers**, receiving processed data  

This model decouples system components and improves scalability, allowing new nodes to be added without modifying the system architecture.

---

## 3. Validation Process

### 3.1 Simulation Setup

The system was implemented and validated using Cisco Packet Tracer.

The simulation includes:
- IoT sensor devices (representing air quality nodes)  
- Wireless router (gateway)  
- IoT server  

All devices were configured within the same IP network to ensure connectivity.

---

### 3.2 Network Configuration

Each device was assigned an IP address within the same subnet.

The router was configured as the default gateway, enabling communication between devices.

Wireless connectivity was established using WiFi configuration, allowing all nodes to connect to the same network.

---

### 3.3 Connectivity Testing

Connectivity was verified through:

- Successful connection of devices to the wireless network  
- Data transmission between sensor nodes and the IoT server  
- Verification of communication across the network  

All devices were able to communicate correctly, confirming the validity of the connectivity design.

---

### 3.4 Challenges and Solutions

During the validation process, several challenges were encountered:

- Initial connectivity issues due to incorrect IP configuration  
- Delays in communication between devices  

These issues were resolved by:

- Ensuring all devices were configured within the same network range  
- Verifying correct gateway and addressing settings  
- Adjusting network parameters in Cisco Packet Tracer  

This troubleshooting process improved the robustness and reliability of the system.

---

## 4. Team Collaboration

The project was developed collaboratively, ensuring effective contribution from all team members.

- **Design and architecture**: Bruno & Brainer  
- **Simulation and validation**: Bruno  
- **Documentation and presentation**: Bruno  

Regular discussions were conducted to align progress, share ideas, and resolve technical challenges.

---

## 5. Conclusion

The connectivity component of the IoT air quality monitoring system was successfully designed and validated.

The use of a Wireless Sensor Network combined with the MQTT protocol ensures efficient, scalable, and real-time communication between devices.

This implementation demonstrates how IoT technologies can be effectively applied to address environmental monitoring challenges, providing a flexible and expandable solution.

---

## 6. References

- MQTT.org – MQTT Protocol Specification  
- Cisco Packet Tracer Documentation  
- World Health Organization (WHO) – Air Quality Guidelines  