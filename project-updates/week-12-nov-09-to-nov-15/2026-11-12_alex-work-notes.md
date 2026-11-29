# Alex — Work notes through Nov 12

Original Google Doc created Nov 12, 2026, according to the document details screenshot. The supplied screenshot shows a later modification, so the exact date of each passage is not established. Text transcribed from the supplied PDF export; formatting adapted to Markdown.

---

Performed research on motors, battery, and BEC

- Concluded that motors suggested by Roberto were good fit for project
- Battery was a little trickier, held back on buying anything until later; concluded that 6s battery needed, with xt60 connector to directly connect to smoke stopper/flight controller without need of adapter
- Research on BEC was poor, did not take into account voltage spikes during motor engage, bought BEC that was unsuitable for drone given motors that need 6s battery input. Ultimately got fried.

Got raspi connected to my PC. Needed to configure Internet Connection Sharing to forward internet access to raspi. Installed camera module to raspi and tested camera using simple one line script.

When main lidar arrived, installed testing software (robostudio) to ensure lidar worked properly. Cloned provided SDK for lidar and ran test python scripts. Then, cloned SDK on the PI and ran same tests while lidar directly connected to PI. Sent data to main PC to ensure data transfer is functioning.

After motors were soldered to ESC and entire system was theoretically connected together, began testing motors using various throttle speeds to ensure motors are working and power through entire remains stable.

- Major drawback discovered, BEC would go into protective mode when engaging motors at 20%, and cut power from ras pi so entire system would disengage. After further testing, at 30% throttle the BEC got fried and began smoking. Bye bye BEC.

Since we were waiting on new BEC to arrive, pivoted to making setting up ROS2 on RasPI OS. After researching, discovered that we needed to run ROS2 on docker since it is not natively supported on RasPI OS. Suggested we make early pivot towards running everything RasPi related on ubuntu server 24.04 so we don’t need extra buffer (docker container) and system is more optimised. Team agreed.

Began setting up new SD card with Ubuntu server 24.04.
