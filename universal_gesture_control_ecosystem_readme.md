# Universal Gesture Control Ecosystem

A wearable, hardware-agnostic gesture control platform that replaces traditional radio controllers with natural hand motion—capable of driving an indoor-safe micro-drone, ground vehicles, and multi-domain 3D physics simulations through a unified wireless pipeline.

## Overview

Traditional robotics controllers have steep learning curves, lock users into platform-specific hardware, and require clunky dongles for simulation. This project solves all three with a single wearable glove streaming low-latency UDP packets over Wi-Fi to a central ground station router.

### Key Highlights
- **Natural Control Mapping:** Hand tilt handles steering (roll/pitch/yaw), **up-and-down hand motion** controls drone throttle, and flex sensors trigger auxiliary functions and mode switching.
- **Unified Signal Pipeline:** `Gesture Glove` → `Wi-Fi (UDP)` → `Ground Station Router (with failsafe)` → `RF Link / 3D Simulator`.
- **Zero-Risk Training Ground:** A 3D physics simulator shares the exact same UDP packet format as the physical hardware, allowing users to build muscle memory, test gestures, and calibrate sensitivity before flying indoors.

## System Architecture

```text
[ Wearable Gesture Glove ]
   ├── Motion IMU (Tilt steering & vertical motion throttle)
   ├── Flex Sensors (Auxiliary functions)
   └── Wi-Fi MCU (Filtering, packet framing, UDP stream)
            │
            ▼  Wi-Fi (UDP)
[ Ground Station Router ]
   ├── UDP Listener
   ├── Safety Check (Failsafe timeout & arm gate)
   └── Target Switch
            ├──▶ 2.4 GHz RF Link ──▶ [ Indoor-Safe Micro-Drone ]
            └──▶ Local Network (UDP) ──▶ [ 3D Physics Simulator ]
                                            ├── Virtual Quadcopter
                                            ├── Ground Car Vehicle
                                            └── Differential-Drive Bot
```

## Subsystems

1. **Smart Gesture Glove (Input Layer)**
   - Rechargeable, self-contained wearable unit powered by a compact LiPo battery.
   - Reads IMU motion and flex sensor inputs, applies smoothing and deadzones, and streams structured UDP packets over Wi-Fi.

2. **Ground Station Router (Translation Layer)**
   - Single-board computer hub that receives UDP packets, enforces a hardware failsafe timeout (dropping throttle on signal loss), and routes commands to either the 2.4 GHz RF transmitter module or the 3D simulator.

3. **Indoor-Safe Micro-Drone (Physical Platform)**
   - Ultralight, palm-sized whoop build with shrouded ducted prop guards, an all-in-one flight controller with built-in receiver, high-KV brushless motors, and a 1S LiPo pack.

4. **Multi-Vehicle 3D Simulation (Virtual Sandbox)**
   - Hardware-agnostic physics sandbox for testing air and ground vehicles using the same glove input stream.

## Project Status

Currently prepared for hackathon selection. Next milestones include:
- [ ] Gesture glove firmware (sensor calibration, filtering, and UDP streaming)
- [ ] Ground station router script (UDP-to-CRSF bridge with failsafe)
- [ ] 3D simulation UDP bridge and multi-vehicle scene setup
- [ ] Micro-drone assembly, bench testing, and indoor flight calibration