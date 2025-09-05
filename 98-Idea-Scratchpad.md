# Refactor Remote Code

## Basic ideas
* Backends for different transport protocols and application protocols (possibly combined for simplicity). Current list, to be extended: 
    * MCS over XBee
    * MCS over ESPnow
    * MCS over BLE
    * MCS over UDP
    * DroidDepot over BLE
    * Sphero over BLE **done**
* Common API that hides backend completely, using 100% the same program code to offer mechanisms for
    * discovery
    * pairing
    * transmission of control packets
    * [Mapping of remote axes to droid inputs ](https://github.com/bjoerngiesler/BBDroids/wiki/98-Idea-Scratchpad#axes-mapping) (speed, turn rate, dome angle, dome turn rate, servos, head roll/pitch/heading, ...) **done**, UI missing
* Extended API functionality to include 
    * querying available inputs from the droid (Spheros, Depot droids and similar store bought droids have few unchangeable inputs, but a DIY droid may have many depending on the control software)
    * droid-side axis/input mapping and mixing
    * querying and setting parameters

## Concepts

Nodes communicate between each other using 3 types of packets:
* **Pairing packets** - these are used for network management. Broadcasts are unidirectional, pairing requests / replies are bidirectional.
* **Control packets** - these are used for remote control tasks. This means they are unidirectional, do not expect an acknowledgement, and go from sender to receiver.
* **Config packets** - these are used for general configuration. They require acknowledgment (so they can time out if the communication partner is not available or the network is congested). In some cases the acknowledgment consists of the same (binary copied) packet with the acknowledgment flag set. In other cases, it consists of an answer packet corresponding to the question packet.

A paired set of remotes and droid form a network of nodes. Each node holds a list of other nodes together with the relationship it has with them. Node A will only accept communication from node B if the relationship it thinks it has with node B fits the type of communication it is seeing.

Any node (here noted as node A) can know any other node (here noted as node B) as a combination of
* **receiver** - meaning that it will send control packets to node B (only if node A is a sender),
* **sender** - meaning that it will accept control packets from node B (only node A is a receiver),
* **configurator** - meaning that it will accept config packets from node B.


## Pairing

### Discovery
* Nodes go into discoverable mode if one of the following is true:
    * they have an empty configurator list and are not a configurator themselves
    * they are explicitly told to go into discoverable mode
* Nodes in discoverable mode are configured to receive broadcast packets.
* On discovery, the discovering configurator node sends a broadcast discovery packet each second until timeout is reached.
* On receipt of a broadcast discovery packet, nodes in pairing mode
    * temporarily add the node sending the discovery packet to the list of possible senders
    * reply with a discovery reply packet.
* The configurator adds the reply to the list of discovered nodes. 
* After a timeout (30s or so), when a discoverable node does not receive a pairing request from a node it has received a broadcast packet from, it removes the broadcasting node from the list of possible senders.

### Pairing
* After a node has been chosen from the list of discovered nodes, the configurator sends a pairing request packet, specifying whether to add the configurator node as configurator, sender, and/or receiver.
* The receiving node
    * configures itself to receive packets from the configurator 
    * adds the configurator's address to its list of configurators, senders and/or receivers, depending on what was specified
    * leaves discoverable mode, unless  explicitly instructed otherwise.

### Xbee
#### Variant 1: First pair droid, then pair right remote

**Pair droid**
1. Droid in pairing mode (console command or reflash), clears node list
2. Catalog nodes, filter for receivers, user selects droid
3. L->D: add node L (configurator|sender) (ack)
4. Droid has first configurator, leaves pairing mode
5. L: add node D (receiver)

Resulting nodelist graph (arrow denotes "knows-as" relation, not data flow):
```mermaid
graph TD;
    L--receiver-->D;
    D--configurator|sender-->L;
```

**Pair right**
1. R in pairing mode (button push), clears node list
2. Catalog nodes, filter for senders, user selects right remote
3. L->R: add node L (configurator|receiver) (ack)
4. R has first configurator, leaves pairing mode
5. L->R: add node D (receiver) (ack)
6. L->D: add node R (sender) (ack)
7. L: Add node R (sender)

Resulting nodelist graph (arrows denote "knows-as" relation, not data flow):
```mermaid
graph TD;
    L --receiver--> D;
    L --sender--> R;
    R --configurator|receiver--> L;
    R --receiver--> D;
    D --configurator|sender--> L;
    D --sender--> R;
```

#### Variant 2: First pair right remote, then pair droid

**Pair right remote**
1. R in pairing mode (button push), clears node list
2. Catalog nodes, filter for senders, user selects right remote
3. L->R: Add node L (configurator|receiver) (ack)
4. R has first configurator, leaves pairing mode
5. L: Add node R (sender)

Resulting nodelist graph (arrows denote "knows-as" relation, not data flow):
```mermaid
graph TD;
    R --configurator|receiver--> L;
    L --sender--> R;
```

**Pair droid**
1. Droid in pairing mode (console command or reflash), clears node list
2. Catalog nodes, filter for receivers, user selects droid
3. L->D: add node L (configurator|sender)
4. D has first configurator, leaves pairing mode
5. L->D: add node R (sender)
6. L->R: Add node D (receiver)
7. L: Add node D (receiver)

Resulting nodelist graph (arrows denote "knows-as" relation, not data flow):
```mermaid
graph TD;
    R --configurator|receiver--> L;
    L --sender--> R;
    L --receiver--> D;
    D --configurator|sender--> L;
    D --sender--> R;
    R --receiver--> D;
```

## Axes mapping

### Definitions
* **Axis**: An individual control offered by a remote, like a joystick axis, IMU axis, or button.
* **Input**: A value a droid offers to be set, like set speed, head turn rate, or sound trigger.
* **Resolution**: A measure for the number of different values an Axis can depict when moved from one extreme to the other, given by the Axis control itself and the limits of the on-the-wire protocol. 
* **Unit**: A description of the value range an Input is expecting, e.g. Unity (0..1), Centered Unity (-1..0..1) or Degrees (0..360). 
* **Mapping**: The association of an Axis to an Input. Multiple Inputs can be associated with the same Axis, but each Axis can only have one Input associated with it. 

### Droid inputs
All remote controlled systems offer at least some inputs that are directly changeable by remote. For a simple RC car this is typically the steering angle and the forward / backward speed of the drive motor. Already for a differential driven robot like R2 it could be speed and turn rate, or it could be left/right motor speed for a tank drive, so there's a choice. For the dome, it could be turn rate (practical if your dome can do continuous rotation) or dome angle setpoint (practical if your dome has a positioning system and you want it to look into a specific direction). You may want to do either if your droid can do both, depending on situation. Maybe your droid can control the manipulator arms, maybe it has dozens of servos for flaps and tools. Maybe it can even do position control. What remote axis controls what input is typically hard-coded, which is not elegant and in the way of a generalizable remote system. 

A central feature for the new remotes library is the ability to exposing droid inputs through a generalized API in the droid software, then querying them via the application protocol the remotes are using, so that the remotes can present the user with a menu-driven way to map remote axes to droid inputs. 

Some mixing features are also to be supported - remote axes can be interpreted as logarithmic, exponential or linear, axes can be multiplied with negative or positive percentage, added to one another or multiplied with one another. So an individual axis to input mapping can have the form
* input = function(percentage1 * axis1)
* input = function(percentage1 * axis1 + percentage2 * axis2)
* input = function(percentage * axis1 * axis2)

Percentages go from -125% to +125%, so attenuation and amplification are both possible. Function can be
* x' = x (linear)
* x' = sgn(x) * x * x (sign-preserving exponential; rises slowly for low values of x then increases in slope)
* x' = sgn(x) * sqrt(abs(x)) (inverse exponential; rises strongly for low values of x then decreases in slope). 

Axes are normed to [-1..1] so these operations cannot produce over-high amplification except through the use of percentages. While this scheme does not allow for the multi-linear mixing "curves" that some remote controls offer, it approaches them fairly well. 

### Monaco Controls System axes
The Monaco control system offers 36 Axes total on two remotes (18 per remote):
* Joystick Horizontal, Vertical (10 bits of resolution each = 1024 unique values)
* IMU Rotation Roll, Pitch, Heading (10 bits each)
* IMU Acceleration X, Y, Z (8 bits of resolution each = 256 unique values)
* Potentiometer 1 and 2 (8 bits each)
* Battery (6 bits of resolution = 32 unique values)
* 7 Trigger Buttons (1 bit of resolution each = 2 unique values).
The A xes are defined by an 8-bit axis identifier, 
