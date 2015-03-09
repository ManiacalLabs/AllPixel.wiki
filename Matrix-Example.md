Now that you have LEDs working in one dimension, let's talk about two dimensions! This is a bit of an advanced topic but needs to be covered. If you do not plan on using the AllPixel to control a matrix of LEDs, feel free to skip to the [[next topic|Basic Animations]].

First, to be clear, the AllPixel will not control "true" LED matrices where each pixel actually does have a real (x,y) coordinate. Instead, BiblioPixel provides the ability to map (x,y) coordinates to the one-dimensional index of an LED strip. As far as the AllPixel is concerned, it's an LED strip like any other. But by informing BiblioPixel of how you have laid out the strip into a matrix you can display two dimensional animations with ease. For example, the below matrices are all logically strips, even if their pixels are laid out in a matrix.

< picture of LED Strip matrix here >

Let's start with something simple. Download this code [here](https://raw.githubusercontent.com/wiki/ManiacalLabs/AllPixel/examples/AllPixelMatrixTest.py) (right-click and save as).

```python
import bibliopixel
#causes frame timing information to be output
bibliopixel.log.setLogLevel(bibliopixel.log.DEBUG)

#Load driver for the AllPixel
from bibliopixel.drivers.serial_driver import *
#set number of pixels & LED type here 
driver = DriverSerial(num = 8*8, type = LEDTYPE.WS2812B)

#load the LEDMatrix class
from bibliopixel.led import *
#change rotation, vert_flip, and serpentine as needed by your display
led = LEDMatrix(driver, 
				rotation = MatrixRotation.ROTATE_0, 
				vert_flip = False,
				serpentine = True)

#load matrix calibration test animation
from bibliopixel.animation import MatrixCalibrationTest
anim = MatrixCalibrationTest(led)

try:
	#run the animation
    anim.run()
except KeyboardInterrupt:
	#Ctrl+C will exit the animation and turn the LEDs offs
    led.all_off()
    led.update()

```


&#9754; [[Library Install and Strip Example]]    |    [[Basic Animations]] &#9755;