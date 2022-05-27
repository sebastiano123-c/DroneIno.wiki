## **Pinmap**
Check that your pinmap corresponds to the one defined in the [pinmap](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/include/pinmaps) folder, otherwise change it.

## **Configuration**
Take a look at the [Config.h](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/src/Config.h) file where you can set the hardware components, the battery minimum voltage, the sensors you use and others.

## **Setup**
Write "#define UPLOADED_SKETCH  SETUP" in the [Config.h](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/src/Config.h) and upload the sketch to your board.
This step, battery remains still disconnected.

* in the first part of the SETUP you need to turn on the RC controller and place the trims on the center to estimate the mid point position of the levers. Then, following the instructions printed on the serial, extend the levers to all their extensions.

* the second part of the SETUP check gyroscope address, and the orientation of DroneIno.

* the third part controls the LEDs and saves the relevant informations on the EEPROM.