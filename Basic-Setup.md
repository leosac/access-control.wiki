This page will guide you through a basic setup of Leosac on a RaspberryPi rev2, connected with a R10 card reader from HID.

What you will need:
* RaspberryPi board with Raspbian installed
* [R10](http://www.hidglobal.com/products/readers/iclass/r10) RFID card reader
* A breadboard with a few cables

This introduction will not explain how to install Raspbian on your RaspberryPi, but plenty of tutorials are available on the web for that.

## 1. Install Leosac

First, make sure you have installed all the dependencies:
```shell
sudo apt-get install cmake libtclap-dev libboost-dev
```
Then you can follow instructions on [this page](https://github.com/islog/leosac/wiki/Build-and-install) for a standard install.

## 2. Configuration

The provided configuration in `installdir/share/leosac/cfg/basic/` should be sufficient for this basic setup, but feel free to tinker with these files.

## 3. Hardware setup

![RaspberryPi pinout](https://github.com/islog/leosac/wiki/image/raspberry-pi-rev2-gpio-pinout.jpg)

// TODO

## 4. Start Leosac

To start, just execute this command and replace _installdir_ with the actual install directory (`/usr/local/` by default)

```shell
leosac -g installdir/share/leosac/cfg/basic/hw.xml -f installdir/share/leosac/cfg/basic/core.xml
```