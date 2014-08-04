# Module architecture

Leosac is designed to be flexible and maintainable. We chose to split the architecture in several modules, each having a particular role, monitored by the core program that will handle the communication between each one of them. 

Here's a list of the different modules:
* Door
* Access Point
* Authentication
* Logger
* Monitor

Each one of these modules can be **modified** or even **replaced** to provide a new set of custom functionality. Multiple instance can be spawned by Leosac, each with its own configuration.

These modules are implemented as Unix shared libraries, and are loaded at run-time.
Ex: `libledmonitor.so` could be the file containing a led-based monitor module.

## Door module

The **door** module is abstracting the door behavior (obviously).

If we ever want to open, close or read its state, this is the module we want to talk to. However, it could not only be a physical door, but completely different devices, like the lights of a room, or a secured metal case.

The important notion here is that this module represent something that is **restricted**, that we can **unlock** for authorized users. 99% of the time, this will effectively be a door, but can be something else, because the underlying system will not care about the real physical device.

## Access Point

