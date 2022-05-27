<!-- image -->
<pre align=center>
    |                      |   
    |                      |   
 ---4---                ---1---
    |\                    /|   
    | \                  / |   
       \                /      
         ---------------       
         |  DRONEINO!  |       
         ---------------       
       /                \      
    | /                  \ |   
    |/                    \|   
 ---3---                ---2---
    |                      |   
    |                      |   
</pre>

<!-- title -->
<h1 align="center">
  <b> 
    DroneIno - Full documentation
  </b>
</h1>
<h3 align="center"> 
  <i>
    Arduino code for ESP32 based DIY quadcopter drones.
  </i>
</h3>
<br>

# <ins>**_Disclaimer_**</ins>
The device you are programming can be dangerous, use this code if you are an expert at your own risk.
Thus, *test it first without propellers*.

Read carefully this documentation before starting to fly.
Make sure to do all the passages described here below.

# **Description**
Based on the [YMFC](https://github.com/F4b1-/YMFC-AL-Flight-Controller-improved) project, DroneIno allows you to control a quadcopter with:
* gyroscope MPU6050;
* radio controller and a receiver (_e.g._ FlySky);
* 11.1V 3S >20C LiPo battery (2200mAh or 3800mAh);
* four 30A ESCs;
* four brushless DC motors (around 1000KV).
  
Optional addons:
* ESP32-CAM;
* BMP280 pressure sensor;
* GPS Beitian BN-880.

The code is intended to be used with PlatformIO IDE.

## **Boards supported**
* [ESP32 D1 R32](https://github.com/sebastiano123-c/Motorize-a-1980-telescope/blob/main/Setup/D1%20R32%20Board%20Pinout.pdf) (_note: the Wemos D1 R32 has shown problems with UART communication, so I recommend to choose an AZ-Delivery board_);
* [ESP32 DevKit](https://www.espressif.com/en/products/devkits/esp32-devkitc).


## **Features**
                                    1) Auto-leveling
                                    2) Altitude hold
                                    3) GPS (NOT TO USE AT THE MOMENT, DEVELOPING)
                                    4) WiFi telemetry system 
                                    5) SD flight data storage (only with ESP32-CAM)

_Important:_ otherwise telemetry system is implemented using the native ESP32 WiFi, I strongly recommend to add DroneIno the [Esp32-cam-telemetry](https://github.com/sebastiano123-c/Esp32-cam-telemetry) for astonishing results (including video streaming and SD card storage).