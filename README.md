# Power meter

Have an [EDMI
Mk7A](https://www.edmi-meters.com/wp-content/uploads/2025/06/MKT-FS-063-Mk7A-Factsheet-ANZ-Rev-03.pdf)
smart meter in my flat. It has convenient real time RS232 output, but this is
unfortunately hidden underneath a tamper seal, meaning I need to pay to get it
re-certified if I break it.

It does have a red LED that pulses every watt-hour consumed. This project is a
wifi-enabled phototransistor to read that led and transmit to my home LAN.

![ss](./pcb_screenshot.png)
