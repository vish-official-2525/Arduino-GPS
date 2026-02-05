# Arduino GPS Project 🚀

## 📌 Overview

This project demonstrates how to interface a GPS module with an Arduino to read real-time location data such as latitude and longitude. It is a beginner-friendly project that can be expanded into vehicle tracking, navigation, drone positioning, and IoT-based location systems.

The project uses a GPS module (NEO-6M recommended) and the TinyGPS++ library to extract and display coordinates via the Serial Monitor.

---

## 🎯 Features

* Real-time GPS location tracking
* Displays latitude and longitude
* Easy to build and expand
* Compatible with Arduino Uno, Nano, and Mega
* Can be extended for:

  * Vehicle tracking
  * Route logging
  * GSM-based SMS location sharing
  * IoT cloud tracking

---

## 🧰 Hardware Requirements

* Arduino Uno / Nano / Mega
* GPS Module (NEO-6M recommended)
* Jumper wires
* USB cable
* Computer with Arduino IDE

### Optional Add-ons

* LCD Display (16x2 / I2C)
* SD Card Module (for data logging)
* GSM Module (SIM800/SIM900)
* ESP8266 (for IoT tracking)

---

## 🔌 Wiring Diagram

| GPS Module Pin | Arduino Pin |
| -------------- | ----------- |
| VCC            | 5V          |
| GND            | GND         |
| TX             | D4          |
| RX             | D3          |

> Note: TX of GPS connects to RX of Arduino and RX of GPS connects to TX of Arduino (via SoftwareSerial).

---

## 📥 Software Requirements

* Arduino IDE
* TinyGPS++ Library

### Install Library

1. Open Arduino IDE
2. Go to **Sketch → Include Library → Manage Libraries**
3. Search for **TinyGPS++**
4. Install it

---

## 💻 Arduino Code

```cpp
#include <TinyGPS++.h>
#include <SoftwareSerial.h>

TinyGPSPlus gps;
SoftwareSerial ss(4, 3); // RX, TX

void setup()
{
  Serial.begin(9600);
  ss.begin(9600);
  Serial.println("GPS Started...");
}

void loop()
{
  while (ss.available() > 0)
  {
    gps.encode(ss.read());

    if (gps.location.isUpdated())
    {
      Serial.print("Latitude: ");
      Serial.println(gps.location.lat(), 6);

      Serial.print("Longitude: ");
      Serial.println(gps.location.lng(), 6);

      Serial.println("-------------------");
    }
  }
}
```

---

## 🧪 How to Test

1. Connect the GPS module to Arduino.
2. Upload the code to the board.
3. Open Serial Monitor.
4. Set baud rate to **9600**.
5. Take the GPS module outdoors for better satellite signal.
6. Wait 30–60 seconds for the first satellite lock.

You should start seeing output like:

```
Latitude: 28.6139
Longitude: 77.2090
```

---

## 🛰️ How It Works

* The GPS module receives signals from satellites.
* It sends NMEA data to Arduino via serial communication.
* TinyGPS++ decodes the data.
* Arduino prints the coordinates in the Serial Monitor.

---

## ⚠️ Troubleshooting

### No Data Showing

* Move outdoors
* Check wiring connections
* Wait a few minutes for satellite lock

### Random Symbols in Serial Monitor

* Ensure baud rate is set to **9600**

### GPS LED Blinking

* GPS is searching for satellites (normal behavior)

---

## 📈 Future Improvements

You can upgrade this project by adding:

* 📍 GSM module to send location via SMS
* 🌐 ESP8266 to upload location to cloud
* 💾 SD card to store location history
* 🧭 LCD to display coordinates
* 🚗 Vehicle tracking system
* 🚁 Drone navigation support

---

## 📂 Project Structure

```
Arduino-GPS-Project/
│
├── Arduino_GPS.ino
├── README.md
└── images/ (optional)
```

---

## 👨‍💻 Author

**Vishal Kumar**

Embedded Systems | Arduino | AI | IoT Developer

---

## 📜 License

This project is open-source and available under the MIT License.

---

## ⭐ Support

If you like this project:

* Star this repository ⭐
* Share with others
* Contribute improvements

---
