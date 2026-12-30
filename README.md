# Matthew Sakhno | Engineering portfolio

I design circuit boards, write embedded firmware, and test the systems they go into.

**Available June–August 2027 for an on-site hardware, embedded systems, or robotics internship in San Francisco.** [Availability, résumé, and contact](https://matthewsakhno.com/summer-2027-internship/)

[Website and contact](https://matthewsakhno.com/#contact) · [Robotics hardware project guide](https://matthewsakhno.com/robotics-projects/) · [LinkedIn](https://www.linkedin.com/in/mattsakhno/) · [Profil en français](https://matthewsakhno.com/fr/)

## Selected engineering work

| Project visual | What I built and checked |
|---|---|
| <img src="https://matthewsakhno.com/engineering-a-modular-autonomous-underwater-vehicle/media/assembled-underwater-rov.webp" width="210" alt="Assembled underwater robot with cylindrical hull, thrusters, and tether"> | **Underwater ROV · Hardware testing**<br>I designed and built the hull, electronics, and controls for this tethered ESP32 robot. It operated at 2 m in powered pool trials.<br>[Test results](https://github.com/MatthewSak/underwater-rov#what-i-measured) · [Pool test video](https://matthewsakhno.com/rov-pool-test-video/) |
| <img src="https://raw.githubusercontent.com/MatthewSak/vectorusb-rf/main/simulation/csrr-hfss-transmission.webp" width="210" alt="HFSS resonator simulation with an S21 dip near 2.91 GHz"> | **VectorUSB · RF PCB and firmware**<br>I designed the four-layer RF readout board and firmware at GeePs. This plot shows the simulated response of a bare resonator. Bench validation of the readout board is planned.<br>[Simulation and lab evidence](https://github.com/MatthewSak/vectorusb-rf#simulated-and-measured-evidence) · [Case study](https://matthewsakhno.com/vectorusb-rf-instrument/) |
| <img src="https://raw.githubusercontent.com/MatthewSak/spark-rover/main/media/spark-cad-components.webp" width="210" alt="Spark rover CAD views of the chassis, servo cradle, front hub, and rear hub"> | **Spark · Mechanical design and bring-up**<br>I built the camera rover for our team’s 3D capture demo. I checked steering travel and drive direction before installing the phone.<br>[Rover controls and CAD](https://github.com/MatthewSak/spark-rover#how-the-rover-drives-and-steers) · [Case study](https://matthewsakhno.com/spark-robotic-rover-3d-memories/) |

## Robotics and test systems

| Project repository | My work | Engineering report |
|---|---|---|
| [Underwater ROV](https://github.com/MatthewSak/underwater-rov) | Designed and built the hull, electronics, and controls for a tethered robot. Tested powered operation at 2 m. | [PDF](https://github.com/MatthewSak/underwater-rov/blob/main/docs/engineering-report.pdf) |
| [SN.AI.l motion control](https://github.com/MatthewSak/snail-motion-control) | Designed, assembled, and tested the four-layer ESP32 motion-control board for a Jetson-powered educational robot at ISIR. | [PDF](https://github.com/MatthewSak/snail-motion-control/blob/main/docs/engineering-report.pdf) |
| [SN.AI.l education robot](https://github.com/MatthewSak/snail-education-robot) | Integrated sensing, ROS 2 navigation, and a browser interface for the educational robot at ISIR. | [PDF](https://github.com/MatthewSak/snail-education-robot/blob/main/docs/engineering-report.pdf) |
| [Trajekt Sports motor test bench](https://github.com/MatthewSak/trajekt-test-bench) | Built a 15-motor fixture for repeated testing outside the main machine. | [PDF](https://github.com/MatthewSak/trajekt-test-bench/blob/main/docs/engineering-report.pdf) |
| [Spark camera rover](https://github.com/MatthewSak/spark-rover) | Built the rover hardware for a team 3D capture project that won first place at SummerHacks 2026. | [PDF](https://github.com/MatthewSak/spark-rover/blob/main/docs/engineering-report.pdf) |
| [Ember wildfire-prevention rover](https://github.com/MatthewSak/ember-wildfire-rover) | Built the rover and its embedded controls for a team prototype that won Best Startup at SOON Fall 2026. | [PDF](https://github.com/MatthewSak/ember-wildfire-rover/blob/main/docs/engineering-report.pdf) |

### Open the CAD and source

| Build | CAD and source |
| --- | --- |
| Underwater ROV | [Mechanical CAD](https://github.com/MatthewSak/underwater-rov/tree/main/mechanical) · [ESP32 firmware and pilot console](https://github.com/MatthewSak/underwater-rov/tree/main/firmware) |
| Spark | [Mechanical CAD and print parts](https://github.com/MatthewSak/spark-rover/tree/main/cad) · [Public team firmware](https://github.com/sai3000pro/spark/tree/main/firmware) |
| Ember | [Editable CAD and print parts](https://github.com/MatthewSak/ember-wildfire-rover/tree/main/cad) · [ESP32 bench controller](https://github.com/MatthewSak/ember-wildfire-rover/tree/main/firmware) · [Colorized 3D viewer](https://matthewsakhno.com/ember-wildfire-rover/#cad) |

## PCB and RF design

| Project repository | My work | Engineering report |
|---|---|---|
| [VectorUSB RF measurement board](https://github.com/MatthewSak/vectorusb-rf) | Designed a four-layer RF readout board and firmware at GeePs. The README describes the design target and planned bench checks. | [PDF](https://github.com/MatthewSak/vectorusb-rf/blob/main/docs/engineering-report.pdf) |
| [Underwater robot tether interface](https://github.com/MatthewSak/auv-interface-pcb) | Designed a USB-C interface with nominal 90 Ω differential routing and ESD protection. | [PDF](https://github.com/MatthewSak/auv-interface-pcb/blob/main/docs/engineering-report.pdf) |

## Embedded systems, networking, and software

| Project repository | My work | Engineering report |
|---|---|---|
| [ESP8266 weather station](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station) | Built a sensor node that sends temperature and humidity readings to Adafruit IO. The repository includes the original source. | [PDF](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station/blob/main/docs/engineering-report.pdf) |
| [OpenWrt connectivity recovery](https://github.com/MatthewSak/captive-portal-recovery) | Built a recovery check for my residence connection that distinguishes a live Wi-Fi link from working internet access. | [PDF](https://github.com/MatthewSak/captive-portal-recovery/blob/main/docs/engineering-report.pdf) |
| [AMP status for Discord](https://github.com/MatthewSak/AMP-Discord-Webhook) | Wrote an integration that posts game server status through Discord webhooks. | [PDF](https://github.com/MatthewSak/AMP-Discord-Webhook/blob/main/docs/engineering-report.pdf) |
| [spce.ca web experiments](https://github.com/MatthewSak/spce.ca) | Early HTML, CSS, and JavaScript experiments, preserved in the original repository. | [PDF](https://github.com/MatthewSak/spce.ca/blob/main/docs/engineering-report.pdf) |

The project READMEs link to public demos, test evidence, and source code where available.

## Project demos

- [Underwater ROV shallow-water test](https://matthewsakhno.com/rov-pool-test-video/) · Pilot console, ballast operation, and the vehicle in the test tank.
- [VectorUSB local oscillator field simulation](https://matthewsakhno.com/vectorusb-lo-field-simulation/) · Simulated electric field around the differential traces.
- [Ember rover leaf-detection demo](https://matthewsakhno.com/ember-leaf-perception-demo/) · Outdoor test of the team’s phone-perception app.

### ROV hydrodynamics

<a href="https://github.com/MatthewSak/underwater-rov#simulation-plots">
  <img src="https://raw.githubusercontent.com/MatthewSak/underwater-rov/main/media/figures/hydrodynamics-overview.png" width="760" alt="Viscous CFD comparison and analytical drag curves for the underwater ROV and its tether">
</a>

[System diagram, data, and full-size plots](https://github.com/MatthewSak/underwater-rov#simulation-plots)
