# FluidNC limit switch and homing setup

## Note: FluidNC homing is currently under redesign. Much of this page needs to be rewritten

### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich and allow for very low input pin count. It supports basic axes as well as ganged axes with squaring. In the yaml file you can define switches at axes level or at the ganged motor level. This allows up to 4 independent switch inputs for min and max on a ganged axes or as low as 1 input for both ends of of a standard or ganged axes.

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

### Additional Homing options

- **cycle** The axes home in a series of cycles numbered 1 through 6 when $H is sent. The cycle key is used to add an axis to a cycle number. Number 0 is used to disable homing for that axis via $H. You can still home the axis with $H<axis>, like $HX.
- **mpos** After homing the location of the limit switch is set to this value. If you are homing in the negative direction, have a pull off of 2.000 mm and you want your location after homing to be 0.00, set mpos to -2.000. The switch will be at -2.00 and the machine will be at 0.000 (due to the +2.000 pull off).
- **feed_rate** This is the speed the machine moves to accurately set the switch location. It is typically slower the the seek_rate.
- **seek_rate** This is the speed the machine moves to find the switch. This is typically faster than the feed_rate.
- **debounce_ms** This is the time in milliseconds between moves in the homing cycles. This gives the machine a little time to let the machine dynamics settle.
- **pulloff** This is the distance the motor moves away from the switch after touching it. When using dual motors and dual switches, you can use different values if the switches are not perfectly parallel.
- **seek_scaler** When the machine is doing its initial move to find the switch it will move a maximum distance of the the max_travel for the axis multiplied by this value. This extra bit helps insure the switch is fully activated.
- **feed_scaler** During the feed portion of homing, the maximum distance travel will be the pull off distance plus multiplied by this value.


```yaml
x:   
    homing:
        positive_direction: true
        mpos: 10.000
        feed_rate: 100.000
        seek_rate: 200.000
        debounce_ms: 500
        pulloff: 1.000
        seek_scaler: 1.100
        feed_scaler: 1.100
```
