# Supported Hardware
This code supports the following hardware:
## Arduino Board

<!-- ![Arduino Mega 2560](images/arduino_mega.jpg) -->

<a href="https://store.arduino.cc/usa/arduino-mega-2560-rev3"><img src="images/arduino_mega.jpg" height="300" ></a>

The current board is an Arduino MEGA-2560 Rev3.  Other boards should also work, provided they have enough I/O pins for all the sensors and actuators.

## Bluetooth

<!-- ![JY-MCU-bluetooth](images/JY-MCU-bluetooth.jpg) -->

<a href="http://www.dx.com/p/jy-mcu-arduino-bluetooth-wireless-serial-port-module-104299"><img src="images/JY-MCU-bluetooth.jpg" height="300"></a>

JY-MCU Bluetooth Serial Port Module provided a bluetooth interface to the Arduino.

## Sonar Distance

<!-- ![HC-SR04-ultrasonic](images/HC-SR04-ultrasonic.jpg) -->

<a href="https://core-electronics.com.au/hc-sr04-ultrasonic-module-distance-measuring-sensor.html"><img src=images/HC-SR04-ultrasonic.jpg height="300"></a>

HC-SR04 Ultrasonic Module Distance Measuring Sensor.

Ultrasonic sensors are placed on the outside shell of the RC car.  They are used the same way as front and rear parking sensors on real cars, i.e. they detect nearby objects.  These sensors have a range of approximately 70cm, with distance measured using the round-trip-time of an ultrasound wave from when it is triggered to when the echo is received.

Generally, ultrasonic sensors are good because they are cheap and are not affected by ambient light.  However, they have a wide beam and so can pick up unintended objects, and also because they rely on reflected sound waves, they only work optimally for vertical, smooth surfaces.

## Infrared Distance

<!-- ![Sharp Infrared Proximity Sensor](images/SharpInfrared.jpg) -->
<a href="https://www.sparkfun.com/products/242"><img src="images/SharpInfrared.jpg" height="300"></a>

Sharp infrared proximity sensors are placed on the sides of the car facing outwards.  They can detect proximity to objects alongside the car up to about 80cm away.  The model used is a Sharp GP2Y0A41SK0F.

Generally infrared sensors are good because they have fast readings, a narrow beam, and not particularly affected by the object's orientation and texture.  However, they are affected by ambient light, and do not cope with transparent objects.

## Infrared Line Detection

<!-- ![Infrared3Channel](images/Infrared3Channel.jpg) -->

<a href="https://makezine.com/projects/build-android-powered-autonomous-rc-car/"><img src="images/Infrared3Channel.jpg" height="300"></a>

Infrared sensors are placed under car front bumper facing the ground.  They are used for line tracking, since the sensors will return different values when light is reflected from a dark surface (road) vs a light surface (painted line).  The sensors are funduino TCRT5000 3-channel IR sensors.  They have 5 pins: 3 for the 3 IR sensors, plus power and ground.

In our setup, we have two boards installed.  Each is a 3-channel IR sensor, however we only have 2 channels connected.  The 5 pins are: VCC, L, C, R, GND. We just don't have C (center) connected.

