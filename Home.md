# Welcome to the 45-Second-Timer wiki!

![45 Second Timer - Shoebox mount](https://github.com/arks71/45-Second-Timer/blob/master/IMG_20200321_140601_005.jpg)

This project is for a standalone 45 second timer for Roller Hockey that can be operated by a third referee from the timekeepers desk.  

A sample video of it in operation is here - https://github.com/arks71/45-Second-Timer/blob/master/VID_106061130_020545_822.mp4 .  This video is of the Wirelessly controlled v2 version.

It's derived from the Sparkfun Large Digit Driver guide ( https://learn.sparkfun.com/tutorials/large-digit-driver-hookup-guide/all ).  You'll need to be able to solder the large digit drivers to the 7 segment displays - but if I was capable of doing that - it can't be that hard.

To upload the software to the Arduino, you'll need the Arduino IDE - see a guide on installing it here - https://learn.sparkfun.com/tutorials/installing-arduino-ide , and possibly also install drivers for your Arduino - the Redboard Qwiic drivers are here - https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers

There are a number of variants depending on how you want to use the timer.

* [Stand alone version using an analog button keypad](https://github.com/arks71/45-Second-Timer/wiki/Standalone-version-with-analog-buttons)
* [Stand alone version using a digital button keypad](https://github.com/arks71/45-Second-Timer/wiki/Standalone-version-with-digital-buttons)
* [Wireless version using an nrf24l01 chipset](https://github.com/arks71/45-Second-Timer/wiki/Wireless-version-with-nrf24l01-chipset)
* [Wireless version using a micro:bit for wireless comms](https://github.com/arks71/45-Second-Timer/wiki/Wireless-version-with-BBC-micro:bit)
* [Transmitter for wireless version #3 with digital buttons](https://github.com/arks71/45-Second-Timer/wiki/Transmitter-with-Digital-Buttons)
* [Transmitter for wireless version #3 with analog buttons](https://github.com/arks71/45-Second-Timer/wiki/Transmitter-with-Analog-Buttons)

These are in the subfolders

* 45SecondTimer-StandaloneAnalog
* 45SecondTimer-StandaloneDigital
* ReceiverWithNRF24L01
* ReceiverWithMicrobit
* Transmitter-nrf24l01-digitalbuttons
* Transmitter-nrf24l01-analogbuttons

Corresponding circuit diagrams are now in the subfolders, and follow the links in the Wiki for the parts list for each version.  

