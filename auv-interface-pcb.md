# USB-C tether interface PCB

[Project index](README.md) · [Full case study](https://matthewsakhno.com/auv-interface-pcb-with-differential-routing/)

An interface board for bringing USB data and power from an external tether to an onboard NVIDIA Jetson. I designed the schematic and PCB layout in KiCad, with a 90 Ω differential routing target for the USB pair.

| | Details |
| --- | --- |
| **My work** | Schematic, component selection, board layout and routing |
| **Evidence** | Schematic, layout and 3D render |
| **Stage** | Board design |
| **Date** | June 2026 |

![KiCad render of the compact USB-C tether interface board](https://matthewsakhno.com/wp-content/uploads/2026/06/page1-render-crop.jpg)

## Route the data pair first

The USB pair runs on the top copper from the USB-C receptacle through a flow-through USBLC6-2SC6 ESD array and a common-mode choke to the JST-GH connector. I routed both traces together and kept the data path free of vias. I moved VBUS to the bottom layer where it needed to pass the protection package. That gave the data pair the straighter route and kept power out of its way.

The schematic places 100 nF and 10 µF decoupling on VBUS. The design also uses a continuous ground pour. These were design choices for a compact board that would sit near thruster electronics. [Open the published schematic](https://matthewsakhno.com/wp-content/uploads/2026/06/02-image1.webp).

## Validation scope

The published evidence is the design. Bring-up would start with continuity and power checks, then verify USB enumeration and data transfer through the representative tether. The [powered underwater robot trials](https://matthewsakhno.com/engineering-a-modular-autonomous-underwater-vehicle/) are documented separately.
