The AllPixel uses a USB Serial connection to communicate with your computer and should automatically be recognized on Linux and Mac OS systems but will take a little extra work on Windows. If you are using Windows continue to the next section, otherwise jump to the end.

### Windows Driver Install

First download the [Windows INF file](https://raw.githubusercontent.com/ManiacalLabs/AllPixel/master/drivers/GenericSerialUSB.inf).

Next, plug in the AllPixel and wait for it to load the new device driver installer.

If you are running Windows XP or 7 then great: the driver install is easy. When it prompts for the driver, click 'Browse my computer for driver software' and then select the downloaded INF file and wait for the installer to complete.

If you are running Windows 8 or 8.1 things are a bit more complicated. Follow the [tutorial here](http://www.howtogeek.com/167723/how-to-disable-driver-signature-verification-on-64-bit-windows-8.1-so-that-you-can-install-unsigned-drivers/) to disable driver signing and choose the file downloaded INF file when prompted. 