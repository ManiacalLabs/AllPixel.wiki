The [LEDStrip](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDStrip) and [LEDMatrix](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDMatrix) classes have many functions with which to update pixels directly, without needing an animation class. For example:

```python
#load the AllPixel driver. Works for LEDStrip AND LEDMatrix
from bibliopixel.drivers.serial_driver import *
driver = DriverSerial(num = 8*8, type = LEDTYPE.WS2812B)

#import the bibliopixel base classes
from bibliopixel import *

#Try LEDMatrix
led = LEDMatrix(driver, 
				rotation = MatrixRotation.ROTATE_0, 
				vert_flip = False,
				serpentine = True)

for x in range(8):
	for y in range(8):
		led.set(x, y, colors.hue2rgb((x*y*8)%256))
led.update()

raw_input("...")

#Now try with LEDStrip
led = LEDStrip(driver)

for i in range(8*8):
	led.set(i, colors.hue2rgb((i*4)%256))
led.update()

raw_input("...")

#turn everything off
led.all_off()
led.update()

```


&#9754; [[Matrix Example]]    |    [[Advanced - Multiple AllPixels]] &#9755;