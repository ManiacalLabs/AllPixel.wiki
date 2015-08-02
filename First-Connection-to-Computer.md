The AllPixel uses a USB Serial connection to communicate with your computer and should automatically be recognized on Linux and Mac OS systems but will take a little extra work on Windows. If you are using Windows continue to the next section, otherwise [[jump to the end|First-Connection-to-Computer#checking-device-connection]].

### Windows Driver Install

If running Windows 10, you can skip this entirely. The AllPixel will automatically be recognized as a USB Serial Device. If you are running Windows XP or 7 continue below. But if you are running Windows 8 or 8.1 follow the [[Windows 8/8.1 driver instructions|Windows 8.1 Driver Install]] then return here and complete the steps below.

First download the [Windows INF file](https://raw.githubusercontent.com/ManiacalLabs/AllPixel/master/drivers/GenericSerialUSB.inf) (right-click and save).

Next, plug in the AllPixel and wait for it to load the new device driver installer. Note that it is possible that you already had a generic USB Serial driver installed, for example from the Teensy series of devices which install a driver not specific to their device, that will work fine with the AllPixel. If this is the case, you will not get the install driver prompt.

When it prompts for the driver, click 'Browse my computer for driver software' and then select the downloaded INF file and wait for the installer to complete.

### Checking Device Connection

Now that the device is plugged in and driver installed if running Windows, let's check if it can be seen on the system. If you have multiple other USB Serial devices on your system, following the below instructions and then unplugging the AllPixel and running them again can be helpful at narrowing down which device name is the AllPixel. Fortunately, BiblioPixel and the [DriverSerial](https://github.com/ManiacalLabs/BiblioPixel/wiki/DriverSerial) class can automatically detect the device on most systems.

#### Windows

Launch the Device Manager via Start > Run > type "devmgmt.msc" and hit enter.

Scroll down to "Ports (COM & LPT)" and expand it and you should see a device called "AVR USB Serial" like below:

[[img/WinDevice.PNG]]

If, as stated above, you already had another generic USB Serial driver installed, it may have another name such as "Teensy USB Serial".

#### Mac OS

Launch the command line and run the following command:

```
ls /dev/tty.usb*
```

You should see something like the following:

[[img/MacDevice.png]]

The exact name may be different depending on any other installed devices or the OS version.


#### Linux

Launch the command line and run the following command:

```
ls /dev/ttyACM*
```

You should see something like the following:

[[img/LinuxDevice.png]]

The exact name may be different depending on any other installed devices or the OS version.

Now that the AllPixel is connected, continue on to [[Connecting the LEDs]].

&#9754; [[Installing Optional Components]]    |    [[Connecting the LEDs]] &#9755;