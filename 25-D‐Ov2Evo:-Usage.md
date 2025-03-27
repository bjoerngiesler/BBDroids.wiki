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

* Make sure IMU and current meter are available and responding. We need these for everything the droid does, so if they do not work correctly we halt right here.
* Slowly drive all connected servos to their normal position; this means neck upright, head horizontal and pointing to the front. This is important to have the droid body in "normal balance" when calibrating the IMU. We als don't want anything dragging on the ground when we test the motors.
* Use the IMU to make sure the droid is upright(ish), and integrate a couple hundred values to calibrate out any residual pitch angle.
* Accelerate the left motor gradually forward up to a certain maximum PWM (no speed control here, this is raw PWM). This will at some point cause the droid to pivot around the right wheel! While acellerating, measure the following, and operate on the measurement:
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
* Repeat this by running the right motor. 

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

# Tunable Parameters

D-O has a host of parameters that you can tune to modify the reaction of the wheel speed, balance, and position controllers, ranges and offsets of the neck and head servos, and "free animation" behavior (i.e. automatic control of head and neck depending on body motion and other internal values). All of these can be set in the `DOConfig.h` file in the `include` folder. Most of them can also be set using the serial console, and stored in flash memory using `store`, overriding the `DOConfig.h` settings until the next software flash.

## Axis Conventions

### Servo Axis Orientations
* Neck Pitch: Negative forward, positive backward
* Head Pitch: Negative forward, positive backward
* Head Roll: Negative left in direction of driving, positive right in direction of driving
* Head Heading: Negative right in direction of driving, positive left in direction of driving

### IMU Orientation
* X: forward
* Y: left in direction of driving
* Z: up
* Pitch: positive forward, negative backward
* Heading: negative left in direction of driving, positive right in direction of driving
* Roll: not used

## Important Compile-Only Settings

These are only in `DOConfig.h`. Please review them carefully.

* `HEAD_COUNTERWEIGHT` (default value `true`): Set this to `false` if you are not using a head counterweight. This will eliminate the influence of the `faNeckIMUPitch` constant below, as this will lead to the droid swinging violently.

## Servo ranges and offsets

These all require a `d-o stop` and `d-o start` to become effective when set from the serial console.

* **Neck Range** (`DOConfig.h`: `neckRange`, serial console: `neck_range`, default value 45.0, unit degrees): Controls the range of allowed motion for the neck, from `180.0+neckOffset-neckRange` to `180.0+neckOffset+neckRange`. Be careful with this. On a D-O without a head counterweight, it's easy to nosedive when the neck is holding the head too low. On a D-O with a head counterweight, the counterweight limits the neck motion to [-45°..45°], larger angles will cause the servo to block and eventually give up. 
* **Neck Offset** (`DOConfig.h`: `neckOffset`, serial console: `neck_offset`, default value 0.0, unit degrees): Offsets the neck roll servo's center position. It can be hard to get the neck exactly straight up because of the way the servo gear and neck axis mash. You can use this to correct. Be careful with the interplay with `neckRange` (which is added to this) though, especially on D-Os with a counterweight, and remember the 45° maximum. 
* **Head Roll Range** (`DOConfig.h`: `headRollRange `, serial console: `head_roll_range`, default value 45.0, unit degrees): Controls the range of allowed motion for the head roll servo, from `180.0+headRollOffset-headRollRange` to `180.0+headRollOffset+headRollRange`. 
* **Head Roll Offset** (`DOConfig.h`: `headRollOffset `, serial console: `head_roll_offset`, default value 0.0, unit degrees): Offsets the head roll servo's center position.
* **Head Pitch Range** (`DOConfig.h`: `headPitchRange `, serial console: `head_pitch_range`, default value 45.0, unit degrees): Controls the range of allowed motion for the head pitch servo, from `180.0+headPitchOffset-headPitchRange` to `180.0+headPitchOffset+headPitchRange`.
* **Head Pitch Offset** (`DOConfig.h`: `headPitchOffset `, serial console: `head_pitch_offset`, default value 0.0, unit degrees): Offsets the head pitch servo's center position.
* **Head Heading Range** (`DOConfig.h`: `headHeadingRange `, serial console: `head_heading_range`, default value 90.0, unit degrees): Controls the range of allowed motion for the head heading servo, from `180.0+headHeadingOffset-headHeadingRange` to `180.0+headHeadingOffset+headHeadingRange`. (Note we use "heading" and not "yaw" for this part of the rotation because yaw abbreviates to "y" which can be confused as a direction rather than an angle, while "heading" abbreviates to "h" which cannot.) 
* **Head Heading Offset** (`DOConfig.h`: `headHeadingOffset `, serial console: `head_heading_offset`, default value 0.0, unit degrees): Offsets the head heading servo.

