# MEMO — Desktop Reminder Display

A compact Wi-Fi desktop reminder and deadline tracker built with a custom PCB, Seeed Studio XIAO ESP32-C3, and a 128 × 64 OLED display.

<img width="289" height="284" alt="image" src="https://github.com/user-attachments/assets/277a6ad3-cd80-407b-b1a2-ee0b13fc86ea" />


## Overview

MEMO is a desktop device that keeps track of upcoming deadlines. It displays reminders, due dates, and time remaining, using Wi-Fi to keep the clock updated.

## Features

- Displays reminders and due dates
- Tracks time remaining until deadlines
- Syncs time over Wi-Fi using NTP
- Three buttons for navigation
- RGB LED for deadline status

## Hardware

## Hardware

MEMO uses a Seeed Studio XIAO ESP32-C3 to control the display, buttons, and LED.

### Components & Bill of Materials

All prices are in CAD.

| Component                          | Qty Used | Qty Purchased | Purpose                            | Supplier  | Cost       | Total  |
| ---------------------------------- | -------- | ------------- | ---------------------------------- | --------- | ---------- | ------ |
| Seeed Studio XIAO ESP32-C3         | 1        | 1             | Main microcontroller               | RobotShop | $8.50      | $8.50  |
| 0.96" Grove OLED Display (SSD1315) | 1        | 1             | Displays reminders and information | RobotShop | $7.86      | $7.86  |
| Triple Output RGB LED              | 1        | 1             | Visual status notifications        | RobotShop | $3.29      | $3.29  |
| 330 Ω Resistors                    | 3        | 1 (20-pack)   | Limit RGB LED current              | RobotShop | $1.79/pack | $1.79  |
| Mini Push Button Switches          | 3        | 3             | Reminder navigation and selection  | RobotShop | $0.71      | $2.13  |
| Custom PCB                         | 1        | 1             | Connects all components            | JLCPCB    | $5.58      | $5.58  |
| Total                              | 10       |               |                                    |           |            | $29.15 |


### Purchase Links

- [PCB Board — JLCPCB](https://cart.jlcpcb.com/quote?stencilLayer=2\&stencilWidth=100\&stencilLength=100\&stencilCounts=5\&plateType=1\&utm_source=chatgpt.com)
- [RGB LED — RobotShop](https://ca.robotshop.com/products/sfe-triple-output-led-rgb?utm_source=chatgpt.com)
- [330 Ω Resistors — RobotShop](https://ca.robotshop.com/products/resistor-330-ohm-1-4-watt-pth-20pk?utm_source=chatgpt.com)
- [Mini Push Button Switches — RobotShop](https://ca.robotshop.com/products/sfe-mini-push-button-switch?utm_source=chatgpt.com)
- [Seeed Studio XIAO ESP32-C3 — RobotShop](https://ca.robotshop.com/products/seeedstudio-xiao-esp32c3-tiny-mcu-w-wi-fi-ble?utm_source=chatgpt.com)
- [Grove OLED Display — RobotShop](https://ca.robotshop.com/products/seeedstudio-grove-oled-yellow-blue-display-096-in-ssd1315-v10?utm_source=chatgpt.com)

## PCB Design

The PCB was designed in KiCad, with all the components arranged around the XIAO ESP32-C3. The OLED uses I²C, while the buttons and RGB LED connect directly to the microcontroller's GPIO pins.

### Pin Configuration

| Component | Function | XIAO Pin | GPIO |
|---|---|---|---|
| OLED | SDA | D5 | GPIO7 |
| OLED | SCL | D4 | GPIO6 |
| RGB LED | Red | D1 | GPIO3 |
| RGB LED | Green | D2 | GPIO4 |
| RGB LED | Blue | D3 | GPIO5 |
| UP Button | Input | D6 | GPIO21 |
| DOWN Button | Input | D7 | GPIO20 |
| SELECT Button | Input | D10 | GPIO10 |

### PCB Images

<img width="401" height="206" alt="image" src="https://github.com/user-attachments/assets/65fe6ed7-03f3-47d5-9f0c-c5781ee60601" />

<img width="229" height="205" alt="image" src="https://github.com/user-attachments/assets/bea8aa74-7824-4743-9e63-656ee8a368c7" />


## Controls

MEMO uses three physical push buttons to navigate through the reminder list.

| Button | Function |
|---|---|
| UP | Move to the previous reminder |
| DOWN | Move to the next reminder |
| SELECT | Mark the selected reminder as completed or incomplete |

The reminder list loops around, so you can cycle through it continuously.

## RGB LED Status Indicators

The RGB LED acts as a visual reminder. 
| LED Colour | Meaning |
|---|---|
| Green | More than 24 hours remaining |
| Blue | Less than 24 hours remaining |
| Red | Reminder is overdue |
| Off | Reminder has been completed |

The LED also displays blue while it waits for a valid time synchronization.

## Firmware

The firmware was written in C++ using Arduino IDE for the Seeed Studio XIAO ESP32-C3.

### Libraries

The following libraries and built-in ESP32 features are used:

| Library | Purpose |
|---|---|
| `WiFi.h` | Connects the ESP32-C3 to Wi-Fi |
| `Wire.h` | Handles I²C communication with the OLED |
| `time.h` | Provides time conversion and deadline calculations |
| `Adafruit_GFX` | Provides graphics and text functionality |
| `Adafruit_SSD1306` | Controls the OLED display |

### How It Works

1. **Reminders**: Stored in a C++ array with their titles, due dates, and completion status.
2. **Time Sync**: Connects to Wi-Fi and gets the current time from an NTP server.
3. **Countdown**: Compares the current time with each deadline.
4. **Display**: Updates the OLED with the selected reminder and its status.
5. **Controls**: Reads button presses to switch reminders or mark them complete.
6. **LED**: Changes colour based on the selected reminder's deadline.

## Setting Up the Firmware

To upload the firmware to your own MEMO board:

1. Install [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the ESP32 board package and select the Seeed Studio XIAO ESP32-C3.
3. Install the Adafruit GFX and Adafruit SSD1306 libraries through the Arduino Library Manager.
4. Open the MEMO firmware file.
5. Enter your Wi-Fi credentials in the following section:

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
```

6. Check that the GPIO definitions match your PCB connections.
7. Connect the XIAO ESP32-C3 to your computer and select the correct port.
8. Compile and upload the firmware.

## Current Limitations and Future Improvements

Some things I'd like to improve in future versions:

- Add reminders directly through the device.
- Save reminders and completion status after restarting.
- Improve offline timekeeping.
- Add more display layouts and LED options.
  
## Summary

MEMO combines custom PCB design and Arduino programming into a small desktop reminder device. It uses Wi-Fi, an OLED display, buttons, and an RGB LED to make keeping track of deadlines easier. 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/7e362c4c-c3c7-43bc-862b-06fdb6f7b5b9" />
