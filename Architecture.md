# Hardware/ Vehicle Overview

The hardware concept for the campus-roaming robot includes the integration of various sensors and components for effective navigation and data collection.

## Sensors and Components

1. **Multiple Cameras:**
   - Used for dynamic object detection.

2. **3D Lidar Sensor:**
   - Enables object distance detection.

3. **GPS and Server:**
   - Facilitates accurate location determination.

4. **4G/5G Modems:**
   - Utilized for communication purposes.

5. **Embedded PC with Neural Processing Unit (NPU):**
   - Ensures stable deep learning calculations.

6. **4-Wheel Steering:**
   - Allows for free movement, especially in narrow spaces.


This hardware configuration ensures the robot's capability to navigate the campus effectively, perform dynamic object detection, and conduct stable deep learning calculations for various applications.

![Boda_3](https://github.com/Woojin-Crive/Boda/assets/20448909/edbfc9bc-673e-4459-929c-6b6c7bc57add)
![IMG_4429](https://github.com/Woojin-Crive/Boda/assets/20448909/97a536f0-2e7f-45b6-be15-5577da831081)
![IMG_4409](https://github.com/Woojin-Crive/Boda/assets/20448909/7760c544-2b83-4727-8e2f-850027ed1e1b)

# Software Overview

The architecture is uniform for both the server (cloud) and robots, with distinct optimizations based on their roles.

### Server Configuration

- **Operating System:**
  - Ubuntu Server OS for fast calculations and high performance.

- **Software Architecture:**
  - Containerized setup based on ROS2 Humble.

- **CI/CD and Automated Distribution:**
  - Gitlab and Gitlab Runner systems for continuous integration and automated software distribution.

- **Remote Updates and Control:**
  - OTA (Over The Air) updates for remote robot updates and centralized control.

### Robot Configuration

- **Real-Time Processing:**
  - RT (RealTime) kernel prioritized for real-time requirements.

- **Software Architecture:**
  - ROS2 Humble-based containerized setup.
  - Dynamic software enhancement through container additions or replacements for advanced technologies.

- **Remote Management:**
  - Controlled remotely from the server.

- **Nat Traversal and Communication:**
  - EPROSIMA Fast-dds router resolves Nat traversal and communication issues in Nat environments.

- **Discovery Server Redundancy:**
  - Multiple Discovery Servers configured to prevent communication failures during network changes.

### Software Development Stack

- **ROS2 Node Creation:**
  - Developed using Python and C++.

- **Deep Learning Optimization:**
  - Pytorch and TensorRT used for optimized deep learning calculations on embedded PCs and servers.

![Boda_2](https://github.com/Woojin-Crive/Boda/assets/20448909/9c47dbb1-014b-4c12-afa8-3cee771a4201)

# Network Overview

The system relies on DDS (Data Distribution Service) and RTPS (Real Time Publish Subscribe) for stable communication between robots and a central server.

## Data Flow

1. **Robot Communication:**
   - Robots use DDS for real-time data transmission to the server.
   - Each robot has a dedicated Discovery Server for mobile network stability.

2. **Server Processing:**
   - The server processes incoming data for Web Client visualization.

3. **Web Client Visualization:**
   - Users view robot status in real-time through the Web Client.

## Network Optimization

- Discovery Server ensures stability in mobile networks.
- Public IP server resolves NAT traversal for WAN communication.

## Real-Time Operation

- All processes occur in real-time for continuous robot status monitoring.

## Connectivity Solutions

- **Discovery Server:**
  - Enhances mobile network communication stability.
- **Public IP Server:**
  - Resolves NAT traversal challenges for WAN communication.

## Technology Stack

- **DDS (Data Distribution Service):**
  - Network standard for stable communication.
  - Supports RTPS in ROS2.

This architecture ensures efficient real-time communication, data transmission, and visualization for effective robot monitoring and control.

![Boda_1](https://github.com/Woojin-Crive/Boda/assets/20448909/58dd793a-fd25-43a1-a289-af55678663c4)
