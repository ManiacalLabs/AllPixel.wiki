The AllPixel has been designed in conjunction with [BiblioPixel](https://github.com/ManiacalLabs/BiblioPixel), allowing it to be controlled from anything that supports Python and USB Serial. Follow the BiblioPixel [installation instructions](https://github.com/ManiacalLabs/BiblioPixel/wiki/Installation) to get it setup and then testing the AllPixel for the first time couldn't be simpler.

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

It should display something like this:
 
[[https://raw.githubusercontent.com/wiki/ManiacalLabs/BiblioPixel/img/strip_channel.gif]]


If the RGB ordering is correct, the pattern should start with 1 red led, 2 green leds, and 3 blue leds. If you see different colors, the count of each color tells you what the position for that color in the channel order. So, for example, if you see 1 Blue, and 2 Red, and 3 Green leds then the channel order should be BRG (Blue, Red, Green) and the driver should be configured as such:

```python
driver = DriverLPD8806(num, c_order = ChannelOrder.BRG)
```

The ChannelOrder enumeration lives in [[bibliopixel.drivers.driver_base|DriverBase]] and contains options for all six possible channel orders.