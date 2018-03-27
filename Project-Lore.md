## Tidbits worth remembering:

* ADB Wifi Connect allows debugging of android apps via wifi. Yay!

* DisplayLink Presenter is a bit unstable - doesn't seem to shut down very gracefully. It will normally work the first time the screen is plugged into the phone, but not subsequently. A reboot of the phone seems to be necessary.

* DisplayLink Presenter doesn't seem to play well with the ADB Wifi Connect (wireless debugger connector) in Android Studio. If Presenter is running, ADB Wifi won't connect. If ADB is connected, Presenter won't start. Need to confirm if using a USB hub allows use of both simultaneously. 


## Reference (for later)
https://developers.google.com/vr/develop/android/vrview