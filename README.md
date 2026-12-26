# Automatic-Irrigation-System
- Use ESP32 microcontroller to interface with peripheral devices such as soil moisture sensor, alarm LED, water pump, temperature and humidity sensor and OLED LCD display.
- Use the Adafruit server to update and monitor the watering process. 
- Contributing members: 3
- Video Demo: https://youtu.be/PwaqDBN9WGU

## Setup

1. Copy `secrets.example.h` to `secrets.h`.
2. Fill in your Wi-Fi name and password, and your [Adafruit IO](https://io.adafruit.com) username and key. Git ignores `secrets.h`, so it is never committed.
3. Build `SourceCode.c` for the ESP32 as an Arduino C++ sketch, with the libraries listed at the top of the file.
