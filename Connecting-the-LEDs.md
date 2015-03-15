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

Those are the main chipsets that you'll come across on the market, if you are using one of the others supported by the AllPixel, you likely know exactly why you are using it over the other options.

The AllPixel provides 4 connection pins for hooking up your LEDs:

 **< PIC OF CONNECTOR HERE >**

- V+: Power output. Typically 5V but up to 12V supported for LEDs that require it. Required if powering via USB or the onboard power jack. But can be left disconnected if power is connected elsewhere.
- GND: Common ground. Even if not using USB or the power jack on the AllPixel for power, this connection is *required* so that the data and clock pins have a ground reference.
- CLK: The clock pin for chipsets that require clocked data. Refer to the table below to know if your chipset requires it.
- DATA: The pixel data output pin and required by *all* chipsets.

Basically, all chipsets will either have 3 or 4 connectors. 2 are always for ground and power. If there are 3 total wires, only Data is required but if there are 4 wires, both Data and Clock are required.

| Chipset            | type = LEDTYPE. | Data | Clock | Color Bits | Data Rate | PWM Rate
|--------------------|-----------------|------|-------|------------|-----------|----------
| LPD8806            | LPD8806         | √    | √     | 7          | 1-20Mbps  | 4kHz
| WS2801             | WS2801          | √    |       | 8          | 1Mbps     | 2.5kHz 
| WS2812 <sup>†</sup>| WS2812          | √    |       | 8          | 800kbps   | 400Hz
| WS2811 400kHz      | WS2811_400      | √    |       | 8          | 400kbps   | 400Hz
| APA102             | APA102          | √    | √     | 8          | ~24Mbps   | 20khz
| TM1809             | TM1809          | √    |       | 8          | 800kbps   | 400Hz
| TM1803             | TM1803          | √    |       | 8          | 400kbps   | 400Hz
| TM1804             | TM1804          | √    |       | 8          | 800kbps   | 400Hz 
| UCS1903            | UCS1903         | √    |       | 8          | 400kbps   | ?
| P9813              | P9813           | √    | √     | 8          | 1-15Mbps  | 4.5kHz
| SM16716            | SM16716         | √    | √     | 8          | ?         | ?  
| LPD1886            | LPD1886         | √    |       | 12         | 16Mbps    | 400Hz

† WS2812 is also known as NEOPIXEL, WS2812B, WS2811, APA104 but is *not* the same as WS2811 400kHz

Chart of LED types, required connections (data/clock), and recommended optional hardware. Also include 'type = LEDTYPE.xxxxxx' for each for easy reference? Probably do this in excel and insert image into wiki.

Include close-up of board LED connector.

Need to specify connection safety/best practices: disconnect power, observe proper ESD safety, etc.

&#9754; [[First Connection to Computer]]    |    [[Library Install and Strip Example]] &#9755;