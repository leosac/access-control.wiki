This page will guide you through a basic setup of Leosac on a RaspberryPi rev2, connected with a R10 card reader from HID.

What you will need:
* RaspberryPi board with Raspbian installed
* [R10](http://www.hidglobal.com/products/readers/iclass/r10) RFID card reader
* A breadboard with a few cables

## 1. Install Leosac

See [this page](https://github.com/islog/leosac/wiki/Build-and-install)

## 2. Configuration

The provided configuration in `installdir/share/leosac/cfg/basic/` should be sufficient for this basic setup, but feel free to tinker with these files.

```shell
installdir
|-- bin
|   `-- leosac
|       |-- leosac
|       |-- libauthtest.so
|       |-- libdoor.so
|       |-- libjournal.so
|       |-- libledmonitor.so
|       |-- librpleth.so
|       `-- libwiegand.so
`-- share
    `-- leosac
        `-- cfg
            |-- auth.conf
            |-- default.xml
            |-- defaultDebug.xml
            |-- doorA.conf
            |-- doorB.conf
            |-- hardwareCubie2.xml
            |-- hardwareDebug.xml
            `-- hardwarePi.xml
```

## 3. Hardware setup

//TODO

## 4. Start Leosac

To start, just execute this command and replace _installdir_ with the actual install directory (`/usr/local/` by default)

```shell
leosac -g installdir/share/leosac/cfg/basic/hw.xml -f installdir/share/leosac/cfg/basic/core.xml
```