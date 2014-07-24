GPIOs can be found in many device, and they can be used to connect a wide panel of hardware, ranging from LEDs, buttons to more advanced devices like card readers. They can be used to read a signal, drive a servomotor, control relays and many other things.

Leosac provides support for them through sysfs in Linux, and are entirely configurable. Sysfs is a virtual file system used to access hardware devices in user-space, but we will only cover gpios for now.

Here is a guide about how to configure them properly in Leosac. Let's start with an example:
```xml
<device type="wiegandreader" name="r10reader">
    <higpio pin="15" direction="in" interruptmode="falling"/>
    <logpio pin="14" direction="in" interruptmode="falling"/>
</device>
```

### Direction



### Value

### 
