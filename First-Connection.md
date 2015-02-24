The AllPixel uses a USB Serial connection to communicate with your computer and should automatically be recognized on Linux and Mac OS systems but will take a little extra work on Windows. If you are using Windows continue to the next section, otherwise jump to the end.

### Windows Driver Install

First download the [Windows INF file](https://raw.githubusercontent.com/ManiacalLabs/AllPixel/master/drivers/GenericSerialUSB.inf).

If you are running Windows XP or 7 continue below. But if you are running Windows 8 or 8.1 follow the [[Windows 8 driver instructions|Windows 8.1 Driver Install]] then return here and complete the below steps.

Next, plug in the AllPixel and wait for it to load the new device driver installer.

If you are running Windows XP or 7 then great: the driver install is easy. When it prompts for the driver, click 'Browse my computer for driver software' and then select the downloaded INF file and wait for the installer to complete.

If you are running Windows 8 or 8.1 things are a bit more complicated since Windows 8 will not let you install unsigned drivers without jumping through a few hoops.