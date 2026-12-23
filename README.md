<!-- Project visuals are stored in /assets. Keep these relative paths when moving the README. -->

<p align="center">
  <img src="assets/doorbell-banner.svg" alt="MERN ESP Doorbell - ESP32-CAM camera server project banner" width="100%" />
</p>

<h1 align="center">MERN ESP Doorbell</h1>

<p align="center">
  <strong>An ESP32-CAM based Wi-Fi camera prototype and starting point for a smart doorbell.</strong>
  <br />
  Capture and view camera output over your local network using the ESP32 camera web server.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-ESP32--CAM-E7352C?logo=espressif&logoColor=white" alt="ESP32-CAM" />
  <img src="https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-00979D?logo=arduino&logoColor=white" alt="Arduino C++" />
  <img src="https://img.shields.io/badge/Camera-AI%20Thinker-2563EB" alt="AI Thinker" />
  <img src="https://img.shields.io/badge/Network-Wi--Fi-0EA5E9" alt="Wi-Fi" />
  <img src="https://img.shields.io/badge/Hardware-Ready%20%26%20Tested-16A34A" alt="Hardware ready and tested" />
</p>

---

## About the project

**MERN ESP Doorbell** is an ESP32-CAM camera prototype intended to serve as the hardware foundation for a connected doorbell. The current firmware connects an AI Thinker ESP32-CAM board to Wi-Fi, starts the camera web interface, and exposes camera-control, still-image capture, and MJPEG stream endpoints.

The repository also contains backend/ and frontend/ directories, but those are currently placeholders. The committed application is the ESP32-CAM firmware; a Node/Express backend, React dashboard, database, push-button event flow, and visitor-notification system are not implemented in this repository yet.

> **Current hardware status — ready and tested:** The project owner confirms that the physical ESP32-CAM hardware assembly is complete, has been tested, and is working correctly. The working hardware setup is ready. This confirmation refers to the hardware and camera functions on the assembled device; it does not mean that the unfinished React, Node.js, or database layers in this repository are complete.


## Hardware completion status

<details open>
<summary><strong>Hardware build: complete and working</strong></summary>

The physical hardware for this project is **assembled, ready, and tested**. As confirmed by the project owner, the hardware setup is working correctly and the current hardware functions are operating as expected.

| Hardware milestone | Status |
|---|---|
| ESP32-CAM hardware assembly | ✅ Complete |
| Camera module and board setup | ✅ Ready |
| Wi-Fi camera setup | ✅ Tested by the project owner |
| Camera web interface and stream | ✅ Reported working |
| Hardware readiness | ✅ Ready for demonstration |

**Scope clarification:** This is the verified status of the physical hardware build as reported by the project owner. The `backend/` and `frontend/` folders in this repository are still placeholders; a MERN application, database, user login, and cloud notifications have not been implemented here.

</details>

## Hardware gallery

### ESP32-CAM module

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/ESP32-CAM.jpg" alt="ESP32-CAM module reference photograph" width="430" />
</p>

<p align="center"><sub>Representative ESP32-CAM board photograph for hardware reference — not a photograph of the project's assembled unit. Photo by <a href="https://commons.wikimedia.org/wiki/User:Nowforever">Nowforever</a>, licensed under <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.</sub></p>

### Board pinout reference

<p align="center">
  <img src="assets/esp32cam-pinout.svg" alt="AI Thinker ESP32-CAM board pinout reference" width="100%" />
</p>

### Programming and wiring reference

<p align="center">
  <img src="assets/esp32cam-programming-wiring.svg" alt="ESP32-CAM serial programming and power wiring reference" width="100%" />
</p>

> The diagrams above are reference visuals for the AI Thinker ESP32-CAM board selected in this repository. They are not photographs of your specific assembled hardware. For a future project showcase, replace or supplement them with your own clear photos of the completed physical build and a screenshot of its working camera stream.

## Project preview

<p align="center">
  <img src="assets/esp32cam-architecture.svg" alt="Current ESP32-CAM camera-server architecture and planned web application extension" width="100%" />
</p>

## What is implemented

