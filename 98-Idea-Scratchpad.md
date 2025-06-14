# Refactor Remote Code
## Pairing process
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

Concepts:
* Right remote knows two receivers (L, D), accepts pairing