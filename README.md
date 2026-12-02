
# Wearable health monitoring system

An ESP8266-based wearable monitoring prototype that integrates physiological and environmental sensors, motion-based step estimation, an OLED display, wireless data communication and a conversational AI interface. 
The embedded controller acquires readings from multiple sensor modules over a shared I²C bus, presents selected measurements locally, and transmits telemetry to a Node.js dashboard. 
The dashboard provides text- and voice-based interaction, with user questions contextualized using the latest available sensor readings through the Google Gemini API.

The project is documented in two implementation stages:

- **Part 1: Health monitoring system + dashboard:** sensor interfacing, firmware, wireless telemetry, dashboard and AI-assisted interaction.
- **Part 2: Custom PCB:** KiCad schematic and two-layer PCB design, module interfaces, battery charging, protection and regulated power distribution. The PCB is designed to host a NodeMCU ESP8266 development board and plug-in sensor/display modules. It is not a bare ESP8266 RF-module design.

---

# Part 1: Health monitoring system + dashboard

## 1. System Architecture

The system is organized into three functional layers:

1. **Sensor interfacing:** the ESP8266 interfaces with the MAX30100, MPU6050, BMP180 and OLED modules over I²C. Firmware handles sensor initialization, measurement updates, step-count estimation, time synchronization and display rendering.
2. **Backend:** the ESP8266 connects to a Wi-Fi network and sends sensor telemetry to a Node.js/Express server using HTTP requests with JSON payloads.
3. **Dashboard and AI interface:** the web dashboard displays the latest received sensor payload and provides text/voice input. The backend combines a user question with the latest sensor values and submits the contextual prompt to Google Gemini.

## 2. Components
- ESP8266
- MAX30100 (Heart Rate & SpO2 Sensor)
- MPU6050 (Accelerometer for Step Detection)
- BMP180 (Temperature & Pressure Sensor)
- SSD1306 OLED Display

The sensor modules and OLED share the I²C bus. The firmware initializes the bus using the selected NodeMCU board's default `Wire` pin mapping. Confirm the pin mapping, supply voltage and I²C addresses of the actual breakout modules when assembling the hardware.

## 3. Firmware

The firmware is developed in Arduino C++ for the ESP8266 platform. Its current functions include:

- Initializing the MAX30100, MPU6050, BMP180 and OLED modules.
- Updating the MAX30100 pulse-oximeter library and reading its heart-rate and SpO₂ estimates.
- Reading MPU6050 acceleration values and converting them to acceleration in g.
- Calculating acceleration magnitude from the three axes.
- Detecting a potential step from acceleration-magnitude peaks, with a 300 ms debounce interval to reduce duplicate counts.
- Reading temperature and atmospheric pressure from the BMP180.
- Synchronizing date and time using an NTP server.
- Rendering selected sensor readings, date and time on the OLED.
- Sending telemetry to the backend as JSON over Wi-Fi.
- Accepting a text query through the Serial Monitor and forwarding it to the backend AI endpoint.

### Telemetry currently transmitted

The firmware currently sends the following fields to `POST /data`: (illustrative)

```json
{
  "heartRate": 0,
  "spo2": 0,
  "temperature": 0,
  "steps": 0,
  "time": "HH:MM:SS"
}
```

## 4. Dashboard and Backend

The backend uses Node.js and Express to receive telemetry, provide the latest payload to the dashboard and handle AI requests.

| Method | Endpoint | Function |
|---|---|---|
| `POST` | `/data` | Receives the latest sensor JSON from the ESP8266 |
| `GET` | `/data` | Returns the latest in-memory sensor payload |
| `POST` | `/ask-ai` | Combines the submitted question with the latest sensor data and requests a Gemini response |
| `GET` | `/last-ai` | Returns the most recent AI response |

The backend maintains the latest sensor payload in process memory. It does not currently provide persistent storage or historical sensor records.

### AI-assisted interaction

When a user submits a question, the backend constructs a prompt containing the latest available heart-rate, SpO₂, temperature, step-count and time values. The prompt and question are sent to the configured Google Gemini model, and the generated response is returned to the dashboard.

## 5. Tech Stack

- **Firmware:** Arduino C++, ESP8266 Arduino Core
- **Sensor communication:** I²C (`Wire`)
- **Network communication:** Wi-Fi, HTTP and JSON
- **Backend:** Node.js, Express
- **AI service:** Google Gemini API (`@google/generative-ai`)
- **Frontend:** HTML, CSS and JavaScript
- **Voice interface:** Browser Web Speech API
- **Time synchronization:** NTP
- **Embedded development environment:** Arduino IDE


# Part 2 — PCB Development

<img width="743" height="563" alt="image" src="https://github.com/user-attachments/assets/63ee5928-c0c8-4789-81a2-dc189914d6cb" />


## 7. PCB Overview

A custom two-layer PCB was designed in KiCad to consolidate the controller and sensor-module connections and provide a dedicated battery power subsystem. The board uses headers for the NodeMCU ESP8266 development board and the individual sensor/display modules.

| Parameter | Design specification |
|---|---|
| EDA software | KiCad |
| PCB type | Two-layer |
| Board dimensions | 76 mm × 57 mm |
| Board thickness | 1.6 mm |
| Controller interface | NodeMCU ESP8266 CP2102 module headers |
| Sensor/display interfaces | Plug-in module headers |
| Charging input | USB-C receptacle |
| Battery connection | JST-PH 2-pin |
| Battery | Single-cell Li-ion/LiPo |
| Regulated logic rail | 3.3 V |
| Fabrication outputs | Gerber and drill files |

The board is intended to accept the NodeMCU development board as a complete module. The ESP8266 module's RF, USB-to-serial and onboard support circuitry are therefore retained on the NodeMCU rather than recreated as a bare-chip design on the custom PCB.

## 8. Module Interfaces

The PCB provides header interfaces for:

- NodeMCU ESP8266 CP2102 development board.
- MAX30100 pulse-oximeter module.
- MPU6050 / GY-521 accelerometer module.
- BMP180 pressure and temperature module.
- 0.96-inch OLED display module.

The sensor and display modules use the shared I²C interface defined by the system wiring. The custom board provides the physical interconnection and power distribution for these plug-in modules.

## 9. Power Management and Battery Subsystem

The custom PCB incorporates a single-cell lithium-ion battery power subsystem with USB-C charging, battery protection and 3.3 V regulation.

### USB-C input and charging

- USB-C receptacle provides the charging input.
- CC resistors are included on the USB-C interface.
- TP4056 charging controller is used for single-cell Li-ion charging.
- Red and green LEDs provide charge/status indication.

### Battery protection

- AP9101CK battery protection controller.
- Two AO3400A MOSFETs in the battery protection path.
- JST-PH 2-pin connector for the single-cell battery.

### Regulation and power switching

- AP2112K-3.3 LDO provides the 3.3 V logic supply.
- SPDT slide switch is included in the battery/power path.
- Supporting passive components provide the required circuit connections and local decoupling.

The power architecture is divided into charging, battery protection, switching and regulated logic-supply functions. The exact operating limits depend on component selection, passive values, layout and the connected load; consult the relevant component datasheets when reviewing or assembling the board.



