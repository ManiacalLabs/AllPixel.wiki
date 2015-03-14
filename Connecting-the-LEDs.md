First up, a little primer on the different types of LEDs:

The AllPixel supports all the popular LED chipsets and a bunch of the not so popular ones. The most common ones you will see are:

- **WS2812**: A cheap, 1-wire interface chipset, integrated directly into either and SMD5050 or 8-12mm through-hole LED. Typically cheapest option, but slow data and PWM rate. There are many variants that all use the same protocol:
    - **Neopixel**: Adafruit's brand name for all of this type of LED
    - **WS2812B**: The 4 pin variant of the SMD5050 package (which originally came with 6 pins as the WS2812).
    - **WS2811**: Bare-IC variant typically used for Christmas style lights and 12V strips (3 RGB LEDs per IC)
    - **WS2811 400kHz**: Original version of the chipset that runs at 400kHz unlike all newer versions that run at 800kHz. You **must** use LEDTYPE.WS2811_400 when using this variant. These are rare now.
    - **APA104**: A knock-off by APA Corporation, related to the APA102 but uses the WS2812 protocol.
- **APA102**: Our current favorite and *New Kid on the Block*. Chipset is integrated into an SMD5050 LED like the WS2812 but uses 2-wire interface instead and supports up to 24Mbps and a whopping 20kHz PWM rate. It is currently sold under the "DotStar" name by Adafruit.
- **LPD8806**: Oldie but still a goody, this chipset is a 2 wire interface that can manage 20Mbps and high PWM rate. The downsides are that each IC controls 2 LEDs and it only has 7 bits per channel instead of 8 so it can only handle 1/8th as many colors.
- **WS2801**: Mid-price, 2-wire interface with great 8-bit per channel color but only 1Mbps data rate and decent, 2.5kHz, PWM rate.

| Chipset                | LEDTYPE                  | Data | Clock | Color Bits | Data Rate | PWM Rate
|------------------------|--------------------------|------|-------|------------|-----------|----------
| LPD8806                |type = LEDTYPE.LPD8806    | √    | √     | 7          | 1-20Mbps  | 4kHz
| WS2801                 |type = LEDTYPE.WS2801     | √    |       | 8          | 1Mbps     | 2.5kHz 
| WS2812 <sup>†</sup>    |type = LEDTYPE.WS2812     | √    |       | 8          | 800kbps   | 400Hz
| WS2811 400kHz          |type = LEDTYPE.WS2811_400 | √    |       | 8          | 400kbps   | 400Hz
| APA102                 |type = LEDTYPE.APA102     | √    | √     | 8          | ~24Mbps   | 20khz
| TM1809                 |type = LEDTYPE.TM1809     | √    |       | 8          | 800kbps   | 400Hz
| TM1803                 |type = LEDTYPE.TM1803     | √    |       | 8          | 400kbps   | 400Hz
| TM1804                 |type = LEDTYPE.TM1804     | √    |       | 8          | 800kbps   | 400Hz 
| UCS1903                |type = LEDTYPE.UCS1903    | √    |       | 8          | 400kbps   | ?
| P9813                  |type = LEDTYPE.P9813      | √    | √     | 8          | 1-15Mbps  | 4.5kHz
| SM16716                |type = LEDTYPE.SM16716    | √    | √     | 8          | ?         | ?  
| LPD1886                |type = LEDTYPE.LPD1886    | √    |       | 12         | 16Mbps    | 400Hz

† WS2812 is also known as NEOPIXEL, WS2812B, WS2811, APA104 but is *not* the same as WS2811 400kHz

Chart of LED types, required connections (data/clock), and recommended optional hardware. Also include 'type = LEDTYPE.xxxxxx' for each for easy reference? Probably do this in excel and insert image into wiki.

Include close-up of board LED connector.

Need to specify connection safety/best practices: disconnect power, observe proper ESD safety, etc.

&#9754; [[First Connection to Computer]]    |    [[Library Install and Strip Example]] &#9755;