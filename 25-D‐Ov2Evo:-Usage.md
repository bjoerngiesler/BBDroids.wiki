# Diagnostics

## Mainboard LEDs

### Status LED
* White: Starting up, D-O subsystem not yet started (or stopped again)
* Red: Error starting up
* Flashing Red: Low power
* Blue: Running under USB power (i.e. servos off, drive system off)
* Yellow: D-O subsystem started, but some non-critical but important component missing (e.g. XBee communication)
* Green: Running, all OK

### Communication LED
* Off: No communication packets in the last 100ms
* Flashing Blue: Packet came in from left remote in the last 100ms
* Flashing Green: Packet came in from right remote in the last 100ms
* Flashing White: Packet came in from both remotes in the last 100ms

### Drive Mode LED
* Off: Drive mode off
* Blue: Drive mode on, in speed control mode, drive stick input below deadband
* Green: Drive mode on, in position control mode (automatic after drive stick in deadband for less than configurable delay)
* White: Drive mode on, in speed control mode, drive stick input above deadband