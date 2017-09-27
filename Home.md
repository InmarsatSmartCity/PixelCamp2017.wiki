# Inmarsat Challenge for Pixel Camp 2017
## Background
Smart Cities and Connected Communities promise to improve citizen wellbeing. Inmarsat enables smart infrastructure, particularly in developing countries where there is a lack of adequate network connectivity. There is a wide choice of connected things available on the market which can be used to measure stuff in a city. So, we’ve deployed several pilot projects using our satellite and LoRa LPWAN networks with off-the-shelf sensors. But we have a general problem, we haven’t yet found a way to really improve peoples’ lives in the city.

## ELIOT (Experimental Internet of Things) ELITE Kits
![ELIOT ELITE](https://doc.flcl.co/img/ELIOT-ELITE-photo.jpg)

To help you hack a prototype device during Pixels Camp 2017 we have a few [ELIOT](http://eliot.in) kits containing a selection of embedded hardware.  

![ELIOT ELITE](https://doc.flcl.co/img/ELIOT-ELITE.png)
### Kit Contents
- the AirBoard - an autonomous 8-bit microcontroller board (100% Arduino compatible)  
- LoRa module - wireless communication using Inmarsat's LPWAN service  
- USB Programmer/Debugger board - for deploying embedded code  
- Extension boards - easily connect sensors, external power and serial interfaces  
- Sensors - a selection of environmental sensors  

## Technical Info
- [the AirBoard](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/The-AirBoard)
- [EL-PR-1 USB Programmer/Debugger](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/EL-PR-1)  
- [LoRaWAN](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/LoRaWAN)  
- Extension Boards
  - [EL-GR-1](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/EL-GR-1) - Single Grove sensor interface  
  - [EL-GR-2](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/EL-GR-2) - Dual Grove sensor interface (with 3V/5V level shifting)  
  - [EL-RS-1](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/EL-RS-1) - Real RS232 Serial Port and digital I/O interface
- Power Supply Board [EL-PS-1](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/EL-PS-1) 
- Sensors  
  - [Barometer](https://doc.flcl.co/guides/barometer.pdf)
  - [Bargraph](https://doc.flcl.co/guides/bargraph.pdf)
  - [GPS](https://doc.flcl.co/guides/gps.pdf)
  - [Moisture](https://doc.flcl.co/guides/moisture.pdf)
  - [Gas/Smoke](https://doc.flcl.co/guides/smoke.pdf)
  - [Temperature/Humidity](https://doc.flcl.co/guides/temphum.pdf)
  - [Ultrasonic Distance/Presence](https://doc.flcl.co/guides/ultrasound.pdf)
  - [Water Level](https://doc.flcl.co/guides/waterlevel.pdf)
  - [3-Axis Accelerometer](https://doc.flcl.co/guides/accelerometer.pdf)
- Mechanical Info  

## Data Access API
A simple RESTful Web API to retrieve data from LoRa devices.

[API Specification](https://doc.eliot.in/inmarsat_pixels_camp)

An example data visualization web page is available [here](https://freeboard.io/board/UdE_ZW).

## Tutorials
- [Arduino IDE Configuration](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/ArduinoIDE)  
- [Assembling a prototype device](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/AssemblyGuide)  
- [Using the EL-PR-1 with the AirBoard](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/Tutorial---Programming-the-AirBoard-with-the-EL-PR-1)  
