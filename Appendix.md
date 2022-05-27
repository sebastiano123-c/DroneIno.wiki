# **Appendix A: previous version**
The first version of DroneIno is [here](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/test/DroneIno.zip).
It is intended to work with Arduino IDE.

# **Appendix B: another circuit scheme**
In the previous DroneIno version, I used the following circuit scheme which involves a diode (and not a voltage regulator).
This solution provide lighter drone weight and will supply 12.6V - 0.7V = 11.9V to the board.
Otherwise, I wanted to have a 'modulate' tension supplier, in order to test the minimum tension one can give to the board.

The resistances R2 = 2.22kOhms and R1 = 5.1kOhms and the diode D1 (1N4001 or similar) handle the current going through the board.
Remember that the diodes typically drop the voltage about 0.7V.
D1 ensures that the PC is safe while both battery and pc are connected to the ESP32.

<pre>
    LEGEND:                                                 +-----+--R1--+     
    X-  = disconnected                                      |     |      |                      
    -+- = sold cables                                       |     R2     |                 _____________________ 
    -|- = not touching cables                               |  +--|------+---D1--------++==|+VCC|11.1V, >= 20C | 
    === = 3-5A cables                                       |  |  +----------------++==||==|-GND|2200mAh, 3s   | 
                                                            |  |  |                ||  ||  #### LiPo BATTERY ###
                 +---------------------------------+        |  |  |   _________    ||  ||              _____    
                 | +-------------------------------|--------|--|--|-->|°INPUT |====||==||=============/     \
                 | | +-----------------------------|-----+  |  |  | X-|+VIN   |====||==||=============| M1  |
                 | | | +---------------------------|---+ |  |  |  +-->|-GND   |====||==||=============\ CCW /
        ______   | | | | +-------------------------|-+ | |  |  |  |   |      +|====||==++                    
+------>|SDA°|   | | | | |   _____________________ | | | |  |  |  |   |      -|====++  ||                    
| +---->|SCL°|   | | | | |   |°IO03         IO39°|<|-|-|-|--+  |  |   ##ESC-1##    ||  ||                    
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
</pre>

# **Appendix C: components voltages**
Name | type | voltage (V) 
--- | --- | --- | ---
ESP32 Vin | board | 3.3 - 11.7
ESP32 pin | board pin | 3.3
MPU6050 | gyro | 5
BMP280 | baro | 3.3
FSi6 | RC receiv. | 4.8 - 6 
BN 880 | GPS | 3.3 - 5
