# Projects

This repository holds my hardware and fabrication builds: the design files, the code that runs them, and enough
notes to put each one back together. Each project has its own folder. My e-paper handheld has its own repository,
[InkHandheld](https://github.com/ilsmith0421/InkHandheld).

## ZynBot

ZynBot is a small desktop launcher that aims itself. A camera feed goes to a Python program on a PC, which finds the
nearest face with OpenCV and listens for voice commands through Vosk, an offline speech recognizer. When it hears
the trigger phrase, it sends the aim angle and fire command over the local network to a Raspberry Pi. The Pi drives
an aim servo that turns the lazy-susan base on its two bearings, a pusher servo that feeds a tin into the
launcher, and a MOSFET that spins up the flywheel motor.

The ten printed parts were designed in Fusion 360. They include the base and feet, the bearing cage, the turntable
spacer, the launch plate, the flywheel hub and grip ring, and the pusher arm. The PC script is in
`ZynBot/Webcam_Python`, the Pi receiver is in `ZynBot/Pi_Side`, and `ZynBot/readme.txt` covers setup, wiring
and calibration.

## Bookshelf speaker

A bookshelf speaker enclosure designed in Fusion 360. `Speaker/Speaker Design.3mf` contains both the assembled
model and the flat cut-sheet bodies used to make the panels.

## More

More of my work, including apps, websites and other builds, is described on my
[GitHub profile](https://github.com/ilsmith0421).
