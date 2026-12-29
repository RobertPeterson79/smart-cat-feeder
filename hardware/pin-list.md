# Pin list

Taken from the firmware for the ESP32 DevKit V1 (30-pin).

> **Not a wiring diagram.** It doesn't show the fuses, regulator, relay driver, or resistors these circuits need. **Not yet tested on real hardware.**

| Pin | Feeder | Water dispenser |
|---|---|---|
| GPIO2 | Status light | Status light |
| GPIO4 | Power meter clock (SCL) | Power meter clock (SCL) |
| GPIO13 | Power meter data (SDA) | Power meter data (SDA) |
| GPIO14 | – | Leak sensor pads |
| GPIO16 | Left bowl scale, data | – |
| GPIO17 | Left bowl scale, clock | – |
| GPIO18 | Feed motor signal | Pump relay |
| GPIO19 | Feed motor relay | Pump MOSFET |
| GPIO21 | Gate servo signal | – |
| GPIO22 | Bowl light | Bowl light |
| GPIO23 | Motion sensor | Motion sensor |
| GPIO25 | Right bowl scale, data | Bowl scale, data |
| GPIO26 | Right bowl scale, clock | Bowl scale, clock |
| GPIO27 | Back button | Back button |
| GPIO32 | Hopper scale, data | Tank scale, data |
| GPIO33 | Hopper scale, clock | Tank scale, clock |
| GPIO34 | USB power check | USB power check |
| GPIO35 | Lid and chute switches | – |
| GPIO36 | Power check at the motor | Power check at the pump |
