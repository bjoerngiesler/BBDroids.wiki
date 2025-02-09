## Power PCB
### Parts & Build

This is a fairly easy build. You need (top to bottom in the picture, colors subject to change):
* One connector pair (male / female, green in the picture) for the main input
* Two 2-pin JST male connectors (white) for the motor cooling fans
* Four XT30 female connectors (yellow) for everything that needs battery power
* One fuse holder and 10A fuse
* Two standoffs and screws for the IMU
* One 9-pin female pin header connector, also for the IMU.

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Power%20Board/Build-Power-Parts.jpeg" width=500 />
</center>

Solder all components onto the board, taking care of polarity:

* The screw-down connector is agnostic to polarity at solder time, but be careful connecting + to the right hand side and - to the left hand side, marked by the V_IN symbols underneath the logo. It is not agnostic to mounting position - solder it so that the flathead screws to screw down the wires point towards the fuse holder.
* The JST connectors for the cooling fans have an opening that should point to the left in the picture.
* The XT30 connectors go in with the blocky end to the bottom, towards the "+" sign marked next to the bottom left connector in the picture.

### Test 

Once everything is soldered, and before you apply power, insert the fuse and test the board with your multimeter following the guides in the following picture.

<center>
<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Build%20Pictures/Power%20Board/Build-Power-Test.jpeg" width=300 />
</center>

Everything marked with a blue dot should be connected:
* All top poles (rounded shape) of the XT30 connectors
* The two top poles of the fan connectors
* The left pole of the screw down connector
* The 3rd pin from the left of the 9-pin IMU connector.

Everything marked with a red dot should be connected:
* All bottom poles (blocky shape) of the XT30 connectors
* The right pole of the screw down connector

Make sure there is no short between any two points marked in red and blue respectively.

Once you've made sure you have no shorts, and everything is connected properly, apply power (anything between 12V and 16V) to the screw-down connector. Power should come from a bench supply for testing, and should be limited to <1A. If you don't have a bench supply, testing with a battery is OK too, but be careful!

There are no LEDs on the board, so use your multimeter to measure. Every XT30 connector should have exactly the voltage you put in. The 12V fan connectors at the top should have less than what you put in, but without load it can be more than the 12V specified. On my test board, I'm measuring 14.5V when I input 16V, and exactly 12V when I input exactly 12V.

### Mount in droid

Insert the board into the printed Top Frame with the two "wings" (in the picture on top) pointing towards the hole for the on/off switch on the droid's right side. Use the standoffs at the bottom of the board (left & right next to the female pin header) to fasten the board. The holes left for the standoffs should be self-tapping but you can tap them for M2.5 if you like. Use the two provided M2 mounting screws to fasten the board's "wings" left and right next to the hole for the power switch.

## Main PCB
### Parts
### Build
### Mount in droid