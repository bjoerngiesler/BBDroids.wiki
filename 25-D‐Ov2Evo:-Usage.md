# Trust the Self Test

## Why We Do A Self Test

Dynamically unstable droids like D-O depend on a couple of things to be correct before their control algorithms can work. What the control algorithm essentially does is control the droid's counterweight pitch against a setpoint, actuating the motors to achieve this and measuring pitch with the IMU. Here is what can go wrong (not an exhaustive list :-)):
* If the encoder direction is different from the motor direction, the wheel speed controller will observe movement in the wrong direction and accelerate trying to compensate, making the wheels run faster and faster.
* If both motors are reversed or the IMU is rotated 180°, the droid, trying to balance, will accelerate in the wrong direction, running away into a wall.
* If one motor is reversed, the droid, trying to balance, will spin on the spot.
* If the IMU is rotated 90°, balance does not change pitch so the control algorithm is useless and the droid will probably not move at all.

None of these are good; most of these will cause the droid to crash into something at high speed. To make sure all systems are aligned correctly, D-O has a selftest method that is called at every startup, or can be triggered manually by the `d-o selftest` command in the console. 

## Run the Self Test On The Ground

Please make sure you run the self test with the droid on the ground. **D-O needs a bit of room!** 

You should only run the selftest in the base if you are already familiar with your droid. The reason is that the droid needs the IMU output in order to be able to tell whether it is actually driving in the right direction when the left and right motors are being run; when it does not see large enough IMU motion it will conclude that it is in the base, but it will not be able to diagnose reversed motors and encoders.

It is not important to have the neck screwed on, the selftest will diagnose this and make the necessary adjustments. Indeed it's best to have the neck off until you're confident that the droid base can drive well.

## How the Self Test Works

The routine works as follows:

1. Make sure IMU and current meter are available and responding. We need these for everything the droid does, so if they do not work correctly we halt right here.
2. Slowly drive all connected servos to their normal position; this means neck upright, head horizontal and pointing to the front. This is important to have the droid body in "normal balance" when calibrating the IMU. We als don't want anything dragging on the ground when we test the motors.
3. Use the IMU to make sure the droid is upright(ish), and integrate a couple hundred values to calibrate out any residual pitch angle.
4. Accelerate the left motor gradually forward up to a certain maximum PWM (no speed control here, this is raw PWM). This will at some point cause the droid to pivot around the right wheel! While acellerating, measure the following, and operate on the measurement:
  * drawn current (from the current meter), and if current is too high stop accelerating immediately;
  * acceleration (from the IMU), and if a certain acceleration was reached stop accelerating immediately;
  * distance driven by the left wheel (from the encoder), and if a certain distance was reached stop accelerating immediately;
5. If not aborted by one of the above criteria, stop accelerating when maximum PWM is reached.
6. Gradually decelerate the left motor back to 0.
7. Use the measured values for diagnostics, and return appropriate error messages:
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
8. Repeat this by running the right motor, but backward (so if everything goes well the droid has turned a bit in place but not moved much).

# Diagnostics

## Mainboard LEDs

### Status LED
* White: Starting up, D-O subsystem not yet started (or stopped again)
* Red: Error starting up
* Flashing Red: Low power
* Blue: Running under USB power (i.e. servos off, drive system off)
* Yellow: D-O subsystem started, but some non-critical but important component missing (e.g. XBee communication)
* Green: Running, all OK

### Communication LED
* Off: No communication packets in the last 100ms
* Flashing Blue: Packet came in from left remote in the last 100ms
* Flashing Green: Packet came in from right remote in the last 100ms
* Flashing White: Packet came in from both remotes in the last 100ms

### Drive Mode LED
* Off: Drive mode off
* Blue: Drive mode on, in speed control mode, drive stick input below deadband
* Green: Drive mode on, in position control mode (automatic after drive stick in deadband for less than configurable delay)
* White: Drive mode on, in speed control mode, drive stick input above deadband