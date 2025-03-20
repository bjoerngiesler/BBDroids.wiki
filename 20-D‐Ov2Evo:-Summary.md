# Description

D-Ov2Evo is an evolution of [Michael Baddeley](https://www.patreon.com/c/mrbaddeley/posts)'s awesome D-Ov2 design. It takes what makes D-Ov2 great:
* Eccentric Lazy Susan type printed drive wheels
* Rigid body-to-neck and neck-to-head linkage with direct servo coupling
* Lightweight head linkage and structure

...and improves it by adding:
* Fully software-controlled Dynamixel servo setup
* Encoder motors and modern IMU for smooth and reliable drive control
* Quick-change battery trays with 18650 batteries
* Standardized electronics
* Fully parametrizable software with serial and WiFi command-line consoles and parameter storage.

## D-Ov2Evo is Not A Beginner Project.

**WE MEAN IT.** 

D-O is small and cute but is not an easy build by any means, although we're trying to make it a lot easier. You need at least:
* (A friend with) A well calibrated printer capable of printing at least PLA+, PETG, and TPU, although a printer with an enclosure is very recommended so you can print ABS or ASA. 
* Some soldering skills. Our electronics come pre-soldered with the SMD parts but you will need to solder some through hole components. Issues caused by bad solder connections are very hard to debug remotely. [Adafruit has an excellent soldering tutorial.](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
* Basic skills with a multimeter, for checking connections ("buzzing through") and measuring voltages, resistance and currents.
* Some skills in flashing and testing Arduino code (BTW we use [PlatformIO](https://platformio.org) for most of our development).
* A lot of patience and frustration tolerance testing and tuning your droid. The path is hard but the reward is great.

The reason why we write the above is that this is a project run by two people, who both have demanding long hour day jobs and sometimes like to tinker on non-D-O things. Remotely tracking down and support issues that stem from lack the required skills mentioned above is taking up time that we then cannot invest to help tune your droid's motion parameters to make it look just right. So please do yourself a favor and only tackle this project if you are confident about your proficiency in the above skills.

## Print Files

After subscribing to Michael Baddeley's Patreon (with the intermediate tier at least), you will have access to the `EarlyBird` folder. It contains a directory called `D-Ov2` in which you will find all the original print files. 

Our changes to D-Ov2 can be found here: [https://github.com/bjoerngiesler/D-Ov2Evo-STL](https://github.com/bjoerngiesler/D-Ov2Evo-STL) We have Michael's express permission to post these files on GitHub as long as they do not contain the full model, and GitHub will allow better versioning as parts change and improvements are submitted. (If you have a change to a part you want to submit, please create and submit a pull request!)

The contents of that GitHub are structured with the same folder structure as the original print file folder, and each subfolder contains an instructions document specifying which files to take from the original print files, which ones from the D-Ov2Evo files, how to orient them, printing materials etc.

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

# Self Test Concept

Dynamically unstable droids like D-O depend on a couple of things to be correct before their control algorithms can work. What the control algorithm essentially does is control the droid's counterweight pitch against a setpoint, actuating the motors to achieve this and measuring pitch with the IMU. If both motors are reversed, the droid will accelerate in the wrong direction until something stops it; if the one is reversed, it will turn quicker and quicker; if the IMU is rotated there is no pitch change so the control algorithm is useless and the droid will probably not move at all, etc.

To make sure all systems are aligned correctly, D-O has a selftest method that is called at every startup, or can be triggered manually by the `d-o selftest` command in the console. 

Please make sure you run the selftest with the droid on the ground. **D-O needs a bit of room!** It is not important to have the neck screwed on, the selftest will diagnose this and make the necessary adjustments, but you should only run the selftest in the base if you are already familiar with your droid. The reason is that the droid needs the IMU output in order to be able to tell whether it is actually driving in the right direction when the left and right motors are being run; when it does not see large enough IMU motion it will conclude that it is in the base, but it will not be able to diagnose reversed motors and encoders.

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

## Battery Safety

D-Ov2Evo uses quad 18650 batteries, in two 2-battery packs, for power. These are LiIon batteries with high energy density, but not LiPos. The battery packs do not include battery savers or hardware-level undervoltage or overcurrent protection, but the system hardware and software do.

1. The power board has an INA219 voltage / current sensor and the software will switch drive motors off, and a bit later servo torque, if voltage drops lower than 3.2V/cell. At the same time the droid will start blaring "voltage too low". The battery status also gets reported to the remotes.
2. 18650 cells are safe until a voltage of 2.5V, or 10V. This depends on the cell but is the max of mins that we have seen; some cells can be discharged to 1V per cell and still be charged.  The Arduino shuts off / starts brown-outing at 12V, or 2V above the worst case min voltage of the battery cells.
3. Overcurrent protection is handled by the fuse holder on the Power Distribution board.
