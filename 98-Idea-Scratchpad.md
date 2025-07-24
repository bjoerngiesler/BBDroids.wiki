# Refactor Remote Code

## Basic ideas
* Backends for different transport protocols and application protocols (possibly combined for simplicity). Current list, to be extended: 
    * MCS over XBee
    * MCS over ESPnow
    * MCS over BLE
    * MCS over UDP
    * DroidDepot over BLE
    * Sphero over BLE
* Common API that hides backend completely, offering mechanisms for
    * discovery
    * pairing
    * transmission of control packets
    * [Mapping of remote axes to droid inputs ](https://github.com/bjoerngiesler/BBDroids/wiki/98-Idea-Scratchpad#axes-mapping) (speed, turn rate, dome angle, dome turn rate, servos, head roll/pitch/heading, ...)
* Extended API functionality to include 
    * querying available inputs from the droid (Spheros and Depot droids have few unchangeable inputs, but a droid may have many depending on the control software)
    * droid-side axis/input mapping and mixing
    * querying and setting parameters

## Pairing process
### Concepts

Nodes communicate between each other using 2 types of packets:
* **Control packets** - these are used for remote control tasks. This means they are unidirectional, do not expect an acknowledgement, and go from sender to receiver.
* **Config packets** - these are used for network management and general configuration. They require acknowledgment (so they can time out if the communication partner is not available or the network is congested). In some cases the acknowledgment consists of the same (binary copied) packet with the acknowledgment flag set. In other cases, it consists of an answer packet corresponding to the question packet.

A paired set of remotes and droid form a network of nodes. Each node holds a list of other nodes together with the relationship it has with them. Node A will only accept communication from node B if the relationship it thinks it has with node B fits the type of communication it is seeing.

Any node (here noted as node A) can know any other node (here noted as node B) as a combination of
* **receiver** - meaning that it will send control packets to node B (only if node A is a sender),
* **sender** - meaning that it will accept control packets from node B (only node A is a receiver),
* **configurator** - meaning that it will accept config packets from node B.

For pairing, the list of partner nodes is cleared. A node will stay in pairing mode until it receives the first command to add a node with a relationship as configurator. Once it has received ("knows") the configurator, it immediately leaves pairing mode. From this point on, it will only accept config packets 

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

The Monaco control system offers 36 Axes total on two remotes (18 per remote):
* Joystick Horizontal, Vertical (10 bits of resolution each = 1024 unique values)
* IMU Rotation Roll, Pitch, Heading (10 bits each)
* IMU Acceleration X, Y, Z (8 bits of resolution each = 256 unique values)
* Potentiometer 1 and 2 (8 bits each)
* Battery (6 bits of resolution = 32 unique values)
* 7 Trigger Buttons (1 bit of resolution each = 2 unique values).
The A xes are defined by an 8-bit axis identifier, 