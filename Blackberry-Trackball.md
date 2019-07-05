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

**Note: The BLUE and RED LEDs on these boards seem to be swapped!**

The Trackball LED pins are the Anode side of the LED - for example:

BLU Pin --- 180 ohm --- BLU LED --- GND

You can make the trackball light up different colours dependoing on which of the four LEDs are supplied VCC voltage.  

The Gotek has two LED lights:

* L4 - Green for activity (Connected to FPI5V_DSELn)
* L5 - Red for power (Connected to DISP_DIO)

The Cathode side of these LEDs are connected to the Gotek MCU on pins that normally pulled up to VCC.

![](../blob/master/Gotek%20-%20Led%20Pins.png?raw=true)

![](../blob/master/trackball/blackberry%20trackball%20breakout%20-%20glow.png?raw=true)



