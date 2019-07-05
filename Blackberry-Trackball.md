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

* L4 - Green for activity (Connected to FPI5V_DSELn)
* L5 - Red for power (Connected to DISP_DIO)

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

![](../blob/master/trackball/blackberry%20trackball%20breakout%20-%20glow.png?raw=true)



