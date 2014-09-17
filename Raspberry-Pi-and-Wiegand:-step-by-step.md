*Not complete yet*.

This page describes how to set up a Raspberry with a Wiegand reader, step by step.

## Informations

* We use GPIO pins **14** and **15** for the Wiegand reader data transmission wires, respectfully for **Data0** and **Data1**.
* We use GPIO pin **3** to light up the LED (meaning the door is open).
* Wiegand reader **Data0** and **Data1** generally output +5V. Raspberry Pi's GPIO voltage levels are 3.3 V. 

### Voltage divider

We went to go from +5V to +3.3V. We use R1 = 330 and R2 = 560. This gives Vout = 3.146. Close enough.