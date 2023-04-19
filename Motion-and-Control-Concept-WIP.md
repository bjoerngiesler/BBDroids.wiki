# Basic concept

Note: This is a work in progress. None of this has been completely implemented well enough to test on an actual droid, which is the litmus test. 

<img width="764" alt="image" src="https://user-images.githubusercontent.com/3282677/233037761-bdbc795f-dc36-4412-b3c1-c1695c4de9fa.png">

# Drive control

The drive motor is a 84RPM gear motor with encoder (https://www.servocity.com/84-rpm-hd-premium-planetary-gear-motor-w-encoder/) that is coupled to the drive axis with an 1:1 gear ratio. It is controlled from the Arduino using a PWM signal, two direction pins and one enable pin. This configuration gives the following specs:

* Minimum duty cycle to break friction in static holder: ~10% (`analogWrite()` with a parameter of 20-25 out of 255)
* Minimum duty cycle to break friction in ball: TBD
* Encoder ticks per rotation: 4776.384 (taken from data sheet, experimental validation: TBD)
* Distance driven per tick in BB8 ball: 0.33mm
* Maximum velocity: TBD
* Maximum stall current draw: TBD
* Maximum current draw at full speed drive in ball: TBD

