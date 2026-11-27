# ESP32 Temperature Monitor (ESPHome)

ESPHome configuration for a generic ESP32 board (`esp32dev`, Arduino framework) that reads a DHT22 temperature/humidity sensor, shows the readings on an SSD1306 OLED display, and publishes them to MQTT as JSON.

## Hardware

| Component | Connection |
| --- | --- |
| ESP32 board | Generic ESP32 (`esp32dev`) |
| DHT22 | Data pin on `GPIO4` (use a pull-up resistor if your module does not include one) |
| SSD1306 OLED 128x64 (I2C) | `SDA` on `GPIO21`, `SCL` on `GPIO22`, I2C address `0x3C` |

## What the config does

- **DHT22 sensor** — reads temperature and humidity every `5s`, with one decimal place of precision.
- **OLED display** — refreshes every `2s`, showing the temperature, humidity, and placeholder values (`--.-`) until valid readings are available.
- **MQTT** — connects to `mosquitto.raspi-home:1883` with discovery disabled. Every `3s`, if both sensors have valid state, it publishes JSON to `esp32/sensors`:

  ```json
  {
    "temperature": { "value": 21.5, "unit": "°C" },
    "humidity": { "value": 48.2, "unit": "%" }
  }
  ```

- **Wi-Fi** — credentials are loaded from a `secrets.yaml` file. If connecting fails, the device starts an access point named `ESP32-Temperature` with a captive portal so credentials can be entered.
- **API / OTA** — the ESPHome native API and over-the-air updates are enabled for management from Home Assistant or the ESPHome dashboard.
- **Logger** — serial logging is enabled for debugging.

## Setup

1. Install ESPHome (via the Home Assistant add-on, the ESPHome CLI, or the dashboard).
2. Create a `secrets.yaml` file in this directory with your Wi-Fi credentials:

   ```yaml
   wifi_ssid: "your-wifi-ssid"
   wifi_password: "your-wifi-password"
   ```

   If you use the Home Assistant ESPHome add-on, these secrets are usually already defined in the add-on's main `secrets.yaml`.

3. Adjust the MQTT broker address in `temperature-sensor.yaml` if `mosquitto.raspi-home` does not resolve on your network.
4. Validate and compile the configuration, then flash it to the ESP32 over USB:

   ```bash
   esphome compile temperature-sensor.yaml
   esphome upload temperature-sensor.yaml
   ```

   After the first flash, further updates can be installed over OTA with `esphome upload temperature-sensor.yaml` or from the ESPHome dashboard.

5. Use `esphome logs temperature-sensor.yaml` to watch serial/OTA logs if you need to troubleshoot.

## Notes

- The fallback access point currently uses the hardcoded password `12345678`. Change it before deploying on a real network.
- The I2C bus is configured with `scan: true`, so ESPHome logs detected I2C devices at boot — useful if the display does not show up at `0x3C`.
- Fonts are fetched from Google Fonts (`gfonts://Roboto`) at compile time, so compilation requires internet access.
- MQTT discovery is disabled; consumers must subscribe to `esp32/sensors` explicitly.
