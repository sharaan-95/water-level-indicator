# ESP32 Water Level Indicator

## Project Overview
An IoT-based Water Level Indicator and Automatic Pump Control System developed using ESP32.

The system monitors water levels using an ultrasonic sensor and automatically controls a water pump based on predefined water level thresholds.

## Features
- Real-time water level monitoring
- Ultrasonic distance measurement using HC-SR04
- Automatic water pump control
- 16x2 I2C LCD display
- Three-level LED indication
- Buzzer alert when the tank is full
- Blynk IoT integration
- Sensor error detection
- Automatic pump control with hysteresis

## Components Used
- ESP32 Development Board
- HC-SR04 Ultrasonic Sensor
- 16x2 I2C LCD
- Relay Module
- Water Pump
- LEDs
- Buzzer
- Connecting Wires

## Software and Libraries
- Arduino IDE
- ESP32 Arduino Core
- Blynk Library
- LiquidCrystal_I2C Library

## Working Principle
The ultrasonic sensor measures the distance between the sensor and the water surface. The ESP32 calculates the water level percentage and displays it on the LCD.

Based on the measured level, the system automatically controls the water pump and provides visual and audio alerts.

## Project Status
Developed – ESP32-based prototype.

## Author
Sharaan
