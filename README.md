# Bionic Arm

A bionic hand control system powered by ESP32 microcontroller, offering two distinct control methods: muscle sensor (EMG) input and web-based interface control.

## Features

### 🦾 Muscle Input Control (EMG)
- Real-time muscle contraction detection using EMG sensors
- Automatic servo actuation based on muscle signals
- Threshold-based hand open/close control
- Serial monitoring for debugging

### 🌐 Web-Based Control
- WiFi access point for wireless control
- Intuitive web interface for finger control
- Individual finger control with adjustable sliders
- Predefined hand gestures:
  - Closed Fist
  - One Finger (Index)
  - OK Gesture
  - Open Hand
  - Peace Sign

## Hardware Requirements

- **ESP32 Development Board**
- **4x Servo Motors** (for 4 fingers/thumb)
- **EMG Muscle Sensor** (e.g., MyoWare or similar) - for muscle control mode
- **Power Supply** (sufficient for ESP32 and servos)
- **Jumper Wires**
- **Breadboard** (optional, for prototyping)

## Software Dependencies

### Arduino Libraries
- **ESP32Servo** - Servo motor control for ESP32
- **WiFi** - Built-in ESP32 WiFi library
- **ESPAsyncWebServer** - Asynchronous web server for ESP32

### Installation
1. Install [Arduino IDE](https://www.arduino.cc/en/software) or [PlatformIO](https://platformio.org/)
2. Add ESP32 board support:
   - In Arduino IDE: File → Preferences → Additional Board Manager URLs
   - Add: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
   - Go to Tools → Board → Boards Manager, search for "ESP32" and install
3. Install required libraries:
   - Go to Sketch → Include Library → Manage Libraries
   - Search and install:
     - `ESP32Servo` by Kevin Harrington
     - `ESPAsyncWebServer` by me-no-dev

## Circuit Connections

### For Muscle Input Control (Muscleinput.ino)
| Component | ESP32 Pin |
|-----------|-----------|
| EMG Sensor | GPIO 2 (analog) |
| Servo Motor | GPIO 21 (PWM) |

### For Web-Based Control (Websiteinput.ino)
| Component | ESP32 Pin |
|-----------|-----------|
| Servo 1 (Thumb) | GPIO 5 |
| Servo 2 (Index) | GPIO 18 |
| Servo 3 (Middle) | GPIO 19 |
| Servo 4 (Ring) | GPIO 21 |

## Usage

### Option 1: Muscle Input Control

1. **Upload the Code**
   - Open `Muscleinput.ino` in Arduino IDE
   - Select your ESP32 board under Tools → Board
   - Select the correct COM port
   - Click Upload

2. **Configure Thresholds**
   - Adjust `relaxThreshold` and `contractThreshold` values based on your EMG sensor readings
   - Open Serial Monitor (115200 baud) to view real-time EMG values
   - Calibrate thresholds according to your muscle signals

3. **Operation**
   - Attach EMG sensor to your forearm muscle
   - Contract your muscle to close the bionic hand (servo moves to 180°)
   - Relax your muscle to open the hand (servo returns to 0°)

### Option 2: Web-Based Control

1. **Upload the Code**
   - Open `Websiteinput.ino` in Arduino IDE
   - **Optional**: Modify WiFi credentials in the code:
     ```cpp
     const char *ssid = "Bionic";
     const char *password = "123456789";
     ```
   - Upload to ESP32

2. **Connect to WiFi**
   - The ESP32 creates a WiFi access point
   - Connect your phone/computer to the network:
     - **SSID**: Bionic
     - **Password**: 123456789

3. **Access Web Interface**
   - Open a web browser
   - Navigate to: `http://192.168.4.1`
   - Use sliders to control individual fingers
   - Click gesture buttons for predefined hand positions

## Configuration

### Adjusting Servo Angles
Modify the servo angles in `Websiteinput.ino` to match your mechanical setup:
```cpp
// Example: Adjust the closed fist position
case 1: // Closed Fist
  servos[0].write(150);  // Thumb
  servos[1].write(180);  // Index
  servos[2].write(180);  // Middle
  servos[3].write(180);  // Ring
  break;
```

### EMG Sensor Calibration
In `Muscleinput.ino`, adjust thresholds based on your sensor readings:
```cpp
int relaxThreshold = 160;     // Lower = more sensitive to relaxation
int contractThreshold = 300;  // Lower = more sensitive to contraction
```

## Troubleshooting

- **Servos not moving**: Check power supply and wiring connections
- **WiFi not appearing**: Verify ESP32 code upload and check Serial Monitor for IP address
- **EMG sensor not responding**: Calibrate thresholds using Serial Monitor readings
- **Web page not loading**: Ensure you're connected to the "Bionic" WiFi network and using the correct IP

## Project Structure

```
Bionic-Arm/
├── Muscleinput.ino      # EMG sensor-based control
├── Websiteinput.ino     # Web interface control
└── README.md            # This file
```

## Contributing

Contributions are welcome! Feel free to:
- Submit bug reports or feature requests via Issues
- Fork the repository and submit Pull Requests
- Improve documentation or add examples

## License

This project is open source and available for educational and personal use.

## Acknowledgments

Built with ESP32 and the Arduino ecosystem. Special thanks to the open-source community for the libraries used in this project.
