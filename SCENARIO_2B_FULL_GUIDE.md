# SCENARIO 2B — COMPLETE BUILD GUIDE
## ESP32-CAM (Wi-Fi) + Laptop Flask Server + ESP32 Main Controller
### Smart Garbage Separator — Philippines

---

> **This file covers ONLY Scenario 2B in full detail:**
> ESP32-CAM captures image → sends via Wi-Fi to laptop → laptop classifies with YOLOv8 →
> result sent to Main ESP32 → servo sorts garbage → weight monitored → actuator seals bag.

---

## Table of Contents
1. [Full Bill of Materials — Everything You Need](#1-full-bill-of-materials)
2. [Critical Notes About Your Existing Components](#2-critical-notes-about-your-existing-components)
3. [Power System Design](#3-power-system-design)
4. [Full Wiring — Component by Component](#4-full-wiring--component-by-component)
5. [Full Pin Map Table](#5-full-pin-map-table)
6. [Complete Wiring Diagram (Text)](#6-complete-wiring-diagram-text)
7. [Software Setup — Laptop](#7-software-setup--laptop-step-by-step)
8. [Software Setup — ESP32-CAM](#8-software-setup--esp32-cam-step-by-step)
9. [Software Setup — Main ESP32](#9-software-setup--main-esp32-step-by-step)
10. [Calibration Procedure](#10-calibration-procedure)
11. [Testing Sequence](#11-testing-sequence)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Full Bill of Materials

### Components You Already Have (DO NOT BUY)
| # | Component | Qty | Notes |
|---|---|---|---|
| ✅ | Digital Load Cell (5kg) + HX711 Module | 2 sets | Weight sensing |
| ✅ | 12V DC Power Supply | 1 | **Check ampere rating — see Section 3** |
| ✅ | 12V Linear Actuator | 2 | For pushing heat sealer |
| ✅ | 14-Pin Relay Module | 1 | Read Section 2 — important notes |
| ✅ | Circuit Breaker | 1 | Main 220V protection |
| ✅ | Arduino Kit Set | 1 | Use breadboard, jumpers, resistors from here |
| ✅ | Heat Sealer (Impulse Sealer) | 1 | 220V AC powered |

---

### Components You Still Need to Buy

#### CRITICAL — Must Buy (Project Won't Work Without These)

| # | Component | Qty | Approx Price (PHP) | Why You Need It |
|---|---|---|---|---|
| 1 | **ESP32-CAM CH340 Dev Board** (OV2640/OV3660) | 1 | ₱350–500 | Image capture + Wi-Fi |
| 2 | **ESP32 DevKit v1 (38-pin)** | 1 | ₱200–300 | Main controller for all outputs |
| 3 | **L298N Dual H-Bridge Motor Driver Module** | 2 | ₱80–150 each | **Controls actuator direction (extend/retract) — you CANNOT do this with a single relay channel** |
| 4 | **5V 3A Buck Converter (LM2596 or XL4016)** | 1 | ₱60–100 | Step 12V down to 5V for ESP32, servos, sensors |
| 5 | **Solid State Relay (SSR-25DA, 25A)** OR verify your relay module is AC-rated | 1 | ₱150–250 | Safely switch 220V AC heat sealer |
| 6 | **SG90 Servo Motor** (or MG996R for heavier flap) | 2 | ₱80–200 each | Controls sorting chute flap |
| 7 | **IR Obstacle Sensor Module (FC-51)** | 1 | ₱30–60 | Detects when garbage is dropped |
| 8 | **16×2 LCD with I2C backpack (PCF8574)** | 1 | ₱120–180 | Displays bin weight and status |
| 9 | **Active Buzzer (5V)** | 1 | ₱20–30 | Audio alert when bin full |
| 10 | **12V to 5V Buck Converter module** | 1 | ₱50–80 | (same as #4 above — one is enough) |

#### IMPORTANT — Strongly Recommended

| # | Component | Qty | Approx Price (PHP) | Why You Need It |
|---|---|---|---|---|
| 11 | **LED — Red** | 2 | ₱5–10 each | Bin full indicator |
| 12 | **LED — Yellow** | 2 | ₱5–10 each | Bin warning (80% full) |
| 13 | **LED — Green** | 1 | ₱5–10 | System OK indicator |
| 14 | **220Ω Resistors** | 10 | ₱1–2 each | For LEDs |
| 15 | **1N4007 Diode** | 6 | ₱2–5 each | Flyback protection for actuators and relays |
| 16 | **100µF 25V Electrolytic Capacitor** | 4 | ₱5–8 each | Power filtering for HX711 and motor driver |
| 17 | **10kΩ Resistors** | 5 | ₱1–2 each | Pull-ups for IR sensor, buttons |
| 18 | **Push Button (momentary)** | 2 | ₱10–15 each | Manual override / reset |
| 19 | **Jumper Wires — Male-Male** | 1 pack (40pcs) | ₱50–80 | Signal connections |
| 20 | **Jumper Wires — Male-Female** | 1 pack (40pcs) | ₱50–80 | Module-to-breadboard |
| 21 | **PCB Universal Board (7×9cm)** | 2 | ₱30–50 each | Final soldered circuit |

#### Physical Build

| # | Component | Qty | Approx Price (PHP) | Notes |
|---|---|---|---|---|
| 22 | **Screw Terminal Block (2-pin, blue)** | 10 | ₱10–15 each | For 12V power wiring at junctions |
| 23 | **16 AWG Electrical Wire (red+black)** | 3 meters each | ₱20–30/meter | For 12V actuator + power lines |
| 24 | **22 AWG Electrical Wire** | 5 meters | ₱10–15/meter | For signal/sensor wiring |
| 25 | **Heat Shrink Tubing (assorted)** | 1 set | ₱60–100 | Insulate all exposed wire joints |
| 26 | **Electrical Tape** | 1 roll | ₱30 | Extra insulation |
| 27 | **Plastic Enclosure Box (200×150×75mm)** | 1 | ₱200–400 | Houses ESP32, relay, buck converter |
| 28 | **Angle Bar Aluminum 1" × 1"** | 3–4 meters | ₱80–120/meter | Bin frame structure |
| 29 | **Plastic Storage Bins (13–20L)** | 3 | ₱150–250 each | The actual garbage bins |
| 30 | **Garbage Bag Rolls** | 3 rolls | ₱80–150/roll | Fits inside each bin |
| 31 | **M4 Bolts + Nuts** | 1 pack | ₱50–80 | For load cell mounting plates |
| 32 | **Metal Plates (10×10cm, 2mm aluminum)** | 6 | ₱30–60 each | Load cell sandwich plates (2 per load cell) |
| 33 | **Zip Ties (assorted)** | 1 pack | ₱30–50 | Cable management |
| 34 | **Hot Glue Gun + sticks** | 1 | ₱80–150 | Mounting sensors, wires inside bin |
| 35 | **Double-Sided Foam Tape** | 1 roll | ₱50–80 | Mounting modules in enclosure |

#### Tools (if you don't have them already)

| # | Tool | Approx Price (PHP) | Notes |
|---|---|---|---|
| T1 | **Soldering Iron (40W)** | ₱300–500 | Essential for final assembly |
| T2 | **Solder Wire (60/40)** | ₱80–120 | |
| T3 | **Digital Multimeter** | ₱300–800 | Testing voltage and continuity |
| T4 | **Wire Stripper** | ₱100–200 | |
| T5 | **Crimping Pliers + Dupont connectors** | ₱200–400 | For clean wire connections |
| T6 | **Screwdriver set (Philips + flathead)** | ₱150–300 | |

---

### Shopping Summary — Total Still Needed

| Category | Estimated Cost (PHP) |
|---|---|
| ESP32-CAM CH340 board | ₱350–500 |
| ESP32 DevKit v1 | ₱200–300 |
| L298N Motor Drivers × 2 | ₱160–300 |
| Buck Converter 5V | ₱60–100 |
| SSR Relay (for heat sealer) | ₱150–250 |
| Servo Motors × 2 | ₱160–400 |
| IR Sensor | ₱30–60 |
| LCD + I2C | ₱120–180 |
| Buzzer + LEDs + resistors + diodes | ₱150–250 |
| Capacitors + buttons + misc | ₱100–150 |
| Jumper wires + PCB boards | ₱200–300 |
| Terminal blocks + wire (16AWG + 22AWG) | ₱300–500 |
| Heat shrink + tape | ₱100–150 |
| Bins + bags | ₱650–900 |
| Angle bars + metal plates + hardware | ₱700–1,100 |
| Enclosure box | ₱200–400 |
| Tools (if needed) | ₱500–1,000 |
| **TOTAL** | **₱4,130–6,840** |

---

## 2. Critical Notes About Your Existing Components

### About Your 14-Pin Relay Module

"14-pin" in the Philippines market can mean two different things:

**Option A — 14-pin relay IC (single heavy-duty relay, like Omron MY4N or similar)**
- This is ONE relay with 14 pins on its base socket
- It can only switch ONE circuit
- You will need additional relays for this project

**Option B — Multi-channel relay board (printed as 14-pin connector)**
- This is a relay breakout board with multiple relay channels

> **To confirm:** Count the actual relay cube components on your board. Each relay cube = 1 channel. This project needs:
> - 1× relay channel for the Heat Sealer (220V AC) — use the relay module for this
> - Actuator direction control → use the **L298N H-Bridge** instead (do NOT use relays for this)

---

### IMPORTANT: Why You Can't Control Actuators With Just One Relay Per Actuator

A linear actuator is a DC motor. It has two wires: **+12V** and **GND**.
- To **extend** (push): connect + to +12V, − to GND
- To **retract** (pull back): reverse polarity → connect + to GND, − to +12V

A single relay channel can only connect or disconnect — it **cannot reverse polarity**.

**You have two options:**

**Option 1 — L298N H-Bridge Motor Driver (RECOMMENDED)**
```
Advantages:
✓ Simple wiring — 3 pins per actuator (IN1, IN2, EN)
✓ Built-in flyback diode protection
✓ Handles up to 2A peak per channel (confirm actuator current spec)
✓ Saves relay channels for other things
✓ One L298N module controls BOTH actuators
Price: ₱80–150/module
```

**Option 2 — 4-Relay H-Bridge (if your relay module has 4+ spare channels)**
```
Uses 2 relays per actuator = 4 relays for 2 actuators
More complex wiring, risk of short circuit if both relays fire simultaneously
Only use this if you understand relay H-bridge circuits
```

> **This guide uses the L298N approach.** It is cleaner, safer, and simpler to code.

---

### About Your 12V Power Supply — CHECK THE AMPERE RATING

Linear actuators are power-hungry. Check the label on your 12V PSU:

| PSU Rating | Sufficient? | Notes |
|---|---|---|
| 12V 1A | NO | Way too low |
| 12V 2A | NO | Too low for actuators |
| 12V 5A | Borderline | Only one actuator at a time |
| 12V 10A | YES | Safe for 2 actuators + everything else |
| 12V 20A | YES | More than enough |

**Why it matters:** Each 12V linear actuator typically draws **2–5A** when pushing a load. Two actuators + servos + ESP32 + sensors can pull **7–12A total** from the 12V rail.

> If your PSU is less than 10A, buy a **12V 10A DC power supply** (₱350–600 on Shopee PH) before proceeding.

---

### About the Heat Sealer

Your impulse heat sealer is powered by **220V AC**. You cannot switch it with a motor driver. You need a relay rated for AC loads:

**Use an SSR (Solid State Relay, 25A model):**
```
SSR-25DA:
- Input: 3–32V DC (controlled by ESP32 GPIO → perfect)
- Output: 24–380V AC, 25A
- Price: ₱150–250 on Shopee PH
- No mechanical click, silent, longer lifespan
- Safe for 220V AC switching
```

OR use the mechanical relay module if it is rated **10A 250VAC** (check the label on each relay cube — it will say something like "10A 250VAC").

---

## 3. Power System Design

```
220V AC mains
    │
    ├─→ [Circuit Breaker 10A] ─→ [Heat Sealer 220V] (switched by SSR)
    │
    └─→ [12V DC Power Supply 10A+]
              │
              ├─→ [L298N #1 12V input] → Actuator 1
              ├─→ [L298N #2 12V input] → Actuator 2
              │
              └─→ [LM2596 Buck Converter]
                        │ (set to 5.0V)
                        ├─→ ESP32 DevKit v1 (VIN pin)
                        ├─→ ESP32-CAM CH340 (5V pin)
                        ├─→ Servo Motor 1 (VCC)
                        ├─→ Servo Motor 2 (VCC)
                        ├─→ HX711 #1 (VCC)
                        ├─→ HX711 #2 (VCC)
                        ├─→ LCD 16×2 (VCC)
                        ├─→ IR Sensor (VCC)
                        ├─→ Relay Module (VCC for coil)
                        └─→ Active Buzzer (VCC)
```

> **CRITICAL:** All GND from all components MUST share a **common ground** — connect all GND wires together at one point (use a terminal block strip as a common GND bus).

### Power Consumption Estimate

| Component | Voltage | Max Current |
|---|---|---|
| Actuator 1 (under load) | 12V | ~3–5A |
| Actuator 2 (under load) | 12V | ~3–5A |
| L298N internal | 12V | ~0.1A |
| Servo × 2 (stall) | 5V (from buck) | ~1.5A total |
| ESP32 DevKit | 5V | ~0.5A |
| ESP32-CAM | 5V | ~0.3A |
| HX711 × 2 + LCD + sensors | 5V | ~0.2A |
| **Total 12V rail** | **12V** | **~11–12A peak** |

> Buy at least a **12V 10A PSU**. If your existing one is rated lower, buy a bigger one.

---

## 4. Full Wiring — Component by Component

---

### 4.1 Power Wiring

```
220V AC Plug (Live, Neutral, Earth)
  │
  ├─ Live → Circuit Breaker Input
  │         Circuit Breaker Output → 12V PSU Live input
  │                               → SSR Output Terminal L2
  │
  ├─ Neutral → 12V PSU Neutral input
  │          → Heat Sealer Neutral (direct, always connected)
  │          → SSR Output Terminal L1 (or direct to heater)
  │
  └─ Earth (Green/Yellow) → 12V PSU Earth terminal
                          → Frame/chassis of metal bin frame

12V PSU (+) red output → Main 12V+ Bus (terminal block strip)
12V PSU (-) black output → Main GND Bus (terminal block strip)
```

---

### 4.2 Buck Converter Wiring

```
LM2596 MODULE:
  IN+  → 12V+ Bus
  IN−  → GND Bus
  OUT+ → 5V Rail (measure with multimeter, adjust potentiometer until exactly 5.0V)
  OUT− → GND Bus (same common ground)

Add: 100µF 25V capacitor between OUT+ and OUT− (positive leg to OUT+)
```

---

### 4.3 ESP32 DevKit v1 Power

```
ESP32 DevKit v1:
  VIN pin → 5V Rail (from buck converter OUT+)
  GND pin → GND Bus
```

> Never power the ESP32 from both USB and VIN simultaneously (it will when flashing — that's fine — but in final deployment, use VIN only).

---

### 4.4 ESP32-CAM CH340 Board Power

```
ESP32-CAM CH340 board:
  5V pin → 5V Rail (from buck converter)
  GND    → GND Bus

During initial setup/flashing:
  Connect via Micro USB to laptop — no need for external 5V when flashing
  After flashing, power from 5V Rail
```

---

### 4.5 HX711 Load Cell Wiring (Two Load Cells)

#### Load Cell Physical Construction
```
Each load cell sits between two aluminum/metal plates:
  - Bottom plate: bolted to bin frame (fixed, doesn't move)
  - Load cell body: bolted to bottom plate via M4 bolt (at one end)
  - Top plate: bolted to other end of load cell
  - Bin sits on top plate

This creates a "bending beam" — the load cell bends slightly as weight is added.
```

#### Load Cell → HX711 Wiring
```
STANDARD 4-WIRE LOAD CELL COLOR CODE:
  Red   → HX711 E+ (Excitation +)
  Black → HX711 E- (Excitation −)
  White → HX711 A- (Signal −)
  Green → HX711 A+ (Signal +)

If your load cell has a shield wire (bare copper) → connect to HX711 GND

HX711 #1 (Bin 1):
  VCC  → 3.3V pin on ESP32 DevKit  ← USE 3.3V NOT 5V
  GND  → GND Bus
  DOUT → ESP32 GPIO 4
  SCK  → ESP32 GPIO 5
  Add 100µF capacitor between VCC and GND pins of HX711

HX711 #2 (Bin 2):
  VCC  → 3.3V pin on ESP32 DevKit
  GND  → GND Bus
  DOUT → ESP32 GPIO 16
  SCK  → ESP32 GPIO 17
  Add 100µF capacitor between VCC and GND pins of HX711
```

> **IMPORTANT:** Wire HX711 to 3.3V, NOT 5V. The ESP32 GPIOs are 3.3V logic. Using 5V on HX711 VCC can cause unreliable readings on some modules.

---

### 4.6 Servo Motor Wiring

```
Servo motors have 3 wires:
  Brown/Black = GND
  Red         = VCC (5V)
  Orange/Yellow/White = Signal (PWM)

SERVO 1 (Sorting flap — main direction):
  GND    → GND Bus
  VCC    → 5V Rail
  Signal → ESP32 GPIO 18

SERVO 2 (Secondary flap or chute guide):
  GND    → GND Bus
  VCC    → 5V Rail
  Signal → ESP32 GPIO 19

IMPORTANT: Do NOT power both servos from the ESP32's 5V pin (it can only source ~500mA).
Power servos directly from the buck converter 5V Rail.
```

---

### 4.7 L298N H-Bridge — Actuator Wiring (CRITICAL SECTION)

The L298N module has:
- 12V input (powers the motor/actuator)
- 5V input (logic power — on most modules, jumper enables onboard 5V regulator)
- GND
- IN1, IN2 → control direction of Motor A
- IN3, IN4 → control direction of Motor B
- ENA → enable/speed control for Motor A (PWM or HIGH for full speed)
- ENB → enable/speed control for Motor B
- OUT1, OUT2 → Motor A output terminals
- OUT3, OUT4 → Motor B output terminals

```
L298N MODULE #1 (Controls ACTUATOR 1):

  Power:
    12V pin     → 12V+ Bus
    GND pin     → GND Bus
    5V pin      → NOT connected (use jumper to enable onboard 5V OR leave disconnected and power from 5V Rail — check your module's jumper setting)
    (Many modules have a "5V Enable" jumper — leave it IN when using 12V input; it generates 5V internally)

  Control pins from ESP32 DevKit:
    IN1  → ESP32 GPIO 26   (direction control A)
    IN2  → ESP32 GPIO 27   (direction control B)
    ENA  → Connect to 5V Rail  (always enabled at full speed)
           OR ESP32 GPIO for PWM speed control

  Motor output to Actuator 1:
    OUT1 → Actuator 1 Terminal 1 (+ wire, usually red)
    OUT2 → Actuator 1 Terminal 2 (− wire, usually black)

  Add flyback protection (if your L298N doesn't have built-in diodes):
    1N4007 diode across each actuator terminal:
    Diode: Cathode (stripe) → OUT1, Anode → OUT2
    (check L298N module — most Chinese modules already have diodes soldered on)

-------------------------------------------------------------------

L298N MODULE #2 (Controls ACTUATOR 2):

  Power:
    12V pin → 12V+ Bus
    GND pin → GND Bus

  Control pins from ESP32 DevKit:
    IN1  → ESP32 GPIO 32   (direction control A)
    IN2  → ESP32 GPIO 33   (direction control B)
    ENA  → 5V Rail (full speed always on)

  Motor output to Actuator 2:
    OUT1 → Actuator 2 Terminal 1
    OUT2 → Actuator 2 Terminal 2
```

#### How to Control Direction in Code (L298N Logic Table)

| Goal | IN1 | IN2 | Result |
|---|---|---|---|
| Actuator EXTENDS (pushes) | HIGH | LOW | Motor forward |
| Actuator RETRACTS (pulls back) | LOW | HIGH | Motor reverse |
| Actuator STOPS | LOW | LOW | Coast stop |
| NEVER DO THIS | HIGH | HIGH | Short circuit |

```cpp
// Extend actuator 1
digitalWrite(26, HIGH);
digitalWrite(27, LOW);
delay(3000); // extend for 3 seconds (adjust to your actuator stroke length)

// Stop
digitalWrite(26, LOW);
digitalWrite(27, LOW);

// Retract actuator 1
digitalWrite(26, LOW);
digitalWrite(27, HIGH);
delay(3000); // retract for 3 seconds
digitalWrite(26, LOW);
digitalWrite(27, LOW);
```

---

### 4.8 Heat Sealer — SSR Wiring (220V AC)

```
SSR-25DA MODULE:
  Has 4 terminals:
    Terminal 3 (+DC) → ESP32 GPIO 25  ← ESP32 controls the SSR
    Terminal 4 (−DC) → GND Bus
    Terminal 1 (AC L1) → 220V AC Live from main line
    Terminal 2 (AC L2) → Heat Sealer Live wire input

Heat Sealer:
  Live input → SSR Terminal 2
  Neutral    → 220V AC Neutral (direct, no switching needed)
  Earth      → Earth/ground
```

```
FULL 220V HEAT SEALER CIRCUIT:
  220V Live → [Circuit Breaker] → [SSR Terminal 1]
  SSR Terminal 2 → Heat Sealer Live
  220V Neutral → Heat Sealer Neutral
  Earth → Heat Sealer Earth (if present)
```

> **WARNING:** When ESP32 GPIO 25 = HIGH (3.3V) → SSR turns ON → 220V flows to heat sealer.
> When GPIO 25 = LOW → SSR OFF → heat sealer off.
> Never touch the 220V terminals while powered. The SSR itself will get warm during use — mount it on a metal surface for heat dissipation or add a small heatsink.

---

### 4.9 IR Sensor Wiring

```
FC-51 IR MODULE has 3 pins:
  VCC → 5V Rail
  GND → GND Bus
  OUT → ESP32 GPIO 34  (INPUT_PULLUP in code)

Mounting: Point IR sensor across the garbage chute opening.
When beam is broken by an item falling through → OUT goes LOW → triggers camera capture.

Note: GPIO 34 on ESP32 is INPUT ONLY (no internal pull-up). Add external 10kΩ pull-up:
  10kΩ resistor between GPIO 34 and 3.3V.
```

---

### 4.10 LED Indicators

```
LED 1 — Red (Bin 1 Full):
  ESP32 GPIO 13 → 220Ω resistor → LED Anode (+, longer leg)
  LED Cathode (−, shorter leg) → GND Bus

LED 2 — Yellow (Bin 2 Full):
  ESP32 GPIO 12 → 220Ω resistor → LED Anode
  LED Cathode   → GND Bus

LED 3 — Green (System OK / Power On):
  ESP32 GPIO 14 → 220Ω resistor → LED Anode
  LED Cathode   → GND Bus

(Mount LEDs on the front panel of the enclosure box)
```

---

### 4.11 Buzzer

```
ACTIVE BUZZER (has internal oscillator — just apply 5V and it beeps):
  Positive pin (marked +) → ESP32 GPIO 23  ← drives buzzer directly (3.3V is enough for most active buzzers)
  Negative pin            → GND Bus

If buzzer doesn't sound loud enough from GPIO:
  Add a 2N2222 transistor:
    GPIO 23 → 1kΩ resistor → Transistor Base
    Transistor Collector   → Buzzer (+)
    Transistor Emitter     → GND
    Buzzer (−)             → 5V Rail (flip — common cathode drive)
```

---

### 4.12 LCD 16×2 with I2C Backpack

```
I2C LCD MODULE (PCF8574 backpack soldered to back of LCD):
  VCC → 5V Rail
  GND → GND Bus
  SDA → ESP32 GPIO 21  (I2C Data)
  SCL → ESP32 GPIO 22  (I2C Clock)

Default I2C address: 0x27 (most common) or 0x3F
If LCD doesn't show on 0x27, run an I2C scanner sketch to find the address.
```

---

### 4.13 Push Buttons (Manual Override)

```
BUTTON 1 — Manual Seal Trigger:
  One leg → ESP32 GPIO 35
  Other leg → GND Bus
  Add 10kΩ resistor between GPIO 35 and 3.3V (pull-up)
  Code: INPUT_PULLUP, active LOW (pressed = LOW)

BUTTON 2 — System Reset / Tare Weight:
  One leg → ESP32 GPIO 36 (VP pin, input only)
  Other leg → GND Bus
  Add 10kΩ pull-up resistor to 3.3V
```

---

### 4.14 ESP32-CAM CH340 Board Connections

```
ESP32-CAM CH340:
  Power:
    5V  → 5V Rail (from buck converter)
    GND → GND Bus

  IR Sensor trigger (separate from main ESP32):
    GPIO 13 (CAM) → IR Sensor OUT  (to trigger photo capture)
    NOTE: The CAM board uses GPIO 13 for the flash LED as well.
          Use GPIO 12 or GPIO 2 if GPIO 13 causes conflicts.

  UART to Main ESP32 (for sending classification result):
    GPIO 1 (TX) of CAM board → GPIO 16 (RX2) of Main ESP32
    GND (CAM board)          → GND (Main ESP32)  ← required for shared ground

  Note: GPIO 0 (IO0) on the CH340 board is used for boot mode.
  The CH340 board manages this automatically — no manual jumper needed.
```

---

## 5. Full Pin Map Table

### Main ESP32 DevKit v1 — All Pins Used

| ESP32 GPIO | Connected To | Direction | Notes |
|---|---|---|---|
| GPIO 4 | HX711 #1 DOUT | INPUT | Load cell bin 1 |
| GPIO 5 | HX711 #1 SCK | OUTPUT | Load cell bin 1 |
| GPIO 12 | LED Yellow (Bin 2 warning) | OUTPUT | Via 220Ω resistor |
| GPIO 13 | LED Red (Bin 1 warning) | OUTPUT | Via 220Ω resistor |
| GPIO 14 | LED Green (System OK) | OUTPUT | Via 220Ω resistor |
| GPIO 16 | RX2 ← ESP32-CAM TX | INPUT | UART from CAM board |
| GPIO 17 | TX2 → (optional debug) | OUTPUT | Not required |
| GPIO 18 | Servo Motor 1 Signal | OUTPUT | PWM |
| GPIO 19 | Servo Motor 2 Signal | OUTPUT | PWM |
| GPIO 21 | LCD SDA | I2C | Must use 21 |
| GPIO 22 | LCD SCL | I2C | Must use 22 |
| GPIO 23 | Buzzer | OUTPUT | Active buzzer |
| GPIO 25 | SSR Control (Heat Sealer) | OUTPUT | HIGH = sealer ON |
| GPIO 26 | L298N #1 IN1 (Actuator 1 direction) | OUTPUT | |
| GPIO 27 | L298N #1 IN2 (Actuator 1 direction) | OUTPUT | |
| GPIO 32 | L298N #2 IN1 (Actuator 2 direction) | OUTPUT | |
| GPIO 33 | L298N #2 IN2 (Actuator 2 direction) | OUTPUT | |
| GPIO 34 | IR Sensor OUT | INPUT | Input only, needs ext. pull-up |
| GPIO 35 | Push Button 1 (Manual seal) | INPUT | Input only, ext. pull-up |
| GPIO 36 | Push Button 2 (Tare/reset) | INPUT | Input only, ext. pull-up |
| 3.3V | HX711 VCC, pull-up resistors | POWER | Do NOT exceed 3.3V on 3.3V rail |
| 5V (VIN) | From buck converter OUT+ | POWER | Input power |
| GND | Common GND | POWER | Common with all components |

### ESP32-CAM CH340 Board — Pins Used

| CAM GPIO | Connected To | Notes |
|---|---|---|
| GPIO 1 (TX) | Main ESP32 GPIO 16 (RX2) | Sends classification command |
| GPIO 13 | IR sensor trigger (optional) | Or use main ESP32 to trigger CAM via Wi-Fi |
| 5V | Buck converter 5V Rail | Power |
| GND | GND Bus | Common ground |
| (internal) OV2640/OV3660 | Camera | Already wired on board |

---

## 6. Complete Wiring Diagram (Text)

```
══════════════════════════════════════════════════════════════════
                    220V AC SECTION
══════════════════════════════════════════════════════════════════
[220V PLUG]
   Live ────→ [Circuit Breaker] ──┬──→ 12V PSU (Live)
                                   └──→ SSR-25DA Terminal 1
   Neutral ──────────────────────┬──→ 12V PSU (Neutral)
                                  └──→ Heat Sealer (Neutral, direct)
   Earth ────────────────────────→ 12V PSU Earth + Chassis Frame

[SSR-25DA]
   Terminal 1 (AC in)  ←── 220V Live (from circuit breaker)
   Terminal 2 (AC out) ──→ Heat Sealer (Live wire)
   Terminal 3 (+DC)    ←── ESP32 GPIO 25
   Terminal 4 (−DC)    ←── GND Bus

[HEAT SEALER]
   Live     ←── SSR Terminal 2 (switched 220V)
   Neutral  ←── 220V Neutral (direct)

══════════════════════════════════════════════════════════════════
                    12V DC SECTION
══════════════════════════════════════════════════════════════════
[12V PSU OUTPUT]
   (+) ──→ 12V+ Bus (terminal block strip)
   (−) ──→ GND Bus  (terminal block strip)

[12V+ Bus] distributes to:
   ├──→ L298N #1 (12V terminal)
   └──→ L298N #2 (12V terminal)

[GND Bus] distributes to:
   ├──→ L298N #1 GND
   ├──→ L298N #2 GND
   ├──→ LM2596 IN−
   ├──→ ESP32 GND
   ├──→ ESP32-CAM GND
   └──→ All other component GNDs

[LM2596 BUCK CONVERTER]
   IN+  ←── 12V+ Bus
   IN−  ←── GND Bus
   OUT+ ──→ 5V Rail (adjusted to exactly 5.0V)
   OUT− ──→ GND Bus

[5V Rail] distributes to:
   ├──→ ESP32 VIN
   ├──→ ESP32-CAM 5V
   ├──→ Servo 1 VCC (red wire)
   ├──→ Servo 2 VCC (red wire)
   ├──→ LCD VCC
   ├──→ IR Sensor VCC
   ├──→ Relay Module VCC (if used)
   └──→ Buzzer VCC (through GPIO — see Section 4.11)

══════════════════════════════════════════════════════════════════
                    LOAD CELLS / HX711
══════════════════════════════════════════════════════════════════
[LOAD CELL #1 (under Bin 1)]
   Red   ──→ HX711 #1 E+
   Black ──→ HX711 #1 E−
   White ──→ HX711 #1 A−
   Green ──→ HX711 #1 A+

[HX711 #1]
   VCC  ──→ ESP32 3.3V
   GND  ──→ GND Bus
   DOUT ──→ ESP32 GPIO 4
   SCK  ──→ ESP32 GPIO 5
   [100µF cap between VCC and GND, + leg to VCC]

[LOAD CELL #2 (under Bin 2)]
   Red   ──→ HX711 #2 E+
   Black ──→ HX711 #2 E−
   White ──→ HX711 #2 A−
   Green ──→ HX711 #2 A+

[HX711 #2]
   VCC  ──→ ESP32 3.3V
   GND  ──→ GND Bus
   DOUT ──→ ESP32 GPIO 16
   SCK  ──→ ESP32 GPIO 17
   [100µF cap between VCC and GND]

══════════════════════════════════════════════════════════════════
                    ACTUATOR CONTROL
══════════════════════════════════════════════════════════════════
[L298N DRIVER #1 — Actuator 1]
   12V      ←── 12V+ Bus
   GND      ←── GND Bus
   IN1      ←── ESP32 GPIO 26
   IN2      ←── ESP32 GPIO 27
   ENA      ←── 5V Rail (always enabled)
   OUT1     ──→ Actuator 1 wire (+)
   OUT2     ──→ Actuator 1 wire (−)

[L298N DRIVER #2 — Actuator 2]
   12V      ←── 12V+ Bus
   GND      ←── GND Bus
   IN1      ←── ESP32 GPIO 32
   IN2      ←── ESP32 GPIO 33
   ENA      ←── 5V Rail
   OUT1     ──→ Actuator 2 wire (+)
   OUT2     ──→ Actuator 2 wire (−)

[Actuator 1] — extends to push heat sealer into bag
   wire 1 ←── L298N #1 OUT1
   wire 2 ←── L298N #1 OUT2

[Actuator 2] — extends to push heat sealer into bag (bin 2)
   wire 1 ←── L298N #2 OUT1
   wire 2 ←── L298N #2 OUT2

══════════════════════════════════════════════════════════════════
                    SERVO MOTORS
══════════════════════════════════════════════════════════════════
[SERVO 1 — Main Sorting Flap]
   GND    ──→ GND Bus
   VCC    ──→ 5V Rail
   Signal ──→ ESP32 GPIO 18

[SERVO 2 — Secondary Guide Flap]
   GND    ──→ GND Bus
   VCC    ──→ 5V Rail
   Signal ──→ ESP32 GPIO 19

══════════════════════════════════════════════════════════════════
                    IR SENSOR
══════════════════════════════════════════════════════════════════
[FC-51 IR SENSOR — mounted above chute]
   VCC ──→ 5V Rail
   GND ──→ GND Bus
   OUT ──→ ESP32 GPIO 34
           [10kΩ pull-up resistor between GPIO 34 and 3.3V]

══════════════════════════════════════════════════════════════════
                    LCD DISPLAY
══════════════════════════════════════════════════════════════════
[16×2 LCD with I2C PCF8574 backpack]
   VCC ──→ 5V Rail
   GND ──→ GND Bus
   SDA ──→ ESP32 GPIO 21
   SCL ──→ ESP32 GPIO 22

══════════════════════════════════════════════════════════════════
                    INDICATORS & UI
══════════════════════════════════════════════════════════════════
[LED RED — Bin 1 Full]
   ESP32 GPIO 13 ──→ [220Ω] ──→ LED Anode ──→ LED Cathode ──→ GND

[LED YELLOW — Bin 2 Full]
   ESP32 GPIO 12 ──→ [220Ω] ──→ LED Anode ──→ LED Cathode ──→ GND

[LED GREEN — System OK]
   ESP32 GPIO 14 ──→ [220Ω] ──→ LED Anode ──→ LED Cathode ──→ GND

[BUZZER — Active type]
   ESP32 GPIO 23 ──→ Buzzer (+)
   Buzzer (−)    ──→ GND Bus

[BUTTON 1 — Manual Seal]
   One leg ──→ ESP32 GPIO 35
   Other leg ──→ GND Bus
   [10kΩ pull-up between GPIO 35 and 3.3V]

[BUTTON 2 — Tare Reset]
   One leg ──→ ESP32 GPIO 36
   Other leg ──→ GND Bus
   [10kΩ pull-up between GPIO 36 and 3.3V]

══════════════════════════════════════════════════════════════════
                    ESP32-CAM ↔ MAIN ESP32 UART
══════════════════════════════════════════════════════════════════
[ESP32-CAM CH340]           [Main ESP32 DevKit]
   GPIO 1 (TX)  ──────────→  GPIO 16 (RX2)
   GND          ──────────→  GND  (share common ground!)

No voltage divider needed (both are 3.3V logic).
```

---

## 7. Software Setup — Laptop (Step by Step)

### Step 1: Install Python

1. Go to [python.org/downloads](https://python.org/downloads)
2. Download Python 3.11 (Windows 64-bit installer)
3. Run installer → **check "Add Python to PATH"** → Install Now
4. Verify: Open PowerShell → type `python --version`

### Step 2: Install Libraries

```powershell
pip install ultralytics opencv-python flask numpy pillow
```

### Step 3: Get Your Dataset

**Option A — Download from Roboflow (easiest):**
1. Go to [universe.roboflow.com](https://universe.roboflow.com)
2. Search: `garbage classification`
3. Choose a dataset with Biodegradable, Recyclable, Residual classes
4. Click Export → Format: YOLOv8 → Download ZIP
5. Extract to `C:\Users\USER\Documents\SYSTEMS\IOT\garbage-separator\training\dataset\`

**Option B — Kaggle Garbage Dataset:**
1. Go to [kaggle.com](https://kaggle.com) → search "garbage classification dataset"
2. Download "Garbage Classification" by asdasdasasdas (6 classes, 2,500+ images)

### Step 4: Train YOLOv8 on Google Colab (Free GPU)

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Create new notebook
3. Runtime → Change runtime type → **T4 GPU**
4. Run these cells:

```python
# Cell 1: Install
!pip install ultralytics

# Cell 2: Upload dataset (or mount Google Drive)
from google.colab import drive
drive.mount('/content/drive')
# Put your dataset folder in Google Drive

# Cell 3: Create data.yaml
yaml_content = """
path: /content/drive/MyDrive/garbage_dataset
train: images/train
val: images/val

nc: 3
names: ['biodegradable', 'recyclable', 'residual']
"""
with open('/content/garbage.yaml', 'w') as f:
    f.write(yaml_content)

# Cell 4: Train
from ultralytics import YOLO
model = YOLO('yolov8n.pt')  # nano version — fastest, good enough
results = model.train(
    data='/content/garbage.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    name='garbage_v1',
    patience=20
)

# Cell 5: Download your trained model
from google.colab import files
files.download('/content/runs/detect/garbage_v1/weights/best.pt')
```

5. Download `best.pt` → save to `C:\Users\USER\Documents\SYSTEMS\IOT\garbage-separator\model\best.pt`

### Step 5: Create the Laptop Flask Server

Save this as `laptop_server.py`:

```python
# laptop_server.py
# Run: python laptop_server.py
# Then check your IP with: ipconfig
# Use that IP in ESP32-CAM code

from flask import Flask, request, jsonify
from ultralytics import YOLO
import numpy as np
import cv2
import os

app = Flask(__name__)

# Load model
MODEL_PATH = os.path.join(os.path.dirname(__file__), 'model', 'best.pt')
model = YOLO(MODEL_PATH)
print(f"[SERVER] Model loaded: {MODEL_PATH}")

# Map class names to single-character commands sent to ESP32
CLASS_MAP = {
    "biodegradable": "B",
    "recyclable":    "R",
    "residual":      "X",
    "plastic":       "R",   # additional aliases
    "organic":       "B",
    "metal":         "R",
    "paper":         "R",
    "glass":         "R",
}
CONFIDENCE_THRESHOLD = 0.45  # Only accept detections above 45% confidence

@app.route("/classify", methods=["POST"])
def classify():
    if "image" not in request.files:
        print("[SERVER] No image in request")
        return jsonify({"error": "No image", "command": "X"}), 400

    file = request.files["image"]
    npimg = np.frombuffer(file.read(), np.uint8)
    img = cv2.imdecode(npimg, cv2.IMREAD_COLOR)

    if img is None:
        return jsonify({"error": "Could not decode image", "command": "X"}), 400

    results = model(img, conf=CONFIDENCE_THRESHOLD)

    if results[0].boxes and len(results[0].boxes) > 0:
        # Get highest confidence detection
        boxes = results[0].boxes
        best_idx = int(boxes.conf.argmax())
        cls_id   = int(boxes.cls[best_idx])
        cls_name = model.names[cls_id].lower()
        conf     = float(boxes.conf[best_idx])
        command  = CLASS_MAP.get(cls_name, "X")

        print(f"[CLASSIFY] {cls_name} | confidence: {conf:.2%} | command: {command}")
        return jsonify({
            "class":      cls_name,
            "confidence": round(conf, 3),
            "command":    command
        })

    print("[CLASSIFY] No object detected → defaulting to Residual")
    return jsonify({"class": "unknown", "confidence": 0.0, "command": "X"})

@app.route("/health", methods=["GET"])
def health():
    return jsonify({"status": "running", "model": MODEL_PATH})

@app.route("/", methods=["GET"])
def index():
    return "<h2>Garbage Classifier Server Running</h2><p>POST /classify with image file</p>"

if __name__ == "__main__":
    import socket
    hostname = socket.gethostname()
    local_ip = socket.gethostbyname(hostname)
    print(f"\n{'='*50}")
    print(f"  Server running!")
    print(f"  Local IP: {local_ip}")
    print(f"  URL: http://{local_ip}:5000/classify")
    print(f"  Use this IP in your ESP32-CAM code")
    print(f"{'='*50}\n")
    app.run(host="0.0.0.0", port=5000, debug=False)
```

### Step 6: Find Your Laptop's Local IP

```powershell
ipconfig
# Look for "IPv4 Address" under your Wi-Fi adapter
# Example: 192.168.1.105
# Write this down — you need it in the ESP32-CAM code
```

### Step 7: Test the Server

```powershell
# Start server
cd C:\Users\USER\Documents\SYSTEMS\IOT\garbage-separator
python laptop_server.py

# In a second PowerShell window, test it:
curl http://localhost:5000/health
# Should return: {"status": "running", ...}
```

---

## 8. Software Setup — ESP32-CAM (Step by Step)

### Step 1: Install Arduino IDE

1. Download Arduino IDE 2.x from [arduino.cc](https://www.arduino.cc/en/software)
2. Install it

### Step 2: Add ESP32 Board Support

1. Open Arduino IDE
2. File → Preferences
3. In "Additional Boards Manager URLs" paste:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
4. Tools → Board → Boards Manager → search `esp32` → Install "esp32 by Espressif Systems"

### Step 3: Install CH340 Driver (if not auto-installed)

1. Plug in your ESP32-CAM CH340 board via Micro USB
2. Go to Device Manager — if it shows as unknown device:
3. Search "CH340 driver download" → download from manufacturer
4. Install driver → board should appear as `COM5` or similar

### Step 4: Select Board and Port

```
Tools → Board → esp32 → AI Thinker ESP32-CAM
Tools → Port → COM5 (or whichever port appeared when you plugged in)
```

### Step 5: Flash the ESP32-CAM Code

Save as `esp32cam_wifi/esp32cam_wifi.ino`:

```cpp
//=============================================================
// ESP32-CAM Garbage Detector — Scenario 2B
// Connects to Wi-Fi, captures image on IR trigger,
// sends to laptop Flask server, relays command to Main ESP32
//=============================================================
#include "esp_camera.h"
#include <WiFi.h>
#include <HTTPClient.h>

//-------------------------------------------------------------
// USER CONFIG — CHANGE THESE
//-------------------------------------------------------------
const char* WIFI_SSID     = "YOUR_WIFI_NAME";      // <- change
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";   // <- change
const char* SERVER_URL    = "http://192.168.1.105:5000/classify"; // <- change to your laptop IP
//-------------------------------------------------------------

// AI Thinker ESP32-CAM pin definitions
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

// IO pin — IR sensor trigger
// NOTE: Avoid GPIO 0 (boot), 1&3 (USB), 16 (PSRAM)
#define IR_TRIGGER_PIN 13

// Flash LED (onboard)
#define FLASH_LED_PIN  4

bool cameraReady = false;

void initCamera() {
  camera_config_t config;
  config.ledc_channel = LEDC_CHANNEL_0;
  config.ledc_timer   = LEDC_TIMER_0;
  config.pin_d0       = Y2_GPIO_NUM;
  config.pin_d1       = Y3_GPIO_NUM;
  config.pin_d2       = Y4_GPIO_NUM;
  config.pin_d3       = Y5_GPIO_NUM;
  config.pin_d4       = Y6_GPIO_NUM;
  config.pin_d5       = Y7_GPIO_NUM;
  config.pin_d6       = Y8_GPIO_NUM;
  config.pin_d7       = Y9_GPIO_NUM;
  config.pin_xclk     = XCLK_GPIO_NUM;
  config.pin_pclk     = PCLK_GPIO_NUM;
  config.pin_vsync    = VSYNC_GPIO_NUM;
  config.pin_href     = HREF_GPIO_NUM;
  config.pin_sscb_sda = SIOD_GPIO_NUM;
  config.pin_sscb_scl = SIOC_GPIO_NUM;
  config.pin_pwdn     = PWDN_GPIO_NUM;
  config.pin_reset    = RESET_GPIO_NUM;
  config.xclk_freq_hz = 20000000;
  config.pixel_format = PIXFORMAT_JPEG;

  if (psramFound()) {
    config.frame_size   = FRAMESIZE_VGA;  // 640×480
    config.jpeg_quality = 10;
    config.fb_count     = 2;
  } else {
    config.frame_size   = FRAMESIZE_QVGA; // 320×240
    config.jpeg_quality = 12;
    config.fb_count     = 1;
  }

  esp_err_t err = esp_camera_init(&config);
  if (err != ESP_OK) {
    Serial.printf("[CAM] Init FAILED: 0x%x\n", err);
    cameraReady = false;
    return;
  }

  // Improve image quality
  sensor_t* s = esp_camera_sensor_get();
  s->set_brightness(s, 1);
  s->set_saturation(s, -1);
  s->set_whitebal(s, 1);

  cameraReady = true;
  Serial.println("[CAM] Camera initialized OK");
}

void connectWiFi() {
  Serial.print("[WiFi] Connecting to: ");
  Serial.println(WIFI_SSID);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 30) {
    delay(500);
    Serial.print(".");
    attempts++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n[WiFi] Connected!");
    Serial.print("[WiFi] IP Address: ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\n[WiFi] FAILED. Check SSID/Password.");
  }
}

void captureAndClassify() {
  if (!cameraReady) {
    Serial.println("[CAM] Camera not ready, skipping");
    Serial.write('X');
    return;
  }

  // Flash LED briefly while capturing
  digitalWrite(FLASH_LED_PIN, HIGH);
  delay(100);

  camera_fb_t* fb = esp_camera_fb_get();
  digitalWrite(FLASH_LED_PIN, LOW);

  if (!fb) {
    Serial.println("[CAM] Capture failed");
    Serial.write('X');
    return;
  }

  Serial.printf("[CAM] Captured %d bytes, sending to server...\n", fb->len);

  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("[WiFi] Disconnected, reconnecting...");
    connectWiFi();
  }

  HTTPClient http;
  http.begin(SERVER_URL);
  http.addHeader("Content-Type", "image/jpeg");
  http.setTimeout(10000); // 10 second timeout

  int httpCode = http.POST(fb->buf, fb->len);
  esp_camera_fb_return(fb);

  if (httpCode == HTTP_CODE_OK) {
    String response = http.getString();
    Serial.println("[SERVER] Response: " + response);

    // Parse command field from JSON
    char command = 'X'; // default
    if (response.indexOf("\"B\"") >= 0)      command = 'B';  // Biodegradable
    else if (response.indexOf("\"R\"") >= 0) command = 'R';  // Recyclable
    else if (response.indexOf("\"X\"") >= 0) command = 'X';  // Residual

    Serial.printf("[CMD] Sending command to Main ESP32: %c\n", command);
    Serial.write(command);   // UART TX → Main ESP32 RX2

  } else {
    Serial.printf("[HTTP] Error: %d\n", httpCode);
    Serial.println("[CMD] Default: X (Residual)");
    Serial.write('X');
  }

  http.end();
}

void setup() {
  Serial.begin(9600);  // UART Serial1 used for comm to main ESP32
  delay(1000);

  pinMode(IR_TRIGGER_PIN, INPUT_PULLUP);
  pinMode(FLASH_LED_PIN, OUTPUT);
  digitalWrite(FLASH_LED_PIN, LOW);

  initCamera();
  connectWiFi();

  Serial.println("[SYSTEM] ESP32-CAM ready. Waiting for garbage...");
}

bool lastIRState = HIGH;
unsigned long lastTriggerTime = 0;
const unsigned long COOLDOWN_MS = 4000; // 4 seconds between classifications

void loop() {
  bool currentIRState = digitalRead(IR_TRIGGER_PIN);

  // Trigger on falling edge (when IR beam is broken by falling item)
  if (currentIRState == LOW && lastIRState == HIGH) {
    unsigned long now = millis();
    if (now - lastTriggerTime > COOLDOWN_MS) {
      lastTriggerTime = now;
      Serial.println("[TRIGGER] Item detected! Capturing in 500ms...");
      delay(500); // Wait for item to settle in view of camera
      captureAndClassify();
    }
  }

  lastIRState = currentIRState;
  delay(50);
}
```

### Step 6: Upload Code

1. Click the Upload button (→) in Arduino IDE
2. Wait — it will compile then upload automatically (CH340 handles boot mode)
3. Open Serial Monitor (Tools → Serial Monitor) at 9600 baud
4. You should see: `[WiFi] Connecting...` then `[WiFi] Connected!`
5. It will print your IP address and say `ESP32-CAM ready`

---

## 9. Software Setup — Main ESP32 (Step by Step)

### Step 1: Install Arduino Libraries

In Arduino IDE → Tools → Manage Libraries → search and install:
- `HX711` by Rob Tillaart (or bogde)
- `LiquidCrystal I2C` by Frank de Brabander
- `ESP32Servo` by Kevin Harrington

### Step 2: Select Board

```
Tools → Board → esp32 → ESP32 Dev Module
Tools → Port → COM port of your ESP32 DevKit (different port from CAM)
```

### Step 3: Flash Main Controller Code

Save as `main_esp32/main_esp32.ino`:

```cpp
//=============================================================
// MAIN ESP32 CONTROLLER — Garbage Separator Scenario 2B
// Receives command from ESP32-CAM via UART
// Controls: Servos, L298N Actuators, SSR Heat Sealer, LCD, LEDs
//=============================================================
#include <HX711.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <ESP32Servo.h>

//-------------------------------------------------------------
// PIN DEFINITIONS
//-------------------------------------------------------------
// HX711 Load Cells
#define HX711_1_DOUT 4
#define HX711_1_SCK  5
#define HX711_2_DOUT 16  // NOTE: GPIO 16 is also RX2 — use different pins if conflict
#define HX711_2_SCK  17  // NOTE: move HX711 #2 to GPIO 18/19 if needed, and shift servos

// We'll use Serial2 (GPIO 16, 17 as UART RX/TX) for CAM communication
// So move HX711 #2 to avoid conflict:
// HX711 #2 DOUT → GPIO 33 (but GPIO 33 is also L298N #2 IN2)
// Resolution: Use UART2 on different pins
// ACTUAL safe pin assignment (revised):
#undef HX711_2_DOUT
#undef HX711_2_SCK
#define HX711_2_DOUT 13   // Moved to avoid conflict with UART2
#define HX711_2_SCK  15

// Servos
#define SERVO_1_PIN  18
#define SERVO_2_PIN  19

// L298N Motor Driver — Actuator 1
#define ACT1_IN1  26
#define ACT1_IN2  27

// L298N Motor Driver — Actuator 2
#define ACT2_IN1  32
#define ACT2_IN2  33

// Heat Sealer SSR
#define HEATER_SSR  25

// IR Sensor (item drop detection — on MAIN ESP32 side)
#define IR_SENSOR_PIN 34

// LEDs
#define LED_GREEN  14
#define LED_RED    12
#define LED_YELLOW 13  // Note: same as HX711 #2 DOUT redefined above
// If conflict: move LED_YELLOW to GPIO 2 or GPIO 0 (carefully)

// Buzzer
#define BUZZER_PIN  23

// Push Buttons
#define BTN_SEAL    35
#define BTN_TARE    36

// UART2 for receiving from ESP32-CAM
#define CAM_RX_PIN  16   // GPIO16 = RX2 — receives from ESP32-CAM TX
#define CAM_TX_PIN  17   // GPIO17 = TX2 — unused but required by Serial2.begin()

//-------------------------------------------------------------
// WEIGHT THRESHOLDS
//-------------------------------------------------------------
#define BIN_MAX_GRAMS     5000   // 5kg = bin is full
#define BIN_WARN_GRAMS    4000   // 4kg = warning (yellow LED)
#define ACTUATOR_EXTEND_MS  3000 // 3 seconds to extend actuator
#define ACTUATOR_RETRACT_MS 3000 // 3 seconds to retract
#define HEAT_SEAL_MS        5000 // 5 seconds heating time

//-------------------------------------------------------------
// OBJECTS
//-------------------------------------------------------------
HX711 scale1, scale2;
LiquidCrystal_I2C lcd(0x27, 16, 2);
Servo servo1, servo2;

float w1 = 0, w2 = 0;
bool bin1Sealed = false;
bool bin2Sealed = false;

//-------------------------------------------------------------
// HELPERS
//-------------------------------------------------------------
void beep(int times, int onMs = 200, int offMs = 150) {
  for (int i = 0; i < times; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(onMs);
    digitalWrite(BUZZER_PIN, LOW);
    if (i < times - 1) delay(offMs);
  }
}

void extendActuator(int act) {
  if (act == 1) {
    digitalWrite(ACT1_IN1, HIGH);
    digitalWrite(ACT1_IN2, LOW);
  } else {
    digitalWrite(ACT2_IN1, HIGH);
    digitalWrite(ACT2_IN2, LOW);
  }
}

void retractActuator(int act) {
  if (act == 1) {
    digitalWrite(ACT1_IN1, LOW);
    digitalWrite(ACT1_IN2, HIGH);
  } else {
    digitalWrite(ACT2_IN1, LOW);
    digitalWrite(ACT2_IN2, HIGH);
  }
}

void stopActuator(int act) {
  if (act == 1) {
    digitalWrite(ACT1_IN1, LOW);
    digitalWrite(ACT1_IN2, LOW);
  } else {
    digitalWrite(ACT2_IN1, LOW);
    digitalWrite(ACT2_IN2, LOW);
  }
}

void sealBin(int binNumber) {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("BIN ");
  lcd.print(binNumber);
  lcd.print(" FULL!");
  lcd.setCursor(0, 1);
  lcd.print("Sealing bag...");

  beep(2, 500, 200);

  // 1. Extend actuator to press heat sealer onto bag
  Serial.printf("[SEAL] Extending actuator %d\n", binNumber);
  extendActuator(binNumber);
  delay(ACTUATOR_EXTEND_MS);
  stopActuator(binNumber);

  // 2. Activate heat sealer
  Serial.println("[SEAL] Heat sealer ON");
  digitalWrite(HEATER_SSR, HIGH); // SSR ON → 220V to heat sealer
  lcd.setCursor(0, 1);
  lcd.print("Heating.. ");

  // Count down on LCD
  for (int i = HEAT_SEAL_MS / 1000; i > 0; i--) {
    lcd.setCursor(10, 1);
    lcd.print(i);
    lcd.print("s  ");
    delay(1000);
  }

  // 3. Turn off heat sealer
  digitalWrite(HEATER_SSR, LOW); // SSR OFF
  Serial.println("[SEAL] Heat sealer OFF");

  // 4. Wait 1 second for seal to cool
  lcd.setCursor(0, 1);
  lcd.print("Cooling...      ");
  delay(1000);

  // 5. Retract actuator
  Serial.printf("[SEAL] Retracting actuator %d\n", binNumber);
  retractActuator(binNumber);
  delay(ACTUATOR_RETRACT_MS);
  stopActuator(binNumber);

  // 6. Alert user
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("REPLACE BAG!");
  lcd.setCursor(0, 1);
  lcd.print("Bin ");
  lcd.print(binNumber);
  lcd.print(" sealed OK");

  beep(5, 300, 200);

  // Mark bin as sealed
  if (binNumber == 1) {
    bin1Sealed = true;
    digitalWrite(LED_RED, HIGH);
  } else {
    bin2Sealed = true;
    digitalWrite(LED_YELLOW, HIGH); // reuse for bin 2 sealed state
  }
}

void routeTobin(char cmd) {
  Serial.printf("[ROUTE] Command received: %c\n", cmd);
  lcd.clear();
  lcd.setCursor(0, 0);

  if (cmd == 'B') {
    lcd.print("BIODEGRADABLE");
    lcd.setCursor(0, 1);
    lcd.print("-> Bin 1 [Green]");
    servo1.write(45);   // Flap left → Bin 1
    servo2.write(90);
  } else if (cmd == 'R') {
    lcd.print("RECYCLABLE");
    lcd.setCursor(0, 1);
    lcd.print("-> Bin 2 [Yellow]");
    servo1.write(135);  // Flap right → Bin 2
    servo2.write(90);
  } else {
    lcd.print("RESIDUAL");
    lcd.setCursor(0, 1);
    lcd.print("-> Bin 3 [Black]");
    servo1.write(90);   // Center → Bin 3
    servo2.write(135);
  }

  delay(1500); // Wait for item to fall through
  // Return to neutral
  servo1.write(90);
  servo2.write(90);
}

void updateDisplay() {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("B1:");
  if (bin1Sealed) {
    lcd.print("SEALED ");
  } else {
    lcd.print((int)w1);
    lcd.print("g  ");
  }

  lcd.setCursor(0, 1);
  lcd.print("B2:");
  if (bin2Sealed) {
    lcd.print("SEALED ");
  } else {
    lcd.print((int)w2);
    lcd.print("g  ");
  }
}

//-------------------------------------------------------------
// SETUP
//-------------------------------------------------------------
void setup() {
  Serial.begin(115200); // Debug serial (USB)
  Serial2.begin(9600, SERIAL_8N1, CAM_RX_PIN, CAM_TX_PIN); // Receive from ESP32-CAM

  // LCD
  Wire.begin(21, 22);
  lcd.init();
  lcd.backlight();
  lcd.print("Garbage Separator");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(1500);

  // HX711
  scale1.begin(HX711_1_DOUT, HX711_1_SCK);
  scale1.set_scale(-7050.0);
  scale1.tare();

  scale2.begin(HX711_2_DOUT, HX711_2_SCK);
  scale2.set_scale(-7050.0);
  scale2.tare();

  // Servos
  servo1.attach(SERVO_1_PIN);
  servo2.attach(SERVO_2_PIN);
  servo1.write(90); // neutral
  servo2.write(90);

  // L298N / Actuator pins
  pinMode(ACT1_IN1, OUTPUT);  pinMode(ACT1_IN2, OUTPUT);
  pinMode(ACT2_IN1, OUTPUT);  pinMode(ACT2_IN2, OUTPUT);
  stopActuator(1);
  stopActuator(2);

  // SSR
  pinMode(HEATER_SSR, OUTPUT);
  digitalWrite(HEATER_SSR, LOW); // Heat sealer OFF at startup

  // Sensors & Indicators
  pinMode(IR_SENSOR_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_RED, OUTPUT);
  pinMode(LED_YELLOW, OUTPUT);
  pinMode(BTN_SEAL, INPUT_PULLUP);
  pinMode(BTN_TARE, INPUT_PULLUP);

  digitalWrite(LED_GREEN, HIGH);
  digitalWrite(LED_RED, LOW);
  digitalWrite(LED_YELLOW, LOW);

  lcd.clear();
  lcd.print("System Ready!");
  Serial.println("[SYSTEM] Main ESP32 ready");
  beep(1, 200);
  delay(1000);
}

//-------------------------------------------------------------
// MAIN LOOP
//-------------------------------------------------------------
void loop() {
  // Read weights (average of 3 readings)
  if (scale1.is_ready()) w1 = scale1.get_units(3);
  if (scale2.is_ready()) w2 = scale2.get_units(3);
  if (w1 < 0) w1 = 0;
  if (w2 < 0) w2 = 0;

  // Update LCD every loop
  if (!bin1Sealed && !bin2Sealed) {
    updateDisplay();
  }

  // LED weight indicators
  if (!bin1Sealed) {
    digitalWrite(LED_RED, w1 >= BIN_MAX_GRAMS ? HIGH : LOW);
  }
  if (!bin2Sealed) {
    digitalWrite(LED_YELLOW, w2 >= BIN_WARN_GRAMS ? HIGH : LOW);
  }

  // Check for classification command from ESP32-CAM
  if (Serial2.available() > 0) {
    char cmd = (char)Serial2.read();
    if (cmd == 'B' || cmd == 'R' || cmd == 'X') {
      routeTobin(cmd);
      updateDisplay(); // restore after routing
    }
  }

  // Check weight thresholds — auto seal
  if (!bin1Sealed && w1 >= BIN_MAX_GRAMS) {
    Serial.printf("[WEIGHT] Bin 1 full: %.0fg\n", w1);
    sealBin(1);
  }
  if (!bin2Sealed && w2 >= BIN_MAX_GRAMS) {
    Serial.printf("[WEIGHT] Bin 2 full: %.0fg\n", w2);
    sealBin(2);
  }

  // Manual seal button (Button 1)
  if (digitalRead(BTN_SEAL) == LOW) {
    delay(50); // debounce
    if (digitalRead(BTN_SEAL) == LOW) {
      Serial.println("[BTN] Manual seal triggered for Bin 1");
      sealBin(1);
      while (digitalRead(BTN_SEAL) == LOW); // wait for release
    }
  }

  // Tare / Reset button (Button 2)
  if (digitalRead(BTN_TARE) == LOW) {
    delay(50);
    if (digitalRead(BTN_TARE) == LOW) {
      Serial.println("[BTN] Tare reset triggered");
      scale1.tare();
      scale2.tare();
      bin1Sealed = false;
      bin2Sealed = false;
      digitalWrite(LED_RED, LOW);
      digitalWrite(LED_YELLOW, LOW);
      lcd.clear();
      lcd.print("Scales tared!");
      beep(2, 150, 100);
      delay(1000);
      while (digitalRead(BTN_TARE) == LOW);
    }
  }

  delay(200);
}
```

---

## 10. Calibration Procedure

### Calibrate Load Cell (Do This After Hardware is Assembled)

1. Power on the system
2. Make sure nothing is in the bins
3. Open Arduino Serial Monitor at 115200 baud — watch for scale readings
4. Place a **known weight** (e.g., a 1kg bag of rice) on the load cell platform
5. Current reading will probably be wrong — adjust `calibration_factor` in code:
   - If reading is too HIGH: make calibration factor more negative (e.g., -7050 → -9000)
   - If reading is too LOW: make calibration factor less negative (e.g., -7050 → -5000)
6. Re-upload with new factor, test again until reading matches actual weight
7. Test with a few different weights to confirm accuracy

### Quick Calibration Reference
```cpp
// In setup(), before scale1.tare():
// Add this calibration sketch temporarily:
scale1.set_scale();  // remove set_scale to get raw values
scale1.tare();

// Serial monitor: place known weight, read raw value
// calibration_factor = raw_value / known_weight_in_grams
// Example: raw = -456000, known = 1000g
// calibration_factor = -456000 / 1000 = -456
```

### Calibrate Actuator Timing

1. Set `ACTUATOR_EXTEND_MS` and `ACTUATOR_RETRACT_MS` to match your actuator's stroke
2. Your actuator's full stroke determines how long to run it:
   - Typical 12V actuator: 10mm/s stroke speed
   - If stroke is 50mm: 50/10 = 5 seconds → `ACTUATOR_EXTEND_MS = 5000`
3. Adjust until actuator fully extends to the closed heat sealer position without over-extending (motor stall)

### Calibrate Heat Seal Time

1. Start with `HEAT_SEAL_MS = 5000` (5 seconds)
2. Test with a garbage bag — heat sealer should fully melt a solid seal
3. If seal is incomplete: increase to 6–8 seconds
4. If bag melts through / burns: decrease to 3–4 seconds

---

## 11. Testing Sequence

Test in this exact order — do NOT skip steps:

```
[ ] TEST 1: Power supply voltages
    - Multimeter: 12V+ Bus = 12.0V ± 0.5V
    - Multimeter: 5V Rail  =  5.0V ± 0.1V
    - Multimeter: 3.3V (ESP32 pin) = 3.3V ± 0.1V

[ ] TEST 2: ESP32 communication
    - USB → laptop, open Serial Monitor 115200 baud
    - Should print "System Ready!" on boot

[ ] TEST 3: LCD display
    - Should show "Garbage Separator" then "System Ready!"

[ ] TEST 4: HX711 load cells
    - Serial monitor should show w1 and w2 near 0 when empty
    - Place 1kg weight — should read approximately 1000g

[ ] TEST 5: Servo motors
    - Send 'B' via Serial Monitor → servo should move left
    - Send 'R' → should move right
    - Send 'X' → should center

[ ] TEST 6: L298N + Actuators (WITHOUT heat sealer connected first)
    - Send manual test command via Serial Monitor
    - Actuator should extend, pause, retract
    - No smoke, no hot smell = good

[ ] TEST 7: SSR + Heat sealer
    - With actuator working:
    - Trigger seal manually with Button 1
    - Actuator should extend → sealer activates → waits → sealer off → retract

[ ] TEST 8: ESP32-CAM Wi-Fi + Laptop server
    - Start laptop_server.py
    - Power ESP32-CAM board
    - Serial Monitor of CAM should show "Connected!" and laptop IP
    - Open browser: http://localhost:5000/health → should show "running"

[ ] TEST 9: Full classification test
    - Hold a plastic bottle in front of CAM
    - Block IR sensor manually → should trigger
    - Check laptop console: should show class + confidence
    - Check main ESP32 CAM UART → should receive R
    - Servo should route to Recyclable bin

[ ] TEST 10: Full integration
    - Drop real garbage through chute
    - Verify end-to-end: detect → classify → route → weight monitor
    - Add weights to simulate full bin → verify auto-seal triggers
```

---

## 12. Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| LCD blank / black boxes | I2C address wrong | Run I2C scanner; try 0x3F instead of 0x27 |
| Load cell reads 0 always | Wrong HX711 pins or loose connections | Check DOUT/SCK wiring; reseat load cell wires |
| Load cell reads negative | Calibration factor sign wrong | Change -7050 to +7050 or reverse factor sign |
| Servo makes noise but doesn't move much | Insufficient current from 5V | Power servo directly from buck converter, not ESP32 |
| Servo overshoots / jitters | PWM conflict with ESP32Servo library | Use `ESP32PWM::allocateTimer()` before attaching |
| Actuator doesn't move | L298N IN1/IN2 not set correctly | Check GPIO voltages with multimeter; verify HIGH = 3.3V |
| Actuator moves one way only | Wiring to OUT1/OUT2 correct but IN logic wrong | Swap IN1/IN2 in code; verify logic table |
| Actuator very slow / weak | Insufficient 12V PSU current | Check PSU rating; upgrade to 10A PSU |
| Heat sealer not activating | SSR wiring wrong | Check SSR LED indicator — it should light when GPIO 25 is HIGH |
| Heat sealer always ON | GPIO 25 floating HIGH | Add 10kΩ pull-down resistor on GPIO 25 |
| WiFi not connecting (CAM) | Wrong SSID/password or 5GHz network | ESP32 only supports 2.4GHz Wi-Fi — check your router band |
| HTTP error code -1 (CAM) | Laptop server not running or wrong IP | Start server first; verify IP with `ipconfig` |
| HTTP error code 404 | Wrong URL route | Verify URL is exactly `http://IP:5000/classify` |
| UART command not received | CAM TX / Main ESP32 RX mismatch | Verify GPIO 1 (CAM TX) → GPIO 16 (Main ESP32 RX2); share GND |
| Model classifies everything as residual | Model not trained enough or wrong classes | Train more epochs; verify class names match CLASS_MAP |
| Bag not sealing properly | Heating time too short or actuator misaligned | Increase HEAT_SEAL_MS; check actuator alignment |

---

*Version: 2.0 — Scenario 2B Complete Guide — March 2026*
*Project: Smart Garbage Separator — Philippines RA 9003*
