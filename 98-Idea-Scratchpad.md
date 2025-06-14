# Refactor Remote Code
## Pairing process
### Xbee
**Pair droid 1st**
1. Droid in pairing mode (console command), clears configurator and sender lists
2. Catalog nodes, filter for receivers
3. L->D: set configurator and sender (ack)
4. Droid leaves pairing mode
5. L: add receiver D
6. L: receivers (D), D: senders (L), configurators (L)

**Pair right**
1. R in pairing mode, clears configurator and receiver lists
2. Catalog nodes, filter for senders
3. L->R: set configurator (ack)
4. R leaves pairing mode
5. L->R: add receiver L (ack)
6. L->R: add receiver D (ack)
7. L->D: add sender R (ack)
8. L: receivers (D), R: configurators (L), receivers (L, D), D: configurators (L), senders (L, R)


Alternative 
**Pair right 1st**
1. Catalog nodes, filter for senders
2. L->D: set  set left sender (ack)
**Pair droid**
1. Catalog nodes, filter for receivers
2. L->D: set left sender (ack)
3. L->R: set droid (ack)
4. L->D: set right sender (ack)

Concepts:
* Right remote knows two receivers (L, D), accepts pairing