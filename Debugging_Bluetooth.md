Another useful debugging method is to monitor communication between the car and the mobile phone.  If the car does something unexpected, there could be multiple reasons.  The log of communications can offer clues.

# Capture Bluetooth Log
The first step is to capture the communications.  This is done on the Android mobile phone.  Go to "Settings"->"System"->"Developer Options" and select "Enable Bluetooth HCI snoop log".  Once this is enabled, all bluetooth communications will be saved to a file called "/sdcard/btsnoop_hci.log" on the mobile phone.

# Copy Bluetooth log onto Computer
It is difficult to analyse large files on a mobile phone.  So we now copy the bluetooth log onto a computer for easier analysis.  Before copying, we need to install ADB.

## Setup ADB
Android Debug Bridge (ADB) allows us to interact with the Android phone from the computer.  ADB runs on the computer.  It was installed as part of Android Studio into a hidden location, so to run it from a command prompt it is much easier to add it to your path with steps:
* In Windows10, Click 'Start'.
* Type 'Edit environment variables for your account', and press enter.
* Double click PATH.
* Click 'New'.
* Paste "%USERPROFILE%\AppData\Local\Android\sdk\platform-tools" as the path to ADB.
* Click 'OK', click 'OK', and restart any command prompts you have open.

## Test ADB
Here are some ADB commands you can try after opening a Windows command prompt (to do that click 'Start' and type 'cmd' and press enter):
* “Adb devices” to see what devices are connected to a PC
* “adb install C:\package.apk” to installs the package located at C:\package.apk on your computer on your device.
* “adb uninstall package.name” to uninstall the package with package.name from your device. For example, you’d use the name com.rovio.angrybirds to uninstall the Angry Birds app.
* “adb push C:\file /sdcard/file” to push a file from your computer to your device. For example, the command here pushes the file located at C:\file on your computer to /sdcard/file on your device
* “adb pull /sdcard/file C:\file” to pull a file from your device to your computer – works like adb push, but in reverse.
* “adb logcat” to view your Android device’s log. Can be useful for debugging apps.
* “adb shell” to give you an interactive Linux command-line shell on your device.
* “adb shell command “ to run the specified shell command on your device.

## Use ADB to copy file
Steps to get the Bluetooth HCP snoop log from the phone onto a computer are:
* start a shell (cmd shell) on your computer
* Run “adb pull /sdcard/btsnoop_hci.log” to pull the log file from the phone onto the computer.

# Analyse Bluetooth log on Computer
* Install Wireshark from https://www.wireshark.org/download.html for analysing the log file.  Wireshark can be used to analyse most types of computer communication.
* Start Wireshark, and open the bluetooth log file.
* Look at interesting packet contents on the right hand side, e.g. from the image below
```C
_Phone (lgElectr) sends “4:t-20”_
_Phone receives “5:IR-0,\r\n”_
_Phone (lgElectr) sends “3:t20”_
```
![Alt text](https://github.com/sesstigit/AndroidCar/diagrams/bluetooth_log.png?raw=true "Screenshot of bluetooth log")

Note: the log only shows infrared sensor readings.  If other sensors are connected to the car, you will see more bluetooth messages.