### Changes
The previous [platisd/AndroidCar](https://github.com/platisd/AndroidCar) project used an OR gate to detect a line at either board.  Instead, we use software logic in the Arduino to perform the OR operation.  I.e. we Omitted the Quad 2-input OR gate IC (74HC32) SN74LS32N.  Instead all the data wires from the infrared sensors are sent to the Arduino analog inputs.

Useful references when using these sensors are a [tutorial](http://www.fut-electronics.com/wp-content/plugins/fe_downloads/Uploads/3way_line_tracker_sensor_tutorial.pdf), an [instructable](http://www.instructables.com/id/Using-IR-Sensor-TCRT-5000-With-Arduino-and-Program/) and the [hardware datasheet](https://www.vishay.com/docs/83760/tcrt5000.pdf).

## Actuators
The electronic speed controller (ESC) and servo motor (steering) are those provided with the RC car.  The code should support all ESCs and servos, however some customisation of the trim settings would be required (e.g. max and min throttle).

## Razor IMU  (not yet supported)
<!-- ![Razor IMU](images/RazorIMU.jpg) -->
<a href="https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide"><img src="images/RazorIMU.jpg" height="300"></a>

The Razor IMU provides magnetometer, gyro, and accelerometer for 9 degrees of freedom (9dof).  However, it is not included it in this project yet.  The previous [platisd/AndroidCar](https://github.com/platisd/AndroidCar) project likewise did not make use of the Razor board, as they had interference problems.

## Wheel speed encoder (not yet supported)
An electronic speed encoder can be attached to one wheel.  It counts the number of revolutions of the wheel which can then be converted into approximate distance travelled.

Currently we have a [Pololu Magnetic Encoder Pair Kit for Micro Metal Gearmotors](https://www.pololu.com/product/3081) model enc03b 08984 2015.  However, these are meant to be attached to the motor shaft.  The shaft on the car's motor is not compatible.  The [smartcar shield documentation](https://github.com/platisd/smartcar_shield#materials-needed-default-setup) lists a couple of alternatives for the speed encoder.

## Gyro (not yet supported)
<!-- ![L3G4200D Gyroscope Angular Rate Sensor Module Board Three-axis Digital Output I2C/SPI Interface](images/L3G4200D-Gyroscope.jpg) -->
<a href="https://www.aliexpress.com/item/L3G4200D-Module-Board-Three-axis-Digital-Output-Gyroscope-Angular-Rate-Sensor-Module-I2C-SPI-Interface/32619355370.html"><img src="images/L3G4200D-Gyroscope.jpg" height="300"></a>

The gyro code currently hangs during the gyro update function in arduino_testing/sketch_gyroscope. The code also only aims to read the z-axis and skip both x and y axis.  It is unclear whether there is a software or hardware problem.  However, readings have been successfully obtained from the gyro when using alternative code (taken from another website) into arduino_testing/sketch_gyroscope_alt.  Hence there is a probably a software issue (perhaps due to using a slightly different L3G4200 Board).

E.g. it is unclear whether we need pull-up resistors or whether they are included on the board.  Also unclear whether pins CS and SDO need to be high or not.  Lastly, coping with "drift" of the gyro readings sounds tricky. Should the output be an absolute angle or what?  Note the datasheet says the input voltage must be 3.3v, but I don't know whether this version has a voltage regulator.

Todo options:
- resolder connections using a header as per the image
- add grounding as per datasheet, pull up resistors, and 3.3V power (or does this board not require all that?)
- test different Arduino sketches and parameters for this gyro.

References:
* Example [source code]( https://github.com/sparkfun/Tri-Axis_Gyro_Breakout-L3G4200D/blob/V_1.0/Firmware/L3G4200D_Example/L3G4200D_Example.pde) to communicate over SPI (rather than I2C).  It is interesting that is specifically uses interrupts to determine when data is ready to read.  Those pins are not currently connected!
* [This board](https://www.pololu.com/product/1272) of the L3G4200D has a voltage regulator and drives all the other pins by default.  Easy to use with [example code](https://github.com/pololu/l3g-arduino).


# Connection Diagrams
The maintained version of the system schematic is located at [AndroidCar/tree/master/diagrams/system_schematic.png](https://github.com/sesstigit/AndroidCar/tree/master/diagrams/system_schematic.png).

The original concept diagram (not accurate pin connection diagram) from [platisd/AndroidCar](https://github.com/platisd/AndroidCar) is:
<a href="https://github.com/sesstigit/AndroidCar/tree/master/diagrams/android_vehicle_concept_diagram.png"><img src="images/android_vehicle_concept_diagram.png" height="400"></a>

A snapshot of the wiring diagram (probably out-of-date) is:
<a href="https://github.com/sesstigit/AndroidCar/tree/master/diagrams/system_schematic.png"><img src="images/system_schematic.png" height="500"></a>

