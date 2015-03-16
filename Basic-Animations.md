The [LEDStrip](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDStrip) and [LEDMatrix](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDMatrix) classes have many functions with which to update pixels directly, without needing an animation class. For example (download [here](https://raw.githubusercontent.com/wiki/ManiacalLabs/AllPixel/examples/AllPixelRaw.py)):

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

Check out the Wiki for [LEDStrip](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDStrip) and [LEDMatrix](https://github.com/ManiacalLabs/BiblioPixel/wiki/LEDMatrix) to learn more about the functions available for directly setting pixels.

All of this just leads into what BiblioPixel really excels at... wrapping code like what you see above into animation classes. The benefit of using an animation class is that *many* mundane aspects of managing an animation are handled for you! All you need to do is write what happens for each new frame, but things like frame-rate, performance metrics, total number of frames to run, pushing the pixels to the display, and much more are taken care of for you!

For example (download [here](https://raw.githubusercontent.com/wiki/ManiacalLabs/AllPixel/examples/AllPixelAnim.py)):

```python
#load the AllPixel driver. Works for LEDStrip AND LEDMatrix
from bibliopixel.drivers.serial_driver import *
driver = DriverSerial(num = 8*8, type = LEDTYPE.WS2812B)

#import the bibliopixel base classes
from bibliopixel import *
from bibliopixel.animation import *
class BasicAnimTest(BaseStripAnim):
    def __init__(self, led):
        super(BasicAnimTest, self).__init__(led)
        #do any initialization here
  
    def step(self, amt = 1):
    	for i in range(8*8):
			self._led.set(i, colors.hue2rgb((i*4+self._step)%256))
        self._step += amt


#Now try with LEDStrip
led = LEDStrip(driver)

try:
	anim = BasicAnimTest(led)
	anim.run(fps=45)
except KeyboardInterrupt:
	#turn everything off if Ctrl+C is pressed
	led.all_off()
	led.update()

```

This is basically the same as the previous strip example from above but wrapped into an easy-to-reuse animation class. As you can see, you can easily change the framerate of the animation with the run() method. Note that run() will not return unless max_steps or untilComplete are used and their conditions are satisfied. This is why the animation is wrapped in a *try* block so that hitting Ctrl+C will quit the animation and then turn off all of the LEDs.

Animations can be written for use with both LEDStrip and LEDMatrix and much more detailed information about writing your own is available over at the [BiblioPixel Animation Wiki](https://github.com/ManiacalLabs/BiblioPixel/wiki/Writing-an-Animation).

&#9754; [[Matrix Example]]    |    [[Advanced - Multiple AllPixels]] &#9755;