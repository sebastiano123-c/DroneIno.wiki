Altitude hold function uses barometric data from the barometer sensor, for example the BMP280.
Look at the circuit scheme to connect the barometer and the SWC channel of the radio-controller to the board.
When DroneIno is flying, switch to the middle the SWC lever to activate altitude hold.

Battery goes down when motors are in use, causing a little performances loss.
DroneIno uses the `batteryCurvePendency` variable (defined in `include\Globals.h`) to correct this behavior.
In the first attempts using altitude hold, you may notice that DroneIno loses, or undesirably gains, altitude.
Tuning `batteryCurvePendency` you may find the expected altitude hold behavior.