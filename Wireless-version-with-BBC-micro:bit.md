![Circuit Diagram](https://github.com/arks71/45-Second-Timer/blob/master/ReceiverWithMicrobit/LargeDigits%20with%20Microbit%20Serial%20Interface_bb.png)

The parts used are:

* 2 x 7-Segment Display - 6" (Red) (COM-08530) ( https://coolcomponents.co.uk/products/7-segment-display-6-5-red?_pos=5&_sid=1bd4184d7&_ss=r )
* 2 x SparkFun Large Digit Driver (WIG-13279) ( https://coolcomponents.co.uk/products/sparkfun-large-digit-driver?_pos=1&_sid=1b855da1f&_ss=r )
* RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r )
* 1 Microbit ( https://coolcomponents.co.uk/collections/micro-bit/products/bbc-micro-bit-official-board-only )
* 1 (or more) Microbit watch kits (https://coolcomponents.co.uk/products/micro-bit-watch-kit?_pos=1&_sid=1c3042b49&_ss=r )
* 2 CR2025 batteries for each of the Microbit watch kits (e.g. https://www.amazon.co.uk/Duracell-Specialty-2025-designed-wearables/dp/B003UP1OAM/ref=sr_1_3?dchild=1&keywords=cr2025&qid=1585847507&sr=8-3 )
* 1 Microbit Edge Connector for the Microbit plugged into the receiver (e.g. https://coolcomponents.co.uk/products/edge-connector-breakout-board-for-bbc-micro-bit-pre-built?_pos=3&_sid=8f50acdd6&_ss=r )

Depending on how it will be powered

* Mains Power Supply ( https://coolcomponents.co.uk/products/pro-elec-12v-3a-barrel-jack-power-supply?_pos=1&_sid=c171ed039&_ss=r ) or
* Digislider 12 volt power 8 x AA battery holder case with 2.1mm x 5.5mm DC Plug and On/Off Switch 12V | for CCTV, DIY, Arduinos, motors, solenoids, LED strips (1 pack) ( https://www.amazon.co.uk/gp/product/B07YV4KV5Z/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1 )
* Duracell Plus AA Alkaline Batteries, 1.5 V, LR06 MX1500, Pack of 12 ( https://www.amazon.co.uk/gp/product/B005EJFLJC/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1 )

For mounting on a case -

* Plastic Screws - e.g. https://www.amazon.co.uk/gp/product/B076FTBPL1/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1

Plus worth having a digital multimeter to hand, a soldering kit, insulation tape, sample electronic bits and pieces 
(not yet tested how long the battery version works for - so always have spare batteries to hand. )

You'll also need various jumper wires to connect the large digits drivers together and to the Arduino, and also the keyboard to the Arduino, e.g. 6 short (e.g. 10cm) female to female for the 2 driver connections, but 6 longer (e.g. 20cm or more) x male to female for the Arduino to driver connection, and 3 x longer male to female for the keypad to Arduino. A USB micro cable to upload the software to the Arduino.

I've now updated my 'Wearable' micro:bit version of the timer, so that it can be used to stop/start the timer via the micro:bit radio, using the micro:bit plugged into the receiver.  See my 'Wearable' project for the source code to load onto all of the microbits.  ( Project here - https://github.com/arks71/45SecondTimer-Wearable  , source here - https://github.com/arks71/45SecondTimer-Wearable/blob/master/microbit-Roller-Hockey-45-second-timer-with-serial.ts )