| Component | Current state | Details |
|---|---|---|
| ESP32-CAM firmware | Implemented | Arduino sketch initializes the camera and connects to Wi-Fi. |
| Camera board profile | Implemented | AI Thinker pin mapping is selected in board_config.h. |
| Camera web interface | Included | Browser interface is embedded in camera_index.h. |
| Camera controls | Included | HTTP handlers expose status and camera-control endpoints. |
| Still image capture | Included | A capture endpoint is registered. |
| Live camera stream | Included | MJPEG stream server runs on a separate HTTP port. |
| Node.js / Express backend | Not implemented | backend/server.js is currently empty. |
| React frontend | Not implemented | frontend/package.json is currently empty. |
| MongoDB / visitor history | Not implemented | No database integration is present. |
| Doorbell button / notifications | Not implemented | No button-triggered alert flow is present in the current sketch. |

## How the current system works

<p align="center">
  <img src="assets/camera-endpoints.svg" alt="ESP32-CAM camera web server endpoints and browser access" width="100%" />
</p>

1. The ESP32-CAM starts and initializes its camera using the selected AI Thinker pin configuration.
2. The board joins the Wi-Fi network configured in the Arduino sketch.
3. The firmware starts the camera HTTP server.
4. The board prints its local IP address in the Serial Monitor.
5. A browser on the same network can open the camera interface and access capture, status, control, and stream routes.

### Server ports

The current firmware uses the default ESP-IDF HTTP server port (normally **80**) for the main camera interface and registers a second server on the next port (normally **81**) for the video stream.

- Main camera interface: http://<ESP32-CAM-IP>/
- MJPEG stream: http://<ESP32-CAM-IP>:81/stream

Replace <ESP32-CAM-IP> with the IP address printed in the Serial Monitor.

## Hardware and software requirements

### Hardware

- AI Thinker ESP32-CAM board (the selected pin map in this repository).
- USB-to-TTL programmer or a compatible ESP32-CAM upload board.
- Stable 5 V power supply suitable for the ESP32-CAM board.
- Jumper wires.
- Wi-Fi network accessible to the board and your computer/phone.

### Software

- Arduino IDE.
- Espressif ESP32 board support installed in Arduino IDE.
- A serial terminal / Arduino Serial Monitor.
- A phone or computer with a browser on the same local network.

## Getting started

### 1. Clone this repository

~~~bash
git clone https://github.com/CodeX-Anurag/Mern-ESP-Doorbell.git
cd Mern-ESP-Doorbell
~~~

### 2. Install ESP32 board support

Install the Espressif ESP32 platform in Arduino IDE using the Boards Manager. Select the **AI Thinker ESP32-CAM** board profile when compiling and uploading.

The repository's ESP-CAM-MODULE/board_config.h already selects:

~~~cpp
#define CAMERA_MODEL_AI_THINKER
~~~

The camera configuration comments also note that high-resolution operation requires PSRAM and an application partition with at least 3 MB of space. Use board settings appropriate for your exact module.

### 3. Configure your Wi-Fi credentials

Open:

~~~text
ESP-CAM-MODULE/CameraWebServer.ino
~~~

Find the Wi-Fi configuration section and set your own network name and password:

~~~cpp
const char *ssid = "YOUR_WIFI_NAME";
const char *password = "YOUR_WIFI_PASSWORD";
~~~

**Do not commit your real Wi-Fi password to GitHub.** Keep your local credentials out of the public repository. If a real password has already been committed to a public repository, change that Wi-Fi password; deleting it from the latest file does not remove it from earlier Git history.

### 4. Select the board and upload

1. Connect the ESP32-CAM to the programmer, following the programming instructions for your board.
2. In Arduino IDE, select **AI Thinker ESP32-CAM**.
3. Select the correct serial port.
4. Check the board's PSRAM and partition settings.
5. Upload ESP-CAM-MODULE/CameraWebServer.ino.
6. Open Serial Monitor at **115200 baud** and reset the board if required.

### 5. Open the camera page

After the board connects to Wi-Fi, the Serial Monitor prints its local IP address. Open that address in a browser on the same network:

~~~text
http://<ESP32-CAM-IP>/
~~~

