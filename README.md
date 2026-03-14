**Project Overview**

This project presents an IoT-based LPG Gas Leakage Detection System designed to improve safety in homes and industries. The system uses an MQ2 gas sensor to detect harmful gases such as LPG, methane, propane, and smoke. When gas levels exceed a safe threshold, the system immediately alerts users through a buzzer, LED indicators, LCD display, and a smartphone dashboard using the Blynk IoT platform.

The device continuously monitors gas concentration and sends real-time data to the Blynk cloud server, allowing users to monitor the system remotely using a mobile application.

**Features**

Real-time gas leakage detection

LCD display showing gas levels

Smartphone monitoring via Blynk dashboard

Audible alarm using buzzer

LED indicators for safety status

WiFi-based IoT monitoring

Threshold-based gas alert system


**Hardware Components**

Arduino UNO WiFi Rev2

MQ2 Gas Sensor

LCD Display (I2C Interface)

Buzzer

LED Indicators

Breadboard

Jumper Wires

5V Power Supply

Smartphone with Blynk Application

**Software Requirements**

Arduino IDE

Blynk Library

WiFiNINA Library

MQ2 Sensor Library

LiquidCrystal_I2C Library

Blynk Mobile Application (Android/iOS)

**System Architecture**

The system works by collecting gas concentration data from the MQ2 sensor connected to the Arduino board. The Arduino processes the sensor data and displays the gas level on the LCD screen. If the gas level exceeds the predefined threshold, the system activates a buzzer and LED warning system.

At the same time, the Arduino sends the sensor data to the Blynk Cloud Server, which updates the Blynk mobile dashboard in real-time. This enables users to monitor gas levels remotely.

**Working Principle**

The MQ2 sensor continuously monitors gas concentration in the environment.

The Arduino reads analog values from the gas sensor.

The sensor readings are converted into gas percentage values.

If the gas level exceeds the safety threshold:

Buzzer alarm is triggered

LED warning indicator turns ON

LCD displays DANGER

If gas levels remain normal:

Green LED remains ON

LCD displays NORMAL

Sensor readings are sent to the Blynk dashboard for remote monitoring.

**Project Structure**
iot-gas-leakage-detection-system
│
├── gas_leakage_detector.ino
├── README.md
├── report.pdf
│
├── images
│   ├── circuit_diagram.png
│   ├── prototype.jpg
│   ├── lcd_display.jpg
│   └── blynk_dashboard.png

**Applications**

Home gas leakage monitoring

Industrial gas safety systems

Smart home automation

Fire safety systems

Environmental monitoring

**Advantages**

Low-cost safety solution

Real-time monitoring

Remote access via smartphone

Easy installation and setup

Compact and portable design

**Limitations**

MQ2 sensor may show cross-sensitivity with other gases

Requires calibration for accurate readings

Limited lifespan of gas sensor

Depends on WiFi connectivity

**Future Improvements**

GSM-based SMS alert system

Cloud data storage and analytics

PCB-based hardware design

Integration with multiple gas sensors

AI-based predictive gas monitoring

**Dashboard Example**

Blynk mobile dashboard allows users to monitor gas levels in real-time and receive alerts when gas leakage is detected.

**Author

Jumma Mohammad

Email: jummamohammad477@gmail.com

LinkedIn: https://linkedin.com/in/jumma-mohammad

GitHub: https://github.com/jumma786**

**Tags**

Arduino IoT MQ2 Sensor Gas Detection Blynk Embedded Systems Smart Home






