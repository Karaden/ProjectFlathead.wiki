Project Flathead went live on 18th August 2018 at the [TFNation convention](https://tfnation.com/) in Birmingham, and again the following day.

It was a lot of fun, and seemed to go down well with the attendees and guests!

Below is a brief summary of the final config, what worked well, what didn't work well, and some of the unexpected challenges. Photos of the final product can be found on Gallery B.

# Final Config
## Cosplay
The base rig was a PVC frame, with a couple of additional wooden supports to anchor the display screen and batteries. The back of an old rucksack provided the shoulder straps, whilst a modified guitar strap was used for the waist anchor. The batteries were held in place with elasticated fabric and velcro (to prevent rattling but allow for easy removal). Velcro was also used to attach the display screen and USB hub, cable management, and to attach the outer armour pieces.

I customised a black morph suit as a base layer, with velcro attachment points for the armour pieces.

The armour itself was made from heat-moulded 2mm and 5mm EVA foam covered in acrylic spray paint. Contact cement was used for the construction, and velcro to attach the various pieces. (The hand pieces were glued directly to the base suit, due to their small size.)

## Tech Hardware 
See Hardware page for detailed specs.

* ASUS USB-powered LCD screen for the external display, with Y cable (for direct connection to battery pack, since hub power wasn't sufficient)
* 2x webcams providing the video feed to the internal display
* 7-port USB 3.1 hub
* 3x USB power banks
* Bluetooth games controller
* VR headset, modified to contain a
* wireless charging pad
* Samsung Galaxy Note 8 for internal display and core processing

The VR headset had to be modified slightly - the side holes needed to be enlarged enough to take the USB OTG adaptor plugged into the phone; a series of small holes were drilled to reduce heat build-up and condensation on the lenses; and a segment was removed to make space for the wireless charging pad.

The wireless charger was added as a precautionary measure - the Bluetooth radio would be in use, and I was unsure how much power the USB hub would draw from the phone. I discovered during development, that while the phone was unable to draw power from the USB hub when acting as the host, it **could** still draw power using its wireless charging circuit. As a result, the wireless pad was added to the headset and connected to its own battery pack. This turned out to be largely unnecessary, but it was nice to have the redundancy.

## Tech Software

The application was written in Java as an Android app. It presented the dual-webcams over a split-screen, to provide a stereoscopic view. (The initial alignment was interesting, but it did provide limited depth-perception.)

A simple HUD was overlaid on the video feed, with a radiolist of all the available message options and which one was currently on display. The messages themselves were taken from two text config files (one for conversational messages and one for propaganda 'pop-ups'), so they could be altered at runtime.

Messages were selected manually using the Bluetooth controller. A timer would also randomly select a propaganda message after a small period of idle time, so that I didn't need to manually keep picking messages while walking around.

Chosen messages were routed to a secondary display via Presentation - no screen mirroring was involved.

# What worked well
* Power - battery life far exceeded estimated requirements (ran for 4+ hours on the day; accidentally left screen connected overnight, still didn't fully drain battery pack)

# What didn't work well
* Limited vision - blind spots, latency

# Unexpected challenges