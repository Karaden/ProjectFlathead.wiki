## Tidbits worth remembering:

* ADB Wifi Connect allows debugging of android apps via wifi. Yay!

* * Unfortunately, it seems to be very unstable - some update of either Android Studio or the target device meant that it stopped working at all towards the end. Frustrating!

* DisplayLink Presenter is a bit unstable - doesn't seem to shut down very gracefully. It will normally work the first time the screen is plugged into the phone, but not subsequently. A reboot of the phone seems to be necessary.

* * This actually seemed to resolve itself after a while - it worked perfectly during the latter half of development and all through use. Go figure.

* DisplayLink Presenter doesn't seem to play well with the ADB Wifi Connect (wireless debugger connector) in Android Studio. If Presenter is running, ADB Wifi won't connect. If ADB is connected, Presenter won't start. Need to confirm if using a USB hub allows use of DLP while debugging. 

* Secondary screen simulation can be enabled on Android devices. (Settings > Developer Options > Drawing > Simulate Secondary Displays.)
* * I ended up using the 4K option to avoid distorting the layout. 
* * The simulator did not work very well after the layout had the android:rotation property set to 90°


## Reference (for later)
https://developers.google.com/vr/develop/android/vrview

# Outfit Setup
The screen's USB cables needed to be plugged in in a very specific order to guarantee that it would start up correctly. (The cables were subsequently labelled, after experimentation!) The order was:

1. The USB hub should be connected to a battery pack
2. The power-only part of the Y-cable should be connected to a different battery pack
3. The data part of the Y-cable should be connected to the USB hub.

The 10-pin connector of the Y-cable remained plugged into the screen at all times, due to the fiddly location. If for some reason it was unplugged, it must be plugged back in before attempting the above steps (this is recommended for practical reasons anyway!)

The webcams and phone could be connected to the hub at any time/in any order.