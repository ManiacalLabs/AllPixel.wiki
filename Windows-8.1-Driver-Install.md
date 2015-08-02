Windows 8 and 8.1 require digitally signed drivers, but the AllPixel uses a generic USB Serial driver which is unsigned. So there's a few hoops to jump through in order to install the driver. If still on Windows 8 follow the directions [here](https://learn.sparkfun.com/tutorials/disabling-driver-signature-on-windows-8). But if running 8.1, follow the directions below:

First download the [Windows INF file](https://raw.githubusercontent.com/ManiacalLabs/AllPixel/master/drivers/GenericSerialUSB.inf) (right-click and save).

Press the Win + C keyboard combination to bring up the Charms Bar, then click on the Settings Charm.

[[img/Win8Driver_1.png]]

Head into the Modern Control Panel, so go ahead and click on the Change PC settings link.

[[img/Win8Driver_2.png]]

When the Control Panel opens, switch over to the “Update & recovery” section.

[[img/Win8Driver_3.png]]

Then click on the Recovery option on the left hand side.

[[img/Win8Driver_4.png]]

You will see an advanced startup section appear on the right hand side. You will need to click on the “Restart now” button.

[[img/Win8Driver_5.png]]

Once your Computer has rebooted you will need to choose the Troubleshoot option.

[[img/Win8Driver_6.png]]

Head into Advanced options.

[[img/Win8Driver_7.png]]

Then Startup Settings.

[[img/Win8Driver_8.png]]

Since we are modifying boot time configuration settings, you will need to restart your Computer one last time.

[[img/Win8Driver_9.png]]

You will be given a list of startup settings that you can change. The one we are looking for is “Disable driver signature enforcement”. To choose the setting, you will need to press the F7 key.

[[img/Win8Driver_10.png]]

That’s all there is to it. Your PC will then reboot and you will be able to install unsigned drivers without any error message.

Once your computer has rebooted, return to the [[final steps|First-Connection-to-Computer#windows-driver-install]] to complete the process.