## Free Animation Parameters

These affect different parts of the droid motion that you can use to give your droid personality and make it drive differently than someone else's.

These all become effective immediately when set from the serial console. 

* **IMU Accel to Neck** (`DOConfig.h`: `faNeckIMUAccel `, serial console: `fa_neck_imu_accel`, default value 0.0, unit: degrees per unit gravity): Controls the influence of the x acceleration measured by the IMU on the neck angle. This can be used to move the head forward/backward while accelerating/decelerating to a given target speed.
* **IMU Pitch to Neck** (`DOConfig.h`: `faNeckIMUPitch `, serial console: `fa_neck_imu_pitch`, default value 0.8, unitless multiplier): Controls the influence of the pitch angle measured by the IMU on the neck angle. This can for example be used to keep the head upright as the droid is pitching (e.g. when accelerating/decelerating). **Note: Only used if using a head counterweight, see the `HEAD_COUNTERWEIGHT` parameter in `DOConfig.h`, as moving a counterweight-less neck in reaction to the body pitch will influence the body pitch, creating an oscillating circuit.** Even if you are using a head counterweight, it's a good idea to keep this a bit below 1.0, as even the effect of the servo torque will cause some body pitching and may cause oscillation.
* **Acceleration Setpoint to Neck** (`DOConfig.h`: `faNeckSPAccel `, serial console: `fa_neck_sp_accel`, default value -0.005, unit degrees per mm/s): Controls the influence of the remote acceleration setpoint on the neck angle. Very useful to move the head forward as the stick is pushed forward.
* **Acceleration Setpoint to Neck** (`DOConfig.h`: `faNeckSPAccel `, serial console: `fa_neck_sp_accel`, default value -0.005, unit degrees per mm/s): Controls the influence of the remote acceleration setpoint on the neck angle. Very useful to move the head forward as the stick is pushed forward.


    float faNeckSpeed        = -0.01;  // Move neck by absolute speed over ground
    float faNeckSpeedSP      = -0.04;  // Move neck by speed *setpoint* over ground. 
    float faHeadPitchSpeedSP = -0.01;    // Pitch up head at higher speeds to counteract the neck speed setpoint
    float faHeadRollTurn     = .10;    // Move head roll by IMU turn speed
    float faHeadHeadingTurn  = .14;    // Move head heading by IMU turn speed
    float faAerialSpeedSP   = .05;     // Move aerials by speed over ground
    float faHeadAnnealTime   = .5;     // Time it takes for all head axes ot return to 0 after control has been relinquished.
    float faHeadAnnealDelay  = .3;     // Delay before we anneal the head position if button is released


## PID Controller parameters
    float wheelKp           = 0.10;
    float wheelKi           = 0.8;
    float wheelKd           = 0.0;

    float balKp             = 20;
    float balKi             = 0;
    float balKd             = 0;

    float posKp             = 6;
    float posKi             = 0.2;
    float posKd             = 0;

    float maxSpeed          = 1000;
    float accel             = 2500;

    float aerialOffset     = 0;
    float aerialAnim       = -45;


    bool autoPosControl      = true;
    float leanHeadToBody    = 0.8;
    float motorDeadband     = 10.0;
    float speedAxisGain     = 1.0;
    float rotAxisGain       = 0.4;

