Finally, write "UPLOADED_SKETCH  FLIGHT_CONTROLLER" in the [Config.h](https://github.com/sebastiano123-c/DroneIno/tree/main/DroneIno/src/Config.h) and upload the sketch.

<ins>_Try first without the propellers!_</ins>

### **Start and stop commands**
Turn on the battery and the RC-controller, and wait until all the calibration is done (signaled by the led blinking).
Move the left stick:
* to the bottom-left to **start** the motors;
* to the botom-right to **stop** the motors.

If this is done correctly, move to the following step.
Otherwise, you may have problem in the RC signals, thus check it using the CALIBRATION.

## **PID manual tuning**
PID may be different from case to case and plays a very important role in the flight stability.
PID controls:
- roll movement;
- pitch movement;
- yaw movement.

<ins>_In the next steps hold the quadcopter with your hand._</ins>
  
### **Step 1: reset variables**
Go in the [Globals.h](https://github.com/sebastiano123-c/DroneIno/blob/main/DroneIno/Globals.h) file and set
<pre>
PID_P_GAIN_ROLL             0.0                     
PID_I_GAIN_ROLL             0.0                    
PID_D_GAIN_ROLL             0.0           
PID_MAX_ROLL                400

PID_P_GAIN_YAW              0.0                     
PID_I_GAIN_YAW              0.0                    
PID_D_GAIN_YAW              0.0        
PID_MAX_YAW                 400  
</pre>

### **Step 2: yaw tuning**
Increment the yaw **P** parameter in steps of 0.5, upload the sketch and start the drone. Hold _**firmly**_ in your hand the copter, possibly stay on a soft surface, like a carpet.
Move the throttle until it seems to take fly and test its movements while the drone is still in safe in your hand.
Increment the **P** until the drone scrambles. Reduce the **P** at the value it acts quietly.

Do the same with the **I**, incrementing in steps of 0.005.

### **Step 3: roll/pitch tuning**
This part must be done in an open space, like your garden.
You can try to fly your drone and look at its behavior.

<ins>_Stay low, the throttle can act violently at this point_</ins>

Increment the roll **P** parameter in steps of 0.5, upload the sketch and start the drone. 

You may observe that the copter acts unpredictably.
Increment the value until this behavior reduces.

Do the same with the **D** and **I**, incrementing in steps of 0.002.

After a while you may observe that the behavior depends widely on the PID parameters, and you may find your own way to set properly these parameters.