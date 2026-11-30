# ESP32 Wi-Fi Connection Using Static IP Address

## Objective
This project connects an ESP32 to Wi-Fi in Station (STA) mode using a manual Static IP address instead of DHCP, and shows the network settings in the Serial Monitor.

## Hardware and Simulation Setup
- **Microcontroller:** ESP32 DevKit V1 (`esp32dev`)
- **Framework:** Arduino
- **Tools Used:** VS Code, PlatformIO, and Wokwi Simulator

## Wi-Fi and Static IP Configuration
- **SSID:** `Wokwi-GUEST`
- **Password:** `""` (empty)
- **Static IP Address:** `192.168.1.200`
- **Gateway:** `192.168.1.1`
- **Subnet Mask:** `255.255.255.0`
- **Primary DNS:** `8.8.8.8`

## How to Run the Project
1. Open the project folder in VS Code with PlatformIO and Wokwi installed.
2. Build the code using PlatformIO (`Build`).
3. Start the Wokwi simulation using `diagram.json` and `wokwi.toml`.
4. Open the Serial Monitor at `115200` baud to see the connection and IP details.

## Expected Output
```text
Connecting to WiFi...
WiFi Connected Successfully!
Network Configuration:
IP Address: 192.168.1.200
Gateway: 192.168.1.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8