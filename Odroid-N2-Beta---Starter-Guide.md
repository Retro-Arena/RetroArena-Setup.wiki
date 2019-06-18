This guide assumes you know how to download and burn a copy of the image on your SD card, to be used on an Odroid-N2.

1. Once you have burned the image on the card, insert it into the device.

2. Ensure the white Boot Select Switch in front of the device is set to the **right**. It's either left or right. Ensure it is on the **right** side.

![](http://odroidarena.com/wp-content/uploads/2019/06/mmc-switch-768x432.png)

3. Connect an HDMI 2.0 or newer cable to your display, Ethernet cable (highly recommended for fast transfers) to your router/switch, then the power adapter. If you prefer to use WiFi, we recommend using the official Odroid WiFi Module 5A 802.11a/b/g/n/ac Dual Band.

4. The image has an auto expand script which will initiate a reboot. There is a known issue during reboot where it will hang and not reboot. You must reboot manually via unplug/plug of the power adapter. ****Wait at least 60 seconds or when the blue LED light in the device stops blinking before pulling the plug.****

5. The device should now boot with a short video then load EmulationStation.

6. The image is set by default to 720p60hz display resolution for best gaming performance. However, Kodi will not work unless it is set to 1080p60hz. As a workaround, you can go into Settings (within EmulationStation), launch RetroArena-Setup > Settings > Kodi > select "Enable 1080p - fixes Kodi" option then initiate a reboot. You must reboot manually via unplug/plug of the power adapter. You can use the same menu to revert back to 720p60hz for best gaming performance.

7. If you are using the brown brick colored 8Bitdo Wireless Bluetooth USB Adapter or gray brick colored USB Wireless Adapter for PS classic edition, you must follow these steps to get EmulationStation to access your 8Bitdo gamepad:

* Ensure the adapter is using the latest firmware via [8Bitdo Firmware Updater Tool](http://support.8bitdo.com/firmware-updater.html)
* Pair your gamepad and adapter normally by pressing the button on the adapter
* Change the mode of the **adapter** (not the gamepad) to **D-Input** mode. To do this, after pairing the controller the first time, hold the SELECT + RIGHT DPAD for 3 seconds. It will pair once again then let you map in EmulationStation as "Sony Computer Entertainment Wireless Controller"
* One adapter is required for one 8Bitdo gamepad