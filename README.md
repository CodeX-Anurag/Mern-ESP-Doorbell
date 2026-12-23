# ESP32-CAM Smart Doorbell — React + Node.js

<p align="center">
  <img src="assets/doorbell-banner.svg" alt="ESP32-CAM smart doorbell project overview" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%2018-61DAFB?logo=react&logoColor=111827" alt="React 18" />
  <img src="https://img.shields.io/badge/Build-Vite%205-646CFF?logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/API-Express%204-111827?logo=express&logoColor=white" alt="Express 4" />
  <img src="https://img.shields.io/badge/Hardware-ESP32--CAM-E7352C?logo=espressif&logoColor=white" alt="ESP32-CAM" />
  <img src="https://img.shields.io/badge/Status-Prototype-orange" alt="Prototype" />
</p>

A Wi-Fi-enabled smart doorbell prototype that uses an **ESP32-CAM and a physical push button** to capture a visitor image, send it to a Node.js backend, and notify a React dashboard in real time.

The project brings together embedded hardware, HTTP image transfer, local file storage, WebSockets, and a browser-based dashboard.

> **Stack note:** The repository name contains “MERN”, but the current backend does **not** use MongoDB. It currently stores image files on the local filesystem; the implemented stack is ESP32-CAM + React + Node.js + Express.

> **Implementation status:** The repository contains the main hardware, backend, and frontend pieces. There is currently an upload-format mismatch between the ESP32 sketch and the backend route (explained below), so button-to-dashboard image delivery needs that integration issue fixed before the full flow works end to end.

---

## Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Hardware Wiring](#hardware-wiring)
- [Visual Assets](#visual-assets)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Hardware Requirements](#hardware-requirements)
- [Wiring](#wiring)
- [Software Requirements](#software-requirements)
- [Getting Started](#getting-started)
- [Configure the ESP32-CAM](#configure-the-esp32-cam)
- [Backend API and WebSocket](#backend-api-and-websocket)
- [Important Integration Note](#important-integration-note)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Possible Improvements](#possible-improvements)

---

## Overview

A conventional doorbell only tells you that someone has pressed the button. This project is designed to add a visual notification:

1. A visitor presses the physical button connected to the ESP32-CAM.
2. The ESP32-CAM captures a JPEG image.
3. The device attempts to send the image to the backend over Wi-Fi.
4. **When the backend accepts the request format**, Multer stores the image in its local `uploads/` directory.
5. After a successful upload, the backend broadcasts a WebSocket alert to connected dashboard clients.
6. The React dashboard receives the alert and loads the uploaded image from the backend.

The current firmware/backend request-format mismatch prevents steps 4–6 from completing with the unmodified code. See [Important Integration Note](#important-integration-note).

The current backend uses local file storage. **MongoDB is not part of the `mern-doorbell` repository's current backend implementation.**

## How It Works

The diagram below reflects the code currently committed to this repository. The amber dashed connection highlights the upload-format mismatch documented later in this README.

<p align="center">
  <img src="assets/doorbell-architecture.svg" alt="Current smart doorbell software and hardware architecture, including the upload-format mismatch" width="100%" />
</p>

```mermaid
flowchart TD
    A[Visitor presses push button] --> B[ESP32-CAM detects button press]
    B --> C[Capture JPEG image]
    C --> D[ESP32 sends raw image/jpeg]
    D -. current mismatch .-> X[Backend expects multipart/form-data]
    X --> E[Express + Multer upload route]
    E --> F[Save file in backend/uploads]
    F --> G[Broadcast WebSocket alert]
    G --> H[React dashboard receives alert]
    H --> I[Load visitor image over HTTP]
    style X fill:#78350f,stroke:#f59e0b,color:#fff
```

The intended communication uses two channels:

- **HTTP (port 5000):** transfers the image from the ESP32-CAM to the backend.
- **WebSocket (port 8080):** pushes a notification from the backend to the browser without repeatedly polling the server.

## Features

- Physical push-button input on ESP32-CAM GPIO 13.
- Wi-Fi connection from the ESP32-CAM to the local network.
- JPEG image capture using the ESP32 camera driver.
- QVGA image configuration (320 × 240) in the supplied firmware.
- Express upload endpoint using Multer disk storage.
- Timestamp-based image filenames.
- WebSocket notification broadcast to connected clients.
- React dashboard that listens for alerts and displays the visitor image.

> These are capabilities represented in the source code. The upload-format mismatch described in [Important Integration Note](#important-integration-note) must be resolved for the physical-button image flow to work end to end.

## Technology Stack

| Area | Technology |
|---|---|
| Embedded device | ESP32-CAM (AI Thinker pin configuration) |
| Firmware | Arduino C++ / ESP32 Arduino core |
| Frontend | React 18, Vite 5, JavaScript, CSS |
| Backend | Node.js, Express 4 |
| Image upload handling | Multer |
| Real-time communication | WebSocket (`ws`) |
| Image storage | Local filesystem (`backend/uploads/`) |

**Architecture clarification:** Although the repository is named `mern-doorbell`, the current `backend/package.json` does not include MongoDB or Mongoose. Images are written to disk, not to a database.

## Hardware Requirements

- ESP32-CAM module (the firmware pin definitions are for the AI Thinker model).
- Push button.
- Jumper wires.
- Stable power supply suitable for the ESP32-CAM.
- USB-to-TTL serial adapter or another supported method to program the ESP32-CAM.

## Wiring

The firmware configures the button pin as `INPUT_PULLUP`:

| Push button connection | ESP32-CAM |
|---|---|
| One terminal | GPIO 13 |
| Opposite terminal | GND |

With the internal pull-up enabled, the pin reads **HIGH** when the button is idle and **LOW** when it is pressed.

Use a stable power source and check your ESP32-CAM board's programming and power requirements before connecting it. Do not connect the button to a power rail; the supplied sketch expects a GPIO-to-GND button connection.

### Hardware Wiring

<p align="center">
  <img src="assets/doorbell-wiring.svg" alt="ESP32-CAM push-button wiring: GPIO 13 to one switch terminal and GND to the other" width="100%" />
</p>

This is a wiring reference based on the firmware pin definitions, not a photograph of a physical build.

## Software Requirements

- Node.js and npm.
- Arduino IDE with ESP32 board support installed.
- The AI Thinker ESP32-CAM board selected in the Arduino IDE.
- A computer and ESP32-CAM connected to the same Wi-Fi/LAN for local testing.

The `esp_camera.h`, `WiFi.h`, and `HTTPClient.h` headers are used by the firmware and are provided through the ESP32 Arduino environment.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/CodeX-Anurag/mern-doorbell.git
cd mern-doorbell
```

### 2. Start the backend

Open a terminal:

```bash
cd backend
npm install
```

Create the directory used by Multer to store uploaded images:

```bash
mkdir uploads
```

On Windows PowerShell, you can use:

```powershell
New-Item -ItemType Directory -Force uploads
```

Start the server:

```bash
npm start
```

The backend starts:

- Express HTTP server at `http://localhost:5000`.
- WebSocket server at `ws://localhost:8080`.

Keep this terminal running.

### 3. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite development URL shown in the terminal. With the current Vite configuration, this is normally:

```text
http://localhost:5173
```

The dashboard connects to `ws://localhost:8080` and loads visitor images from `http://localhost:5000/`.

Those URLs are hardcoded in `frontend/src/App.jsx` and are suitable for running the browser and backend on the same computer. When opening the dashboard from another device, replace `localhost` with the backend computer's LAN IP address. For an HTTPS deployment, use HTTPS for images and WSS for the WebSocket connection.

### 4. Configure and upload the ESP32-CAM firmware

Open `esp_doorbell.ino` in the Arduino IDE. Update the Wi-Fi credentials and backend address as described in [Configure the ESP32-CAM](#configure-the-esp32-cam), select the AI Thinker ESP32-CAM board, and upload the sketch.

**Important:** Resolve the request-format mismatch in the next section before expecting a button press to upload an image successfully.

## Configure the ESP32-CAM

At the top of `esp_doorbell.ino`, replace the example Wi-Fi credentials:

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

Set `serverUrl` to the **LAN IP address of the computer running the backend**:

```cpp
String serverUrl = "http://192.168.1.100:5000/upload";
```

The IP above is only an example. Replace it with your computer's actual local IP address.

Do not use `localhost` or `127.0.0.1` in the ESP32-CAM URL: those addresses refer to the ESP32-CAM itself, not your computer. The computer and ESP32-CAM should be connected to a network that allows them to communicate.

The supplied firmware uses the AI Thinker ESP32-CAM pin mapping and configures the camera for JPEG capture at QVGA resolution. The physical button is connected to GPIO 13 and GND.

## Backend API and WebSocket

The current backend exposes the following interfaces:

### `POST /upload`

- **URL:** `http://<backend-host>:5000/upload`
- **Method:** `POST`
- **Current request format:** `multipart/form-data`
- **Expected form field:** `image` (a file)
- **Upload handler:** `multer.single("image")`

A successful upload returns a response similar to:

```json
{
  "success": true,
  "filename": "doorbell_2026-01-01T10-20-30.000Z.jpg"
}
```

The filename shown above is an example; the backend generates it from the upload timestamp.

### `GET /<filename>`

The `uploads/` directory is exposed using Express static-file middleware. An uploaded file can therefore be requested at:

```text
http://<backend-host>:5000/<filename>
```

### WebSocket notifications

- **URL:** `ws://<backend-host>:8080`
- **Message type:** `alert`

After an upload, the backend broadcasts a JSON message similar to:

```json
{
  "type": "alert",
  "image": "doorbell_example.jpg"
}
```

The React dashboard listens for this message, displays the doorbell alert, and builds the image URL using the returned filename.

## Important Integration Note

There is one request-format mismatch in the committed source that should be fixed before testing the complete hardware-to-dashboard flow:

**The ESP32-CAM currently sends a raw JPEG body.** In `esp_doorbell.ino`, the request is made like this:

```cpp
http.addHeader("Content-Type", "image/jpeg");
int httpResponseCode = http.POST(fb->buf, fb->len);
```

**The backend currently expects a multipart file upload.** In `backend/server.js`, the route is:

```js
app.post("/upload", upload.single("image"), (req, res) => {
  // Save and broadcast the uploaded file
});
```

Multer's `upload.single("image")` expects a multipart form containing a file field named `image`; it does not parse the raw `image/jpeg` request sent by the current sketch.

Choose one approach to make both sides agree:

1. **Update the ESP32-CAM firmware** to send a `multipart/form-data` request containing a file field named `image`; or
2. **Update the backend route** to accept a raw `image/jpeg` request body and save those bytes as a JPEG file without using Multer's multipart parser for that route.

After making the change, test the upload endpoint independently, confirm that a file appears in `backend/uploads/`, and then test the live WebSocket notification in the browser.

## Project Structure

```text
mern-doorbell/
│
├── assets/
│   ├── doorbell-banner.svg       # Project cover visual
│   ├── doorbell-architecture.svg # Current data flow and upload caveat
│   └── doorbell-wiring.svg       # GPIO 13 push-button wiring
│
├── backend/
│   ├── package.json       # Backend dependencies and start script
│   ├── package-lock.json
│   ├── server.js          # Express upload route and WebSocket server
│   └── uploads/           # Created locally; stores uploaded visitor images
│
├── frontend/
│   ├── package.json       # React and Vite dependencies/scripts
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx        # Doorbell alert and visitor image UI
│       ├── App.css        # Dashboard styles
│       ├── main.jsx       # React entry point
│       └── index.js
│
├── esp_doorbell.ino       # ESP32-CAM firmware
└── README.md
```

The `uploads/` folder is created locally and is not included as source code; create it before starting the backend if it does not already exist.

## Visual Assets

The diagrams in `assets/` are original, repository-specific SVG illustrations. They are designed to make the hardware, communication flow, and known integration issue easy to understand; they are not photographs or screenshots of a running deployment.

## Troubleshooting

| Problem | What to check |
|---|---|
| Backend does not start | Run `npm install` inside `backend/` and check whether port 5000 or 8080 is already in use. |
| Upload fails or `req.file` is missing | Confirm that the request is `multipart/form-data` with a file field named `image`, or modify the backend to accept the raw JPEG sent by the current firmware. |
| `ENOENT` or upload-directory error | Create `backend/uploads/` and start the backend from the `backend/` directory. |
| ESP32-CAM cannot reach the server | Check Wi-Fi connection, use the computer's LAN IP in `serverUrl`, and confirm that the computer firewall allows the required ports. |
| Camera initialization fails | Confirm the selected board and AI Thinker pin mapping, check the camera connection, and provide stable power. |
| Dashboard receives no alert | Confirm the backend is running and that the browser can connect to WebSocket port 8080. |
| Alert appears but image does not load | Check that the upload succeeded and that the image URL points to the backend host and port 5000. |

## Security Notes

This repository is a local-network prototype, not a production-ready door access system.

- The firmware contains Wi-Fi credentials in source code. Use private test credentials and do not commit real passwords.
- The backend currently has no user authentication or authorization.
- Uploaded images are served as static files and may be accessible to anyone who can reach the backend.
- Add file-type and file-size validation before accepting uploads from untrusted clients.
- Before exposing the application to the public internet, add authentication, HTTPS/WSS, secure configuration, and appropriate access controls for visitor images.

## Possible Improvements

- Make the ESP32-CAM and backend use the same image-upload format.
- Move network addresses and other configuration out of source files.
- Add authentication and access control for the dashboard and stored images.
- Add upload validation, file-size limits, and better error reporting.
- Add a database or managed object storage if persistent, searchable image history is required.
- Add timestamps and clearer visitor-event history to the dashboard.

---

## Author

**Anurag**  
GitHub: [@CodeX-Anurag](https://github.com/CodeX-Anurag)

Project repository: [CodeX-Anurag/mern-doorbell](https://github.com/CodeX-Anurag/mern-doorbell)
