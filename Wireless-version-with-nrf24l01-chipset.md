![Circuit Diagram](https://github.com/arks71/45-Second-Timer/blob/master/ReceiverWithNRF24L01/LargeDigits%20with%20wireless%20nrf24l01_bb.png)

The parts used are:

* 2 x 7-Segment Display - 6" (Red) (COM-08530) ( https://coolcomponents.co.uk/products/7-segment-display-6-5-red?_pos=5&_sid=1bd4184d7&_ss=r )
* 2 x SparkFun Large Digit Driver (WIG-13279) ( https://coolcomponents.co.uk/products/sparkfun-large-digit-driver?_pos=1&_sid=1b855da1f&_ss=r )
* 2 x RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r )  (one receiver and one transmitter)
* 2 x NRF24L01+ 2.4GHz Wireless RF Transceiver Module ( a pack of 6 can be bought here - https://www.amazon.co.uk/gp/product/B07ZH2S5Y3/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1 )


Depending on how the buttons are done for the transmitter
* Octopus ADKeypad ( https://uk.pi-supply.com/products/octopus-adkeypad )
or
* Breadboard ( https://www.amazon.co.uk/90mmx53mm-Solderless-Testing-Breadboard-SYB-46/dp/B00NPZ7KDW )
* 2 x Buttons + 2 x 10k Ohm Resistors (https://www.amazon.co.uk/gp/product/B0725WHWMM/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1)

Depending on how it will be powered

* Mains Power Supply ( https://coolcomponents.co.uk/products/pro-elec-12v-3a-barrel-jack-power-supply?_pos=1&_sid=c171ed039&_ss=r ) or
* Digislider 12 volt power 8 x AA battery holder case with 2.1mm x 5.5mm DC Plug and On/Off Switch 12V | for CCTV, DIY, Arduinos, motors, solenoids, LED strips (1 pack) ( https://www.amazon.co.uk/gp/product/B07YV4KV5Z/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1 )
* Duracell Plus AA Alkaline Batteries, 1.5 V, LR06 MX1500, Pack of 12 ( https://www.amazon.co.uk/gp/product/B005EJFLJC/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1 )

For mounting
* Plastic Screws - e.g. https://www.amazon.co.uk/gp/product/B076FTBPL1/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1

Plus worth having a digital multimeter to hand, a soldering kit, insulation tape, sample electronic bits and pieces for constructing your own buttons if needed (e.g. https://www.amazon.co.uk/gp/product/B0725WHWMM/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1 )

(not yet tested how long the battery version works for - so always have spare batteries to hand. )

You'll also need various jumper wires to connect the large digits drivers together and to the Arduino, and also the keyboard to the Arduino, e.g. 6 short (e.g. 10cm) female to female for the 2 driver connections, but 6 longer (e.g. 20cm or more) x male to female for the Arduino to driver connection, and 3 x longer male to female for the keypad to Arduino. A USB micro cable to upload the software to the Arduino.

For the wirelessly controlled version - I've made a temporary shoe-box mount with the numbers on the outside and the Arduino/wirless receiver on the inside and a second Arduino with buttons connected to it that can be powered from the battery pack . This way the digits can be placed elsewhere than the timekeepers desk - but they'll need to be secure from flying hockey balls. My sample screen shots and code allow for both the analog keypad and digital buttons being connected but in reality you don't need both, so you can remove the irrelevant bits from the Arduino transmitter code file.

A sample project for testing the wireless communications and includes a sample circuit for a digital button is here - https://create.arduino.cc/projecthub/muhammad-aqib/nrf24l01-interfacing-with-arduino-wireless-communication-0c13d4 . (If you use the digital buttons for your project, then you'll need to create two of them.)
