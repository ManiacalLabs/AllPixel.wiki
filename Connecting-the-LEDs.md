First up, a little primer on the different types of LEDs:

| Chipset | Wires | Color Bits | Data Rate | PWM Rate
|---------|-----------|-------|------------|---------------|----------
| LPD8806 | 4 | 7 | 1-20Mbps | 4kHz
| WS2801 | 4 | 8 | 1Mbps | 2.5kHz 
| WS2811 | 3 | 8 | 800kbps | 400Hz
| WS2812B | 3 | 8 | 800kbps | 400Hz
| APA102 | 4 | 8 | ~24Mbps | 20khz
| TM1809 | 3 | 8 | 800kbps | 400Hz
| TM1803 | 3 | 8 | 400kbps | 400Hz
| TM1804 | 3 | 8 | 800kbps | 400Hz 
| UCS1903 | 3 | 8 | 400kbps | unknown 
| P9813 | 4 | 8 | 1-15Mbps | 4.5kHz
| SM16716 | 4 | 8 | ? | ?  
| LPD1886 | 3 | 12 | 16Mbps | 400Hz

Chart of LED types, required connections (data/clock), and recommended optional hardware. Also include 'type = LEDTYPE.xxxxxx' for each for easy reference? Probably do this in excel and insert image into wiki.

Include close-up of board LED connector.

Need to specify connection safety/best practices: disconnect power, observe proper ESD safety, etc. 