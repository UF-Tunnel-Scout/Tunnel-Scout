# Code

Scripts that run on the drone's companion computer.

## Hardware target

- **Computer:** Raspberry Pi 5 (8 GB, 7.8 GiB usable reported by the Pi), Ubuntu Server 24.04 LTS (ARM64), user `tunnelscout`, with ROS 2 Jazzy. See the [How-To Doc v2](../docs/how-to/how-to-doc-v2.pdf) and [Pi setup notes](ros2/README.md).
- **Camera:** Raspberry Pi Camera Module 3 Wide NoIR (IMX708, 120°), on the Pi's CSI port.
- **Collision sensor:** Adafruit VL53L1X time-of-flight sensor on I²C bus 1 (address `0x29`):
  VIN → pin 1 (3.3 V), GND → pin 6, SDA → pin 3, SCL → pin 5.

## Layout

| Folder | Script | What it does |
| --- | --- | --- |
| `camera/` | [`ir-cam.py`](camera/ir-cam.py) | Streams the NoIR camera as MJPEG over HTTP on port 8000 (1280×720). Adapted from the [picamera2](https://github.com/raspberrypi/picamera2) `mjpeg_server.py` example. |
| `sensors/` | [`tof-sensor.py`](sensors/tof-sensor.py) | Reads the VL53L1X in long-range mode (100 ms timing budget) and prints the distance in cm. |

| `network/netplan/` | [Original YAML files](network/netplan/) | NetworkManager configuration for internet and tether modes. |
| `ros2/` | [Setup notes](ros2/README.md) | Actual installation commands and verified upstream revisions for ROS 2, lidar, Foxglove, MAVProxy and camera dependencies. |

## Dependencies

- `picamera2`: the original Raspberry Pi OS setup used `sudo apt install -y python3-picamera2`. The Ubuntu migration required additional troubleshooting; see the [Pi setup notes](ros2/README.md). Camera streaming on Ubuntu still needs verification.
- `adafruit-circuitpython-vl53l1x`: install with pip inside a venv. See [`requirements.txt`](requirements.txt).
- I²C must be enabled. The original Raspberry Pi OS setup used `sudo raspi-config` → Interface Options → I2C, then reboot. On Ubuntu, check the board configuration and verify with `i2cdetect -y 1`; the ToF sensor has not been re-verified here.

## How to run

SSH into the Pi first (see the How-To Doc), then:

```bash
# Camera stream: open http://<pi-address>:8000/ in a browser, Ctrl+C to stop
python3 camera/ir-cam.py

# ToF sensor: prints "Distance: NN cm", Ctrl+C to stop
source ~/tof/bin/activate
python3 sensors/tof-sensor.py
```

Only one program can use the camera at a time, so stop any `rpicam-*` command first.

## ROS 2 and networking

The RPLIDAR C1 driver was built from upstream and verified publishing `/scan` at approximately 10 Hz. Foxglove Bridge was installed and scan points were displayed remotely; the later visualization showed a JSON parsing error that still needs investigation. See the [week 13 log](../project-updates/week-13-nov-16-to-nov-22/2026-11-22_alex-weekly-log.md) for the screenshots.

The Pi uses `netmode` (192.168.137.2/24, Windows ICS) for internet access and `tether` (10.42.0.2/24) for the local drone connection. The original Netplan files and shell aliases are documented in the [Pi setup notes](ros2/README.md). Switching profiles may disconnect SSH.

The current camera script includes the manual focus, exposure, gain and sensor size settings recovered from the Pi. These settings have not been independently validated after the Ubuntu migration. SLAM, gas sensor integration and ROS flight telemetry remain future work.

> **Note:** these files were renamed to kebab-case in this repo (they were `irCam.py` and `tofSensor.py`).
> The How-To Docs and the copies on the Pi still use the old names.
