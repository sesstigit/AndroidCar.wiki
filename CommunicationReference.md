# Communication Between Arduino and App

## Commands
The Android App drives the car by sending it motor commands and steering commands.  The command format is:
``` C
m####
t%%%
mm####
tm%%%%
```
where:
* m = motor command
* "####" = motor speed.  Note: allowed speed can be configured, but is generally in range -500 to 500.
* t = turn command (steering)
* "%%%" = number of degrees to turn the wheels.  Note: turn sharpness can be configured, but generally in range -50 to 50.
* mm = motor modify speed command.  While "m" simple sets the motor speed, "mm" modifies the existing speed by an integer amount.
* tm = turn modify angle command.  While "t" simple sets the turn angle of the wheels, "tm" modifies the existing angle by an integer number of degrees.

E.g. original code for "manual" driving mode sent the following commands when each button was pressed on the Carduino App:
* Front Button = m80t0  (motor_speed=+80, turn_degrees=0)
* Back Button = m-250t0 (motor_speed=-250 for reverse, turn_degrees=0)
* Left Button = t-20 (turn_degrees=-20)
* Right Button = t20 (turn_degrees=+20)
* Stop Button = m0t0 (motor_speed=0, turn_degrees=0)

Additional commands now:
* Front++ Button = mm10 (add 10 to current motor speed)
* Left++ Button = tm-5 (add -5 to current turn_degrees)

## Sensor Data
Data from the car's sensors is sent in the following format:
`Name-Value`
where:
* Name is a unique string for each sensor (see list below for the initial list)
* Value is the numeric value of the sensor reading

Sensor names:
* “EN”: speed encoder
* “HE”: gyro heading
* “RZR”: razor heading
* “US0”: ultrasound sensor 0
* “US1”: ultrasound sensor 1
* “US2”: ultrasound sensor 2
* “IR0”: infrared sensor 0
* “IR1”: infrared sensor 0
* “IR2”: infrared sensor 0
* “LineL”: line left found
* “LineR”: line right found

e.g. the string "IR2-15" can be interpreted as Infrared Sensor 2 having reading 15cm.

## Encoding During Transmission
The length of commands and sensor data is variable, e.g. speed 5 (m5) or speed -250 (m-250).  This makes it hard for the receiver to know for sure when the end of the command is reached.  To solve that problem, the string is encoded during transmission and decoded at the receiver.  The encoding adds the length of the command or sensor data.

The encoded format is:
`“string length” + “:” + “string” + “,”`
e.g. the encoded version of command "m-250" is "5:m-250,"

Hence if you are looking at bluetooth logs in Wireshark you may see "5:m-250,".  So in that case the, encoded string says to expect 5 characters after the colon ":" and before the next comma ",".

If you see "\r\n" also, that just means "end-of-line" and is ignored in the protocol.

Encoding is implemented by the Netstrings file, e.g. this is how a string is encoded:
```java
String encodedNetstring(String decodedInput){
  int len = decodedInput.length();
  if (len == 0) return "error"; //if the input string is empty, return "error"
  return len + ":" + decodedInput + ","; //return a Netstring in the form of [len]":"[string]","
}
```