## Overview

To ease the configuration of the hardware setup of Leosac, it uses what we call **Devices**. They contain some basic logic and configuration. Basically when you need to listen on a button, to light a LED or to trigger a relay, you'll have to configure the associated device in the hardware configuration file, so any module can access and control it.

## GPIO

While Leosac provides an easy configuration process for devices in the _software_, it relies on heavy use of [GPIO](http://en.wikipedia.org/wiki/General-purpose_input/output)s on the _hardware_ side. GPIOs are easy to set up, and the majority of embedded Linux boards are equipped with it. A lot of built-in devices are connected that way in Leosac, so you'll need to be familiar with it to properly [configure them](https://github.com/islog/leosac/wiki/GPIO)

Leosac provides several basic devices to play with. Here's a list with the alias used in the configuration file.

| Device | Config alias
|--------|--------------|
| Button | `button` |
| Buzzer | `buzzer` |
| DIP Switch | `dip` |
| Led | `led` |
| Relay | `relay` |
| SysFs Led | `sysfsled` |
| Wiegand Reader | `wiegandreader` |

