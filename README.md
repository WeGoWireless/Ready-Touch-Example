# Ready Touch 2.8

A programmable ESP32-S3 touchscreen development platform for Arduino developers, makers and home automation projects. Use it on a desktop stand or mounted on a wall.

**[Product information at WeGoWireless.com](https://wegowireless.com/)** · **[WeGoWireless board package](https://github.com/WeGoWireless/WeGoWireless-ESP32-Boards)**

![Ready Touch 2.8 thermostat application](images/Thermostat.png)
![Ready Touch 2.8 hardware demonstration sketch](images/AppExample.png)

The thermostat is an example of what you can build. This repository contains a hardware demonstration sketch, not the complete thermostat application.

## Getting started with Arduino IDE

### 1. Install the board support

In Arduino IDE, open **File → Preferences** and add both URLs to **Additional Boards Manager URLs** (one per line in the URL editor):

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
https://raw.githubusercontent.com/WeGoWireless/WeGoWireless-ESP32-Boards/main/package_wegowireless_esp32_index.json
```

1. Open **Tools → Board → Boards Manager**.
2. Install **esp32 by Espressif Systems**. Start with version **3.3.11**, the version tested with the WeGoWireless board package.
3. Install **WeGoWireless ESP32 Boards**, version **0.1.3**.
4. Select **Tools → Board → WeGoWireless ESP32 Boards → WeGoWireless RdyTouch2.8**.

The WeGoWireless board package reuses the Espressif Arduino-ESP32 core; it does not bundle or fork the core. The older Adafruit Feather board selection is no longer the recommended configuration.

For Arduino CLI or tooling, the fully qualified board name (FQBN) is:

```text
WeGoWireless:esp32:wegowireless_rdytouch_2_8
```

Board configuration defaults:

| Setting | Value |
| --- | --- |
| MCU | ESP32-S3 |
| CPU Frequency | 240 MHz (WiFi) |
| Flash | 8 MB, QIO 80 MHz |
| PSRAM | QSPI PSRAM (2 MB hardware) |
| USB Mode | Hardware CDC and JTAG |
| USB CDC On Boot | Enabled |
| Upload Mode | UART0 / Hardware CDC |
| Partition Scheme | OTA Max App (No SPIFFS) |
| Upload Speed | 921600 (reduce if uploads are unreliable) |
| Erase All Flash Before Sketch Upload | Disabled |

The default partition table supports two application slots, each 4,128,768 bytes. When migrating from firmware installed with a different partition table, perform the first upload over USB; normal OTA updates do not replace the partition table. Back up any settings or data you need before changing partitions or erasing flash.

See the [board package repository](https://github.com/WeGoWireless/WeGoWireless-ESP32-Boards) for the current package details and board definitions.

### 2. Install the libraries

Use Arduino IDE's Library Manager to install the following libraries by name (and accept any dependency prompts):

| Library | Purpose |
| --- | --- |
| [Adafruit ILI9341](https://github.com/adafruit/Adafruit_ILI9341) | TFT display |
| [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library) | Graphics |
| [Adafruit BusIO](https://github.com/adafruit/Adafruit_BusIO) | Adafruit library dependency |
| [XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen) | Resistive touch |
| [Adafruit DS248x](https://github.com/adafruit/Adafruit_DS248x) | One-Wire bridge |
| [RTClib](https://github.com/adafruit/RTClib) | DS3231 real-time clock |
| [Adafruit MAX1704X](https://github.com/adafruit/Adafruit_MAX1704X) | Battery fuel gauge |

The ESP32 core supplies Wire, SPI, SD, WiFi, WebServer, DNSServer, ESPmDNS, Preferences and ArduinoOTA. If a library is not available in Library Manager, install its upstream release ZIP using **Sketch → Include Library → Add .ZIP Library**.

### 3. Open and upload the sketch

Download or clone the repository. In Arduino IDE the sketch folder must be named **Ready Touch example** to match **Ready Touch example.ino**. If downloading the GitHub ZIP, rename the extracted repository folder accordingly. Keep the font headers, `html.h` and `images/` folder with the sketch.

1. Open `Ready Touch example.ino`.
2. Confirm **WeGoWireless RdyTouch2.8** is selected.
3. Connect a USB-C data cable to the controller and power it on with the center button (hold for about one second).
4. Select the detected serial port, then **Verify** and **Upload**.
5. Open Serial Monitor at 115200 baud.

If USB upload fails, use the rear BOOT and RESET buttons to enter the ESP32-S3 download mode: hold BOOT, briefly press RESET, then release BOOT and select the bootloader port. Lower the upload speed if needed. Use a development unit with no external loads connected while testing relay behavior.

### Visual Studio with Visual Micro

Install the same Arduino board packages and libraries, then open `Ready Touch example.sln`. Select **WeGoWireless RdyTouch2.8** and your actual USB port in Visual Micro; rebuild so it regenerates local IntelliSense and toolchain paths. The checked-in Visual Micro project originated with an older ESP32 core and Adafruit board selection; do not rely on its cached settings.

### Compatibility status

The board package identifies Arduino-ESP32 3.3.11 as tested. The maintainer has successfully compiled the migrated example and confirmed that it operates on Ready Touch 2.8 hardware. This is a functional hardware demonstration; complete regression testing and a reproducible clean build across library versions have not yet been established. Report issues with the board package/core and library versions, build log and hardware revision.

## Hardware demonstration

- Press the four programmable front buttons to see the B1–B4 indicators and hear the piezo.
- Read the onboard DS18B20 temperature sensor via the DS248x One-Wire bridge.
- Display time from the DS3231 RTC.
- Detect and mount the microSD card.
- Toggle the three latching relays using touch buttons.
- View analog and contact/EOL input values and external-power sensing.
- Hold the center power button for approximately five seconds to switch off.

## Network demonstration

The sketch starts the **Ready Touch 2.8** Wi-Fi access point and serves a local web interface at [http://192.168.4.1](http://192.168.4.1). Connect a phone or computer to the access point, open the page, and use **Change WiFi Network** to select a network and enter its password. After connecting, use the controller's LAN IP address or `http://ReadyTouch.local` where mDNS is supported.

**Development use only:** this example uses an open configuration access point, plain HTTP and unauthenticated OTA. Use it on an isolated, trusted test network with a disposable Wi-Fi credential, never expose it to the Internet, and secure or disable the setup web server, AP and OTA in your own deployment. OTA requires a compatible installed partition layout and reachable device. Firmware updates can alter relay states; disconnect external loads before testing.

![Local status page](images/FirmwareWebPageMain640.png)
![Wi-Fi scan page](images/FirmwareWebPageScan640.png)

## Hardware overview

- ESP32-S3-WROOM-1, 8 MB flash and 2 MB PSRAM.
- 2.8-inch 320 × 240 color TFT with resistive touch (the example uses Adafruit ILI9341 and XPT2046_Touchscreen libraries).
- GPIO-controlled backlight, piezo speaker, four programmable buttons and a separate power button.
- Three normally-open 2 A latching relays, two GPIO/contact/EOL inputs and external-power sensing.
- DS3231 RTC with backup battery holder, on-board DS18B20, DS248x One-Wire bridge and optional SCD41.
- 2-pin JST-PH battery connector, MAX1704x fuel gauge, MCP73831 charger and visible charge LED.
- Side-access microSD and USB-C, rear BOOT/RESET buttons, prototyping area with I²C and GPIO.
- 5–24 V AC/DC power input via screw terminal or 5.5 × 2.1 mm jack.
- Desktop stand and wall mounting options.

The board package provides the following standard Arduino pin aliases; the sketch contains the remaining peripheral pin definitions.

| Bus | Signal | GPIO |
| --- | --- | --- |
| I²C | SDA / SCL | 2 / 1 |
| SPI | MOSI / MISO / SCK / SS | 35 / 37 / 36 / 39 |

![Front controls](images/Top-Notes.jpg)
![Rear connections](images/Bottom-Notes.jpg)
![PCB and components](images/PCB-Bottom.jpg)

### Hardware and power precautions

Use only a compatible **protected 3.7 V lithium-polymer battery**. Disconnect power before removing the enclosure or modifying its USB-access breakaway tabs. Use a compatible low-voltage supply and verify wiring, relay load ratings and application-specific protection. The latching relays retain mechanical state without coil power; the demo is not a safety controller and must not be relied on for critical heat, refrigeration or equipment protection.

## Build your own applications

Possible projects include thermostats, temperature monitoring, weather displays and custom local control panels. The hardware demonstration is a starting point for developing your own application.

## Purchasing and support

See [WeGoWireless.com](https://wegowireless.com/) for product information and availability. Intended for developers familiar with ESP32 programming and electronics. A schematic is not included. The software is provided under the [repository license](LICENSE.txt).

Thank you for supporting WeGoWireless!
