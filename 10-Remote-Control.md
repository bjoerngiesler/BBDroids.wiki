# Supported remote control types

Currently LibBB supports only XBee remote control. There was support for Spektrum satellite receivers at some point, but it has not been looked at in a while.

However in the future we want to support multiple types of remotes, that will be added one by one:
* XBee (long and safe range, flexible packeting and configuration, can be used in parallel to Wifi)
* Spektrum 24GHz (long and safe range, industry standard, can be used in parallel to Wifi)
* ESPnow (medium range, cannot be used in parallel to Wifi because it uses Wifi hardware as the transport base layer)
* Bluetooth (short to medium range, can support remote control by phone, cannot be used in parallel to Wifi on most architectures)

# XBee remote control

## Simple XBee Station Encoding
Every XBee station has a 16 bit unique address (the „MY“), apart from the channel and PAN parameters. As a default, we use 0x3333 as a PAN. But it is highly encouraged, at conventions or similar, to go into your droid’s Wifi and use the console to configure for an unique PAN - the Builder ID field for the station is not enough to differentiate world wide, and you really don’t want to connect to / steer another person’s droid by accident. This is unlikely to happen but not impossible at large conventions.

### Bits 14, 15: Station type
Encoded by bits 14 and 15 (the highest bits) of the MY. Two bits give 4 values: 
- 0: This is a droid (i.e. a receiver).
- 1: This is a remote control (i.e. a sender).
- 2: This is a PC or other diagnostic device.
- 3: This is a device in pairing mode (reserved / not implemented for now).

### Bits 11, 12, 13: Droid type / Remote type
These 3 bits give an indication, depending on whether the station is a droid or a remote, what basic type we are looking at. 

**For droids:**
This encodes only the most basic kinematics of course, more detailed settings are done either in the droid or the remote.
- 0: Static droids without a drive system.
- 1: Differential, dynamically stable kinematics, like R2 units (things that don’t wobble).
- 2: Differential, dynamically unstable kinematics along one axis, like D-O (things that wobble only in one direction).
- 3: Drive/tilt dynamically unstable kinematics along two axes, like BB-8 (things that wobble in two directions).
- 4: Holonomous drives, like B2EMO.
- 5: 4 legged walking droids, like AT-ATs.
- 6: 2 legged walking droids, like Ducklings.
- 7: Reserved.

**For remotes:**
- 0: Bavarian Builders left remote (2 axis plus button joystick, 3 buttons, 6DOF IMU)
- 1: Bavarian Builders right remote
- 2-7: Reserved.

### Bits 4, 5, 6, 7, 8, 9, 10: Builder ID; Bits 0, 1, 2, 3: Station ID
This allows distinguishing up to 128 different builders and up to 16 droids / remotes / other stations per builder. Please note that this is absolutely not a world-wide unique identifier - we have thousands of members right now, we would need a separate 16bit address to identify each one of us. And there is no central registry. In fact the distinction between Builder ID and Station ID is somewhat arbitrary, if you have more than 16 droids to control you can of course wrap into the Builder ID field.

## XBee Pairing Protocol
It is clear that the simple XBee addressing scheme is not safe, e.g. for large conventions where many people drive many droids. For example, if two builders at a convention have only an R2-D2 each, both having Droid ID 0, and they both use the same builder ID (of which there are only 128), their droids will have the same station ID, so one remote will talk to two droids at the same time, creating confusion that may be very hard to debug. This can be worked around by using a different PAN, but it's hardly safe.

However each XBee has a 64 bit address that gives unique addressing. A future extension will support pairing remotes to droids, so that this kind of uncertainty can be excluded.