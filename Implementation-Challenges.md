The two trickiest parts of the chosen solution involve the camera and the second screen.

If we were using a Raspberry Pi or similar as the base platform, then using a USB camera feed as an input, and then outputting to two separate screens would not be difficult. However, I'm dubious that the RPi would be able to handle the image processing I have in mind. This remains a fallback option though.

I have access to a Samsung Galaxy Note 8. Processing power on this platform would not be an issue. However, input/output is not typical for an Android device.


## Camera:
There is an app called CameraFi2 on the Playstore. This app has proved capable of showing video from a USB camera connected to the Note via a USB hub and OTG connector (with no need for root privileges). This proves it's at least possible to do.


## Second Screen:
This is the trickier one. A USB Monitor has been successfully connected to the same USB hub setup used for the camera. However, the DisplayLink Presenter software is only capable of mirroring the main phone screen onto the secondary one, not extending (showing different things on each screen). 
A DisplayLink video has been found on Youtube demoing a setup which successfully extends from an android device onto secondary screens via a docking station. However, comments suggest that this was merely a tech demo and not an actual product. (Video here: https://www.youtube.com/watch?v=e8iRCiqgz6U )

Researching this online is frustrating, as most Android Second Screen solutions seem to be focused on using the Android device as a second screen to a PC.
