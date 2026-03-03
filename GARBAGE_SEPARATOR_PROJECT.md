# Smart Garbage Separator System — Full Project Documentation
**Location:** Philippines  
**Date:** March 3, 2026  
**Controller:** ESP32  
**Closing Mechanism:** Heat Sealer + Linear Actuator  

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Components You Already Have](#2-components-you-already-have)
3. [Scenario 1 — Webcam + Laptop (AI Image Detection)](#scenario-1--webcam--laptop-ai-image-detection)
4. [Scenario 2 — ESP32-CAM + Raspberry Pi (Fully Standalone)](#scenario-2--esp32-cam-no-laptop-needed)
5. [Scenario 2B — ESP32-CAM + Laptop Wi-Fi Server (Recommended Hybrid)](#scenario-2b--esp32-cam--laptop-wi-fi-server-best-of-both-worlds)
6. [Common Components (Both Scenarios)](#5-common-components-both-scenarios)
6. [System Architecture](#6-system-architecture)
7. [Wiring Diagrams & Pin Mapping](#7-wiring-diagrams--pin-mapping)
8. [Step-by-Step Build Guide](#8-step-by-step-build-guide)
9. [Software & Code](#9-software--code)
10. [Where to Buy in the Philippines](#10-where-to-buy-in-the-philippines)
11. [Estimated Total Budget](#11-estimated-total-budget)
12. [Safety Reminders](#12-safety-reminders)

---

## 1. Project Overview

This system automatically:
1. **Identifies** the type of garbage (Biodegradable, Recyclable/Plastic, Non-Recyclable) using image recognition.
2. **Sorts** the garbage into the correct bin using a servo-controlled flap or rotating chute.
3. **Monitors weight** of each bin using HX711 load cells.
4. **Seals the full bin's plastic bag** automatically using a heat sealer pushed by a linear actuator when the bin is full.
5. **Notifies** the user via a web dashboard or buzzer/LED alerts.

### Sorting Categories (Recommended for Philippines RA 9003 compliance)
| Category | Color Code | Examples |
|---|---|---|
| Biodegradable | Green | Food waste, leaves |
| Recyclable | Yellow | Plastic bottles, cans, paper |
| Residual/Non-Recyclable | Black | Soiled wrappers, diapers |

---

## 2. Components You Already Have

| Component | Qty | Notes |
|---|---|---|
| Digital Load Cell + HX711 Module | 2 sets | For weight sensing per bin |
| 12V Power Supply | 1 | Powers actuators and relay |
| 12V Linear Actuator | 2 | Pushes heat sealer mechanism |
| 14-Pin Relay Module | 1 | Controls actuators + heat sealer |
| Circuit Breaker | 1 | Main line protection |
| Arduino Kit Set | 1 | Can be used for peripherals or backup |
| Heat Sealer (Impulse Sealer) | 1 | Seals plastic bag when bin is full |

---

---

# SCENARIO 1 — Webcam + Laptop (AI Image Detection)

## Overview
A USB webcam is connected to a laptop. The laptop runs a Python AI model (YOLOv8 or TensorFlow) to classify the garbage. Classification results are sent to the ESP32 via **USB Serial** or **Wi-Fi (HTTP/MQTT)**. The ESP32 then controls the sorting mechanism.

## Additional Components to Buy — Scenario 1

| Component | Qty | Approx. Price (PHP) | Purpose |
|---|---|---|---|
| **ESP32 DevKit v1 (38-pin)** | 1 | ₱200–300 | Main IoT controller |
| **USB Webcam (720p or 1080p)** | 1 | ₱500–1,500 | Trash image capture |
| **SG90 or MG996R Servo Motor** | 2–3 | ₱80–250 each | Controls bin flap/chute direction |
| **5V 2A Buck Converter (LM2596)** | 1 | ₱50–80 | Steps 12V down to 5V for ESP32 & servos |
| **Buzzer (Active, 5V)** | 1 | ₱20–30 | Audio alert when bin is full |
| **LED Indicators (Red, Green, Yellow)** | 3–6 | ₱5–10 each | Status indicators per bin |
| **220Ω Resistors** | 10 | ₱1–2 each | For LEDs |
| **16x2 LCD with I2C module** | 1 | ₱120–180 | Display bin weight and status |
| **Push Button / Reset Button** | 2 | ₱10 each | Manual override |
| **Jumper Wires (male-male, male-female)** | 2 packs | ₱50–80 each | Wiring connections |
| **Breadboard (830 tie point)** | 1 | ₱80–100 | Prototyping |
| **PCB Universal Board** | 2 | ₱30–50 each | Final soldering |
| **Terminal Block Connectors** | 1 pack | ₱80–120 | Secure 12V wiring |
| **Heat Shrink Tubing set** | 1 | ₱50–80 | Wire insulation |
| **Electrical Tape** | 1 roll | ₱30 | Insulation |
| **Enclosure Box (plastic/metal)** | 1 | ₱200–500 | Houses electronics |
| **USB Type-A to USB-C / Micro cable** | 1 | ₱80–150 | Laptop to ESP32 or webcam |
| **Steel/Aluminum Frame (Angle Bar)** | as needed | ₱300–600 | Physical bin structure |
| **Plastic Bins (13L–20L)** | 3 | ₱150–250 each | Sorting bins |
| **Garbage Bags (rolls)** | - | ₱80–150/roll | Inner lining per bin |

### Software (Free)
- Python 3.10+
- YOLOv8 (Ultralytics) — `pip install ultralytics`
- OpenCV — `pip install opencv-python`
- PySerial — `pip install pyserial`
- Node-RED or Flask (optional web dashboard)

---

## Scenario 1 — How It Works (Flow)

```
[Garbage Dropped]
      ↓
[Webcam captures image]
      ↓
[Laptop Python AI classifies: Bio / Recyclable / Residual]
      ↓
[Sends class result to ESP32 via Serial/Wi-Fi]
      ↓
[ESP32 activates servo → directs chute to correct bin]
      ↓
[HX711 monitors bin weight continuously]
      ↓
[Weight > Threshold? → ESP32 triggers relay]
      ↓
[Relay activates Linear Actuator → pushes Heat Sealer]
      ↓
[Heat Sealer seals the plastic bag]
      ↓
[Actuator retracts → Buzzer/LED alerts user to replace bag]
```

---

---

# SCENARIO 2 — ESP32-CAM (No Laptop, Standalone)

## Overview
An **ESP32-CAM** module captures images of the garbage directly. A lightweight model (MobileNetV2 exported to TensorFlow Lite) runs inference either on the ESP32-CAM itself or on a **Raspberry Pi** (acting as the AI server over Wi-Fi). This eliminates the need for a laptop to be running at all times.

### Sub-Options for AI Processing:
| Option | AI Runs On | Connectivity | Cost |
|---|---|---|---|
| **Option A** | Raspberry Pi 4 | Wi-Fi (HTTP POST) | ~₱2,500–4,000 |
| **Option B** | Cloud API (Roboflow/Custom API) | Wi-Fi to Internet | Free tier available |
| **Option C** | ESP32-CAM (TFLite, limited accuracy) | Standalone | Cheapest |

> **Recommended for Philippines with occasional power/internet issues:** Option A (Raspberry Pi local server).

## Additional Components to Buy — Scenario 2

| Component | Qty | Approx. Price (PHP) | Purpose |
|---|---|---|---|
| **ESP32-CAM CH340 Dev Board** (with OV2640 or OV3660 camera) | 1 | ₱350–500 | Image capture + Wi-Fi + built-in USB programmer (no FTDI needed) |
| **Raspberry Pi 4 (2GB or 4GB)** *(Option A)* | 1 | ₱2,500–4,000 | Runs AI model as local server |
| **MicroSD Card (32GB Class 10)** | 1 | ₱250–400 | For Raspberry Pi OS |
| **Raspberry Pi 4 Power Supply (5V 3A)** | 1 | ₱300–450 | Powers RPi |
| **RPi Case with fan** | 1 | ₱200–400 | Protection + cooling |
| **ESP32 DevKit v1 (38-pin)** | 1 | ₱200–300 | Handles relays/actuators/weight (separate from CAM) |
| **SG90 or MG996R Servo Motor** | 2–3 | ₱80–250 each | Bin sorting flap |
| **5V 2A Buck Converter (LM2596)** | 1 | ₱50–80 | Powers ESP32 and servos from 12V |
| **Buzzer (Active, 5V)** | 1 | ₱20–30 | Bin full alert |
| **LED Indicators (Red, Green, Yellow)** | 3–6 | ₱5–10 each | Status per bin |
| **220Ω Resistors** | 10 | ₱1–2 each | For LEDs |
| **16x2 LCD with I2C module** | 1 | ₱120–180 | Display status |
| **Push Button** | 2 | ₱10 each | Manual override |
| **Jumper Wires (both types)** | 2 packs | ₱50–80 each | Connections |
| **PCB Universal Board** | 2 | ₱30–50 each | Soldered circuit |
| **Terminal Block Connectors** | 1 pack | ₱80–120 | 12V wiring |
| **Heat Shrink Tubing** | 1 set | ₱50–80 | Insulation |
| **Enclosure Box** | 1 | ₱200–500 | Electronics housing |
| **Electrical Tape** | 1 roll | ₱30 | Insulation |
| **Steel/Aluminum Frame** | as needed | ₱300–600 | Bin physical structure |
| **Plastic Bins (13L–20L)** | 3 | ₱150–250 each | Sorting compartments |
| **Garbage Bags (rolls)** | - | ₱80–150/roll | Inner lining |
| **OV2640 Lens (replacement, optional)** | 1 | ₱100–150 | Better angle if needed |

### Software (Free)
- Raspberry Pi OS Lite
- Python 3.10+ on RPi
- TensorFlow Lite or Ultralytics YOLOv8 (RPi version)
- Flask (REST API server on RPi)
- Arduino IDE for ESP32-CAM and ESP32 flashing

---

## Scenario 2 — How It Works (Flow)

```
[Garbage Dropped → triggers proximity/IR sensor]
      ↓
[ESP32-CAM captures photo]
      ↓
[Photo sent via Wi-Fi HTTP POST to Raspberry Pi server]
      ↓
[RPi runs YOLOv8/TFLite → returns class: Bio/Recyclable/Residual]
      ↓
[ESP32 receives result → activates servo → directs chute]
      ↓
[HX711 monitors weight continuously]
      ↓
[Weight > Threshold → Relay triggers Linear Actuator]
      ↓
[Actuator pushes Heat Sealer → Bag sealed]
      ↓
[Actuator retracts → Alert: Buzzer + LED + LCD message]
```

---

---

# SCENARIO 2B — ESP32-CAM + Laptop Wi-Fi Server (Best of Both Worlds)

## Overview
This is a **hybrid approach** and arguably the most practical option for your setup:
- **ESP32-CAM** handles image capture and is positioned anywhere (no USB cable to laptop needed)
- **Laptop** runs the Python Flask + YOLOv8 server on your **local Wi-Fi network**
- ESP32-CAM sends the image to the laptop via HTTP POST over Wi-Fi (same router)
- **No Raspberry Pi needed. No tunnel needed.** Just local LAN.

> **Tunnel (ngrok/Cloudflare)** is only needed if your laptop and ESP32-CAM are on **different networks**. If both are connected to the same Wi-Fi router at home/school, you just use the laptop's **local IP address** (e.g., `192.168.1.100`). No tunnel required.

---

## Is It Possible? YES.
The ESP32-CAM has built-in Wi-Fi. It can:
1. Connect to your Wi-Fi router
2. Capture a JPEG image using its OV2640 camera
3. Send the image via `HTTP POST` to `http://192.168.1.100:5000/classify`
4. Receive the JSON response (`{"command": "B"}`)
5. Pass the command to the main ESP32 via UART (Serial wire) or act on it directly

---

## Is It Better Than RPi (Scenario 2)? YES, for most cases.

| Factor | Scenario 2 (ESP32-CAM + RPi) | Scenario 2B (ESP32-CAM + Laptop Wi-Fi) |
|---|---|---|
| Extra hardware cost | +₱3,000–4,500 (RPi) | ₱0 (use existing laptop) |
| AI accuracy | Good (RPi CPU) | Better (laptop has more RAM/CPU, possibly GPU) |
| Setup difficulty | High (RPi OS, SSH, config) | Low (just run a Python script) |
| Laptop must be on | No | Yes |
| Camera placement | Flexible (Wi-Fi) | Flexible (Wi-Fi) |
| Standalone 24/7 | Yes | No |
| Good for school project | Not needed | Yes — simpler to demo and explain |
| Good for permanent install | Yes | Only if laptop stays on |

**Bottom line:** If your laptop is already nearby and stays on during use, **Scenario 2B is easier, cheaper, and gives better AI accuracy than the RPi approach.**

---

## Additional Components to Buy — Scenario 2B

| Component | Qty | Approx. Price (PHP) | Purpose |
|---|---|---|---|
| **ESP32-CAM CH340 Dev Board** (with OV2640 or OV3660 camera) | 1 | ₱350–500 | Image capture + Wi-Fi + built-in USB programmer (no FTDI needed) |
| **ESP32 DevKit v1 (38-pin)** | 1 | ₱200–300 | Main controller (relays, servos, weight) |
| **SG90 or MG996R Servo Motor** | 2–3 | ₱80–250 each | Bin sorting flap |
| **5V 2A Buck Converter (LM2596)** | 1 | ₱50–80 | 12V → 5V for ESP32 & servos |
| **Buzzer (Active, 5V)** | 1 | ₱20–30 | Bin full alert |
| **LED Indicators (Red, Green, Yellow)** | 3–6 | ₱5–10 each | Status per bin |
| **220Ω Resistors** | 10 | ₱1–2 each | For LEDs |
| **16x2 LCD with I2C module** | 1 | ₱120–180 | Display weight and status |
| **Push Button** | 2 | ₱10 each | Manual override |
| **Jumper Wires (both types)** | 2 packs | ₱50–80 each | Connections |
| **PCB Universal Board** | 2 | ₱30–50 each | Final soldering |
| **Terminal Block Connectors** | 1 pack | ₱80–120 | 12V wiring |
| **Heat Shrink Tubing** | 1 set | ₱50–80 | Insulation |
| **Enclosure Box** | 1 | ₱200–500 | Electronics housing |
| **Plastic Bins (13L–20L)** | 3 | ₱150–250 each | Sorting compartments |
| **Garbage Bags (rolls)** | - | ₱80–150/roll | Inner lining |

**Estimated extra cost: ₱2,000–3,600** (much cheaper than RPi scenario)

---

## Scenario 2B — How It Works (Flow)

```
[Garbage Dropped → IR Sensor triggers ESP32-CAM]
      ↓
[ESP32-CAM captures JPEG photo]
      ↓
[ESP32-CAM sends HTTP POST to http://192.168.x.x:5000/classify]
      ↓                          (Laptop local IP, same Wi-Fi)
[Laptop Flask + YOLOv8 classifies image]
      ↓
[Laptop returns JSON: {"command": "B"} ]
      ↓
[ESP32-CAM sends command to Main ESP32 via UART TX→RX wire]
      ↓
[Main ESP32 activates servo → directs chute to correct bin]
      ↓
[HX711 monitors weight continuously]
      ↓
[Weight > Threshold → Relay triggers Linear Actuator]
      ↓
[Actuator pushes Heat Sealer → Bag sealed]
      ↓
[Actuator retracts → Alert: Buzzer + LED + LCD message]
```

---

## Scenario 2B — Wiring Addition: ESP32-CAM ↔ Main ESP32 UART

Since the ESP32-CAM sends the classification result to the main ESP32 via a serial wire:

```
ESP32-CAM GPIO 1 (TX) → Main ESP32 GPIO 16 (RX2)
ESP32-CAM GND         → Main ESP32 GND
```
> Use a voltage divider (1kΩ + 2kΩ) on the TX→RX line if needed, since ESP32-CAM TX is 3.3V and ESP32 RX tolerates 3.3V — no divider needed in this case.

---

## About the ESP32-CAM CH340 Board

> **The board in the product listing ("ESP32 Serial To WiFi ESP32 CAM Development Board CH340") replaces TWO items:**
> - ~~ESP32-CAM AI Thinker Module~~ (the CAM module is already mounted on it)
> - ~~ESP32-CAM FTDI Programmer Board~~ (the CH340 chip IS the programmer, built in)
>
> **Just buy that one board.** Plug it in via Micro USB → Arduino IDE sees it as a COM port → Upload directly. Done.
>
> **OV2640 vs OV3660 camera:**
> | Camera | Resolution | Notes |
> |---|---|---|
> | OV2640 | 2MP | Standard, widely supported, works perfectly |
> | OV3660 | 3MP | Slightly sharper, better color, also works |
>
> Either camera works for this project. The Arduino code pin map is the same for both (AI Thinker layout). If you buy the one with OV3660, just change `PIXFORMAT_JPEG` frame size to `FRAMESIZE_VGA` or `FRAMESIZE_SVGA` — same code otherwise.

---

## Scenario 2B — Code

### Laptop Flask Server (`laptop_server.py`) — Same Wi-Fi

```python
# laptop_server.py — Run this on your laptop
# Access at http://<your-laptop-local-ip>:5000/classify
from flask import Flask, request, jsonify
from ultralytics import YOLO
import numpy as np
import cv2

app = Flask(__name__)
model = YOLO("best.pt")  # your trained YOLOv8 model

CLASS_MAP = {
    "biodegradable": "B",
    "recyclable":    "R",
    "residual":      "X"
}

@app.route("/classify", methods=["POST"])
def classify():
    if "image" not in request.files:
        return jsonify({"error": "No image received"}), 400

    file = request.files["image"]
    npimg = np.frombuffer(file.read(), np.uint8)
    img = cv2.imdecode(npimg, cv2.IMREAD_COLOR)

    results = model(img)
    if results[0].boxes and len(results[0].boxes) > 0:
        cls_id = int(results[0].boxes.cls[0])
        cls_name = model.names[cls_id]
        conf = float(results[0].boxes.conf[0])
        command = CLASS_MAP.get(cls_name.lower(), "X")
        print(f"[CLASSIFY] {cls_name} ({conf:.2f}) → {command}")
        return jsonify({"class": cls_name, "confidence": conf, "command": command})

    return jsonify({"class": "unknown", "command": "X"})

if __name__ == "__main__":
    # Find your local IP: run `ipconfig` in terminal, look for IPv4 Address
    app.run(host="0.0.0.0", port=5000, debug=True)
```

**To find your laptop's local IP:**
```powershell
# Run in PowerShell:
ipconfig
# Look for: IPv4 Address . . . . : 192.168.x.x
# Use that IP in the ESP32-CAM code below
```

---

### ESP32-CAM Firmware (`esp32cam_wifi.ino`)

```cpp
// esp32cam_wifi.ino — Flash to ESP32-CAM
#include "esp_camera.h"
#include <WiFi.h>
#include <HTTPClient.h>

// --- Wi-Fi Credentials ---
const char* ssid     = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

// --- Laptop Server (local IP, same Wi-Fi router) ---
const char* serverURL = "http://192.168.1.100:5000/classify"; // change IP!

// --- ESP32-CAM AI Thinker Pin Map ---
#define PWDN_GPIO_NUM  32
#define RESET_GPIO_NUM -1
#define XCLK_GPIO_NUM   0
#define SIOD_GPIO_NUM  26
#define SIOC_GPIO_NUM  27
#define Y9_GPIO_NUM    35
#define Y8_GPIO_NUM    34
#define Y7_GPIO_NUM    39
#define Y6_GPIO_NUM    36
#define Y5_GPIO_NUM    21
#define Y4_GPIO_NUM    19
#define Y3_GPIO_NUM    18
#define Y2_GPIO_NUM     5
#define VSYNC_GPIO_NUM 25
#define HREF_GPIO_NUM  23
#define PCLK_GPIO_NUM  22

#define IR_TRIGGER_PIN 13  // IR sensor input to ESP32-CAM

void setupCamera() {
  camera_config_t config;
  config.ledc_channel = LEDC_CHANNEL_0;
  config.ledc_timer   = LEDC_TIMER_0;
  config.pin_d0 = Y2_GPIO_NUM;
  config.pin_d1 = Y3_GPIO_NUM;
  config.pin_d2 = Y4_GPIO_NUM;
  config.pin_d3 = Y5_GPIO_NUM;
  config.pin_d4 = Y6_GPIO_NUM;
  config.pin_d5 = Y7_GPIO_NUM;
  config.pin_d6 = Y8_GPIO_NUM;
  config.pin_d7 = Y9_GPIO_NUM;
  config.pin_xclk  = XCLK_GPIO_NUM;
  config.pin_pclk  = PCLK_GPIO_NUM;
  config.pin_vsync = VSYNC_GPIO_NUM;
  config.pin_href  = HREF_GPIO_NUM;
  config.pin_sscb_sda = SIOD_GPIO_NUM;
  config.pin_sscb_scl = SIOC_GPIO_NUM;
  config.pin_pwdn  = PWDN_GPIO_NUM;
  config.pin_reset = RESET_GPIO_NUM;
  config.xclk_freq_hz = 20000000;
  config.pixel_format = PIXFORMAT_JPEG;
  config.frame_size   = FRAMESIZE_VGA;   // 640x480
  config.jpeg_quality = 12;
  config.fb_count     = 1;

  esp_err_t err = esp_camera_init(&config);
  if (err != ESP_OK) {
    Serial.printf("Camera init failed: 0x%x\n", err);
    return;
  }
}

void setup() {
  Serial.begin(9600);  // UART to main ESP32
  pinMode(IR_TRIGGER_PIN, INPUT);

  setupCamera();

  WiFi.begin(ssid, password);
  Serial.print("Connecting to Wi-Fi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConnected! IP: " + WiFi.localIP().toString());
}

void captureAndClassify() {
  camera_fb_t* fb = esp_camera_fb_get();
  if (!fb) {
    Serial.println("Camera capture failed");
    return;
  }

  HTTPClient http;
  http.begin(serverURL);
  http.addHeader("Content-Type", "image/jpeg");

  int httpCode = http.POST(fb->buf, fb->len);
  esp_camera_fb_return(fb);

  if (httpCode == 200) {
    String response = http.getString();
    Serial.println("Server response: " + response);

    // Parse command from JSON (simple string search)
    if (response.indexOf("\"B\"") >= 0) {
      Serial.write('B');  // Send to main ESP32 via UART
    } else if (response.indexOf("\"R\"") >= 0) {
      Serial.write('R');
    } else {
      Serial.write('X');
    }
  } else {
    Serial.println("HTTP Error: " + String(httpCode));
    Serial.write('X');  // Default to residual on error
  }

  http.end();
}

void loop() {
  // Trigger on IR sensor detection
  if (digitalRead(IR_TRIGGER_PIN) == LOW) {  // Object detected
    delay(500);  // Wait for item to settle
    captureAndClassify();
    delay(3000); // Cooldown before next detection
  }
}
```

---

## If You DO Need a Tunnel (Different Networks)

If your ESP32-CAM and laptop are on different networks (rare case), use **ngrok**:

```powershell
# Install ngrok from ngrok.com, then:
ngrok http 5000
# You get a URL like: https://abc123.ngrok.io
# Use that URL in esp32cam_wifi.ino instead of local IP
```
> For your project (same home/school Wi-Fi), **you do NOT need ngrok**. Local IP is sufficient and faster.

---

## Scenario 2B Estimated Budget

| Category | Estimated Cost (PHP) |
|---|---|
| ESP32-CAM CH340 Dev Board (all-in-one) | ₱350–500 |
| ESP32 DevKit v1 | ₱200–300 |
| Servo motors (x3) | ₱400–700 |
| Buck converter + capacitors | ₱100–150 |
| LCD + I2C | ₱150–180 |
| IR Sensor, LEDs, buzzer, resistors | ₱200–300 |
| PCB boards, wires, jumpers | ₱300–400 |
| Bins (x3) | ₱500–750 |
| Frame (angle bars + hardware) | ₱500–800 |
| Enclosure box | ₱300–500 |
| Solder + misc consumables | ₱300–400 |
| **Total (excluding what you have)** | **₱3,380–5,080** |

> Nearly the **same cost as Scenario 1 (webcam)** but with the camera **not physically tethered to the laptop** — it connects wirelessly.

---

## Final Scenario Comparison (All 3)

| Feature | Scenario 1 (Webcam+Laptop) | Scenario 2 (ESP32-CAM+RPi) | **Scenario 2B (ESP32-CAM+Laptop Wi-Fi)** |
|---|---|---|---|
| Laptop required | Yes (USB webcam) | No | Yes (Wi-Fi server) |
| Camera tethered to laptop | Yes (USB cable) | No | **No (Wi-Fi)** |
| Raspberry Pi needed | No | Yes | **No** |
| AI accuracy | High | Good | **High** |
| Extra cost | ~₱3,500–5,400 | ~₱6,700–10,000 | **~₱3,400–5,100** |
| Setup difficulty | Medium | High | **Low–Medium** |
| Camera placement | Limited (USB length) | Flexible | **Flexible** |
| Standalone 24/7 | No | Yes | No |
| Best for | Quick demo | Permanent install | **School project / Demo** |
| Tunnel needed | No | No | No (same Wi-Fi) |

---

---

## 5. Common Components (Both Scenarios)

These are needed regardless of which scenario you choose:

| Component | Qty | Approx. Price (PHP) | Notes |
|---|---|---|---|
| **IR Proximity Sensor (FC-51 or E18-D80NK)** | 1–2 | ₱30–80 each | Detects when item is dropped |
| **10A Fuse + Fuse Holder** | 2 | ₱20–30 each | Additional protection |
| **12V to 5V Buck Converter** | 1 | ₱50–80 | Must have if powering ESP32 from 12V supply |
| **Capacitor 100µF 25V** | 2 | ₱5 each | HX711 noise filtering |
| **10kΩ Resistors** | 5 | ₱1 each | Pull-up/pull-down |
| **Solder + Soldering Iron** | 1 set | ₱300–500 | Needed for final assembly |
| **Multimeter** | 1 | ₱300–800 | Testing voltages |
| **Zip Ties** | 1 pack | ₱30–50 | Cable management |
| **Double-sided tape / hot glue gun** | 1 | ₱80–150 | Mounting components |

---

## 6. System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        POWER SYSTEM                              │
│  [220V AC] → [Circuit Breaker] → [12V PSU] → [Buck 5V]         │
└────────────────────────┬────────────────────────────────────────┘
                         │
          ┌──────────────┼──────────────────┐
          │              │                  │
    [12V Relay]    [12V Actuator x2]  [5V ESP32 / RPi]
          │
    [Heat Sealer]

┌─────────────────────────────────────────────────────────────────┐
│                       SENSING LAYER                              │
│  [HX711 #1] → Load Cell Bin 1                                   │
│  [HX711 #2] → Load Cell Bin 2  (or Bin 3 with same pins)       │
│  [IR Sensor] → Detects item drop                                │
│  [Webcam / ESP32-CAM] → Captures garbage image                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    PROCESSING LAYER                              │
│  Scenario 1: Laptop Python (YOLOv8) → Serial/Wi-Fi → ESP32     │
│  Scenario 2: ESP32-CAM → Wi-Fi → RPi (YOLOv8) → ESP32         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      OUTPUT LAYER                                │
│  [Servo Motors] → Sort garbage to correct bin                   │
│  [Relay Module] → Control Actuator + Heat Sealer                │
│  [LCD 16x2] → Display weight and status                         │
│  [LEDs + Buzzer] → Alerts                                       │
│  [Web Dashboard] → Optional remote monitoring                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Wiring Diagrams & Pin Mapping

### ESP32 Pin Assignment

| ESP32 Pin | Connected To | Notes |
|---|---|---|
| GPIO 21 (SDA) | LCD I2C SDA | I2C bus |
| GPIO 22 (SCL) | LCD I2C SCL | I2C bus |
| GPIO 4 | HX711 #1 — DOUT | Load cell bin 1 |
| GPIO 5 | HX711 #1 — SCK | Load cell bin 1 |
| GPIO 16 | HX711 #2 — DOUT | Load cell bin 2 |
| GPIO 17 | HX711 #2 — SCK | Load cell bin 2 |
| GPIO 18 | Servo Motor 1 | Bin chute flap 1 |
| GPIO 19 | Servo Motor 2 | Bin chute flap 2 |
| GPIO 26 | Relay IN1 | Controls Actuator 1 |
| GPIO 27 | Relay IN2 | Controls Actuator 2 |
| GPIO 25 | Relay IN3 | Controls Heat Sealer |
| GPIO 32 | IR Sensor OUT | Item detection |
| GPIO 33 | Buzzer | Audio alert |
| GPIO 34 | LED Red (Bin 1 Full) | Via 220Ω resistor |
| GPIO 35 | LED Yellow (Bin 2 Full) | Via 220Ω resistor |
| GPIO 23 | LED Green (System OK) | Via 220Ω resistor |
| 3.3V | HX711 VCC, IR VCC | Sensors power |
| GND | All GND | Common ground |
| 5V (VIN) | Buck Converter OUT | From 12V → 5V buck |

### HX711 Wiring
```
Load Cell Red   → HX711 E+
Load Cell Black → HX711 E-
Load Cell White → HX711 A-
Load Cell Green → HX711 A+

HX711 VCC → ESP32 3.3V
HX711 GND → ESP32 GND
HX711 DOUT → ESP32 GPIO (see table)
HX711 SCK  → ESP32 GPIO (see table)
```

### Relay Module Wiring
```
Relay VCC → 5V
Relay GND → GND
Relay IN1 → ESP32 GPIO 26
Relay IN2 → ESP32 GPIO 27
Relay IN3 → ESP32 GPIO 25

Relay COM1 → 12V+ (for Actuator 1)
Relay NO1  → Actuator 1 +
Actuator 1 - → 12V GND

Relay COM2 → 12V+ (for Actuator 2)
Relay NO2  → Actuator 2 +
Actuator 2 - → 12V GND

Relay COM3 → 220V AC Live (Heat Sealer)   ← CAUTION: HIGH VOLTAGE
Relay NO3  → Heat Sealer Live input
Heat Sealer Neutral → 220V AC Neutral
```
> **WARNING:** The heat sealer runs on 220V AC. Use a proper relay rated for AC loads (e.g., 10A 250VAC). Install inside a properly insulated enclosure. If not confident with high-voltage wiring, hire a licensed electrician to connect the 220V portion.

---

## 8. Step-by-Step Build Guide

### PHASE 1 — Planning & Procurement (Week 1)

**Step 1: Decide your scenario**
- If you have a laptop that stays near the system → choose Scenario 1 (WebCam)
- If the system needs to be fully standalone → choose Scenario 2 (ESP32-CAM + RPi)

**Step 2: Create your bill of materials**
- Use the tables above matching your scenario
- Visit Shopee PH, Lazada PH, or physical stores (see Section 10)

**Step 3: Sketch your physical bin design**
- 3 bins side by side, each 13–20L
- A chute/funnel above all bins with a servo-controlled flap to direct items
- Heat sealer mechanism mounted above/beside each bin
- Load cell plate at the bottom of each bin

---

### PHASE 2 — Physical Construction (Week 2)

**Step 4: Build the bin frame**
- Use angle bars (1" aluminum or steel) to create a frame that holds 3 plastic bins
- Each bin should have a bottom plate sitting on the load cell platform
- The load cell is sandwiched between two metal plates (bottom plate fixed to frame, top plate holds bin)
- Leave space on each bin's top for the heat sealer arm to swing down

**Step 5: Build the sorting chute**
- Create a funnel/chute at the top where users drop garbage
- At the bottom of the chute, install a servo motor controlling a flap
- Flap center position = chute closed / neutral
- Flap left = directs to Bin 1 (Biodegradable)
- Flap right = directs to Bin 2 (Recyclable)
- Flap default = Bin 3 (Residual)

**Step 6: Mount the heat sealer mechanism**
- Mount the linear actuator on a bracket above the bin
- Attach the heat sealer element to the end of the actuator
- When the actuator extends, it presses the heat sealer element across the top of the bag
- Ensure alignment: the heating element should press flat across the bag opening

**Step 7: Install load cells**
- Place load cell between two 10cm x 10cm metal/acrylic plates
- Secure with M4 bolts
- Place this assembly at the base of each bin slot
- Bins sit on top of the upper plate

---

### PHASE 3 — Electronics Assembly (Week 3)

**Step 8: Set up Buck Converter**
- Input: 12V from your 12V power supply
- Output: Set to exactly 5V using the potentiometer on LM2596 (check with multimeter)
- This 5V powers: ESP32, servo motors, relay module, HX711 sensors, LCD

**Step 9: Wire HX711 modules**
- Connect load cell wires to HX711 terminals (see wiring section)
- Connect HX711 to ESP32 (see pin mapping)
- Add 100µF capacitor between VCC and GND on HX711 for noise reduction

**Step 10: Wire Relay Module**
- Connect IN1, IN2, IN3 from relay to ESP32 GPIOs
- Wire the 12V side for actuators through relay NO contacts
- Wire 220V AC side for heat sealer through relay NO3 (with circuit breaker inline)

**Step 11: Connect Servo Motors**
- Servo signal wire → ESP32 GPIO
- Servo VCC → 5V from buck converter
- Servo GND → Common GND

**Step 12: Wire IR Sensor**
- Powered by 3.3V or 5V (check your module's spec)
- OUT → ESP32 GPIO 32
- Mount above the chute opening to detect when garbage is dropped

**Step 13: Wire LCD (I2C)**
- VCC → 5V
- GND → GND
- SDA → GPIO 21
- SCL → GPIO 22

**Step 14: Wire LEDs and Buzzer**
- Each LED: GPIO → 220Ω resistor → LED anode → LED cathode → GND
- Buzzer: GPIO → Buzzer+ ; Buzzer- → GND

**Step 15: Mount everything in enclosure box**
- Mount ESP32, relay, buck converter on DIN rail or PCB inside the enclosure
- Route cables neatly, use zip ties
- Label all wires

---

### PHASE 4 — Software Setup (Week 4)

#### 4A — Scenario 1: Laptop + Webcam Setup

**Step 16: Install Python on laptop**
```bash
# Download Python 3.10+ from python.org
# Install pip packages:
pip install ultralytics opencv-python pyserial flask numpy
```

**Step 17: Train or download YOLOv8 model**
```bash
# Option A: Use pretrained model (fine-tune with custom garbage dataset)
pip install ultralytics
yolo train data=garbage.yaml model=yolov8n.pt epochs=50 imgsz=640

# Option B: Download pre-trained garbage detection model from Roboflow Universe
# Visit: https://universe.roboflow.com → search "garbage classification"
```

**Step 18: Create Python classification script on laptop**
```python
# laptop_classifier.py
import cv2
import serial
import time
from ultralytics import YOLO

model = YOLO("best.pt")  # your trained weights
ser = serial.Serial("COM3", 9600)  # adjust port

CLASS_MAP = {
    "biodegradable": "B",
    "recyclable": "R",
    "residual": "X"
}

cap = cv2.VideoCapture(0)  # 0 = first webcam

while True:
    ret, frame = cap.read()
    if not ret:
        continue

    results = model(frame)
    for r in results:
        if r.boxes:
            cls_name = model.names[int(r.boxes.cls[0])]
            command = CLASS_MAP.get(cls_name.lower(), "X")
            ser.write(command.encode())
            print(f"Detected: {cls_name} → Sending: {command}")
            time.sleep(2)  # debounce

    cv2.imshow("Garbage Classifier", frame)
    if cv2.waitKey(1) == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

#### 4B — Scenario 2: ESP32-CAM + Raspberry Pi Setup

**Step 19: Set up Raspberry Pi**
```bash
# Flash Raspberry Pi OS to SD card using Raspberry Pi Imager
# Enable SSH, Wi-Fi in imager settings
# SSH into RPi:
ssh pi@raspberrypi.local

# Install dependencies:
sudo apt update
sudo apt install python3-pip python3-opencv -y
pip3 install ultralytics flask numpy pillow
```

**Step 20: Create Flask API server on Raspberry Pi**
```python
# rpi_server.py
from flask import Flask, request, jsonify
from ultralytics import YOLO
import numpy as np
import cv2

app = Flask(__name__)
model = YOLO("best.pt")

CLASS_MAP = {"biodegradable": "B", "recyclable": "R", "residual": "X"}

@app.route("/classify", methods=["POST"])
def classify():
    file = request.files["image"]
    npimg = np.frombuffer(file.read(), np.uint8)
    img = cv2.imdecode(npimg, cv2.IMREAD_COLOR)
    results = model(img)
    if results[0].boxes:
        cls_name = model.names[int(results[0].boxes.cls[0])]
        return jsonify({"class": cls_name, "command": CLASS_MAP.get(cls_name.lower(), "X")})
    return jsonify({"class": "unknown", "command": "X"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**Step 21: Flash ESP32-CAM CH340 Dev Board**
- Open Arduino IDE
- Install ESP32 board package:
```
File → Preferences → Additional Boards Manager URLs:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
- Go to Tools → Board → Boards Manager → search "esp32" → Install
- Select Board: `AI Thinker ESP32-CAM` (same pin map works for the CH340 board)
- Select Port: the COM port that appears when you plug in via Micro USB (CH340 driver may need installing — search "CH340 driver Windows")
- **No FTDI programmer needed.** Just plug Micro USB directly to laptop and click Upload.
- The CH340 board handles boot mode automatically — no need to jumper IO0 to GND manually.

---

### PHASE 5 — ESP32 Main Firmware (Week 4–5)

**Step 22: Flash Main ESP32 Controller**

Install libraries in Arduino IDE:
- `HX711` by bogde
- `LiquidCrystal_I2C`
- `ESP32Servo`
- `WiFi` (built-in)
- `HTTPClient` (built-in)

```cpp
// main_esp32.ino
#include <HX711.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <ESP32Servo.h>

// --- Pin Definitions ---
#define HX711_1_DOUT 4
#define HX711_1_SCK  5
#define HX711_2_DOUT 16
#define HX711_2_SCK  17

#define SERVO_1_PIN  18
#define SERVO_2_PIN  19

#define RELAY_ACT1   26
#define RELAY_ACT2   27
#define RELAY_HEATER 25

#define IR_SENSOR    32
#define BUZZER_PIN   33
#define LED_RED      34
#define LED_YELLOW   35
#define LED_GREEN    23

// --- Weight Thresholds (grams) ---
#define BIN1_MAX_WEIGHT 5000  // 5kg
#define BIN2_MAX_WEIGHT 5000

// --- Objects ---
HX711 scale1, scale2;
LiquidCrystal_I2C lcd(0x27, 16, 2);
Servo servoFlap;

// --- Calibration ---
float calibration_factor1 = -7050;
float calibration_factor2 = -7050;

void setup() {
  Serial.begin(9600);

  // LCD
  lcd.init();
  lcd.backlight();
  lcd.print("Garbage System");

  // HX711
  scale1.begin(HX711_1_DOUT, HX711_1_SCK);
  scale1.set_scale(calibration_factor1);
  scale1.tare();

  scale2.begin(HX711_2_DOUT, HX711_2_SCK);
  scale2.set_scale(calibration_factor2);
  scale2.tare();

  // Servo
  servoFlap.attach(SERVO_1_PIN);
  servoFlap.write(90); // Center/neutral

  // Relay Pins (HIGH = OFF for most relay modules)
  pinMode(RELAY_ACT1, OUTPUT);
  pinMode(RELAY_ACT2, OUTPUT);
  pinMode(RELAY_HEATER, OUTPUT);
  digitalWrite(RELAY_ACT1, HIGH);
  digitalWrite(RELAY_ACT2, HIGH);
  digitalWrite(RELAY_HEATER, HIGH);

  // Sensors & Indicators
  pinMode(IR_SENSOR, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_RED, OUTPUT);
  pinMode(LED_YELLOW, OUTPUT);
  pinMode(LED_GREEN, OUTPUT);
  digitalWrite(LED_GREEN, HIGH);
}

void sealBin(int binNumber) {
  lcd.clear();
  lcd.print("Bin ");
  lcd.print(binNumber);
  lcd.print(" FULL");
  lcd.setCursor(0, 1);
  lcd.print("Sealing bag...");

  // Activate actuator
  int relayPin = (binNumber == 1) ? RELAY_ACT1 : RELAY_ACT2;
  digitalWrite(relayPin, LOW);      // Extend actuator
  delay(2000);                      // Wait for actuator to extend

  // Activate heat sealer
  digitalWrite(RELAY_HEATER, LOW);  // Heat sealer ON
  delay(5000);                      // Seal for 5 seconds
  digitalWrite(RELAY_HEATER, HIGH); // Heat sealer OFF

  delay(1000);
  digitalWrite(relayPin, HIGH);     // Retract actuator (if single-direction relay, rewire for reverse)
  delay(2000);

  // Alert user
  for (int i = 0; i < 5; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(300);
    digitalWrite(BUZZER_PIN, LOW);
    delay(200);
  }

  lcd.clear();
  lcd.print("Replace Bag!");
  LCD.setCursor(0, 1);
  lcd.print("Bin ");
  lcd.print(binNumber);
}

void routeTobin(char binClass) {
  if (binClass == 'B') {
    servoFlap.write(45);  // Left → Bin 1 (Biodegradable)
  } else if (binClass == 'R') {
    servoFlap.write(135); // Right → Bin 2 (Recyclable)
  } else {
    servoFlap.write(90);  // Center → Bin 3 (Residual)
  }
  delay(1500); // Wait for item to fall
  servoFlap.write(90); // Return to neutral
}

void loop() {
  // Read weights
  float w1 = scale1.get_units(5);
  float w2 = scale2.get_units(5);

  // Display on LCD
  lcd.clear();
  lcd.print("B1:");
  lcd.print(w1, 0);
  lcd.print("g B2:");
  lcd.print(w2, 0);
  lcd.print("g");

  // Check serial for classification result (Scenario 1)
  if (Serial.available() > 0) {
    char cmd = Serial.read();
    routeTobin(cmd);
  }

  // Check weight thresholds
  if (w1 >= BIN1_MAX_WEIGHT) {
    digitalWrite(LED_RED, HIGH);
    sealBin(1);
    delay(5000);
  }
  if (w2 >= BIN2_MAX_WEIGHT) {
    digitalWrite(LED_YELLOW, HIGH);
    sealBin(2);
    delay(5000);
  }

  delay(500);
}
```

---

### PHASE 6 — Calibration & Testing (Week 5)

**Step 23: Calibrate HX711 load cells**
- Place a known weight (e.g., 1kg bag of rice) on the load cell
- Adjust `calibration_factor` in code until LCD reads the correct weight
- Start with -7050 for most 5kg load cells; tune up or down

**Step 24: Test servo routing**
- Manually send 'B', 'R', 'X' via Arduino Serial Monitor
- Verify servo angles correctly direct items to each bin
- Adjust angles in code until items reliably fall into correct bins

**Step 25: Test heat sealer mechanism**
- Load an empty plastic bag
- Manually trigger seal sequence from Serial Monitor
- Verify actuator pushes sealer to correct position
- Verify seal is tight (hold sealed bag up)
- Adjust `delay(5000)` seal time up or down for complete seal

**Step 26: Test full AI pipeline**
- Scenario 1: Run laptop Python script, hold different garbage in front of webcam, verify servo routes correctly
- Scenario 2: Start RPi Flask server, power ESP32-CAM, verify image is posted and result returned

**Step 27: Full integration test**
- Drop various items (plastic bottle, banana peel, candy wrapper)
- Verify classification, routing, and weight monitoring all work together
- Add lead weights to simulate bin filling → verify seal sequence activates at threshold

---

### PHASE 7 — Enclosure & Finishing (Week 6)

**Step 28: Final wiring inside enclosure**
- Solder all connections on PCB board (not breadboard)
- Use terminal blocks for 12V wiring
- Clearly label all wire groups
- Install circuit breaker on main 220V line

**Step 29: Mount enclosure to frame**
- Position electronics enclosure at the side or back of the bin frame
- Route wires neatly through cable conduit or trunking

**Step 30: Final safety check**
- Check all 220V connections are properly insulated
- Verify circuit breaker trips at designed current
- Verify relay is rated for heat sealer's power draw
- Test emergency stop / manual override button

---

## 9. Software & Code

### File Structure
```
garbage-separator/
├── laptop_classifier.py       (Scenario 1 — laptop)
├── rpi_server.py              (Scenario 2 — Raspberry Pi)
├── esp32_cam_capture/
│   └── esp32_cam_capture.ino  (Scenario 2 — ESP32-CAM)
├── main_esp32/
│   └── main_esp32.ino         (Main controller firmware)
├── model/
│   └── best.pt                (Trained YOLOv8 weights)
├── training/
│   ├── garbage.yaml
│   └── dataset/
│       ├── images/
│       └── labels/
└── GARBAGE_SEPARATOR_PROJECT.md
```

### Dataset Recommendation
- **Kaggle Garbage Classification Dataset** — free, 2,500+ images, 6 classes
- **Roboflow Universe** — search "garbage detection", download labeled dataset
- **Custom dataset** — take 100+ photos of local garbage types under different lighting

### YOLOv8 Training (Google Colab — Free GPU)
```python
# Run in Google Colab
!pip install ultralytics
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.train(
    data="/content/garbage/data.yaml",
    epochs=100,
    imgsz=640,
    batch=16,
    name="garbage_v1"
)
# Download best.pt from runs/detect/garbage_v1/weights/best.pt
```

---

## 10. Where to Buy in the Philippines

### Online Stores
| Store | URL | Notes |
|---|---|---|
| Shopee PH | shopee.ph | Cheapest, many ESP32/sensor sellers |
| Lazada PH | lazada.com.ph | Faster delivery, more brands |
| Robocraze PH | (search Shopee) | Electronics focused |
| Rarecomponents | rarecomponents.com | Local PH electronics |

### Physical Stores (Metro Manila)
| Store | Location | Notes |
|---|---|---|
| Alexan Electronics | Quiapo, Manila | Best for components |
| Deeco Electronics | Quiapo, Manila | Wiring, relays, breakers |
| Micro Center | Gilmore Ave, QC | Cables, breadboards |
| PC Express / Villman | Nationwide | Webcams, Raspberry Pi |
| CDR-King | Philippine malls | Basic components |

### Regional (Outside Metro Manila)
- Search for your city + "electronics supply store" on Google Maps
- Shopee/Lazada deliver nationwide; allow 5–14 days for provincial delivery

---

## 11. Estimated Total Budget

### Scenario 1 (Webcam + Laptop)

| Category | Estimated Cost (PHP) |
|---|---|
| ESP32 + programming cable | ₱300–400 |
| Webcam (720p) | ₱500–800 |
| Servo motors (x3) | ₱400–700 |
| Buck converter + capacitors | ₱100–150 |
| LCD + I2C | ₱150–180 |
| IR Sensor, LEDs, buzzer, resistors | ₱200–300 |
| PCB boards, wires, jumpers | ₱300–400 |
| Bins (x3) | ₱500–750 |
| Frame (angle bars + hardware) | ₱500–800 |
| Enclosure box | ₱300–500 |
| Solder + misc consumables | ₱300–400 |
| **Total (excluding what you have)** | **₱3,550–5,380** |

### Scenario 2 (ESP32-CAM + Raspberry Pi)

| Category | Estimated Cost (PHP) |
|---|---|
| ESP32-CAM CH340 Dev Board + ESP32 DevKit | ₱550–800 |
| Raspberry Pi 4 (2GB) + SD + PSU | ₱3,000–4,500 |
| RPi case with fan | ₱300–400 |
| Servo motors (x3) | ₱400–700 |
| Buck converter + capacitors | ₱100–150 |
| LCD + I2C | ₱150–180 |
| IR Sensor, LEDs, buzzer, resistors | ₱200–300 |
| PCB boards, wires, jumpers | ₱300–400 |
| Bins (x3) | ₱500–750 |
| Frame (angle bars + hardware) | ₱500–800 |
| Enclosure box | ₱300–500 |
| Solder + misc consumables | ₱300–400 |
| **Total (excluding what you have)** | **₱6,650–9,980** |

> **Note:** You already own the HX711 modules, 12V PSU, linear actuators, relay module, circuit breaker, heat sealer, and Arduino kit — these are not included in the above totals.

---

## 12. Safety Reminders

> **READ BEFORE BUILDING**

1. **HIGH VOLTAGE (220V AC):** The heat sealer operates on 220V. Always disconnect power before working on the 220V wiring. Use properly rated relays (≥10A, 250VAC). If unsure, consult a licensed electrician.

2. **HEAT SEALER BURNS:** The heat sealer element reaches 150–200°C. Never touch it while active. Ensure no flammable material is nearby during sealing.

3. **LINEAR ACTUATOR PINCH HAZARD:** The actuators generate significant force. Keep hands clear during operation. Add physical guards around the actuator mechanism.

4. **ELECTRICAL INSULATION:** All 12V and 220V connections must be properly insulated with heat shrink tubing or electrical tape. Never leave bare wires exposed.

5. **LOAD CAPACITY:** Do not exceed the rated capacity of your load cells (typically 5kg each). Overloading can permanently damage the sensors.

6. **CIRCUIT BREAKER:** Always install the circuit breaker on the main line. Size it appropriately (typically 10A for this setup).

7. **GROUNDING:** Ensure the 12V PSU casing and frame are properly grounded to prevent electrical shock.

8. **FIRE SAFETY:** Keep a fire extinguisher nearby during initial testing. The heat sealer combined with relay failures can cause overheating.

9. **Philippines Electrical Code (PEC):** Ensure your installation complies with the Philippine Electrical Code, especially for any 220V wiring permanently installed.

---

## Quick Reference Summary

| Feature | Scenario 1 | Scenario 2 |
|---|---|---|
| Image capture | USB Webcam | ESP32-CAM |
| AI processing | Laptop (Python/YOLOv8) | Raspberry Pi (Flask + YOLOv8) |
| Needs laptop on | Yes, always | No |
| Standalone | No | Yes |
| Cost (extra components) | ~₱3,500–5,400 | ~₱6,700–10,000 |
| Setup complexity | Medium | High |
| Accuracy | High (laptop GPU) | High (RPi) |
| Internet needed | No (local serial) | No (local Wi-Fi) |
| Best for | Classroom/demo | Permanent installation |

---

*Document prepared for: Smart Garbage Separator IoT Project — Philippines*  
*Compliance reference: RA 9003 (Ecological Solid Waste Management Act)*  
*Version: 1.0 — March 2026*
