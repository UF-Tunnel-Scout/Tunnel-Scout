# Pi setup notes

Commands recovered from the Raspberry Pi's Bash history and .bashrc. These are selected commands actually entered during setup, not a tested installation script. Repeated commands and inspection-only commands have been omitted. The history does not include command output or establish the exact date of each command.

## ROS 2 Jazzy

On Ubuntu Server 24.04, the following commands were used to install the ROS apt source and packages:

```bash
sudo apt install -y curl git software-properties-common
sudo apt install -y python3-pip
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt install -y ros-jazzy-ros-base ros-dev-tools
sudo apt install -y liblz4-dev libzstd-dev
sudo apt install -y ros-jazzy-ros-base ros-dev-tools
ros2 --help
```

The ROS_APT_SOURCE_VERSION assignment was not present in the recovered history. The liblz4-dev and libzstd-dev install was attempted while troubleshooting dependency conflicts; the history alone does not establish the precise fix.

The actual ROS environment line in ~/.bashrc is:

```bash
source /opt/ros/jazzy/setup.bash
```

## Lidar

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/Slamtec/sllidar_ros2.git
cd ~/ros2_ws
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
ros2 pkg executables sllidar_ros2
ros2 topic list
ros2 topic echo /scan --once
ros2 topic hz /scan
ros2 topic type /scan
```

The C1 driver and scan rate were verified separately (see [week 13 log](../../project-updates/week-13-nov-16-to-nov-22/2026-11-22_alex-weekly-log.md)). The upstream driver was verified at [commit 3430009](https://github.com/Slamtec/sllidar_ros2/tree/3430009). Both `git status --short` and `git diff HEAD` returned no output. No upstream driver source is copied into this repo.

## Foxglove

```bash
sudo apt install -y ros-jazzy-foxglove-bridge
ros2 launch foxglove_bridge foxglove_bridge_launch.xml
```

## Networking

Original configuration files: [netplan](../network/netplan/).

Selected history:

```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
sudo nano /etc/netplan/50-cloud-init.yaml
sudo netplan generate
sudo netplan try
sudo apt install -y network-manager
sudo apt install -y network-manager dnsmasq-base python3-venv python3-dev gcc libxml2-dev libxslt1-dev
sudo chmod 600 /etc/netplan/01-network-manager.yaml
sudo netplan try
sudo nmcli connection modify netmode ipv4.method manual ipv4.addresses 192.168.137.2/24 ipv4.gateway 192.168.137.1 ipv4.dns "1.1.1.1 8.8.8.8" connection.autoconnect yes
nmcli connection show --active
```

Actual ~/.bashrc aliases:

```bash
alias tether='sudo nmcli connection up tether'
alias netmode='sudo nmcli connection up netmode'
```

Switching profiles or applying Netplan changes can disconnect SSH. These commands are a historical record, not instructions to run remotely.

## Flight controller

The history records the package install and MAVProxy command below. The installed environment was separately observed at ~/mavenv (MAVProxy 1.8.75, pymavlink 2.4.50).

```bash
pip install mavproxy pymavlink
mavproxy.py --master=/dev/ttyACM0 --baudrate 115200 --out=tcpin:0.0.0.0:5760 --out=udp:127.0.0.1:14551
```

The TCP listener binds all interfaces; do not expose it to an untrusted network. A later live serial test failed because /dev/ttyACM0 was absent.

## Camera

Commands attempted during the Ubuntu camera migration:

```bash
sudo apt install python3-picamera2
sudo apt install -y git python3-pip python3-venv meson ninja-build cmake pkg-config python3-yaml python3-ply python3-jinja2 pybind11-dev libboost-dev libgnutls28-dev openssl libtiff-dev libglib2.0-dev libevent-dev libdrm-dev
git clone https://github.com/raspberrypi/libcamera.git
cd libcamera
pip install picamera2 --break-system-packages
mv ~/libcamera ~/libcamera-src
python3 -c "import libcamera; print(libcamera.__file__)"
find /usr/local ~/libcamera-src/build -name "_libcamera*.so" 2>/dev/null
sudo apt install -y python3-kms++
```

The local libcamera checkout was verified at [commit 670581c2](https://github.com/raspberrypi/libcamera/tree/670581c2) from the Raspberry Pi upstream repository. Both `git status --short` and `git diff HEAD` returned no output. The history does not show the libcamera build commands or prove that the Python imports worked. The pip override above was used during troubleshooting; it is not recommended as a general setup procedure because it can interfere with system-managed packages.

The actual [IR camera script](../camera/ir-cam.py) was synced from the Pi, including manual focus, exposure, gain and sensor output size settings. Camera streaming on Ubuntu still needs verification.

## Sources

- Selected lines from the Pi's ~/.bash_history and ~/.bashrc, supplied during retrospective documentation.
- [Week 12 log](../../project-updates/week-12-nov-09-to-nov-15/2026-11-15_alex-weekly-log.md).
- [Week 13 log](../../project-updates/week-13-nov-16-to-nov-22/2026-11-22_alex-weekly-log.md).
