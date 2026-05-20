# SafeChild — IoT Car Seat Monitor
This is a Project that I completed as a capstone for an intensive 400 hour IoT boot camp.

A two-device IoT system that monitors a child's car seat buckle and alerts the parent if the child is left unattended. Built on the Particle P2 platform using Bluetooth Low Energy and MQTT cloud messaging.

## How It Works

**Car Seat Monitor** — A Hall effect sensor detects whether the seat belt buckle is engaged. The device continuously broadcasts its buckle status over BLE and provides a visual indicator via an onboard RGB LED.

**Key Fob** — Attaches to the parent's keychain and maintains a BLE connection to the car seat monitor. It tracks the last known buckle state. If the devices go out of BLE range while the buckle is still engaged, the fob triggers an audible alarm (buzzer), haptic feedback (vibration motors), and a flashing red LED. At the same time, it automatically publishes a danger alert to Adafruit IO, which can be used to send a text message to the parent's phone.

## Devices

| Device | Role | Communication |
|---|---|---|
| Hall Sensor Unit | BLE Peripheral — reads buckle state | BLE GATT (NOTIFY) |
| Key Fob | BLE Central — monitors fob, triggers alerts | BLE + WiFi + MQTT |

## Hardware

**Car Seat Monitor**
- Particle P2
- Digital Hall effect sensor (pin D8)
- WS2812B NeoPixel LED (pin D2)

**Key Fob**
- Particle P2
- WS2812B NeoPixel LED (SPI1)
- Piezo buzzer (pin D16)
- 2x vibration motors (pins D1, D6)

Wiring diagrams for both devices are included as Fritzing schematics (`.fzz` files).

## Libraries

- [Adafruit NeoPixel for Particle](https://github.com/technobly/Particle-NeoPixel) v1.0.3
- [Adafruit MQTT for Particle](https://github.com/adafruit/Adafruit_MQTT_Library) v1.6.1

## Cloud Integration

The Key Fob publishes to three Adafruit IO feeds:

| Feed | Values |
|---|---|
| `SafeChildText` | Human-readable status message |
| `SafeChildLight` | `1` = danger alert active |
| `SafeChildFobRange` | `1` = devices out of range |

## Credentials Setup

The Key Fob requires an Adafruit IO account. Create `Key_Fob/src/credentials.h` with the following:

```cpp
#define AIO_SERVER     "io.adafruit.com"
#define AIO_SERVERPORT 1883
#define AIO_USERNAME   "YOUR_USERNAME"
#define AIO_KEY        "YOUR_AIO_KEY"
```

This file is gitignored and should never be committed.

## Project Structure

```
IoT_Capstone/
├── Hall_Sensor/           # Car seat monitor firmware
│   └── src/Hall_Sensor.cpp
├── Key_Fob/               # Key fob firmware
│   └── src/Key_Fob.cpp
├── SafeChild Hall Effect Sensor.fzz   # Fritzing wiring diagram
└── SafeChild Key Fob.fzz              # Fritzing wiring diagram
```

## Build & Flash

Both projects target the **Particle P2** running **Device OS 5.5.0** and are compiled via the [Particle CLI](https://docs.particle.io/reference/developer-tools/cli/) or Particle Workbench (VS Code extension). CI/CD is configured via GitHub Actions to compile firmware on push.
