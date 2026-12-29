# ESP8266 weather station

[Project index](README.md) · [Source repository](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station) · [Full case study](https://matthewsakhno.com/iot-esp8266-weather-station/)

A USB-powered station that records temperature and relative humidity near a window. I wired the probe, wrote the firmware and set up browser-accessible histories in Adafruit IO.

| | Details |
| --- | --- |
| **Hardware** | ESP8266 and cabled AM2315 temperature and humidity probe |
| **Data path** | I²C → Arduino firmware → Wi-Fi → Adafruit IO |
| **Evidence** | Photos of the physical build and a check that both feeds received readings |
| **Date** | September 2021 |

![ESP8266 weather station with its cabled temperature and humidity probe near the window](https://matthewsakhno.com/wp-content/uploads/2021/09/PXL_20210911_185448271-1-1024x768.webp)

## Put the sensor where the air is

The cabled probe let me keep the ESP8266, wiring breakout and USB power indoors while moving the sensing element closer to the window. The firmware requests temperature and humidity over I²C and publishes them to separate feeds. That makes each quantity easy to chart in its own units.

## Run and check the measurement chain

The [source repository](https://github.com/MatthewSak/IoT-ESP8266-Weather-Station) contains the Arduino sketch and its configuration header. For a local build, set up the ESP8266 Arduino target, install the Adafruit AM2315 and Adafruit IO Arduino libraries, then provide your own network and Adafruit IO settings in a private local copy of `config.h`. The sketch writes to `Temperature_AM2315` and `Humidity_AM2315`.

My check was to place the probe at the window and watch both histories receive readings. That verified the chain from the physical sensor through the network to storage. Separate feeds also made it clear which measurement to investigate if one history stopped updating.
