The AllPixel uses a USB Serial connection to communicate with your computer and should automatically be recognized on Linux and Mac OS systems but will take a little extra work on Windows. If you are using Windows continue to the next section, otherwise jump to the end.

### Windows Driver Install

First download the [Windows INF file](https://raw.githubusercontent.com/ManiacalLabs/AllPixel/master/drivers/GenericSerialUSB.inf).

If you are running Windows XP or 7 continue below. But if you are running Windows 8 or 8.1 follow the [[Windows 8 driver instructions|Windows 8.1 Driver Install]] then return here and complete the steps below.

Next, plug in the AllPixel and wait for it to load the new device driver installer.

When it prompts for the driver, click 'Browse my computer for driver software' and then select the downloaded INF file and wait for the installer to complete.

### Checking Device Connection

Now that the device is plugged in and driver installed if running Windows, let's check if it can be seen on the system.

#### Windows

Launch the Device Manager via Start > Run > type "devmgmt.msc" and hit enter.

Scroll down to "Ports (COM & LPT)" and expand it and you should see a device called "AVR USB Serial" like below:

[[img/WindowsDevice.png]]


