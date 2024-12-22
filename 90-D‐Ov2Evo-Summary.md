# Description

This page describes D-Ov2Evo, an evolution of [Michael Baddeley](https://www.patreon.com/c/mrbaddeley/posts)'s awesome D-Ov2 design. It takes what makes D-Ov2 great:
* Eccentric Lazy Susan type printed drive wheels
* Rigid body-to-neck and neck-to-head linkage with direct servo coupling
* Lightweight head linkage and structure

...and improves it by adding:
* Fully software-controlled Dynamixel servo setup
* Encoder motors and modern IMU for smooth and reliable drive control
* Quick-change battery trays with 18650 batteries
* Standardized electronics
* Fully parametrizable software with serial and WiFi command-line consoles and parameter storage.

**Note: This is not a beginner project!** D-O is small and cute but is not an easy build by any means, although we're trying to make it a lot easier. You need (a friend with) a well calibrated printer capable of printing at least PLA+, PETG, and TPU, although a printer with an enclosure is very recommended so you can print ABS or ASA. You also need some soldering skills, some skills in flashing and testing Arduino code (BTW we use [PlatformIO](https://platformio.org) for most of our development), and a lot of patience and frustration tolerance testing and tuning your droid. The path is hard but the reward is great.

## Print Files

After subscribing to Michael Baddeley's Patreon (with the intermediate tier at least), you will have access to the `EarlyBird` folder. It contains a directory called `D-Ov2` in which you will find all the original print files. Inside the `D-Ov2` directory, there should also be a directory called `DOv2Evo Bavarian Builders`. The contents of that directory are structured with the same folder structure as the original print file folder, and each subfolder contains an instructions document specifying which files to take from the original print files, which ones from the D-Ov2Evo files, how to orient them, printing materials etc.

## BOM

...is [here](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20BOM.pdf). Please let us know if you find that parts are discontinued and/or think we should use an alternative better part for anything.

## Documentation Collection

The build documentation is spread over basically three sources:
- Your first source of info should be the instructions files on the individual component groups in the print files folder. They tell you what files to print, what materials and settings to print them in, and also contain the hardware required to assemble the individual component group.
- There is a [video tutorial series](https://www.youtube.com/playlist?list=PLCz1VSq-ZZLTnMoo8uaHrsIGIxfJnvAiQ) over on YouTube that accompanies the build process, talks about electronics, controller tuning, etc. etc.
- This Wiki page is intended as a reference, for background info, drawings, connections etc. If you're hung up on a detail please refer to here.
- Contact options:
  - If you have any questions, post in [the discussion list](https://github.com/bjoerngiesler/BBDroids/discussions) here on Github or contact us on Facebook or Instagram.
  - If you think you've found a bug or want to request a feature in the software (but only there) submit [an issue](https://github.com/bjoerngiesler/BBDroids/issues). 
  - If all else fails, feel free to drop us a line under bavarianbuilders@bavarianbuilders.net.
  - Please remember we are two dudes doing this in our rare spare time, so please cut us a bit of slack in your expectation reply frequency and jitter. :-) 

# Systems and Wiring Diagram

![D-O Systems Diagram](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20System%20Diagram.png)

## Cable connections and colors

**Mot1**
```
Wire#   MKR Wifi Pin    Code define        Wire color      Motor connection
1	VCC				—> Blue		—> Pololu L VCC
2	GND				—> Green	—> Pololu L GND
3	PinA1/D16(I)	MOT1_ENCA	—> Yellow	—> Pololu L ENCA
4	PinA2/D17(I)	MOT1_ENCB	—> White	—> Pololu L ENCB
5	PinA0/D15	MOT1_EN		—> White	—> DRV8871 L GND (pull low)
6	PinA3/D18~	MOT1_PWMA	—> Red		—> DRV8871 L IN1
7	PinA4/D19~	MOT1_PWMB	—> Black	—> DRV8871 L IN2
```

**Mot2**
```
Wire#   MKR Wifi Pin    Code define        Wire color      Motor connection
1	VCC				—> Blue		—> Pololu R VCC
2	GND				—> Green	—> Pololu R GND
3	PinD7~(I)	MOT2_ENCA	—> Yellow	—> Pololu R ENCA
4	PinD6~(I)	MOT2_ENCB	—> White	—> Pololu L ENCB
5	PinA5/D20	MOT2_EN		—> White 	—> DRV8871 R GND (pull low)
6	PinD2~		MOT2_PWMA	—> Red 		—> DRV8871 R IN1
7	PinD3~		MOT2_PWMB	—> Black	—> DRV8871 R IN2
```

**10-Pin Neck Connector**

![Flachkabelanschluss](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20Neck%20Connector.jpg)

```
Neck conn pin   Goes to
Pin 1		STEMMA GND (Black) / Dynamixel GND (Black)
Pin 2		STEMMA V+ (Red)
Pin 3		STEMMA SDA (Blue)
Pin 4		STEMMA SCL (Yellow)
Pin 5		Dynamixel TTL 
Pin 6		Dynamixel VCC
Pin 7-10	Unused (Neopixel?)
```

**Amplifier and Speakers**

D-Ov2Evo uses a [dual 15W amp based on the TPA3110D2 amplifier chip](https://www.ebay.de/itm/375607540846?chn=ps&_ul=DE&_trkparms=ispr%3D1&amdata=enc%3A1529BfEMQRyKMHJyStuJWiw29&norover=1&mkevt=1&mkrid=707-134425-41852-0&mkcid=2&mkscid=101&itemid=375607540846&targetid=2381626844604&device=c&mktype=pla&googleloc=9042583&poi=&campaignid=21674357977&mkgroupid=167855164998&rlsatarget=pla-2381626844604&abcId=10011854&merchantid=5361933400&gad_source=1&gbraid=0AAAAAD_G4xYglry8tOLoRzYDoNKy9M3M0&gclid=Cj0KCQjwi5q3BhCiARIsAJCfuZkzm3pXPPpAXISa7Y4wAMQvCEdvr34sfPE2GqFMjwEqPDUyu37EyrYaAg1oEALw_wcB) and [CQRobot 5W 8Ohm speakers](https://www.cqrobot.com/index.php?route=product/product&product_id=1467&search=speaker&description=true). Please connect as follows:

![Amp Connections](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20Amp%20Connections.jpg?raw=true)

* Loudspeakers get connected to the two output pin pairs
* VCC/GND gets connected to the main power supply board using a XT30 cable
* On the 3-prong input connector (L/GND/R), the GND pin is not strictly needed since we already have GND through the supply board, but it helps reduce noise. If you want to connect it, it goes to pin 2 of the 5-pin amp connector as shown in the image.
* The L and R of the input connector go to either the top or bottom two pins of the speaker connector.

# Self Test Concept

Dynamically unstable droids like D-O depend on a couple of things to be correct before their control algorithms can work. What the control algorithm essentially does is control the droid's counterweight pitch against a setpoint, actuating the motors to achieve this and measuring pitch with the IMU. If both motors are reversed, the droid will accelerate in the wrong direction until something stops it; if the one is reversed, it will turn quicker and quicker; if the IMU is rotated there is no pitch change so the control algorithm is useless and the droid will probably not move at all, etc.

To make sure all systems are aligned correctly, D-O has a selftest method that is called at every startup, or can be triggered manually by the `d-o selftest` command in the console. **For the selftest, D-O needs a bit of room!** 

The routine works as follows:

* Make sure IMU and current meter are available and responding.
* Slowly drive all connected servos to their normal position; this means neck upright, head horizontal and pointing to the front.
* Accelerate the left motor gradually forward up to a certain maximum PWM (no speed control here, this is raw PWM). This will at some point cause the droid to pivot around the right wheel!
* Measure the following, and operate on the measurement:
  * drawn current (from the current meter), and if current is too high stop accelerating immediately;
  * acceleration (from the IMU), and if a certain acceleration was reached stop accelerating immediately;
  * distance driven by the left wheel (from the encoder), and if a certain distance was reached stop accelerating immediately;
* If not aborted by one of the above criteria, stop accelerating when maximum PWM is reached.
* Gradually decelerate the left motor back to 0.
* Use the measured values for diagnostics, and return appropriate error messages:
  * If current too high, the motor is blocked.
  * If high acceleration is measured along the y axis, the IMU is turned by 90°.
  * If the encoder does not report enough distance driven,
    * but sufficient acceleration was measured, the encoder is likely disconnected.
    * and insufficient acceleration was measured, the motor is likely disconnected.
  * If the encoder reports enough distance driven but insufficient acceleration was measured, the droid is probably stationary in its cradle (i.e. the motors turn freely but the droid does not move). This is no reason to abort but it means we cannot distinguish wrong motor direction and wrong encoder direction in the next step.
  * If the motor PWM direction and the direction of the driven distance disagree,
    * but acceleration was measured in the direction of the motor PWM, the encoder leads are likely reversed.
    * and acceleration was also measured opposing the direction of the motor PWM, the motor leads are likely reversed.
  * If we are still here, we have ascertained that
    * the motor is not blocked
    * the IMU is oriented correctly
    * encoder and motor are connected and driving in the same direction as the IMU measures acceleration.
    * We also know if the droid is driving freely or is in its station.
* Repeat this by running the right motor, but backward (so if everything goes well the droid has turned a bit in place but not moved much).

# Control concept

## Current concept: Ballast Pitch Control (fixed SP) --> Speed Control --> PWM

A PID controller is used to control the droid's pitch, with the setpoint set to 0 and measurement from the IMU. The speed and turn signal from the remote are added to the output of this PID controller, creating individual wheel setpoints for a PID speed controller for each drive wheel, which are responsible to regulate away friction differences. This allows for slow driving and handling different ground structures. 

## Future Idea: Ballast Pitch & IMU Turn --> Speed Control --> PWM

This is currently a theoretical concept. We have an IMU to measure turn rate, and we can use it to control the droid's turn. In this mode, we do not give direct speed differences from the remote to each wheel, but the remote governs the yaw rate set point. A PID controller then turns this into differential signals for both speed-controlled wheels. This mode is something I want to try, but whether it will make any difference for the positive is doubtful. It will be sensitive to IMU heading drift, and since we have no compass correcting for it will be quite involved, like an extended Kalman filter taking encoder motion into accound.

## Future Idea: Linear Quadratic Regulator

[LQRs](https://en.wikipedia.org/wiki/Linear–quadratic_regulator) can co-optimize several model parameters, like speed over ground and pitch angle. Using LQR instead of PID may be easier to parametrize and yield much more dynamic results.

## Future Idea: Model Predictive Control and more advanced concepts

IMU balancing with a PID controller always has the disadvantage that it will overshoot with sudden manoeuvers, because the controller is always lagging about a half wave behind. Acceleration settings and feedforward will be able to compensate this to a degree, but probably not 100%. Maybe it would be a good idea to move to MPC or other advanced control concepts and leave the simple PID behind.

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

## Battery Safety

D-Ov2Evo uses quad 18650 batteries, in two 2-battery packs, for power. These are LiIon batteries with high energy density, but not LiPos. The battery packs do not include battery savers or hardware-level undervoltage or overcurrent protection, but the system hardware and software do.

1. The power board has an INA219 voltage / current sensor and the software will switch drive motors off, and a bit later servo torque, if voltage drops lower than 3.2V/cell. At the same time the droid will start blaring "voltage too low". The battery status also gets reported to the remotes.
2. 18650 cells are safe until a voltage of 2.5V, or 10V. This depends on the cell but is the max of mins that we have seen; some cells can be discharged to 1V per cell and still be charged.  The Arduino shuts off / starts brown-outing at 12V, or 2V above the worst case min voltage of the battery cells.
3. Overcurrent protection is handled by the fuse holder on the Power Distribution board.
