# Refactor Remote Code
## Pairing process
### Xbee

**Pair droid 1st**
1. Droid in pairing mode (console command), clears node list
2. Catalog nodes, filter for receivers
3. L->D: add node L (configurator|sender) (ack)
4. Droid has first configurator, leaves pairing mode
5. L: add node D (receiver)

Resulting nodelist graph:
```mermaid
graph TD;
    L--receiver-->D;
    D--configurator|sender-->L;
```


**Pair right**
1. R in pairing mode (button push), clears node list
2. Catalog nodes, filter for senders
3. L->R: add node L (configurator|receiver) (ack)
4. R has first configurator, leaves pairing mode
5. L->R: add node D (receiver) (ack)
6. L->D: add node R (sender) (ack)
7. L: Add node R (sender)

Resulting nodelist graph:
```mermaid
graph TD;
    L --receiver--> D;
    L --sender--> R;
    R --configurator|receiver--> L;
    R --receiver--> D;
    D --configurator|sender--> L;
    D --sender--> R;
```

Alternative 

**Pair right 1st**
1. R in pairing mode (button push), clears node list
2. Catalog nodes, filter for senders
3. L->R: Add node L (configurator|receiver) (ack)
4. R has first configurator, leaves pairing mode
5. L: Add node R (sender)
6. Nodelist: L: R(sender); R: L(configurator|receiver)


2. L->D: set  set left sender (ack)
**Pair droid**
1. Catalog nodes, filter for receivers
2. L->D: set left sender (ack)
3. L->R: set droid (ack)
4. L->D: set right sender (ack)

Concepts:
* Right remote knows two receivers (L, D), accepts pairing