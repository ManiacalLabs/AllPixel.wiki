**First: Follow the BiblioPixel [installation instructions](https://github.com/ManiacalLabs/BiblioPixel/wiki/Installation).**

**NOTE! You must either install the 300 Ohm resistors or short the jumper pads at R6 and R7 for the AllPixel to communicate with the LEDs!**

The AllPixel has been designed in conjunction with [BiblioPixel](https://github.com/ManiacalLabs/BiblioPixel), allowing it to be controlled from anything that supports Python and USB Serial. Testing the AllPixel for the first time is easy. The supported LED types are listed below. **Be sure to change your LED type on line 4** ('type = LEDTYPE.xxxxxx').

* LPD8806
* WS2801
* WS2811
* WS2812
* WS2812B
* NEOPIXEL
* APA104
* WS2811_400
* TM1809
* TM1804
* TM1803
* UCS1903
* SM16716
* APA102
* LPD1886
* P9813

Download this code [here](https://raw.githubusercontent.com/wiki/ManiacalLabs/BiblioPixel/examples/AllPixelStripTest.py) (right-click and save as).
```python
#Load driver for your hardware, visualizer just for example
from bibliopixel.drivers.serial_driver import *
#set your LED type here
driver = DriverSerial(num = 10, type = LEDTYPE.LPD8806)

#load the LEDStrip class
from bibliopixel.led import *
led = LEDStrip(driver)

#load channel test animation
from bibliopixel.animation import StripChannelTest
anim = StripChannelTest(led)

try:
	anim.run()
except KeyboardInterrupt:
	led.all_off()
	led.update()
```

**[Dan] Need to mention that the device will reset?**

It should display something like this:
 
[[https://raw.githubusercontent.com/wiki/ManiacalLabs/BiblioPixel/img/strip_channel.gif]]


If the RGB ordering is correct, the pattern should start with 1 red led, 2 green leds, and 3 blue leds. If you see different colors, the count of each color tells you what the position for that color in the channel order. So, for example, if you see 1 Blue, and 2 Red, and 3 Green leds then the channel order should be BRG (Blue, Red, Green) and the driver should be configured as such:

```python
driver = DriverSerial(num = 10, type = LEDTYPE.LPD8806, c_order = ChannelOrder.BRG)
```