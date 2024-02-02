# Supported remote control types

Currently LibBB supports only XBee remote control. There was support for Spektrum satellite receivers at some point, but it has not been looked at in a while.

However in the future we want to support multiple types of remotes, that will be added one by one:
* XBee (long and safe range, flexible packeting and configuration, can be used in parallel to Wifi)
* ESPnow (medium range, cannot be used in parallel to Wifi because it uses Wifi hardware as the transport base layer)
* Bluetooth (short to medium range, can support remote control by phone, cannot be used in parallel to Wifi on most architectures)
* Spektrum 24GHz (long and safe range, industry standard, can be used in parallel to Wifi)

# Realtime protocol for remote control

The realtime protocol is designed for low-latency, high-frequency links such as ESPnow, XBee, or Bluetooth. It is stateless, mostly unidirectional, and has only one fixed packet frame size of 10 bytes, with a 9-byte packet, of which 8 bytes are the payload.

There are four different packet types:
* Control packets (`PACKET_TYPE_CONTROL`): These are designed to be sent continuously from remote controls to droids, at high rates of 25-100 frames per second. They contain information about 5 axes and 5 buttons each. Typically sent without requesting a receive confirmation from the protocol they are sent over.
* State packets (`PACKET_TYPE_STATE`): These are designed to be sent continuously from droids to remote controls, also at high rates of 25-100 frames per second. They contain information about the droid's state ("telemetry"). Typically sent without requesting a receive confirmation from the protocol they are sent over.
* Configuration packets (`PACKET_TYPE_CONFIG`): These are designed to set various parameters in both the droid and the remote controls. As such, they are not sent continuously but rather for example as a reaction of some interface event the user triggers on the remote. Typically sent with requesting a receive confirmation from the protocol they are sent over.
* Pairing packets (`PACKET_TYPE_PAIRING`): Currently the protocol does not have an option to safely pair remotes to droids, which is a (small) safety risk. In the future, this packet type will be used to implement a safe pairing mechanism.

## Packet frame

The packet frame contains the packet itself plus an 8-bit CRC calculated using the `bb::Packet::calculateCRC()` method.

## Packet

The packet contains an 8-bit flags field and the 8-byte payload. The flags field is interpreted as follows:

* Bit 7 and 6 encode the packet type (`PACKET_TYPE_CONTROL`: 0, `PACKET_TYPE_STATE`: 1, `PACKET_TYPE_CONFIG`: 2, `PACKET_TYPE_PAIRING`: 3).
* Bit 5 and 4 encode the packet source (`PACKET_SOURCE_LEFT_REMOTE`: 0, `PACKET_SOURCE_RIGHT_REMOTE`: 1, `PACKET_SOURCE_DROID`: 2, `PACKET_SOURCE_TEST_ONLY`: 3). The value of `PACKET_SOURCE_TEST_ONLY` can be used for protocol testing from an unspecified other source; reception of such packets will be announced but no action will be taken on their reception.
* Bit 3, 2, and 1 encode a sequence number rising from 0 to 7, then wrapping. This number can be evaluated to diagnose packet loss through protocol or reception errors or timing problems.
* Bit 0 is reserved.

The payload is a union field to be interpreted depending on bit 7 and 6 of the flags field, as follows:

## Control payload (`PACKET_TYPE_CONTROL`)

Control packets encode five axes with a 10-bit resolution, values ranging from -512 to 511, five boolean fields encoding button press states on the remote control, and one boolean "event" field. 

On the Bavarian Builders remotes, these axes are filled with the following information:

* Axis 0: Horizontal joystick motion
* Axis 1: Vertical joystick motion
* Axis 2: Gyro roll position
* Axis 3: Gyro pitch position
* Axis 4: Gyro heading position
* Button 0: Side / Front ("index")
* Button 1: Side / Back ("pinky")
* Button 2: Front / Left
* Button 3: Front / Right
* Button 4: Joystick push button

The "event" boolean can be used to trigger events unspecified by the protocol. E.g. the accelerometer in the remote can be used to detect a shake or bump of the remote, and this can be sent as the event.

The `CommandPacket` struct contains convenience methods to set and retrieve axis information in the form of floats. For ease of use, these floats are designed to be used in the range of [-1.0 .. 1.0], and are mapped to the 1024 resolution steps of the respective axis.

## State payload (`PACKET_TYPE_STATE`)

## Config payload (`PACKET_TYPE_CONFIG`)

## Pairing payload (`PACKET_TYPE_PAIRING`)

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