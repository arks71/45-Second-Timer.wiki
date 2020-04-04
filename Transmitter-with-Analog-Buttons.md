If you use the receiver version using the nrf24l01 chips then you'll need a suitable transmitter to send the stop/start commands remotely to the receiver.

This folder is for the analog button version (i.e. Octopus ADKeypad)

![Sample image of transmitter with analog buttons connected](https://github.com/arks71/45-Second-Timer/blob/master/Transmitter-nrf24l01-analogbuttons/Transmitter%20with%20AnalogButtons.jpg)

The ADKeypad is connected to the GND, +5V and A0 pins of the Arduino.
The nrf24l01 chip is connected to the GND, +3.3V, and 9,10,11,12,13 pins.  (as per the wireless receiver model)

The parts used are:

* RedBoard Qwiic (DEV-15123) ( https://coolcomponents.co.uk/products/redboard-qwiic?_pos=1&_sid=f8780737b&_ss=r ) (one receiver and one transmitter)
* NRF24L01+ 2.4GHz Wireless RF Transceiver Module ( a pack of 6 can be bought here - https://www.amazon.co.uk/gp/product/B07ZH2S5Y3/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1 )
* Octopus ADKeypad ( https://uk.pi-supply.com/products/octopus-adkeypad )

Depending on how it will be powered

* Mains Power Supply ( https://coolcomponents.co.uk/products/pro-elec-12v-3a-barrel-jack-power-supply?_pos=1&_sid=c171ed039&_ss=r ) or
* Digislider 12 volt power 8 x AA battery holder case with 2.1mm x 5.5mm DC Plug and On/Off Switch 12V | for CCTV, DIY, Arduinos, motors, solenoids, LED strips (1 pack) ( https://www.amazon.co.uk/gp/product/B07YV4KV5Z/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1 )
* Duracell Plus AA Alkaline Batteries, 1.5 V, LR06 MX1500, Pack of 12 ( https://www.amazon.co.uk/gp/product/B005EJFLJC/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1 )

For mounting

* Plastic Screws - e.g. https://www.amazon.co.uk/gp/product/B076FTBPL1/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1

(not yet tested how long the battery version works for - so always have spare batteries to hand. )

You'll also need various jumper wires (get a selection of male to male and male to female wires)

A sample project for testing the wireless communications and includes a sample circuit for a digital button is here - https://create.arduino.cc/projecthub/muhammad-aqib/nrf24l01-interfacing-with-arduino-wireless-communication-0c13d4 . (If you use the digital buttons for your project, then you'll need to create two of them.)