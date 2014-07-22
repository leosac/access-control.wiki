Leosac provides xml configuration files for both **core** and **hardware** settings. These two files are needed by Leosac at start up (see `-g` and `-f` flags) and must be valid, otherwise the program will refuse to launch.

<a name='Core-Configuration-Overview'/>
## Core configuration overview

The core configuration file contains modules and network settings. All settings must be contained inside the `<core>` node, otherwise they will be ignored.

### Example
```xml
<?xml version="1.0"?>
<core>
    <plugindir>.</plugindir>
    <plugindir>/usr/local/bin/leosac/custom</plugindir>
    <module file="libdoor.so">
        <alias>doorA</alias>
        <properties>
            <doorconf>cfg/doorA.conf</doorconf>
            <buzzer>buzzerA</buzzer>
            <doorRelay>relayA</doorRelay>
            <doorSensor>sensor</doorSensor>
            <grantedLed>led1</grantedLed>
        </properties>
    </module>
    <module file="libjournal.so">
        <alias>log</alias>
        <properties/>
    </module>
    <module file="libledmonitor.so">
        <alias>monitor</alias>
        <properties>
            <led type="system" device="green"/>
        </properties>
    </module>
    <module file="libwiegand.so">
        <alias>reader</alias>
        <properties>
            <target>doorA</target>
            <readerDevice>readerA</readerDevice>
        </properties>
    </module>
    <module file="libauthtest.so">
        <alias>authtest</alias>
        <properties>
            <configpath>cfg/auth.conf</configpath>
        </properties>
    </module>
    <network enabled="false">
        <interface>eth0</interface>
        <dhcp>true</dhcp>
        <netmask>255.255.255.0</netmask>
        <default_ip>192.168.0.10</default_ip>
    </network>
</core>
```

### Modules

Since Leosac is based on a multi-module architecture, it has to know where and what modules to load at start up.

* `<plugindir>` specifies a directory where modules can be found on the file system (the search is **not** recursive). This node is mandatory, but several occurrences are allowed (one path per node, relative or absolute)
```xml
<plugindir>.</plugindir>
<plugindir>/usr/local/bin/leosac/custom</plugindir>
```
* `<module>` holds the configuration of each module. each one **must** set the `file` attribute and contain **at least** a unique `<alias>` (user-chosen name to reference it) and an empty `<properties>` node.

**Note**: the `file` attribute **must not** contain the path, the file has to be found in one of `<plugindir>` nodes.
```xml
<module file="libjournal.so">
    <alias>log</alias>
    <properties/>
</module>
```

Each module is free to store its settings in the `<properties>` node, so it may be left unused. For more details, see the configuration layout for each individual module.

### Network

Leosac Network configuration is accessible via the `<network>` node. Basic information can be changed here but you can also disable it completely by setting the attribute `enabled` to `false`.
* `<interface>`: Unix name of the network interface (typically `eth0`)
* `<dhcp>`: toggle DHCP
* `<netmask>`: sets net mask 
* `<ip>`: sets a custom IP
* `<default_ip>`: this IP is used when the default configuration is forced

**Note**: CIDR notation is not supported.

```xml
<network enabled="true">
    <interface>eth0</interface>
    <dhcp>true</dhcp>
    <netmask>255.255.255.0</netmask>
    <ip>192.168.0.42</ip>
    <default_ip>192.168.0.10</default_ip>
</network>
```

<a name='Hardware-Configuration-Overview'/>
## Hardware configuration overview

The hardware configuration file contains information about all used devices. All settings must be contained inside the `<hardware>` node, otherwise they will be ignored.

### Example
```xml
<?xml version="1.0"?>
<hardware>
    <platform name="CubieBoard2">
        <gpioalias id="1">gpio1_pd0</gpioalias>
        <gpioalias id="2">gpio2_pd1</gpioalias>
        <gpioalias id="3">gpio3_pd2</gpioalias>
        <gpioalias id="4">gpio4_pd3</gpioalias>
        <gpioalias id="5">gpio5_pd4</gpioalias>
        <gpioalias id="6">gpio6_pd5</gpioalias>
        <gpioalias id="7">gpio7_pd6</gpioalias>
        <gpioalias id="8">gpio8_pd7</gpioalias>
        <gpioalias id="9">gpio9_pd8</gpioalias>
    </platform>
    <devices>
        <device type="dip" name="dipswitch">
            <switches>3</switches>
            <switch0 pin="1" direction="in"/>
            <switch1 pin="2" direction="in"/>
            <switch2 pin="3" direction="in"/>
        </device>
        <device type="buzzer" name="buzzerA">
            <gpio pin="4"/>
        </device>
        <device type="led" name="led1">
            <gpio pin="5"/>
        </device>
        <device type="relay" name="relayA">
            <gpio pin="6"/>
        </device>
        <device type="button" name="sensor">
            <gpio pin="7" direction="in" interruptmode="rising"/>
        </device>
        <device type="sysfsled" name="green" ledname="green:ph20:led1"/>
        <device type="sysfsled" name="blue" ledname="blue:ph21:led2"/>
        <device type="wiegandreader" name="readerA">
            <higpio pin="8" direction="in" interruptmode="falling"/>
            <logpio pin="9" direction="in" interruptmode="falling"/>
        </device>
    </devices>
</hardware>
```