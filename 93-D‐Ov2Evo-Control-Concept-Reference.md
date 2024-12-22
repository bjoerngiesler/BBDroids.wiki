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
