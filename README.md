# Plane Radar

This project is a fork of [Flight Radar by Tech Talkies](https://github.com/TechTalkies/flight-radar). 

---
## TODO:

- [ ] fix screen cables
- [ ] fix screen display
- [ ] etc.


---
### What's Different?

**This fork:**

- adds bugs
- brings back ESP32-C3
- removes dial

---
## Hardware

- ESP32-C3 Zero
- 240x240 Round GC9A01 Display

---

## Wiring

### GC9A01 240x240 Round Display
| ESP32-C3 Zero | Display |
|----------|----------|
|GP2|SCL |
|GP3|SDA |   
|GP4|DC |   
|GP5|CS |   
|GP6|RST |   
|5V|VCC |   
|GND|GND |   


---

![Circuit Diagram](./Images/Circuit.png)

---


## Build and Flash from Source

If you'd like to modify the firmware, build it yourself using PlatformIO.

1. Clone or download this repository.
2. Install:

   * Visual Studio Code
   * PlatformIO extension
3. Open the project folder in VS Code.
4. Allow PlatformIO to download the required dependencies.
5. Build and upload the firmware to your ESP32 using the PlatformIO toolbar. And check if it works without modifications first.

After making your changes, rebuild and upload the firmware to your device.


---
### Credits

https://github.com/AnthonySturdy/micro-radar

https://github.com/TechTalkies/flight-radar
