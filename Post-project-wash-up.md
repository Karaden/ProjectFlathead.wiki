Project Flathead went live on 18th August 2018 at the [TFNation convention](https://tfnation.com/) in Birmingham, and again the following day.

It was a lot of fun, and seemed to go down well with the attendees and guests!

Below is a brief summary of the final config, what worked well, what didn't work well, and some of the unexpected challenges. Photos of the final product can be found on Gallery B.

# Final Config
## Cosplay
The base rig was a PVC frame, with a couple of additional wooden supports to anchor the display screen and batteries. The back of an old rucksack provided the shoulder straps, whilst a modified guitar strap was used for the waist anchor. The batteries were held in place with elasticated fabric and velcro (to prevent rattling but allow for easy removal). Velcro was also used to attach the display screen and USB hub, cable management, and to attach the outer armour pieces.

I customised a black morph suit as a base layer, with velcro attachment points for the armour pieces.

The armour itself was made from heat-moulded 2mm and 5mm EVA foam covered in acrylic spray paint. Contact cement was used for the construction, and velcro to attach the various pieces. (The hand pieces were glued directly to the base suit, due to their small size.)

## Hardware 
See Hardware page for detailed specs.

* ASUS USB-powered LCD screen for the external display, with Y cable (for direct connection to battery pack, since hub power wasn't sufficient)
* 2x webcams providing the video feed to the internal display
* 7-port USB 3.1 hub
* 3x USB power banks
* Bluetooth games controller
* VR headset, modified to contain a
* wireless charging pad
* Samsung Galaxy Note 8 (with OTG adaptor) for internal display and core processing

The VR headset had to be modified slightly - the side holes needed to be enlarged enough to take the USB OTG adaptor plugged into the phone; a series of small holes were drilled to reduce heat build-up and condensation on the lenses; and a segment was removed to make space for the wireless charging pad.

The wireless charger was added as a precautionary measure - the Bluetooth radio would be in use, and I was unsure how much power the USB hub would draw from the phone (even with it in flight mode). During development, I discovered that although the phone was unable to draw power over USB when acting as the host, it **could** still draw power using its wireless charging circuit. As a result, the wireless pad was added to the headset and connected to its own battery pack. This turned out to be largely unnecessary, but it was nice to have the redundancy.

## Software

The application was written in Java as an Android app. It presented the dual-webcams over a split-screen, to provide a stereoscopic view. (The initial alignment was fiddly, but it did provide limited depth-perception.)

A simple HUD was overlaid on the video feed, with a radiolist of all the available message options and which one was currently on display. The messages themselves were taken from two text config files (one for conversational messages and one for propaganda 'pop-ups'), so they could be altered at runtime.

Messages were selected manually using the Bluetooth controller. A timer would also randomly select a propaganda message after a short period of idle time, so that I didn't need to manually keep picking messages while walking around.

Chosen messages were routed to a secondary display via Presentation - no screen mirroring was involved.

# What worked well
* **Power:** Battery life far exceeded estimated requirements. The rig ran for 4+ hours on the day, and could have continued much longer. (I accidentally left screen connected overnight, and it still didn't fully drain its battery pack)

* **Timer/auto change message:** Less fiddling meant I could pay more attention to moving around and enjoying myself.

* **Handset:** It was small and discreet enough that most people didn't notice it until it was pointed out. Once I added a piece of foam to the control button I needed, it was easy to use without being able to see it.

# What didn't work well
* **Vision - Latency** was the biggest problem. Standing still, it was fine - when walking, it became very difficult to make out anything in detail, as everything blurred together. (This was mitigated by having my 'roadie' walk ahead of me in a bright red shirt, so I could easily pick him out and follow him!) I'd need to do further investigation as to whether this was primarily a limitation of the hardware, software, or both. That said, off the shelf webcams are probably not designed with motion in mind, so I would probably start by looking there.

* **Vision - blind spots**, both peripheral and directly in front of me. The biggest obstacle was the cosplay parade, where I was required to walk up a ramp, across a stage, and down another ramp. Unfortunately, the front blind spot was large enough that the ramp had entirely disappeared from my vision before I had reached it. (Luckily for me, it seems the parade MCs are accustomed to steering people in bulky suits away from the edges!)

* **Vision - viewing angle**. A minor point, but having the cameras so much lower than eye level meant that when close up to people, I could only see up to their chins. Slightly tilting the camera mounting would have made a big difference. However, it would also potentially increase the front blind spot, so perhaps an inadvisable change until a solution could be implemented for that.

A potential solution to both of these issues would be to put the cameras on some sort of motorised mount. I probably couldn't get anything fast enough to track the saccade motions of the eyes, but even matching head movement with a gyroscope would allow for a lot of improvement - assuming the latency issue was addressed!

* **Message selection** - too slow/too many messages to pick from. A last-minute change put the most commonly used 
messages together near the top, which mitigated this a bit, but I'd still like to come up with a better solution next time.

* **Software crash:** There was an unexplained crash approximately every hour. The app would exit with little or no warning (occasionally artefacts would appear on the HUD just prior), leaving the last message still visible on the external display, but the internal display showing only the android desktop/home screen. This rendered me blind until the app could be restarted. The bug was only found in operation, and a source has not been identified yet.

# Unexpected challenges
* Sound directionality! I hadn't anticipated how much my hearing would be impacted by not being able to turn my head.

* Requirement capture failure: suit-wearing duration was far longer then anticipated. In hindsight, I should have anticipated needing able to sit down whilst in the suit. Ideally, I would also have been able to test the app for longer periods of time, which might have helped me to find and fix the crash bug before deployment.

* Screen orientation. Initially the screen was deployed in a landscape orientation. However, this caused the headpiece supports to sit far too wide for my shoulders. Switching it to landscape was a quick win (and easier than getting the parts needed to redesign the support rig). It did cause some small issues though - the screen emulator and the IDE layout designer did not work as well as I'd hoped they would. Additionally, the screen was calibrated for a landscape viewing angle, so the contrast on the screen was not ideal.