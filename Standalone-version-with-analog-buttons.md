![Circuit Diagram](https://github.com/arks71/45-Second-Timer/blob/master/45SecondTimer-StandaloneAnalog/LargeDigits%20standalone_bb.png)

The parts used are:

* 2 x 7-Segment Display - 6" (Red) (COM-08530) ( https://coolcomponents.co.uk/products/7-segment-display-6-5-red?_pos=5&_sid=1bd4184d7&_ss=r )
* 2 x SparkFun Large Digit Driver (WIG-13279) ( https://coolcomponents.co.uk/products/sparkfun-large-digit-driver?_pos=1&_sid=1b855da1f&_ss=r )
* RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r )
* Octopus ADKeypad ( https://uk.pi-supply.com/products/octopus-adkeypad )

Depending on how it will be powered

* Mains Power Supply ( https://coolcomponents.co.uk/products/pro-elec-12v-3a-barrel-jack-power-supply?_pos=1&_sid=c171ed039&_ss=r ) or
* Digislider 12 volt power 8 x AA battery holder case with 2.1mm x 5.5mm DC Plug and On/Off Switch 12V | for CCTV, DIY, Arduinos, motors, solenoids, LED strips (1 pack) ( https://www.amazon.co.uk/gp/product/B07YV4KV5Z/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1 )
* Duracell Plus AA Alkaline Batteries, 1.5 V, LR06 MX1500, Pack of 12 ( https://www.amazon.co.uk/gp/product/B005EJFLJC/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1 )

For mounting on a case -

* Plastic Screws - e.g. https://www.amazon.co.uk/gp/product/B076FTBPL1/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1

Plus worth having a digital multimeter to hand, a soldering kit, insulation tape, sample electronic bits and pieces for constructing your own buttons if needed (e.g. https://www.amazon.co.uk/gp/product/B0725WHWMM/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1 )

(not yet tested how long the battery version works for - so always have spare batteries to hand. )

You'll also need various jumper wires to connect the large digits drivers together and to the Arduino, and also the keyboard to the Arduino, e.g. 6 short (e.g. 10cm) female to female for the 2 driver connections, but 6 longer (e.g. 20cm or more) x male to female for the Arduino to driver connection, and 3 x longer male to female for the keypad to Arduino. A USB micro cable to upload the software to the Arduino.

For the standalone version with the buttons connected directly to the Arduino - the large digits are connected to the Arduino as per the Sparkfun hookup guide, the analog keypad is connected to GND, 3.3V and Analog A0 on the Arduino. (You may need to experiment with the values for the readings on the buttons to see what works best within the software. ) I've set mine up for the 2 red buttons to start/reset, and the 3 blue buttons to stop the timer.
