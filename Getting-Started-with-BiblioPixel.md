**First: Follow the BiblioPixel [installation instructions](https://github.com/ManiacalLabs/BiblioPixel/wiki/Installation).**

The AllPixel has been designed in conjunction with [BiblioPixel](https://github.com/ManiacalLabs/BiblioPixel), allowing it to be controlled from anything that supports Python and USB Serial. Testing the AllPixel for the first time is easy. Be sure to change your LED type on line 4. Available types are:

```python
class LEDTYPE:
    GENERIC = 0 #Use if the serial device only supports one chipset
    LPD8806 = 1
    WS2801  = 2
    #These are all the same
    WS2811 = 3
    WS2812 = 3
    WS2812B = 3
    NEOPIXEL = 3
    #400khz variant of above
    WS2811_400 = 4

    TM1809 = 5
    TM1804 = 5
    TM1803 = 6
    UCS1903 = 7
    SM16716 = 8
```

Download this code [here](https://raw.githubusercontent.com/wiki/ManiacalLabs/BiblioPixel/examples/AllPixelStripTest.py).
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
driver = DriverSerial(num = 10, type = LEDTYPE.LPD8806, c_order = ChannelOrder.BRG)
```
