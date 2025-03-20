# FAQ

## Droid Driving
* **My droid is accelerating off in a straight line and can't be stopped!** Your motors or encoders are reversed, so as the speed controllers try to accelerate in one direction, what they see is the encoders running in the other direction, so they accelerate faster and faster. This is usually caught by the selftest, so you likely haven't run the selftest with the droid on the floor but in the station. Please check [the Electronics Reference](https://github.com/bjoerngiesler/BBDroids/wiki/28-D%E2%80%90Ov2Evo:-Electronics-Reference) on which wires to reverse. Reverse **ONLY** the motors **OR** the encoders, not both!
* **My droid rocks forwards and backwards more and more extremely and can't be stopped!** Your 

# Caveats

* Catch the head when you switch the droid off. The servo gearboxes are not strong enough to catch it themselves.
* NEVER plug/unplug the neck or any neck components while the droid is switched on / has power. I have fried multiple MKR1010s doing this until I realized.

# System Safety Considerations

A droid is a robot, and more often than not it is one that is running in the middle of crowds of people, so it consitutes a hazard. Without diving into in-depth methods like Automotive Safety Integrity levels, we can try for a very simple ontology: A droid should not run into things or people (including running off ledges or cliffs), it should not electrocute things or people, and it should not set things or people on fire.

## Safety From Running Into Things

### Under Remote Control

Under remote control, we assume that the droid operator is benevolent and able to control the droid. While there have been previous attempts to build a droid that you can't crash into things (using ultrasound sensors), we do not consider them here. So failure mode is reduced to the remote control not working well, or the droid not diagnosing that correctly. Please see the section on Remote Control for that.

### Under Autonomous Control

This is currently sci fi.
