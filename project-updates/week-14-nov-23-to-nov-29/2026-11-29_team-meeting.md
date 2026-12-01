
# Sunday, Nov 29

The whole team (Roberto, Hope, Alex and Gabriel) met from 11 a.m. to about 1 p.m. That's roughly two hours spent writing the design prototype document together and practicing the final draft of the prototype presentation for our team presentation on Thursday, Dec 3.

## Team

- **Wrote the design prototype document.** We wrote it together during the session. It covers:
  - **Theoretical background:** gas sensing underground, and why fiber-optic tethered drones (first used widely in the war in Ukraine) keep working where rock blocks radio.
  - **Prior art:** the "cave canary," electronic multi-gas sensors, and caged inspection drones like the Flyability Elios 3. Radio control on those drones stops working deep in a cave.
  - **Evidence through experimentation:** the first BEC failed because it wasn't rated for the voltage spikes when the throttle goes up. Switching to a 55 V-rated BEC fixed it, and it powered the Raspberry Pi and media converter in flight.
  - **Presentation / usability:** the How-To Doc for SSH-ing into the Pi, setting up the laptop's network port, starting MAVProxy, and connecting QGroundControl over TCP. Also the two network profiles on the Pi (one for internet, one for the fiber tether), which you switch between with one command.
  - **Perception:** IR camera video for flying in the dark, and the lidar running in ROS 2 at about 10 scans per second, viewed in Foxglove. It also notes the altitude hold problems from flight testing and the plan to combine lidar and IMU data for altitude hold and 3D mapping.
  - **Component architecture, communication and resilience:** system diagrams, how we got QGroundControl talking to the flight controller through the fiber with MAVProxy, and the planned heartbeat auto-land and propeller guards.
- **Practiced the presentation.** We ran through the final draft of the slides together, each person presenting their own sections, and kept practicing until we were comfortable with the timing and the hand-offs between speakers.
  - **Roberto:** problem, project overview, Warren Cave input
  - **Gabriel:** block diagram, part choices
  - **Hope:** flight controller settings, fiber control and video, plan of action
  - **Alex:** Pi software stack, what comes next, timeline
  - The live demo slide links the GitHub repo, the [drone flight video](https://youtu.be/agUjBT-SrHQ) and the [lidar demo video](https://youtu.be/oXVck3ie5Kg).

## Problems / what's next

- Present the prototype as a team on Thursday, Dec 3.

## Files

- [TunnelScout Prototype Presentation (PDF)](<TunnelScout%20Prototype%20Presentation.pdf>)
- [Design Prototype Documentation (PDF)](<Design%20Prototype%20Documentation-1.pdf>)

## Sources

- Team work session, Nov 29, 11 a.m. – 1 p.m. (Gabriel's notes)
- The final presentation slides and the design prototype document
