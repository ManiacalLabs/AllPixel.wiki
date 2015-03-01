**NOTE! You must either install the 300 Ohm resistors or short the jumper pads at R6 and R7 for the AllPixel to communicate with the LEDs!** 
[[LINK TO POWER|Installing-Optional-Components#21mm-dc-barrel-jack]]

### 2x 300 Ohm 1/8W DATA and CLOCK resistors (R6 and R7)
These resistors add a measure of current protection to the Data and Clock lines on the LEDs. As with the capacitor, some strips require one or both of these resistors to be installed to ensure correct and reliable use.  
**Note:** If you choose not to use one or both resistors, you must **short the solder pads at R6 and R7** to allow any connected strips to function.

### 2.1mm DC Barrel Jack
The barrel jack allows for easy connection of an external LED power supply (note that this connection will not power the AllPixel itself). The AllPixel is designed to safely handle **up to 5A** on this connection. See later sections for tips on powering longer runs of LEDs with higher maximum current draws. 

### 4-pin Screw Terminal Block
The screw terminal block can be installed to enable quick connection and removal of LED strips.

### 1000uF Capacitor
This capacitor sits over the strip Power and Ground lines and helps smooth out the power for the LEDs. Some strips are more sensitive to power rail conditions and recommend such a capacitor be installed for reliable use. Regardless of the strip type, there isn't any harm in installing this capacitor.

### 1N5817 Schottky Diode (a.k.a the USB power diode)
Installing this diode allows for **very small runs** of LEDs to be powered directly off of the AllPixel's USB connection. This would allow you to drive a few LEDs directly off your PC or laptop without the need for an external power supply.  
**Caution:** Do not connect an external power supply to the barrel jack or elsewhere on the LED strip if using the USB power diode.  
**Caution:** This feature is intended to allow for a few hundred milliamps of current (PC USB ports typically supply up to 500mA TOTAL).   
**Note:** It is strongly recommended to limit the maximum LED brightness in software to decrease the total current draw when using the USB power diode.

### 4-pin 0.1" male header
This header can be soldered in place of the 4-pin screw terminal to allow the AllPixel to be used on a breadboard. 
