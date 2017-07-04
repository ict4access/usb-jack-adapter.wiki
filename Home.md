# Jack to Usb switch adapter wiki!

This is step by step guide for building your own, low cost, Jack to USB adapter switches for iOS (Switch Control) or Android(Switch Access) USB Adapter.

## The hardware
***
* Arduino Micro or compatible, model should support [Arduino Keyboard library](https://www.arduino.cc/en/Reference/MouseKeyboard)
* 2 Jack female 3.5mm Plugs (example is for two, you can use more)
* 4 Dupont Wires female to male (2 wires for Jack plug)
* 1 micro USB to USB cable (usually comes with the Arduino board)
* 1 box (not needed but it is useful)

For Android devices you should also get a OTG cable, or Lighning cable adapter for iOS device.

## The connections
***
Check image for pin connections:
[[https://github.com/ict4access/usb-jack-adapter/blob/3f81b37d14bb23f861ad020608866b17c7b2f298/usbAdapter.png|alt=Arduino Micro with 2 jack inputs]]

## The programming
***
* Download & Install [Arduino IDE] (https://www.arduino.cc/en/Main/Software)
* Connect the board to a USB computer port (use USB to micro USB cable)
* On Arduino IDE select proper Board (e.g. Tools -> Board -> Arduino Micro) and proper Port (e.g. COMXX Arduino Micro)
* Load the project code to Arduino (open wiredKeyCode.ino and click upload icon)
* Enjoy

In order to test adapter please conect a jack switch and create a new button for Switch Control or Switch Access and test.
