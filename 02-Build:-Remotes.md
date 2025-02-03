## Parts

Please check that you have all the parts.

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Remotes/Build-Remotes-Overview.jpeg"/>
</center>

You should have:
**Right Top Board (blue PCB)**
* The PCB itself
* Two potentiometers
* One 6-pin male pin header
* One 4-pin male pin header

**Right Bottom Board (blue PCB)**
* The PCB itself
* One joystick
* Five push buttons (we only need four, one is spare)
* One On/Off Switch
* One 6-pin female pin header
* One 4-pin female pin header
* One antenna (connected to the XBee board on the PCB)

**Left Top Board (yellow PCB)**
* The PCB itself
* One display module
* One 6-pin male pin header
* One 4-pin male pin header

**Left Bottom Board (yellow PCB)**
* The PCB itself
* One joystick
* Five push buttons (we only need four, one is spare)
* One On/Off Switch
* One 6-pin female pin header
* One 4-pin female pin header
* One antenna (connected to the XBee board on the PCB)

## Preparation

Carefully remove the antennas from the XBee modules. **Do not pull the connector straight up**, it's best to gently angle it up on the side and lever it off. Be careful!

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Remotes/Build-Remotes-Remove-Antenna.jpeg" width="300" />
</center>

On the boards that have them, break off the wings. These are used for boards that have SMD soldered parts on both sides, not just on one. They should snap off easily. If you find a lot of resistance, use a pair of needle-nose pliers but grasp the wings, not the main board with it!

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Remotes/Build-Remotes-Break-Off-Wings.JPG" width="300" />
</center>

## Bottom Board - Left Remote (Yellow PCB)

Turn the board so that the XBee and ESP32 are facing down, and the USB port faces towards you. The side of the board you are looking at is the "up" side, and gets all the components. Please refer to the picture below showing where the parts go.

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Remotes/Build-Remotes-Solder-Order.jpeg" width="500" />
</center>

It is a good idea to solder the parts in the order of their height - you will likely lay the board facedown on the table with a component in place, then tack it by soldering one of its pins, and that is easiest if you start with the lowest components. 

1. On/Off Switch
2. Push Buttons
3. 4-Pin and 6-Pin Female Headers (Picture shows Male, that is a mistake!!!)
4. Joystick

**Note:** Make sure all components sit flush with the PCB and are straight. It is a good idea to tack on parts by soldering only one pin, then holding them down to straighten them out while re-heating the solder tack, and only then soldering the other pins. The push buttons and joystick have corrugated pins to take away mechanical strain from the solder joints. These tend to be a bit hard to push in, and it's easy to bend the more delicate connection pins if they are not sitting in their holes correctly. This is especially true for the joystick, which has ten connection pins. Make sure that all of them are seated properly before you solder any of them! Here is a picture with a correct and a bad example. Can you spot the connection pin sticking out on the side, when it should really be sticking down into its hole?

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Remotes/Build-Remotes-Button-Flush.jpeg" width="400" />
</center>

## Top Board - Left Remote (Yellow PCB)

## Bottom Board - Right Remote (Blue PCB)

## Bottom Board - Right Remote (Blue PCB)

## Test