Use the camera page to preview the camera and test the controls available in the firmware. The separate stream endpoint is:

~~~text
http://<ESP32-CAM-IP>:81/stream
~~~

If the page does not load, check the serial output, Wi-Fi connection, power supply, and that your phone/computer is on a network that can reach the ESP32-CAM.

## Camera endpoints

The routes below are registered in ESP-CAM-MODULE/app_httpd.cpp. The main camera server uses HTTP GET handlers; the stream route is registered on the separate stream server.

| Route | Port | Purpose |
|---|---:|---|
| / | 80 | Embedded camera control page |
| /status | 80 | Camera status information |
| /control | 80 | Camera setting controls |
| /capture | 80 | Capture a still image |
| /bmp | 80 | BMP image endpoint |
| /xclk | 80 | Camera clock control |
| /reg | 80 | Sensor register control |
| /greg | 80 | Read sensor register |
| /pll | 80 | Camera PLL configuration |
| /resolution | 80 | Frame-size / resolution control |
| /stream | 81 | Live MJPEG stream |

These endpoints are provided by the existing ESP32 camera-server implementation. They are not REST endpoints from a Node.js backend.

## Repository structure

~~~text
Mern-ESP-Doorbell/
│
├── assets/
│   ├── doorbell-banner.svg
│   ├── esp32cam-architecture.svg
│   ├── camera-endpoints.svg
│   ├── esp32cam-pinout.svg
│   └── esp32cam-programming-wiring.svg
│
├── ESP-CAM-MODULE/
│   ├── CameraWebServer.ino   # Camera initialization and Wi-Fi setup
│   ├── app_httpd.cpp         # Camera HTTP routes and stream server
│   ├── board_config.h        # Selected camera board profile
│   ├── camera_pins.h         # Camera GPIO pin mappings
│   ├── camera_index.h        # Embedded camera web interface
│   ├── ci.json
│   └── partitions.csv
│
├── backend/
│   ├── package.json          # Incomplete placeholder
│   └── server.js             # Currently empty
│
├── frontend/
│   └── package.json          # Currently empty
│
├── extrainfo.txt
├── LICENSE
└── README.md
~~~

## Troubleshooting

| Problem | What to check |
|---|---|
| ESP32-CAM does not connect to Wi-Fi | Verify the SSID/password, signal strength, and 2.4 GHz network availability. |
| Camera initialization fails | Check the selected AI Thinker board profile, camera ribbon connection, PSRAM setting, and power supply. |
| Serial Monitor shows no output | Select the correct COM port and use 115200 baud. |
| Browser cannot open the camera page | Use the IP printed by the board, keep the client on the same reachable network, and check router isolation/firewall settings. |
| Camera page opens but stream fails | Try the stream URL with port 81 and check whether the network allows access to that port. |
| Image is unstable or board resets | Use a stable power supply and short, secure connections. |

## Security notes

- The camera sketch uses Wi-Fi credentials in source code. Replace any credentials that have been exposed in a public commit.
- The camera server does not implement application-level login in this project. Anyone who can reach the device on the network may be able to access its camera interface.
- Keep the prototype on a trusted local network. Do not expose the camera directly to the public internet without adding authentication, encryption, and access controls.
- Avoid publishing private camera feeds, network names, passwords, or other secrets in screenshots and commits.

## Roadmap

The following are ideas for the next development phase, not features currently implemented:

- [ ] Add a physical doorbell push button and debounce handling.
- [ ] Send a visitor event from the ESP32-CAM to a Node.js / Express API.
- [ ] Build a React dashboard for camera access and visitor events.
- [ ] Add secure user authentication and device authorization.
- [ ] Store event metadata and visitor history in a database.
- [ ] Add browser or mobile notifications for doorbell events.
- [ ] Add environment-based configuration and deployment documentation.

## License

This repository includes a GNU General Public License v3.0 license file. See LICENSE for the exact  terms.

## Author

**Anurag** · [GitHub](https://github.com/CodeX-Anurag)

<p align="center">
  <sub>Built as an embedded-systems and IoT learning project.</sub>
</p>
