# AI powered Smartwatch
ESP8266 based low power smartwatch— combining real-time health & environmental monitoring with voice-enabled AI assistance at the web dashboard.

## Features

- **Health & Environmental Monitoring**  
  - Heart rate and blood oxygen (SpO2) 
  - Step counter (accelerometer-based)  
  - Temperature and atmospheric pressure  
  - Real-time visualization on a compact SSD1306 OLED display (date, time, health stats, environmental readings)

- **AI-Powered Chatbot**  
  - Voice-enabled intelligent responses using **Google Gemini API**  
  - Connected dashboard shows live sensor readings and chat interface

- **Hardware**  
  - ESP8266 microcontroller 
  - Custom prototyping (breadboard → potential PCB layout)  
  - Multi-sensor integration with Embedded C firmware

- ## Components
- ESP8266  
- MAX30100 (Heart Rate & SpO2 Sensor)  
- MPU6050 (Accelerometer for Step Detection)  
- BMP180 (Temperature & Pressure Sensor)  
- SSD1306 OLED Display  

- ## Tech Stack
- **Firmware:** Embedded C/C++ (Arduino IDE)  
- **Connectivity:** Wi-Fi (ESP8266)  
- **AI Integration:** Google Gemini API  
- **Interface:** Web dashboard with voice-enabled chatbot
