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

These are in the subfolders

* 45SecondTimer-StandaloneAnalog
* 45SecondTimer-StandaloneDigital
* ReceiverWithNRF24L01
* ReceiverWithMicrobit

Corresponding circuit diagrams are now in the subfolders.

For the wireless versions - you'll either need a second Arduino with a nrf24l01 chip, or one or more micro:bits running my 'wearable' timer software

The parts used are:
* 2 x 7-Segment Display - 6" (Red) (COM-08530) ( https://coolcomponents.co.uk/products/7-segment-display-6-5-red?_pos=5&_sid=1bd4184d7&_ss=r )
* 2 x SparkFun Large Digit Driver (WIG-13279)  ( https://coolcomponents.co.uk/products/sparkfun-large-digit-driver?_pos=1&_sid=1b855da1f&_ss=r )
* RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r )
* Octopus ADKeypad ( https://uk.pi-supply.com/products/octopus-adkeypad )

Depending on how it will be powered
* Mains Power Supply ( https://coolcomponents.co.uk/products/pro-elec-12v-3a-barrel-jack-power-supply?_pos=1&_sid=c171ed039&_ss=r )
or
* Digislider 12 volt power 8 x AA battery holder case with 2.1mm x 5.5mm DC Plug and On/Off Switch 12V | for CCTV, DIY, Arduinos, motors, solenoids, LED strips (1 pack)  ( https://www.amazon.co.uk/gp/product/B07YV4KV5Z/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1 )
* Duracell Plus AA Alkaline Batteries, 1.5 V, LR06 MX1500, Pack of 12  ( https://www.amazon.co.uk/gp/product/B005EJFLJC/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1 )

For the V2 Wireless version - you'll also need
* A second RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r )
* 2 x NRF24L01+ 2.4GHz Wireless RF Transceiver Module ( a pack of 6 can be bought here - https://www.amazon.co.uk/gp/product/B07ZH2S5Y3/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1 )

For mounting on a case - 
* Plastic Screws - e.g. https://www.amazon.co.uk/gp/product/B076FTBPL1/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1

Plus worth having a digital multimeter to hand, a soldering kit, insulation tape, sample electronic bits and pieces for constructing your own buttons if needed (e.g. https://www.amazon.co.uk/gp/product/B0725WHWMM/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1 )

(not yet tested how long the battery version works for - so always have spare batteries to hand. )

You'll also need various jumper wires to connect the large digits drivers together and to the Arduino, and also the keyboard to the Arduino, e.g. 6 short (e.g. 10cm) female to female for the 2 driver connections, but 6 longer (e.g. 20cm or more) x male to female for the Arduino to driver connection, and 3 x longer male to female for the keypad to Arduino.   A USB micro cable to upload the software to the Arduino.  

For the standalone version with the buttons connected directly to the Arduino - the large digits are connected to the Arduino as per the Sparkfun hookup guide, the analog keypad is connected to GND, 3.3V and Analog A0 on the Arduino.  (You may need to experiment with the values for the readings on the buttons to see what works best within the software. )  I've set mine up for the 2 red buttons to start/reset, and the 3 blue buttons to stop the timer.

For the wirelessly controlled version - I've made a temporary shoe-box mount with the numbers on the outside and the Arduino/wirless receiver on the inside and a second Arduino with buttons connected to it that can be powered from the battery pack .  This way the digits can be placed elsewhere than the timekeepers desk - but they'll need to be secure from flying hockey balls.  My sample screen shots and code allow for both the analog keypad and digital buttons being connected but in reality you don't need both, so you can remove the irrelevant bits from the Arduino transmitter code file.

A sample project for testing the wireless communications and includes a sample circuit for a digital button is here - https://create.arduino.cc/projecthub/muhammad-aqib/nrf24l01-interfacing-with-arduino-wireless-communication-0c13d4  .  (If you use the digital buttons for your project, then you'll need to create two of them.)

I've now updated my 'Wearable' micro:bit version of the timer, so that it can be used to stop/start the timer via the micro:bit radio, using another micro:bit plugged into the receiver.  This way the nrf24l01 chips, 2nd Arduino etc are not required.  See the 'Wearable' project for more details.

![Receiver with Microbit circuit diagram](https://github.com/arks71/45-Second-Timer/blob/master/LargeDigits%20with%20Microbit%20Serial%20Interface_bb.png)