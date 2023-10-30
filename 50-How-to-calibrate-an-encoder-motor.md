# Calibrating an encoder (DC) motor

Use the DCMotorTest Arduino sketch (in Arduino/Utilities/) for this. The sketch supports two motors at the same time. Initially we will only use one. 

## Step 1: Define motor driver type and pins
Change the pins at the beginning of the sketch to reflect the type of motor driver you are using, and what pins the motor driver and the encoder are connected to. At the time of writing, the code supports two different ways of talking to the motor driver, and you need to choose the correct one:

1. `DCMotor(PIN_DIR_A, PIN_DIR_B, PIN_PWM)` or optionally `DCMotor(PIN_DIR_A, PIN_DIR_B, PIN_PWM, PIN_ENABLE)` uses two direction pins and one PWM pin (and optionally an enable pin). This kind of driver works by choosing the rotation direction using `PIN_DIR_A` and `PIN_DIR_B` (low/high: one direction, high/low: other direction, low/low: idle, high/high: brake) and the rotation speed using `PIN_PWM`. `PIN_ENABLE` is optional and will be pulled high (to enable the motor) on start and pulled low (to disable the motor) on stop.
2. `DCMotor(PIN_PWM_A, PIN_PWM_B)` (like the [DRV8871 motor driver](https://www.adafruit.com/product/3190)) uses two PWM pins. This kind of driver drives the motor in direction one by setting `PIN_PWM_B` to low and setting the speed using PWM on `PIN_PWM_A`, and vice versa. Idle is done setting both to low and brake by setting both to a PWM value.

## Step 2: Define encoder pins
The encoders just use two pins each, `PIN_ENC_A` and `PIN_ENC_B`. Set them according to your encoder connections. If you do not have any encoder, set them to `PIN_DISABLED`; you will still be able to run the motor under PWM control, but of course speed or position control calibration will not be useful.

## Step 3: Test motor driver and encoder function, and correct motor direction
**MAKE SURE YOUR MOTOR GEAR CAN RUN FREELY FOR THIS TEST! PUT THE DROID ON A BASE THAT LIFTS ITS WHEELS OFF THE GROUND! WE DO NOT WANT THE DROID TO MOVE AT THIS POINT.**

Compile and upload the sketch, and connect via serial connection. You can type "help" (followed by a newline) to see what options the program gives you. First we will test motor driver and encoder function. To do this, enter the following, each followed by a newline:
1. `set useMotor 1` -- this selects only the first motor
2. `set mode 0` -- this selects PWM control
3. `set goal 0`
4. `start` -- this will start the test. **The motor should not turn now! If it does, switch off power immediately or type `stop`, and double check your pin connections!** If everything is OK, you should see lines rushing past stating that your motor goal is 0, and the encoder is not counting any ticks.
5. If you can turn your motor manually, you should do this now. The goal should not change but the encoder values should. If they are not changing, double-check your encoder pin connections.
6. Now you can enter numbers between -255 (full speed backwards) and 255 to set the motor PWM rate, and let the motor turn. Please use numbers close to 0 first and work your way up. Low non-zero values should give increasingly loud whine while the motor is trying to break the gearbox resistance, until it finally starts to run at low speed. Go up to -255 and 255 respectively. Check if the encoder values are going up with positive numbers and going down with negative numbers. If they are not, switch the encoder pins or the motor direction pins around (but not both!).
7. Finish the test by typing `0` followed by a newline, and then `stop` followed by a newline.

Congratulations, if everything worked so far your motor drivers and encoders are configured correctly! If you have two motors (R2, D-O, and other differential driven droid types), you can test the second motor by `set useMotor 2` and repeating steps 2-7 of the above. Make sure the second motor runs in the same direction as the first. If it does not, switch your motor driver pins and your encoder pins for one of the motors. You can test both motors side to side by selecting both of them with `set useMotor 3`.