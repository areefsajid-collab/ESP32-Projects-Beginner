# `> 01_temp_motion_`

> the room is being watched. by a 3-pin sensor.

Reads temperature, humidity and motion, then prints them to the Serial Monitor.

<div align="center">
<img src="build.jpg" width="360" alt="actual build">
<br><code>[REC] the real thing</code>
</div>

## `> hardware`
- ESP32 DevKitC (38-pin)
- DHT11
- PIR sensor
- 800-point breadboard and jumper wires

## `> wiring`

| Sensor | Pin | ESP32 |
|--------|-----|-------|
| DHT11 | VCC / DATA / GND | 3V3 / GPIO 4 / GND |
| PIR | VCC / OUT / GND | 5V / GPIO 27 / GND |

![wiring](wiring.png)

*Logical diagram. Follow the labels printed on your parts.*

## `> execute`
1. Install **DHT sensor library** by Adafruit, with dependencies.
2. Open `01-temp-motion.ino` and upload.
3. Open Serial Monitor at `115200`.
