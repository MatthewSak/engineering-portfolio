# Ember | Rover for clearing dry leaf litter

[Portfolio](README.md) · [Full case study](https://matthewsakhno.com/ember-wildfire-rover/) · [Team demo](https://devpost.com/software/soon-2026)

![The Ember prototype at SOON with its aluminium arm, phone mount and collection bin](https://matthewsakhno.com/portfolio-assets/ember-20261027/ember-demo-1800.webp)

*The assembled rover paired a rotating scoop arm with a phone mounted above the chassis.*

| | |
|---|---|
| **My role** | Mechanical design, fabrication, electronics, and embedded control |
| **Build** | ESP32 · independent wheel drive · aluminium arm · printed mounts |
| **Result** | Assembled prototype and separate perception and simulation demos · Best Startup at SOON Fall 2026 |

## What I built

The immediate problem was getting a scoop close enough to the ground to capture loose leaves. I built a bearing-supported rotating base and a lifting arm that could reach past the wheels and turn toward the collection bin. A direct-mounted scoop reduced the number of printed joints I needed to align.

I wired the wheel drivers and servo supply and wrote controls for the ESP32. A Wi-Fi dashboard let me test the drive and arm outputs independently. The manual test firmware stopped the wheels after 500 ms without fresh commands and rejected delayed moves after a newer stop. [Hardware and controls](https://matthewsakhno.com/ember-wildfire-rover/)

## What we demonstrated

I verified wheel direction and the local command timeout on the assembled rover. The phone detected leaves outdoors, and the team exercised the full collection sequence in its simulator. The next hardware milestone was an integrated outdoor trial measuring successful pickups, missed targets, and obstacle stops. Leon Si built the mobile app. Parth Jairam and Donald Lee worked on the team software, including mapping and navigation. [SOON submission and award](https://devpost.com/software/soon-2026)
