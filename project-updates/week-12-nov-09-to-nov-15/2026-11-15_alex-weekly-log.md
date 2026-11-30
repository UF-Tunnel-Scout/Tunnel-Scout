# Nov 9–15 — Alex

Retrospective log for week 12. Worked on getting Ubuntu and ROS 2 ready on the Pi and getting the laptop-to-Pi connection working again after the OS change.

## Alex

- Updated [How-To Doc v2](../../docs/how-to/how-to-doc-v2.pdf) on Nov 10 with SSH, network switching and MAVProxy instructions.
- Moved the Pi from Raspberry Pi OS to Ubuntu 24.04 for native ROS 2 Jazzy support. Initially looked into running ROS 2 in Docker, but went with Ubuntu instead.
- Worked on getting SSH and internet access working over Ethernet after the OS change. Windows Internet Connection Sharing (ICS) was used to give the Pi internet access through the laptop.
- By Nov 15, the Pi was reachable at `192.168.137.2` on eth0, with the laptop at `192.168.137.1`. Checked the IP address, default route and connectivity to the laptop and internet.
- Troubleshot loss of connectivity when switching network configurations. Needed internet access to install the ROS packages and sensor dependencies.

## Problems / what's next

- Get ROS 2 Jazzy installed and build the RPLIDAR driver.
- Keep internet access and the local tether connection as separate network profiles.
- Recheck camera and FC communication after moving to Ubuntu.

## Sources

- [Nov 10 team log](2026-11-10.md) and [How-To Doc v2 commit](https://github.com/UF-Tunnel-Scout/Tunnel-Scout/commit/011afc1).
- Alex's Nov 10–15 troubleshooting notes. Written retrospectively; no exact work hours recorded.
