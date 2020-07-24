# This page is now obsolete. It has now moved to https://sites.google.com/one-n.co.uk/amiga-guides/gotek/blackberry-trackball


***


# Blackberry Trackball

An alternative to a Rotary Encoder is the Blackberry Trackball. These breakout boards can be found relatively cheaply on Amazon, eBay, Alibaba, etc.

They have the following features:

* UP, DOWN, LEFT, RIGHT hall-effect sensors for navigation.
* BLUE, RED, GREEN and WHITE surface mount LEDs (via 180 ohm resistors) behind trackball.
  * **Note: The BLUE and RED LEDs on these boards seem to be swapped!**
* Push to make dome switch (Pulled up VCC by 10K ohm resistor, push to make to GND).

![](../blob/master/trackball/blackberry%20trackball%20breakout.png?raw=true)

# Connecting to Gotek

## Navigation

You can choose to either connect the DOWN/UP or LEFT/RIGHT (or join DOWN/LEFT and UP/RIGHT for both) to the Gotek.

Connect the pins to the J7 Pins 1 and 2:

![](../blob/master/Gotek%20-%20J7%20Pins.png?raw=true)

## Button

Connect the **BTN** pin of the Trackball board to the **JA** pin on the Gotek.

![](../blob/master/Gotek%20-%20Jumper%20Pins.png?raw=true)

## Lights

The Trackball LED pins are the **Anode** side of the LED:

![](../blob/master/trackball/Blackberry%20Trackball%20Breakout%20-%20LED%20schematic.png?raw=true)

You can make the trackball light up different colours depending on which of the four LEDs are supplied VCC voltage.  

On the Gotek there are typically two LED lights:

* L4 - Green for activity (Connected to FPI5V_DSELn - Pin 14 (PA0-WKUP))
* L5 - Red for power (Connected to DISP_DIO - Pin 29 (PB10))

The **Cathode** side of these LEDs are connected to the Gotek MCU on pins (FPI5V_DSELn and DISP_DIO) that are pulled up to VCC, and are **active low**.

This means that inverter circuit is required if you want to drive the LEDs on the Trackball board correctly.

![](../blob/master/Gotek%20-%20Led%20Pins.png?raw=true)

A suggested setup would be:

**(Note: The BLUE and RED LEDs on these boards seem to be swapped!)**

* For Power light: Connect **RED** to **L3/L5 +**
* For Activity light: Connect **BLUE** to **L4 -** 

Without an inverter circuit connected the Activity light you will have the following behaviour:

* Trackball is lit a purple colour when the Gotek is powered on.
* Trackball is lit a blue colour when there is disk activity.

With an inverter circuit connected the Activity light you will have the following behaviour:

* Trackball is lit a blue colour when the Gotek is powered on.
* Trackball is lit a purple colour when there is disk activity.

An example of how an inverter circuit works in this setup can be seen below - click on the L/H switch to simulate the signal:

[Blackberry Trackball - LED - Inverter Circuit](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+10.20027730826997+52+5+50%0At+112+224+160+224+0+1+0.5609535755975489+0.5914099258402605+100%0Ar+416+288+416+224+0+180%0AR+160+48+160+16+0+0+40+3.3+0+0+0.5%0AL+32+224+-176+224+0+1+false+3.3+0%0Ar+160+208+160+48+0+10000%0Ar+32+224+112+224+0+10000%0A162+416+288+416+336+2+default-led+1+0+0+0.01%0Ag+416+336+416+368+0%0At+256+208+304+208+0+1+-3.269543649757288+0.030122908066863806+100%0Aw+160+48+304+48+0%0Aw+160+208+256+208+0%0Ag+160+320+160+352+0%0Aw+160+240+160+320+0%0Aw+304+48+304+192+0%0Aw+304+224+416+224+0%0Ax+349+413+465+416+4+14+Trackball%5CsRed%5CsLED%0Ab+387+391+444+198+0%0Ax+-263+259+18+262+4+14+FPI5V_DSELn%5Cs%5Cq%5CsSTM32%5CsPin%5Cs14%5Cs(PA0-WKUP)%0Ab+33+427+330+-6+0%0Ab+27+233+36+216+0%0Ab+382+232+391+215+0%0Ax+-102+203+12+206+4+14+L4%5Cs(-)%5CsCathode%5CsPin%0Ab+547+391+604+198+0%0Aw+576+48+576+224+0%0Ag+576+336+576+368+0%0A162+576+288+576+336+2+default-led+0+0+1+0.01%0Ar+576+288+576+224+0+180%0Aw+576+48+304+48+0%0Ax+508+415+627+418+4+14+Trackball%5CsBlue%5CsLED%0Ax+121+408+277+411+4+24+Inverter%5CsCircuit%0A)

![](../blob/master/trackball/blackberry%20trackball%20breakout%20-%20glow.png?raw=true)



