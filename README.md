# Van GPS Level Sensor

ESP32-based sensor for vehicle tracking and leveling, designed for RV/van use with Home Assistant integration.

## Hardware

### Microcontroller
- **Seeed Studio XIAO ESP32-S3**

### Sensors
- **GY-521 (MPU-6050)** - 6-axis accelerometer/gyroscope for pitch and roll measurement
- **GY-GPS6MV2 (NEO-6M)** - GPS module for location tracking

## Wiring

### MPU-6050 (GY-521 Breakout)

| GY-521 Pin | XIAO ESP32-S3 Pin |
|------------|-------------------|
| VCC        | 3V3               |
| GND        | GND               |
| SDA        | GPIO5 (D4)        |
| SCL        | GPIO6 (D5)        |

### GPS Module (GY-GPS6MV2)

| GPS Pin | XIAO ESP32-S3 Pin |
|---------|-------------------|
| VCC     | 3V3 or 5V         |
| GND     | GND               |
| TX      | GPIO44 (D7/RX)    |
| RX      | GPIO43 (D6/TX)    |

> **Note:** GPS TX connects to MCU RX, and GPS RX connects to MCU TX (crossover).

## ESPHome Configuration

See `vantelemetry.yaml` for the full ESPHome configuration.

### Features
- **Level sensing** - Calculates pitch and roll from accelerometer data with configurable zero offset
- **GPS tracking** - Latitude, longitude, altitude, speed, course, satellite count, and HDOP
- **Zero Level button** - Calibrate level readings when parked on a flat surface
- **Fallback AP** - Creates a WiFi hotspot if unable to connect to home network

## Home Assistant Map Integration

ESPHome GPS sensors export latitude and longitude as separate sensor entities, but Home Assistant's map requires a `device_tracker` entity. Since ESPHome doesn't have native device tracker support for GPS, you need an automation to bridge them.

### Setup

1. Go to **Settings → Automations → Create Automation**
2. Switch to YAML mode and paste:

```yaml
alias: "Update Van GPS"
trigger:
  - platform: state
    entity_id: sensor.vantelemetry_latitude
action:
  - service: device_tracker.see
    data:
      dev_id: van_gps
      gps:
        - "{{ states('sensor.vantelemetry_latitude') | float }}"
        - "{{ states('sensor.vantelemetry_longitude') | float }}"
```

3. Save the automation

This creates a `device_tracker.van_gps` entity that updates whenever the latitude sensor changes. Add a **Map card** to your dashboard and select `device_tracker.van_gps` to see your vehicle's location.

## Sensor Notes

### GPS
- Cold start takes 1-5 minutes for first fix
- Satellites > 4 required for valid position
- HDOP < 2 indicates good horizontal accuracy

### Level Sensor
- Mounting orientation determines which axis reads gravity (~9.8 m/s²)
- Use "Zero Level" button when parked level to calibrate
- Pitch/Roll formulas assume sensor mounted on its side (X-axis vertical)

## Enclosure

![Case Design](case/CaseScreenShot.png)

Fusion 360 design and STL files are in the `/case` folder. Printed in ASA for heat resistance.

- Light colors recommended (white, light gray, tan) to reflect sunlight
- Include ventilation holes for heat dissipation
