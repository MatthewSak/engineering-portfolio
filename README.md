# Matthew Sakhno | Engineering portfolio

I design circuit boards, write embedded firmware, and test the systems they go into.

**Available June–August 2027 for a robotics, electrical engineering, or embedded systems internship.** [Availability, résumé, and contact](https://matthewsakhno.com/summer-2027-internship/)

[Website and contact](https://matthewsakhno.com/#contact) · [Robotics hardware project guide](https://matthewsakhno.com/robotics-projects/) · [LinkedIn](https://www.linkedin.com/in/mattsakhno/) · [Profil en français](https://matthewsakhno.com/fr/)

<a name="start-with-the-hardware"></a>

## Selected engineering work

### Underwater ROV

<a href="https://github.com/MatthewSak/underwater-rov#what-i-measured">
  <img src="https://raw.githubusercontent.com/MatthewSak/underwater-rov/main/media/assembled-underwater-rov.webp" width="440" alt="Assembled underwater robot with cylindrical hull, thrusters, and tether">
</a>

I designed and built the hull, electronics, and controls for this tethered ESP32 robot. It operated at 2 m in powered pool trials. I tested Ethernet recovery separately on the bench.

[2 m powered pool trial notes](https://matthewsakhno.com/engineering-a-modular-autonomous-underwater-vehicle/#pool-testing) · [Shallow-water integration video](https://matthewsakhno.com/rov-pool-test-video/) · [Test summary](https://github.com/MatthewSak/underwater-rov#what-i-measured) · [Mechanical CAD](https://github.com/MatthewSak/underwater-rov/tree/main/mechanical) · [Firmware and host tests](https://github.com/MatthewSak/underwater-rov/tree/main/firmware) · [Simulation archive](https://github.com/MatthewSak/underwater-rov/releases/tag/simulation-record-v1)

### ESP32 motor-control PCB for Jetson Orin Nano

<a href="https://matthewsakhno.com/building-the-pcb-and-electrical-system-for-sn-ai-l/">
  <img src="https://matthewsakhno.com/wp-content/uploads/2026/06/snail-cover.webp" width="440" alt="Assembled ESP32 control board between the stepper-driver heat sinks">
</a>

At ISIR I designed, assembled and tested this four-layer ESP32 motion-control board. On the robot I verified commands from the Jetson and feedback from the wheel encoders.

[Board and bring-up case study](https://matthewsakhno.com/building-the-pcb-and-electrical-system-for-sn-ai-l/) · [Engineering report](https://github.com/MatthewSak/snail-motion-control/blob/main/docs/engineering-report.pdf)

### VectorUSB RF readout board

<a href="https://matthewsakhno.com/vectorusb-rf-instrument/#bring-up">
  <img src="https://matthewsakhno.com/portfolio-assets/vectorusb-board-720.webp" width="440" alt="Isometric KiCad rendering of the VectorUSB RF measurement board">
</a>

I designed the four-layer RF readout board and firmware at GeePs. The assembled prototype passed its initial 1.427–5.95 GHz bench sweep. Full RF characterization and coated-resonator testing are pending. The image is the board CAD.

[Initial bench result](https://matthewsakhno.com/vectorusb-rf-instrument/#bring-up) · [Simulation and lab evidence](https://github.com/MatthewSak/vectorusb-rf#simulated-and-measured-evidence) · [Engineering report](https://github.com/MatthewSak/vectorusb-rf/blob/main/docs/engineering-report.pdf)

### Ember wildfire-prevention rover

I checked the drive and scoop arm independently before the team demonstration.

[3D model](https://matthewsakhno.com/ember-wildfire-rover/#cad) · [Editable CAD and print parts](https://github.com/MatthewSak/ember-wildfire-rover/tree/main/cad) · [ESP32 controller and host tests](https://github.com/MatthewSak/ember-wildfire-rover/tree/main/firmware)

### Spark camera rover

<a href="https://github.com/MatthewSak/spark-rover/tree/main/cad">
  <img src="https://raw.githubusercontent.com/MatthewSak/spark-rover/main/media/spark-cad-components.webp" width="440" alt="Spark rover CAD views of the chassis, servo cradle, front hub, and rear hub">
</a>

I built the camera rover for our team’s phone-based 3D capture demo. I checked steering travel and propulsion before installing the phone.

[Controls and tests](https://github.com/MatthewSak/spark-rover#how-the-rover-drives-and-steers) · [CAD and print parts](https://github.com/MatthewSak/spark-rover/tree/main/cad) · [Public team firmware](https://github.com/sai3000pro/spark/tree/main/firmware) · [Case study](https://matthewsakhno.com/spark-robotic-rover-3d-memories/)

## Robotics and test systems

- **[Underwater ROV](https://github.com/MatthewSak/underwater-rov)** — Designed and built the hull, electronics, and controls for a tethered robot. Tested powered operation at 2 m. [PDF](https://github.com/MatthewSak/underwater-rov/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/underwater-rov/blob/main/docs/engineering-report.tex)
- **[SN.AI.l motion control](https://github.com/MatthewSak/snail-motion-control)** — Designed, assembled, and tested the four-layer ESP32 motion-control board for a Jetson-powered educational robot at ISIR. [PDF](https://github.com/MatthewSak/snail-motion-control/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/snail-motion-control/blob/main/docs/engineering-report.tex)
- **[SN.AI.l education robot](https://github.com/MatthewSak/snail-education-robot)** — Integrated sensing, ROS 2 navigation, and a browser interface for the educational robot at ISIR. [PDF](https://github.com/MatthewSak/snail-education-robot/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/snail-education-robot/blob/main/docs/engineering-report.tex)
- **[Spark camera rover](https://github.com/MatthewSak/spark-rover)** — Built the rover hardware for a team 3D capture project that won first place at SummerHacks 2026. [PDF](https://github.com/MatthewSak/spark-rover/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/spark-rover/blob/main/docs/engineering-report.tex)
- **[Ember wildfire-prevention rover](https://github.com/MatthewSak/ember-wildfire-rover)** — Built the rover and its embedded controls for a team prototype that won Best Startup at SOON Fall 2026. [PDF](https://github.com/MatthewSak/ember-wildfire-rover/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/ember-wildfire-rover/blob/main/docs/engineering-report.tex)

## PCB and RF design

- **[VectorUSB RF measurement board](https://github.com/MatthewSak/vectorusb-rf)** — Designed a four-layer RF readout board and firmware at GeePs. The assembled prototype passed its initial 1.427–5.95 GHz bench sweep. [PDF](https://github.com/MatthewSak/vectorusb-rf/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/vectorusb-rf/blob/main/docs/engineering-report.tex)
- **[Underwater robot tether interface](https://github.com/MatthewSak/auv-interface-pcb)** — Designed a USB-C interface with nominal 90 Ω differential routing and ESD protection. [PDF](https://github.com/MatthewSak/auv-interface-pcb/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/auv-interface-pcb/blob/main/docs/engineering-report.tex)

## Embedded systems, networking, and software

- **[ESP8266 weather station](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station)** — Built a sensor node that sends temperature and humidity readings to Adafruit IO. The repository includes the original source. [PDF](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station/blob/main/docs/engineering-report.tex)
- **[Infrared heartbeat monitor](https://matthewsakhno.com/infrared-heartbeat-monitor/)** — Conditioned the signal from an infrared phototransistor and used an ESP32 to measure intervals between pulses.
- **[OpenWrt connectivity recovery](https://github.com/MatthewSak/captive-portal-recovery)** — Built an OpenWrt recovery check that distinguishes a live Wi-Fi link from working internet access. [Run the monitor tests](https://github.com/MatthewSak/captive-portal-recovery/tree/main/monitor) [PDF](https://github.com/MatthewSak/captive-portal-recovery/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/captive-portal-recovery/blob/main/docs/engineering-report.tex)
- **[AMP status for Discord](https://github.com/MatthewSak/AMP-Discord-Webhook)** — Wrote an integration that posts game server status through Discord webhooks. [PDF](https://github.com/MatthewSak/AMP-Discord-Webhook/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/AMP-Discord-Webhook/blob/main/docs/engineering-report.tex)
- **[spce.ca web experiments](https://github.com/MatthewSak/spce.ca)** — Early HTML, CSS, and JavaScript experiments, preserved in the original repository. [PDF](https://github.com/MatthewSak/spce.ca/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/spce.ca/blob/main/docs/engineering-report.tex)

The project READMEs link to public demos, test evidence, and source code where available.

## Prototypes and systems tools

- **[12-joint quadruped](https://github.com/MatthewSak/quadruped-prototype)** — Designed a printable chassis and legs in Python CAD. The first leg parts are printed. Full assembly and walking tests are pending. [Design case study](https://matthewsakhno.com/quadruped-prototype/) [PDF](https://github.com/MatthewSak/quadruped-prototype/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/quadruped-prototype/blob/main/docs/engineering-report.tex)
- **[Illumination-aware motion detection](https://github.com/MatthewSak/illumination-aware-motion)** — Built a fixed-camera detector that rejects exposure shifts. Run the five synthetic tests from the repo. [PDF](https://github.com/MatthewSak/illumination-aware-motion/blob/main/docs/engineering-report.pdf) · [LaTeX](https://github.com/MatthewSak/illumination-aware-motion/blob/main/docs/engineering-report.tex)
- **[Codex Safari Bridge](https://github.com/MatthewSak/codex-safari-bridge)** — Adapted a mobile Codex interface and built a public demo with fictional conversations. [Try the offline demo](https://matthewsakhno.com/portfolio-assets/codex-safari-workflow-demo.html). [PDF](https://github.com/MatthewSak/codex-safari-bridge/blob/main/report/safari-bridge.pdf) · [LaTeX](https://github.com/MatthewSak/codex-safari-bridge/blob/main/report/safari-bridge.tex)
- **[macOS Background Launcher](https://github.com/MatthewSak/macos-background-launcher)** — Wrote a shell launcher that uses native task priority and a lock for background work. Includes a Mac smoke test. [PDF](https://github.com/MatthewSak/macos-background-launcher/blob/main/docs/technical-note.pdf) · [LaTeX](https://github.com/MatthewSak/macos-background-launcher/blob/main/docs/technical-note.tex)

## Project demos

- [Underwater ROV shallow-water test](https://matthewsakhno.com/rov-pool-test-video/) · Pilot console, ballast operation, and the vehicle in the test tank.
- [VectorUSB local oscillator field simulation](https://matthewsakhno.com/vectorusb-lo-field-simulation/) · Simulated electric field around the differential traces.
- [Ember rover leaf-detection demo](https://matthewsakhno.com/ember-leaf-perception-demo/) · Outdoor test of the team’s phone-perception app.

### ROV hydrodynamics

[System diagram, data, and full-size plots](https://github.com/MatthewSak/underwater-rov#simulation-plots)

### ROV structural study

[Structural report (PDF)](https://github.com/MatthewSak/underwater-rov/blob/main/simulation/structural/AUV-structural-study-v4.pdf) · [LaTeX source](https://github.com/MatthewSak/underwater-rov/blob/main/simulation/structural/AUV-structural-study-v4.tex)
