# Blackberry Trackball

An alternative to a Rotary Encoder is the Blackberry Trackball. These breakout boards can be found relatively cheaply on Amazon, eBay, Alibaba, etc.

They have the following features:

* UP, DOWN, LEFT, RIGHT hall-effect sensors.
* BLUE, RED, GREEN and WHITE LEDs (via 180 ohm resitors).
* Push to make dome switch (Pulled up VCC by 10K ohm resistor).

![](../blob/master/trackball/blackberry%20trackball%20breakout.png?raw=true)

# Connecting to Gotek

## Navigation

You can choose to either connect the DOWN/UP or LEFT/RIGHT (or join DOWN/LEFT and UP/RIGHT for both) to the Gotek.

Connect the pins to the J7 Pins 1 and 2:

![](../blob/master/Gotek%20-%20J7%20Pins.png?raw=true)

## Select Button

Connect the **BTN** pin of the Trackball board to the **JA** pin on the Gotek.

![](../blob/master/Gotek%20-%20Jumper%20Pins.png?raw=true)

## Lights

The Gotek has two LED lights:

* L4 - Green for power
* L5 - Red for activity

![](../blob/master/Gotek%20-%20Led%20Pins.png?raw=true)

![](../blob/master/trackball/blackberry%20trackball%20breakout%20-%20glow.png?raw=true)



