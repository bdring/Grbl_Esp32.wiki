# M62 & M63 Direct Digital I/O Control

This allows you to directly control some I/O pins with gcode. The gcode format follows [the LinuxCNC standard](http://www.linuxcnc.org/docs/html/gcode/m-code.html#mcode:m62-m65). The behavior is described below.

### Setup

You need to define some pins in your machine definition file. You can define up to 4 pins. Below is a typical definition

```
#define USER_DIGITAL_PIN_1        GPIO_NUM_14   
#define USER_DIGITAL_PIN_2        GPIO_NUM_13  
#define USER_DIGITAL_PIN_3        GPIO_NUM_15
#define USER_DIGITAL_PIN_4        GPIO_NUM_12
```

### Control

M62 Px turns a pin on where x is the pin number 1 through 4. M63 Px turns the pin off.

Example: M62 P1

### Behavior

All pins come up in off state at boot time. They will wait for any previous commands to complete before the change takes effect. If there is an alarm or reset, the pins will turn off.