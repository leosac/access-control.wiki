*Not complete yet*.

This page describes how to set up a Raspberry with a Wiegand reader, step by step.

# Informations

### General infos

* We use GPIO pins **14** and **15** for the Wiegand reader data transmission wires, respectfully for **Data0** and **Data1**.
* We use GPIO pin **3** to light up the LED (meaning the door is open).
* Wiegand reader **Data0** and **Data1** generally output +5V. Raspberry Pi's GPIO voltage levels are 3.3 V. 
* We need a total of 4 wires going to the Raspberry Pi's GPIOS. Last one is for **ground**.

Here is the Raspberry Pi GPIO layout for informations:
![Raspberry Pi GPIO layout](https://github.com/islog/leosac/wiki/image/raspberry-pi-rev2-gpio-pinout.jpg)

### Voltage divider

A Wiegand reader will usually use +5V as its "high" voltage level. However, Raspberry Pi's pins are built to deal with 3.3V current. Therefore we need to reduce the voltage in order to not damage the pins.

We want to go from +5V to about +3.3V: `Vin = +5` and we would like `Vout = +3.3`.

We will use 2 resistors: `R1 = 330` and `R2 = 560`. This gives `Vout = 3.146`, which is acceptable.

# Guide

### Step 1: Prepare the GPIOs.

Raspberry Pi with wires connected to GPIO.

![Raspberry Pi with wires connected to GPIO](https://github.com/islog/leosac/wiki/image/raspi_wiegand/img_1.jpg)

**Infos**:

* The *black wire* is connected to the **ground** GPIO pin.
* The *blue wire* goes to GPIO 3.
* The *green wire* is connected to GPIO 14.
* The *white wire* is connected to GPIO 13.


### Step2: Prepare breadboard.

This is what the breadboard look like, with 4 resistors for voltage divider. The led will be lighted if an access control is successful.

![Breadboard with resistor](https://github.com/islog/leosac/wiki/image/raspi_wiegand/img_2.jpg)


