# Diagnostics

## Mainboard LEDs

### Status LED
* White: Starting up, D-O subsystem not yet started (or stopped again)
* Red: Error starting up
* Flashing Red: Low power
* Blue: Running under USB power (i.e. servos off, drive system off)
* Green: Running, all OK

### Communication LED
* Off: No communication packets in the last 100ms
* Flashing Blue: Packet came in from left remote in the last 100ms
* Flashing Green: Packet came in from right remote in the last 100ms
* Flashing White: Packet came in from both remotes in the last 100ms

### Drive Mode LED