# Systems and Wiring Diagram

![D-O Systems Diagram](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20System%20Diagram.png)

# Self Test Concept

Dynamically unstable droids like D-O depend on a couple of things to be correct before their control algorithms can work. What the control algorithm essentially does is control the droid's counterweight pitch against a setpoint, actuating the motors to achieve this and measuring pitch with the IMU. If both motors are reversed, the droid will accelerate in the wrong direction until something stops it; if the one is reversed, it will turn quicker and quicker; if the IMU is rotated there is no pitch change so the control algorithm is useless and the droid will probably not move at all, etc.

To make sure all systems are aligned correctly, D-O has a selftest method that is called at every startup, or can be triggered manually by the `d-o selftest` command in the console. **For the selftest, D-O needs a bit of room!** 

The routine works as follows:

* Make sure IMU and current meter are available and responding.
* Slowly drive all connected servos to their normal position; this means neck upright, head horizontal and pointing to the front.
* Accelerate the left motor gradually forward up to a certain maximum PWM (no speed control here, this is raw PWM). This will at some point cause the droid to pivot around the right wheel!
* Measure the following, and operate on the measurement:
  * drawn current (from the current meter), and if current is too high stop accelerating immediately;
  * acceleration (from the IMU), and if a certain abort acceleration was reached stop accelerating immediately;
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