# esphome-lab-1

This is a lab: a place to try things out with ESP32 boards, ESPHome and Home Assistant. Expect configurations to change as I experiment.

## What's here

| Path | Description |
|---|---|
| `temperature/temperature.yaml` | Temperature and humidity station with a DHT22 and an SSD1306 OLED display. The reading blinks when it drops below a threshold that you set from Home Assistant. |
| `mi-esp32.yaml` | Basic ESP32 node with the status LED, WiFi signal, uptime, IP address and a restart button. |
| `docs/tutorial-temperature.md` | Step-by-step tutorial for the temperature station, written in Spanish. |

## Running a configuration

Install ESPHome:

```bash
python3 -m venv esphome-venv
source esphome-venv/bin/activate
pip install esphome
```

The secrets are not in the repository. [secrets-example.yaml](secrets-example.yaml) lists the values you need. Copy it as `secrets.yaml` into the folder of the configuration you want to run, and fill it in:

```bash
cp secrets-example.yaml temperature/secrets.yaml
```

`mi-esp32.yaml` is in the root folder, so its `secrets.yaml` goes there.

Then, from the configuration's folder, flash the board over USB the first time:

```bash
esphome run temperature.yaml
```
