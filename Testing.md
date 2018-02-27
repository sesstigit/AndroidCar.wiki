Test sketches are located at [arduino_testing](arduino_testing)

The purpose of the test sketches is for unit and system testing. They aim to validate that each hardware component is working properly, and is correctly connected to the Arduino.

There should be a separate test sketch for each type of sensor, e.g. to test the ultrasound sensors mounted to the car shell, use the sketch [here](arduino_testing/sketch_ultrasound).

Only one sketch can be used at a time.  The same process is required to run each sketch (except sketch_android_car):
1. On a computer, Run "Arduino" which starts the Arduino Software Integrated Development Environment (IDE).
2. Open the sketch, e.g. arduino_testing/sketch_ultrasound/sketch_ultrasound.ino
3. Connect the computer to the Arduino board using a USB cable.  The Arduino should now light up, indicating it has power.
4. In the Arduino IDE, set the board type to match the hardware.  In our case, Tools Menu -> board -> Arduino Mega 2560
5. Compile the sketch using the menus (or clicking on the tick button).
6. Install the sketch onto the Arduino board using the (or clicking on the upload button).  The sketch will only be installed if you see zero errors.
7. Open the serial monitor to see the output of the sketch. See Tools Menu -> Serial Monitor.  The serial monitor should show the readings from the sensors being tested.  Activate the sensors by moving your hand close to them and look for corresponding changes in the readings.  Note: the ultrasound sensor only has a limited range (e.g. between 4 and 40cm).
8. If required, the sketch can be modified in the Arduino IDE, compiled, and re-uploaded to the Arduino board.

Note: [sketch_android_car](arduino_testing/sketch_android_car) is a system test.  All information is sent over bluetooth rather than the serial monitor, so debugging cannot be performed in the Arduino IDE.  Instead, [bluetooth debugging](Debugging) is required.