# Arduino Sketches Debugging

To debug arduino code, a simple method is to send debug information to the serial port for viewing on a computer (in the Arduino IDE).  This provides visibility about what the code is doing.
void  setup()
```C
{
  Serial.begin(9600);
  Serial.println("Hello world");
  delay(2000);// Give reader a chance to see the output.
}
```

Then can do Serial.println(variable) anywhere in the code.
Alternatively can put in #defines so the serial monitoring can be turned on/off.  Rather than calling Serial.println(s), the code should instead call traceln1(s).
```C
#ifdef TRACE1
#define trace1(s) serial.print(s)
#define traceln1(s) serial.println(s)
#else
#define trace1(s)
#define traceln1(s)
#endif
```

