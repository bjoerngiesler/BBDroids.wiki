# FAQ

## _BEFORE ASKING FOR HELP_, do this:
Our software tries to self-diagnose everything and put out information on the LEDs, the loudspeaker / amp (if it can), and on the serial console. Please follow these steps:
1. Make sure you have updated the software to the newest version. If you update the software on the remotes, make sure you reset them to factory defaults (from the left remote menu or from the serial console by entering `remote reset`).
2. Start the droid in the station, with USB connected and a serial console opened, and observe what you see on the serial console. (Please see [this link](https://github.com/bjoerngiesler/BBDroids/wiki/02-General:-Using-Droid-and-Remote-Software#console) on how to get to the serial console in VS Code or the Arduino IDE.)
3. Use the `status` command to see if the `xbee`, `servos` and `d-o` subsystems are started and operational. If they are not, type `xbee start`, `servos start` and/or `d-o start` (depending on the subsystem that isn't running) and observe the output.
4. If you see messages that point towards the XBee, Servos, or D-O subsystem are not starting up or missing relevant components, check if those components are connected (with a multimeter) and the solder joints are sound.
5. By now you should have a good idea of where the error lies, and likely already fixed it. If not, please contact us for support in the [Bavarian Builders Droids Facebook group](https://www.facebook.com/groups/8882143845156317).

## Droid Driving
### My droid is accelerating off in a straight line and can't be stopped!
Your motors **OR** encoders are **BOTH** reversed, so as the speed controllers try to accelerate in one direction, what they see is the encoders running in the other direction, so they accelerate faster and faster. This is usually caught by the selftest, so you likely haven't run the selftest with the droid on the floor but in the station. Please check [the Electronics Reference](https://github.com/bjoerngiesler/BBDroids/wiki/28-D%E2%80%90Ov2Evo:-Electronics-Reference) on which wires to reverse. Reverse **ONLY** the motors **OR** the encoders, not both! To determine which to reverse, observe if the wheels drive forward or backwards in the selftest routine. They should drive forwards (to determine the front of the droid, note that the neck connects to the left). If they do, reverse the encoders. If they don't, reverse the motors.

### My droid rocks forwards and backwards more and more extremely and can't be stopped!
Your motors **AND** encoders are **BOTH** reversed, so as the droid tries to balance driving in one direction, it's actually moving in the direction where the off-balance gets worse, causing more and more violent swinging. This is usually caught by the selftest, so you likely haven't run the selftest with the droid on the floor but in the station. Please check [the Electronics Reference](https://github.com/bjoerngiesler/BBDroids/wiki/28-D%E2%80%90Ov2Evo:-Electronics-Reference) on which wires to reverse. Reverse **BOTH** the motors **AND** the encoders!

### My droid drives backwards when I press forward on the remote!
This is a very weird issue that can really only be caused by both motors and encoders being reversed _and the IMU turned 180°_. The selftest cannot detect this unfortunately because with a rotated IMU it thinks that forwards is backwards. With our electronics, you can't really mount the IMU in the wrong way, but we have actually seen at least one IMU that had the actual chip reversed (don't you love AliExpress). Here your only options are buying a different IMU or changing the line `imu_.setRotationAroundZ(bb::IMU::ROTATE_90);` in `DODroid.cpp` to `imu_.setRotationAroundZ(bb::IMU::ROTATE_270);` You also need to reverse both motors and encoders.

## Sound
### I don't get any sound in the selftest routine!
* Make sure all connections between Arduino and DFPlayer, DFPlayer and amp, and amp and speakers are good. 
* Make sure the amp has power.
* Make sure you are using a brand name SD card, it is firmly inserted, and the [Sounds ZIP file](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-Ov2Evo%20Sounds.zip) is unpacked in the root folder of the SD card. 
* If you're on Mac, make sure you have removed all dot files from the SD card.

## Servos
### My head/neck servos are not moving!
* Make sure the droid has battery power (or >12V supplied by a bench supply).
* The servos have a LED status light that should light up for 1s when power is applied, then turn off. If the LED status light does not light up upon power on, the servo is not getting power. If it blinks, there is some other error (likely undervoltage, overvoltage, or being blocked when torque was on.
* If the servos have power, enter `servos status` in the serial console. If (very likely) the servo subsystem is stopped, enter `servos start` and see which, if any, servos it detects. There may be a configuration problem (baud rate, servo ID) or a connection problem to the servo).

### My neck is tilted forward or backward!
* Likely you have inserted the neck axis at an offset angle from the servo's center point.
* If you can, remove the head, start the software, take the neck axis off and reinsert it at the correct angle.
* It is a really good idea to mark the zero position on the neck servo gear.
* As a stopgap, you can also change the `neckOffset` parameter in the code or set it using the `neck_offset` command on the serial console.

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
