# 📱 Control a Device from Your Phone Using Blynk – IoT Project

<p align="center">
  <img src="Images/project_setup.jpg" alt="Blynk IoT Device Control Project" width="600">
</p>

<p align="center">
  <b>Controlling an LED or Relay Wirelessly Using a Smartphone and Blynk IoT Platform</b>
</p>

---

## 📌 Project Overview

This project demonstrates how to control an electronic device, such as an LED or relay, remotely using a smartphone through the **Blynk IoT Platform**.

An ESP32 connects to a Wi-Fi network and communicates with the Blynk cloud platform. Using the Blynk mobile application, users can turn an LED or relay ON and OFF from their smartphones.

This project introduces the fundamentals of **Internet of Things (IoT), wireless communication, cloud connectivity, and smartphone-based device control.**

---

## 🎯 Project Objectives

- Interface an LED or relay with ESP32.
- Connect ESP32 to a Wi-Fi network.
- Configure the Blynk IoT platform.
- Control an electronic device using a smartphone.
- Establish communication between hardware and the Blynk cloud.
- Understand remote device control using IoT technology.

---

## 🧰 Components Required

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |
| Smartphone | 1 |
| Wi-Fi Connection | 1 |

**Optional:** A relay module can be used instead of an LED to control suitable external devices.

---

## 🔌 Circuit Connections

### LED with ESP32

| Component Pin | ESP32 Connection |
|---|---|
| LED Anode (+) | GPIO 2 through 220Ω resistor |
| LED Cathode (-) | GND |

**Note:** If using a relay module, connect its input pin to a suitable ESP32 GPIO and follow the relay module's voltage and wiring specifications.

---

## ⚙️ Software and Tools Required

- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- Blynk Mobile Application
- Blynk Library for Arduino
- Wi-Fi Library

---

## 📱 Blynk IoT Setup

1. Visit [Blynk IoT](https://blynk.io/) and create an account.
2. Log in to the Blynk Console.
3. Create a new template.
4. Select ESP32 as the hardware and Wi-Fi as the connection type.
5. Create a Datastream using Virtual Pin V0.
6. Set the Datastream type to Integer with a minimum value of 0 and maximum value of 1.
7. Create a new device using the template.
8. Copy the Blynk Template ID, Template Name, and Auth Token.
9. Install the Blynk IoT mobile application.
10. Add a Button widget to the mobile dashboard and connect it to Virtual Pin V0.
11. Configure the button in Switch mode.

---

## 💻 Arduino Code

```cpp
#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Device Control"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

// Wi-Fi credentials
char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";

// LED pin
#define LED_PIN 2

// Receive button value from Blynk
BLYNK_WRITE(V0)
{
  int buttonState = param.asInt();

  digitalWrite(LED_PIN, buttonState);

  Serial.print("LED State: ");
  Serial.println(buttonState ? "ON" : "OFF");
}

void setup()
{
  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop()
{
  Blynk.run();
}
```

**Note:** Replace the Template ID, Template Name, Auth Token, and Wi-Fi credentials with your actual details before uploading the code.

---

## 📲 Working with the Blynk Mobile App

- Open the Blynk mobile application.
- Select your ESP32 device.
- Open the device dashboard.
- Press the ON button to turn ON the LED.
- Press the OFF button to turn OFF the LED.
- The ESP32 receives the command through the Blynk cloud and controls the connected device.

---

## 📊 Expected Output

| Mobile App Button | Device Status |
|---|---|
| ON | LED Turns ON |
| OFF | LED Turns OFF |

### Serial Monitor Output

```text
LED State: ON
LED State: OFF
LED State: ON
LED State: OFF
```

---

## 🔄 Working Principle

1. The ESP32 connects to the internet through Wi-Fi.
2. The ESP32 establishes communication with the Blynk cloud.
3. The user operates the ON/OFF button in the Blynk mobile application.
4. The selected button state is transmitted to the ESP32 through a Blynk virtual pin.
5. The ESP32 processes the received command.
6. The connected LED or relay switches ON or OFF accordingly.

---

## 📚 Key Learning Outcomes

- ESP32 programming using Arduino IDE.
- Blynk IoT platform configuration.
- Wi-Fi communication.
- Virtual pin and datastream configuration.
- Smartphone-based device control.
- IoT cloud communication.
- Remote hardware automation.

---

## 🚀 Applications

- Smart home automation.
- Wireless LED control.
- Remote electrical device switching.
- Smart lighting systems.
- IoT-based home appliances.
- Remote monitoring and control systems.

---

## 🔮 Future Improvements

- Control multiple LEDs using different Blynk buttons.
- Add relay modules for suitable appliance control.
- Monitor device status through the mobile application.
- Integrate temperature and humidity sensors.
- Develop a complete smart home automation system.

---

## 🏁 Conclusion

This project successfully demonstrates how to control an electronic device remotely using an ESP32 and the Blynk IoT platform.

By completing this project, I gained practical knowledge of Wi-Fi communication, IoT cloud connectivity, smartphone-based device control, and embedded systems programming.

**This project is a step toward developing smart home automation and connected IoT applications.**

---

## 👨‍💻 Author

**Electronics & Embedded Systems Project**

⭐ If you find this project useful, consider giving this repository a star!
