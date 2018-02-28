These instructions assume you are familiar with the Arduino IDE.  The official [Arduino Getting started](http://arduino.cc/en/Guide/HomePage) page has lots of great general information.

These instructions also assume the Servo and Wire libraries have been installed in the Arduino IDE. The installation method for these external libraries is described in the [Arduino Libraries guide](https://www.arduino.cc/en/Guide/Libraries).

# AndroidCar Library Installation

The final sketch to run on the Arduino board from this repository is: arduino_testing/sketch_android_car/sketch_android_car.ino.  The sketch includes library "AndroidCar" (#include AndroidCar.h).

The AndroidCar library is all the source code in this repository.  To add the library to the Arduino IDE there are several options as described [here](https://www.arduino.cc/en/Guide/Libraries).  My preferred method is to use Windows explorer to copy the whole "AndroidCar" folder to location C:\Users\myusername\Documents\Arduino\libraries.  You can then verify the library is installed by using Arduino IDE menu "Sketch"->"Include Library"->"Manage Libraries" and searching for "AndroidCar".  The library should be found and reported as "installed".

# Running the Android Car Sketch
Now the AndroidCar library is installed, you should be able to run the final sketch.
* In the Arduino IDE, click menu File->Open and then choose file "arduino_testing/sketch_android_car/sketch_android_car.ino" from the cloned repository.
* Click menu Sketch->Compile/Verify
* If compilation was successful, we can try running it on the Arduino board
  * Connect the Arduino board to the computer via USB
  * Click menu Tools->Board and ensure the correct board is selected (e.g. Mega2560)
  * Click Sketch->Upload
* If upload was successful, then the sketch should be running.
  * the serial monitor is not useful in this sketch, as all sensor data is transmitted via bluetooth instead.
  * Test the sketch with the Carduino Android App described [here](https://github.com/sesstigit/Android-Car-duino)

# Library API

The AndroidCar library provides a simple application programming interface (API) to the car's sensors and actuators.  Hence an Android App such as Carduino does not need to know anything about the intricacies of particular sensors (e.g. ultrasound) but instead can just call a simple function to get the reading.

The full API is documented in the previous project [here](https://github.com/platisd/AndroidCar/wiki/API-documentation).
Changes have been made to this library since the documentation was written.  Hence, the best reference is the source code.