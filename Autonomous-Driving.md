# Perception
![KakaoTalk_Photo_2023-12-17-23-03-09](https://github.com/Woojin-Crive/Boda/assets/50224251/cc93f785-cfe4-4b29-a7fb-869e47bd2821)

### Camera Intrinsic Calibration
- Rectification

### Sensor Extrinsic Calibration
- Cameras
- Lidar
- GPS, etc.

### Sensor Fusion

### Object Detection
- Camera: YOLOv8
- Lidar: Pointpillars, Clustering

***

# Localization
<img width="588" alt="KakaoTalk_Photo_2023-12-17-23-04-43" src="https://github.com/Woojin-Crive/Boda/assets/50224251/73f5f13e-435a-4c58-bf05-c2ecb2404fd3">

### Multi-source EKF Fusion
- GPS, LIDAR, Wheel Odom, IMU
  - GPS: 1Hz
  - LIDAR: 10Hz
  - IMU: 100Hz
  - Wheel Odom: 20Hz

### NDT Matching
- LIDAR Map Matching (No GPS)

### Extended Kalman Filter
- Update Rate: 20Hz

***

# Planning
<img width="898" alt="KakaoTalk_Photo_2023-12-17-23-05-22" src="https://github.com/Woojin-Crive/Boda/assets/50224251/f367f195-e537-4555-bba7-f55e9b6ab1e9">

### Global
- OSM, LaneLet2 based Global Path Routing and Management
  - Dijkstra
  - A*

### Local
- State Lattice Planner
- Model Predictive Trajectory Based

***

# Control
<img width="826" alt="KakaoTalk_Photo_2023-12-17-23-06-03" src="https://github.com/Woojin-Crive/Boda/assets/50224251/9493a3ae-93d8-49bf-8d57-9c1e3a0ffee3">

### Stanley Lateral Controller

### PID Longitudinal Controller
