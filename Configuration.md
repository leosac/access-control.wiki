# Configuration files

Leosac provides xml configuration files for both **core** and **hardware** settings. These two files are needed by Leosac at start up (see `-g` and `-f` flags) and must be valid, otherwise the program will refuse to launch.

## Core configuration

The core configuration contains modules and network settings. All settings must be contained in the `<core>` node, otherwise they will be ignored.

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
* `<module>` holds the configuration of each module. each one **must** set the `file` attribute and contain **at least** an `<alias>` (user-chosen name to reference it), and an empty `<properties>` node.

### Network

