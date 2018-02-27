# Supported Hardware
This code supports the following hardware:
## Arduino Board
The current board is an Arduino MEGA-2560 Rev3.  Other boards should also work, provided they have enough I/O pins for all the sensors and actuators.

## Bluetooth
JY-MCU Bluetooth board.

## Sonar Distance

## Infrared Distance

## Infrared Line Detection
Infrared sensors are placed under car front bumper facing the ground.  They are used for line tracking, since the sensors will return different values when light is reflected from a dark surface (road) vs a light surface (painted line).  The sensors are funduino TCRT5000 3-channel IR sensors.  They have 5 pins: 3 for the 3 IR sensors, plus power and ground.

In our setup, we have two boards installed.  Each is a 3-channel IR sensor, however we only have 2 channels connected.  The 5 pins are: VCC, L, C, R, GND. We just don't have C (center) connected.

The previous [platisd/AndroidCar](https://github.com/platisd/AndroidCar) project used an OR gate to detect a line at either board.  Instead, we use software logic in the Arduino to perform the OR operation.

Useful references when using these sensors are a [tutorial](http://www.fut-electronics.com/wp-content/plugins/fe_downloads/Uploads/3way_line_tracker_sensor_tutorial.pdf), an [instructable](http://www.instructables.com/id/Using-IR-Sensor-TCRT-5000-With-Arduino-and-Program/) and the [hardware datasheet](https://www.vishay.com/docs/83760/tcrt5000.pdf).

## Actuators
The electronic speed controller (ESC) and servo motor (steering) are those provided with the RC car.  The code should support all ESCs and servos, however some customisation of the trim settings would be required (e.g. max and min throttle).

## Razor IMU  (not yet supported)
The Razor IMU provides magnetometer, gyro, and accelerometer for 9dof.  However, we have not included it in this project yet.  The previous [platisd/AndroidCar](https://github.com/platisd/AndroidCar) project likewise did not make use of the Razor board, as they had interference problems.

## Wheel speed encoder (not yet supported)
An electronic speed encoder can be attached to one wheel.  It counts the number of revolutions of the wheel which can then be converted into approximate distance travelled.


## Changes
Omitted the Quad 2-input OR gate IC (74HC32) SN74LS32N.  Instead all the data wires from the infrared sensors are sent to the Arduino analog inputs.  Note: this requires slight code modification to perform the OR operation on the Arduino to support lane detection.



### Gyro
The gyro code is weird.

I managed to get readings from the gyro when using the alternative gyro code (from another website).  The standard gyro code hangs during the gyro update function.  Also it only reads the z axis and skips the other two!

It is confusing whether I need to use pull-up resistors or whether they are included on the board.

The other confusing thing is whether pins CS and SDO need to be high or not.

Lastly it is confusing about drift and what the output should be - an absolute angle or what?

Note the datasheet says the input voltage must be 3.3v, but I don't know whether this version has a voltage regulator. Probably not.

Todo:
- resolder properly with headers
- add grounding as per datasheet ( or does this board already do that?)
- add pull up resistors if required
- chose which software to use and update the Android library accordingly.
- which measurement is returned and how is it used?

Here is how to make it communicate over SPI, with example source code.  It is interesting that is specifically uses interrupts to determine when data is ready to read.  I don't have those pins connected!
https://github.com/sparkfun/Tri-Axis_Gyro_Breakout-L3G4200D/blob/V_1.0/Firmware/L3G4200D_Example/L3G4200D_Example.pde

Also this board of the L3G4200D has a voltage regulator and drives all the other pins by default.  Easy to use.
https://www.pololu.com/product/1272

Example code for that board is https://github.com/pololu/l3g-arduino



# Connection Diagrams