# Arduino Sketches Debugging

To debug Arduino code, a simple method is to send debug information to the serial port for viewing on a computer (in the Arduino IDE).  This provides visibility about what the code is doing.  The Arduino board must be connected to the computer via USB.

## Display Sensor Readings
Values of sensor readings can be printed to the serial monitor so we can debug sensors.  Note: remember to open the Serial Monitor from the Tools menu in the Arduino IDE.

E.g. the following code outputs the back infrared sensor reading every 100ms.
```C
void  setup()
{
  Serial.begin(9600);
  Serial.println("Hello world");
  delay(2000);// Give reader a chance to see the output.
}
void loop() {
  delay(100); //run the following every 100 ms
  Serial.print("BACK cm = "); Serial.print(backIR.getDistance()); //print the distance in cm
}
```

A more advanced method is to allow serial monitor messages to be turned on or off by changing a single line of code.  This can be done using the C syntax "#define".   Rather than calling Serial.println(s), the code should instead call traceln1(s).
```C
#ifdef TRACE1
#define trace1(s) serial.print(s)
#define traceln1(s) serial.println(s)
#else
#define trace1(s)
#define traceln1(s)
#endif
```

## Enter Commands to the Actuators
The serial monitor can also be used as input so we can manually send commands to the ESC (for motor speed) and servo (for steering).  Only one sketch currently supports this "arduino_testing/sketch_manual_car".

Run the sketch, open the serial monitor, type "t20" into the text box and press enter.  The wheels should turn to the 20 degree position.  Likewise "m100" should make the motor spin forward at speed 100.