# FluidNC limit switch and homing setup



### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich allows allow for very low input pin count. It supports basic axes as well as ganged axes with squaring. In the yaml file you can define switches at axes level or at the ganged motor level. This allows up to 4 independent switch inputs for min and max on a ganged axes or as low as 1 input for both ends of of a standard or ganged axes.

### Yaml keys 

There are 3 keys. They are placed under an **endstops:** key that is under the axis letter, gang0 or gang1 key. These specify the input pin used by the switch.

- **limit_neg** This is the pin used for the limit switch in the negative direction of travel 
- **limit_pos** This is the pin used for the limit switch in the negative direction of travel 
- **limit_all** This is used for all switch at that level
- **hard_limits** This is used to apply hard limits to to all the switches under the endstops key. Hard limits force an alarm mode, with all motion stopped when a limit switch is touched. It is a rapid uncontrolled stop that will lose position. You should rehome the machine after a hard limit alarm.
- **soft_limits** This is put under axis letter key, not the endstops key. Soft limits check gcode and jogging commands to see if they would exceed the axis end points. If prevents the move and enters an alarm mode.  This event does not lose position and you do not need to rehome after clearing the alarm



### Restrictions

If you specify pins at the axis letter level you cannot specify the same pin at the gang level. A **limit_neg** pin at the axis level means all negative switches shall use that. 

If you specify a **limit_all** pin, you cannot specify a **limit_neg** or a **limit_pos** pin. 

### Testing

You can view the real time switch status in a test mode by sending $limits. You will see status like below. Send ! to exit this mode and return to normal control mode.

```
$limits
Homing Axes: xyz
Limit  Axes: xyz
PosLimitPins NegLimitPins
xy           x
```

  

### Examples

#### Single motor axes

- One switch on the homed direction side

```yaml
x:
  endstops:
    limit_neg: gpio:2
```

- Switches at both ends on the same input
```yaml
x:
  endstops:
    limit_all: gpio:2
```
- Separate inputs for the positive and negative ends
```yaml
x:
  endstops:
    limit_neg: gpio:2
    limit_pos: gpio:2
```

#### Ganged Motor axes

 - 2 switches on the same input at the homed direction end of each side.
```yaml
x:
  endstops:
    limit_neg: gpio:2
```
 - Switches at all 4 ends on the same input
```yaml
x:
  endstops:
    limit_all: gpio:2
```
 - 2 independent switches on the homed end of each side
```yaml
x:
  gang0:
    endstops:
      limit_neg: gpio:2
  gang1:
    endstops:
      limit_neg: gpio:3
```
 - 4 independent switches 
```yaml
x:
  gang0:
    endstops:
      limit_neg: gpio:2
      limit_pos: gpio:3
  gang1:
    endstops:
      limit_neg: gpio:4
      limit_pos: gpio:5
```

 - One side with an all switch and the other with pos, neg or both

```yaml
x:
  gang0:
    endstops:
      limit_all: gpio:2
  gang1:
    endstops:
      limit_neg: gpio:4
      limit_pos: gpio:5
```

