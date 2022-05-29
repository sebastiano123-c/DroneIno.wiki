## **Solution 1: ESP32 D1 R32 - Circuit scheme**
The power is supplied by the 11.1V 2200mAh (3800 should be better) 3s 20C LiPo battery.
The battery powers the motors and the ESP32.
Battery voltage is measured by GPIO-39 using a voltage divider with R1 = 5.1 kOhm and R2 = 1.55 kOhm.
Take a look at the [batteryCalc](https://github.com/sebastiano123-c/DroneIno/tree/main/test/batteryCalc.cpp) file to calculate the voltage divider.

Consider that each of the 3 cells of the battery can have a maximum voltage of 4.2V, thus the total battery voltage should be 4.2V*3 = 12.6V.
**Warning:** *Do not discharge the battery's cells under 3V, thus never let our battery go under the 3V*3 = 9V.*

ESP32 power is supplied from a voltage regulator (Vreg) connected to the battery.
Set the maximum output voltage to 11.5V or so.
The reason is that ESP32 VIN+ should never be supplied more than 12V.
*Please note that a circuit involving a diode (lighter than a Vreg) is reported in Appendix B.*

The resistance R3 = 330 Ohm is used for the LED. 
```
    LEGEND:                                                 +-----+-------R1-----+                               
    X-  = disconnected                                      |     |              |                               
    -+- = sold cables                                       |     R2             |         _____________________ 
    -|- = not touching cables                               |  +--|------Vreg----+-----++==|+VCC|11.1V, >= 20C | 
    === = 3-5A cables                                       |  |  +----------------++==||==|-GND|2200mAh, 3s   | 
                                                            |  |  |                ||  ||  ### LiPo BATTERY #### 
                 +---------------------------------+        |  |  |   _________    ||  ||              _____     
                 | +-------------------------------|--------|--|--|-->|°INPUT |====||==||=============/     \    
                 | | +-----------------------------|-----+  |  |  | X-|+VIN   |====||==||=============| M1  |    
                 | | | +---------------------------|---+ |  |  |  +-->|-GND   |====||==||=============\ CCW /    
        ______   | | | | +-------------------------|-+ | |  |  |  |   |      +|====||==++                        
+------>|SDA°|   | | | | |   _____________________ | | | |  |  |  |   |      -|====++  ||                        
| +---->|SCL°|   | | | | |   |°IO03         IO39°|<--|-|-|--+  |  |   ##ESC-1##    ||  ||                        
| |     |VCC+|<--------------------------+  IO38°| | | | |     |  |   _________    ||  ||              _____     
| |   +>|GND-|   | | | | |   |°IO26      |  IO34°| | | | +-----|--|-->|°INPUT |====||==||=============/     \    
| |   | #baro#   | | | | |   |°IO25      |  IO04°|<+ | |       |  | X-|+VIN   |====||==||=============| M2  |    
| |   |          | | | | +-->|°IO17      |  IO02°|   | |       |  +-->|-GND   |====||==||=============\ CW  /    
| |   |          | | | +---->|°IO16      |       |   | |       |  |   |      +|====||==++                        
| |   |          | | +------>|°IO27      |   VIN+|<--|-|-------+  |   |      -|====++  ||                        
| |   |  _______ | +-------->|°IO14      |   GND-|<--|-|----------+   ##ESC-2##    ||  ||                        
| |   |  | CH5°|<+           |           |   GND-|   | |          |   _________    ||  ||              _____     
| |   |  | CH1°|<----------->|°IO12      |    5V°|<+ | +----------|-->|°INPUT |====||==||=============/     \    
| |   |  | CH2°|<----------->|°IO13      +-->3V3°| | |            | X-|+VIN   |====||==||=============| M3  |    
| |   |  | CH3°|<----------->|°IO05          RST°| | |            +-->|-GND   |====||==||=============\ CCW /    
| |   |  | CH4°|<----------->|°IO23           5V°| | |            |   |      +|====||==++                        
| | +-|->| VIN+|       +---->|°IO19  (not in  OD°| | |            |   |      -|====++  ||                        
| | | +->| GND-|       R3 +->|°IO18    scale)    | | |            |   ##ESC-3##    ||  ||                           
| | | |  ##RX ##       |  |  |-GND               | | |            |   _________    ||  ||              _____      
| | | |  _______     (LED)|  |°RST               | | +------------|-->|°INPUT |====||==||=============/     \    
+-|-|-|->| SDA°|<------|--|->|°SDA (GPIO 21)     | |              | X-|+VIN   |====||==||=============| M4  |    
  +-|-|->| SCL°|<------|--|->|°SCL (GPIO 22)     | |              +-->|-GND   |====||==||=============\ CW  /    
    +-|->| VCC+|       |  |  #### ESP32 D1 R32 ### |              |   |      +|====||==++                        
    | +->| GND-|       |  R3                       |              |   |      -|====++                            
    | |  #gyro #       | (LEDf)                    |              |   ##ESC-4##                                  
    | +----------------+--+------------------------|--------------+                                              
    +----------------------------------------------+                                                             
```

## **Solution 2: ESP32 DevKit V1 - Circuit scheme**
The ESP32 DevKit seems to offer a more compact solution, if you are looking to compactness.
The battery specifications are the same as before.
Here I use a 1n4007 diode D1, which drops the battery voltage about 0.7V.
The Vin pin is the 5V pin. This can be problem if you need 5V for some component.
In this case, you can also add a voltage regulator (Vreg) after the diode and tune it to give 5V.
I recommend to use the voltage divider composed by the resistances R1 = 5.32kOhm (series of a 5.1kOhm and 0.22Ohm) and R2 = 2kOhm.
With this you will obtain a maximum input voltage of 3.25V.
Otherwise, take a look at the [batteryCalc](https://github.com/sebastiano123-c/DroneIno/tree/main/test/batteryCalc.cpp) file to calculate the voltage divider.
For the LEDs, R3 = 330Ohm.

_Note_: with this scheme BE VERY CAREFUL, when connecting the USB cable disconnect the battery otherwise the battery will be damaged.
```
    LEGEND:                                                 +---+-----R1-----+                              
    X-  = disconnected                                      |   |            |                               
    -+- = sold cables                                       |   R2           |           ____________________
    -|- = not touching cables                               | +-|------------+--D1---++==| + |11.1V, >= 20C |
    === = 3-5A cables                                       | | +----------------++==||==| - |2200mAh, 3s   |
   - \- = switch                                            | | |                ||  ||  ### LiPo BATTERY ###
                                                            | | |   _________    ||  ||              _____ 
                   +----------------------------------------|-|-|-->|°INPUT |====||==||=============/     \
                   | +------------------------------------+ | | | X-|+VIN   |====||==||=============| M1  |
                   | | +--------------------------------+ | | | +-->|-GND   |====||==||=============\ CCW /
                   | | | +----------------------------+ | | | | |   |      +|====||==++                    
                   | | | |   ____________________     | | | | | |   |      -|====++  ||                    
 +-----------------|-|-|-|-->|°3V3          GND°|<----|-|-|-|-|-+   ##ESC-1##    ||  ||                    
 |   _______       | | | |   |°RST    IO23(SCL)°|<--+ | | | | | |   _________    ||  ||              _____ 
 |   | CH1°|<------|-|-|-|-->|°IO36        IO22°|   | | | +-|-|-|-->|°INPUT |====||==||=============/     \
 |   | CH2°|<------|-|-|-|-->|°IO39   IO01(TX0)°|   | | |   | | | X-|+VIN   |====||==||=============| M2  |
 |   | CH3°|<------|-|-|-|-->|°IO34   IO03(RX0)°|   | | |   | | +-->|-GND   |====||==||=============\ CW  /
 |   | CH4°|<------|-|-|-|-->|°IO35   IO21(SDA)°|<+ | | |   | | |   |      +|====||==++                    
 |   | CH5°|<------|-|-|-|-->|°IO32         GND°| | | | |   | | |   |      -|====++  ||                    
 +-->| 3V3+|       | | | +-->|°IO33        IO19°| | | | |   | | |   ##ESC-2##    ||  ||                    
 |   | GND-|<---+  | | +---->|°IO25        IO18°| | | | |   | | |   _________    ||  ||              _____ 
 |   ##RX ##    |  | +------>|°IO26        IO05°| | | | +---|-|-|-->|°INPUT |====||==||=============/     \
 |      ______  |  +-------->|°IO27   IO17(TX1)°| | | |     | | | X-|+VIN   |====||==||=============| M3  |
 | +--->|SCL°|  +-+    +---->|°IO14   IO16(RX1)°| | | |     | | +-->|-GND   |====||==||=============\ CCW /
 | | +->|SDA°|    |    |  +->|°IO12        IO04°| | | |     | | |   |      +|====||==++                    
 +-|-|->|3V3+|    +----|--|->|°GND         IO00°| | | |     | | |   |      -|====++  ||                    
 | | |  |GND-|<---+    R3 |  |°IO13 <-------------|-|-|-----+ | |   ##ESC-3##    ||  ||                    
 | | |  #baro#    |    |  |  |°IO09        IO15°| | | |       | |   _________    ||  ||              _____ 
 | | |   ______   |  (LED)|  |°IO10        IO08°| | | +-------|-|-->|°INPUT |====||==||=============/     \
 | | +-->|SDA°|   |    |  |  |°IO11        IO07°| | |         | | X-|+VIN   |====||==||=============| M4  |
 | +-|-->|SCL°|   |    |  |  |°5V <---------------|-|---- \---+ +-->|-GND   |====||==||=============\ CW  /
 +-|-|-->|3V3+|   |    |  R3 ### ESP32 DevKit ### | |               |      +|====||==++                    
   | |   |GND-|<--+    |  |                       | |               |      -|====++                        
   | |   #gyro#        | (LED)                    | |               ##ESC-4##                              
   | +----------------+---+-----------------------+ |                                                      
   +------------------------------------------------+                                                     
```
I also put the pinout of the ESP32 DevKit V1 here below.

![ESP32 DevKit V1 pinout](https://github.com/sebastiano123-c/DroneIno/blob/main/images/ESP32-DevKit-pinout.jpg)

After building the circuit, place it on the drone and proceed with the following passages.

## **Housing**
For each circuit I provide a [circuit-housing](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/hardware) to be printed using a 3D printer for drones of te type F450. 