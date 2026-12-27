# Temperature and humidity station

An ESP32 reads a DHT22 sensor, shows the values on an OLED display and sends them to Home Assistant. The temperature blinks when it drops below a threshold that you set from Home Assistant. The configuration is in [temperature.yaml](temperature.yaml).

## Hardware

- ESP32 DevKit board (`esp32dev`) with a USB-C port
- DHT22 sensor module with three pins (`+`, `out`, `-`)
- SSD1306 OLED display, 128x64, I2C (top 16 rows yellow, the rest blue)
- Jumper wires
- USB charger
- Optional: a mini UPS, so the station keeps running during a power cut

## Wiring

```text
   OLED DISPLAY                   ESP32                   DHT22 SENSOR
  +-------------+           +---------------+           +-------------+
  |         VCC |-----------| 3V3    GPIO18 |-----------| +           |
  |         GND |-----------| GND    GPIO4  |-----------| out         |
  |         SCL |-----------| GPIO22 GND    |-----------| -           |
  |         SDA |-----------| GPIO21        |           |             |
  +-------------+           |               |           +-------------+
                            |     USB-C     |
                            +-------+-------+
                                    |
                                    | 5 V over USB
                                    |
                            +-------+-------+
                            |   MINI UPS    |  (optional)
                            +-------+-------+
                                    |
                            Charger / wall socket
```

The sensor takes its power from GPIO18, which the configuration keeps switched on. The display is powered from the 3V3 pin.

Without the mini UPS, plug the USB cable straight into the charger.
