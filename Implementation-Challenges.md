The two trickiest parts of the chosen solution involve the camera and the second screen.

If we were using a Raspberry Pi or similar as the base platform, then using a USB camera feed as an input, and then outputting to two separate screens would not be difficult. However, I'm dubious that the RPi would be able to handle the image processing I have in mind. This remains a fallback option though.

I have access to a Samsung Galaxy Note 8. Processing power on this platform would not be an issue. However, input/output is not typical for an Android device. (I would be hoping to display the camera feed on the phone screen (internal), while displaying the status messages on the USB monitor (external). The camera feed would need to be fed through from the outside of the helmet somehow).


## Camera:
There is an app called CameraFi2 on the Playstore. This app has proved capable of showing video from a USB camera connected to the Note via a USB hub and OTG connector (with no need for root privileges). This proves it's at least possible to do.

Sadly, it doesn't seem to be as trivial as iterating through the CameraDevices list - a quick test of that doesn't detect the USB camera by default. More experimentation is needed.


## Second Screen:
This is the trickier one. A USB Monitor has been successfully connected to the same USB hub setup used for the camera. However, the DisplayLink Presenter software is only capable of mirroring the main phone screen onto the secondary one, not extending (showing different things on each screen). 
A DisplayLink video has been found on Youtube demoing a setup which successfully extends from an android device onto secondary screens via a docking station. However, comments suggest that this was merely a tech demo and not an actual product. (Video here: https://www.youtube.com/watch?v=e8iRCiqgz6U )

Taking a quick look at the Samsung DeX online seems to suggest that once in DeX mode, the regular phone screen is disabled. 

Researching this online is frustrating, as most Android Second Screen solutions seem to be focused on using the Android device as a second screen to a PC. 

The following series of articles discuss the use of DisplayManager, and later MediaRouter. The sample code for DisplayManager has been tested on my setup, and successfully extends the single app over two screens! 

https://blog.stylingandroid.com/multiple-displays-part-1/

https://blog.stylingandroid.com/multiple-displays-part-2/

https://blog.stylingandroid.com/multiple-displays-part-3/

https://blog.stylingandroid.com/multiple-displays-part-4/

https://blog.stylingandroid.com/multiple-displays-part-5/

(The limitation seems to be that one app may be spread across two screens, but two separate apps cannot. Whether this is still the case now that Split View is a standard feature remains to be seen - it is out of scope for this project.)