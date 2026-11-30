# Nov 16–22 — Alex

Retrospective log for week 13. Got ROS 2 running on the Pi, built the lidar driver and tested the scan data and Foxglove bridge.

## Alex

- Worked through ROS 2 Jazzy installation on Ubuntu 24.04, including dependency conflicts with liblz4-dev and libzstd-dev. Created ~/ros2_ws and built the SLAMTEC driver with colcon. The installed driver is from [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2/tree/3430009), commit 3430009.
- Set up two NetworkManager profiles on eth0. Saved a backup of the old Netplan configuration. Internet mode uses 192.168.137.2/24, gateway 192.168.137.1 and DNS 1.1.1.1 / 8.8.8.8. Tether mode uses 10.42.0.2/24 with no gateway or DNS. Added shell aliases netmode and tether to switch between them.
- Set up MAVProxy in ~/mavenv (MAVProxy 1.8.75, pymavlink 2.4.50). Recorded MAVLink telemetry and saved flight controller parameters. The telemetry files are still on the Pi.
- Worked on libcamera and the existing irCam.py streaming script for Ubuntu compatibility. Camera changes still need to be compared with the team's existing script.
- Got the RPLIDAR C1 running through its CP210x USB serial adapter on /dev/ttyUSB0. Used the upstream C1 launch file with 460800 baud, frame laser, angle compensation enabled and Standard scan mode.
- The lidar reported health OK and 10 Hz scan frequency. The ROS node /sllidar_node published sensor_msgs/msg/LaserScan on /scan.
- Installed Foxglove Bridge 3.6.0 and started the WebSocket server on port 8765. The bridge advertised /scan for visualization from the laptop.

## Problems / what's next

- Confirm stable Foxglove streaming; the later visualization screenshot shows scan points but also a JSON parsing error.
- Reconnect the FC and repeat the live MAVProxy test. The later test could not find /dev/ttyACM0.
- Finish camera verification, gas sensor integration and flight telemetry publishing to ROS 2.
- Work on SLAM and combining scans with pose estimates. A 3D map has not been built yet.

## Pics & files

Retrospective verification screenshots were captured Nov 29. The Pi's displayed logs show Nov 19, but its clock may not have been synchronized. The screenshots are not presented as newly performed work on Nov 19.

- Ubuntu 24.04.5 LTS, Raspberry Pi 5 Model B Rev 1.1, 7.8 GiB usable RAM.
- ROS 2 Jazzy environment: 198 packages visible before sourcing the lidar overlay.
- Lidar workspace and executable checks: sllidar_node and sllidar_client.
- Scan rate test: reported averages between 9.983 and 10.022 Hz; final window of 96 scans averaged 9.990 Hz with a 1.5 ms timing standard deviation.
- Foxglove bridge listening on port 8765 and advertising /scan.

Raspberry Pi 5 running Ubuntu 24.04.5 LTS, with 7.8 GiB usable RAM.

![Raspberry Pi 5 running Ubuntu 24.04.5 LTS, with 7.8 GiB usable RAM.](raspberry-pi-ubuntu.png)

Ethernet configuration in internet mode.

![Ethernet configuration in internet mode.](ethernet-configuration.png)

ROS 2 Jazzy environment and package count.

![ROS 2 Jazzy environment and package count.](ros2-jazzy.png)

Compiled lidar workspace and available executables.

![Compiled lidar workspace and available executables.](ros2-workspace.png)

CP210x USB serial adapter detected on /dev/ttyUSB0.

![CP210x USB serial adapter detected on /dev/ttyUSB0.](rplidar-usb.png)

C1 driver startup: health OK and 10 Hz scan mode.

![C1 driver startup: health OK and 10 Hz scan mode.](rplidar-initialization.png)

Measured /scan publishing rate, approximately 10 Hz.

![Measured /scan publishing rate, approximately 10 Hz.](rplidar-scan-frequency.png)

Foxglove Bridge listening on port 8765 and advertising /scan.

![Foxglove Bridge listening on port 8765 and advertising /scan.](foxglove-bridge.png)

Scan points displayed in Foxglove on the laptop. The JSON parsing error still needs investigation.

![Scan points displayed in Foxglove on the laptop. The JSON parsing error still needs investigation.](foxglove-visualization.png)

## Sources

- Alex's Nov 16–22 setup and troubleshooting notes.
- Pi configuration, package inventory and terminal output supplied for retrospective verification.
- [Week 12 log](../week-12-nov-09-to-nov-15/2026-11-15_alex-weekly-log.md).
