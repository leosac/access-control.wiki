GPIOs can be found in many device, and they can be used to connect a wide panel of hardware, ranging from LEDs, buttons to more advanced devices like card readers. They can be used to read a signal, drive a servomotor, control relays among many other things.

Leosac provides support for them through sysfs in Linux, and are entirely configurable. Sysfs is a virtual file system used to access hardware devices in user-space, but we will only cover gpios for now.

# Configuring GPIO properties

## Example
```xml
<device type="wiegandreader" name="r10reader">
    <higpio pin="15" direction="in" interruptmode="falling"/>
    <logpio pin="14" direction="in" interruptmode="falling"/>
</device>
<device type="led" name="led1">
    <gpio pin="3"/>
</device>
```

## Pin number

The `pin` attribute corresponds to the GPIO number. Get your hands on a pin-out diagram for the device your are using, then you'll know which pin is where.

## Direction

The `direction` attribute is used to tell if the pin is set as input or output. LEDs devices that are using GPIOs must set it as output, whereas a button will use it as output for example.

Values `in` and `out` are accepted. If not specified, `out` will be the default value.

## Value

The `value` flag is only used when direction is set as output, or will be ignored. It will set the logic state of the pin to high or low. You could use that to turn on and off a LED.

`true` or `false` are accepted values, `false` being the default value.

## Active State

The optional `activelow` flag is used to revert the default voltage association with high and low states.
By default, setting the GPIO value to high will 'activate' the GPIO, meaning a positive voltage of **+3.3V** (on some boards it's **+5V**) whereas setting it to low will drop it to **0V**. This flag is used to reverse this logic:

| State | `activelow="false"` | `activelow="true"` |
|----|----|----|
| High | +3.3V | 0V |
| Low | 0V | +3.3V |
The default value is `false`.

### Example
```xml
<device type="led" name="myled">
    <gpio pin="3" activelow="true"/>
</device>
```

## Interrupt Mode

When a GPIO is set as input, it can sometimes be used to generate interrupts. Interrupts are fired when the logical state of a input GPIO pin changes. Setting the interrupt mode will specify which signal events will trigger an interrupt.

This property is called `interruptmode` in Leosac:

| Value | Interrupt fired |
|----|----|
| `none` | Never |
| `rising` | On rising edge |
| `falling` | On falling edge |
| `both` | On both rising/falling edge |

**Note:** this feature is not available on all GPIO, only when they internally wired on the IRQ line of the processor. Also, edge mode support is unavailable in kernels older than 2.6.33

### Example
```xml
<device type="wiegandreader" name="r10reader">
    <higpio pin="15" direction="in" interruptmode="falling"/>
    <logpio pin="14" direction="in" interruptmode="falling"/>
</device>
```

## GPIO Alias

GPIO aliases are used when the gpio pin number is not sufficient to determine the real sysfs gpio name for your platform.

Generally, if `X` is the gpio number, `gpioX` will be the sysfs name of the GPIO. On some platform, that's not the case, so you have to manually provide an alias.

This is done by adding `<gpioalias>` nodes in the hardware configuration, under the `<platform>` section. 

### Example
```xml
<platform name="CubieBoard2">
    <gpioalias id="1">gpio1_pd0</gpioalias>
    <gpioalias id="2">gpio2_pd1</gpioalias>
    <gpioalias id="3">gpio3_ph14</gpioalias>
    <gpioalias id="4">gpio4_ph15</gpioalias>
</platform>
```